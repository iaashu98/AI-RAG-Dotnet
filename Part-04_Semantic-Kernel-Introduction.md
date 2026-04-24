# Part 4 — C# and Semantic Kernel Introduction

> **Goal**: Understand what Semantic Kernel is, why you should use it, and how its concepts map to things you already know from ASP.NET Core and Dependency Injection.

---

## 4.1 What Is Semantic Kernel?

**Semantic Kernel (SK)** is an open-source SDK from Microsoft that helps you integrate AI services (LLMs, embeddings, memory) into your C# applications.

Think of it as the **"ASP.NET Core of AI"** — a framework that provides structure, abstractions, and DI-friendly patterns for working with AI.

### The One-Liner

> Semantic Kernel is an **orchestration layer** that connects your C# code to AI models (OpenAI, Azure, Bedrock, local models) through a clean, pluggable architecture.

### Without Semantic Kernel

```csharp
// You'd manually do all of this:
var httpClient = new HttpClient();
httpClient.DefaultRequestHeaders.Add("Authorization", $"Bearer {apiKey}");

var request = new
{
    model = "gpt-4o",
    messages = new[]
    {
        new { role = "system", content = "You are a helpful assistant." },
        new { role = "user", content = "What is dependency injection?" }
    },
    temperature = 0.1
};

var json = JsonSerializer.Serialize(request);
var content = new StringContent(json, Encoding.UTF8, "application/json");
var response = await httpClient.PostAsync("https://api.openai.com/v1/chat/completions", content);
var body = await response.Content.ReadAsStringAsync();
// Parse the response JSON manually...
// Handle errors manually...
// Handle retries manually...
// Handle streaming manually...
```

### With Semantic Kernel

```csharp
// Clean, abstracted, DI-friendly:
var kernel = Kernel.CreateBuilder()
    .AddOpenAIChatCompletion("gpt-4o", apiKey)
    .Build();

var response = await kernel.InvokePromptAsync("What is dependency injection?");
Console.WriteLine(response);
```

### Why the Difference Matters

| Aspect | Raw HTTP | Semantic Kernel |
|--------|----------|-----------------|
| **Code complexity** | 30+ lines per call | 3-5 lines |
| **Error handling** | Manual | Built-in |
| **Retry logic** | Manual | Built-in (via HttpClientFactory) |
| **Provider switching** | Rewrite everything | Change one line |
| **Streaming** | Complex SSE parsing | Built-in async enumerable |
| **Memory/RAG** | Build from scratch | Built-in memory patterns |
| **Plugins/Tools** | Custom implementation | Native plugin system |
| **Testability** | Hard to mock | Interface-based, easy to mock |

---

## 4.2 Why Use Semantic Kernel Instead of Raw HTTP Calls?

As a backend engineer, you already know why frameworks matter. Here's the AI-specific reasoning:

### Reason 1: Provider Abstraction

Today you use OpenAI. Tomorrow you might switch to Azure OpenAI or AWS Bedrock. With Semantic Kernel:

```csharp
// Today: OpenAI
builder.AddOpenAIChatCompletion("gpt-4o", openAiKey);

// Tomorrow: Azure OpenAI (change one line)
builder.AddAzureOpenAIChatCompletion("gpt-4o", endpoint, azureKey);

// Next week: Local model via Ollama (change one line)
builder.AddOpenAIChatCompletion("llama3.1", endpoint: new Uri("http://localhost:11434"));
```

Your business logic **never changes**. Only the configuration changes. Sound familiar? It's the same principle as swapping `IUserRepository` implementations in DI.

### Reason 2: Built-in Memory and RAG Support

Semantic Kernel has first-class support for:
- Storing embeddings
- Searching similar content
- Managing conversation history

You don't have to build the RAG pipeline from scratch — SK provides abstractions for each component.

### Reason 3: Plugin System for Tool Use

LLMs can call functions (tools) that you define. SK makes this trivial:

```csharp
public class WeatherPlugin
{
    [KernelFunction, Description("Gets the weather for a city")]
    public string GetWeather(string city) => $"The weather in {city} is sunny, 72°F";
}

kernel.Plugins.AddFromObject(new WeatherPlugin());
```

The LLM can now decide on its own to call `GetWeather("Seattle")` when the user asks "What's the weather like in Seattle?"

### Reason 4: It Plays Well with ASP.NET Core

SK is designed for the .NET ecosystem:
- Uses `IServiceCollection` for DI registration
- Uses `ILogger` for logging
- Uses `HttpClientFactory` for HTTP calls
- Supports `IAsyncEnumerable` for streaming
- Works with `Microsoft.Extensions.Configuration`

---

## 4.3 Main Concepts of Semantic Kernel

Let's map each SK concept to something you already know.

### 4.3.1 The Kernel

**What it is**: The central orchestrator — the main object that holds everything together (AI services, plugins, configuration).

**ASP.NET Core equivalent**: It's like `WebApplication` or `IServiceProvider`. It's the root object from which you access everything.

```csharp
// ASP.NET Core
var builder = WebApplication.CreateBuilder(args);
builder.Services.AddScoped<IUserService, UserService>();
var app = builder.Build();

// Semantic Kernel
var builder = Kernel.CreateBuilder();
builder.AddOpenAIChatCompletion("gpt-4o", apiKey);
var kernel = builder.Build();
```

| ASP.NET Core | Semantic Kernel |
|--------------|-----------------|
| `WebApplicationBuilder` | `KernelBuilder` |
| `WebApplication` | `Kernel` |
| `IServiceCollection` | `KernelBuilder.Services` |
| `IServiceProvider` | `Kernel.Services` |

### 4.3.2 AI Services

**What they are**: The backends that do the actual AI work — chat completion, embedding generation, image generation, etc.

**ASP.NET Core equivalent**: Like registered services in DI. You register them during setup and resolve them when needed.

```csharp
// Register AI services (like adding services in Startup)
var builder = Kernel.CreateBuilder();

// Chat completion service (for generating text)
builder.AddOpenAIChatCompletion("gpt-4o", apiKey);

// Embedding service (for RAG)
builder.AddOpenAITextEmbeddingGeneration("text-embedding-3-small", apiKey);

var kernel = builder.Build();

// Use them (like injecting services)
var chatService = kernel.GetRequiredService<IChatCompletionService>();
var embedService = kernel.GetRequiredService<ITextEmbeddingGenerationService>();
```

Available AI Service interfaces:

| Interface | Purpose | Used For |
|-----------|---------|----------|
| `IChatCompletionService` | Generate text responses | Answering questions |
| `ITextEmbeddingGenerationService` | Generate embeddings | Converting text to vectors |
| `ITextGenerationService` | Generate text (non-chat) | Simple text completion |
| `IAudioToTextService` | Speech to text | Voice input |
| `ITextToImageService` | Generate images | Image creation |

### 4.3.3 Plugins

**What they are**: Collections of functions that the LLM can call. They let the AI interact with your backend systems.

**ASP.NET Core equivalent**: Like Controllers or Service classes — they expose capabilities that can be invoked.

```csharp
// A Plugin is just a class with [KernelFunction] methods
public class OrderPlugin
{
    private readonly IOrderRepository _orderRepo;

    public OrderPlugin(IOrderRepository orderRepo)
    {
        _orderRepo = orderRepo;
    }

    [KernelFunction, Description("Gets order details by order ID")]
    public async Task<OrderDto> GetOrderAsync(
        [Description("The order ID to look up")] string orderId)
    {
        var order = await _orderRepo.GetByIdAsync(orderId);
        return order.ToDto();
    }

    [KernelFunction, Description("Cancels an order")]
    public async Task<string> CancelOrderAsync(
        [Description("The order ID to cancel")] string orderId)
    {
        await _orderRepo.CancelAsync(orderId);
        return $"Order {orderId} has been cancelled.";
    }
}

// Register the plugin
kernel.Plugins.AddFromObject(new OrderPlugin(orderRepo));
```

**How it works at runtime:**

```
User: "Cancel my order #12345"
  ↓
LLM sees the available plugins and decides:
  "I should call CancelOrderAsync with orderId='12345'"
  ↓
SK executes the function
  ↓
LLM uses the result to respond:
  "Your order #12345 has been cancelled successfully."
```

### 4.3.4 Functions (Kernel Functions)

**What they are**: Individual callable methods within a plugin. There are two types:
1. **Native Functions**: C# methods decorated with `[KernelFunction]`
2. **Prompt Functions**: Template-based prompts that the kernel executes

**ASP.NET Core equivalent**:
- Native Functions = Controller action methods
- Prompt Functions = Razor views (templates that get rendered)

```csharp
// Native Function (C# code)
[KernelFunction, Description("Calculates shipping cost")]
public decimal CalculateShipping(double weightKg, string destination)
{
    return (decimal)(weightKg * 2.5) + (destination == "international" ? 15.0m : 5.0m);
}

// Prompt Function (template)
var summarizeFunction = kernel.CreateFunctionFromPrompt(
    "Summarize the following text in {{$maxWords}} words or less:\n\n{{$input}}",
    functionName: "Summarize",
    description: "Summarizes text"
);

// Call a prompt function
var result = await kernel.InvokeAsync(summarizeFunction, new()
{
    { "input", longText },
    { "maxWords", "100" }
});
```

### 4.3.5 Prompt Templates

**What they are**: Reusable prompt patterns with variables (using `{{$variable}}` syntax).

**ASP.NET Core equivalent**: Like Razor templates or string interpolation — parameterized text that gets filled at runtime.

```csharp
// Simple prompt template
var template = """
    You are a {{$role}}. 
    Answer the following question in a {{$tone}} tone.
    
    Context:
    {{$context}}
    
    Question: {{$question}}
    """;

var function = kernel.CreateFunctionFromPrompt(template);

var result = await kernel.InvokeAsync(function, new()
{
    { "role", "technical support agent" },
    { "tone", "friendly and professional" },
    { "context", retrievedChunks },
    { "question", userQuestion }
});
```

**Why templates matter for RAG:**

In a RAG system, your prompt is constructed programmatically — it has fixed structure (system instructions, context section, question section) with variable content (the actual chunks and question). Templates make this clean and maintainable.

### 4.3.6 Memory

**What it is**: SK's abstraction for storing and retrieving embeddings. It's the RAG-specific part of Semantic Kernel.

**ASP.NET Core equivalent**: Like `IMemoryCache` or `IDistributedCache`, but for semantic search instead of key-value lookup.

```csharp
// Save a memory (stores text + its embedding)
await memory.SaveInformationAsync(
    collection: "company-policies",
    text: "Employees receive 22 days of paid vacation per year.",
    id: "vacation-policy-1",
    description: "Vacation policy details"
);

// Search memory by semantic similarity
var results = await memory.SearchAsync(
    collection: "company-policies",
    query: "How many PTO days do I get?",
    limit: 5,
    minRelevanceScore: 0.7
).ToListAsync();

foreach (var result in results)
{
    Console.WriteLine($"Score: {result.Relevance}");
    Console.WriteLine($"Text: {result.Metadata.Text}");
}
```

---

## 4.4 How Semantic Kernel Concepts Map to ASP.NET Core

Here's the complete mapping:

| ASP.NET Core Concept | Semantic Kernel Equivalent | What It Does |
|---------------------|---------------------------|-------------|
| `WebApplicationBuilder` | `KernelBuilder` | Configures and builds the main object |
| `WebApplication` | `Kernel` | The runtime object you use |
| `IServiceCollection` | `KernelBuilder.Services` | Registers services |
| `IServiceProvider` | `Kernel.Services` | Resolves services |
| Controller | Plugin | Groups related functions |
| Action method | Kernel Function | Individual callable operation |
| Razor View | Prompt Template | Parameterized text template |
| `IMemoryCache` | Semantic Memory | Store and retrieve data |
| Middleware | Filters / Hooks | Cross-cutting concerns |
| `HttpContext` | `KernelArguments` | Per-request context/parameters |
| `IOptions<T>` | `PromptExecutionSettings` | Configuration for AI calls |

---

## 4.5 Semantic Kernel Architecture Overview

```
┌──────────────────────────────────────────────────────────┐
│                    YOUR APPLICATION                       │
│                                                          │
│  ┌────────────────────────────────────────────────────┐  │
│  │                    KERNEL                          │  │
│  │                                                    │  │
│  │  ┌───────────┐  ┌───────────┐  ┌───────────────┐  │  │
│  │  │  Plugins  │  │ Functions │  │   Prompt      │  │  │
│  │  │           │  │           │  │   Templates   │  │  │
│  │  └───────────┘  └───────────┘  └───────────────┘  │  │
│  │                                                    │  │
│  │  ┌─────────────────────────────────────────────┐  │  │
│  │  │              AI SERVICES                    │  │  │
│  │  │                                             │  │  │
│  │  │  ┌─────────┐ ┌───────────┐ ┌────────────┐  │  │  │
│  │  │  │  Chat   │ │ Embedding │ │   Memory   │  │  │  │
│  │  │  │ Service │ │  Service  │ │  Service   │  │  │  │
│  │  │  └────┬────┘ └─────┬─────┘ └─────┬──────┘  │  │  │
│  │  └───────│───────────│─────────────│──────────┘  │  │
│  └──────────│───────────│─────────────│──────────────┘  │
│             │           │             │                   │
└─────────────│───────────│─────────────│───────────────────┘
              │           │             │
    ┌─────────▼──┐ ┌──────▼─────┐ ┌────▼────────┐
    │  OpenAI /  │ │  Embedding │ │  Vector DB  │
    │  Bedrock / │ │  Model     │ │  (pgvector/ │
    │  Ollama    │ │            │ │   Qdrant)   │
    └────────────┘ └────────────┘ └─────────────┘
```

---

## 4.6 The DI Registration Pattern

Here's how SK integrates with the standard ASP.NET Core DI pattern:

```csharp
// In Program.cs or Startup
var builder = WebApplication.CreateBuilder(args);

// Register Semantic Kernel
builder.Services.AddKernel()
    .AddOpenAIChatCompletion("gpt-4o", builder.Configuration["OpenAI:ApiKey"]!)
    .AddOpenAITextEmbeddingGeneration("text-embedding-3-small", 
        builder.Configuration["OpenAI:ApiKey"]!);

// Register your services that use the Kernel
builder.Services.AddScoped<IRagService, RagService>();

var app = builder.Build();

// In your service
public class RagService : IRagService
{
    private readonly Kernel _kernel;
    
    // Inject Kernel just like any other service
    public RagService(Kernel kernel)
    {
        _kernel = kernel;
    }
    
    public async Task<string> AskAsync(string question)
    {
        var chatService = _kernel.GetRequiredService<IChatCompletionService>();
        // ... use it
    }
}
```

This should feel **very familiar** if you've worked with ASP.NET Core DI.

---

## 4.7 Key NuGet Packages

Here's a quick reference of the packages you'll use:

| Package | Purpose | When You Need It |
|---------|---------|-----------------|
| `Microsoft.SemanticKernel` | Core SDK | Always |
| `Microsoft.SemanticKernel.Connectors.OpenAI` | OpenAI/Azure OpenAI | Using OpenAI models |
| `Microsoft.SemanticKernel.Connectors.Qdrant` | Qdrant vector DB | Using Qdrant |
| `Microsoft.SemanticKernel.Connectors.Postgres` | PostgreSQL/pgvector | Using pgvector |
| `Microsoft.SemanticKernel.Plugins.Memory` | Memory/RAG abstractions | Building RAG |
| `Microsoft.SemanticKernel.Connectors.Chroma` | Chroma DB | Using Chroma |

---

## 4.8 What We'll Build With Semantic Kernel

Over the next sections, we'll progressively build:

```
Part 5:  Console app → "Hello, AI" with SK
Part 6:  OpenAI integration → Chat and multi-turn
Part 7:  AWS Bedrock integration → Cloud models
Part 8:  Local models → Ollama/LM Studio
Part 9:  Embeddings → Vector storage
Part 11: Full RAG app → Query your PDFs
Part 13: API layer → ASP.NET Core endpoints
Part 14: Cloud deployment → AWS architecture
```

Each part builds on the previous one, and by Part 13 you'll have a production-like RAG API.

---

## 4.9 Exercises

### Exercise 1: Concept Mapping
Without looking at the reference table, write down the ASP.NET Core equivalent for each SK concept:
1. `Kernel`
2. `Plugin`
3. `KernelFunction`
4. `Prompt Template`
5. `Memory`

### Exercise 2: Identify the Service
For each task, which SK service interface would you use?
1. Generate an answer to a user's question
2. Convert a document chunk to a vector
3. Search for similar content in stored memories
4. Convert speech to text

### Exercise 3: Think About Architecture
If you're building a RAG system for a company with:
- Strict data privacy requirements (no data can leave the company network)
- 10,000 documents
- 50 concurrent users

Which AI service providers could you use? Which could you NOT use? Why?

---

> **Next**: [Part 5 — Setting Up a Semantic Kernel Project in C#](Part-05_Setting-Up-Semantic-Kernel.md) — where we create our first project and write real code.
