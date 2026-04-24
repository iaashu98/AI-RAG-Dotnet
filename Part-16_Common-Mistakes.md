# Part 16 — Common Beginner Mistakes

> **Goal**: Learn the most frequent RAG mistakes that beginners make, why they cause problems, and how to fix them.

---

## 16.1 Mistake: Chunking Too Large or Too Small

### The Problem

```
Too large chunks (2000+ tokens):
  → The embedding captures an "average" meaning of many topics
  → Search retrieves vaguely relevant chunks with lots of noise
  → LLM gets confused by irrelevant information in the context

Too small chunks (50-100 tokens):
  → Individual sentences lack context
  → "Employees receive 22 days" without saying "of vacation" or who is eligible
  → LLM gets incomplete information
```

### The Fix

```
Start with 300-500 tokens per chunk.
Use 15-25% overlap.
Chunk at structural boundaries (paragraphs, sections).
Test with real questions and adjust.
```

### How to Spot It

- If answers are vague and generic → chunks too large
- If answers are incomplete or contradictory → chunks too small or missing overlap

---

## 16.2 Mistake: Using Too Much Context

### The Problem

```csharp
// ❌ Retrieving too many chunks
var results = await memory.SearchAsync(collection, question, limit: 20);

// This sends ~10,000 tokens of context to the LLM
// The LLM "loses focus" on what matters — the "lost in the middle" problem
```

Research shows that LLMs pay most attention to content at the **beginning and end** of the context window. Information in the middle often gets ignored.

### The Fix

```csharp
// ✅ Retrieve fewer, more relevant chunks
var results = await memory.SearchAsync(collection, question, 
    limit: 3,               // Fewer chunks
    minRelevanceScore: 0.75  // Higher quality threshold
);
```

### Rule of Thumb

```
3-5 chunks is usually sufficient
Set minRelevanceScore to 0.7+ to filter low-quality matches
More chunks ≠ better answers
```

---

## 16.3 Mistake: Using Raw Prompts Instead of RAG

### The Problem

```csharp
// ❌ Sending the question directly without retrieval
var answer = await kernel.InvokePromptAsync(
    "What is the company's vacation policy?"
);
// The LLM will make up a generic answer — hallucination!
```

This is the most basic mistake: forgetting to actually retrieve context. The LLM confidently invents policies that don't exist.

### The Fix

```csharp
// ✅ Always retrieve context first, then ask
var chunks = await SearchRelevantChunks(question);
var prompt = BuildPromptWithContext(question, chunks);
var answer = await llm.GetCompletionAsync(prompt);
```

---

## 16.4 Mistake: Thinking a Vector Database Replaces Your Database

### The Problem

```
Developer: "We'll store everything in the vector database!"
Reality:   Vector DBs are optimized for similarity search, not for:
           - User accounts
           - Transaction records
           - Access control
           - Audit logs
           - Application state
```

### The Fix

```
Use the right database for each job:

┌──────────────────────────────────────────────────────┐
│  PostgreSQL (relational)                             │
│  • Users, roles, permissions                         │
│  • Document metadata (who uploaded, when, status)    │
│  • Audit logs                                        │
│  • Application configuration                         │
├──────────────────────────────────────────────────────┤
│  Vector Database (pgvector / Qdrant)                 │
│  • Document chunk embeddings                         │
│  • Semantic search                                   │
│  • Nothing else!                                     │
├──────────────────────────────────────────────────────┤
│  S3 / Blob Storage                                   │
│  • Raw uploaded documents (PDFs, etc.)               │
│  • Backup copies                                     │
└──────────────────────────────────────────────────────┘
```

---

## 16.5 Mistake: Forgetting Token Limits

### The Problem

```csharp
// ❌ No token budget management
var allChunks = await GetAllChunks();  // Could be 50,000 tokens!
var prompt = $"Context: {allChunks}\n\nQuestion: {question}";
// Result: API error — token limit exceeded
```

### The Fix

```csharp
// ✅ Always track your token budget
const int MODEL_LIMIT = 128000;      // Model's max tokens
const int SYSTEM_TOKENS = 200;       // System prompt
const int QUESTION_TOKENS = 100;     // User question (estimate)
const int RESPONSE_TOKENS = 1000;    // Reserve for response
const int CONTEXT_BUDGET = MODEL_LIMIT - SYSTEM_TOKENS - QUESTION_TOKENS - RESPONSE_TOKENS;

var chunks = new List<string>();
int totalTokens = 0;

await foreach (var result in memory.SearchAsync(collection, question, limit: 10))
{
    int chunkTokens = EstimateTokens(result.Metadata.Text);
    if (totalTokens + chunkTokens > CONTEXT_BUDGET)
        break;  // Stop adding chunks when budget is exhausted
    
    chunks.Add(result.Metadata.Text);
    totalTokens += chunkTokens;
}
```

---

## 16.6 Mistake: Not Handling Hallucinations

### The Problem

```
Prompt: "Answer the question about our company."
Context: [chunk about vacation policy]
Question: "What's our stock price?"

LLM: "Your company's stock price is currently $45.23 per share."
     (Completely hallucinated — the context says nothing about stock prices!)
```

### The Fix

Multiple layers of defense:

```csharp
// Layer 1: Strong system prompt
var systemPrompt = """
    Answer ONLY using the provided context.
    If the answer is NOT in the context, respond with:
    "I don't have that information in the available documents."
    Never make up or infer information.
    """;

// Layer 2: Relevance threshold
var results = await memory.SearchAsync(collection, question, 
    minRelevanceScore: 0.75);  // Only high-confidence matches

if (!results.Any())
{
    return "I couldn't find relevant information for your question.";
}

// Layer 3: Post-processing validation
var answer = await llm.GetCompletionAsync(prompt);
if (answer.Contains("I don't have") || answer.Contains("not in the context"))
{
    return "This question doesn't appear to be covered in our documents. " +
           "Please contact the relevant department directly.";
}

// Layer 4: Return sources so users can verify
return new Response
{
    Answer = answer,
    Sources = results.Select(r => r.Metadata.Description).ToList(),
    Disclaimer = "This answer was generated from company documents. " +
                 "Please verify with the original source."
};
```

---

## 16.7 Mistake: Same Embedding Model for Different Tasks

### The Problem

```
Indexing documents with:   text-embedding-3-small (OpenAI)
Searching queries with:    Titan Embed V2 (Bedrock)

Result: Terrible search quality — the vectors are in completely different spaces!
```

### The Fix

> ⚠️ **Always use the same embedding model for both indexing and searching.**

```csharp
// ✅ Same model for both
const string EMBEDDING_MODEL = "text-embedding-3-small";

// During ingestion:
var chunkEmbedding = await embeddingService.GenerateEmbeddingAsync(chunkText);
// embeddingService uses EMBEDDING_MODEL

// During search:
var queryEmbedding = await embeddingService.GenerateEmbeddingAsync(question);
// SAME embeddingService uses SAME EMBEDDING_MODEL
```

If you change embedding models, you must **re-embed all existing documents**.

---

## 16.8 Mistake: Not Preprocessing Documents

### The Problem

```
Raw PDF extraction output:
"Table 5.1\n\n\nVacation\n\nAllowance\n\n22\n\ndays\n\nper\n\nyear\n\n"

This Creates terrible chunks and embeddings because the text is full of
formatting artifacts, excessive newlines, and broken sentences.
```

### The Fix

```csharp
public string CleanText(string rawText)
{
    // Remove excessive whitespace
    var cleaned = Regex.Replace(rawText, @"\s+", " ");
    
    // Remove page numbers
    cleaned = Regex.Replace(cleaned, @"Page \d+ of \d+", "");
    
    // Remove headers/footers that repeat
    cleaned = Regex.Replace(cleaned, @"Employee Handbook v\d+\.\d+", "");
    
    // Fix common PDF extraction issues
    cleaned = cleaned.Replace("fi", "fi");  // Ligature fix
    cleaned = cleaned.Replace("fl", "fl");
    
    return cleaned.Trim();
}
```

---

## 16.9 Mistake: No Error Handling for AI Services

### The Problem

```csharp
// ❌ No error handling — crashes on first API issue
var result = await kernel.InvokePromptAsync(prompt);
```

AI APIs fail for many reasons: rate limits, timeouts, model overload, network issues.

### The Fix

```csharp
// ✅ Proper error handling
public async Task<string> SafeAskAsync(string prompt, int maxRetries = 3)
{
    for (int attempt = 1; attempt <= maxRetries; attempt++)
    {
        try
        {
            var result = await kernel.InvokePromptAsync(prompt);
            return result.ToString();
        }
        catch (HttpOperationException ex) when (
            ex.StatusCode == HttpStatusCode.TooManyRequests)
        {
            var delay = TimeSpan.FromSeconds(Math.Pow(2, attempt));
            _logger.LogWarning("Rate limited. Retry {Attempt}/{Max} in {Delay}s",
                attempt, maxRetries, delay.TotalSeconds);
            await Task.Delay(delay);
        }
        catch (HttpOperationException ex) when (
            ex.StatusCode == HttpStatusCode.BadRequest)
        {
            _logger.LogError("Bad request — likely token limit exceeded");
            throw new TokenLimitExceededException("Reduce context size");
        }
        catch (TaskCanceledException)
        {
            _logger.LogWarning("Request timed out on attempt {Attempt}", attempt);
            if (attempt == maxRetries) throw;
        }
    }
    
    throw new Exception("Max retries exceeded");
}
```

---

## 16.10 Quick Reference: Mistakes and Fixes

| # | Mistake | Fix |
|---|---------|-----|
| 1 | Bad chunk sizes | 300-500 tokens with 20% overlap |
| 2 | Too much context | 3-5 chunks, high relevance threshold |
| 3 | No retrieval step | Always search before asking the LLM |
| 4 | Vector DB = only DB | Use relational DB alongside vector DB |
| 5 | Ignoring token limits | Track token budget per request |
| 6 | Not handling hallucinations | Strong system prompt + relevance filter + sources |
| 7 | Mixed embedding models | Same model for indexing and searching |
| 8 | Dirty input text | Clean and preprocess documents |
| 9 | No error handling | Retry logic + proper exception handling |
| 10 | No testing | Test with real user questions regularly |

---

## 16.11 Exercises

### Exercise 1: Spot the Mistake
Review this code and identify at least 3 mistakes from this chapter:

```csharp
var results = await memory.SearchAsync("docs", question, limit: 20, minRelevanceScore: 0.3);
var context = string.Join("\n", results.Select(r => r.Metadata.Text));
var answer = await kernel.InvokePromptAsync($"Answer this: {question}\nInfo: {context}");
return answer.ToString();
```

### Exercise 2: Hallucination Test
Using your PolicyBot from Part 11, ask these questions and evaluate the responses:
1. "What is the CEO's email?" (not in docs)
2. "How much stock does the company give?" (not in docs)
3. "What is the vacation policy?" (in docs)

Does the system correctly refuse to answer the first two?

---

> **Next**: [Part 17 — Debugging and Observability](Part-17_Debugging-and-Observability.md) — where we learn how to see what's happening inside our RAG system.
