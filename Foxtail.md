# Foxtail Database Usage Guide

1. [What Foxtail provides](#what-foxtail-provides)
3. [Step 1: Configure and create a database handle](#step-1-configure-and-create-a-database-handle)
4. [Step 2: Select a database or table](#step-2-select-a-database-or-table)
5. [Step 3: Create and use a mapped entity](#step-3-create-and-use-a-mapped-entity)
6. [Step 4: Add, edit, remove, and extract data](#step-4-add-edit-remove-and-extract-data)
7. [Step 5: Control batches and observe progress](#step-5-control-batches-and-observe-progress)
8. [Step 6: Create, modify, or delete database structures](#step-6-create-modify-or-delete-database-structures)
9. [Step 7: Use transactions and savepoints](#step-7-use-transactions-and-savepoints)
10. [Step 8: Use backups, stored procedures, and triggers](#step-8-use-backups-stored-procedures-and-triggers)
11. [Step 9: Handle results, errors, and cancellation](#step-9-handle-results-errors-and-cancellation)
12. [Provider capability matrix](#provider-capability-matrix)
13. [End-to-end example](#end-to-end-example)

## What Foxtail provides

Foxtail is a .NET library that builds a connection from `ConnectionConfigure`, exposes database and table targets, and performs data operations through Entity Framework Core. Stored procedures use Dapper; schema changes use EF Core migration operations. The source configures SQL Server and SQLite providers.

The main entry points are:

- `Database.Create(...)` creates a configured handle.
- `Database.Table<TEntity>()` creates a table-oriented target for an entity type.
- `Database.Target(...)` creates a database-oriented target (and can select another database name).
- Target methods provide data, structure, and supported specialized operations.

### States and modes covered by the source

| Area | States or modes in source | How to use them |
|---|---|---|
| Connection engine | `SqlServer`, `SQLite` | Choose one in `ConnectionConfigure.Engine`. |
| Batch strategy | `Sequential`, `Parallel` | `MaxDegreeOfParallelism` of `1` means sequential; a value above `1` requests parallel. |
| Operation result | `Success`, `Failure`, `Cancelled` | Inspect `OperationResult.Status` and its convenience properties. |
| Progress event | `Started`, `Progress`, `Completed`, `Cancelled`, `Failed` | Consume a supported `*WithEventsAsync` stream. |
| Transaction lifecycle | Internal `Pending`, `Active`, `Committed`, `RolledBack`, `Failed` | Publicly, inspect `Transaction.IsActive`; commit/rollback only while active. Disposing an active transaction rolls it back by disposing its connection/transaction. |
| Edit mode | entity `Items` or `Where` + `Set` | Pick exactly one mode. Only `Items` supports progress events. |
| Remove mode | entity `Items` or a `Where` predicate | Pick exactly one mode. Only `Items` supports progress events. |
| Backup format | `Native`, `Json`, `Xml`, `Csv` | `Native` is database-level; the other formats are table-level. |
| Trigger action/timing/event | `Create`/`Drop`; `Before`/`After`/`InsteadOf`; `Insert`/`Update`/`Delete` | Provider restrictions apply; see [specialized operations](#step-8-use-backups-stored-procedures-and-triggers). |

## Step 1: Configure and create a database handle

`ConnectionConfigure.Engine` is required. SQLite requires a nonblank `DataSource`. SQL Server requires a nonblank database name and server address (from `ServerAddress`, or `DataSource` as fallback). SQL Server integrated security is enabled by default; when disabled, provide a username. The builder checks the port range `0..65535` and rejects negative command timeouts.

```csharp
using Foxtail.Connection;
using Foxtail.Core;

var database = Database.Create(new ConnectionConfigure
{
	Engine = ConnectionEngine.SQLite,
	DataSource = "app.db"
});
```

SQL Server with integrated security:

```csharp
var database = Database.Create(new ConnectionConfigure
{
	Engine = ConnectionEngine.SqlServer,
	ServerAddress = @"localhost\SQLEXPRESS",
	DatabaseName = "AppData",
	IntegratedSecurity = true
});
```

SQL Server with username/password (supply secrets using your application's secret-management mechanism; do not hard-code them):

```csharp
var database = Database.Create(new ConnectionConfigure
{
	Engine = ConnectionEngine.SqlServer,
	ServerAddress = "db.example.internal",
	ServerPort = 1433,
	DatabaseName = "AppData",
	IntegratedSecurity = false,
	Username = username,
	Password = password,
	Encryption = true,
	TrustServerCertificate = false,
	ApplicationName = "MyApplication"
});
```

Important configuration facts from `ConnectionConfigure` and `ConnectionBuilder`:

- SQLite uses `DataSource` as its file/data source and as the default `Target()` name.
- SQL Server uses `DatabaseName` as the default `Target()` name. Its server value is `ServerAddress` unless blank, then `DataSource`.
- SQL Server options include `ServerPort`, `IntegratedSecurity`, `TrustServerCertificate`, `PersistSecurityInfo`, `Pooling`, `MultipleActiveResultSets`, `Encryption`, `CommandTimeout`, and `ApplicationName`.
- `Database.Create` builds the connection string but does not itself open a connection or create a missing database.

## Step 2: Select a database or table

`Table<TEntity>()` returns a `TableTarget<TEntity>` for data/structure actions on the entity type. `Target()` returns a `DatabaseTarget`; omitting the name uses the configured default. Passing a different name creates a context scoped to that database. For SQL Server, the provider changes the initial catalog; for SQLite, it changes the data source.

```csharp
var customers = database.Table<Customer>();
var defaultDatabase = database.Target();
var anotherDatabase = database.Target("ArchiveData");
```

An operation in a database target different from the active transaction's database is rejected. The default table target is not a custom entity-specific configuration: Foxtail creates an EF Core model from the entity type(s) used by the operation.

## Step 3: Create and use a mapped entity

Use a reference type (`where T : class`) representing a relational entity. Foxtail's internal EF Core context registers the entity type by convention and applies EF Core provider conventions. Configure property/table/schema mapping through supported EF Core annotations/conventions on your model type. The source does not expose a caller-supplied `DbContext` or model-builder configuration API.

```csharp
public sealed class Customer
{
	public int Id { get; set; }
	public string Name { get; set; } = "";
	public bool IsActive { get; set; }
}
```

The project targets `net11.0`, enables nullable reference types and implicit usings, and references EF Core 10.x plus provider packages. Keep the consumer's target framework/package versions compatible with the Foxtail package in use. The project settings include:

```xml
<Project Sdk="Microsoft.NET.Sdk">
  <PropertyGroup>
	<TargetFramework>net11.0</TargetFramework>
	<ImplicitUsings>enable</ImplicitUsings>
	<Nullable>enable</Nullable>
	<OutputType>Library</OutputType>
  </PropertyGroup>
</Project>
```

## Step 4: Add, edit, remove, and extract data

### Add entities

`AddConfig<T>.Of(...)` is the convenience constructor; `Items` is required for the initializer form. The operation calls EF Core `AddRange` and `SaveChangesAsync` for each batch.

```csharp
var result = await database.Table<Customer>().AddAsync(
	AddConfig<Customer>.Of(
		new Customer { Name = "Ada", IsActive = true },
		new Customer { Name = "Lin", IsActive = true }),
	cancellationToken);

if (result.IsSuccess)
	Console.WriteLine($"Affected: {result.AffectedRows}");
```

### Edit entities

Choose **one** of these forms:

1. `Items`: `EditConfig<T>.Of(...)` supplies entities to update via `UpdateRange`/`SaveChangesAsync`.
2. `Where` + `Set`: EF Core `ExecuteUpdateAsync` applies a set-based update in one statement. Both `Where` and `Set` are required; do not combine `Items` with `Where` or `Set`.

```csharp
var itemsResult = await database.Table<Customer>().EditAsync(
	EditConfig<Customer>.Of(customer), cancellationToken);

var setResult = await database.Table<Customer>().EditAsync(
	new EditConfig<Customer>
	{
		Where = customer => !customer.IsActive,
		Set = setters => setters.SetProperty(customer => customer.IsActive, true)
	},
	cancellationToken);
```

`Where` + `Set` is a single statement: it does not support parallel execution or progress-event streaming. The `Items` mode can be batched.

### Remove entities

Choose exactly one form: `Items` or `Where`. Items use `RemoveRange`/`SaveChangesAsync`; `Where` uses EF Core `ExecuteDeleteAsync`. A predicate of `customer => true` removes every row in the target entity set; use it only when that is intentional.

```csharp
var removed = await database.Table<Customer>().RemoveAsync(
	new RemoveConfig<Customer> { Where = customer => customer.Id == customerId },
	cancellationToken);

var removedEntities = await database.Table<Customer>().RemoveAsync(
	RemoveConfig<Customer>.Of(customer), cancellationToken);
```

`Where` mode is one statement and does not support parallel execution or progress-event streaming. `Items` mode can be batched.

### Extract rows and projections

`ExtractAsync` returns an `IAsyncEnumerable<T>` or `IAsyncEnumerable<TResult>`. Enumeration is asynchronous and supports cancellation. Queries are no-tracking. The default entity query returns the entity set; a query callback can filter, order, and project. Use `ExtractSources.Table<TOther>()` to query additional entity types; Foxtail discovers these types and adds them to the EF Core model for the query.

```csharp
await foreach (var customer in database.Table<Customer>()
				   .ExtractAsync(new ExtractConfig<Customer>
				   {
					   Query = (query, _) => query.Where(c => c.IsActive)
												  .OrderBy(c => c.Name)
				   }, cancellationToken))
{
	Console.WriteLine(customer.Name);
}
```

Projection and join:

```csharp
public sealed record CustomerSummary(string Name, int OrderCount);

var summaries = database.Table<Customer>().ExtractAsync(
	new ExtractConfig<Customer, CustomerSummary>
	{
		Query = (customers, sources) =>
			from customer in customers
			join order in sources.Table<Order>() on customer.Id equals order.CustomerId
			group order by customer.Name into orders
			select new CustomerSummary(orders.Key, orders.Count())
	},
	cancellationToken);

await foreach (var summary in summaries)
	Console.WriteLine($"{summary.Name}: {summary.OrderCount}");
```

The extraction callback must be usable both for type discovery and for the real EF query. During discovery, `ExtractSources.Table<T>()` returns an empty in-memory query while recording the entity type; build the query expression without executing it or depending on rows being present at callback-construction time.

## Step 5: Control batches and observe progress

`ExecutionOptions.BatchSize` defaults to `500`; `MaxDegreeOfParallelism` defaults to `1`. Values must be at least `1`. A maximum degree above `1` selects the parallel strategy. Parallel writes require provider capability; SQL Server advertises it, SQLite does not. Do not use parallel writes inside a transaction: a transaction has one connection and cannot safely run concurrent work.

```csharp
using Foxtail.Core.Execution;

var options = new ExecutionOptions
{
	BatchSize = 250,
	MaxDegreeOfParallelism = 1
};

var result = await database.Table<Customer>().AddAsync(
	new AddConfig<Customer> { Items = incomingCustomers, Execution = options },
	cancellationToken);
```

Progress streams are available for Add, Edit-in-Items-mode, and Remove-in-Items-mode. Consume them to completion to observe terminal events. In event mode, the execution engine emits `Started`, zero or more `Progress` events, and a terminal `Completed`, `Cancelled`, or `Failed` event. `ProcessedRows` is a cumulative affected-row count; failures include `Error` when available.

```csharp
await foreach (var evt in database.Table<Customer>().AddWithEventsAsync(
				   new AddConfig<Customer> { Items = incomingCustomers, Execution = options },
				   cancellationToken))
{
	Console.WriteLine($"{evt.Timestamp:O} {evt.Kind}: {evt.ProcessedRows} rows");
	if (evt.Error is not null)
		Console.Error.WriteLine(evt.Error.Message);
}
```

## Step 6: Create, modify, or delete database structures

### Database lifecycle

Use `DatabaseTarget.MakeAsync`, `ModifyAsync`, and `DeleteAsync`. `MakeAsync` and `DeleteAsync` offer `IfNotExists`/`IfExists` flags. Database creation and deletion are forbidden inside an active transaction. Database modification accepts EF Core `MigrationOperation` values and rejects table-targeted operations; those belong to a table target.

```csharp
var target = database.Target();

var created = await target.MakeAsync(new MakeDatabaseConfig { IfNotExists = true }, cancellationToken);
var deleted = await target.DeleteAsync(new DeleteDatabaseConfig { IfExists = true }, cancellationToken);
```

### Table lifecycle

Use `Table<TEntity>().MakeAsync`, `ModifyAsync`, and `DeleteAsync`. `MakeAsync` creates the relational tables represented by the EF model after checking whether the mapped table exists. `DeleteAsync` drops the mapped table. Their config flags make these operations idempotent when requested.

```csharp
var table = database.Table<Customer>();

var made = await table.MakeAsync(new MakeTableConfig { IfNotExists = true }, cancellationToken);
var dropped = await table.DeleteAsync(new DeleteTableConfig { IfExists = true }, cancellationToken);
```

### Schema modification

Supply one or more EF Core `MigrationOperation` instances in the corresponding config. `ModifyTableAsync` accepts only supported operations that identify the same mapped table (case-insensitive table/schema match; a null operation schema is accepted). `ModifyDatabaseAsync` is for database-level operations and rejects table-level operations. At least one operation is required. The provider's EF Core migrations SQL generator translates the supplied operations; database/provider validity remains applicable.

```csharp
using Microsoft.EntityFrameworkCore.Migrations.Operations;
using Microsoft.EntityFrameworkCore.Metadata;

var addColumn = new AddColumnOperation
{
	Name = "IsActive",
	Table = "Customer",
	ClrType = typeof(bool),
	IsNullable = false,
	DefaultValue = true
};

var changed = await database.Table<Customer>().ModifyAsync(
	ModifyTableConfig.Of(addColumn), cancellationToken);
```

Set `Table` and, where needed, `Schema` to the actual EF Core mapped table values. Do not use `ModifyTableAsync` as a drop-table operation; use `DeleteAsync`.

## Step 7: Use transactions and savepoints

`BeginTransactionAsync` returns an async-disposable transaction and rejects a second active transaction on the same `Database` context (nested transactions are unsupported). The default isolation level is `IsolationLevel.Unspecified`; set another `System.Data.IsolationLevel` through `TransactionConfig`. Operations using the same context join the ambient active transaction. Commit or rollback once; those methods require the active state.

```csharp
using System.Data;

await using var transaction = await database.BeginTransactionAsync(
	new TransactionConfig { IsolationLevel = IsolationLevel.ReadCommitted },
	cancellationToken);

try
{
	var result = await database.Table<Customer>().AddAsync(
		AddConfig<Customer>.Of(new Customer { Name = "Grace", IsActive = true }),
		cancellationToken);

	if (!result.IsSuccess)
		throw new InvalidOperationException(result.Error?.Message ?? "The add operation failed.");

	await transaction.CommitAsync(cancellationToken);
}
catch
{
	if (transaction.IsActive)
		await transaction.RollbackAsync(cancellationToken);
	throw;
}
```

If an active transaction is disposed without commit, its underlying transaction and connection are disposed; the database provider rolls back the uncommitted work. A savepoint can be created on an active transaction and rolled back to by calling `Savepoint.RollbackAsync`. Savepoint support depends on the active provider transaction.

```csharp
var savepoint = await transaction.SavepointAsync("before_optional_work", cancellationToken);

// Perform optional operations.

await savepoint.RollbackAsync(cancellationToken); // Only if that work should be undone.
```

Savepoint names must be nonblank. Foxtail exposes savepoint creation and rollback-to, but no public savepoint release/commit operation. Database creation/deletion reject active transactions; avoid parallel work within a transaction.

## Step 8: Use backups, stored procedures, and triggers

### Backups

Backups require the provider's `Backup` capability, which the source advertises for SQL Server only. Database-level backup supports `BackupFormat.Native` and uses SQL Server's `BACKUP DATABASE`. Table-level backup supports `Json`, `Xml`, and `Csv`; output is written to `BackupConfig.Path`. `Overwrite` controls replacing/initializing output. A nonzero `TimeoutSeconds` can be used for native command timeout. Native backup is not a table operation, and JSON/XML/CSV are not database-target formats.

```csharp
var nativeBackup = await database.Target().BackupAsync(
	new BackupConfig
	{
		Path = @"C:\Backups\app.bak",
		Format = BackupFormat.Native,
		Overwrite = true,
		TimeoutSeconds = 120
	},
	cancellationToken);

var tableBackup = await database.Table<Customer>().BackupAsync(
	new BackupConfig
	{
		Path = @"C:\Backups\customers.json",
		Format = BackupFormat.Json,
		Overwrite = true
	},
	cancellationToken);
```

CSV columns come from mapped entity properties with CLR property information. XML output is a `<Rows>` document containing serialized entity values. Table-level output streams the extracted rows. The source includes no restore/import API.

### Stored procedures

Stored procedures require the SQL Server provider capability. `StoredProcedureConfig.Name` is required; parameters are optional and passed through Dapper. The non-generic method returns an `OperationResult`; the generic overload streams `TResult` rows asynchronously.

```csharp
var execution = await database.Target().StoredProcedureAsync(
	new StoredProcedureConfig
	{
		Name = "dbo.GetActiveCustomers",
		Parameters = new { ActiveOnly = true },
		CommandTimeoutSeconds = 30
	},
	cancellationToken);

await foreach (var row in database.Target().StoredProcedureAsync<Customer>(
				   new StoredProcedureConfig { Name = "dbo.GetActiveCustomers" },
				   cancellationToken))
{
	Console.WriteLine(row.Name);
}
```

### Triggers

Triggers require the provider's `Trigger` capability (both configured providers advertise it). A table target supplies the mapped table and schema. Create requires a nonblank name and SQL body; event flags may combine Insert, Update, and Delete where the provider allows it. Drop uses the trigger name and does not need a body.

```csharp
var trigger = await database.Table<Customer>().TriggerAsync(
	new TriggerConfig
	{
		Name = "TR_Customer_Audit",
		Action = TriggerAction.Create,
		Timing = TriggerTiming.After,
		Events = TriggerEvent.Insert | TriggerEvent.Update,
		Body = "INSERT INTO CustomerAudit (CustomerId) SELECT Id FROM inserted;"
	},
	cancellationToken);
```

Provider-specific trigger restrictions in the source:

- **SQLite:** supports `Before` and `After` triggers on tables; exactly one event per trigger; `InsteadOf` is rejected for tables; the body is placed inside `BEGIN ... END`.
- **SQL Server:** rejects `Before`; accepts `After` and `InsteadOf`; its generated trigger SQL can include multiple selected events.
- Trigger body is SQL text supplied by the caller; construct it only from trusted, controlled SQL and use appropriate provider syntax.

## Step 9: Handle results, errors, and cancellation

`OperationResult` exposes `Status`, `IsSuccess`, `IsFailed`, `IsCancelled`, `AffectedRows`, `Message`, `Error`, and `Metadata`. For a normal result-returning operation, check the status before treating the operation as successful. The error object contains an exception type name as `Code`, a message, and the original exception when the execution engine converts a caught exception.

```csharp
var result = await database.Table<Customer>().RemoveAsync(
	new RemoveConfig<Customer> { Where = customer => customer.Id == customerId },
	cancellationToken);

if (result.IsFailed)
	Console.Error.WriteLine($"{result.Error?.Code}: {result.Error?.Message}");
else if (result.IsCancelled)
	Console.WriteLine("The operation was cancelled.");
else
	Console.WriteLine($"{result.Status}: {result.AffectedRows} rows");
```

Important exception behavior:

- The execution engine converts caught non-cancellation exceptions into `OperationResult.Failure` for operations routed through it.
- For non-streaming `ExecuteAsync`, `OperationCanceledException` is rethrown, not returned as `OperationStatus.Cancelled`.
- Event-streaming batch execution reports cancellation as an `OperationEventKind.Cancelled` event; operation/query streams also use cancellation tokens and can stop by cancellation.
- Argument/configuration checks performed before entering the execution engine can throw directly. Unsupported provider capabilities throw `UnsupportedCapabilityException` (a `NotSupportedException` subtype). Handle both returned failures and thrown validation/capability/cancellation exceptions in application code.
- `Metadata` is operation-dependent. For example, create/delete operations report boolean `Created`/`Deleted` metadata; do not assume every operation has those keys.

## Provider capability matrix

| Feature | SQL Server | SQLite | Notes from source |
|---|:---:|:---:|---|
| EF Core data operations | Yes | Yes | Add/Edit/Remove/Extract use the configured provider. |
| Create/modify/delete database or table | Yes | Yes | Subject to EF Core provider support and valid migration operations. |
| Backup capability | Yes | No | Native database and table JSON/XML/CSV paths first require `Capability.Backup`. |
| Stored procedure capability | Yes | No | Uses Dapper `CommandType.StoredProcedure`. |
| Trigger capability | Yes | Yes | Trigger SQL and supported timings/events differ by engine. |
| Parallel writes capability | Yes | No | Parallel strategy requires provider capability; use sequential strategy with SQLite. |

`Capability` flags are `None`, `Backup`, `StoredProcedure`, `Trigger`, and `ParallelWrites`. Unsupported capabilities are rejected before execution. These are the capabilities implemented by the provider classes; the table does not promise that arbitrary SQL or EF migration operations are portable.

## End-to-end example

This combines SQLite setup, table creation, batch insertion, filtered asynchronous extraction, and result checks. It assumes `Customer` is the entity shown earlier and that `app.db` is a writable SQLite file path.

```csharp
using Foxtail.Connection;
using Foxtail.Core;
using Foxtail.Operations.Data.Add;
using Foxtail.Operations.Data.Extract;
using Foxtail.Operations.Structure.Configs;

var database = Database.Create(new ConnectionConfigure
{
	Engine = ConnectionEngine.SQLite,
	DataSource = "app.db"
});

var customers = database.Table<Customer>();

var tableResult = await customers.MakeAsync(
	new MakeTableConfig { IfNotExists = true }, cancellationToken);
if (!tableResult.IsSuccess)
	throw new InvalidOperationException(tableResult.Error?.Message ?? "Table creation failed.");

var addResult = await customers.AddAsync(
	AddConfig<Customer>.Of(new Customer { Name = "Ada", IsActive = true }),
	cancellationToken);
if (!addResult.IsSuccess)
	throw new InvalidOperationException(addResult.Error?.Message ?? "Insert failed.");

await foreach (var customer in customers.ExtractAsync(
				   new ExtractConfig<Customer>
				   {
					   Query = (query, _) => query.Where(x => x.IsActive)
				   }, cancellationToken))
{
	Console.WriteLine(customer.Name);
}
```

---

*Keep this guide aligned with the Foxtail source when its public API or provider behavior changes.*
