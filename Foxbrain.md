# Foxbrain Usage Guide

```csharp
using Foxbrain;
```

### AES Method

```csharp
// Calling Aes Agent
var agent = new AesAgent(AesBase.Aes256); // 128, 192, 256
// Create Aes Key
var key = agent.AesKey();
// Encrypt data
var cipher = agent.Encrypt(key, "Hello World");
// Decrypt data
var plain = agent.Decrypt(key, cipher);

/* Note: You can get file path and encrypt/decrypt file data */
```

### RSA Method

```csharp
// Create an instance of RsaAgent with a key size of 8
var agent = new RsaAgent(8); // The key size must be in range: (8...268,435,455) and a multiple of 8
// Generate RSA keys
var (publicKey, privateKey) = agent.RsaKeys();
// Encrypt a message using the public key
var cipher = agent.Encrypt(publicKey, "Hello, World!");
// Decrypt the message using the private key
var plain = agent.Decrypt(privateKey, cipher);

/* Note: You can get file path and encrypt/decrypt file data */
```

### SHA (Hash) Method

```csharp
// Create a new instance of ShaAgent with the specified hash algorithm (Sha3256)
var agent = new ShaAgent(ShaBase.Sha3256); // SHA1, SHA2(256, 384, 512), SHA3(256, 384, 512)
// Hash a string using the specified hash algorithm
var hash = agent.Hash("Hello, World!");
// Compare the hashed value with a plain string
var isMatch = agent.Compare(hash, "Hello, World!");

/* Note: You can get file path and hash file data */
```