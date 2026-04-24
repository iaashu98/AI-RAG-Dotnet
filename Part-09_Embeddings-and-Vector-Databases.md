# Part 9 — Embeddings and Vector Databases

> **Goal**: Deeply understand embeddings and vector databases — the storage layer that makes RAG possible. This is where most beginners get confused, so we'll go extra slow.

---

## 9.1 What Are Embeddings? (The Full Picture)

We introduced embeddings in Part 2. Now let's go deeper.

### The Problem Embeddings Solve

Computers work with numbers, not meaning. The word "refund" is just 6 characters to a computer — it doesn't know that "refund" is related to "return", "money back", or "reimbursement".

Embeddings solve this by converting text into **a list of numbers that capture meaning**.

### A Visual Mental Model

Imagine a 2D map where similar concepts are placed close together:

```
                    ↑ Finance
                    |
     "investment" • |        • "stock market"
                    |
    "savings" •     |   • "portfolio"
                    |
    "bank" •        |
                    |
────────────────────┼────────────────────→ Technology
                    |
         "laptop" • |   • "software"
                    |
    "keyboard" •    |        • "programming"
                    |
                    |   • "JavaScript"
                    |
```

In reality, embeddings don't have 2 dimensions — they have **hundreds or thousands** (768, 1024, 1536). Each dimension captures some aspect of meaning.

### What Each Dimension Might Represent (Simplified)

```
Dimension 0:  How "technical" the concept is        (0.0 to 1.0)
Dimension 1:  How "emotional" the concept is        (0.0 to 1.0)
Dimension 2:  How related to "finance" it is        (0.0 to 1.0)
Dimension 3:  How related to "people" it is         (0.0 to 1.0)
...
Dimension 1535: Some abstract learned feature       (0.0 to 1.0)
```

> ⚠️ In reality, dimensions don't have neat human-readable labels. They're learned features that the model discovers during training. But the principle holds — each dimension captures some aspect of meaning.

### Backend Analogy: Feature Vector

Think of embeddings as a **feature vector** — like how you might describe a product in your e-commerce system:

```csharp
// Traditional feature vector (you define the features)
public class ProductFeatures
{
    public double PriceRange { get; set; }      // 0.0 (cheap) to 1.0 (expensive)
    public double TechLevel { get; set; }       // How technical
    public double Portability { get; set; }     // How portable
    public double Popularity { get; set; }      // How popular
}

// Embedding (the model defines 1536 features automatically)
float[] embedding = new float[1536];  // 1536 learned features
```

The difference: you don't define what each feature means — the AI model learns the most useful features automatically from millions of text examples.

---

## 9.2 Why Embeddings Are Required for RAG

### The Search Problem

When a user asks "Can I get my money back?", you need to find relevant document chunks. Let's compare approaches:

### Approach 1: Keyword Search (Traditional)

```sql
SELECT * FROM documents 
WHERE content LIKE '%money%' AND content LIKE '%back%'
```

Problems:
- ❌ Won't find: "Our refund policy allows returns within 30 days"
- ❌ Won't find: "Reimbursement requests must be submitted via HR portal"
- ❌ Finds irrelevant: "Put the money back in the drawer" (wrong context)

### Approach 2: Full-Text Search (Better)

```sql
SELECT * FROM documents 
WHERE to_tsvector(content) @@ to_tsquery('money & back')
```

Problems:
- ❌ Still keyword-based — misses synonyms
- ❌ Can't understand intent or context
- ⚠️ Slightly better with stemming, but fundamentally limited

### Approach 3: Vector Search with Embeddings (Best)

```sql
-- Find documents whose meaning is similar to the question
SELECT * FROM documents 
ORDER BY embedding <=> query_embedding  -- Cosine distance
LIMIT 5
```

Benefits:
- ✅ Finds "refund policy" when you ask about "money back"
- ✅ Finds "reimbursement" when you ask about "getting compensated"
- ✅ Understands intent, not just words
- ✅ Works across languages (with multilingual models)

### Side-by-Side Comparison

```
Question: "Can I work from home?"

Keyword Search Results:
  ✅ "Remote work policy: Employees may work from home..."
  ❌ Misses: "Telecommuting is available for eligible staff..."
  ❌ Misses: "Our flexible workplace program allows..."

Vector Search Results:
  ✅ "Remote work policy: Employees may work from home..."
  ✅ "Telecommuting is available for eligible staff..."
  ✅ "Our flexible workplace program allows..."
  
All three are about the same topic — embeddings understand that!
```

---

## 9.3 Why Vector Databases Are Needed

### Can't I Just Use SQL?

You could store embeddings in a regular SQL table:

```sql
CREATE TABLE document_chunks (
    id SERIAL PRIMARY KEY,
    text TEXT,
    embedding FLOAT[] -- Array of 1536 floats
);
```

But **searching** would require comparing your query embedding against **every single row**:

```sql
-- This is O(n) — checks every row!
SELECT *, cosine_similarity(embedding, $1) AS score 
FROM document_chunks 
ORDER BY score DESC 
LIMIT 5;
```

With 1 million chunks, each with 1536 dimensions, this is **very slow** (scanning 1M × 1536 floats per query).

### What Vector Databases Add

Vector databases use **specialized indexes** (like HNSW — Hierarchical Navigable Small World graphs) that make similarity search **fast**:

```
Regular SQL scan:    O(n)           → 1M rows = slow
Vector DB with HNSW: O(log n)      → 1M rows = fast
```

### Backend Analogy

```
Regular SQL without index:    SELECT * FROM users WHERE email = '...'  → Full table scan
Regular SQL with B-tree index: SELECT * FROM users WHERE email = '...'  → Index lookup

Regular DB without vector index: similarity_search(embedding)  → Full table scan
Vector DB with HNSW index:       similarity_search(embedding)  → Approximate nearest neighbor
```

Vector databases are to embeddings what B-tree indexes are to SQL columns — they make searches fast.

---

## 9.4 SQL vs Full-Text Search vs Vector Database

| Aspect | SQL Database | Full-Text Search | Vector Database |
|--------|-------------|-----------------|-----------------|
| **Search type** | Exact match, range | Keyword + stemming | Semantic similarity |
| **Query** | `WHERE x = 'y'` | `WHERE ts @@ query` | `ORDER BY distance(v1, v2)` |
| **Understands meaning** | ❌ No | ❌ No (keywords only) | ✅ Yes |
| **Handles synonyms** | ❌ No | ⚠️ Limited | ✅ Yes |
| **Handles typos** | ❌ No | ⚠️ With fuzzy search | ✅ Naturally (embeddings are robust) |
| **Multilingual** | ❌ No | ⚠️ Language-specific | ✅ With multilingual models |
| **Best for** | Structured data | Text search | Meaning-based search |
| **Example** | "Find user with ID 42" | "Find docs containing 'refund'" | "Find docs about getting money back" |

### They're Complementary, Not Competing

In a production RAG system, you might use ALL three:

```
SQL Database:     Store user accounts, document metadata, audit logs
Full-Text Search: Optional — pre-filter before vector search
Vector Database:  Store and search document embeddings
```

> 💡 **A vector database doesn't replace your regular database.** It supplements it for AI-powered search.

---

## 9.5 Vector Database Options (Beginner-Friendly)

Let's look at your options, ranked from easiest to most production-ready.

### Option 1: In-Memory (Simplest — For Learning)

No database at all — store embeddings in a `List<float[]>` and do brute-force search.

```csharp
public class InMemoryVectorStore
{
    private readonly List<(string Id, string Text, float[] Embedding)> _items = new();

    public void Add(string id, string text, float[] embedding)
    {
        _items.Add((id, text, embedding));
    }

    public List<(string Text, float Score)> Search(float[] query, int topK = 5)
    {
        return _items
            .Select(item => (item.Text, Score: CosineSimilarity(query, item.Embedding)))
            .OrderByDescending(x => x.Score)
            .Take(topK)
            .ToList();
    }

    private static float CosineSimilarity(float[] a, float[] b)
    {
        float dot = 0, normA = 0, normB = 0;
        for (int i = 0; i < a.Length; i++)
        {
            dot += a[i] * b[i];
            normA += a[i] * a[i];
            normB += b[i] * b[i];
        }
        return dot / (MathF.Sqrt(normA) * MathF.Sqrt(normB));
    }
}
```

**When to use**: Learning, prototyping, < 1,000 chunks.

### Option 2: PostgreSQL + pgvector (Recommended Starting Point)

If you already know PostgreSQL, **pgvector** adds vector support to it. One database for everything.

```bash
# Docker — easiest way to get pgvector
docker run -d \
  --name pgvector \
  -p 5432:5432 \
  -e POSTGRES_PASSWORD=postgres \
  pgvector/pgvector:pg16
```

```sql
-- Enable the extension
CREATE EXTENSION IF NOT EXISTS vector;

-- Create table with vector column
CREATE TABLE document_chunks (
    id SERIAL PRIMARY KEY,
    document_id VARCHAR(255),
    chunk_text TEXT NOT NULL,
    embedding vector(1536),            -- 1536-dimensional vector
    metadata JSONB,
    created_at TIMESTAMP DEFAULT NOW()
);

-- Create an index for fast similarity search
CREATE INDEX ON document_chunks 
USING hnsw (embedding vector_cosine_ops);  -- HNSW index for cosine similarity

-- Insert a chunk
INSERT INTO document_chunks (document_id, chunk_text, embedding, metadata)
VALUES (
    'handbook-001',
    'Employees receive 22 days of paid vacation per year.',
    '[0.23, -0.45, 0.87, ...]',  -- 1536 values
    '{"source": "employee-handbook.pdf", "page": 12}'
);

-- Search by similarity
SELECT chunk_text, 
       1 - (embedding <=> '[0.21, -0.43, 0.85, ...]') AS similarity
FROM document_chunks
ORDER BY embedding <=> '[0.21, -0.43, 0.85, ...]'  -- <=> is cosine distance
LIMIT 5;
```

### Using pgvector from C#

```bash
# Install NuGet packages
dotnet add package Npgsql
dotnet add package Pgvector         # pgvector support for .NET
dotnet add package Pgvector.Npgsql  # Npgsql integration
```

```csharp
using Npgsql;
using Pgvector;
using Pgvector.Npgsql;

// ─── Setup connection ───
var dataSource = new NpgsqlDataSourceBuilder(
    "Host=localhost;Database=ragdb;Username=postgres;Password=postgres")
    .UseVector()  // Enable pgvector support
    .Build();

await using var connection = await dataSource.OpenConnectionAsync();

// ─── Create table ───
await using (var cmd = new NpgsqlCommand("""
    CREATE EXTENSION IF NOT EXISTS vector;
    CREATE TABLE IF NOT EXISTS chunks (
        id SERIAL PRIMARY KEY,
        text TEXT NOT NULL,
        embedding vector(1536),
        source VARCHAR(255),
        created_at TIMESTAMP DEFAULT NOW()
    );
    CREATE INDEX IF NOT EXISTS chunks_embedding_idx 
    ON chunks USING hnsw (embedding vector_cosine_ops);
    """, connection))
{
    await cmd.ExecuteNonQueryAsync();
}

// ─── Insert a chunk ───
public async Task InsertChunkAsync(NpgsqlConnection conn, string text, 
    float[] embedding, string source)
{
    await using var cmd = new NpgsqlCommand("""
        INSERT INTO chunks (text, embedding, source) 
        VALUES ($1, $2, $3)
        """, conn);
    
    cmd.Parameters.AddWithValue(text);
    cmd.Parameters.AddWithValue(new Vector(embedding));  // Pgvector type
    cmd.Parameters.AddWithValue(source);
    
    await cmd.ExecuteNonQueryAsync();
}

// ─── Search for similar chunks ───
public async Task<List<(string Text, float Score)>> SearchAsync(
    NpgsqlConnection conn, float[] queryEmbedding, int topK = 5)
{
    await using var cmd = new NpgsqlCommand("""
        SELECT text, 1 - (embedding <=> $1) AS similarity
        FROM chunks
        ORDER BY embedding <=> $1
        LIMIT $2
        """, conn);
    
    cmd.Parameters.AddWithValue(new Vector(queryEmbedding));
    cmd.Parameters.AddWithValue(topK);
    
    var results = new List<(string Text, float Score)>();
    await using var reader = await cmd.ExecuteReaderAsync();
    while (await reader.ReadAsync())
    {
        results.Add((reader.GetString(0), reader.GetFloat(1)));
    }
    return results;
}
```

**When to use**: Already using PostgreSQL, small-to-medium scale (< 1M vectors), want one database for everything.

### Option 3: Qdrant (Dedicated Vector Database)

Qdrant is a purpose-built vector database — fast, feature-rich, and easy to set up.

```bash
# Run Qdrant in Docker
docker run -d \
  --name qdrant \
  -p 6333:6333 \
  -p 6334:6334 \
  -v qdrant-data:/qdrant/storage \
  qdrant/qdrant
```

```bash
# Install NuGet package
dotnet add package Qdrant.Client
```

```csharp
using Qdrant.Client;
using Qdrant.Client.Grpc;

// ─── Connect to Qdrant ───
var qdrantClient = new QdrantClient("localhost", 6334);  // gRPC port

// ─── Create a collection (like a table) ───
await qdrantClient.CreateCollectionAsync(
    collectionName: "company-docs",
    vectorsConfig: new VectorParams
    {
        Size = 1536,                        // Embedding dimensions
        Distance = Distance.Cosine          // Similarity metric
    }
);

// ─── Insert vectors (points) ───
var points = new List<PointStruct>
{
    new PointStruct
    {
        Id = 1,
        Vectors = new float[] { 0.23f, -0.45f, 0.87f, /* ... 1536 values */ },
        Payload =
        {
            ["text"] = "Employees receive 22 days of paid vacation per year.",
            ["source"] = "employee-handbook.pdf",
            ["page"] = 12
        }
    }
};

await qdrantClient.UpsertAsync("company-docs", points);

// ─── Search ───
var searchResults = await qdrantClient.SearchAsync(
    collectionName: "company-docs",
    vector: queryEmbedding,    // Your query embedding
    limit: 5,                  // Top 5 results
    scoreThreshold: 0.7f       // Minimum similarity score
);

foreach (var result in searchResults)
{
    Console.WriteLine($"Score: {result.Score}");
    Console.WriteLine($"Text: {result.Payload["text"].StringValue}");
}
```

**When to use**: Need dedicated vector search performance, millions of vectors, advanced filtering.

### Option 4: Pinecone (Fully Managed Cloud)

Pinecone is a cloud-hosted vector database — zero infrastructure to manage.

```bash
dotnet add package Pinecone.NET
```

```csharp
using Pinecone;

// ─── Connect ───
var pinecone = new PineconeClient("your-api-key");
var index = pinecone.GetIndex("company-docs");

// ─── Upsert vectors ───
await index.UpsertAsync(new[]
{
    new Vector
    {
        Id = "chunk-001",
        Values = embedding,  // float[]
        Metadata = new MetadataMap
        {
            ["text"] = "Employees receive 22 days of paid vacation.",
            ["source"] = "employee-handbook.pdf"
        }
    }
});

// ─── Search ───
var results = await index.QueryAsync(new QueryRequest
{
    Vector = queryEmbedding,
    TopK = 5,
    IncludeMetadata = true
});

foreach (var match in results.Matches)
{
    Console.WriteLine($"Score: {match.Score} | {match.Metadata["text"]}");
}
```

**When to use**: Don't want to manage infrastructure, cloud-native, free tier for learning.

### Option 5: Chroma (Embedded — Great for Prototyping)

Chroma runs embedded in your process — like SQLite for vectors.

```bash
# Run Chroma server
docker run -d --name chroma -p 8000:8000 chromadb/chroma

# Or use the embedded Python client (less common in C#)
```

**When to use**: Quick prototyping, embedded scenarios.

---

## 9.6 Choosing a Vector Database

| Database | Setup Difficulty | Scale | Cost | Best For |
|----------|-----------------|-------|------|----------|
| **In-Memory** | None | < 1K vectors | Free | Learning |
| **pgvector** | Easy (if you know PostgreSQL) | < 1M vectors | Free (self-hosted) | Already using PostgreSQL |
| **Qdrant** | Easy (Docker) | Millions | Free (self-hosted) | Production vector search |
| **Pinecone** | Easiest (SaaS) | Millions | Free tier, then $$ | Zero-ops cloud |
| **Chroma** | Easy (Docker) | < 100K | Free | Prototyping |
| **AWS OpenSearch** | Moderate | Millions | $$ | AWS-native |
| **Azure AI Search** | Moderate | Millions | $$ | Azure-native |

### My Recommendation for Learning

```
Start here:                  In-Memory (Part 11)
              ↓
Move to:                     pgvector (Parts 12-13)
              ↓
Production (AWS):            OpenSearch or pgvector on RDS
Production (Azure):          Azure AI Search
```

---

## 9.7 Embedding Dimensions — What They Mean

Different embedding models produce different-sized vectors:

| Model | Dimensions | Size per Vector | Notes |
|-------|-----------|----------------|-------|
| text-embedding-3-small | 1536 | ~6 KB | Good balance |
| text-embedding-3-large | 3072 | ~12 KB | Higher quality, more storage |
| Amazon Titan Embed V2 | 1024 | ~4 KB | AWS-native |
| nomic-embed-text | 768 | ~3 KB | Good local option |
| all-MiniLM-L6-v2 | 384 | ~1.5 KB | Smallest, fastest |

### Storage Math

```
1 million chunks × 1536 dimensions × 4 bytes per float = ~6 GB
1 million chunks × 384 dimensions × 4 bytes per float  = ~1.5 GB
```

Plus text storage, metadata, and index overhead.

> ⚠️ **Important**: You must use the **same embedding model** for both indexing and searching. You can't embed documents with OpenAI and search with Titan — the vectors are in different "spaces."

---

## 9.8 Metadata Filtering

One powerful feature of vector databases is **combining vector search with metadata filters**:

```csharp
// "Find chunks about refunds, but only from HR documents uploaded this year"

// Qdrant example with filters
var results = await qdrantClient.SearchAsync(
    collectionName: "company-docs",
    vector: queryEmbedding,
    limit: 5,
    filter: new Filter
    {
        Must = new List<Condition>
        {
            new Condition 
            { 
                Field = new FieldCondition
                {
                    Key = "department",
                    Match = new Match { Keyword = "HR" }
                }
            },
            new Condition
            {
                Field = new FieldCondition
                {
                    Key = "year",
                    Range = new Range { Gte = 2024 }
                }
            }
        }
    }
);
```

```sql
-- pgvector equivalent
SELECT text, 1 - (embedding <=> $1) AS similarity
FROM chunks
WHERE source_department = 'HR' 
  AND created_at >= '2024-01-01'
ORDER BY embedding <=> $1
LIMIT 5;
```

### Backend Analogy

Metadata filtering is like **adding WHERE clauses to your vector search**. Vector similarity is the `ORDER BY`, and metadata filters are the `WHERE`.

---

## 9.9 Complete pgvector RAG Service

Here's a production-ready service class that wraps pgvector operations:

```csharp
public interface IVectorStoreService
{
    Task StoreChunkAsync(string documentId, string text, float[] embedding, 
        Dictionary<string, string>? metadata = null);
    Task<List<SearchResult>> SearchAsync(float[] queryEmbedding, int topK = 5, 
        float minScore = 0.7f);
    Task DeleteDocumentAsync(string documentId);
}

public class SearchResult
{
    public string Text { get; set; } = string.Empty;
    public float Score { get; set; }
    public string DocumentId { get; set; } = string.Empty;
    public Dictionary<string, string> Metadata { get; set; } = new();
}

public class PgVectorStoreService : IVectorStoreService
{
    private readonly NpgsqlDataSource _dataSource;
    private readonly ILogger<PgVectorStoreService> _logger;

    public PgVectorStoreService(NpgsqlDataSource dataSource, 
        ILogger<PgVectorStoreService> logger)
    {
        _dataSource = dataSource;
        _logger = logger;
    }

    public async Task InitializeAsync()
    {
        await using var conn = await _dataSource.OpenConnectionAsync();
        await using var cmd = new NpgsqlCommand("""
            CREATE EXTENSION IF NOT EXISTS vector;
            CREATE TABLE IF NOT EXISTS document_chunks (
                id SERIAL PRIMARY KEY,
                document_id VARCHAR(255) NOT NULL,
                chunk_text TEXT NOT NULL,
                embedding vector(1536),
                metadata JSONB DEFAULT '{}',
                created_at TIMESTAMP DEFAULT NOW()
            );
            CREATE INDEX IF NOT EXISTS idx_chunks_embedding 
                ON document_chunks USING hnsw (embedding vector_cosine_ops);
            CREATE INDEX IF NOT EXISTS idx_chunks_document_id 
                ON document_chunks (document_id);
            """, conn);
        await cmd.ExecuteNonQueryAsync();
        _logger.LogInformation("Vector store initialized");
    }

    public async Task StoreChunkAsync(string documentId, string text, 
        float[] embedding, Dictionary<string, string>? metadata = null)
    {
        await using var conn = await _dataSource.OpenConnectionAsync();
        await using var cmd = new NpgsqlCommand("""
            INSERT INTO document_chunks (document_id, chunk_text, embedding, metadata)
            VALUES ($1, $2, $3, $4::jsonb)
            """, conn);

        cmd.Parameters.AddWithValue(documentId);
        cmd.Parameters.AddWithValue(text);
        cmd.Parameters.AddWithValue(new Vector(embedding));
        cmd.Parameters.AddWithValue(
            JsonSerializer.Serialize(metadata ?? new Dictionary<string, string>()));

        await cmd.ExecuteNonQueryAsync();
    }

    public async Task<List<SearchResult>> SearchAsync(float[] queryEmbedding, 
        int topK = 5, float minScore = 0.7f)
    {
        await using var conn = await _dataSource.OpenConnectionAsync();
        await using var cmd = new NpgsqlCommand("""
            SELECT chunk_text, document_id, metadata,
                   1 - (embedding <=> $1) AS similarity
            FROM document_chunks
            WHERE 1 - (embedding <=> $1) >= $3
            ORDER BY embedding <=> $1
            LIMIT $2
            """, conn);

        cmd.Parameters.AddWithValue(new Vector(queryEmbedding));
        cmd.Parameters.AddWithValue(topK);
        cmd.Parameters.AddWithValue((double)minScore);

        var results = new List<SearchResult>();
        await using var reader = await cmd.ExecuteReaderAsync();
        while (await reader.ReadAsync())
        {
            results.Add(new SearchResult
            {
                Text = reader.GetString(0),
                DocumentId = reader.GetString(1),
                Metadata = JsonSerializer.Deserialize<Dictionary<string, string>>(
                    reader.GetString(2)) ?? new(),
                Score = reader.GetFloat(3)
            });
        }

        _logger.LogDebug("Vector search returned {Count} results", results.Count);
        return results;
    }

    public async Task DeleteDocumentAsync(string documentId)
    {
        await using var conn = await _dataSource.OpenConnectionAsync();
        await using var cmd = new NpgsqlCommand("""
            DELETE FROM document_chunks WHERE document_id = $1
            """, conn);
        cmd.Parameters.AddWithValue(documentId);
        var deleted = await cmd.ExecuteNonQueryAsync();
        _logger.LogInformation("Deleted {Count} chunks for document {DocumentId}", 
            deleted, documentId);
    }
}
```

---

## 9.10 Exercises

### Exercise 1: Run pgvector
Start a pgvector container using Docker. Create the table, insert 5 sample chunks with fake embeddings (arrays of random floats), and run a similarity search.

### Exercise 2: Compare Search Methods
Using the same set of 10 documents:
1. Search using SQL `LIKE '%keyword%'`
2. Search using embedding similarity

Ask the question "Am I allowed to work from a different country?" and compare which method finds the remote work policy better.

### Exercise 3: Metadata Filtering
Add metadata (department, year) to your chunks. Write a query that combines:
- Vector similarity (find semantically related chunks)
- Metadata filter (only from the "HR" department)

---

> **Next**: [Part 10 — Chunking Strategy](Part-10_Chunking-Strategy.md) — where we learn how to split documents effectively.
