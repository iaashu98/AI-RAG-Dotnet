# Part 20 — Final Cheat Sheet

> **Goal**: A quick-reference guide for everything you need when building RAG systems in C#.

---

## 20.1 Most Common Semantic Kernel APIs

### Building a Kernel

```csharp
using Microsoft.SemanticKernel;
using Microsoft.SemanticKernel.ChatCompletion;
using Microsoft.SemanticKernel.Embeddings;

// ── OpenAI ──
var kernel = Kernel.CreateBuilder()
    .AddOpenAIChatCompletion("gpt-4o-mini", apiKey)
    .AddOpenAITextEmbeddingGeneration("text-embedding-3-small", apiKey)
    .Build();

// ── Azure OpenAI ──
var kernel = Kernel.CreateBuilder()
    .AddAzureOpenAIChatCompletion(deploymentName, endpoint, apiKey)
    .AddAzureOpenAITextEmbeddingGeneration(embDeployment, endpoint, apiKey)
    .Build();

// ── Ollama (Local) ──
var kernel = Kernel.CreateBuilder()
    .AddOpenAIChatCompletion("llama3.1", "local", new Uri("http://localhost:11434"))
    .AddOpenAITextEmbeddingGeneration("nomic-embed-text", "local", new Uri("http://localhost:11434"))
    .Build();
```

### Chat Completion

```csharp
// Simple prompt
var result = await kernel.InvokePromptAsync("Explain SOLID in one paragraph.");

// Chat with history
var chat = kernel.GetRequiredService<IChatCompletionService>();
var history = new ChatHistory("You are a helpful assistant.");
history.AddUserMessage("What is DI?");
var response = await chat.GetChatMessageContentAsync(history);
history.AddAssistantMessage(response.Content!);

// Streaming
await foreach (var chunk in chat.GetStreamingChatMessageContentsAsync(history))
{
    Console.Write(chunk.Content);
}

// With settings
var settings = new OpenAIPromptExecutionSettings
{
    Temperature = 0.1,
    MaxTokens = 500
};
var response = await chat.GetChatMessageContentAsync(history, settings);
```

### Embeddings

```csharp
var embedService = kernel.GetRequiredService<ITextEmbeddingGenerationService>();

// Single embedding
var embedding = await embedService.GenerateEmbeddingAsync("How do I get a refund?");
// Returns: ReadOnlyMemory<float> (1536 dimensions for OpenAI)

// Batch embeddings
var embeddings = await embedService.GenerateEmbeddingsAsync(
    new List<string> { "text 1", "text 2", "text 3" });
```

### Memory (RAG)

```csharp
#pragma warning disable SKEXP0001, SKEXP0010, SKEXP0050

var memory = new MemoryBuilder()
    .WithTextEmbeddingGeneration(embedService)
    .WithMemoryStore(new InMemoryMemoryStore())  // Or QdrantMemoryStore, PostgresMemoryStore
    .Build();

// Save
await memory.SaveInformationAsync("collection", "text content", "unique-id",
    description: "description", additionalMetadata: "key:value;key2:value2");

// Search
await foreach (var result in memory.SearchAsync("collection", "query", limit: 5, minRelevanceScore: 0.7))
{
    Console.WriteLine($"{result.Relevance:P0} — {result.Metadata.Text}");
}

// Delete
await memory.RemoveAsync("collection", "unique-id");
```

### Plugins

```csharp
public class MyPlugin
{
    [KernelFunction, Description("Does something useful")]
    public string MyFunction([Description("The input")] string input)
    {
        return $"Processed: {input}";
    }
}

kernel.Plugins.AddFromObject(new MyPlugin());
```

---

## 20.2 AWS Bedrock Setup Commands

```bash
# ── Configure AWS CLI ──
aws configure
# Enter: Access Key, Secret Key, Region (us-east-1), Output (json)

# ── Enable Model Access ──
# Go to: AWS Console → Amazon Bedrock → Model access → Modify model access
# Enable: Claude 3.5 Sonnet, Claude 3 Haiku, Titan Embed V2, Llama 3.1

# ── Verify Access ──
aws bedrock list-foundation-models \
    --query "modelSummaries[].modelId" \
    --region us-east-1

# ── Test a Model ──
aws bedrock-runtime converse \
    --model-id "anthropic.claude-3-haiku-20240307-v1:0" \
    --messages '[{"role":"user","content":[{"text":"Hello!"}]}]' \
    --region us-east-1

# ── NuGet Packages ──
dotnet add package AWSSDK.BedrockRuntime
dotnet add package AWSSDK.Bedrock
```

### Bedrock Converse API (Recommended)

```csharp
using Amazon.BedrockRuntime;
using Amazon.BedrockRuntime.Model;

var client = new AmazonBedrockRuntimeClient(RegionEndpoint.USEast1);

var response = await client.ConverseAsync(new ConverseRequest
{
    ModelId = "anthropic.claude-3-haiku-20240307-v1:0",
    Messages = new List<Message>
    {
        new Message
        {
            Role = ConversationRole.User,
            Content = new List<ContentBlock> { new ContentBlock { Text = "Hello!" } }
        }
    },
    InferenceConfig = new InferenceConfiguration { MaxTokens = 500, Temperature = 0.1f }
});

var answer = response.Output.Message.Content[0].Text;
```

### Titan Embeddings

```csharp
var requestBody = JsonSerializer.Serialize(new
{
    inputText = "Your text here",
    dimensions = 1024,
    normalize = true
});

var response = await client.InvokeModelAsync(new InvokeModelRequest
{
    ModelId = "amazon.titan-embed-text-v2:0",
    ContentType = "application/json",
    Body = new MemoryStream(Encoding.UTF8.GetBytes(requestBody))
});

var body = await JsonSerializer.DeserializeAsync<JsonElement>(response.Body);
var embedding = body.GetProperty("embedding").EnumerateArray().Select(e => e.GetSingle()).ToArray();
```

---

## 20.3 Local Model Setup Commands

```bash
# ── Install Ollama ──
brew install ollama          # macOS
# Or: curl -fsSL https://ollama.com/install.sh | sh   # Linux

# ── Download Models ──
ollama pull llama3.1         # Chat model (8B, ~4.7 GB)
ollama pull gemma2:2b        # Lighter chat model (~1.6 GB)
ollama pull nomic-embed-text # Embedding model (~274 MB)

# ── Manage Models ──
ollama list                  # List downloaded models
ollama rm model-name         # Delete a model

# ── Run Interactively ──
ollama run llama3.1          # Chat in terminal

# ── Docker ──
docker run -d --name ollama -p 11434:11434 -v ollama-data:/root/.ollama ollama/ollama
docker exec ollama ollama pull llama3.1
docker exec ollama ollama pull nomic-embed-text

# ── Docker Compose (with pgvector) ──
# See Part 8 for full docker-compose.yml
docker compose up -d
```

---

## 20.4 pgvector Quick Reference

```bash
# ── Start pgvector ──
docker run -d --name pgvector -p 5432:5432 \
  -e POSTGRES_PASSWORD=postgres pgvector/pgvector:pg16

# ── NuGet Packages ──
dotnet add package Npgsql
dotnet add package Pgvector
dotnet add package Pgvector.Npgsql
```

```sql
-- Setup
CREATE EXTENSION IF NOT EXISTS vector;

CREATE TABLE document_chunks (
    id SERIAL PRIMARY KEY,
    document_id VARCHAR(255) NOT NULL,
    chunk_text TEXT NOT NULL,
    embedding vector(1536),
    metadata JSONB DEFAULT '{}',
    created_at TIMESTAMP DEFAULT NOW()
);

CREATE INDEX ON document_chunks USING hnsw (embedding vector_cosine_ops);

-- Insert
INSERT INTO document_chunks (document_id, chunk_text, embedding)
VALUES ('doc-1', 'Some text...', '[0.1, 0.2, ...]');

-- Search (cosine similarity)
SELECT chunk_text, 1 - (embedding <=> $1) AS similarity
FROM document_chunks
ORDER BY embedding <=> $1
LIMIT 5;

-- Search with filter
SELECT chunk_text, 1 - (embedding <=> $1) AS similarity
FROM document_chunks
WHERE metadata->>'department' = 'HR'
ORDER BY embedding <=> $1
LIMIT 5;
```

---

## 20.5 Common Mistakes Quick Fix

| Mistake | Quick Fix |
|---------|-----------|
| Chunks too big | Reduce to 300-500 tokens |
| Chunks too small | Increase to 300+ tokens, add overlap |
| No overlap | Add 15-25% overlap between chunks |
| Bad retrieval | Check relevance scores; lower threshold or improve chunks |
| Wrong answer | Inspect the prompt — check what chunks the LLM actually received |
| Hallucination | Add "answer ONLY from context" to system prompt; lower temperature |
| Token overflow | Track token budget; limit context to 3-5 chunks |
| Mixed embedding models | Always use the same model for indexing and searching |
| Slow responses | Cache embeddings; use faster model; reduce context size |
| API errors | Add retry with exponential backoff; handle 429/timeout |

---

## 20.6 Typical RAG Architecture

```
INGESTION (offline):
  Document → Parse → Chunk → Embed → Store in Vector DB

QUERY (per request):
  Question → Embed → Vector Search → Build Prompt → LLM → Response

COMPONENTS:
  ┌─────────────┐  ┌──────────────┐  ┌────────────────┐
  │ Embedding    │  │ Vector DB    │  │ LLM            │
  │ Model        │  │              │  │                │
  │              │  │ pgvector     │  │ GPT-4o-mini    │
  │ text-embed-  │  │ Qdrant       │  │ Claude Haiku   │
  │ 3-small      │  │ Pinecone     │  │ Llama 3.1      │
  └─────────────┘  └──────────────┘  └────────────────┘
```

---

## 20.7 Folder Structure Template

```
MyRagApp/
├── MyRagApp.sln
├── docker-compose.yml
├── src/
│   ├── MyRagApp.Domain/
│   │   ├── Models/
│   │   │   ├── Document.cs
│   │   │   ├── DocumentChunk.cs
│   │   │   └── RagResponse.cs
│   │   └── Interfaces/
│   │       ├── IRagService.cs
│   │       ├── IDocumentParser.cs
│   │       ├── IChunkingService.cs
│   │       └── IVectorStore.cs
│   │
│   ├── MyRagApp.Application/
│   │   ├── Services/
│   │   │   ├── RagQueryService.cs
│   │   │   ├── DocumentIngestionService.cs
│   │   │   └── PromptBuilderService.cs
│   │   └── DTOs/
│   │       ├── AskRequest.cs
│   │       └── AskResponse.cs
│   │
│   ├── MyRagApp.Infrastructure/
│   │   ├── AI/
│   │   │   ├── SemanticKernelConfig.cs
│   │   │   └── BedrockChatService.cs
│   │   ├── Storage/
│   │   │   ├── PgVectorStore.cs
│   │   │   └── S3DocumentStore.cs
│   │   ├── Parsing/
│   │   │   ├── TxtParser.cs
│   │   │   └── PdfParser.cs
│   │   └── DependencyInjection.cs
│   │
│   └── MyRagApp.Api/
│       ├── Controllers/
│       │   ├── DocumentsController.cs
│       │   └── QuestionsController.cs
│       ├── Program.cs
│       ├── appsettings.json
│       └── Dockerfile
│
└── tests/
    ├── MyRagApp.Application.Tests/
    └── MyRagApp.Infrastructure.Tests/
```

---

## 20.8 Key NuGet Packages

| Package | Purpose |
|---------|---------|
| `Microsoft.SemanticKernel` | Core SK + OpenAI connectors |
| `Microsoft.SemanticKernel.Plugins.Memory` | Memory/RAG abstractions |
| `Microsoft.SemanticKernel.Connectors.InMemory` | In-memory vector store |
| `Microsoft.SemanticKernel.Connectors.Qdrant` | Qdrant connector |
| `Microsoft.SemanticKernel.Connectors.Postgres` | pgvector connector |
| `AWSSDK.BedrockRuntime` | AWS Bedrock model invocation |
| `AWSSDK.S3` | AWS S3 storage |
| `Npgsql` | PostgreSQL driver |
| `Pgvector` | pgvector support for .NET |
| `Pgvector.Npgsql` | Npgsql pgvector integration |
| `Qdrant.Client` | Qdrant vector DB client |
| `Microsoft.Extensions.Http.Resilience` | Retry/circuit breaker |

---

## 20.9 Temperature Guide

| Use Case | Temperature | Why |
|----------|------------|-----|
| RAG / Q&A | 0.0 - 0.2 | Factual, consistent answers |
| Summarization | 0.3 - 0.5 | Balanced, clear summaries |
| Creative writing | 0.7 - 1.0 | Varied, creative output |
| Code generation | 0.0 - 0.3 | Deterministic, correct code |

---

## 20.10 Provider Comparison

| Provider | Models | Auth | Best For |
|----------|--------|------|----------|
| **OpenAI** | GPT-4o, GPT-4o-mini | API key | Learning, prototyping |
| **Azure OpenAI** | Same as OpenAI | Managed Identity | Enterprise production |
| **AWS Bedrock** | Claude, Llama, Titan | IAM | AWS-native production |
| **Ollama** | Llama, Gemma, Mistral | None | Local dev, privacy |
| **LM Studio** | Any GGUF model | None | GUI-based local dev |

---

## 20.11 Cosine Similarity Reference

```csharp
public static float CosineSimilarity(ReadOnlySpan<float> a, ReadOnlySpan<float> b)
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
```

| Score Range | Meaning |
|-------------|---------|
| 0.85 - 1.0 | Very similar — strong match |
| 0.70 - 0.85 | Similar — likely relevant |
| 0.50 - 0.70 | Somewhat related |
| 0.0 - 0.50 | Not relevant |

---

## 20.12 RAG Prompt Template

```
SYSTEM:
You are a helpful assistant. Answer questions using ONLY the provided context.
If the answer is not in the context, say "I don't have that information."
Be concise. Use bullet points for lists. Cite your sources.

USER:
Context from documents:

[Source 1: {filename} - {section}]
{chunk_text_1}

[Source 2: {filename} - {section}]
{chunk_text_2}

[Source 3: {filename} - {section}]
{chunk_text_3}

───────────────────
Question: {user_question}
```

---

## 20.13 ASCII Architecture Quick Draw

Use this template for quick architecture sketches:

```
User → [API Gateway] → [API Server] → [Embedding Model]
                                    → [Vector DB] ← (indexed chunks)
                                    → [LLM] → Response

Ingestion:
  [Document Source] → [Parser] → [Chunker] → [Embedding Model] → [Vector DB]
```

---

## 🎉 Congratulations!

You've completed the **AI RAG in C# Handbook**. You now understand:

- ✅ How RAG works end-to-end
- ✅ Core AI concepts mapped to backend engineering
- ✅ Semantic Kernel and its ASP.NET Core parallels
- ✅ OpenAI, AWS Bedrock, and local model integration
- ✅ Embeddings, vector databases, and chunking strategies
- ✅ Building a real RAG application with clean architecture
- ✅ Production concerns: caching, security, cost, observability
- ✅ AWS and Azure cloud deployment

**Your next step**: Build the capstone project from Part 19. Start simple, iterate, and don't be afraid to experiment.

> 💡 The best way to learn AI engineering is the same as regular engineering — **build things, break things, fix things, repeat.**

Good luck! 🚀
