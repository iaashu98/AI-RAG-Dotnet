# Part 2 — Core AI Concepts Explained Slowly

> **Goal**: Understand the key AI concepts you'll encounter when building RAG systems. Every concept is explained simply with backend analogies and examples.

---

## 2.1 Tokens

### Simple Explanation

A **token** is a piece of text that the LLM processes. It's not exactly a word — it's more like a "chunk" of text that the model was trained to recognize.

Roughly:
- **1 token ≈ 4 characters** in English
- **1 token ≈ 0.75 words**
- **100 tokens ≈ 75 words**

Examples:
```
"Hello"           → 1 token
"Hello, world!"   → 3 tokens  ("Hello", ",", " world", "!")
"Unbelievable"    → 3 tokens  ("Un", "believ", "able")
"C# programming"  → 3 tokens  ("C", "#", " programming")
```

### Backend Analogy

Think of tokens like **bytes in a network packet**. You don't send text over HTTP — you send bytes. Similarly, the LLM doesn't process words — it processes tokens. And just like bandwidth limits, **token limits define how much data you can send and receive**.

### Why Tokens Matter

| Aspect | Impact |
|--------|--------|
| **Cost** | You pay per token (input + output). More tokens = higher cost. |
| **Speed** | More tokens = slower response time. |
| **Limits** | Every model has a maximum token limit (context window). |
| **Billing** | Both your prompt AND the response count as tokens. |

### Quick Math

```
GPT-4o:            128,000 token context window ≈ 96,000 words
Claude 3.5 Sonnet:  200,000 token context window ≈ 150,000 words
Llama 3 (8B):        8,192 token context window ≈  6,000 words
```

So if you try to paste a 100-page PDF (≈40,000 words ≈53,000 tokens) into a model with an 8,000-token limit, it simply won't work.

> 💡 **Rule of thumb**: Always be aware of your token budget. It's like managing memory in a constrained environment.

---

## 2.2 Prompt

### Simple Explanation

A **prompt** is the text you send to the LLM. It's your input — the question, instruction, or context you provide.

```
// Simple prompt
"What is dependency injection?"

// Structured prompt
"You are a senior .NET engineer. Explain dependency injection 
in simple terms with a C# example. Keep it under 200 words."

// RAG prompt (with context)
"Using the following documentation, answer the user's question.

Documentation:
[... retrieved chunks here ...]

Question: How do I configure Serilog in ASP.NET Core?"
```

### Backend Analogy

A prompt is like an **HTTP request body**. Just like a well-structured request gets a better response from your API, a well-structured prompt gets a better response from the LLM.

| HTTP Request | LLM Prompt |
|-------------|------------|
| Request headers | System message (role/instructions) |
| Query parameters | Constraints (tone, length, format) |
| Request body | The actual question + context |

### Why Prompt Quality Matters

The same question asked differently produces dramatically different results:

```
❌ Bad prompt:   "Tell me about DI"
✅ Good prompt:  "Explain dependency injection in C# for someone who 
                  understands interfaces but hasn't used DI containers. 
                  Include a before/after code example."
```

> 💡 **Prompt engineering** is the art of writing prompts that consistently produce good results. In a RAG system, prompt construction is automated — your code builds the prompt by combining the user's question with retrieved data.

---

## 2.3 Completion

### Simple Explanation

A **completion** is the LLM's response — the text it generates based on your prompt. It's called a "completion" because the LLM is literally "completing" the text you started.

```
Prompt:     "The three pillars of observability are"
Completion: "logs, metrics, and traces. Logs provide detailed records..."
```

### Backend Analogy

If the prompt is the **HTTP request**, the completion is the **HTTP response**. Just like an API response, a completion can be:
- Streamed (tokens arrive one at a time, like Server-Sent Events)
- Returned all at once (like a regular JSON response)

### Types of Completion APIs

| API Type | How It Works | Use Case |
|----------|-------------|----------|
| **Chat Completion** | Send messages (system + user + assistant), get a response | Conversations, Q&A |
| **Text Completion** | Send raw text, get continuation | Simple text generation |
| **Function Calling** | LLM decides to call a function you defined | Tool use, structured output |

In modern RAG systems, you'll almost always use **Chat Completion**.

---

## 2.4 Context Window

### Simple Explanation

The **context window** is the maximum amount of text (in tokens) that the LLM can "see" at once. It includes **both** your prompt AND the response.

```
Context Window = Input Tokens + Output Tokens

Example with 8,000 token window:
  Your prompt:    5,000 tokens
  Available for response: 3,000 tokens
```

### Backend Analogy

The context window is like **RAM for a process**. You have a fixed amount, and everything — your input, the context documents, and the response — must fit within it.

```
Think of it like a MAX_REQUEST_SIZE in your API:
  - If your request body is too large, it gets rejected (413 Payload Too Large)
  - If your context is too large, tokens get truncated or the request fails
```

### Why This Matters for RAG

In a RAG system, your prompt includes:
1. System instructions (~200 tokens)
2. Retrieved document chunks (~2,000-6,000 tokens)
3. The user's question (~50 tokens)
4. Room for the answer (~1,000-2,000 tokens)

If you retrieve too many chunks, you'll **overflow the context window**. This is why **chunking strategy** (Part 10) and **retrieval limits** matter so much.

### Context Window Sizes of Popular Models

| Model | Context Window | Approximate Words |
|-------|---------------|-------------------|
| GPT-4o | 128K tokens | ~96,000 words |
| GPT-4o-mini | 128K tokens | ~96,000 words |
| Claude 3.5 Sonnet | 200K tokens | ~150,000 words |
| Llama 3.1 (8B) | 128K tokens | ~96,000 words |
| Llama 3.1 (70B) | 128K tokens | ~96,000 words |
| Gemma 2 (9B) | 8K tokens | ~6,000 words |
| Amazon Titan | 8K tokens | ~6,000 words |

> 💡 A larger context window doesn't always mean better. More context = more cost, more latency, and the LLM might "lose focus" on what matters (the "lost in the middle" problem).

---

## 2.5 Embeddings

### Simple Explanation

An **embedding** is a way to convert text into a list of numbers (a vector) that captures the **meaning** of the text.

```
"How do I get a refund?"     → [0.23, -0.45, 0.87, 0.12, ..., 0.34]  (1536 numbers)
"Return policy information"  → [0.21, -0.43, 0.85, 0.14, ..., 0.32]  (1536 numbers)
"Best pizza in New York"     → [0.91, 0.12, -0.67, 0.45, ..., -0.22] (1536 numbers)
```

Notice:
- The first two are **semantically similar** (both about refunds/returns), so their numbers are close.
- The third one is **totally different**, so its numbers are far apart.

### Backend Analogy

Think of embeddings as a **hash function for meaning**.

```
Regular hash (exact matching):
  MD5("hello")  = 5d41402abc4b2a76b9719d911017c592
  MD5("Hello")  = 8b1a9953c4611296a827abf8c47804d7  ← Totally different!

Embedding (meaning matching):
  Embed("hello")   = [0.23, 0.45, ...]
  Embed("Hello")   = [0.23, 0.45, ...]  ← Almost the same!
  Embed("hi there") = [0.22, 0.44, ...]  ← Still close! (same meaning)
```

A hash gives the same output for the same input. An embedding gives **similar output for similar meaning**, even if the words are completely different.

### How Embeddings Are Generated

You don't create embeddings yourself. You call an **embedding model** (a specialized AI model) that converts text into vectors.

```csharp
// Conceptually:
var embedding = await embeddingModel.GenerateEmbedding("How do I get a refund?");
// Returns: float[] with 1536 values (for OpenAI's text-embedding-3-small)
```

Common embedding models:

| Model | Dimensions | Provider |
|-------|-----------|----------|
| text-embedding-3-small | 1536 | OpenAI |
| text-embedding-3-large | 3072 | OpenAI |
| Amazon Titan Embed | 1024 | AWS Bedrock |
| Gemma Embedding | 768 | Google |
| all-MiniLM-L6-v2 | 384 | Open source (runs locally) |

### Why Embeddings Matter in RAG

Embeddings are **how you search for relevant documents by meaning, not keywords**.

```
User question: "Can I get my money back?"

Keyword search: Looks for "money" and "back" → Might miss documents about "refunds"
Embedding search: Understands "money back" ≈ "refund" → Finds the refund policy ✅
```

---

## 2.6 Vector Similarity

### Simple Explanation

**Vector similarity** measures how "close" two embeddings are in meaning. The closer the vectors, the more similar the texts.

The most common measure is **cosine similarity**, which returns a value between -1 and 1:
- **1.0** = Identical meaning
- **0.8-0.9** = Very similar
- **0.5-0.7** = Somewhat related
- **0.0** = Unrelated
- **-1.0** = Opposite meaning

### How It Works (Simplified)

Imagine embeddings as **arrows pointing in directions** in a high-dimensional space:

```
"refund policy"   ──────→  (points northeast)
"return items"    ──────→  (points near-northeast)  ← Similar direction!
"pizza recipe"    ──────→  (points southwest)        ← Very different direction!
```

Cosine similarity measures the **angle** between two arrows:
- Small angle → similar meaning → high similarity score
- Large angle → different meaning → low similarity score

### Backend Analogy

Vector similarity is like a **fuzzy WHERE clause**:

```sql
-- Traditional SQL (exact match):
SELECT * FROM documents WHERE topic = 'refund policy'

-- Vector similarity (meaning match):
SELECT * FROM documents ORDER BY similarity(embedding, query_embedding) DESC LIMIT 5
```

Instead of matching exact values, you're finding the **nearest neighbors** by meaning.

### In RAG Terms

```
User asks: "What happens if I'm late to work?"

Vector DB searches all document chunks:
  Chunk 1: "Attendance Policy, Section 3..."     → Similarity: 0.89 ✅
  Chunk 2: "Remote work guidelines..."           → Similarity: 0.72
  Chunk 3: "Benefits enrollment period..."       → Similarity: 0.31
  Chunk 4: "Office kitchen rules..."             → Similarity: 0.15

Top result: Chunk 1 (highest similarity) → This gets sent to the LLM
```

---

## 2.7 Chunking

### Simple Explanation

**Chunking** is the process of splitting a large document into smaller pieces (chunks) that can be individually embedded and searched.

### Why Chunking Is Necessary

You can't embed an entire 50-page document as one vector because:
1. **Embedding models have input limits** (~8,000 tokens typically)
2. **One vector can't capture the meaning of 50 different topics**
3. **You want to retrieve specific, relevant sections** — not the entire document

### Backend Analogy

Chunking is like **database normalization**. Instead of storing one massive blob of text, you break it into logical, searchable units — like breaking a monolith into microservices.

```
Without chunking (monolith):
  Document → [One giant embedding] → Too vague to search accurately

With chunking (microservices):
  Document → [Chunk 1 embedding] → Specific and searchable
              [Chunk 2 embedding] → Specific and searchable
              [Chunk 3 embedding] → Specific and searchable
```

### Chunking Strategies (Preview)

| Strategy | How It Works | Best For |
|----------|-------------|----------|
| Fixed size | Split every N characters/tokens | Simple, predictable |
| Sentence-based | Split at sentence boundaries | Preserves readability |
| Paragraph-based | Split at paragraph breaks | Natural context units |
| Semantic | Split at topic changes | Highest quality, most complex |
| Overlap | Each chunk includes part of the previous | Avoids losing context at boundaries |

We'll cover chunking in depth in **Part 10**.

---

## 2.8 Hallucination

### Simple Explanation

**Hallucination** is when the LLM generates information that sounds correct and confident but is **completely made up**.

```
You: "What's the AWS SDK version for .NET 8 Bedrock integration?"
LLM: "The latest version is AWSSDK.BedrockRuntime 4.2.1" 
     (This version doesn't exist — the LLM invented it)
```

### Why It Happens

The LLM doesn't "know" facts. It predicts the most likely next word. Sometimes the most likely-sounding sequence of words is **factually wrong**.

### Backend Analogy

Hallucination is like a **service that never returns 404**.

```csharp
// A service that hallucinate:
public Product GetProduct(int id)
{
    var product = _db.Find(id);
    if (product == null)
    {
        // Instead of returning null/404, it makes something up!
        return new Product { Name = "Widget Pro X", Price = 29.99m };
    }
    return product;
}
```

### How RAG Reduces Hallucination

By giving the LLM actual documents and instructing it to answer **only from those documents**, you dramatically reduce hallucination:

```
Prompt: "Answer ONLY using the provided context. 
         If the answer is not in the context, say 'I don't have that information.'"
```

> ⚠️ RAG doesn't **eliminate** hallucination — it **reduces** it significantly. The LLM might still occasionally make things up. This is why you should always design systems with validation in mind.

---

## 2.9 Temperature

### Simple Explanation

**Temperature** controls how "creative" or "random" the LLM's responses are.

| Temperature | Behavior | Use Case |
|-------------|----------|----------|
| **0.0** | Most deterministic, always picks the most likely word | Fact-based Q&A, RAG systems |
| **0.3-0.5** | Slightly creative, mostly consistent | Summarization, balanced responses |
| **0.7** | More creative, varied responses each time | Creative writing, brainstorming |
| **1.0+** | Very creative, sometimes nonsensical | Poetry, experimental use |

### Backend Analogy

Temperature is like a **load balancer strategy**:

```
Temperature 0.0 = Round-robin (deterministic, same every time)
Temperature 0.3 = Weighted random (mostly predictable, slight variation)
Temperature 1.0 = Random (unpredictable distribution)
```

Or think of it like **randomness in a test data generator**:

```csharp
// Temperature 0.0 — Always returns "Paris"
return "Paris";

// Temperature 0.3 — Usually returns "Paris", occasionally "the city of Paris"
return random.NextDouble() < 0.8 ? "Paris" : "the city of Paris, France";

// Temperature 1.0 — Returns all kinds of things
return random.Choice("Paris", "the City of Lights", "France's capital", "a beautiful metropolis");
```

### For RAG Systems

> 💡 **Always use low temperature (0.0 - 0.3) for RAG systems.** You want factual, consistent answers based on your documents — not creative interpretations.

---

## 2.10 Why Embeddings Are Not "Magic"

This is important to understand. Embeddings are powerful but they have real limitations.

### What Embeddings CAN Do

✅ Understand that "car" and "automobile" are similar  
✅ Understand that "How do I return an item?" is similar to "refund policy"  
✅ Group related concepts together  
✅ Work across languages (multilingual models)  

### What Embeddings CANNOT Do

❌ Understand negation well ("is" vs "is not" might produce similar embeddings)  
❌ Handle very long text (they summarize meaning, losing details)  
❌ Understand complex logic ("If A then B, unless C")  
❌ Replace domain-specific knowledge (they generalize)  

### Backend Analogy

Embeddings are like a **hash function**:
- Great at quickly finding similar items
- Not a replacement for exact matching
- Lossy — some information is lost in the conversion
- Different embedding models produce different quality results (like different hash algorithms)

### Practical Implication

```
Document: "Employees are NOT eligible for overtime if they are salaried."

User question: "Am I eligible for overtime?"

The embedding might match this document highly because it contains 
"eligible" and "overtime" — but the actual answer requires understanding
the negation "NOT eligible" and the condition "if salaried."

The embeddings found the right chunk. The LLM needs to correctly 
interpret the meaning. Both parts matter.
```

> 💡 **Embeddings get you to the right neighborhood. The LLM reads the actual text.** Embeddings are the retrieval mechanism, not the understanding mechanism.

---

## 2.11 Putting It All Together

Here's how all these concepts work together in a RAG system:

```
1. DOCUMENT INGESTION:
   ├── Read document
   ├── CHUNKING: Split into ~500-token chunks
   ├── EMBEDDINGS: Convert each chunk to a vector (1536 numbers)
   └── Store chunks + vectors in a VECTOR DATABASE

2. USER QUERY:
   ├── User sends a PROMPT: "What's the PTO policy?"
   ├── Convert question to EMBEDDING
   ├── VECTOR SIMILARITY: Find top-5 most similar chunks
   ├── Build final prompt:
   │     System: "Answer only from context" (TEMPERATURE: 0.1)
   │     Context: [retrieved chunks]
   │     User: "What's the PTO policy?"
   ├── Check CONTEXT WINDOW: Total TOKENS < model limit
   ├── Send to LLM → Get COMPLETION
   └── Return answer (reduced HALLUCINATION because grounded in docs)
```

### Concept Relationship Map

```
┌─────────┐     produces      ┌──────────┐
│  Text   │─────────────────▶│ Tokens   │
│ (Prompt)│                   │ (pieces) │
└─────────┘                   └──────────┘
     │                             │
     │  embedded by                │ counted against
     ▼                             ▼
┌─────────────┐            ┌──────────────┐
│ Embeddings  │            │   Context    │
│ (vectors)   │            │   Window     │
└─────────────┘            │  (limit)     │
     │                     └──────────────┘
     │  compared via              │
     ▼                            │ constrains
┌──────────────┐                  ▼
│   Vector     │           ┌──────────────┐
│  Similarity  │           │ Completion   │─── controlled by ──▶ Temperature
│  (search)    │           │ (response)   │
└──────────────┘           └──────────────┘
     │                            │
     │  might cause               │ reduces
     ▼                            ▼
┌──────────────┐           ┌──────────────┐
│  Chunking    │           │ Hallucination│
│  (splits)    │           │  (errors)    │
└──────────────┘           └──────────────┘
```

---

## 2.12 Quick Reference Card

| Concept | One-Line Definition | Backend Analogy |
|---------|-------------------|-----------------|
| **Token** | The smallest unit of text the LLM processes | Byte in a network packet |
| **Prompt** | Your input to the LLM | HTTP request body |
| **Completion** | The LLM's response | HTTP response body |
| **Context Window** | Maximum tokens (input + output) | Max request size / RAM |
| **Embedding** | Text converted to numbers representing meaning | Hash of meaning |
| **Vector Similarity** | How close two embeddings are | Fuzzy WHERE clause |
| **Chunking** | Splitting documents into searchable pieces | Database normalization |
| **Hallucination** | LLM making up false but plausible info | Service that never returns 404 |
| **Temperature** | Controls randomness/creativity | Load balancer strategy |

---

## 2.13 Exercises

### Exercise 1: Token Math
Your model has a 4,096 token context window. You want to:
- Send 200 tokens of system instructions
- Include retrieved document chunks
- Reserve 500 tokens for the response
- The user's question is about 50 tokens

**How many tokens of document context can you include?** Show your math.

### Exercise 2: Embedding Intuition
Rank these pairs from most similar to least similar (by meaning):
1. "machine learning" vs "artificial intelligence"
2. "machine learning" vs "washing machine"
3. "machine learning" vs "learning to cook"

Explain your ranking.

### Exercise 3: Spot the Hallucination Risk
Your RAG system retrieves this chunk:
> "Premium plan users get priority support with 4-hour SLA during business hours."

The user asks: "How fast will I get support?"

What could go wrong if:
- The user is on the Free plan?
- The LLM doesn't know which plan the user is on?

How would you improve the system to handle this?

---

> **Next**: [Part 3 — The Architecture of a RAG System](Part-03_Architecture-of-RAG.md) — where we design the full end-to-end system architecture with flow diagrams and clear component boundaries.
