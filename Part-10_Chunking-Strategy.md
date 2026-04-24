# Part 10 — Chunking Strategy

> **Goal**: Understand why and how to split documents into chunks — the most underrated but critical part of building a quality RAG system.

---

## 10.1 Why Chunking Matters

Chunking is to RAG what database schema design is to an application. **Get it wrong, and everything downstream breaks** — even if your LLM and vector database are perfect.

### The Problem

You have a 50-page Employee Handbook. You can't:
1. **Embed the whole thing** — Embedding models have input limits (~8,000 tokens)
2. **Use one vector for everything** — One vector can't represent 50 different topics
3. **Send it all to the LLM** — Context window limits (and it's expensive)

You need to **split the document into meaningful pieces** — chunks — so each piece:
- Fits in the embedding model's input limit
- Represents a single, coherent topic
- Contains enough context to be useful on its own
- Can be retrieved independently

### Backend Analogy

Chunking is like **designing your database tables**:

```
Bad chunking = storing everything in one giant table:
  - Hard to query specific information
  - Returns too much irrelevant data
  - Poor performance

Good chunking = normalized, well-designed tables:
  - Each table has a clear purpose
  - Queries return focused results
  - Easy to find what you need
```

---

## 10.2 Chunk Size

### What Is Chunk Size?

Chunk size is the **number of characters/tokens per chunk**. It's the most basic chunking parameter.

### The Trade-off

```
SMALL CHUNKS (100-300 tokens)
  ✅ Precise retrieval — finds exactly the right passage
  ✅ Less noise in the context
  ❌ May lack context — a sentence alone might be meaningless
  ❌ More chunks to store and search
  ❌ Higher embedding costs

LARGE CHUNKS (1000-2000 tokens)
  ✅ More context preserved
  ✅ Fewer chunks to manage
  ❌ Less precise — the relevant sentence is buried in irrelevant text
  ❌ More tokens sent to LLM (higher cost, slower)
  ❌ Vector represents a mix of topics (lower search quality)
```

### The Sweet Spot

| Use Case | Recommended Chunk Size | Why |
|----------|----------------------|-----|
| Q&A from policies/docs | 300-500 tokens | Precise answers from specific sections |
| Summarization | 800-1500 tokens | Need more context per chunk |
| Code documentation | 200-400 tokens | Functions/methods are self-contained |
| Legal documents | 500-800 tokens | Clauses need surrounding context |
| General purpose | 400-600 tokens | Good balance |

> 💡 **Start with 500 tokens and adjust.** If answers lack context, increase. If retrieval is noisy, decrease.

---

## 10.3 Overlap

### What Is Overlap?

Overlap means each chunk **shares some text with the next chunk**. This prevents important information from being split at chunk boundaries.

### The Problem Without Overlap

```
Original text:
"Full-time employees receive 22 days of paid vacation per year. 
 Unused vacation days can be carried over to the next year, 
 up to a maximum of 5 days. After that, they expire."

Without overlap (chunk boundary falls in the middle):
  Chunk 1: "Full-time employees receive 22 days of paid vacation per year. 
            Unused vacation days can be"
  Chunk 2: "carried over to the next year, up to a maximum of 5 days. 
            After that, they expire."

Problem: If someone asks "Can I carry over vacation days?", 
Chunk 1 barely mentions it, and Chunk 2 lacks the context of "22 days".
```

### With Overlap (50 tokens)

```
Chunk 1: "Full-time employees receive 22 days of paid vacation per year. 
          Unused vacation days can be carried over to the next year,"
Chunk 2: "Unused vacation days can be carried over to the next year, 
          up to a maximum of 5 days. After that, they expire."

Now Chunk 2 has full context about the carry-over policy!
```

### Overlap Size Guidelines

| Chunk Size | Recommended Overlap | Percentage |
|-----------|--------------------|-----------| 
| 300 tokens | 50-75 tokens | ~15-25% |
| 500 tokens | 75-125 tokens | ~15-25% |
| 1000 tokens | 100-200 tokens | ~10-20% |

> 💡 **20% overlap** is a good default. Less than 10% risks losing context. More than 30% wastes storage and creates redundancy.

### Backend Analogy

Overlap is like **pagination with shared boundaries**:

```csharp
// Bad pagination (no overlap) — might miss items at boundaries
var page1 = items.Skip(0).Take(100);
var page2 = items.Skip(100).Take(100);

// Good chunking (with overlap) — items at boundaries appear in both
var chunk1 = items.Skip(0).Take(120);     // 100 + 20 overlap
var chunk2 = items.Skip(100).Take(120);   // Start 20 items before chunk2 ends
```

---

## 10.4 Chunking Strategies

### Strategy 1: Fixed-Size Chunking (Simplest)

Split every N characters or tokens, regardless of content.

```csharp
public class FixedSizeChunker
{
    public List<string> Chunk(string text, int chunkSize = 500, int overlap = 100)
    {
        var chunks = new List<string>();
        var words = text.Split(' ');
        
        int start = 0;
        while (start < words.Length)
        {
            var chunkWords = words.Skip(start).Take(chunkSize).ToArray();
            chunks.Add(string.Join(' ', chunkWords));
            start += chunkSize - overlap;
        }
        
        return chunks;
    }
}
```

**Pros**: Simple, predictable chunk sizes  
**Cons**: Splits mid-sentence, mid-paragraph, mid-thought

### Strategy 2: Sentence-Based Chunking (Better)

Split at sentence boundaries, accumulating until you reach the target size.

```csharp
public class SentenceChunker
{
    public List<string> Chunk(string text, int maxTokens = 500, int overlapTokens = 100)
    {
        var chunks = new List<string>();
        
        // Split into sentences (simple approach)
        var sentences = SplitIntoSentences(text);
        
        var currentChunk = new List<string>();
        int currentTokens = 0;
        
        foreach (var sentence in sentences)
        {
            int sentenceTokens = EstimateTokens(sentence);
            
            if (currentTokens + sentenceTokens > maxTokens && currentChunk.Count > 0)
            {
                // Save current chunk
                chunks.Add(string.Join(" ", currentChunk));
                
                // Start new chunk with overlap (keep last few sentences)
                var overlapSentences = GetOverlapSentences(currentChunk, overlapTokens);
                currentChunk = new List<string>(overlapSentences);
                currentTokens = overlapSentences.Sum(s => EstimateTokens(s));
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
        // Simple sentence splitting — for production, use a proper NLP library
        return text.Split(new[] { ". ", "! ", "? ", ".\n", "!\n", "?\n" }, 
            StringSplitOptions.RemoveEmptyEntries)
            .Select(s => s.Trim() + ".")
            .ToList();
    }
    
    private int EstimateTokens(string text) => text.Length / 4;  // Rough estimate
    
    private List<string> GetOverlapSentences(List<string> sentences, int overlapTokens)
    {
        var overlap = new List<string>();
        int tokens = 0;
        
        for (int i = sentences.Count - 1; i >= 0 && tokens < overlapTokens; i--)
        {
            overlap.Insert(0, sentences[i]);
            tokens += EstimateTokens(sentences[i]);
        }
        
        return overlap;
    }
}
```

**Pros**: Preserves sentence integrity, more readable chunks  
**Cons**: Chunk sizes vary, might split mid-paragraph

### Strategy 3: Paragraph/Section-Based Chunking (Recommended for Documents)

Split at structural boundaries (paragraphs, headings, sections).

```csharp
public class StructuralChunker
{
    public List<DocumentChunk> ChunkMarkdown(string markdown, int maxTokens = 500)
    {
        var chunks = new List<DocumentChunk>();
        var sections = SplitByHeadings(markdown);
        
        foreach (var section in sections)
        {
            if (EstimateTokens(section.Content) <= maxTokens)
            {
                // Section fits in one chunk
                chunks.Add(new DocumentChunk
                {
                    Text = section.Content,
                    Section = section.Heading
                });
            }
            else
            {
                // Section is too large — split by paragraphs
                var paragraphs = section.Content.Split("\n\n", 
                    StringSplitOptions.RemoveEmptyEntries);
                
                var buffer = new List<string>();
                int bufferTokens = 0;
                
                foreach (var para in paragraphs)
                {
                    int paraTokens = EstimateTokens(para);
                    
                    if (bufferTokens + paraTokens > maxTokens && buffer.Count > 0)
                    {
                        chunks.Add(new DocumentChunk
                        {
                            Text = string.Join("\n\n", buffer),
                            Section = section.Heading
                        });
                        buffer.Clear();
                        bufferTokens = 0;
                    }
                    
                    buffer.Add(para);
                    bufferTokens += paraTokens;
                }
                
                if (buffer.Count > 0)
                {
                    chunks.Add(new DocumentChunk
                    {
                        Text = string.Join("\n\n", buffer),
                        Section = section.Heading
                    });
                }
            }
        }
        
        return chunks;
    }
    
    private List<(string Heading, string Content)> SplitByHeadings(string markdown)
    {
        var sections = new List<(string Heading, string Content)>();
        var lines = markdown.Split('\n');
        string currentHeading = "Introduction";
        var currentContent = new List<string>();
        
        foreach (var line in lines)
        {
            if (line.StartsWith("# ") || line.StartsWith("## ") || line.StartsWith("### "))
            {
                if (currentContent.Count > 0)
                {
                    sections.Add((currentHeading, string.Join("\n", currentContent)));
                    currentContent.Clear();
                }
                currentHeading = line.TrimStart('#', ' ');
            }
            else
            {
                currentContent.Add(line);
            }
        }
        
        if (currentContent.Count > 0)
        {
            sections.Add((currentHeading, string.Join("\n", currentContent)));
        }
        
        return sections;
    }
    
    private int EstimateTokens(string text) => text.Length / 4;
}

public class DocumentChunk
{
    public string Text { get; set; } = string.Empty;
    public string Section { get; set; } = string.Empty;
}
```

**Pros**: Preserves logical structure, best retrieval quality  
**Cons**: More complex to implement, needs document format awareness

### Strategy 4: Recursive Character Text Splitting

This is what LangChain uses — a popular, practical approach. Try to split by the largest separator first (double newline → single newline → sentence → word).

```csharp
public class RecursiveChunker
{
    private readonly string[] _separators = { "\n\n", "\n", ". ", " " };
    
    public List<string> Chunk(string text, int maxChunkSize = 500, int overlap = 100)
    {
        return SplitRecursive(text, _separators, maxChunkSize, overlap);
    }
    
    private List<string> SplitRecursive(string text, string[] separators, 
        int maxSize, int overlap)
    {
        var chunks = new List<string>();
        
        if (EstimateTokens(text) <= maxSize)
        {
            chunks.Add(text);
            return chunks;
        }
        
        // Try each separator
        foreach (var separator in separators)
        {
            var parts = text.Split(separator);
            if (parts.Length <= 1) continue;
            
            var currentChunk = new List<string>();
            int currentTokens = 0;
            
            foreach (var part in parts)
            {
                int partTokens = EstimateTokens(part);
                
                if (currentTokens + partTokens > maxSize && currentChunk.Count > 0)
                {
                    chunks.Add(string.Join(separator, currentChunk));
                    
                    // Keep overlap
                    int overlapTokens = 0;
                    var overlapParts = new List<string>();
                    for (int i = currentChunk.Count - 1; i >= 0 && overlapTokens < overlap; i--)
                    {
                        overlapParts.Insert(0, currentChunk[i]);
                        overlapTokens += EstimateTokens(currentChunk[i]);
                    }
                    currentChunk = overlapParts;
                    currentTokens = overlapTokens;
                }
                
                currentChunk.Add(part);
                currentTokens += partTokens;
            }
            
            if (currentChunk.Count > 0)
            {
                chunks.Add(string.Join(separator, currentChunk));
            }
            
            return chunks;
        }
        
        // Last resort: force split by characters
        chunks.Add(text[..maxSize]);
        return chunks;
    }
    
    private int EstimateTokens(string text) => text.Length / 4;
}
```

---

## 10.5 Good vs Bad Chunking Examples

### Example Document

```
# Employee Handbook - Section 5: Time Off

## 5.1 Vacation Policy
Full-time employees receive 22 days of paid vacation per year. 
Part-time employees receive vacation days pro-rated based on their 
scheduled hours. Unused vacation days can be carried over to the 
next year, up to a maximum of 5 days.

## 5.2 Sick Leave
Employees are entitled to 10 sick days per year. A doctor's note 
is required for absences longer than 3 consecutive days. Unused 
sick days do not carry over.

## 5.3 Parental Leave
New parents are eligible for 12 weeks of paid parental leave. 
This applies to birth, adoption, and foster care placements. 
Leave must begin within 12 months of the qualifying event.
```

### ❌ Bad Chunking: Fixed-Size, No Awareness of Structure

```
Chunk 1: "Employee Handbook - Section 5: Time Off  5.1 Vacation Policy 
          Full-time employees receive 22 days of paid vacation per year. 
          Part-time employees receive vacation"

Chunk 2: "days pro-rated based on their scheduled hours. Unused vacation 
          days can be carried over to the next year, up to a maximum of 
          5 days.  5.2 Sick Leave Employees are"

Chunk 3: "entitled to 10 sick days per year. A doctor's note is required 
          for absences longer than 3 consecutive days. Unused sick days 
          do not carry over.  5.3 Parental"

Chunk 4: "Leave New parents are eligible for 12 weeks of paid parental 
          leave. This applies to birth, adoption, and foster care 
          placements. Leave must begin within 12 months..."
```

Problems:
- ❌ Chunk 2 mixes vacation and sick leave — confusing for the LLM
- ❌ Chunk 3 and 4 split "parental leave" across chunks
- ❌ No metadata about which section each chunk comes from

### ✅ Good Chunking: Section-Aware with Metadata

```
Chunk 1: {
  text: "Vacation Policy: Full-time employees receive 22 days of paid 
         vacation per year. Part-time employees receive vacation days 
         pro-rated based on their scheduled hours. Unused vacation days 
         can be carried over to the next year, up to a maximum of 5 days.",
  metadata: { section: "5.1 Vacation Policy", page: "Time Off" }
}

Chunk 2: {
  text: "Sick Leave: Employees are entitled to 10 sick days per year. 
         A doctor's note is required for absences longer than 3 consecutive 
         days. Unused sick days do not carry over.",
  metadata: { section: "5.2 Sick Leave", page: "Time Off" }
}

Chunk 3: {
  text: "Parental Leave: New parents are eligible for 12 weeks of paid 
         parental leave. This applies to birth, adoption, and foster care 
         placements. Leave must begin within 12 months of the qualifying event.",
  metadata: { section: "5.3 Parental Leave", page: "Time Off" }
}
```

Benefits:
- ✅ Each chunk is a complete, coherent topic
- ✅ Section headers added as prefix for context
- ✅ Metadata enables filtered search
- ✅ No information split across boundaries

---

## 10.6 Practical Chunking Tips

### Tip 1: Prepend Section Context

When a chunk might lose context on its own, prepend the section heading:

```csharp
// Instead of:
"Employees receive 22 days of paid vacation."

// Prepend context:
"[Employee Handbook > Section 5.1: Vacation Policy] Employees receive 
22 days of paid vacation."
```

The embedding will now understand that this chunk is about "vacation policy from the employee handbook."

### Tip 2: Don't Chunk Too Small

```
Too small (50 tokens): "Employees receive 22 days."
  → Missing: Who? Full-time? Part-time? Carry over rules?

Just right (200-400 tokens): The full section about vacation policy
  → Has complete, actionable information
```

### Tip 3: Keep Related Information Together

```
Bad: Split a table across two chunks
Bad: Split a code example across two chunks
Bad: Split a numbered list across two chunks

Good: Keep tables, code blocks, and lists as single chunks (even if larger)
```

### Tip 4: Handle Special Content

```csharp
// For tables: Keep the full table as one chunk
if (IsTable(content))
{
    yield return new Chunk(content, metadata);  // Don't split
}

// For code blocks: Keep complete code blocks together
if (IsCodeBlock(content))
{
    yield return new Chunk(content, metadata);  // Don't split
}

// For lists: Keep the entire list together if possible
if (IsList(content) && EstimateTokens(content) < maxTokens * 1.5)
{
    yield return new Chunk(content, metadata);  // Allow slightly larger
}
```

---

## 10.7 How Chunking Affects RAG Quality

| Aspect | Bad Chunking | Good Chunking |
|--------|-------------|---------------|
| **Retrieval precision** | Wrong chunks retrieved | Right chunks retrieved |
| **Answer quality** | LLM has incomplete info | LLM has complete context |
| **Hallucination** | Higher — LLM fills in gaps | Lower — facts are present |
| **Cost** | Higher — need more chunks for context | Lower — each chunk is self-contained |
| **User experience** | "The AI seems confused" | "The AI really understands our docs" |

### Real-World Example

```
Question: "How many vacation days do I get and can I carry them over?"

With bad chunking (vacation info split across chunks):
  Retrieved: Chunk about vacation days (no carry-over info)
  Answer: "You get 22 vacation days." (Incomplete!)

With good chunking (vacation info in one chunk):
  Retrieved: Complete vacation policy chunk
  Answer: "You get 22 vacation days per year. Unused days can be 
           carried over up to 5 days." (Complete! ✅)
```

---

## 10.8 Exercises

### Exercise 1: Manual Chunking
Take this text and manually create 3 chunks with proper overlap:

```
"Our support team is available Monday through Friday, 9 AM to 6 PM EST. 
Premium support includes 24/7 availability via phone and email. Standard 
support has a 24-hour response time for email inquiries. Premium support 
guarantees a 4-hour SLA for critical issues. All support requests should 
be submitted through the support portal at support.example.com. Please 
include your account ID and a detailed description of the issue."
```

### Exercise 2: Improve Bad Chunks
These chunks are poorly split. Rewrite them to be better:

```
Chunk 1: "The API rate limit is 100 requests per minute. If you exceed"
Chunk 2: "the limit, you'll receive a 429 Too Many Requests response."
```

### Exercise 3: Build a Chunker
Implement a sentence-based chunker in C# that:
- Splits at sentence boundaries
- Targets 300-token chunks
- Includes 75-token overlap
- Preserves paragraph structure

Test it on a few paragraphs of text and verify the chunks make sense.

---

> **Next**: [Part 11 — Building the First Real RAG App](Part-11_First-RAG-App.md) — where we put everything together and build an actual working RAG application.
