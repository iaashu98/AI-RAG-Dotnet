# Part 3 — The Architecture of a RAG System

> **Goal**: Understand the full end-to-end architecture of a RAG system — what each component does, where it runs, and how data flows through the system.

---

## 3.1 The Complete RAG Architecture

A RAG system has two main pipelines:

1. **Ingestion Pipeline** — Process documents once (or periodically)
2. **Query Pipeline** — Handle user questions in real-time

Let's look at each one in detail.

---

## 3.2 The Ingestion Pipeline (Offline)

This is the "data preparation" phase. It runs when you add or update documents — not on every user query.

### Flow Diagram

```
┌──────────────────────────────────────────────────────────────────┐
│                    INGESTION PIPELINE                            │
├──────────────────────────────────────────────────────────────────┤
│                                                                  │
│  ┌─────────┐    ┌──────────┐    ┌──────────┐    ┌────────────┐ │
│  │ Document │───▶│  Parser  │───▶│ Chunker  │───▶│ Embedding  │ │
│  │ Source   │    │          │    │          │    │   Model    │ │
│  │          │    │ PDF→Text │    │ Split    │    │            │ │
│  │ PDF,DOCX │    │ HTML→Text│    │ into     │    │ Text→      │ │
│  │ TXT,HTML │    │ MD→Text  │    │ chunks   │    │ Vectors    │ │
│  └─────────┘    └──────────┘    └──────────┘    └─────┬──────┘ │
│                                                       │         │
│                                              ┌────────▼───────┐ │
│                                              │  Vector        │ │
│                                              │  Database      │ │
│                                              │                │ │
│                                              │ Store:         │ │
│                                              │ - Chunk text   │ │
│                                              │ - Embedding    │ │
│                                              │ - Metadata     │ │
│                                              └────────────────┘ │
└──────────────────────────────────────────────────────────────────┘
```

### Step-by-Step Breakdown

| Step | Component | What It Does | Backend Equivalent |
|------|-----------|-------------|-------------------|
| 1 | **Document Source** | Reads raw documents (PDF, Word, HTML, TXT) | File storage / S3 / Blob Storage |
| 2 | **Parser** | Extracts plain text from documents | Deserialization / data transformation |
| 3 | **Chunker** | Splits text into smaller pieces (300-1000 tokens) | Data partitioning / sharding |
| 4 | **Embedding Model** | Converts each chunk to a vector of numbers | Indexing / hashing |
| 5 | **Vector Database** | Stores chunks + their embedding vectors | Database with specialized index |

### What Gets Stored

For each chunk, you store:

```json
{
  "id": "doc-001-chunk-003",
  "text": "Employees receive 22 days of paid vacation per year. Unused days can be carried over up to a maximum of 5 days...",
  "embedding": [0.23, -0.45, 0.87, 0.12, ..., 0.34],
  "metadata": {
    "source": "employee-handbook.pdf",
    "page": 12,
    "section": "5.2 Vacation Policy",
    "created_at": "2024-01-15",
    "chunk_index": 3
  }
}
```

### In C# Terms

```csharp
public class DocumentChunk
{
    public string Id { get; set; }
    public string Text { get; set; }
    public float[] Embedding { get; set; }  // The vector (e.g., 1536 dimensions)
    public ChunkMetadata Metadata { get; set; }
}

public class ChunkMetadata
{
    public string SourceFile { get; set; }
    public int PageNumber { get; set; }
    public string Section { get; set; }
    public DateTime CreatedAt { get; set; }
    public int ChunkIndex { get; set; }
}
```

> 💡 **Metadata is crucial.** It lets you filter searches ("only search in HR documents"), show citations ("Answer from page 12 of Employee Handbook"), and manage document versions.

---

## 3.3 The Query Pipeline (Online)

This is what runs every time a user asks a question.

### Flow Diagram

```
┌──────────────────────────────────────────────────────────────────────────┐
│                         QUERY PIPELINE                                   │
├──────────────────────────────────────────────────────────────────────────┤
│                                                                          │
│  ┌─────────┐    ┌──────────┐    ┌──────────┐    ┌────────────────────┐  │
│  │  User   │───▶│ Embed    │───▶│ Vector   │───▶│  Prompt Builder    │  │
│  │ Question│    │ the      │    │ Search   │    │                    │  │
│  │         │    │ question │    │          │    │ System: "Use only  │  │
│  │ "How    │    │          │    │ Find top │    │  the context below"│  │
│  │  many   │    │ Text→    │    │ K most   │    │ Context: [chunks]  │  │
│  │  PTO    │    │ Vector   │    │ similar  │    │ Question: [user Q] │  │
│  │  days?" │    │          │    │ chunks   │    │                    │  │
│  └─────────┘    └──────────┘    └──────────┘    └────────┬───────────┘  │
│                                                          │               │
│                                                 ┌────────▼───────────┐   │
│                                                 │       LLM         │   │
│                                                 │                   │   │
│  ┌──────────────────────────────┐               │  Generate answer  │   │
│  │       Response               │◀──────────────│  from context     │   │
│  │                              │               │  + question       │   │
│  │  "You receive 22 days of    │               │                   │   │
│  │   paid vacation per year..."│               │  Temperature: 0.1 │   │
│  └──────────────────────────────┘               └───────────────────┘   │
│                                                                          │
└──────────────────────────────────────────────────────────────────────────┘
```

### Step-by-Step Breakdown

| Step | Component | What It Does | Latency |
|------|-----------|-------------|---------|
| 1 | **Receive Question** | User sends a natural language question | ~0ms |
| 2 | **Embed Question** | Convert question to embedding vector | ~100-300ms |
| 3 | **Vector Search** | Find top-K most similar chunks | ~50-200ms |
| 4 | **Build Prompt** | Combine instructions + chunks + question | ~0ms |
| 5 | **LLM Call** | Send prompt, receive generated answer | ~1-5 seconds |
| 6 | **Return Response** | Send answer to user | ~0ms |

Total end-to-end: **~2-6 seconds** (depending on model and configuration).

### In C# Terms

```csharp
public class RagQueryService
{
    private readonly IEmbeddingService _embeddingService;
    private readonly IVectorStore _vectorStore;
    private readonly IChatCompletionService _llm;

    public async Task<RagResponse> AskAsync(string question)
    {
        // Step 1: Embed the question
        var questionEmbedding = await _embeddingService.EmbedAsync(question);

        // Step 2: Search for relevant chunks
        var relevantChunks = await _vectorStore.SearchSimilarAsync(
            questionEmbedding,
            topK: 5,
            minScore: 0.7f
        );

        // Step 3: Build the prompt
        var context = string.Join("\n\n", relevantChunks.Select(c => c.Text));
        var prompt = BuildPrompt(question, context);

        // Step 4: Get LLM response
        var answer = await _llm.GetChatMessageContentAsync(prompt);

        // Step 5: Return with sources
        return new RagResponse
        {
            Answer = answer.Content,
            Sources = relevantChunks.Select(c => c.Metadata.SourceFile).Distinct().ToList(),
            Confidence = relevantChunks.Average(c => c.Score)
        };
    }

    private string BuildPrompt(string question, string context)
    {
        return $"""
            You are a helpful assistant. Answer the question using ONLY the provided context.
            If the answer is not in the context, say "I don't have enough information to answer that."
            
            Context:
            {context}
            
            Question: {question}
            
            Answer:
            """;
    }
}
```

---

## 3.4 The Combined Architecture

Here's how both pipelines connect to form the complete system:

```
┌─────────────────────────────────────────────────────────────────────────┐
│                        COMPLETE RAG SYSTEM                              │
├─────────────────────────────────────────────────────────────────────────┤
│                                                                         │
│  ╔═══════════════════════════════════════════════════════════════════╗   │
│  ║  INGESTION PIPELINE (Offline / Background Job)                   ║   │
│  ║                                                                   ║   │
│  ║  Document Store    Parser    Chunker    Embedding Model           ║   │
│  ║  (S3/Blob)  ──▶  (Extract) ──▶ (Split) ──▶ (Vectorize)          ║   │
│  ║                                                │                  ║   │
│  ╚════════════════════════════════════════════════│══════════════════╝   │
│                                                   │                      │
│                                                   ▼                      │
│                                        ┌──────────────────┐              │
│                                        │  VECTOR DATABASE  │              │
│                                        │  (pgvector /      │              │
│                                        │   Qdrant /        │              │
│                                        │   Pinecone)       │              │
│                                        └──────────────────┘              │
│                                                   ▲                      │
│                                                   │                      │
│  ╔════════════════════════════════════════════════│══════════════════╗   │
│  ║  QUERY PIPELINE (Online / Per Request)         │                  ║   │
│  ║                                                │                  ║   │
│  ║  User ──▶ Embed Query ──▶ Vector Search ───────┘                  ║   │
│  ║  Question                      │                                  ║   │
│  ║                                ▼                                  ║   │
│  ║                         Prompt Builder ──▶ LLM ──▶ Response       ║   │
│  ║                                                                   ║   │
│  ╚═══════════════════════════════════════════════════════════════════╝   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 3.5 Component Ownership — Where Does Each Part Run?

This is important for deployment architecture. Let's map each component to the service that runs it.

### Clean Architecture Mapping

```
┌────────────────────────────────────────────────────────────┐
│                    PRESENTATION LAYER                       │
│  ┌──────────────────────────────────────────────────────┐  │
│  │  ASP.NET Core Web API                                │  │
│  │  - POST /api/documents/upload                        │  │
│  │  - POST /api/questions/ask                           │  │
│  │  - GET  /api/documents                               │  │
│  └──────────────────────────────────────────────────────┘  │
├────────────────────────────────────────────────────────────┤
│                   APPLICATION LAYER                        │
│  ┌──────────────────────────────────────────────────────┐  │
│  │  Services / Use Cases                                │  │
│  │  - DocumentIngestionService                          │  │
│  │  - RagQueryService                                   │  │
│  │  - PromptBuilderService                              │  │
│  └──────────────────────────────────────────────────────┘  │
├────────────────────────────────────────────────────────────┤
│                    DOMAIN LAYER                            │
│  ┌──────────────────────────────────────────────────────┐  │
│  │  Models / Entities                                   │  │
│  │  - Document, DocumentChunk, ChunkMetadata            │  │
│  │  - Embedding, SearchResult                           │  │
│  └──────────────────────────────────────────────────────┘  │
├────────────────────────────────────────────────────────────┤
│                 INFRASTRUCTURE LAYER                       │
│  ┌─────────────────┐  ┌──────────────┐  ┌──────────────┐  │
│  │  Vector DB       │  │ LLM Client   │  │ File Storage │  │
│  │  (pgvector)      │  │ (OpenAI /    │  │ (S3 / Blob)  │  │
│  │                  │  │  Bedrock /   │  │              │  │
│  │                  │  │  Ollama)     │  │              │  │
│  └─────────────────┘  └──────────────┘  └──────────────┘  │
│  ┌─────────────────┐  ┌──────────────┐                     │
│  │  Embedding       │  │ Doc Parser   │                     │
│  │  Service         │  │ (PDF, HTML)  │                     │
│  └─────────────────┘  └──────────────┘                     │
└────────────────────────────────────────────────────────────┘
```

### Which Layer Owns What

| Component | Layer | Runs Where | Notes |
|-----------|-------|-----------|-------|
| API Controllers | Presentation | Your API server (ECS/Container App) | HTTP endpoints |
| Ingestion Service | Application | Background worker or triggered job | Can be async (queue-based) |
| Query Service | Application | API server (handles requests) | Synchronous per request |
| Prompt Builder | Application | API server | Pure logic, no I/O |
| Document Models | Domain | Shared across layers | POCOs/Records |
| Vector Database | Infrastructure | Managed service or container | pgvector, Qdrant, etc. |
| LLM Client | Infrastructure | External API call | OpenAI, Bedrock, Ollama |
| File Storage | Infrastructure | Cloud storage | S3, Azure Blob |
| Embedding Service | Infrastructure | External API or local model | Same or different from LLM |
| Document Parser | Infrastructure | API server or worker | PDF/HTML parsing libraries |

---

## 3.6 Data Flow — The Complete Picture

Let's trace the data through the entire system for both pipelines.

### Ingestion Flow (When a document is uploaded)

```
1. Admin uploads "employee-handbook.pdf" via POST /api/documents/upload
                    │
                    ▼
2. File saved to S3/Blob Storage
   Key: documents/employee-handbook.pdf
                    │
                    ▼
3. Parser extracts text
   Input:  PDF binary
   Output: "Chapter 1: Introduction\nOur company was founded..."
                    │
                    ▼
4. Chunker splits text
   Input:  Full text (50,000 words)
   Output: 150 chunks of ~300 words each
                    │
                    ▼
5. Embedding model processes each chunk
   Input:  "Employees receive 22 days of paid vacation..."
   Output: [0.23, -0.45, 0.87, ...] (1536 floats)
                    │
                    ▼
6. Vector DB stores each chunk
   Stored: { id, text, embedding, metadata }
   Total:  150 records inserted
                    │
                    ▼
7. Return success response
   { "documentId": "doc-001", "chunksCreated": 150, "status": "indexed" }
```

### Query Flow (When a user asks a question)

```
1. User sends POST /api/questions/ask
   Body: { "question": "How many vacation days do I get?" }
                    │
                    ▼
2. Embed the question
   Input:  "How many vacation days do I get?"
   Output: [0.21, -0.43, 0.85, ...] (1536 floats)
                    │
                    ▼
3. Search vector DB for similar chunks
   Query:  question embedding
   Params: topK=5, minScore=0.7
   Result: 5 chunks with similarity scores
     - Chunk 47: "Employees receive 22 days of paid vacation..." (score: 0.91)
     - Chunk 48: "Unused vacation days can be carried over..." (score: 0.85)
     - Chunk 12: "Holiday schedule for the fiscal year..." (score: 0.74)
     - Chunk 49: "Sick leave is separate from vacation..." (score: 0.72)
     - Chunk 3:  "Benefits overview: Health, dental, PTO..." (score: 0.71)
                    │
                    ▼
4. Build prompt
   System: "Answer only from context..."
   Context: [5 chunks concatenated]
   Question: "How many vacation days do I get?"
   Total tokens: ~2,500
                    │
                    ▼
5. Send to LLM
   Model: GPT-4o / Claude / Llama
   Temperature: 0.1
   Max tokens: 500
                    │
                    ▼
6. Receive and return response
   {
     "answer": "According to the Employee Handbook, full-time employees 
                receive 22 days of paid vacation per year. Unused days 
                can be carried over up to 5 days to the next year.",
     "sources": ["employee-handbook.pdf (page 12, Section 5.2)"],
     "confidence": 0.85
   }
```

---

## 3.7 Backend Service Boundaries

If you're thinking about this like a microservices architect:

```
┌─────────────────────────────────────────────────────────────────┐
│                    Service Boundaries                            │
├─────────────────────────────────────────────────────────────────┤
│                                                                 │
│  ┌──────────────────────┐      ┌──────────────────────┐        │
│  │  RAG API Service     │      │  Ingestion Worker    │        │
│  │  (ASP.NET Core)      │      │  (Background Service)│        │
│  │                      │      │                      │        │
│  │  Endpoints:          │      │  Triggered by:       │        │
│  │  - Ask question      │      │  - Upload event      │        │
│  │  - Upload document   │──────│  - Queue message     │        │
│  │  - List documents   │      │  - Scheduled job     │        │
│  │                      │      │                      │        │
│  │  Calls:             │      │  Calls:              │        │
│  │  - Embedding API    │      │  - Document parser   │        │
│  │  - Vector DB        │      │  - Chunker           │        │
│  │  - LLM API          │      │  - Embedding API     │        │
│  └──────────────────────┘      │  - Vector DB         │        │
│                                └──────────────────────┘        │
│                                                                 │
│  ┌──────────────────────┐      ┌──────────────────────┐        │
│  │  External Services   │      │  Storage             │        │
│  │                      │      │                      │        │
│  │  - OpenAI API        │      │  - S3 / Blob Storage │        │
│  │  - AWS Bedrock       │      │  - Vector DB         │        │
│  │  - Ollama (local)    │      │  - PostgreSQL        │        │
│  └──────────────────────┘      └──────────────────────┘        │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘
```

### When to Use One Service vs Two

| Architecture | When to Use | Trade-off |
|--------------|-------------|-----------|
| **Monolith** (API + Ingestion together) | Learning, small projects, < 100 documents | Simpler, but ingestion blocks API |
| **Two Services** (API + Worker) | Production, many documents, async ingestion | More complex, but API stays responsive |

For learning and your first project, start with a **monolith**. You can always split later.

---

## 3.8 Technology Choices at Each Layer

Here's a practical reference for choosing technologies:

### Embedding Models

| Provider | Model | Dimensions | Cost | Best For |
|----------|-------|-----------|------|----------|
| OpenAI | text-embedding-3-small | 1536 | $0.02/1M tokens | Production, high quality |
| OpenAI | text-embedding-3-large | 3072 | $0.13/1M tokens | Highest quality |
| AWS | Titan Embed V2 | 1024 | $0.02/1M tokens | AWS-native architecture |
| Local | all-MiniLM-L6-v2 | 384 | Free | Learning, offline, privacy |
| Local | nomic-embed-text | 768 | Free | Good quality, runs on CPU |

### LLM Models

| Provider | Model | Context Window | Cost | Best For |
|----------|-------|---------------|------|----------|
| OpenAI | GPT-4o | 128K | $$$ | General purpose, high quality |
| OpenAI | GPT-4o-mini | 128K | $ | Cost-sensitive production |
| AWS Bedrock | Claude 3.5 Sonnet | 200K | $$ | AWS-native, long context |
| AWS Bedrock | Llama 3.1 70B | 128K | $$ | Open model on cloud |
| Local | Llama 3.1 8B | 128K | Free | Learning, privacy, offline |
| Local | Gemma 2 9B | 8K | Free | Lightweight local model |

### Vector Databases

| Database | Type | Best For | Cost |
|----------|------|----------|------|
| pgvector (PostgreSQL) | Extension | Already using PostgreSQL, small-medium scale | Free (self-hosted) |
| Qdrant | Dedicated | Production vector search, good performance | Free (self-hosted) |
| Pinecone | Managed | Zero ops, cloud-native | Free tier available |
| Chroma | Embedded | Learning, prototyping | Free |
| AWS OpenSearch | Managed | AWS-native architecture | $$ |
| Azure AI Search | Managed | Azure-native architecture | $$ |

---

## 3.9 Common Architecture Questions

### Q: Do I need a separate embedding model and LLM?

**Yes.** They serve different purposes:
- **Embedding model**: Converts text to vectors (small, fast, cheap)
- **LLM**: Generates human-readable answers (large, slower, expensive)

They can be from different providers. Example: Use Amazon Titan for embeddings + Claude for generation.

### Q: Can I skip the vector database and use a regular database?

**Technically yes**, but it will be slow and bad at semantic search. A vector database is optimized for finding similar vectors quickly using specialized indexes (like HNSW). A regular database doing brute-force cosine similarity on every row would be painfully slow.

**Exception**: If you have < 1,000 chunks, you can start with an in-memory approach or basic PostgreSQL with pgvector.

### Q: Does every chunk need its own embedding?

**Yes.** Each chunk gets its own embedding vector. That's how you find the specific chunks relevant to a question. If you embed an entire document as one vector, you lose the ability to find specific sections.

### Q: How often do I re-ingest documents?

Depends on your use case:
- **Static docs** (policies, manuals): Re-ingest when they change
- **Dynamic docs** (support tickets, logs): Incremental ingestion via background job
- **Versioned docs**: Keep old chunks tagged with version, add new ones

---

## 3.10 Architecture Decision Checklist

Use this when designing your RAG system:

```
□ Where will documents be stored?           → S3 / Blob / Local disk
□ What format are the documents?            → PDF / HTML / Markdown / Mixed
□ Which embedding model?                    → OpenAI / Titan / Local
□ Which vector database?                    → pgvector / Qdrant / Pinecone
□ Which LLM?                               → GPT-4o / Claude / Llama / Gemma
□ Cloud or local models?                    → Cloud / Local / Hybrid
□ How big are the documents?                → Small (<10 pages) / Large (100+ pages)
□ How many documents?                       → < 100 / 100-10K / 10K+
□ How often do documents change?            → Rarely / Weekly / Daily / Real-time
□ Who accesses the system?                  → Single user / Team / Public
□ Latency requirement?                      → < 3s / < 10s / Doesn't matter
□ Privacy requirement?                      → Can send to cloud / Must stay local
```

---

## 3.11 Exercises

### Exercise 1: Draw Your Architecture
Based on the following requirements, choose your components:
- Source: 500 product manuals (PDF)
- Users: Internal support team (20 people)
- Cloud: AWS
- Budget: Moderate

Which embedding model, LLM, vector database, and storage would you choose? Draw it out (or write it as a text diagram).

### Exercise 2: Trace the Data
For the architecture you designed above, trace the data flow for:
1. Uploading a new product manual
2. A support agent asking "How do I reset the XYZ device?"

Write out each step, including which service/component handles it.

### Exercise 3: Identify the Bottleneck
A RAG system takes 15 seconds to respond. Based on these timing measurements, which component is the bottleneck?

```
Embedding question:    200ms
Vector search:         100ms  
Building prompt:        10ms
LLM response:       14,500ms
Returning response:     50ms
```

What could you do to reduce the total time?

---

> **Next**: [Part 4 — C# and Semantic Kernel Introduction](Part-04_Semantic-Kernel-Introduction.md) — where we learn the tool that ties all this together in C#.
