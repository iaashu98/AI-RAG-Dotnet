# Part 8 — Using Local Models (Gemma, Llama)

> **Goal**: Learn how to run AI models locally on your machine, why you'd want to, and how to connect them to your C# applications and Semantic Kernel.

---

## 8.1 Why Run Models Locally?

### When Local Models Make Sense

| Reason | Explanation |
|--------|-------------|
| **Learning** | Experiment freely without paying per API call |
| **Privacy** | Data never leaves your machine |
| **Offline** | Works without internet connection |
| **Speed** | No network latency (if you have a good GPU) |
| **Cost** | Free after initial setup |
| **Compliance** | Some organizations prohibit sending data to external APIs |

### When Cloud Models Are Better

| Reason | Explanation |
|--------|-------------|
| **Quality** | GPT-4o and Claude 3.5 Sonnet are still better than local models |
| **Scale** | Your laptop can handle 1 user; cloud handles 10,000 |
| **Hardware** | Good local performance requires a decent GPU (8GB+ VRAM) |
| **Maintenance** | You manage model updates, cloud providers do it for you |

### The Bottom Line

> 💡 **Use local models for learning and development. Use cloud models for production.** The code structure is the same — only the endpoint changes.

---

## 8.2 Local Model Options

### The Models

| Model | Maker | Sizes | Good For | Hardware Needed |
|-------|-------|-------|----------|----------------|
| **Llama 3.1** | Meta | 8B, 70B | General purpose, excellent quality | 8B: 8GB RAM; 70B: 48GB+ RAM |
| **Gemma 2** | Google | 2B, 9B, 27B | Lightweight, efficient | 2B: 4GB RAM; 9B: 12GB RAM |
| **Mistral** | Mistral AI | 7B | European-focused, balanced | 8GB RAM |
| **Phi-3** | Microsoft | 3.8B, 14B | Compact but capable | 3.8B: 4GB RAM |
| **CodeGemma** | Google | 7B | Code generation | 8GB RAM |

### The Runners

These are tools that download, manage, and run local models:

| Tool | What It Does | Best For |
|------|-------------|----------|
| **Ollama** | CLI-based model runner | Developers, scripting, CI/CD |
| **LM Studio** | GUI-based model runner | Visual interface, beginners |
| **Docker** (+ Ollama) | Containerized model runtime | Teams, consistent environments |

---

## 8.3 Ollama — The Developer's Choice

Ollama is the **most popular way** to run local models. It's like Docker, but for AI models.

### Installing Ollama

```bash
# macOS
brew install ollama

# Or download from https://ollama.com/download

# Linux
curl -fsSL https://ollama.com/install.sh | sh

# Windows
# Download from https://ollama.com/download
```

### Starting Ollama

```bash
# Start the Ollama server (runs in background)
ollama serve

# Or it may auto-start after installation
```

### Downloading and Running Models

```bash
# Download and run Llama 3.1 (8B — the smallest, recommended for learning)
ollama run llama3.1

# This will:
# 1. Download the model (~4.7 GB) — one time only
# 2. Start an interactive chat session
# 3. You can type questions directly

# Download Gemma 2 (9B)
ollama run gemma2

# Download a smaller version (2B — runs on any machine)
ollama run gemma2:2b

# List downloaded models
ollama list

# Pull a model without running it
ollama pull llama3.1
ollama pull gemma2:9b
```

### Ollama Serves an OpenAI-Compatible API

This is the key insight: **Ollama exposes an API that's compatible with the OpenAI format**. This means any code that works with OpenAI can work with Ollama by just changing the URL.

```bash
# Ollama's API endpoint
# http://localhost:11434/v1/chat/completions   (OpenAI-compatible)
# http://localhost:11434/api/generate           (Ollama-native)

# Test it
curl http://localhost:11434/v1/chat/completions \
  -H "Content-Type: application/json" \
  -d '{
    "model": "llama3.1",
    "messages": [{"role": "user", "content": "Hello!"}]
  }'
```

### Backend Analogy

Ollama is like **running a database locally**:

```
PostgreSQL on your machine:     localhost:5432
Ollama on your machine:         localhost:11434

PostgreSQL in production:       rds.amazonaws.com:5432
OpenAI in production:           api.openai.com

Same client code, different connection strings.
```

---

## 8.4 Calling Ollama from C# with Semantic Kernel

Since Ollama is OpenAI-compatible, you can use the **same OpenAI connector** in Semantic Kernel:

```csharp
using Microsoft.SemanticKernel;

// ═══════════════════════════════════════════════════════════════
// Connect to Ollama's OpenAI-compatible endpoint
// ═══════════════════════════════════════════════════════════════
var kernel = Kernel.CreateBuilder()
    .AddOpenAIChatCompletion(
        modelId: "llama3.1",                                      // Model name in Ollama
        apiKey: "not-needed",                                      // Ollama doesn't need an API key
        endpoint: new Uri("http://localhost:11434")                // Ollama's endpoint
    )
    .Build();

// ═══════════════════════════════════════════════════════════════
// Use it exactly like OpenAI — no code changes!
// ═══════════════════════════════════════════════════════════════
var response = await kernel.InvokePromptAsync(
    "Explain the SOLID principles in C# in 5 bullet points."
);

Console.WriteLine(response);
```

### Multi-Turn with Ollama

```csharp
using Microsoft.SemanticKernel.ChatCompletion;

var chat = kernel.GetRequiredService<IChatCompletionService>();
var history = new ChatHistory("You are a helpful C# tutor. Be concise.");

history.AddUserMessage("What is the difference between an abstract class and an interface?");
var response1 = await chat.GetChatMessageContentAsync(history);
history.AddAssistantMessage(response1.Content!);
Console.WriteLine($"AI: {response1.Content}\n");

history.AddUserMessage("When should I prefer one over the other?");
var response2 = await chat.GetChatMessageContentAsync(history);
Console.WriteLine($"AI: {response2.Content}");
```

### Streaming with Ollama

```csharp
Console.Write("AI: ");
await foreach (var chunk in chat.GetStreamingChatMessageContentsAsync(history))
{
    Console.Write(chunk.Content);
}
Console.WriteLine();
```

---

## 8.5 Local Embeddings with Ollama

Ollama also supports embedding models — crucial for local RAG:

```bash
# Download an embedding model
ollama pull nomic-embed-text    # 768 dimensions, good quality
ollama pull all-minilm           # 384 dimensions, very small and fast
```

### Using Local Embeddings from C#

```csharp
using Microsoft.SemanticKernel;

var kernel = Kernel.CreateBuilder()
    .AddOpenAIChatCompletion(
        modelId: "llama3.1",
        apiKey: "not-needed",
        endpoint: new Uri("http://localhost:11434"))
    .AddOpenAITextEmbeddingGeneration(
        modelId: "nomic-embed-text",
        apiKey: "not-needed",
        endpoint: new Uri("http://localhost:11434"))
    .Build();

// Generate embeddings
var embeddingService = kernel.GetRequiredService<ITextEmbeddingGenerationService>();

var embedding = await embeddingService.GenerateEmbeddingAsync(
    "How do I process a refund?"
);

Console.WriteLine($"Dimensions: {embedding.Length}");  // 768 for nomic-embed-text
```

---

## 8.6 LM Studio — The Visual Alternative

If you prefer a GUI over a CLI, **LM Studio** is excellent.

### Installing LM Studio

1. Download from [lmstudio.ai](https://lmstudio.ai/)
2. Install and launch
3. Search for models in the UI (e.g., "llama 3.1", "gemma 2")
4. Download with one click
5. Load the model and start chatting in the UI

### LM Studio Also Serves an API

LM Studio can start a local server that's OpenAI-compatible:

1. Click the **"Local Server"** tab (left sidebar, looks like `<->`)
2. Load a model
3. Click "Start Server"
4. Server runs at `http://localhost:1234`

### Connecting from C#

```csharp
// LM Studio uses the same OpenAI-compatible API
var kernel = Kernel.CreateBuilder()
    .AddOpenAIChatCompletion(
        modelId: "loaded-model",                           // LM Studio model name
        apiKey: "not-needed",
        endpoint: new Uri("http://localhost:1234/v1")      // LM Studio's endpoint
    )
    .Build();

var response = await kernel.InvokePromptAsync("What is dependency injection?");
Console.WriteLine(response);
```

---

## 8.7 Running Ollama in Docker

For consistent environments across the team:

### Basic Docker Setup

```bash
# Pull the Ollama Docker image
docker pull ollama/ollama

# Run Ollama in Docker (CPU only)
docker run -d \
  --name ollama \
  -p 11434:11434 \
  -v ollama-data:/root/.ollama \
  ollama/ollama

# Run with GPU support (NVIDIA)
docker run -d \
  --name ollama \
  --gpus all \
  -p 11434:11434 \
  -v ollama-data:/root/.ollama \
  ollama/ollama

# Pull a model inside the container
docker exec ollama ollama pull llama3.1
docker exec ollama ollama pull nomic-embed-text
```

### Docker Compose (for your dev environment)

```yaml
# docker-compose.yml
version: '3.8'
services:
  ollama:
    image: ollama/ollama
    ports:
      - "11434:11434"
    volumes:
      - ollama-data:/root/.ollama
    # Uncomment for GPU support:
    # deploy:
    #   resources:
    #     reservations:
    #       devices:
    #         - capabilities: [gpu]

  # Optional: Add pgvector for your RAG database
  postgres:
    image: pgvector/pgvector:pg16
    ports:
      - "5432:5432"
    environment:
      POSTGRES_DB: ragdb
      POSTGRES_USER: postgres
      POSTGRES_PASSWORD: postgres
    volumes:
      - pgdata:/var/lib/postgresql/data

volumes:
  ollama-data:
  pgdata:
```

```bash
# Start everything
docker compose up -d

# Pull models
docker exec ollama ollama pull llama3.1
docker exec ollama ollama pull nomic-embed-text
```

> 💡 This `docker-compose.yml` gives you a complete local RAG development environment: AI models + vector database, all in containers.

---

## 8.8 Complete Local RAG Example

Let's build a fully local RAG system — no cloud services, no API keys:

```csharp
using Microsoft.SemanticKernel;
using Microsoft.SemanticKernel.ChatCompletion;
using Microsoft.SemanticKernel.Embeddings;

// ═══════════════════════════════════════════════════════════
// Setup — Everything runs locally via Ollama
// ═══════════════════════════════════════════════════════════
var kernel = Kernel.CreateBuilder()
    .AddOpenAIChatCompletion(
        modelId: "llama3.1",
        apiKey: "local",
        endpoint: new Uri("http://localhost:11434"))
    .AddOpenAITextEmbeddingGeneration(
        modelId: "nomic-embed-text",
        apiKey: "local",
        endpoint: new Uri("http://localhost:11434"))
    .Build();

var chatService = kernel.GetRequiredService<IChatCompletionService>();
var embeddingService = kernel.GetRequiredService<ITextEmbeddingGenerationService>();

// ═══════════════════════════════════════════════════════════
// Sample documents (in real app, these come from PDF parsing)
// ═══════════════════════════════════════════════════════════
var documents = new Dictionary<string, string>
{
    ["vacation"] = "Full-time employees receive 22 days of paid vacation per year. " +
                   "Vacation days do not roll over to the next year unless approved by manager.",
    ["sick-leave"] = "Employees are entitled to 10 sick days per year. " +
                     "A doctor's note is required for absences longer than 3 consecutive days.",
    ["remote-work"] = "Employees may work remotely up to 3 days per week with manager approval. " +
                      "Core hours are 10 AM to 3 PM in the employee's local time zone.",
    ["benefits"] = "Health insurance coverage begins on the first day of employment. " +
                   "The company covers 80% of premium costs for employees and 50% for dependents."
};

// ═══════════════════════════════════════════════════════════
// Generate embeddings for all documents
// ═══════════════════════════════════════════════════════════
Console.WriteLine("📚 Indexing documents...\n");
var indexedDocs = new List<(string Key, string Text, ReadOnlyMemory<float> Embedding)>();

foreach (var doc in documents)
{
    var embedding = await embeddingService.GenerateEmbeddingAsync(doc.Value);
    indexedDocs.Add((doc.Key, doc.Value, embedding));
    Console.WriteLine($"  ✅ Indexed: {doc.Key}");
}

// ═══════════════════════════════════════════════════════════
// Q&A Loop
// ═══════════════════════════════════════════════════════════
Console.WriteLine("\n🤖 Local RAG System Ready! Ask about company policies.\n");

while (true)
{
    Console.Write("You: ");
    var question = Console.ReadLine();
    if (string.IsNullOrWhiteSpace(question) || question == "exit") break;

    // Embed the question
    var questionEmbedding = await embeddingService.GenerateEmbeddingAsync(question);

    // Find top-2 most similar documents
    var topChunks = indexedDocs
        .Select(doc => (doc.Key, doc.Text, 
            Score: CosineSimilarity(questionEmbedding.Span, doc.Embedding.Span)))
        .OrderByDescending(x => x.Score)
        .Take(2)
        .ToList();

    Console.WriteLine($"\n  📎 Retrieved: {string.Join(", ", topChunks.Select(c => $"{c.Key} ({c.Score:F2})"))}");

    // Build prompt with retrieved context
    var context = string.Join("\n\n", topChunks.Select(c => c.Text));
    var history = new ChatHistory(
        "Answer questions using ONLY the provided context. " +
        "If the answer isn't in the context, say you don't have that information."
    );
    history.AddUserMessage($"Context:\n{context}\n\nQuestion: {question}");

    // Get answer from local LLM
    Console.Write("\n  AI: ");
    await foreach (var chunk in chatService.GetStreamingChatMessageContentsAsync(history))
    {
        Console.Write(chunk.Content);
    }
    Console.WriteLine("\n");
}

// ═══════════════════════════════════════════════════════════
// Cosine Similarity
// ═══════════════════════════════════════════════════════════
static float CosineSimilarity(ReadOnlySpan<float> a, ReadOnlySpan<float> b)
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

---

## 8.9 Pros and Cons: Local vs Cloud Models

| Aspect | Local Models | Cloud Models |
|--------|-------------|--------------|
| **Cost** | Free (after hardware) | Pay per token |
| **Privacy** | Data stays local | Data sent to provider |
| **Quality** | Good, but not top-tier | Best available (GPT-4o, Claude) |
| **Speed** | Depends on hardware (fast with GPU) | Consistent, fast |
| **Availability** | Your machine must be on | 99.9%+ uptime |
| **Scalability** | Single user | Thousands of users |
| **Setup** | Install Ollama, download model | Get API key |
| **Maintenance** | You manage updates | Provider manages |
| **Internet** | Not required | Required |
| **Hardware** | Needs decent CPU/GPU, 16GB+ RAM | Any machine with internet |

### Decision Matrix

```
Choose LOCAL when:
  ✅ Learning and experimenting
  ✅ Data can't leave your network
  ✅ You're building a prototype
  ✅ Cost is a concern (many experiments)
  ✅ You have a decent machine (16GB+ RAM, GPU is a bonus)

Choose CLOUD when:
  ✅ Building for production
  ✅ Need the best quality responses
  ✅ Need to serve multiple users
  ✅ Need enterprise SLAs
  ✅ Want minimal infrastructure management
```

---

## 8.10 Switching Between Local and Cloud

The beauty of Semantic Kernel is that switching is a configuration change:

```csharp
public static class AiServiceRegistration
{
    public static IKernelBuilder AddAiServices(
        this IKernelBuilder builder, 
        IConfiguration config)
    {
        var provider = config["AI:Provider"];
        
        return provider switch
        {
            "Ollama" => builder
                .AddOpenAIChatCompletion(
                    config["AI:ModelId"]!, "local",
                    new Uri(config["AI:Endpoint"]!))
                .AddOpenAITextEmbeddingGeneration(
                    config["AI:EmbeddingModel"]!, "local",
                    new Uri(config["AI:Endpoint"]!)),

            "OpenAI" => builder
                .AddOpenAIChatCompletion(
                    config["AI:ModelId"]!, config["AI:ApiKey"]!)
                .AddOpenAITextEmbeddingGeneration(
                    config["AI:EmbeddingModel"]!, config["AI:ApiKey"]!),

            "AzureOpenAI" => builder
                .AddAzureOpenAIChatCompletion(
                    config["AI:DeploymentName"]!, config["AI:Endpoint"]!, config["AI:ApiKey"]!)
                .AddAzureOpenAITextEmbeddingGeneration(
                    config["AI:EmbeddingDeployment"]!, config["AI:Endpoint"]!, config["AI:ApiKey"]!),

            _ => throw new InvalidOperationException($"Unknown provider: {provider}")
        };
    }
}
```

### Configuration Files

```json
// appsettings.Development.json (local model)
{
  "AI": {
    "Provider": "Ollama",
    "ModelId": "llama3.1",
    "EmbeddingModel": "nomic-embed-text",
    "Endpoint": "http://localhost:11434"
  }
}
```

```json
// appsettings.Production.json (cloud model)
{
  "AI": {
    "Provider": "OpenAI",
    "ModelId": "gpt-4o-mini",
    "EmbeddingModel": "text-embedding-3-small"
  }
}
```

> 💡 This is the **Strategy Pattern** in action — choose the AI provider at startup, and the rest of your application doesn't care which one is running.

---

## 8.11 Exercises

### Exercise 1: Set Up Ollama
Install Ollama, download `llama3.1` (8B), and have a conversation in the terminal. Then download `gemma2:2b` and compare the response quality.

### Exercise 2: Local SK App
Create a Semantic Kernel console app that connects to Ollama. Ask it the same question 3 times with temperature 0.0 and verify you get the same (or very similar) answers.

### Exercise 3: Local Embeddings
Using Ollama with `nomic-embed-text`:
1. Embed these three sentences: "I love programming", "Coding is my passion", "I enjoy cooking"
2. Calculate cosine similarity between all pairs
3. Verify that the first two have higher similarity than either has with the third

---

> **Next**: [Part 9 — Embeddings and Vector Databases](Part-09_Embeddings-and-Vector-Databases.md) — where we dive deep into the storage layer that makes RAG possible.
