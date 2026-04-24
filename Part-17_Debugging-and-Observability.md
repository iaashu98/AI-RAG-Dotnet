# Part 17 — Debugging and Observability

> **Goal**: Learn how to see inside your RAG system — inspect prompts, retrieved chunks, diagnose bad answers, and build observability into your pipeline.

---

## 17.1 Why RAG Debugging Is Different

In a traditional API, debugging is straightforward:
```
Request → Logic → Database → Response
All deterministic. Same input = same output.
```

In a RAG system, there are **three non-deterministic steps**:

```
Question → Embedding → Vector Search → Prompt → LLM → Response
              ↑             ↑                      ↑
         Model output   Similarity     Model output
         (consistent)   (fuzzy match)  (varies slightly)
```

When a user says "the AI gave a wrong answer," you need to figure out **which step failed**:

| Where It Failed | Symptom | Investigation |
|----------------|---------|---------------|
| **Embedding** | Completely wrong chunks retrieved | Check if the question embedding makes sense |
| **Vector Search** | Related but wrong chunks | Check relevance scores, threshold, chunk quality |
| **Prompt Construction** | Right chunks but bad answer | Inspect the full prompt sent to the LLM |
| **LLM Response** | Good prompt but wrong answer | Check temperature, model choice, system prompt |
| **Chunking** | Right document but key info missing | Check if chunking split important information |

---

## 17.2 Inspecting the Prompt

The prompt is the **most important thing to inspect** when debugging. It's what the LLM actually sees.

### Add Prompt Logging

```csharp
public class InstrumentedRagService : IRagService
{
    private readonly ISemanticTextMemory _memory;
    private readonly IChatCompletionService _chatService;
    private readonly ILogger<InstrumentedRagService> _logger;

    public async Task<AskQuestionResponse> AskAsync(string question, int topK = 4,
        double minRelevance = 0.6, List<string>? documentIds = null)
    {
        var stopwatch = Stopwatch.StartNew();

        // ═══ Step 1: Log the question ═══
        _logger.LogInformation("╔══ RAG Query Start ══╗");
        _logger.LogInformation("Question: {Question}", question);

        // ═══ Step 2: Search and log results ═══
        var searchResults = new List<MemoryQueryResult>();
        await foreach (var result in _memory.SearchAsync(
            "documents", question, topK, minRelevance))
        {
            searchResults.Add(result);
        }

        _logger.LogInformation("Retrieved {Count} chunks:", searchResults.Count);
        foreach (var (result, index) in searchResults.Select((r, i) => (r, i)))
        {
            _logger.LogInformation(
                "  Chunk {Index}: Score={Score:F3} | ID={Id} | Preview={Preview}",
                index, result.Relevance, result.Metadata.Id,
                result.Metadata.Text?[..Math.Min(80, result.Metadata.Text.Length)] + "...");
        }

        // ═══ Step 3: Build and log the full prompt ═══
        var context = string.Join("\n\n", searchResults.Select(r => r.Metadata.Text));
        var fullPrompt = $"""
            Context:
            {context}
            
            Question: {question}
            """;

        _logger.LogDebug("Full prompt ({TokenCount} estimated tokens):\n{Prompt}",
            EstimateTokens(fullPrompt), fullPrompt);

        // ═══ Step 4: Call LLM and log response ═══
        var history = new ChatHistory(SYSTEM_PROMPT);
        history.AddUserMessage(fullPrompt);

        var response = await _chatService.GetChatMessageContentAsync(history);
        stopwatch.Stop();

        _logger.LogInformation("Response ({Tokens} tokens, {Time}ms):\n{Response}",
            EstimateTokens(response.Content ?? ""),
            stopwatch.ElapsedMilliseconds,
            response.Content?[..Math.Min(200, response.Content?.Length ?? 0)]);
        
        _logger.LogInformation("╚══ RAG Query End ══╝");

        return BuildResponse(response, searchResults, stopwatch.ElapsedMilliseconds);
    }

    private int EstimateTokens(string text) => (int)Math.Ceiling(text.Length / 4.0);
}
```

### What the Logs Look Like

```
╔══ RAG Query Start ══╗
Question: How many vacation days do new employees get?
Retrieved 3 chunks:
  Chunk 0: Score=0.912 | ID=vac-allowance | Preview=Full-time employees receive 22 days of paid vacation per year. Employ...
  Chunk 1: Score=0.843 | ID=vac-eligibility | Preview=Full-time employees are eligible for paid vacation starting from thei...
  Chunk 2: Score=0.781 | ID=vac-carryover | Preview=Unused vacation days can be carried over to the next calendar year. A ...
Response (87 tokens, 2341ms):
  New employees who are full-time receive 22 days of paid vacation per year, starting from their first day...
╚══ RAG Query End ══╝
```

---

## 17.3 Inspecting Retrieved Chunks

When the answer is wrong, the first thing to check is **what chunks were retrieved**.

### Build a Debug Endpoint

```csharp
[HttpPost("debug/search")]
public async Task<IActionResult> DebugSearch([FromBody] DebugSearchRequest request)
{
    var results = new List<object>();
    
    await foreach (var result in _memory.SearchAsync(
        "documents", request.Question, request.TopK, request.MinRelevance))
    {
        results.Add(new
        {
            Id = result.Metadata.Id,
            Relevance = Math.Round(result.Relevance, 4),
            Text = result.Metadata.Text,
            Description = result.Metadata.Description,
            Metadata = result.Metadata.AdditionalMetadata,
            TextLength = result.Metadata.Text?.Length ?? 0,
            EstimatedTokens = (result.Metadata.Text?.Length ?? 0) / 4
        });
    }

    return Ok(new
    {
        Question = request.Question,
        TotalResults = results.Count,
        Results = results
    });
}

public class DebugSearchRequest
{
    public string Question { get; set; } = string.Empty;
    public int TopK { get; set; } = 10;
    public double MinRelevance { get; set; } = 0.5;
}
```

### Common Issues and What to Look For

| Symptom | What to Check | Likely Cause |
|---------|--------------|--------------|
| No chunks returned | Lower `minRelevance` threshold | Threshold too high, or question doesn't match any docs |
| Wrong chunks returned | Check chunk text — is it relevant? | Bad chunking, wrong embedding model |
| Right docs but wrong section | Check chunk boundaries | Chunk size too large, key info split across chunks |
| Scores all below 0.6 | Check if docs are about the question topic | Question might be about something not in your docs |
| All scores very similar | Check embedding model | Model might not differentiate well for your domain |

---

## 17.4 How to Know Retrieval Failed

### Retrieval Quality Score

```csharp
public class RetrievalQualityAnalyzer
{
    public RetrievalDiagnostic Analyze(
        string question, List<MemoryQueryResult> results)
    {
        var diagnostic = new RetrievalDiagnostic
        {
            Question = question,
            ChunksRetrieved = results.Count,
            TopScore = results.FirstOrDefault()?.Relevance ?? 0,
            AverageScore = results.Any() ? results.Average(r => r.Relevance) : 0,
            ScoreSpread = results.Any() 
                ? results.Max(r => r.Relevance) - results.Min(r => r.Relevance) 
                : 0
        };

        // Determine quality level
        diagnostic.Quality = (diagnostic.TopScore, diagnostic.ChunksRetrieved) switch
        {
            ( > 0.85, > 0) => "HIGH — Top chunk is highly relevant",
            ( > 0.70, > 0) => "MEDIUM — Decent relevance, answer might be partial",
            ( > 0.50, > 0) => "LOW — Weak matches, high risk of poor answer",
            _ => "NONE — No relevant content found"
        };

        // Warnings
        if (diagnostic.ScoreSpread < 0.05 && results.Count > 1)
        {
            diagnostic.Warnings.Add(
                "All scores are very similar — the query might be too vague");
        }
        
        if (diagnostic.TopScore > 0.9 && diagnostic.AverageScore < 0.6)
        {
            diagnostic.Warnings.Add(
                "One strong match but rest are weak — answer might come from only one source");
        }

        return diagnostic;
    }
}

public class RetrievalDiagnostic
{
    public string Question { get; set; } = string.Empty;
    public int ChunksRetrieved { get; set; }
    public double TopScore { get; set; }
    public double AverageScore { get; set; }
    public double ScoreSpread { get; set; }
    public string Quality { get; set; } = string.Empty;
    public List<string> Warnings { get; set; } = new();
}
```

---

## 17.5 Logging Best Practices for RAG

### Structured Logging

Use structured logging (Serilog or built-in) so you can query logs effectively:

```csharp
// ✅ Structured — queryable in CloudWatch/Application Insights
_logger.LogInformation("RAG query processed. " +
    "Question={Question}, ChunksFound={Chunks}, TopScore={Score}, " +
    "ResponseTokens={Tokens}, LatencyMs={Latency}",
    question, chunks.Count, topScore, responseTokens, latencyMs);

// ❌ Unstructured — hard to query
_logger.LogInformation($"Processed question '{question}', found {chunks.Count} chunks");
```

### What to Log at Each Level

| Level | What to Log | Example |
|-------|------------|---------|
| **Information** | Query summary, chunk count, latency | "RAG query: 3 chunks, 2341ms" |
| **Debug** | Full prompt, full response, chunk details | The complete prompt and response text |
| **Warning** | Low relevance scores, fallback behavior | "No chunks above 0.7 threshold" |
| **Error** | API failures, token limit exceeded | "Bedrock rate limit: retry in 5s" |

### Correlation IDs

Track a single user request through the entire RAG pipeline:

```csharp
public class RagService
{
    public async Task<RagResponse> AskAsync(string question)
    {
        var correlationId = Guid.NewGuid().ToString("N")[..8];
        
        using (_logger.BeginScope(new Dictionary<string, object>
        {
            ["CorrelationId"] = correlationId,
            ["Operation"] = "RAG_Query"
        }))
        {
            _logger.LogInformation("Start RAG query: {Question}", question);
            
            // ... all subsequent logs will include CorrelationId
            
            _logger.LogInformation("End RAG query: {CorrelationId}", correlationId);
        }
    }
}
```

---

## 17.6 Tracing the RAG Pipeline

### Build a Trace Object

```csharp
public class RagTrace
{
    public string TraceId { get; set; } = Guid.NewGuid().ToString("N")[..12];
    public string Question { get; set; } = string.Empty;
    public DateTime StartedAt { get; set; } = DateTime.UtcNow;
    public List<TraceStep> Steps { get; set; } = new();
    public string FinalAnswer { get; set; } = string.Empty;
    public long TotalLatencyMs { get; set; }

    public TraceStep AddStep(string name)
    {
        var step = new TraceStep { Name = name, StartedAt = DateTime.UtcNow };
        Steps.Add(step);
        return step;
    }
}

public class TraceStep
{
    public string Name { get; set; } = string.Empty;
    public DateTime StartedAt { get; set; }
    public long DurationMs { get; set; }
    public Dictionary<string, object> Data { get; set; } = new();

    public void Complete(Dictionary<string, object>? data = null)
    {
        DurationMs = (long)(DateTime.UtcNow - StartedAt).TotalMilliseconds;
        if (data != null) Data = data;
    }
}
```

### Usage in the RAG Service

```csharp
public async Task<(RagResponse Response, RagTrace Trace)> AskWithTraceAsync(string question)
{
    var trace = new RagTrace { Question = question };
    var overallStopwatch = Stopwatch.StartNew();

    // Step 1: Embed question
    var embedStep = trace.AddStep("Embed Question");
    var embedding = await _embeddingService.GenerateEmbeddingAsync(question);
    embedStep.Complete(new() { ["dimensions"] = embedding.Length });

    // Step 2: Vector search
    var searchStep = trace.AddStep("Vector Search");
    var results = new List<MemoryQueryResult>();
    await foreach (var r in _memory.SearchAsync("documents", question, 4, 0.65))
        results.Add(r);
    searchStep.Complete(new()
    {
        ["chunksFound"] = results.Count,
        ["topScore"] = results.FirstOrDefault()?.Relevance ?? 0,
        ["chunks"] = results.Select(r => new { r.Metadata.Id, r.Relevance }).ToList()
    });

    // Step 3: Build prompt
    var promptStep = trace.AddStep("Build Prompt");
    var prompt = BuildPrompt(question, results);
    promptStep.Complete(new() { ["promptTokens"] = EstimateTokens(prompt) });

    // Step 4: LLM call
    var llmStep = trace.AddStep("LLM Generation");
    var history = new ChatHistory(SYSTEM_PROMPT);
    history.AddUserMessage(prompt);
    var response = await _chatService.GetChatMessageContentAsync(history);
    llmStep.Complete(new()
    {
        ["responseTokens"] = EstimateTokens(response.Content ?? ""),
        ["model"] = "gpt-4o-mini"
    });

    overallStopwatch.Stop();
    trace.TotalLatencyMs = overallStopwatch.ElapsedMilliseconds;
    trace.FinalAnswer = response.Content ?? "";

    return (BuildRagResponse(response, results, overallStopwatch.ElapsedMilliseconds), trace);
}
```

### Expose a Trace Endpoint (for development)

```csharp
[HttpPost("ask/debug")]
[ApiExplorerSettings(IgnoreApi = true)] // Hide from Swagger in production
public async Task<IActionResult> AskWithTrace([FromBody] AskQuestionRequest request)
{
    if (!_env.IsDevelopment())
        return NotFound();

    var (response, trace) = await _ragService.AskWithTraceAsync(request.Question);

    return Ok(new
    {
        Response = response,
        Trace = trace
    });
}
```

### Sample Trace Output

```json
{
  "response": { "answer": "Full-time employees receive 22 days..." },
  "trace": {
    "traceId": "a1b2c3d4e5f6",
    "question": "How many vacation days do I get?",
    "totalLatencyMs": 2847,
    "steps": [
      {
        "name": "Embed Question",
        "durationMs": 187,
        "data": { "dimensions": 1536 }
      },
      {
        "name": "Vector Search",
        "durationMs": 42,
        "data": {
          "chunksFound": 3,
          "topScore": 0.912,
          "chunks": [
            { "id": "vac-allowance", "relevance": 0.912 },
            { "id": "vac-eligibility", "relevance": 0.843 },
            { "id": "vac-carryover", "relevance": 0.781 }
          ]
        }
      },
      {
        "name": "Build Prompt",
        "durationMs": 1,
        "data": { "promptTokens": 847 }
      },
      {
        "name": "LLM Generation",
        "durationMs": 2615,
        "data": { "responseTokens": 87, "model": "gpt-4o-mini" }
      }
    ]
  }
}
```

---

## 17.7 Debugging Bad Answers — A Systematic Approach

When you get a bad answer, follow this flowchart:

```
Is the answer wrong?
  │
  ├── YES: Were the right chunks retrieved?
  │         │
  │         ├── NO → Problem is in RETRIEVAL
  │         │        Check: chunk quality, embedding model,
  │         │               relevance threshold, question phrasing
  │         │
  │         └── YES → Problem is in GENERATION
  │                   Check: system prompt, temperature,
  │                          context too large (lost in the middle),
  │                          model quality
  │
  └── The answer is missing information
       │
       ├── Is the info in any chunk?
       │    │
       │    ├── NO → Problem is in INGESTION
       │    │        Check: chunking (was info split?),
       │    │               document was ingested, parsing quality
       │    │
       │    └── YES, but chunk wasn't retrieved
       │         → Problem is in SEARCH
       │           Check: relevance score too low,
       │                  embedding quality for that content
       │
       └── Info wasn't in the original document
            → Not a bug — document doesn't contain the answer
```

---

## 17.8 Exercises

### Exercise 1: Add Tracing
Add the `RagTrace` class to your PolicyBot from Part 11. Log the trace for every question and identify:
- Which step takes the most time?
- What's the typical relevance score for good answers vs bad answers?

### Exercise 2: Build a Debug Dashboard
Create a simple endpoint that returns:
- Total documents indexed
- Total chunks stored
- Average chunk size
- Last 10 queries with their traces

### Exercise 3: Diagnose a Bad Answer
Ask your PolicyBot: "What's the maximum expense for a team dinner with my manager?"
If the answer is wrong or incomplete:
1. Check which chunks were retrieved
2. Check the relevance scores
3. Check if the right information exists in any chunk
4. Determine which step failed and fix it

---

> **Next**: [Part 18 — Production Readiness](Part-18_Production-Readiness.md) — where we make the system bulletproof for real users.
