# Part 12 — Adding Semantic Kernel Memory

> **Goal**: Replace our custom in-memory vector store with Semantic Kernel's built-in memory system, and learn how SK's memory abstractions simplify RAG implementation.

---

## 12.1 What Is Semantic Kernel Memory?

SK Memory is an abstraction layer that handles three things for you:

1. **Embedding generation** — Converts text to vectors automatically
2. **Storage** — Stores vectors in a pluggable backend (memory, PostgreSQL, Qdrant, etc.)
3. **Retrieval** — Searches for similar content by meaning

### Backend Analogy

SK Memory is like `IDistributedCache` with superpowers:

```
IDistributedCache:
  - Store(key, value) → Retrieve(key) → Exact match
  
SK Memory:
  - Save("vacation policy text") → Search("How many PTO days?") → Semantic match
```

You store text, and search by **meaning** — not by key.

---

## 12.2 Setting Up Semantic Kernel Memory

### NuGet Packages

```bash
dotnet add package Microsoft.SemanticKernel
dotnet add package Microsoft.SemanticKernel.Plugins.Memory
dotnet add package Microsoft.SemanticKernel.Connectors.InMemory
```

### Building a Memory Store

```csharp
using Microsoft.SemanticKernel;
using Microsoft.SemanticKernel.Memory;
using Microsoft.SemanticKernel.Connectors.InMemory;
using Microsoft.SemanticKernel.Embeddings;

#pragma warning disable SKEXP0001, SKEXP0010, SKEXP0050

// ═══════════════════════════════════════════════════════════
// Build the kernel with embedding support
// ═══════════════════════════════════════════════════════════
var kernel = Kernel.CreateBuilder()
    .AddOpenAIChatCompletion("gpt-4o-mini", apiKey)
    .AddOpenAITextEmbeddingGeneration("text-embedding-3-small", apiKey)
    .Build();

// ═══════════════════════════════════════════════════════════
// Create memory with in-memory storage
// ═══════════════════════════════════════════════════════════
var embeddingService = kernel.GetRequiredService<ITextEmbeddingGenerationService>();
var memoryStore = new InMemoryMemoryStore();

var memory = new MemoryBuilder()
    .WithTextEmbeddingGeneration(embeddingService)
    .WithMemoryStore(memoryStore)
    .Build();
```

> 💡 The `#pragma warning disable` lines suppress experimental API warnings. SK Memory APIs are still being stabilized but are fully functional.

---

## 12.3 Saving Information to Memory

### Save Individual Items

```csharp
// Save information into a "collection" (like a database table)
await memory.SaveInformationAsync(
    collection: "company-policies",
    text: "Full-time employees receive 22 days of paid vacation per year. " +
          "Employees with 5+ years get 27 days, and 10+ years get 30 days.",
    id: "vacation-allowance",
    description: "Vacation day allowances by tenure",
    additionalMetadata: "source:vacation-policy.txt;section:Vacation Allowance"
);

await memory.SaveInformationAsync(
    collection: "company-policies",
    text: "Unused vacation days can be carried over to the next calendar year. " +
          "Maximum of 5 days can be carried over, must be used by March 31.",
    id: "vacation-carryover",
    description: "Vacation carry-over rules",
    additionalMetadata: "source:vacation-policy.txt;section:Carry Over"
);

await memory.SaveInformationAsync(
    collection: "company-policies",
    text: "Employees may work remotely up to 3 days per week with manager approval. " +
          "Core hours are 10 AM to 3 PM local time.",
    id: "remote-work-basics",
    description: "Remote work general guidelines",
    additionalMetadata: "source:remote-work-policy.txt;section:General Guidelines"
);
```

### What Happens Behind the Scenes

When you call `SaveInformationAsync`:

```
1. SK takes your text
2. Calls the embedding model to convert text → vector
3. Stores the text, vector, id, and metadata in the memory store
4. Returns the id for future reference
```

You **don't have to generate embeddings manually** — SK does it for you!

### Save from a Collection of Chunks

```csharp
// Bulk save from our chunking pipeline
public async Task IngestDocumentAsync(
    ISemanticTextMemory memory, 
    string collection,
    Document document, 
    List<DocumentChunk> chunks)
{
    foreach (var chunk in chunks)
    {
        await memory.SaveInformationAsync(
            collection: collection,
            text: chunk.Text,
            id: chunk.Id,
            description: $"{document.FileName} - {chunk.Section}",
            additionalMetadata: $"source:{document.FileName};" +
                                $"section:{chunk.Section};" +
                                $"chunkIndex:{chunk.ChunkIndex}"
        );
    }
}
```

---

## 12.4 Searching Memory

### Basic Search

```csharp
// Search for relevant memories
var searchResults = memory.SearchAsync(
    collection: "company-policies",
    query: "How many vacation days do I get?",
    limit: 5,
    minRelevanceScore: 0.7
);

await foreach (var result in searchResults)
{
    Console.WriteLine($"Relevance: {result.Relevance:P1}");
    Console.WriteLine($"Text: {result.Metadata.Text}");
    Console.WriteLine($"Source: {result.Metadata.AdditionalMetadata}");
    Console.WriteLine($"Description: {result.Metadata.Description}");
    Console.WriteLine("---");
}
```

### What Happens Behind the Scenes

```
1. SK takes your query text
2. Calls the embedding model to convert query → vector
3. Compares query vector against all stored vectors in the collection
4. Returns the most similar items, ranked by relevance score
```

### Using Search Results for RAG

```csharp
public async Task<string> AskWithMemoryAsync(
    ISemanticTextMemory memory,
    IChatCompletionService chatService,
    string question)
{
    // Step 1: Search memory for relevant context
    var results = new List<MemoryQueryResult>();
    await foreach (var result in memory.SearchAsync(
        collection: "company-policies",
        query: question,
        limit: 4,
        minRelevanceScore: 0.65))
    {
        results.Add(result);
    }

    // Step 2: Build context from results
    var context = string.Join("\n\n", results.Select((r, i) =>
        $"[Document {i + 1}] (Relevance: {r.Relevance:P0})\n{r.Metadata.Text}"));

    // Step 3: Build chat history with context
    var history = new ChatHistory("""
        You are a helpful policy assistant. Answer using ONLY the provided context.
        If the answer isn't in the context, say so.
        """);

    history.AddUserMessage($"""
        Context:
        {context}

        Question: {question}
        """);

    // Step 4: Get LLM response
    var response = await chatService.GetChatMessageContentAsync(history);
    return response.Content ?? "Unable to generate an answer.";
}
```

---

## 12.5 Memory Store Backends

The power of SK Memory is that you can swap the storage backend without changing your code.

### In-Memory (Development)

```csharp
using Microsoft.SemanticKernel.Connectors.InMemory;

var memoryStore = new InMemoryMemoryStore();
// Data is lost when the process stops
```

### Qdrant (Production)

```bash
dotnet add package Microsoft.SemanticKernel.Connectors.Qdrant
```

```csharp
using Microsoft.SemanticKernel.Connectors.Qdrant;

var memoryStore = new QdrantMemoryStore("http://localhost:6333", 1536);
// Data persists in Qdrant
```

### PostgreSQL + pgvector (Production)

```bash
dotnet add package Microsoft.SemanticKernel.Connectors.Postgres
```

```csharp
using Microsoft.SemanticKernel.Connectors.Postgres;

var memoryStore = new PostgresMemoryStore(
    connectionString: "Host=localhost;Database=ragdb;Username=postgres;Password=postgres",
    vectorSize: 1536
);
// Data persists in PostgreSQL
```

### Swapping Is One Line

```csharp
// Development
IMemoryStore store = new InMemoryMemoryStore();

// Production (just change this line!)
IMemoryStore store = new QdrantMemoryStore("http://qdrant:6333", 1536);
// IMemoryStore store = new PostgresMemoryStore(connectionString, 1536);

var memory = new MemoryBuilder()
    .WithTextEmbeddingGeneration(embeddingService)
    .WithMemoryStore(store)
    .Build();
```

### Backend Analogy

This is exactly like swapping `IDistributedCache` implementations:

```csharp
// Development
services.AddDistributedMemoryCache();

// Production
services.AddStackExchangeRedisCache(options => { ... });
// The IDistributedCache interface is the same — only the backend changes
```

---

## 12.6 Managing Collections

Collections in SK Memory are like tables in a database:

```csharp
// List all collections
var collections = await memoryStore.GetCollectionsAsync().ToListAsync();

// Check if a collection exists
bool exists = await memoryStore.DoesCollectionExistAsync("company-policies");

// Delete a collection (and all its data)
await memoryStore.DeleteCollectionAsync("company-policies");

// You might use different collections for different purposes:
// "company-policies"      → HR and policy documents
// "product-docs"          → Product documentation
// "support-tickets"       → Historical support cases
// "engineering-wiki"      → Internal engineering docs
```

---

## 12.7 Getting and Removing Specific Items

```csharp
// Get a specific memory by ID
var item = await memory.GetAsync("company-policies", "vacation-allowance");
if (item != null)
{
    Console.WriteLine($"Found: {item.Metadata.Text}");
}

// Remove a specific memory
await memory.RemoveAsync("company-policies", "vacation-allowance");

// Useful for document updates:
// 1. Delete all chunks for the old version
// 2. Ingest the new version
public async Task UpdateDocumentAsync(string documentId, Document newVersion)
{
    // Remove old chunks
    var chunksToRemove = GetChunkIdsForDocument(documentId);
    foreach (var chunkId in chunksToRemove)
    {
        await memory.RemoveAsync("company-policies", chunkId);
    }
    
    // Ingest new version
    await IngestDocumentAsync(memory, "company-policies", newVersion);
}
```

---

## 12.8 Complete Example: PolicyBot with SK Memory

Here's how our PolicyBot evolves using SK Memory:

```csharp
using Microsoft.Extensions.Configuration;
using Microsoft.SemanticKernel;
using Microsoft.SemanticKernel.ChatCompletion;
using Microsoft.SemanticKernel.Embeddings;
using Microsoft.SemanticKernel.Memory;
using Microsoft.SemanticKernel.Connectors.InMemory;

#pragma warning disable SKEXP0001, SKEXP0010, SKEXP0050

// ═══════════════════════════════════════════════════
// SETUP
// ═══════════════════════════════════════════════════
var config = new ConfigurationBuilder()
    .AddUserSecrets<Program>()
    .Build();

var apiKey = config["OpenAI:ApiKey"]!;

var kernel = Kernel.CreateBuilder()
    .AddOpenAIChatCompletion("gpt-4o-mini", apiKey)
    .AddOpenAITextEmbeddingGeneration("text-embedding-3-small", apiKey)
    .Build();

var embeddingService = kernel.GetRequiredService<ITextEmbeddingGenerationService>();
var chatService = kernel.GetRequiredService<IChatCompletionService>();

// Build memory (swap InMemoryMemoryStore for production backend)
var memory = new MemoryBuilder()
    .WithTextEmbeddingGeneration(embeddingService)
    .WithMemoryStore(new InMemoryMemoryStore())
    .Build();

const string Collection = "company-policies";

// ═══════════════════════════════════════════════════
// INGEST DOCUMENTS
// ═══════════════════════════════════════════════════
Console.WriteLine("📚 Ingesting policy documents...\n");

var policies = new Dictionary<string, string>
{
    ["vac-1"] = "Full-time employees receive 22 days of paid vacation per year. " +
                "Employees with 5+ years get 27 days, 10+ years get 30 days.",
    ["vac-2"] = "Unused vacation days can be carried over up to 5 days maximum. " +
                "Carried-over days must be used by March 31 of the following year.",
    ["vac-3"] = "Vacation requests must be submitted 2 weeks in advance. " +
                "Approval depends on team coverage and business needs.",
    ["remote-1"] = "Employees may work remotely up to 3 days per week with manager approval. " +
                   "Core hours are 10 AM to 3 PM local time.",
    ["remote-2"] = "International remote work is allowed for up to 4 weeks per year. " +
                   "Requires approval from manager and HR.",
    ["expense-1"] = "Business expenses must be submitted within 30 days. " +
                    "Receipts required for expenses over $25.",
    ["expense-2"] = "Daily meal allowance during business travel is $75 per day. " +
                    "Team dinners up to $50 per person with manager approval."
};

foreach (var (id, text) in policies)
{
    await memory.SaveInformationAsync(Collection, text, id,
        description: $"Policy chunk {id}");
    Console.WriteLine($"  ✅ Saved: {id}");
}

Console.WriteLine($"\n✅ {policies.Count} chunks indexed.\n");

// ═══════════════════════════════════════════════════
// INTERACTIVE Q&A
// ═══════════════════════════════════════════════════
Console.WriteLine("🤖 PolicyBot Ready! Ask about company policies.\n");

while (true)
{
    Console.ForegroundColor = ConsoleColor.Cyan;
    Console.Write("You: ");
    Console.ResetColor();

    var question = Console.ReadLine();
    if (string.IsNullOrWhiteSpace(question) || question == "exit") break;

    // Search memory (SK handles embedding automatically!)
    var results = new List<MemoryQueryResult>();
    await foreach (var result in memory.SearchAsync(Collection, question, 
        limit: 3, minRelevanceScore: 0.65))
    {
        results.Add(result);
    }

    if (results.Count == 0)
    {
        Console.WriteLine("  ❌ No relevant policies found.\n");
        continue;
    }

    // Build context
    var context = string.Join("\n\n", results.Select(r => r.Metadata.Text));

    // Ask LLM
    var history = new ChatHistory(
        "Answer using ONLY the context provided. Be concise. Use bullet points.");
    history.AddUserMessage($"Context:\n{context}\n\nQuestion: {question}");

    var response = await chatService.GetChatMessageContentAsync(history);

    Console.ForegroundColor = ConsoleColor.Green;
    Console.WriteLine($"\n  {response.Content}");
    Console.ResetColor();

    // Show sources
    Console.ForegroundColor = ConsoleColor.DarkGray;
    foreach (var r in results)
    {
        Console.WriteLine($"  📎 [{r.Metadata.Id}] relevance: {r.Relevance:P0}");
    }
    Console.ResetColor();
    Console.WriteLine();
}
```

Notice how much simpler this is compared to Part 11 — **SK Memory handles embedding and searching automatically**.

---

## 12.9 SK Memory vs Custom Implementation

| Aspect | Custom (Part 11) | SK Memory (This Part) |
|--------|-----------------|----------------------|
| Embedding generation | Manual | Automatic |
| Storage | Custom `List<>` | Pluggable backends |
| Search | Custom cosine similarity | Built-in, optimized |
| Code complexity | ~200 lines | ~50 lines |
| Backend swapping | Rewrite search logic | Change one line |
| Production-ready | No | Yes (with proper backend) |

### When to Use Each

```
Use Custom Implementation when:
  - You need full control over the search algorithm
  - You need custom ranking/scoring logic
  - You're integrating with a non-supported vector DB
  - You need advanced features like re-ranking

Use SK Memory when:
  - You want simplicity and fast development
  - Standard semantic search is sufficient
  - You want easy backend swapping
  - You're building with Semantic Kernel already
```

---

## 12.10 Exercises

### Exercise 1: Swap the Backend
Replace `InMemoryMemoryStore` with a Qdrant store running in Docker. Verify that data persists after restarting the application.

### Exercise 2: Multiple Collections
Create two collections: "hr-policies" and "it-policies". Save different types of documents in each. Write a search function that searches both collections and combines results.

### Exercise 3: Document Update Flow
Write a function that:
1. Deletes all memories for a given document ID
2. Re-ingests the document with updated content
3. Verifies the old content is gone and new content is searchable

---

> **Next**: [Part 13 — Building an API Around the RAG System](Part-13_RAG-API.md) — where we wrap everything in ASP.NET Core endpoints.
