# Part 11 — Building the First Real RAG App

> **Goal**: Build a complete, working RAG application from scratch in C#. We'll create a system that lets you ask questions about company policy documents and get accurate, grounded answers.

---

## 11.1 What We're Building

### The Project: "PolicyBot"

A console application that:
1. Reads company policy documents (text files to start simple)
2. Chunks them into searchable pieces
3. Embeds and stores them in memory
4. Lets users ask questions and get grounded answers

### Why Start with Console?

We'll build the API layer in Part 13. Starting with a console app lets us focus on the **RAG logic** without worrying about HTTP, controllers, and request/response mapping.

---

## 11.2 Project Structure

```
PolicyBot/
├── PolicyBot.sln
├── src/
│   └── PolicyBot.Console/
│       ├── PolicyBot.Console.csproj
│       ├── Program.cs                     ← Entry point
│       ├── Settings/
│       │   └── AppSettings.cs             ← Configuration model
│       ├── Services/
│       │   ├── DocumentLoaderService.cs   ← Reads documents from disk
│       │   ├── ChunkingService.cs         ← Splits documents into chunks
│       │   ├── EmbeddingService.cs        ← Generates embeddings
│       │   ├── VectorStoreService.cs      ← In-memory vector store
│       │   ├── PromptService.cs           ← Builds RAG prompts
│       │   └── RagService.cs              ← Orchestrates the full flow
│       ├── Models/
│       │   ├── Document.cs                ← Represents a loaded document
│       │   ├── DocumentChunk.cs           ← Represents a chunk with embedding
│       │   └── RagResponse.cs             ← The answer + sources
│       └── Data/
│           └── policies/                  ← Sample policy documents
│               ├── vacation-policy.txt
│               ├── remote-work-policy.txt
│               └── expense-policy.txt
```

---

## 11.3 Sample Policy Documents

Let's create realistic sample documents:

### vacation-policy.txt

```
Vacation Policy
===============

1. Eligibility
Full-time employees are eligible for paid vacation starting from their first day of employment.
Part-time employees working 20 or more hours per week receive pro-rated vacation days.
Contract employees and interns are not eligible for paid vacation.

2. Vacation Allowance
Full-time employees receive 22 days of paid vacation per year.
Employees with 5 or more years of service receive 27 days per year.
Employees with 10 or more years of service receive 30 days per year.

3. Carry Over
Unused vacation days can be carried over to the next calendar year.
A maximum of 5 days can be carried over.
Carried-over days must be used by March 31 of the following year.
Days not used by March 31 will expire.

4. Requesting Vacation
Employees must submit vacation requests at least 2 weeks in advance.
Requests are subject to manager approval based on team coverage.
Vacation requests during peak business periods may be limited.
Holiday blackout periods are announced at the start of each fiscal year.

5. Vacation Payout
Employees who leave the company will receive payout for unused vacation days.
Payout is calculated based on the employee's daily rate at time of departure.
Carried-over days from the previous year are also eligible for payout.
```

### remote-work-policy.txt

```
Remote Work Policy
==================

1. General Guidelines
Employees may work remotely up to 3 days per week with manager approval.
Core collaboration hours are Monday to Friday, 10 AM to 3 PM local time.
Employees must be reachable via Slack and email during core hours.
Remote work is a privilege, not a right, and may be revoked based on performance.

2. Equipment
The company provides a laptop and one external monitor for remote work.
Employees are responsible for reliable internet with minimum 50 Mbps speed.
The company reimburses up to $500 for home office setup during the first year.
Replacement equipment must be requested through the IT Help Desk.

3. International Remote Work
Employees may request to work from another country for up to 4 weeks per year.
International remote work requires approval from both the direct manager and HR.
Tax implications are the responsibility of the employee.
Time zone differences of more than 4 hours require adjusted core hours approved by manager.

4. Security Requirements
Employees must use the company VPN when accessing internal systems remotely.
Company data must not be stored on personal devices.
Public Wi-Fi usage requires VPN connection at all times.
Employees must lock their screen when stepping away, even at home.

5. Hybrid Meeting Etiquette
Remote participants must have their camera on during team meetings.
Use the raise hand feature to avoid talking over others.
Meeting hosts should share their screen for better remote visibility.
All meetings with remote participants must have a video conferencing link.
```

### expense-policy.txt

```
Expense Reimbursement Policy
============================

1. General Rules
All business expenses must be submitted within 30 days of incurrence.
Receipts are required for all expenses over $25.
Expenses must be related to legitimate business purposes.
Personal expenses will not be reimbursed under any circumstances.

2. Travel Expenses
Economy class airfare is covered for domestic flights under 4 hours.
Business class may be approved for flights over 4 hours with VP approval.
Hotel accommodations should not exceed $200 per night in standard markets.
Hotel accommodations should not exceed $350 per night in high-cost markets (NYC, SF, London).
Rental cars are covered when public transportation is not practical.
Mileage for personal vehicles is reimbursed at the current IRS rate.

3. Meals
Daily meal allowance during business travel: $75 per day.
Team dinners: up to $50 per person with manager approval.
Client entertainment: up to $150 per person with VP approval.
Alcohol is not reimbursable unless part of a client entertainment expense.

4. Technology and Software
Software subscriptions up to $50/month do not require approval.
Software subscriptions between $50-$200/month require manager approval.
Software subscriptions over $200/month require VP approval.
Hardware purchases over $500 require IT department approval.

5. How to Submit Expenses
Submit expenses through the Concur expense management system.
Attach clear photos or scans of all receipts.
Select the correct expense category and cost center.
Your manager will receive an email notification for approval.
Processing takes 5-10 business days after manager approval.
Direct deposit reimbursement is available for all employees.
```

---

## 11.4 The Models

```csharp
// Models/Document.cs
namespace PolicyBot.Models;

public class Document
{
    public string Id { get; set; } = string.Empty;
    public string FileName { get; set; } = string.Empty;
    public string Content { get; set; } = string.Empty;
    public DateTime LoadedAt { get; set; } = DateTime.UtcNow;
}
```

```csharp
// Models/DocumentChunk.cs
namespace PolicyBot.Models;

public class DocumentChunk
{
    public string Id { get; set; } = string.Empty;
    public string DocumentId { get; set; } = string.Empty;
    public string SourceFile { get; set; } = string.Empty;
    public string Text { get; set; } = string.Empty;
    public string Section { get; set; } = string.Empty;
    public int ChunkIndex { get; set; }
    public ReadOnlyMemory<float> Embedding { get; set; }
}
```

```csharp
// Models/RagResponse.cs
namespace PolicyBot.Models;

public class RagResponse
{
    public string Answer { get; set; } = string.Empty;
    public List<SourceReference> Sources { get; set; } = new();
    public int ChunksUsed { get; set; }
    public double AverageRelevance { get; set; }
}

public class SourceReference
{
    public string FileName { get; set; } = string.Empty;
    public string Section { get; set; } = string.Empty;
    public double Relevance { get; set; }
}
```

---

## 11.5 The Services

### DocumentLoaderService — Reads files from disk

```csharp
// Services/DocumentLoaderService.cs
namespace PolicyBot.Services;

using PolicyBot.Models;

public class DocumentLoaderService
{
    private readonly string _documentsPath;

    public DocumentLoaderService(string documentsPath)
    {
        _documentsPath = documentsPath;
    }

    public List<Document> LoadAll()
    {
        var documents = new List<Document>();
        var files = Directory.GetFiles(_documentsPath, "*.txt");

        foreach (var file in files)
        {
            var fileName = Path.GetFileName(file);
            documents.Add(new Document
            {
                Id = Path.GetFileNameWithoutExtension(file),
                FileName = fileName,
                Content = File.ReadAllText(file)
            });
            Console.WriteLine($"  📄 Loaded: {fileName}");
        }

        return documents;
    }
}
```

### ChunkingService — Splits documents into chunks

```csharp
// Services/ChunkingService.cs
namespace PolicyBot.Services;

using PolicyBot.Models;

public class ChunkingService
{
    private readonly int _maxTokensPerChunk;
    private readonly int _overlapTokens;

    public ChunkingService(int maxTokensPerChunk = 300, int overlapTokens = 50)
    {
        _maxTokensPerChunk = maxTokensPerChunk;
        _overlapTokens = overlapTokens;
    }

    public List<DocumentChunk> ChunkDocument(Document document)
    {
        var chunks = new List<DocumentChunk>();
        var sections = SplitIntoSections(document.Content);
        int chunkIndex = 0;

        foreach (var (sectionTitle, sectionContent) in sections)
        {
            var sectionChunks = ChunkSection(sectionContent, _maxTokensPerChunk, _overlapTokens);

            foreach (var chunkText in sectionChunks)
            {
                // Prepend section context for better embedding quality
                var contextualizedText = string.IsNullOrEmpty(sectionTitle)
                    ? chunkText
                    : $"[{document.FileName} - {sectionTitle}] {chunkText}";

                chunks.Add(new DocumentChunk
                {
                    Id = $"{document.Id}-chunk-{chunkIndex:D3}",
                    DocumentId = document.Id,
                    SourceFile = document.FileName,
                    Text = contextualizedText,
                    Section = sectionTitle,
                    ChunkIndex = chunkIndex++
                });
            }
        }

        return chunks;
    }

    private List<(string Title, string Content)> SplitIntoSections(string text)
    {
        var sections = new List<(string Title, string Content)>();
        var lines = text.Split('\n');
        string currentTitle = "";
        var currentContent = new List<string>();

        foreach (var line in lines)
        {
            var trimmed = line.Trim();

            // Detect section headers (e.g., "1. Eligibility" or lines followed by "===")
            if (IsHeader(trimmed, lines))
            {
                if (currentContent.Count > 0)
                {
                    var content = string.Join("\n", currentContent).Trim();
                    if (!string.IsNullOrWhiteSpace(content))
                    {
                        sections.Add((currentTitle, content));
                    }
                    currentContent.Clear();
                }
                currentTitle = trimmed.TrimEnd('=', '-').Trim();
            }
            else if (!string.IsNullOrWhiteSpace(trimmed) && 
                     !trimmed.All(c => c == '=' || c == '-'))
            {
                currentContent.Add(trimmed);
            }
        }

        if (currentContent.Count > 0)
        {
            sections.Add((currentTitle, string.Join("\n", currentContent).Trim()));
        }

        return sections;
    }

    private bool IsHeader(string line, string[] allLines)
    {
        // Check for numbered sections like "1. Title"
        if (System.Text.RegularExpressions.Regex.IsMatch(line, @"^\d+\.\s+\w"))
            return true;

        // Check for title-style lines (all caps or followed by === or ---)
        if (line.Length > 0 && line.Length < 80 && !line.Contains('.'))
        {
            // Simple heuristic: short lines without periods might be headers
            return line == line.ToUpperInvariant() || line.Length < 40;
        }

        return false;
    }

    private List<string> ChunkSection(string text, int maxTokens, int overlap)
    {
        var chunks = new List<string>();
        var sentences = SplitIntoSentences(text);
        var currentChunk = new List<string>();
        int currentTokens = 0;

        foreach (var sentence in sentences)
        {
            int sentenceTokens = EstimateTokens(sentence);

            if (currentTokens + sentenceTokens > maxTokens && currentChunk.Count > 0)
            {
                chunks.Add(string.Join(" ", currentChunk));

                // Calculate overlap
                var overlapSentences = new List<string>();
                int overlapCount = 0;
                for (int i = currentChunk.Count - 1; i >= 0 && overlapCount < overlap; i--)
                {
                    overlapSentences.Insert(0, currentChunk[i]);
                    overlapCount += EstimateTokens(currentChunk[i]);
                }

                currentChunk = overlapSentences;
                currentTokens = overlapCount;
            }

            currentChunk.Add(sentence);
            currentTokens += sentenceTokens;
        }

        if (currentChunk.Count > 0)
        {
            chunks.Add(string.Join(" ", currentChunk));
        }

        return chunks;
    }

    private List<string> SplitIntoSentences(string text)
    {
        return text.Split('\n')
            .SelectMany(line => line.Split(new[] { ". " }, StringSplitOptions.RemoveEmptyEntries))
            .Select(s => s.Trim().TrimEnd('.') + ".")
            .Where(s => s.Length > 3)
            .ToList();
    }

    private int EstimateTokens(string text) => (int)Math.Ceiling(text.Length / 4.0);
}
```

### VectorStoreService — In-memory vector storage and search

```csharp
// Services/VectorStoreService.cs
namespace PolicyBot.Services;

using PolicyBot.Models;

public class VectorStoreService
{
    private readonly List<DocumentChunk> _chunks = new();

    public void Store(DocumentChunk chunk)
    {
        _chunks.Add(chunk);
    }

    public void StoreMany(IEnumerable<DocumentChunk> chunks)
    {
        _chunks.AddRange(chunks);
    }

    public List<(DocumentChunk Chunk, float Score)> Search(
        ReadOnlyMemory<float> queryEmbedding, int topK = 5, float minScore = 0.5f)
    {
        return _chunks
            .Select(chunk => (Chunk: chunk, Score: CosineSimilarity(
                queryEmbedding.Span, chunk.Embedding.Span)))
            .Where(x => x.Score >= minScore)
            .OrderByDescending(x => x.Score)
            .Take(topK)
            .ToList();
    }

    public int Count => _chunks.Count;

    private static float CosineSimilarity(ReadOnlySpan<float> a, ReadOnlySpan<float> b)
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

### PromptService — Builds the RAG prompt

```csharp
// Services/PromptService.cs
namespace PolicyBot.Services;

using PolicyBot.Models;

public class PromptService
{
    private const string SystemPrompt = """
        You are PolicyBot, a helpful assistant that answers questions about company policies.
        
        IMPORTANT RULES:
        1. ONLY use information from the provided context to answer questions.
        2. If the context does not contain the answer, say: "I don't have information about that in the available policy documents."
        3. When possible, mention which policy document the answer comes from.
        4. Be concise but complete.
        5. If the question is about something not covered in the context, suggest which department might help.
        6. Use bullet points for clarity when listing multiple items.
        7. If the context contains conflicting information, mention both and suggest checking with HR.
        """;

    public string GetSystemPrompt() => SystemPrompt;

    public string BuildContextPrompt(string question, 
        List<(DocumentChunk Chunk, float Score)> retrievedChunks)
    {
        var contextParts = retrievedChunks.Select((item, index) =>
            $"--- Document {index + 1} (Source: {item.Chunk.SourceFile}, " +
            $"Section: {item.Chunk.Section}, Relevance: {item.Score:P0}) ---\n" +
            $"{item.Chunk.Text}");

        var context = string.Join("\n\n", contextParts);

        return $"""
            CONTEXT FROM COMPANY POLICY DOCUMENTS:
            {context}
            
            ─────────────────────────────────────
            
            QUESTION: {question}
            
            Please answer based only on the context above.
            """;
    }
}
```

### RagService — Orchestrates everything

```csharp
// Services/RagService.cs
namespace PolicyBot.Services;

using Microsoft.SemanticKernel.ChatCompletion;
using Microsoft.SemanticKernel.Embeddings;
using PolicyBot.Models;

public class RagService
{
    private readonly ITextEmbeddingGenerationService _embeddingService;
    private readonly IChatCompletionService _chatService;
    private readonly VectorStoreService _vectorStore;
    private readonly ChunkingService _chunker;
    private readonly PromptService _promptService;

    public RagService(
        ITextEmbeddingGenerationService embeddingService,
        IChatCompletionService chatService,
        VectorStoreService vectorStore,
        ChunkingService chunker,
        PromptService promptService)
    {
        _embeddingService = embeddingService;
        _chatService = chatService;
        _vectorStore = vectorStore;
        _chunker = chunker;
        _promptService = promptService;
    }

    /// <summary>
    /// Ingests a document: chunks it, generates embeddings, stores in vector DB
    /// </summary>
    public async Task IngestDocumentAsync(Document document)
    {
        // Step 1: Chunk the document
        var chunks = _chunker.ChunkDocument(document);
        Console.WriteLine($"    📝 Created {chunks.Count} chunks");

        // Step 2: Generate embeddings for each chunk
        int processed = 0;
        foreach (var chunk in chunks)
        {
            var embedding = await _embeddingService.GenerateEmbeddingAsync(chunk.Text);
            chunk.Embedding = embedding;
            processed++;
        }
        Console.WriteLine($"    🧮 Generated {processed} embeddings");

        // Step 3: Store in vector store
        _vectorStore.StoreMany(chunks);
        Console.WriteLine($"    💾 Stored in vector database (Total: {_vectorStore.Count} chunks)");
    }

    /// <summary>
    /// Answers a question using RAG
    /// </summary>
    public async Task<RagResponse> AskAsync(string question)
    {
        // Step 1: Embed the question
        var questionEmbedding = await _embeddingService.GenerateEmbeddingAsync(question);

        // Step 2: Search for relevant chunks
        var relevantChunks = _vectorStore.Search(questionEmbedding, topK: 4, minScore: 0.5f);

        if (relevantChunks.Count == 0)
        {
            return new RagResponse
            {
                Answer = "I couldn't find any relevant information in the policy documents " +
                         "for your question. Please try rephrasing or contact HR directly.",
                Sources = new List<SourceReference>(),
                ChunksUsed = 0,
                AverageRelevance = 0
            };
        }

        // Step 3: Build the prompt
        var systemPrompt = _promptService.GetSystemPrompt();
        var userPrompt = _promptService.BuildContextPrompt(question, relevantChunks);

        var chatHistory = new ChatHistory(systemPrompt);
        chatHistory.AddUserMessage(userPrompt);

        // Step 4: Get LLM response
        var response = await _chatService.GetChatMessageContentAsync(chatHistory);

        // Step 5: Build response with sources
        return new RagResponse
        {
            Answer = response.Content ?? "Unable to generate an answer.",
            Sources = relevantChunks.Select(rc => new SourceReference
            {
                FileName = rc.Chunk.SourceFile,
                Section = rc.Chunk.Section,
                Relevance = Math.Round(rc.Score, 3)
            }).ToList(),
            ChunksUsed = relevantChunks.Count,
            AverageRelevance = Math.Round(relevantChunks.Average(rc => rc.Score), 3)
        };
    }
}
```

---

## 11.6 The Main Program

```csharp
// Program.cs
using Microsoft.Extensions.Configuration;
using Microsoft.SemanticKernel;
using PolicyBot.Services;

// ══════════════════════════════════════════════════════════════
// CONFIGURATION
// ══════════════════════════════════════════════════════════════
var configuration = new ConfigurationBuilder()
    .AddJsonFile("appsettings.json", optional: true)
    .AddUserSecrets<Program>(optional: true)
    .AddEnvironmentVariables()
    .Build();

// Choose your provider:
// Option A: OpenAI (requires API key)
// Option B: Ollama (requires Ollama running locally)
var useLocalModel = configuration["AI:Provider"] == "Ollama";

// ══════════════════════════════════════════════════════════════
// BUILD KERNEL
// ══════════════════════════════════════════════════════════════
var kernelBuilder = Kernel.CreateBuilder();

if (useLocalModel)
{
    Console.WriteLine("🏠 Using local model via Ollama");
    kernelBuilder
        .AddOpenAIChatCompletion("llama3.1", "local", 
            new Uri("http://localhost:11434"))
        .AddOpenAITextEmbeddingGeneration("nomic-embed-text", "local",
            new Uri("http://localhost:11434"));
}
else
{
    var apiKey = configuration["OpenAI:ApiKey"]
        ?? throw new InvalidOperationException("Set OpenAI:ApiKey");
    Console.WriteLine("☁️  Using OpenAI");
    kernelBuilder
        .AddOpenAIChatCompletion("gpt-4o-mini", apiKey)
        .AddOpenAITextEmbeddingGeneration("text-embedding-3-small", apiKey);
}

var kernel = kernelBuilder.Build();

// ══════════════════════════════════════════════════════════════
// INITIALIZE SERVICES
// ══════════════════════════════════════════════════════════════
var documentsPath = Path.Combine(AppDomain.CurrentDomain.BaseDirectory, "Data", "policies");
var documentLoader = new DocumentLoaderService(documentsPath);
var chunkingService = new ChunkingService(maxTokensPerChunk: 300, overlapTokens: 50);
var vectorStore = new VectorStoreService();
var promptService = new PromptService();
var ragService = new RagService(
    kernel.GetRequiredService<ITextEmbeddingGenerationService>(),
    kernel.GetRequiredService<IChatCompletionService>(),
    vectorStore,
    chunkingService,
    promptService
);

// ══════════════════════════════════════════════════════════════
// INGEST DOCUMENTS
// ══════════════════════════════════════════════════════════════
Console.WriteLine("\n╔══════════════════════════════════════════════════╗");
Console.WriteLine("║         📚 PolicyBot — Document Ingestion        ║");
Console.WriteLine("╚══════════════════════════════════════════════════╝\n");

var documents = documentLoader.LoadAll();
Console.WriteLine($"\nIngesting {documents.Count} documents...\n");

foreach (var doc in documents)
{
    Console.WriteLine($"  Processing: {doc.FileName}");
    await ragService.IngestDocumentAsync(doc);
    Console.WriteLine();
}

Console.WriteLine($"✅ Ingestion complete! {vectorStore.Count} chunks indexed.\n");

// ══════════════════════════════════════════════════════════════
// INTERACTIVE Q&A
// ══════════════════════════════════════════════════════════════
Console.WriteLine("╔══════════════════════════════════════════════════╗");
Console.WriteLine("║         🤖 PolicyBot — Ask Your Questions        ║");
Console.WriteLine("║         Type 'exit' to quit                      ║");
Console.WriteLine("╚══════════════════════════════════════════════════╝\n");

while (true)
{
    Console.ForegroundColor = ConsoleColor.Cyan;
    Console.Write("You: ");
    Console.ResetColor();

    var question = Console.ReadLine();
    if (string.IsNullOrWhiteSpace(question) || 
        question.Equals("exit", StringComparison.OrdinalIgnoreCase))
        break;

    Console.ForegroundColor = ConsoleColor.DarkGray;
    Console.WriteLine("  Searching policies...");
    Console.ResetColor();

    try
    {
        var response = await ragService.AskAsync(question);

        // Print the answer
        Console.ForegroundColor = ConsoleColor.Green;
        Console.WriteLine($"\n  📋 Answer:");
        Console.ResetColor();
        Console.WriteLine($"  {response.Answer}\n");

        // Print sources
        if (response.Sources.Count > 0)
        {
            Console.ForegroundColor = ConsoleColor.DarkGray;
            Console.WriteLine($"  ─── Sources ({response.ChunksUsed} chunks, " +
                              $"avg relevance: {response.AverageRelevance:P0}) ───");
            foreach (var source in response.Sources)
            {
                Console.WriteLine($"  📎 {source.FileName} > {source.Section} " +
                                  $"(relevance: {source.Relevance:P0})");
            }
            Console.ResetColor();
        }

        Console.WriteLine();
    }
    catch (Exception ex)
    {
        Console.ForegroundColor = ConsoleColor.Red;
        Console.WriteLine($"  ❌ Error: {ex.Message}");
        Console.ResetColor();
    }
}

Console.WriteLine("\n👋 Goodbye!");
```

---

## 11.7 Configuration File

```json
// appsettings.json
{
  "AI": {
    "Provider": "OpenAI"
  }
}
```

To use local models, change to:
```json
{
  "AI": {
    "Provider": "Ollama"
  }
}
```

---

## 11.8 Project File

```xml
<!-- PolicyBot.Console.csproj -->
<Project Sdk="Microsoft.NET.Sdk">

  <PropertyGroup>
    <OutputType>Exe</OutputType>
    <TargetFramework>net8.0</TargetFramework>
    <ImplicitUsings>enable</ImplicitUsings>
    <Nullable>enable</Nullable>
    <UserSecretsId>policy-bot-dev</UserSecretsId>
  </PropertyGroup>

  <ItemGroup>
    <PackageReference Include="Microsoft.SemanticKernel" Version="1.30.0" />
    <PackageReference Include="Microsoft.Extensions.Configuration" Version="8.0.0" />
    <PackageReference Include="Microsoft.Extensions.Configuration.Json" Version="8.0.0" />
    <PackageReference Include="Microsoft.Extensions.Configuration.UserSecrets" Version="8.0.0" />
    <PackageReference Include="Microsoft.Extensions.Configuration.EnvironmentVariables" Version="8.0.0" />
  </ItemGroup>

  <ItemGroup>
    <None Update="Data\policies\*.txt">
      <CopyToOutputDirectory>PreserveNewest</CopyToOutputDirectory>
    </None>
    <None Update="appsettings.json">
      <CopyToOutputDirectory>PreserveNewest</CopyToOutputDirectory>
    </None>
  </ItemGroup>

</Project>
```

---

## 11.9 Running the App

```bash
# Set your API key (first time only)
cd PolicyBot.Console
dotnet user-secrets set "OpenAI:ApiKey" "sk-your-key-here"

# Run
dotnet run
```

### Expected Output

```
☁️  Using OpenAI

╔══════════════════════════════════════════════════╗
║         📚 PolicyBot — Document Ingestion        ║
╚══════════════════════════════════════════════════╝

  📄 Loaded: expense-policy.txt
  📄 Loaded: remote-work-policy.txt
  📄 Loaded: vacation-policy.txt

Ingesting 3 documents...

  Processing: expense-policy.txt
    📝 Created 8 chunks
    🧮 Generated 8 embeddings
    💾 Stored in vector database (Total: 8 chunks)

  Processing: remote-work-policy.txt
    📝 Created 7 chunks
    🧮 Generated 7 embeddings
    💾 Stored in vector database (Total: 15 chunks)

  Processing: vacation-policy.txt
    📝 Created 6 chunks
    🧮 Generated 6 embeddings
    💾 Stored in vector database (Total: 21 chunks)

✅ Ingestion complete! 21 chunks indexed.

╔══════════════════════════════════════════════════╗
║         🤖 PolicyBot — Ask Your Questions        ║
║         Type 'exit' to quit                      ║
╚══════════════════════════════════════════════════╝

You: How many vacation days do I get?
  Searching policies...

  📋 Answer:
  According to the Vacation Policy:
  • Full-time employees receive 22 days of paid vacation per year
  • Employees with 5+ years of service receive 27 days per year
  • Employees with 10+ years of service receive 30 days per year
  • Part-time employees (20+ hours/week) receive pro-rated vacation days

  ─── Sources (4 chunks, avg relevance: 82%) ───
  📎 vacation-policy.txt > 2. Vacation Allowance (relevance: 91%)
  📎 vacation-policy.txt > 1. Eligibility (relevance: 83%)
  📎 vacation-policy.txt > 3. Carry Over (relevance: 78%)
  📎 remote-work-policy.txt > 1. General Guidelines (relevance: 65%)

You: Can I work from another country?
  Searching policies...

  📋 Answer:
  Yes, you can work from another country with the following conditions:
  • You may request international remote work for up to 4 weeks per year
  • Approval is required from both your direct manager and HR
  • Tax implications are your responsibility
  • If the time zone difference is more than 4 hours, you'll need adjusted 
    core hours approved by your manager

  ─── Sources (4 chunks, avg relevance: 79%) ───
  📎 remote-work-policy.txt > 3. International Remote Work (relevance: 92%)
  📎 remote-work-policy.txt > 1. General Guidelines (relevance: 81%)
  📎 remote-work-policy.txt > 4. Security Requirements (relevance: 72%)
  📎 vacation-policy.txt > 4. Requesting Vacation (relevance: 63%)
```

---

## 11.10 What Happens Under the Hood

Let's trace a single question through the system:

```
User asks: "Can I work from another country?"

1. EMBED QUESTION
   "Can I work from another country?" → [0.21, -0.43, 0.85, ...] (1536 floats)

2. VECTOR SEARCH
   Compare question embedding against all 21 chunk embeddings
   Top 4 results:
     - "International Remote Work" chunk (92% similar)
     - "General Guidelines" chunk (81% similar)
     - "Security Requirements" chunk (72% similar)
     - "Requesting Vacation" chunk (63% similar)

3. BUILD PROMPT
   System: "You are PolicyBot..."
   User: "CONTEXT: [4 chunks] \n QUESTION: Can I work from another country?"

4. LLM GENERATES ANSWER
   Uses the context to produce a grounded answer

5. RETURN RESPONSE
   Answer + source citations + relevance scores
```

---

## 11.11 Exercises

### Exercise 1: Add a New Document
Create a document called `it-security-policy.txt` with content about password requirements, VPN usage, and phishing reporting. Add it to the policies folder and verify the system can answer questions about it.

### Exercise 2: Test Edge Cases
Ask these questions and observe the behavior:
1. A question that's covered by the policies
2. A question that's NOT in any policy (e.g., "What's the company's stock price?")
3. A vague question (e.g., "Tell me about policies")
4. A question that spans multiple documents (e.g., "What equipment does the company provide?")

### Exercise 3: Experiment with Chunking
Change the chunk size from 300 to 100 and then to 800. Ask the same question each time. How does chunk size affect answer quality?

---

> **Next**: [Part 12 — Adding Semantic Kernel Memory](Part-12_Semantic-Kernel-Memory.md) — where we replace our in-memory store with SK's built-in memory system.
