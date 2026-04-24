# Part 13 — Building an API Around the RAG System

> **Goal**: Wrap the RAG system in an ASP.NET Core Web API with proper endpoints, dependency injection, error handling, and response models.

---

## 13.1 What We're Building

We'll create an ASP.NET Core Web API with:

| Endpoint | Method | Purpose |
|----------|--------|---------|
| `POST /api/documents/upload` | Upload | Upload and ingest a document |
| `POST /api/questions/ask` | Ask | Ask a question, get a RAG answer |
| `GET /api/documents` | List | List all ingested documents |
| `DELETE /api/documents/{id}` | Delete | Remove a document and its chunks |
| `GET /api/health` | Health | Health check endpoint |

---

## 13.2 Project Structure

```
PolicyBot.Api/
├── PolicyBot.Api.csproj
├── Program.cs                           ← Application setup and DI
├── appsettings.json
├── Controllers/
│   ├── DocumentsController.cs           ← Document management
│   └── QuestionsController.cs           ← Question answering
├── Services/
│   ├── IRagService.cs                   ← Interface
│   ├── RagService.cs                    ← RAG orchestration
│   ├── IDocumentIngestionService.cs     ← Interface
│   ├── DocumentIngestionService.cs      ← Document processing pipeline
│   ├── IChunkingService.cs              ← Interface
│   └── ChunkingService.cs              ← Text chunking
├── Models/
│   ├── Requests/
│   │   └── AskQuestionRequest.cs
│   ├── Responses/
│   │   ├── AskQuestionResponse.cs
│   │   ├── DocumentResponse.cs
│   │   └── UploadDocumentResponse.cs
│   └── Domain/
│       ├── DocumentRecord.cs
│       └── DocumentChunk.cs
└── Configuration/
    └── AiConfiguration.cs               ← AI service registration
```

---

## 13.3 Request and Response Models

```csharp
// Models/Requests/AskQuestionRequest.cs
namespace PolicyBot.Api.Models.Requests;

public class AskQuestionRequest
{
    /// <summary>The question to ask about the documents</summary>
    public string Question { get; set; } = string.Empty;
    
    /// <summary>Optional: filter by specific document IDs</summary>
    public List<string>? DocumentIds { get; set; }
    
    /// <summary>Number of relevant chunks to retrieve (default: 4)</summary>
    public int TopK { get; set; } = 4;
    
    /// <summary>Minimum relevance score threshold (0.0 - 1.0, default: 0.6)</summary>
    public double MinRelevance { get; set; } = 0.6;
}
```

```csharp
// Models/Responses/AskQuestionResponse.cs
namespace PolicyBot.Api.Models.Responses;

public class AskQuestionResponse
{
    public string Answer { get; set; } = string.Empty;
    public List<SourceInfo> Sources { get; set; } = new();
    public QueryMetadata Metadata { get; set; } = new();
}

public class SourceInfo
{
    public string DocumentId { get; set; } = string.Empty;
    public string FileName { get; set; } = string.Empty;
    public string Section { get; set; } = string.Empty;
    public double Relevance { get; set; }
    public string ChunkPreview { get; set; } = string.Empty;
}

public class QueryMetadata
{
    public int ChunksRetrieved { get; set; }
    public double AverageRelevance { get; set; }
    public long ProcessingTimeMs { get; set; }
    public string ModelUsed { get; set; } = string.Empty;
}
```

```csharp
// Models/Responses/UploadDocumentResponse.cs
namespace PolicyBot.Api.Models.Responses;

public class UploadDocumentResponse
{
    public string DocumentId { get; set; } = string.Empty;
    public string FileName { get; set; } = string.Empty;
    public int ChunksCreated { get; set; }
    public string Status { get; set; } = "indexed";
}
```

```csharp
// Models/Responses/DocumentResponse.cs
namespace PolicyBot.Api.Models.Responses;

public class DocumentResponse
{
    public string DocumentId { get; set; } = string.Empty;
    public string FileName { get; set; } = string.Empty;
    public int ChunkCount { get; set; }
    public DateTime UploadedAt { get; set; }
}
```

---

## 13.4 Service Interfaces

```csharp
// Services/IRagService.cs
namespace PolicyBot.Api.Services;

using PolicyBot.Api.Models.Responses;

public interface IRagService
{
    Task<AskQuestionResponse> AskAsync(string question, int topK = 4, 
        double minRelevance = 0.6, List<string>? documentIds = null);
}
```

```csharp
// Services/IDocumentIngestionService.cs
namespace PolicyBot.Api.Services;

using PolicyBot.Api.Models.Responses;

public interface IDocumentIngestionService
{
    Task<UploadDocumentResponse> IngestAsync(string fileName, Stream content);
    Task<List<DocumentResponse>> ListDocumentsAsync();
    Task<bool> DeleteDocumentAsync(string documentId);
}
```

---

## 13.5 RAG Service Implementation

```csharp
// Services/RagService.cs
namespace PolicyBot.Api.Services;

using System.Diagnostics;
using Microsoft.SemanticKernel.ChatCompletion;
using Microsoft.SemanticKernel.Memory;
using PolicyBot.Api.Models.Responses;

#pragma warning disable SKEXP0001, SKEXP0050

public class RagService : IRagService
{
    private readonly ISemanticTextMemory _memory;
    private readonly IChatCompletionService _chatService;
    private readonly ILogger<RagService> _logger;
    private readonly string _modelId;
    private const string Collection = "documents";

    private const string SystemPrompt = """
        You are a helpful document assistant. Answer questions based ONLY on the 
        provided context. Follow these rules:
        
        1. Only use information from the provided context
        2. If the answer is not in the context, say "I don't have that information 
           in the available documents"
        3. Cite which document the information comes from when possible
        4. Be concise and use bullet points for lists
        5. If the question is ambiguous, acknowledge the ambiguity
        """;

    public RagService(
        ISemanticTextMemory memory,
        IChatCompletionService chatService,
        ILogger<RagService> logger,
        IConfiguration configuration)
    {
        _memory = memory;
        _chatService = chatService;
        _logger = logger;
        _modelId = configuration["AI:ModelId"] ?? "gpt-4o-mini";
    }

    public async Task<AskQuestionResponse> AskAsync(string question, int topK = 4,
        double minRelevance = 0.6, List<string>? documentIds = null)
    {
        var stopwatch = Stopwatch.StartNew();
        
        _logger.LogInformation("Processing question: {Question}", question);

        // Step 1: Search for relevant chunks
        var searchResults = new List<MemoryQueryResult>();
        await foreach (var result in _memory.SearchAsync(
            Collection, question, topK, minRelevance))
        {
            // Optional: filter by document IDs
            if (documentIds != null && documentIds.Count > 0)
            {
                var docId = ExtractDocumentId(result.Metadata.AdditionalMetadata);
                if (!documentIds.Contains(docId))
                    continue;
            }
            searchResults.Add(result);
        }

        _logger.LogInformation("Found {Count} relevant chunks", searchResults.Count);

        if (searchResults.Count == 0)
        {
            return new AskQuestionResponse
            {
                Answer = "I couldn't find relevant information in the available " +
                         "documents to answer your question.",
                Sources = new List<SourceInfo>(),
                Metadata = new QueryMetadata
                {
                    ChunksRetrieved = 0,
                    ProcessingTimeMs = stopwatch.ElapsedMilliseconds,
                    ModelUsed = _modelId
                }
            };
        }

        // Step 2: Build context
        var contextParts = searchResults.Select((r, i) => 
            $"[Source {i + 1}]: {r.Metadata.Text}");
        var context = string.Join("\n\n", contextParts);

        // Step 3: Generate answer
        var chatHistory = new ChatHistory(SystemPrompt);
        chatHistory.AddUserMessage($"""
            Context from documents:
            {context}
            
            Question: {question}
            """);

        var response = await _chatService.GetChatMessageContentAsync(chatHistory);
        stopwatch.Stop();

        // Step 4: Build response
        return new AskQuestionResponse
        {
            Answer = response.Content ?? "Unable to generate answer.",
            Sources = searchResults.Select(r => new SourceInfo
            {
                DocumentId = ExtractDocumentId(r.Metadata.AdditionalMetadata),
                FileName = ExtractMetadata(r.Metadata.AdditionalMetadata, "source"),
                Section = ExtractMetadata(r.Metadata.AdditionalMetadata, "section"),
                Relevance = Math.Round(r.Relevance, 3),
                ChunkPreview = r.Metadata.Text?.Length > 100 
                    ? r.Metadata.Text[..100] + "..." 
                    : r.Metadata.Text ?? ""
            }).ToList(),
            Metadata = new QueryMetadata
            {
                ChunksRetrieved = searchResults.Count,
                AverageRelevance = Math.Round(searchResults.Average(r => r.Relevance), 3),
                ProcessingTimeMs = stopwatch.ElapsedMilliseconds,
                ModelUsed = _modelId
            }
        };
    }

    private string ExtractMetadata(string? metadata, string key)
    {
        if (string.IsNullOrEmpty(metadata)) return "unknown";
        var parts = metadata.Split(';');
        var match = parts.FirstOrDefault(p => p.StartsWith($"{key}:"));
        return match?.Substring(key.Length + 1) ?? "unknown";
    }

    private string ExtractDocumentId(string? metadata)
    {
        return ExtractMetadata(metadata, "documentId");
    }
}
```

---

## 13.6 Document Ingestion Service

```csharp
// Services/DocumentIngestionService.cs
namespace PolicyBot.Api.Services;

using Microsoft.SemanticKernel.Memory;
using PolicyBot.Api.Models.Responses;
using System.Collections.Concurrent;

#pragma warning disable SKEXP0001, SKEXP0050

public class DocumentIngestionService : IDocumentIngestionService
{
    private readonly ISemanticTextMemory _memory;
    private readonly IChunkingService _chunker;
    private readonly ILogger<DocumentIngestionService> _logger;
    private const string Collection = "documents";

    // In production, use a proper database for document metadata
    private static readonly ConcurrentDictionary<string, DocumentMetadata> _documents = new();

    public DocumentIngestionService(
        ISemanticTextMemory memory,
        IChunkingService chunker,
        ILogger<DocumentIngestionService> logger)
    {
        _memory = memory;
        _chunker = chunker;
        _logger = logger;
    }

    public async Task<UploadDocumentResponse> IngestAsync(string fileName, Stream content)
    {
        var documentId = GenerateDocumentId(fileName);
        
        _logger.LogInformation("Ingesting document: {FileName} as {DocumentId}", 
            fileName, documentId);

        // Step 1: Read content
        using var reader = new StreamReader(content);
        var text = await reader.ReadToEndAsync();

        // Step 2: Chunk the document
        var chunks = _chunker.Chunk(text, fileName);
        _logger.LogInformation("Created {Count} chunks for {FileName}", 
            chunks.Count, fileName);

        // Step 3: Save each chunk to memory
        int saved = 0;
        foreach (var (chunkId, chunkText, section, index) in chunks)
        {
            var id = $"{documentId}-{index:D4}";
            await _memory.SaveInformationAsync(
                collection: Collection,
                text: $"[{fileName} - {section}] {chunkText}",
                id: id,
                description: $"{fileName}: {section}",
                additionalMetadata: $"documentId:{documentId};source:{fileName};" +
                                    $"section:{section};chunkIndex:{index}"
            );
            saved++;
        }

        // Step 4: Store document metadata
        _documents[documentId] = new DocumentMetadata
        {
            DocumentId = documentId,
            FileName = fileName,
            ChunkCount = saved,
            UploadedAt = DateTime.UtcNow,
            ChunkIds = chunks.Select((_, i) => $"{documentId}-{i:D4}").ToList()
        };

        _logger.LogInformation("Successfully ingested {FileName}: {Chunks} chunks", 
            fileName, saved);

        return new UploadDocumentResponse
        {
            DocumentId = documentId,
            FileName = fileName,
            ChunksCreated = saved,
            Status = "indexed"
        };
    }

    public Task<List<DocumentResponse>> ListDocumentsAsync()
    {
        var docs = _documents.Values.Select(d => new DocumentResponse
        {
            DocumentId = d.DocumentId,
            FileName = d.FileName,
            ChunkCount = d.ChunkCount,
            UploadedAt = d.UploadedAt
        }).ToList();

        return Task.FromResult(docs);
    }

    public async Task<bool> DeleteDocumentAsync(string documentId)
    {
        if (!_documents.TryRemove(documentId, out var metadata))
            return false;

        foreach (var chunkId in metadata.ChunkIds)
        {
            await _memory.RemoveAsync(Collection, chunkId);
        }

        _logger.LogInformation("Deleted document {DocumentId} ({Chunks} chunks)", 
            documentId, metadata.ChunkIds.Count);
        return true;
    }

    private string GenerateDocumentId(string fileName) =>
        $"doc-{Path.GetFileNameWithoutExtension(fileName)}-{DateTime.UtcNow:yyyyMMddHHmmss}";

    private class DocumentMetadata
    {
        public string DocumentId { get; set; } = string.Empty;
        public string FileName { get; set; } = string.Empty;
        public int ChunkCount { get; set; }
        public DateTime UploadedAt { get; set; }
        public List<string> ChunkIds { get; set; } = new();
    }
}
```

---

## 13.7 Chunking Service Interface and Implementation

```csharp
// Services/IChunkingService.cs
namespace PolicyBot.Api.Services;

public interface IChunkingService
{
    List<(string Id, string Text, string Section, int Index)> Chunk(
        string text, string sourceFileName);
}
```

```csharp
// Services/ChunkingService.cs
namespace PolicyBot.Api.Services;

public class ChunkingService : IChunkingService
{
    private readonly int _maxTokens;
    private readonly int _overlapTokens;

    public ChunkingService(int maxTokens = 400, int overlapTokens = 75)
    {
        _maxTokens = maxTokens;
        _overlapTokens = overlapTokens;
    }

    public List<(string Id, string Text, string Section, int Index)> Chunk(
        string text, string sourceFileName)
    {
        var result = new List<(string, string, string, int)>();
        var paragraphs = text.Split("\n\n", StringSplitOptions.RemoveEmptyEntries);
        
        string currentSection = "General";
        var buffer = new List<string>();
        int bufferTokens = 0;
        int index = 0;

        foreach (var para in paragraphs)
        {
            var trimmed = para.Trim();
            if (string.IsNullOrWhiteSpace(trimmed)) continue;

            // Detect section headers
            if (IsHeader(trimmed))
            {
                if (buffer.Count > 0)
                {
                    result.Add(($"{sourceFileName}-{index}", 
                        string.Join("\n\n", buffer), currentSection, index));
                    index++;
                    buffer.Clear();
                    bufferTokens = 0;
                }
                currentSection = trimmed.TrimEnd('=', '-', '\n').Trim();
                continue;
            }

            int paraTokens = EstimateTokens(trimmed);

            if (bufferTokens + paraTokens > _maxTokens && buffer.Count > 0)
            {
                result.Add(($"{sourceFileName}-{index}",
                    string.Join("\n\n", buffer), currentSection, index));
                index++;
                buffer.Clear();
                bufferTokens = 0;
            }

            buffer.Add(trimmed);
            bufferTokens += paraTokens;
        }

        if (buffer.Count > 0)
        {
            result.Add(($"{sourceFileName}-{index}",
                string.Join("\n\n", buffer), currentSection, index));
        }

        return result;
    }

    private bool IsHeader(string line) =>
        line.All(c => c == '=' || c == '-') ||
        (line.Length < 60 && !line.Contains('.') && line.EndsWith('\n') == false);

    private int EstimateTokens(string text) => (int)Math.Ceiling(text.Length / 4.0);
}
```

---

## 13.8 Controllers

```csharp
// Controllers/QuestionsController.cs
namespace PolicyBot.Api.Controllers;

using Microsoft.AspNetCore.Mvc;
using PolicyBot.Api.Models.Requests;
using PolicyBot.Api.Models.Responses;
using PolicyBot.Api.Services;

[ApiController]
[Route("api/[controller]")]
public class QuestionsController : ControllerBase
{
    private readonly IRagService _ragService;
    private readonly ILogger<QuestionsController> _logger;

    public QuestionsController(IRagService ragService, ILogger<QuestionsController> logger)
    {
        _ragService = ragService;
        _logger = logger;
    }

    /// <summary>Ask a question about uploaded documents</summary>
    [HttpPost("ask")]
    [ProducesResponseType(typeof(AskQuestionResponse), StatusCodes.Status200OK)]
    [ProducesResponseType(StatusCodes.Status400BadRequest)]
    public async Task<IActionResult> Ask([FromBody] AskQuestionRequest request)
    {
        if (string.IsNullOrWhiteSpace(request.Question))
        {
            return BadRequest(new { error = "Question is required." });
        }

        if (request.Question.Length > 1000)
        {
            return BadRequest(new { error = "Question must be under 1000 characters." });
        }

        _logger.LogInformation("Question received: {Question}", request.Question);

        var response = await _ragService.AskAsync(
            request.Question,
            request.TopK,
            request.MinRelevance,
            request.DocumentIds
        );

        return Ok(response);
    }
}
```

```csharp
// Controllers/DocumentsController.cs
namespace PolicyBot.Api.Controllers;

using Microsoft.AspNetCore.Mvc;
using PolicyBot.Api.Services;

[ApiController]
[Route("api/[controller]")]
public class DocumentsController : ControllerBase
{
    private readonly IDocumentIngestionService _ingestionService;
    private readonly ILogger<DocumentsController> _logger;

    public DocumentsController(
        IDocumentIngestionService ingestionService,
        ILogger<DocumentsController> logger)
    {
        _ingestionService = ingestionService;
        _logger = logger;
    }

    /// <summary>Upload and ingest a document</summary>
    [HttpPost("upload")]
    [ProducesResponseType(StatusCodes.Status200OK)]
    [ProducesResponseType(StatusCodes.Status400BadRequest)]
    public async Task<IActionResult> Upload(IFormFile file)
    {
        if (file == null || file.Length == 0)
        {
            return BadRequest(new { error = "No file provided." });
        }

        var allowedExtensions = new[] { ".txt", ".md", ".csv" };
        var extension = Path.GetExtension(file.FileName).ToLowerInvariant();
        if (!allowedExtensions.Contains(extension))
        {
            return BadRequest(new { error = $"File type '{extension}' not supported. " +
                                             $"Allowed: {string.Join(", ", allowedExtensions)}" });
        }

        if (file.Length > 10 * 1024 * 1024) // 10MB limit
        {
            return BadRequest(new { error = "File size exceeds 10MB limit." });
        }

        _logger.LogInformation("Uploading document: {FileName} ({Size} bytes)",
            file.FileName, file.Length);

        using var stream = file.OpenReadStream();
        var response = await _ingestionService.IngestAsync(file.FileName, stream);

        return Ok(response);
    }

    /// <summary>List all ingested documents</summary>
    [HttpGet]
    public async Task<IActionResult> List()
    {
        var documents = await _ingestionService.ListDocumentsAsync();
        return Ok(documents);
    }

    /// <summary>Delete a document and all its chunks</summary>
    [HttpDelete("{documentId}")]
    public async Task<IActionResult> Delete(string documentId)
    {
        var deleted = await _ingestionService.DeleteDocumentAsync(documentId);
        if (!deleted)
        {
            return NotFound(new { error = $"Document '{documentId}' not found." });
        }

        return Ok(new { message = $"Document '{documentId}' deleted successfully." });
    }
}
```

---

## 13.9 Program.cs — Wiring Everything Together

```csharp
// Program.cs
using Microsoft.SemanticKernel;
using Microsoft.SemanticKernel.Memory;
using Microsoft.SemanticKernel.Embeddings;
using Microsoft.SemanticKernel.Connectors.InMemory;
using PolicyBot.Api.Services;

#pragma warning disable SKEXP0001, SKEXP0010, SKEXP0050

var builder = WebApplication.CreateBuilder(args);

// ═══════════════════════════════════════════════════
// AI Services
// ═══════════════════════════════════════════════════
var aiProvider = builder.Configuration["AI:Provider"] ?? "OpenAI";

var kernelBuilder = builder.Services.AddKernel();

if (aiProvider == "Ollama")
{
    kernelBuilder
        .AddOpenAIChatCompletion(
            builder.Configuration["AI:ModelId"] ?? "llama3.1",
            "local",
            new Uri(builder.Configuration["AI:Endpoint"] ?? "http://localhost:11434"))
        .AddOpenAITextEmbeddingGeneration(
            builder.Configuration["AI:EmbeddingModel"] ?? "nomic-embed-text",
            "local",
            new Uri(builder.Configuration["AI:Endpoint"] ?? "http://localhost:11434"));
}
else
{
    var apiKey = builder.Configuration["OpenAI:ApiKey"]
        ?? throw new InvalidOperationException("OpenAI:ApiKey not configured");
    
    kernelBuilder
        .AddOpenAIChatCompletion(
            builder.Configuration["AI:ModelId"] ?? "gpt-4o-mini", apiKey)
        .AddOpenAITextEmbeddingGeneration(
            builder.Configuration["AI:EmbeddingModel"] ?? "text-embedding-3-small", apiKey);
}

// ═══════════════════════════════════════════════════
// Memory Store (swap for production backend)
// ═══════════════════════════════════════════════════
builder.Services.AddSingleton<IMemoryStore, InMemoryMemoryStore>();

builder.Services.AddSingleton<ISemanticTextMemory>(sp =>
{
    var embeddingService = sp.GetRequiredService<ITextEmbeddingGenerationService>();
    var memoryStore = sp.GetRequiredService<IMemoryStore>();
    return new MemoryBuilder()
        .WithTextEmbeddingGeneration(embeddingService)
        .WithMemoryStore(memoryStore)
        .Build();
});

// ═══════════════════════════════════════════════════
// Application Services
// ═══════════════════════════════════════════════════
builder.Services.AddSingleton<IChunkingService>(new ChunkingService(400, 75));
builder.Services.AddScoped<IRagService, RagService>();
builder.Services.AddSingleton<IDocumentIngestionService, DocumentIngestionService>();

// ═══════════════════════════════════════════════════
// ASP.NET Core
// ═══════════════════════════════════════════════════
builder.Services.AddControllers();
builder.Services.AddEndpointsApiExplorer();
builder.Services.AddSwaggerGen(c =>
{
    c.SwaggerDoc("v1", new() { Title = "PolicyBot RAG API", Version = "v1" });
});

var app = builder.Build();

// ═══════════════════════════════════════════════════
// Middleware Pipeline
// ═══════════════════════════════════════════════════
if (app.Environment.IsDevelopment())
{
    app.UseSwagger();
    app.UseSwaggerUI();
}

app.UseHttpsRedirection();
app.MapControllers();
app.MapGet("/api/health", () => Results.Ok(new { status = "healthy", time = DateTime.UtcNow }));

app.Run();
```

---

## 13.10 Testing the API

### Start the API

```bash
dotnet run
# API starts at https://localhost:5001 or http://localhost:5000
# Swagger UI at: https://localhost:5001/swagger
```

### Upload a Document

```bash
curl -X POST http://localhost:5000/api/documents/upload \
  -F "file=@vacation-policy.txt" \
  -H "Content-Type: multipart/form-data"
```

Response:
```json
{
  "documentId": "doc-vacation-policy-20240115143022",
  "fileName": "vacation-policy.txt",
  "chunksCreated": 6,
  "status": "indexed"
}
```

### Ask a Question

```bash
curl -X POST http://localhost:5000/api/questions/ask \
  -H "Content-Type: application/json" \
  -d '{
    "question": "How many vacation days do I get?",
    "topK": 4,
    "minRelevance": 0.6
  }'
```

Response:
```json
{
  "answer": "According to the Vacation Policy:\n• Full-time employees receive 22 days of paid vacation per year\n• Employees with 5+ years of service receive 27 days\n• Employees with 10+ years of service receive 30 days\n• Part-time employees (20+ hours/week) receive pro-rated vacation days",
  "sources": [
    {
      "documentId": "doc-vacation-policy-20240115143022",
      "fileName": "vacation-policy.txt",
      "section": "2. Vacation Allowance",
      "relevance": 0.912,
      "chunkPreview": "[vacation-policy.txt - 2. Vacation Allowance] Full-time employees receive 22 days..."
    }
  ],
  "metadata": {
    "chunksRetrieved": 3,
    "averageRelevance": 0.847,
    "processingTimeMs": 2341,
    "modelUsed": "gpt-4o-mini"
  }
}
```

### List Documents

```bash
curl http://localhost:5000/api/documents
```

### Delete a Document

```bash
curl -X DELETE http://localhost:5000/api/documents/doc-vacation-policy-20240115143022
```

---

## 13.11 Exercises

### Exercise 1: Add PDF Support
Research a C# PDF parsing library (like `PdfPig` or `iText7`). Add support for uploading PDF files alongside text files.

### Exercise 2: Add Streaming
Modify the `/api/questions/ask` endpoint to support streaming responses (Server-Sent Events). Use SK's `GetStreamingChatMessageContentsAsync`.

### Exercise 3: Add Conversation History
Add a `conversationId` field to the ask request. Maintain conversation history per conversation so follow-up questions have context.

---

> **Next**: [Part 14 — AWS Hosting Deep Dive](Part-14_AWS-Hosting.md) — where we deploy this to production on AWS.
