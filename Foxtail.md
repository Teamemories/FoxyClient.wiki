# Complete Guide to Using Foxtail

## Table of Contents

1. [Basic Concepts](#1-Basic-Concepts)
2. [Installation and Prerequisites](#2-Installation-and-Prerequisites)
3. [Quick Start](#3-Quick-Start)
4. [Entity Definition](#4-Entity-Definition)
5. [Connecting to Database](#5-Connecting-to-Database)
6. [Targets](#6-Targets)
7. [Result, Event, and Error](#7-Result-Event-and-Error)
8. [Execution Options (Batching and Parallel)](#8-Execution-Options)
9. [Data Operation: Add](#9-add)
10. [Data Operation: Edit](#10-edit)
11. [Data Operation: Remove](#11-remove)
12. [Operation Data: Extract](#12-extract)
13. [Database and Table Structured Operations](#13-Structural-Operations)
14. [Backup](#14-backup)
15. [Trigger](#15-trigger)
16. [StoredProcedure](#16-storedprocedure)
17. [Transaction](#17-transaction)
18. [Cancellation](#18-cancellation)
19. [Difference between SQL Server and SQLite](#19-difference-between-sql-server-and-sqlite)
20. [Errors and Troubleshooting Guide](#20-errors-and-troubleshooting-guide)
21. [Complete End-to-End Example](#21-Complete-Example)
22. [Known Limitations](#22-known-limitations)
23. [Reference Table Quick](#23-quick-reference-table)

---

## 1. Basic Concepts

Foxy is built on three concepts:

| Concept       | Meaning                | Example                                 |
| ------------- | ---------------------- | --------------------------------------- |
| **Target**    | **What** to operate on | `db.Table<User>()`, `db.Target()`       |
| **Operation** | **What** to do         | `AddAsync`, `ExtractAsync`, `MakeAsync` |
| **Config**    | **How** to do          | `AddConfig<User>`, `ExecutionOptions`   |

You just say **what** you want; whether EF Core, Dapper or ADO.NET is used inside the library is Foxy's decision and you never have to choose.

### What is Foxy and what is it not

- ✅ A typed, target-oriented API for database operations
- ✅ Async, cancelable, batched, and (optionally) parallel execution
- ❌ Not a new ORM
- ❌ Not a LINQ replacement (uses LINQ and EF Core)
- ❌ Does not support other databases (PostgreSQL, MySQL, etc.)
### Differences to always remember

|            | Meaning                                  |
| ---------- | ---------------------------------------- |
| **Remove** | Remove **rows** (data)                   |
| **Delete** | Delete **structure** (table or database) |

---

## 2. Installation and Prerequisites

### Prerequisites

- .NET 10 (and EF Core 10)
- The following packages in your project (or Foxy's own dependencies):
```xml
<ItemGroup>
<PackageReference Include="Microsoft.EntityFrameworkCore.SqlServer" Version="10.*" />
<PackageReference Include="Microsoft.EntityFrameworkCore.Sqlite" Version="10.*" />
<PackageReference Include="Dapper" Version="2.*" />
</ItemGroup>
```

### Namespaces

The root name (`Foxy`) in this document is assumed; replace it with the root namespace of your project.

| Namespace                     | Content                                                                                                                           |
| ----------------------------- | --------------------------------------------------------------------------------------------------------------------------------- |
| `Foxy.Connection.Builder`     | `ConnectionConfigure`, `Engine`                                                                                                   |
| `Foxy.Core`                   | `Database`, `DatabaseTarget`, `TableTarget<T>`                                                                                    |
| `Foxy.Core.Results`           | `OperationResult`, `OperationEvent`, `OperationEventKind`, `OperationStatus`, `OperationError`                                    |
| `Foxy.Core.Execution`         | `ExecutionOptions`, `ExecutionStrategy`                                                                                           |
| `Foxy.Operations.Data`        | `AddConfig<T>`, `EditConfig<T>`, `RemoveConfig<T>`, `ExtractConfig<T>`, `ExtractConfig<T,TResult>`, `ExtractSources`              |
| `Foxy.Operations.Structure`   | `MakeTableConfig`, `ModifyTableConfig`, `DeleteTableConfig`, `MakeDatabaseConfig`, `ModifyDatabaseConfig`, `DeleteDatabaseConfig` |
| `Foxy.Operations.Specialized` | `BackupConfig`, `BackupFormat`, `TriggerConfig`, `TriggerAction`, `TriggerTiming`, `TriggerEvent`, `StoredProcedureConfig`        |
| `Foxy.Transactions`           | `Transaction`, `Savepoint`, `TransactionConfig`                                                                                   |
| `Foxy.Provider`               | `Capability`, `UnsupportedCapabilityException`                                                                                    |

Suggestion: Create a ``GlobalUsings.cs`` file:

```csharp
global using Foxy.Connection.Builder;
global using Foxy.Core;
global using Foxy.Core.Execution;
global using Foxy.Core.Results;
global using Foxy.Operations.Data;
global using Foxy.Operations.Structure;
global using Foxy.Operations.Specialized;
global using Foxy.Transactions;
```

---

## 3. Quick Start

```csharp
// 1) Configure the connection
var config = new ConnectionConfigure
{
Engine = Engine.SqlServer,
ServerAddress = "localhost",
DatabaseName = "Shop",
IntegratedSecurity = true
};

// 2) Create the Database (entry point)
var db = Database.Create(config);

// 3) Select the target
var users = db.Table<User>();

// 4) Operation
await users.AddAsync(AddConfig<User>.Of(new User { Name = "Ali" }));

await foreach (var user in users.ExtractAsync(new ExtractConfig<User>()))
{
Console.WriteLine(user.Name);
}
```

---

## 4. Entity Definition

Foxy uses EF Core conventions and **Attributes** to map classes to tables. **Fluent API not available**; any customization must be done with Attributes.

```csharp
using System.ComponentModel.DataAnnotations;
using System.ComponentModel.DataAnnotations.Schema;

/// <summary>System user.</summary>
[Table("Users")]
public class User
{
/// <summary>Primary key. Defaults to Identity.</summary>
public int Id { get; set; }

/// <summary>User name. Required.</summary>
[Required, MaxLength(100)]
public string Name { get; set; } = string.Empty;

/// <summary>Email. Optional.</summary>
[MaxLength(200)]
public string? Email { get; set; }

/// <summary>Account is active.</summary>
public bool IsActive { get; set; } = true;

/// <summary>Registration date.</summary>
public DateTime CreatedAt { get; set; } = DateTime.UtcNow;
}
```

### Important rules

| Rule                | Explanation                                                                                                              |
| ------------------- | ------------------------------------------------------------------------------------------------------------------------ |
| **Be a class**      | `Table<T>()` is only for reference type (`class`).                                                                       |
| **Have a key**      | property named `Id` or `{class name}Id`, or `[Key]`. Without a key, EF will give an error when building the model.       |
| **Table name**      | Defaults to the class name (`User`, not `Users`). To change: `[Table("Users")]` or `[Table("Users", Schema = "sales")]`. |
| **Combined key**    | With `[PrimaryKey(nameof(A), nameof(B))]` on the class.                                                                  |
| **Index**           | With `[Index(nameof(Email), IsUnique = true)]` on the class.                                                             |
| **No column**       | `[NotMapped]`                                                                                                            |
| **Type and length** | `[MaxLength]`, `[Column(TypeName = "...")]`, `[Precision(18, 2)]`                                                        |
| **Generated value** | `[DatabaseGenerated(DatabaseGeneratedOption.Identity)]`                                                                  |

### Relationships (Navigation)

```csharp
/// <summary>Order.</summary>
public class Order
{
public int Id { get; set; }

/// <summary>Foreign key to user.</summary>
public int UserId { get; set; }

public decimal Total { get; set; }

/// <summary>Navigation to user.</summary>
public User? User { get; set; }
}
```

- In `Extract`, navigations are **not** loaded automatically. Use `ExtractSources` for joins (section 12).
- For `Make` tables, read **section 22** about related tables.

---

## 5. Connecting to a Database

### 5.1 `ConnectionConfigure` Fields

| Field                        | Type                 | Default                                           | Meaning                                                     |
| ---------------------------- | -------------------- | ------------------------------------------------- | ----------------------------------------------------------- |
| `Engine`                     | `Engine`             | **Required**                                      | `Engine.SqlServer` or `Engine.SqLite`                       |
| `DatabaseName`               | `string`             | `""`                                              | Database name (SQL Server)                                  |
| `ServerAddress`              | `string`             | `""`                                              | Server address                                              |
| `DataSource`                 | `string`             | `""`                                              | SQL Server: Replaces `ServerAddress`. SQLite: **File path** |
| `ServerPort`                 | `int`                | `0`                                               | `0` means the default port. Allowed range: 0 to 65535       |
| `IntegratedSecurity`         | `bool`               | `true`                                            | Windows Authentication                                      |
| `Username` / `Password`      | `string`             | ``"` | Required when `IntegratedSecurity = false' |                                                             |
| `TrustServerCertificate`     | ``bool'' | ``true''  |                                                   |                                                             |
| ``Encryption'' | ``bool''    | ``true''             |                                                   |                                                             |
| `PersistSecurityInfo`        | ``bool'' | ``false'' |                                                   |                                                             |
| Pooling ``bool'' | ``false'' |                      |                                                   |                                                             |
| `MultipleActiveResultSets`   | ``bool'' | ``false'' |                                                   |                                                             |

### 5.2 SQL Server with Windows Authentication

```csharp
var db = Database.Create(new ConnectionConfigure
{ 
Engine = Engine.SqlServer, 
ServerAddress = "localhost", 
DatabaseName = "Shop"
});
```

### 5.3 SQL Server with username, password, and port

```csharp
var db = Database.Create(new ConnectionConfigure
{
Engine = Engine.SqlServer,
ServerAddress = "db.example.com",
ServerPort = 1433,
DatabaseName = "Shop",
IntegratedSecurity = false,
Username = "app_user",
Password = Environment.GetEnvironmentVariable("DB_PASSWORD")!
});
```

> Do not put the password in the code; use an environment variable or Secret Manager.

### 5.4 SQLite

```csharp
var db = Database.Create(new ConnectionConfigure
{
Engine = Engine.SqLite,
DataSource = "shop.db"
});
```

### 5.5 Validation Errors

`Database.Create` immediately rejects invalid settings with an exception when constructing the connection string (e.g., empty database name in SQL Server, port out of range, or missing `Username`/`Password` in non-Integrated mode).

### 5.6 `Database` Lifetime

A `Database` instance is lightweight and does not maintain an open source (connection). **Build once, use throughout the application** (e.g., Singleton):

```csharp
builder.Services.AddSingleton(_ => Database.Create(config));
```

---

## 6. Targets

### 6.1 `db.Table<T>()` — Table Target

```csharp
TableTarget<User> users = db.Table<User>();
```

`TableTarget<T>` operations:

| Group              | Methods                                                              |
| ------------------ | -------------------------------------------------------------------- |
| Data               | `AddAsync`, `EditAsync`, `RemoveAsync`, `ExtractAsync`               |
| Data (with events) | `AddWithEventsAsync`, `EditWithEventsAsync`, `RemoveWithEventsAsync` |
| Table Structure    | `MakeAsync`, `ModifyAsync`, `DeleteAsync`                            |
| Specialized        | `BackupAsync` (JSON/XML/CSV), `TriggerAsync`                         |

`TableTarget` is cheap to build; you can call `db.Table<User>()` again wherever you need to.

### 6.2 `db.Target(name)` — Database target

```csharp
DatabaseTarget current = db.Target(); // Database set in config
DatabaseTarget other = db.Target("Archive"); // Another database on the same server
Console.WriteLine(other.Name); // "Archive"
```

| Engine     | Meaning of "name"  |
| ---------- | ------------------ |
| SQL Server | Database name      |
| SQLite     | Database file path |

`DatabaseTarget` operations:

| Group              | Methods                                                                         |
| ------------------ | ------------------------------------------------------------------------------- |
| Database structure | `MakeAsync`, `ModifyAsync`, `DeleteAsync`                                       |
| Specialization     | `BackupAsync` (Native), `StoredProcedureAsync`, `StoredProcedureAsync<TResult>` |

### 6.3 Current engine

```csharp
Console.WriteLine(db.Engine); // SqlServer or SqLite
```

---

## 7. Result, Event, and Error

### 7.1 `OperationResult`

Write and structure operations return a `Task<OperationResult>`.

| Property                                 | Meaning                                                                                      |
| ---------------------------------------- | -------------------------------------------------------------------------------------------- |
| `Status`                                 | `OperationStatus.Success` / `Failed` / `Cancelled`                                           |
| `IsSuccess` / `IsFailed` / `IsCancelled` | Shortcut                                                                                     |
| `AffectedRows`                           | Number of rows changed (usually `0` for structure operations)                                |
| `Message`                                | Descriptive message                                                                          |
| `Error`                                  | `OperationError` when `Failed`: `Code`, `Message`, `Exception`                               |
| `Metadata`                               | `string → string` dictionary with additional information (e.g. `Created`, `Deleted`, `Path`) |

```csharp
var result = await users.AddAsync(AddConfig<User>.Of(user));

if (result.IsSuccess)
{
Console.WriteLine($"{result.AffectedRows} rows registered.");
}
else
{
Console.WriteLine($"{result.Error!.Code}: {result.Error.Message}");
}
```

> **Important:** Database error operations (constraint violation, connection loss, access denied) **do not** throw; they return `Failed`. Be sure to check `IsSuccess`.

### 7.2 Which errors are thrown and which return `Failed`

| Problem type                                                                              | Behavior                                           |
| ----------------------------------------------------------------------------------------- | -------------------------------------------------- |
| Runtime error from database (constraint, connection, access denied, table not found, ...) | `OperationResult` with `Failed`                    |
| **Cancellation**                                                                          | **exception** of type `OperationCanceledException` |
| Invalid Config (`null`, two simultaneous states, missing `Where`)                         | `ArgumentException` or `ArgumentNullException`     |
| Unsupported capability in the engine (e.g. Backup on SQLite)                              | `UnsupportedCapabilityException`                   |
| Unsupported combination (e.g. Trigger of type `Before` in SQL Server)                     | `NotSupportedException`                            |
| Incorrect usage (nested transaction, parallel in transaction, entity outside the model)   | `InvalidOperationException`                        |

Simple rule: **Programmer problem is thrown; Database runtime problem `Failed`.**

### 7.3 `OperationEvent` (Event Stream)

Long-running operations (`AddWithEventsAsync`, `EditWithEventsAsync`, `RemoveWithEventsAsync`) return an `IAsyncEnumerable<OperationEvent>`.

| `Kind`      | Meaning                                              |
| ----------- | ---------------------------------------------------- |
| `Started`   | Started                                              |
| `Progress`  | After each batch; `ProcessedRows` = cumulative total |
| `Completed` | Successful completion                                |
| `Failed`    | Error; `Error` is full                               |
| `Cancelled` | Canceled (**not thrown**, comes as an event)         |

```csharp
await foreach (var evt in users.AddWithEventsAsync(config))
{
switch (evt.Kind)
{
case OperationEventKind.Started:
Console.WriteLine("Started");
break;
case OperationEventKind.Progress:
Console.WriteLine($"{evt.ProcessedRows} rows so far");
break;
case OperationEventKind.Completed:
Console.WriteLine($"Completed: {evt.ProcessedRows}");
break;
case OperationEventKind.Failed:
Console.WriteLine($"Error: {evt.Error!.Message}");
break;
case OperationEventKind.Cancelled:
Console.WriteLine($"Cancelled after {evt.ProcessedRows} rows");
break;
}
}
```

If you `break` in the middle of the loop, the work behind the scenes will also stop.

---

## 8. Execution Options

`ExecutionOptions` specifies how to execute write operations. **Parallel execution and batching are not separate operations; they are just settings.**

| Property                 | Default     | Meaning                                                             |
| ------------------------ | ----------- | ------------------------------------------------------------------- |
| `BatchSize`              | `500`       | Maximum number of items per batch                                   |
| `MaxDegreeOfParallelism` | `1`         | `1` = sequential (default). Greater than 1 = controlled parallelism |
| `Strategy`               | (read-only) | `Sequential` or `Parallel`                                          |

```csharp
// sequential (default)
var sequential = ExecutionOptions.Default;

// larger batches
var big = new ExecutionOptions { BatchSize = 2000 };

// Parallel with 4 workers
var parallel = new ExecutionOptions { BatchSize = 1000, MaxDegreeOfParallelism = 4 };
```

### Rules

| Rule                                          | Explanation                                                                                                                |
| --------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------- |
| Each batch is atomic                          | Each batch is stored in a database transaction. It is not atomic between batches (use `Transaction` for `all or nothing`). |
| Failed in the middle of the job               | Previous batches are stored. The result is `Failed` and `AffectedRows` shows the number of rows recorded.                  |
| **SQLite does not parallelize**               | `MaxDegreeOfParallelism > 1` on SQLite → `UnsupportedCapabilityException`                                                  |
| **Does not parallelize inside a transaction** | → `InvalidOperationException`                                                                                              |
| The `Where` condition in Edit/Remove          | is a statement; only sequential. Parallel → `InvalidOperationException`                                                    |
| Extract                                       | No execution option (it's a stream)                                                                                        |

---

## 9. Add

Insert data into the table.

### 9.1 Settings: `AddConfig<T>`

| Property               | Meaning                              |
| ---------------------- | ------------------------------------ |
| `Items`                | **Required.** Items to be registered |
| `Execution`            | `ExecutionOptions` (optional)        |
| `AddConfig<T>.Of(...)` | Shortcut for multiple items          |

### 9.2 One item

```csharp
var result = await users.AddAsync(AddConfig<User>.Of(new User { Name = "Ali" }));
```

### 9.3 Multiple Items

```csharp
var result = await users.AddAsync(new AddConfig<User>
{
Items = new[]
{
new User { Name = "Ali" },
new User { Name = "Sara" },
new User { Name = "Reza" }
}
});

Console.WriteLine(result.AffectedRows); // 3
```

### 9.4 Large Volume, Batch, and Parallel (SQL Server)

```csharp
var result = await users.AddAsync(new AddConfig<User>
{
Items = hugeList,
Execution = new ExecutionOptions
{
BatchSize = 1000,
MaxDegreeOfParallelism = 4
}
});
```

### 9.5 With Progress Event

```csharp
await foreach (var evt in users.AddWithEventsAsync(new AddConfig<User>
{
Items = hugeList,
Execution = new ExecutionOptions { BatchSize = 5000 }
}))
{
if (evt.Kind == OperationEventKind.Progress)
Console.WriteLine($"{evt.ProcessedRows} / {hugeList.Count}");
}
```

### 9.6 Tips

- Database generated keys (Identity) are set **on the same `Items`** objects after registration.
- `AffectedRows` also counts dependent entities if the entity has a filled relationship (navigation).
- You don't need to know `Single`/`Bulk`/`Parallel` separately; All come from `AddAsync` and `Execution`.
---

## 10. Edit

Edit existing data. **Two states** and **exactly one** must be used.

### 10.1 Settings: `EditConfig<T>`

| State           | Properties      | Task                                                                              |
| --------------- | --------------- | --------------------------------------------------------------------------------- |
| **Items**       | `Items`         | Objects with new values; find based on **primary key** and update **all columns** |
| **Where + Set** | `Where` + `Set` | Update a set with **one command**, without loading rows                           |

### 10.2 Items state

```csharp
user.Name = "Ali Rezaei";
user.IsActive = false;

var result = await users.EditAsync(EditConfig<User>.Of(user));
```

- The item key must exist in the table; otherwise the result is `Failed` (not silently ignored).
- **All columns** are written. If only a few columns change, the Where + Set mode is more efficient.
- Supports `Execution` (batch and parallel), and `EditWithEventsAsync` is only in this mode.
### 10.3 Where + Set mode

```csharp
var cutoff = DateTime.UtcNow.AddYears(-1);

var result = await users.EditAsync(new EditConfig<User>
{
Where = u => !u.IsActive && u.CreatedAt < cutoff,
Set = s => s
.SetProperty(u => u.Email, (string?)null)
.SetProperty(u => u.Name, "Archived")
});

Console.WriteLine($"{result.AffectedRows} rows archived.");
```

### 10.4 Rules

| Rule                                | Behavior                                                                     |
| ----------------------------------- | ---------------------------------------------------------------------------- |
| `Items` and `Set` both or neither   | `ArgumentException`                                                          |
| `Set` without `Where`               | `ArgumentException` (**Where is required**)                                  |
| Edit all rows                       | Write explicitly: `Where = _ => true`                                        |
| `Where` with `Items`                | `ArgumentException`                                                          |
| Parallel `Execution` in Where mode  | `InvalidOperationException`                                                  |
| `EditWithEventsAsync` in Where mode | `InvalidOperationException` (a statement does not have incremental progress) |
| Zero rows matched in Where mode     | `Success` with `AffectedRows = 0` (not an error)                             |

---

## 11. Remove

Removes **rows** from a table. The table structure remains intact. Like Edit, it has **two states**.

### 11.1 Items state (based on key)

```csharp
var result = await users.RemoveAsync(RemoveConfig<User>.Of(user));
```

Only the key is important. If the key is not in the table, the result is `Failed`.

### 11.2 Where state

```csharp
var cutoff = DateTime.UtcNow.AddYears(-3);

var result = await users.RemoveAsync(new RemoveConfig<User>
{
Where = u => u.CreatedAt < cutoff && !u.IsActive
});
```

### 11.3 Remove all rows (explicit)

```csharp
await users.RemoveAsync(new RemoveConfig<User> { Where = _ => true });
```

### 11.4 With events (Items only)

```csharp
await foreach (var evt in users.RemoveWithEventsAsync(new RemoveConfig<User>
{
Items = toDelete,
Execution = new ExecutionOptions { BatchSize = 1000 }
}))
{
Console.WriteLine($"{evt.Kind}: {evt.ProcessedRows}");
}
```

### 11.5 Rules

- Exactly one of `Items` or `Where` (otherwise `ArgumentException`). Neither is an error; `Remove all` must be explicit.
- Where mode does the work directly in the database, so cascade only works when defined in the **database itself** (`ON DELETE CASCADE`). Foreign key violation → `Failed`.
---

## 12. Extract

Read data. It is a **single operation**; the behavior (filter, sort, paginate, projection, group, join, aggregate) is determined by **regular LINQ**.

### 12.1 Two forms of config

| Config                      | Output                      | Usage                                                    |
| --------------------------- | --------------------------- | -------------------------------------------------------- |
| `ExtractConfig<T>`          | `IAsyncEnumerable<T>`       | Return the entity itself (without `Query` i.e. all rows) |
| `ExtractConfig<T, TResult>` | `IAsyncEnumerable<TResult>` | With projection to another type                          |

`Query` is a delegate with two parameters:

```text
(q, src) => ...
q = the main table (IQueryable<T>)
src = access to other tables for join (ExtractSources)
```

If you don't need a join, leave the second parameter `_`.

### 12.2 All rows

```csharp
await foreach (var user in users.ExtractAsync(new ExtractConfig<User>()))
{
Console.WriteLine(user.Name);
}
```

### 12.3 Filter

```csharp
await foreach (var user in users.ExtractAsync(new ExtractConfig<User>
{
Query = (q, _) => q.Where(u => u.IsActive && u.Email != null)
}))
{
// ...
}
```

### 12.4 Sorting (multiple keys)

```csharp
Query = (q, _) => q
.OrderByDescending(u => u.CreatedAt)
.ThenBy(u => u.Name)
```

### 12.5 Pagination

```csharp
int page = 3, size = 20;

await foreach (var user in users.ExtractAsync(new ExtractConfig<User>
{
Query = (q, _) => q
.OrderBy(u => u.Id) // Always order for pagination
.Skip((page - 1) * size)
.Take(size)
}))
{
// ...
}
```

### 12.6 Projection (Select Column or Other Type)

```csharp
// Only one column
await foreach (var name in users.ExtractAsync(new ExtractConfig<User, string>
{
Query = (q, _) => q.Where(u => u.IsActive).Select(u => u.Name)
}))
{
Console.WriteLine(name);
}

// To DTO
public record UserSummary(int Id, string Name);

await foreach (var s in users. ExtractAsync(new ExtractConfig<User, UserSummary>
{ 
Query = (q, _) => q.Select(u => new UserSummary(u.Id, u.Name))
}))
{ 
// ...
}
```

### 12.7 Grouping

```csharp
public record DayStat(DateTime Day, int Count);

await foreach (var stat in users. ExtractAsync(new ExtractConfig<User, DayStat>
{ 
Query = (q, _) => q 
.GroupBy(u => u.CreatedAt.Date) 
.Select(g => new DayStat(g.Key, g.Count())) 
.OrderByDescending(s => s.Day)
}))
{ 
Console.WriteLine($"{stat.Day:d}: {stat.Count}");
}
```

### 12.8 Join

To join, get the second table with `src.Table<TOther>()`. There is no need to declare the second table separately.

```csharp
public record UserOrder(string UserName, decimal Total);

var orders = users.ExtractAsync(new ExtractConfig<User, UserOrder>
{
Query = (q, src) =>
from user in q
join order in src.Table<Order>() on user.Id equals order.UserId
where order.Total > 100
orderby order.Total descending
select new UserOrder(user.Name, order.Total)
});

await foreach (var row in orders)
{
Console.WriteLine($"{row.UserName}: {row.Total}");
}
```

### 12.9 `Single-valued` operators (Any / First / Count / Sum ...)

These operators do not have an `IQueryable` output, so they do not go inside a `Query`. Their equivalents are:

| You want to                   | write inside a `Query`                                | Consumption side            |
| ----------------------------- | ----------------------------------------------------- | --------------------------- |
| **First**                     | `q.OrderBy(...).Take(1)`                              | First element of the stream |
| **Any**                       | `q.Where(...).Take(1).Select(_ => true)`              | Did an element come?        |
| **Count**                     | `q.Where(...).GroupBy(_ => 1).Select(g => g.Count())` | Single-valued               |
| **Sum / Average / Min / Max** | `q.GroupBy(_ => 1).Select(g => g.Sum(u => u.X))`      | Single-valued               |

```csharp
// Count of active users
await foreach (var count in users.ExtractAsync(new ExtractConfig<User, int>
{
Query = (q, _) => q.Where(u => u.IsActive).GroupBy(_ => 1).Select(g => g.Count())
}))
{
Console.WriteLine($"Active: {count}");
}
```

> If no rows match, **no value is returned** (not `0`). To get the default value, handle the ``no element`` consuming side.

To get a value from a stream, you can use LINQ for `IAsyncEnumerable` (in .NET 10 it's built into the framework; in older versions it's in the `System.Linq.Async` package):

```csharp
var first = await users
.ExtractAsync(new ExtractConfig<User>
{
Query = (q, _) => q.OrderBy(u => u.CreatedAt).Take(1)
})
.FirstOrDefaultAsync();
```

### 12.10 Deferred Execution

`ExtractAsync` just creates a `description`; **no query goes to the database until you start enumerating**.

```csharp
var stream = users.ExtractAsync(new ExtractConfig<User>()); // No database call yet
await foreach (var u in stream) { } // Runs here
```

### 12.11 Important Notes

| Note                                     | Explanation                                                                                                                                                |
| ---------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Streaming**                            | Rows come one at a time and the entire result is not kept in memory. If you need the full list, call `ToListAsync` yourself.                               |
| **No tracking**                          | Returned entities are not tracked (read-only). Use `EditAsync` for editing.                                                                                |
| **`Query` may be called more than once** | Foxy calls it once to discover the join tables and once for the actual execution. **Write no side-effects** (don't change anything, don't log duplicates). |
| **Connection lifetime**                  | The connection is open until the `await foreach` loop finishes or you `break` it. Don't keep the enumerator open for too long.                             |
| **Cancellation**                         | `ExtractAsync(config, cancellationToken)` or `.WithCancellation(token)`. Cancel → `OperationCanceledException`.                                            |
| **Error**                                | Because it does not have an `OperationResult` output, database errors during the enumerate are **exception**.                                              |
| **Key in join**                          | The second table entity must also have a key.                                                                                                              |

---

## 13. Structural Operations

Structure operations are available on both **database** (`db.Target()`) and **table** (`db.Table<T>()`): `Make`, `Modify`, `Delete`.

### 13.1 Table: Make

The columns and keys are read from the `T` class itself (Attributes).

```csharp
var result = await db.Table<User>().MakeAsync(new MakeTableConfig { IfNotExists = true });

Console.WriteLine(result.Metadata["Created"]); // "True" or "False"
```

| Setting                         | Behavior                                            |
| ------------------------------- | --------------------------------------------------- |
| `IfNotExists = false` (default) | If table exists → `Failed`                          |
| `IfNotExists = true`            | If table exists → `Success` and `Created = "False"` |

Can be done without config: `await users.MakeAsync();`

> **Prerequisite:** Database must already exist. First `db.Target().MakeAsync()` then `Table<T>().MakeAsync()`.
> **Related Tables Warning:** See Section 22.

### 13.2 Table: Modify

Modify structure with **EF Core MigrationOperations** (without new DSL). All operations must target **the same table**.

```csharp
using Microsoft.EntityFrameworkCore;
using Microsoft.EntityFrameworkCore.Migrations.Operations;

var result = await db.Table<User>().ModifyAsync(ModifyTableConfig.Of(

// Add column
new AddColumnOperation
{
Table = "Users",
Name = "Nickname",
ClrType = typeof(string),
MaxLength = 50,
IsNullable = true
},

// Create unique index
new CreateIndexOperation
{
Table = "Users",
Name = "IX_Users_Email",
Columns = ["Email"],
IsUnique = true
},

// Rename column
new RenameColumnOperation
{
Table = "Users",
Name = "Nickname",
NewName = "DisplayName"
},

// Drop index (be sure to fill in the Table)
new DropIndexOperation { Table = "Users", Name = "IX_Users_Email" },

// Drop column
new DropColumnOperation { Table = "Users", Name = "DisplayName" }
));
```

Foreign key example:

```csharp
await db.Table<Order>().ModifyAsync(ModifyTableConfig.Of(
new AddForeignKeyOperation
{
Table = "Order",
Name = "FK_Order_User",
Columns = ["UserId"],
PrincipalTable = "Users",
PrincipalColumns = ["Id"],
OnDelete = ReferentialAction.Cascade
}));
```

Rules:

| Rule                                               | Behavior                                                                                                                                          |
| -------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------- |
| `Table` in operation must be equal to target table | Otherwise `ArgumentException`                                                                                                                     |
| `DropTableOperation`                               | is rejected; use `DeleteAsync` to delete table                                                                                                    |
| Empty list                                         | `ArgumentException`                                                                                                                               |
| **`T` must represent final state of table**        | When adding column, add corresponding property in `T` class (for correct SQL generation, especially in SQLite)                                    |
| Non-Nullable column on table with data             | Database rejects (give `DefaultValue`) → `Failed`                                                                                                 |
| SQLite                                             | Some changes are handled by EF by rebuilding the table and others are rejected with an ``not supported`` error → `Failed` with a specific message |

### 13.3 Table: Delete

```csharp
var result = await db.Table<User>().DeleteAsync(new DeleteTableConfig { IfExists = true });
Console.WriteLine(result.Metadata["Deleted"]); // "True" or "False"
```

- **config is mandatory** (intentionally, because it is a destructive operation).
- If another table references this table with a foreign key, the database rejects the delete → `Failed`.
- **Data is also lost with the table.** If you only want the rows, use `RemoveAsync`.
### 13.4 Database: Make

```csharp
await db.Target("Shop").MakeAsync(new MakeDatabaseConfig { IfNotExists = true });
```

- SQL Server: Requires `CREATE DATABASE` permission.
- SQLite: ``Create database` means create file.
- **Not allowed inside a transaction** (`InvalidOperationException`).
### 13.5 Database: Modify

Database-level changes with `SqlOperation` or `AlterDatabaseOperation` (tables are skipped here):

```csharp
await db.Target().ModifyAsync(ModifyDatabaseConfig.Of(
new SqlOperation { Sql = "ALTER DATABASE CURRENT SET RECOVERY SIMPLE" }));
```

- `SqlOperation.Sql` is executed **raw** and untouched; never put user input into it.
- Table-level operations (`AddColumn`, `CreateTable`, ...) → `ArgumentException`. Use `Table<T>()` for them.
### 13.6 Database: Delete

```csharp
await db.Target("OldArchive").DeleteAsync(new DeleteDatabaseConfig { IfExists = true });
```

| Note                             | Explanation                                                                                                 |
| -------------------------------- | ----------------------------------------------------------------------------------------------------------- |
| config is mandatory              | Malicious operation                                                                                         |
| SQL Server with open connections | If another application or tool (e.g. SSMS) is connected to that database, the delete is rejected → `Failed` |
| SQLite                           | i.e. file deletion                                                                                          |
| Not allowed inside a transaction | `InvalidOperationException`                                                                                 |

---

## 14. Backup

An operation with **multiple formats**. The `Native` format works on the **database**, the others work on the **table**.

> **SQL Server only.** On SQLite any `Backup` format will fail with `UnsupportedCapabilityException`.

### 14.1 `BackupConfig`

| Property         | Default      | Meaning                                |
| ---------------- | ------------ | -------------------------------------- |
| `Path`           | **Required** | Output path                            |
| `Format`         | `Native`     | `Native` / `Json` / `Xml` / `Csv`      |
| `Overwrite`      | `false`      | Details in table below                 |
| `TimeoutSeconds` | `0`          | `Native` only. `0` means no time limit |

### 14.2 Native format (whole database)

```csharp
var result = await db.Target().BackupAsync(new BackupConfig
{
Path = @"D:\Backups\Shop.bak",
Overwrite = true
});

Console.WriteLine(result.Message);
```

| Note                                      | Explanation                                                                         |
| ----------------------------------------- | ----------------------------------------------------------------------------------- |
| **The path is on the SQL Server machine** | Not the application machine. The SQL Server service account must have write access. |
| `Overwrite = true`                        | Overwrites the previous contents of the file                                        |
| `Overwrite = false`                       | A new backup is appended to the **end** of the file (SQL Server's default behavior) |
| Inside a transaction                      | Not allowed                                                                         |

### 14.3 JSON / XML / CSV formats (a table)

These formats are generated **application-side** and the path is a **local** file.

```csharp
// JSON
await db.Table<User>().BackupAsync(new BackupConfig
{
Path = @"C:\Export\users.json",
Format = BackupFormat.Json,
Overwrite = true
});

// XML
await db.Table<User>().BackupAsync(new BackupConfig
{
Path = @"C:\Export\users.xml",
Format = BackupFormat.Xml
});

// CSV
await db.Table<User>().BackupAsync(new BackupConfig
{
Path = @"C:\Export\users.csv",
Format = BackupFormat.Csv
});
```

| Rule                                         | Explanation                                     |
| -------------------------------------------- | ----------------------------------------------- |
| `Overwrite = false` and file exists          | `Failed` (existing file never silently deleted) |
| `Overwrite = true`                           | file is overwritten                             |
| Error or abort                               | Unused file **deleted**                         |
| `AffectedRows`                               | Number of rows written                          |
| `Metadata`                                   | `Path` and `Format`                             |
| Without loading the entire table into memory | Data is streamed                                |
| `Native` on `Table<T>()`                     | `NotSupportedException`                         |
| `Json`/`Xml`/`Csv` on `db.Target()`          | `NotSupportedException`                         |

### 14.4 Sample output

JSON:

```json
[ 
{ "Id": 1, "Name": "Ali", "Email": "ali@example.com", "IsActive": true, "CreatedAt": "2026-11-18T08:30:00Z" }, 
{ "Id": 2, "Name": "Sara", "Email": null, "IsActive": true, "CreatedAt": "2026-11-18T09:10:00Z" }
]
```

XML:

```xml
<?xml version="1.0" encoding="utf-8"?>
<Rows> 
<User> 
<Id>1</Id> 
<Name>Ali</Name> 
<Email>ali@example.com</Email> 
<IsActive>true</IsActive> 
<CreatedAt>2026-11-18T08:30:00Z</CreatedAt>
</User>
<User>
<Id>2</Id>
<Name>Sara</Name>
<IsActive>true</IsActive>
<CreatedAt>2026-11-18T09:10:00Z</CreatedAt>
</User>
</Rows>
```

CSV:

```csv
Id,Name,Email,IsActive,CreatedAt
1,Ali,ali@example.com,True,2026-11-18T08:30:00.0000000Z
2,Sara,,True,2026-11-18T09:10:00.0000000Z
```

### 14.5 Formatting Tips

| Formatting        | Tip                                                                                                                                                                                                                                                                                          |
| ----------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **JSON**          | Column names = class property names                                                                                                                                                                                                                                                          |
| **XML**           | `T` must be compatible with `XmlSerializer`: public constructor with no parameters and public properties                                                                                                                                                                                     |
| **CSV**           | Columns are just mapped scalar properties (no navigation). The format of values ​​is culture-independent: dotted decimal, ISO 8601 date, `byte[]` to Base64. `null` and the empty string are both written as empty. The file is written with a BOM so that Excel can read Unicode correctly. |
| **CSV and Excel** | Values ​​that start with `=`, `+`, `-` or `@` may be interpreted by Excel as formulas. Do not open the file from untrusted data with Excel.                                                                                                                                                  |

---

## 15. Trigger

Create or drop a trigger on a table. Both engines support it, but **their capabilities are not the same** and Foxy does not hide the differences.

### 15.1 `TriggerConfig`

| Property | Default      | Meaning                                                  |
| -------- | ------------ | -------------------------------------------------------- |
| `Name`   | **Required** | Trigger name                                             |
| `Action` | `Create`     | `Create` or `Drop`                                       |
| `Timing` | `After`      | `Before` / `After` / `InsteadOf`                         |
| `Events` | `Insert`     | Combination (Flags): `Insert`, `Update`, `Delete`        |
| `Body`   | —            | Body to the **engine's own SQL**. Required for `Create`. |

### 15.2 SQL Server

```csharp
await db.Table<User>().TriggerAsync(new TriggerConfig
{
Name = "TR_Users_Audit",
Timing = TriggerTiming.After,
Events = TriggerEvent.Insert | TriggerEvent.Update,
Body = """
INSERT INTO UserAudit (UserId, ChangedAt)
SELECT Id, SYSUTCDATETIME() FROM inserted;
"""
});
```

- The body uses `inserted` and `deleted` tables.
- `Before` does not exist in SQL Server → `NotSupportedException`.
### 15.3 SQLite

```csharp
await db.Table<User>().TriggerAsync(new TriggerConfig
{
Name = "TR_Users_Insert",
Timing = TriggerTiming.After,
Events = TriggerEvent.Insert,
Body = "INSERT INTO UserAudit (UserId) VALUES (NEW.Id);"
});
```

- `NEW` and `OLD` are used in the body and **each statement must end with `;`**.
- Each trigger has only **one event**. Create multiple triggers for multiple events.
- `InsteadOf` is not supported on tables in SQLite (only on views).
### 15.4 Drop Trigger

```csharp
await db.Table<User>().TriggerAsync(new TriggerConfig
{
Name = "TR_Users_Audit",
Action = TriggerAction.Drop
});
```

### 15.5 Tips

| Note                                        | Explanation                                                     |
| ------------------------------------------- | --------------------------------------------------------------- |
| `Body` is intentionally raw SQL             | Foxy does not modify or escape it. Do not put user input in it. |
| Invalid syntax is rejected before execution | `NotSupportedException` (programmer problem)                    |
| Inside transaction                          | Allowed                                                         |

---

## 16. StoredProcedure

**Execution** of a stored procedure. **SQL Server only** (on SQLite → `UnsupportedCapabilityException`).

> To **create** a procedure, use `db.Target().ModifyAsync(...)` with `SqlOperation` (Section 13.5).

### 16.1 `StoredProcedureConfig`

| Property                | Meaning                                                                 |
| ----------------------- | ----------------------------------------------------------------------- |
| `Name`                  | **Required.** The name of the procedure                                 |
| `Parameters`            | An object whose properties are parameters, such as `new { UserId = 5 }` |
| `CommandTimeoutSeconds` | Time allowed to execute (optional)                                      |

### 16.2 Execute without reading rows

```csharp
var result = await db.Target().StoredProcedureAsync(new StoredProcedureConfig
{
Name = "usp_ArchiveOldUsers",
Parameters = new { Before = DateTime.UtcNow.AddYears(-2) }
});

Console.WriteLine(result.AffectedRows);
```

If the procedure uses `SET NOCOUNT ON`, `AffectedRows` is reported as `0`.

### 16.3 Execute and read rows

```csharp
public record OrderRow(int Id, decimal Total);

await foreach (var row in db.Target().StoredProcedureAsync<OrderRow>(new StoredProcedureConfig
{
Name = "usp_GetOrders",
Parameters = new { UserId = 5 }
}))
{
Console.WriteLine($"{row.Id}: {row.Total}");
}
```

### 16.4 Notes

| Note                                       | Explanation                                                               |
| ------------------------------------------ | ------------------------------------------------------------------------- |
| Procedure name is passed as procedure call | No string concatenation; safe against SQL injection                       |
| Allowed within transaction                 | Same connection and transaction are used                                  |
| Cancel in row version                      | Check between rows; also give `CommandTimeoutSeconds` for long procedures |
| Not supported                              | output parameter, return value, multiple result sets                      |

---

## 17. Transaction

A transaction can span **multiple operations** (and even multiple targets).

### 17.1 Basic Pattern

```csharp
var users = db.Table<User>();
var orders = db.Table<Order>();

await using var tx = await db.BeginTransactionAsync();

var r1 = await users.AddAsync(AddConfig<User>.Of(user));
if (!r1.IsSuccess) { await tx.RollbackAsync(); return; }

var r2 = await orders.AddAsync(AddConfig<Order>.Of(order));
if (!r2.IsSuccess) { await tx.RollbackAsync(); return; }

await tx.CommitAsync();
```

- Targets created **before** the transaction starts are also automatically executed inside it.
- If `CommitAsync` is not called and the transaction is `Dispose` (exiting `await using`), **everything is rolled back.**
### 17.2 Isolation Level

```csharp
using System.Data;

await using var tx = await db.BeginTransactionAsync(new TransactionConfig
{
IsolationLevel = IsolationLevel.ReadCommitted
});
```

The default is `Unspecified` (the engine's default). If the engine does not support a level, its own error is thrown. SQLite has limited levels.

### 17.3 Savepoint

```csharp
await using var tx = await db.BeginTransactionAsync();

await users.AddAsync(AddConfig<User>.Of(user));

var savepoint = await tx.SavepointAsync("before-orders");

var result = await orders.AddAsync(AddConfig<Order>.Of(order));
if (!result.IsSuccess)
{
await savepoint.RollbackAsync(); // Only the order is rolled back, the user remains
}

await tx.CommitAsync();
```

- Savepoint only has `RollbackAsync` (SQL Server does not have `release savepoint` command).
- If the provider commits the savepoint beforeDon't do it → `NotSupportedException`.

### 17.4 Extract inside a transaction

```csharp
await using var tx = await db.BeginTransactionAsync();

await users.AddAsync(AddConfig<User>.Of(user));

// Sees changes that haven't been committed yet
await foreach (var u in users.ExtractAsync(new ExtractConfig<User>())) { }

await tx.CommitAsync();
```

### 17.5 Transaction status

```csharp
Console.WriteLine(tx.IsActive); // Only between successful start and Commit/Rollback/Dispose = true
```

After `Commit` or `Rollback`, reusing the same transaction → `InvalidOperationException`.

### 17.6 Rules and restrictions

| Rule                                        | Behavior                                                                                                                        |
| ------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------- |
| **Nested Transaction**                      | Not supported → `InvalidOperationException`. Use savepoint.                                                                     |
| **Parallel execution within a transaction** | Rejected → `InvalidOperationException` (`MaxDegreeOfParallelism` must be `1`)                                                   |
| **Await operations in a row**               | A transaction has one connection and is not safe for concurrency. Do not `Task.WhenAll` on operations within a transaction.     |
| **Only one database**                       | The transaction covers the database set in `Database`. `db.Target("Other")` within a transaction → `InvalidOperationException`. |
| **Make/Delete database**                    | Not allowed within a transaction                                                                                                |
| **Backup** (Native)                         | Not allowed within a transaction                                                                                                |
| **Operation `Failed`**                      | The transaction **will not** be automatically rolled back. You should check `IsSuccess` and decide.                             |

### 17.7 Safe pattern with try/catch

```csharp
await using var tx = await db.BeginTransactionAsync();

try
{
var r1 = await users.AddAsync(AddConfig<User>.Of(user));
if (!r1.IsSuccess) throw new InvalidOperationException(r1.Error!.Message);

var r2 = await orders.AddAsync(AddConfig<Order>.Of(order));
if (!r2.IsSuccess) throw new InvalidOperationException(r2.Error!.Message);

await tx.CommitAsync();
}
catch
{
if (tx.IsActive) await tx.RollbackAsync();
throw;
}
```

---

## 18. Cancellation

Each async operation takes an optional `CancellationToken` and passes it down to the lowest possible layer.

```csharp
using var cts = new CancellationTokenSource(TimeSpan.FromSeconds(30));

try
{
var result = await users.AddAsync(config, cts.Token);
}
catch (OperationCanceledException)
{
Console.WriteLine("Cancelled.");
}
```

| Operation                                          | Behavior when canceled                                                              |
| -------------------------------------------------- | ----------------------------------------------------------------------------------- |
| `Task<OperationResult>` (Add/Edit/Remove/Make/...) | `OperationCanceledException` is thrown. **Cancellation is not an operation error.** |
| `…WithEventsAsync`                                 | `Cancelled` event comes with `ProcessedRows` and no exception is thrown             |
| `ExtractAsync`                                     | `OperationCanceledException` when enumerated                                        |
| Cancel in the middle of a batch                    | The same batch (which is a transaction) is rolled back; previous batches are saved  |

---

## 19. Differences between SQL Server and SQLite

| Capabilities                                                | SQL Server                                 | SQLite                                                  |
| ----------------------------------------------------------- | ------------------------------------------ | ------------------------------------------------------- |
| Add / Edit / Remove / Extract                               | ✅                                          | ✅                                                       |
| Make / Modify / Delete (table and database)                 | ✅                                          | ✅ (Modify limited to EF capabilities)                   |
| **Write parallel execution** (`MaxDegreeOfParallelism > 1`) | ✅                                          | ❌ `UnsupportedCapabilityException`                      |
| **Backup** (Native/JSON/XML/CSV)                            | ✅                                          | ❌ `UnsupportedCapabilityException`                      |
| **StoredProcedure**                                         | ✅                                          | ❌ `UnsupportedCapabilityException`                      |
| **Trigger**                                                 | ✅ (`After` / `InsteadOf`, multiple events) | ✅ (`Before` / `After`, an event, `InsteadOf` only view) |
| Transaction and Savepoint                                   | ✅                                          | ✅ (limited isolation level)                             |
| Meaning of `database name` in `db.Target(name)`             | Database name                              | File path                                               |
| `Make` database                                             | `CREATE DATABASE` (requires permission)    | Create file                                             |
| `Delete` database                                           | `DROP DATABASE` (open connections prevent) | Delete file                                             |

Foxy does not **simulate** non-existent capabilities; it always throws an explicit error.

To check for errors manually:

```csharp
try
{
await db.Target().BackupAsync(new BackupConfig { Path = @"D:\b.bak" });
}
catch (UnsupportedCapabilityException ex)
{
Console.WriteLine($"{ex.Engine} does not support {ex.Capability}.");
}
```

---

## 20. Errors and Troubleshooting Guide

| Symptom                                                        | Cause                                              | Solution                                       |
| -------------------------------------------------------------- | -------------------------------------------------- | ---------------------------------------------- |
| Error while creating model: «entity requires a primary key»    | Class does not have key                            | Add `Id` or `[Key]`                            |
| Table `Users` not found                                        | Default table name is `User`                       | Leave `[Table("Users")]`                       |
| `ArgumentException`: «Specify exactly one of …»                | Both or neither in Edit/Remove                     | Only `Items` **or** `Where` (+`Set`)           |
| `ArgumentException`: «Set requires Where»                      | `Set` without `Where`                              | `Where = _ => true` for all rows               |
| `UnsupportedCapabilityException`                               | Capability not in that engine                      | Section 19                                     |
| `InvalidOperationException`: Parallelism in transaction        | `MaxDegreeOfParallelism > 1` inside transaction    | Set value to `1`                               |
| `InvalidOperationException`: Nested transaction                | `BeginTransactionAsync` when transaction is active | Use savepoint                                  |
| `InvalidOperationException`: «cannot run inside a transaction» | Make/Delete database or Backup inside transaction  | Run outside transaction                        |
| `Failed` when Edit/Remove with `Items`                         | Key not in table                                   | Provide correct key                            |
| `Failed` when Delete database (SQL Server)                     | Open another connection                            | Close connections                              |
| `Failed` in Make table: «already exists»                       | Table or related table exists                      | `IfNotExists = true` and section 22            |
| Backup Native: «Cannot open backup device»                     | Path not on server machine or not accessible       | Server-side path and SQL Server service access |
| JSON/XML/CSV file not created, `Failed`                        | Existing file and `Overwrite = false`              | `Overwrite = true` or new path                 |
| Trigger: `NotSupportedException`                               | Timing/Events combination not in that engine       | Section 15                                     |
| `Extract` returns no value for Count                           | No rows matched                                    | Handle `no element` state                      |
| No error to user but no data saved                             | You haven't checked `IsSuccess`                    | Always check `Status`                          |
| `Database is locked` on SQLite                                 | Simultaneous writing from multiple connections     | Perform operations sequentially                |

---

## 21. Complete example

Scenario: Create database and tables, insert data in a transaction, read with join, backup, and purge.

```csharp
// Models ─

/// <summary>Customer.</summary>
[Table("Customers")]
public class Customer
{ 
public int Id { get; set; } 

[Required, MaxLength(100)] 
public string Name { get; set; } = string.Empty;
}

/// <summary>Order.</summary>
[Table("Orders")]
public class Order
{ 
public int Id { get; set; } 
public int CustomerId { get; set; } 
public decimal Total { get; set; } 
public DateTime CreatedAt { get; set; } = DateTime.UtcNow;
}

public record CustomerTotal(string Customer, decimal Total);

// ── Program ─

var db = Database.Create(new ConnectionConfigure
{
Engine = Engine.SqlServer,
ServerAddress = "localhost",
DatabaseName = "Shop"
});

// 1) Create database and tables
var made = await db.Target().MakeAsync(new MakeDatabaseConfig { IfNotExists = true });
Console.WriteLine(made.Message);

await db.Table<Customer>().MakeAsync(new MakeTableConfig { IfNotExists = true });
await db.Table<Order>().MakeAsync(new MakeTableConfig { IfNotExists = true });

// 2) Insert data in a transaction (all or none)
var customers = db.Table<Customer>();
var orders = db.Table<Order>();

var ali = new Customer { Name = "Ali" };

await using (var tx = await db.BeginTransactionAsync())
{
var r1 = await customers.AddAsync(AddConfig<Customer>.Of(ali));
if (!r1.IsSuccess) { await tx.RollbackAsync(); throw new Exception(r1.Error!.Message); }

// ali.Id has been populated by the database
var r2 = await orders.AddAsync(new AddConfig<Order>
{
Items = new[]
{
new Order { CustomerId = ali.Id, Total = 120m },
new Order { CustomerId = ali.Id, Total = 80m }
}
}
}); 
if (!r2.IsSuccess) { await tx.RollbackAsync(); throw new Exception(r2.Error!.Message); } 

await tx.CommitAsync();
}

// 3) Reading with join and grouping
await foreach (var row in customers. ExtractAsync(new ExtractConfig<Customer, CustomerTotal>
{ 
Query = (c, src) => 
from customer in c 
join order in src.Table<Order>() on customer.Id equals order.CustomerId 
group order by customer. Name into g 
select new CustomerTotal(g.Key, g.Sum(o => o.Total))
}))
{ 
Console.WriteLine($"{row.Customer}: {row.Total}");
}

// 4) Bulk Edit: 10% discount for orders over 100
await orders.EditAsync(new EditConfig<Order>
{
Where = o => o.Total > 100,
Set = s => s.SetProperty(o => o.Total, o => o.Total * 0.9m)
});

// 5) CSV output and full backup
await orders.BackupAsync(new BackupConfig
{
Path = @"C:\Export\orders.csv",
Format = BackupFormat.Csv,
Overwrite = true
});

await db.Target().BackupAsync(new BackupConfig
{
Path = @"D:\Backups\Shop.bak",
Overwrite = true
});

// 6) Clear old orders
await orders.RemoveAsync(new RemoveConfig<Order>
{
Where = o => o.CreatedAt < DateTime.UtcNow.AddYears(-5)
});
```

---

## 22. Known Limitations

| Limitation | Explanation |
|---|---|
| **Make table with related tables** | `MakeAsync` creates the table **of all entities connected to `T` via navigation**. If `Order` has a navigation to `Customer` and the `Customer` table is already created, `Table<Order>().MakeAsync()` will fail with `already exists'. This is not a problem in the above models (without navigation). This is not yet resolved. |
| **No Fluent API** | Attribute-only configuration |
| **StoredProcedure** | No output parameter, return value, or multiple result sets |
| **Drop database** | No `Force` option |
| **Backup to SQLite** | Not supported at all, even JSON/XML/CSV |
| **Events** | Only for Add, Edit(Items), Remove(Items) |
| **Savepoint** | Only Create and Rollback (no Release) |
| **EF Types in Generic API** | `Edit` Where mode uses `UpdateSettersBuilder<T>` and `Modify` uses EF Core's own `MigrationOperation` |
| **Other engines** | SQL Server and SQLite only |
| **Untested** | Transaction and Make/Modify parts need to be tested in your real environment |

---

## 23. Quick Reference Table

### `Database`

| Method / Property | Task |
|---|---|
| `Database.Create(config)` | Create entry point |
| `db.Engine` | Current engine |
| `db.Table<T>()` | target table |
| `db.Target(name?)` | target database |
| `db.BeginTransactionAsync(config?, ct)` | Start the transaction

### `TableTarget<T>`

| Method Config | Output
|---|---|---|
| `AddAsync` | `AddConfig<T>` | `Task<OperationResult>` |
| `AddWithEventsAsync` | `AddConfig<T>` | `IAsyncEnumerable<OperationEvent>` |
| ``EditAsync'' | `EditConfig<T>` | `Task<OperationResult>` |
| `EditWithEventsAsync` | `EditConfig<T>` (Items) | `IAsyncEnumerable<OperationEvent>` |
| `RemoveAsync` | `RemoveConfig<T>` | `Task<OperationResult>` |
| `RemoveWithEventsAsync` | `RemoveConfig<T>` (Items) | `IAsyncEnumerable<OperationEvent>` |
| ``ExtractAsync'' | `ExtractConfig<T>` | `IAsyncEnumerable<T>` |
| `ExtractAsync<TResult>` | `ExtractConfig<T,TResult>` | `IAsyncEnumerable<TResult>` |
| `MakeAsync` | `MakeTableConfig?` | `Task<OperationResult>` |
| `ModifyAsync` | `ModifyTableConfig` | `Task<OperationResult>` |
| ``DeleteAsync'' | `DeleteTableConfig` | `Task<OperationResult>` |
| `BackupAsync` | `BackupConfig` (Json/Xml/Csv) | `Task<OperationResult>` |
| `TriggerAsync` | `TriggerConfig` | `Task<OperationResult>` |

### `DatabaseTarget`

| Method Config | Output
|---|---|---|
| `MakeAsync` | `MakeDatabaseConfig?` | `Task<OperationResult>` |
| `ModifyAsync` | `ModifyDatabaseConfig` | `Task<OperationResult>` |
| `DeleteAsync` | `DeleteDatabaseConfig` | `Task<OperationResult>` |
| `BackupAsync` | `BackupConfig` (Native) | `Task<OperationResult>` |
| `StoredProcedureAsync` | `StoredProcedureConfig` | `Task<OperationResult>` |
| `StoredProcedureAsync<TResult>` | `StoredProcedureConfig` | `IAsyncEnumerable<TResult>` |

### `Transaction` and `Savepoint`

| Method | Task |
|---|---|
| `tx.CommitAsync(ct)` | Final commit |
| `tx.RollbackAsync(ct)` | Rollback everything |
| `tx.SavepointAsync(name, ct)` | Create a rollback point |
| `savepoint.RollbackAsync(ct)` | Rollback to that point (transaction remains active) |
| `tx.IsActive` | Active |
| `await using` / `DisposeAsync` | No Commit = Rollback |

### Golden Rules

1. **Always check `result.IsSuccess`**; no database error thrown.
2. **`Remove` = data, `Delete` = structure.

3. **`Where` is mandatory in Edit/Remove**; `all rows` = `Where = _ => true`.
4. **Inside transaction: sequential, `await` back to back, no parallelism.

5. **Cancellation thrown**; only comes up in the event stream as `Cancelled`.
6. **Failure not available = explicit error**, not fake behavior.
7. **Write `Query` in Extract without side-effects.**