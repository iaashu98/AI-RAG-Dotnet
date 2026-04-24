# Part 19 — Exercises and Mini Projects

> **Goal**: Reinforce everything you've learned through practice problems and project ideas, building from simple exercises to a full capstone project.

---

## Section Exercises Summary

Here's a quick reference for all exercises mentioned throughout the handbook:

| Part | Topic | Exercises Included |
|------|-------|-------------------|
| Part 1 | Mental Model | Map the pattern, identify steps, spot the problem |
| Part 2 | Core Concepts | Token math, embedding intuition, hallucination risk |
| Part 3 | Architecture | Draw architecture, trace data, identify bottleneck |
| Part 4 | Semantic Kernel | Concept mapping, service identification, architecture thinking |
| Part 5 | Project Setup | Run app, system prompts, temperature experiments |
| Part 6 | OpenAI | Code explainer, structured output, conversation management |
| Part 7 | AWS Bedrock | Call Claude, generate embeddings, provider comparison |
| Part 8 | Local Models | Setup Ollama, local SK app, local embeddings |
| Part 9 | Vector Databases | Run pgvector, compare search methods, metadata filtering |
| Part 10 | Chunking | Manual chunking, improve bad chunks, build a chunker |
| Part 11 | First RAG App | Add documents, test edge cases, experiment with chunk size |
| Part 12 | SK Memory | Swap backend, multiple collections, document update |
| Part 13 | RAG API | PDF support, streaming, conversation history |
| Part 14 | AWS Hosting | Draw architecture, cost calculator, IAM policy |
| Part 15 | Azure Equivalent | Service mapping, Azure architecture, configuration |
| Part 16 | Common Mistakes | Spot mistakes, hallucination testing |
| Part 17 | Debugging | Add tracing, debug dashboard, diagnose bad answer |
| Part 18 | Production | Caching, rate limiting, cost dashboard |

---

## 19.1 Additional Exercises

### Easy Exercises

#### Exercise E1: Token Estimator Service
Build a simple service that estimates token count for any text. Compare your estimates against actual token counts from the OpenAI tokenizer.

```csharp
public interface ITokenEstimator
{
    int EstimateTokens(string text);
    bool FitsInContext(string text, int maxTokens);
    int EstimatePromptTokens(string systemPrompt, string context, string question);
}
```

**Acceptance criteria**:
- Estimates within 10% of actual token count
- Handles empty strings and null gracefully
- Has unit tests

#### Exercise E2: Multi-Format Document Loader
Extend the document loader to support:
- `.txt` files (already done)
- `.md` files (Markdown)
- `.csv` files (extract rows as individual chunks)

```csharp
public interface IDocumentParser
{
    bool CanParse(string fileName);
    string ExtractText(Stream content);
}

// Implement: TxtParser, MarkdownParser, CsvParser
```

#### Exercise E3: Relevance Score Visualization
Create a console app that:
1. Takes a question
2. Searches the vector store
3. Displays results as a horizontal bar chart in the terminal

```
Question: "How many vacation days?"

Results:
  vacation-policy.txt   ████████████████████ 0.91
  remote-work-policy.txt ██████████░░░░░░░░░░ 0.65
  expense-policy.txt     ████░░░░░░░░░░░░░░░░ 0.41
```

#### Exercise E4: Question Suggestor
After ingesting documents, generate 5 sample questions that the system can answer. Use the LLM with the chunk texts:

```
Prompt: "Based on these document excerpts, suggest 5 questions a user might ask:
[chunk texts]"
```

---

### Medium Exercises

#### Exercise M1: Hybrid Search
Combine keyword search with vector search:
1. Do a keyword search using SQL `LIKE` or full-text search
2. Do a vector similarity search
3. Merge and re-rank the results

Compare the accuracy against vector-only search for these questions:
- "What is the exact meal allowance?" (keyword search might win — exact number)
- "Can I work from home?" (vector search should win — synonym understanding)

#### Exercise M2: Re-Ranking Pipeline
Add a re-ranking step after vector search:
1. Retrieve top 10 chunks by vector similarity
2. Use the LLM to re-rank them by actual relevance to the question
3. Take the top 3 re-ranked chunks for the final answer

```csharp
public interface IReranker
{
    Task<List<RankedChunk>> RerankAsync(string question, 
        List<DocumentChunk> candidates, int topK = 3);
}
```

Hint: Ask the LLM to score each chunk's relevance on a scale of 1-10.

#### Exercise M3: Conversation Memory
Build a RAG system with conversation context:
- Track user sessions
- Include previous Q&A pairs in the context
- Handle follow-up questions like "Tell me more about that" or "What about overtime?"

```csharp
public class ConversationalRagService
{
    private readonly ConcurrentDictionary<string, ChatHistory> _sessions = new();
    
    public async Task<string> AskAsync(string sessionId, string question)
    {
        var history = _sessions.GetOrAdd(sessionId, _ => new ChatHistory(SYSTEM_PROMPT));
        // Use history for context continuity...
    }
}
```

#### Exercise M4: Document Comparison
Build a feature that can compare information across documents:

```
User: "Compare the vacation policy for full-time vs part-time employees"
System should:
1. Retrieve chunks about vacation for full-time
2. Retrieve chunks about vacation for part-time
3. Present a structured comparison
```

---

## 19.2 Mini-Project Ideas

### Mini-Project 1: API Documentation Bot

**Difficulty**: 🟡 Medium  
**Time**: 4-6 hours

Build a RAG system that ingests your own API documentation (Swagger/OpenAPI specs or Markdown docs) and answers developer questions.

**Features**:
- Ingest OpenAPI JSON/YAML specs
- Parse endpoints, request/response models, authentication info
- Answer questions like:
  - "How do I authenticate?"
  - "What's the endpoint for creating a user?"
  - "What does the /orders endpoint return?"
  - "What HTTP methods does the products endpoint support?"

**Learning focus**: Structured document parsing, technical content chunking.

---

### Mini-Project 2: Code Review Assistant

**Difficulty**: 🟡 Medium  
**Time**: 4-6 hours

Build a system that:
1. Ingests your team's coding standards document
2. Accepts a code snippet via API
3. Reviews the code against your standards

**Endpoints**:
```
POST /api/standards/upload    — Upload coding standards document
POST /api/review              — Submit code for review
```

**Request**:
```json
{
  "code": "public class userservice { ... }",
  "language": "csharp",
  "reviewType": "naming,patterns,security"
}
```

**Response**:
```json
{
  "issues": [
    {
      "severity": "warning",
      "rule": "Naming Convention",
      "description": "Class name 'userservice' should be PascalCase: 'UserService'",
      "standardReference": "Coding Standards, Section 3.1"
    }
  ]
}
```

**Learning focus**: Prompt engineering, structured output, domain-specific RAG.

---

### Mini-Project 3: Meeting Notes Q&A

**Difficulty**: 🟢 Easy-Medium  
**Time**: 3-4 hours

Build a system that:
1. Accepts meeting notes (text format)
2. Indexes them by date, attendees, and topics
3. Answers questions across all meetings

**Example questions**:
- "What was decided about the API redesign?"
- "When did we last discuss database migration?"
- "What action items does Sarah have?"

**Learning focus**: Metadata filtering, date-based search, multi-document search.

---

## 19.3 Capstone Project: Enterprise Knowledge Base

**Difficulty**: 🔴 Advanced  
**Time**: 15-20 hours

Build a production-like knowledge base system for a company with multiple departments.

### Requirements

**Core Features**:
1. **Multi-collection support**: HR, Engineering, Sales, Legal — each with their own documents
2. **Role-based access**: Users can only query documents they're authorized to see
3. **Document management API**: CRUD operations for documents with versioning
4. **RAG Q&A API**: Ask questions with automatic routing to the right collection
5. **Admin dashboard**: View usage stats, popular questions, poor-quality answers

### Technical Requirements

```
Architecture:
├── ASP.NET Core Web API
├── PostgreSQL + pgvector (or Qdrant)
├── Redis for caching
├── Semantic Kernel for AI orchestration
├── Clean Architecture (Domain / Application / Infrastructure / API)
└── Docker Compose for local development

Endpoints:
├── POST   /api/auth/login
├── POST   /api/documents/upload          (with collection/department)
├── GET    /api/documents                 (filtered by user's access)
├── DELETE /api/documents/{id}
├── PUT    /api/documents/{id}            (re-ingest with new version)
├── POST   /api/questions/ask             (with collection routing)
├── POST   /api/questions/ask/stream      (SSE streaming response)
├── GET    /api/admin/stats               (usage dashboard data)
├── GET    /api/admin/quality             (low-confidence answers log)
└── GET    /api/health
```

### Project Milestones

```
Week 1: Foundation
  □ Set up Clean Architecture project structure
  □ Configure Semantic Kernel with provider switching
  □ Implement document parsing and chunking
  □ Set up pgvector with Docker Compose
  □ Basic upload and ingest flow

Week 2: RAG Pipeline
  □ Implement vector search with metadata filtering
  □ Build prompt templates
  □ Implement the RAG query service
  □ Add conversation tracking
  □ Add streaming responses

Week 3: Production Features
  □ Add Redis caching for embeddings
  □ Implement rate limiting
  □ Add structured logging and tracing
  □ Add error handling and retry logic
  □ Build admin stats endpoint

Week 4: Polish
  □ Write integration tests
  □ Add Docker Compose for full stack
  □ Write API documentation
  □ Performance testing
  □ Add cost tracking
```

### Evaluation Criteria

| Criteria | What to Verify |
|----------|---------------|
| **Correctness** | Answers are grounded in documents, not hallucinated |
| **Architecture** | Clean separation of concerns, DI throughout |
| **Error handling** | Graceful handling of API failures, bad input |
| **Performance** | Response time < 5 seconds for most queries |
| **Security** | Input validation, no prompt injection, HTTPS |
| **Observability** | Structured logs, request tracing, metrics |
| **Testing** | Unit tests for services, integration tests for API |
| **Documentation** | README with setup instructions, API docs |

### Suggested Technology Stack

| Component | Technology |
|-----------|-----------|
| API | ASP.NET Core 8 |
| AI Orchestration | Semantic Kernel |
| LLM | OpenAI gpt-4o-mini (or Ollama for local) |
| Embeddings | text-embedding-3-small (or nomic-embed-text locally) |
| Vector DB | PostgreSQL + pgvector |
| Cache | Redis |
| Testing | xUnit + Moq |
| Containers | Docker Compose |
| CI/CD | GitHub Actions (optional) |

---

## 19.4 How to Approach the Capstone

Here's my advice as a senior engineer:

### 1. Start with the Simplest Working Version

```
Day 1: Console app that can ingest a text file and answer questions
Day 2: Wrap it in an API with two endpoints (upload + ask)
Day 3: Add pgvector for persistent storage
Day 4: Add caching, error handling, and logging
```

Don't build everything at once. Get a minimal version working first, then add features.

### 2. Don't Over-Engineer on Day 1

```
❌ Don't start with: microservices, event sourcing, CQRS
✅ Start with: monolith, simple services, in-memory storage

You can always refactor later. Understanding comes before architecture.
```

### 3. Test with Real Questions

After ingesting documents, sit down and ask 20 real questions. Note which ones:
- ✅ Work perfectly
- ⚠️ Give partial answers
- ❌ Give wrong answers

Then debug the failures using Part 17's systematic approach.

### 4. Measure Before Optimizing

```
Don't add caching until you measure that embedding calls are slow.
Don't add re-ranking until you measure that retrieval quality is poor.
Don't switch models until you measure that the current one is insufficient.
```

---

> **Next**: [Part 20 — Final Cheat Sheet](Part-20_Cheat-Sheet.md) — your quick reference for everything.
