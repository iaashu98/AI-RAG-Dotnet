# Part 5 — Setting Up a Semantic Kernel Project in C#

> **Goal**: Create your first Semantic Kernel project from scratch — starting with a minimal console app, understanding every line, and building toward a clean architecture-friendly structure.

---

## 5.1 Prerequisites

Before we start, make sure you have:

| Tool | Version | Check Command |
|------|---------|---------------|
| .NET SDK | 8.0+ | `dotnet --version` |
| IDE | VS 2022 / VS Code / Rider | — |
| OpenAI API Key | Any plan | [platform.openai.com](https://platform.openai.com) |

> 💡 You can also use a **local model** (Part 8) if you don't want to use OpenAI yet. The code structure is the same — only the service registration changes.

---

## 5.2 Creating the Console App

Let's start with the absolute simplest project — a console app.

### Step 1: Create the Project

```bash
# Create solution folder
mkdir RagLearning
cd RagLearning

# Create the solution
dotnet new sln -n RagLearning

# Create the console app
dotnet new console -n RagLearning.Console
dotnet sln add RagLearning.Console

# Navigate to the project
cd RagLearning.Console
```

### Step 2: Add NuGet Packages

```bash
# Core Semantic Kernel package (includes OpenAI connector)
dotnet add package Microsoft.SemanticKernel

# For configuration (to read API keys safely)
dotnet add package Microsoft.Extensions.Configuration
dotnet add package Microsoft.Extensions.Configuration.UserSecrets

# Initialize user secrets (safe place for API keys)
dotnet user-secrets init
dotnet user-secrets set "OpenAI:ApiKey" "sk-your-key-here"
```

### Why User Secrets?

> ⚠️ **Never hardcode API keys in source code.** User secrets store them in your user profile directory, outside the project folder. This is the same pattern you use in ASP.NET Core for development secrets.

---

## 5.3 Your First Semantic Kernel Program

### The Complete Code

```csharp
// Program.cs
using Microsoft.Extensions.Configuration;
using Microsoft.SemanticKernel;

// ─── Step 1: Load configuration (API key from user secrets) ───
var configuration = new ConfigurationBuilder()
    .AddUserSecrets<Program>()   // Reads from ~/.microsoft/usersecrets/
    .AddEnvironmentVariables()    // Also check env vars (for production)
    .Build();

var apiKey = configuration["OpenAI:ApiKey"] 
    ?? throw new InvalidOperationException("OpenAI:ApiKey not found in configuration");

// ─── Step 2: Build the Kernel ───
var kernel = Kernel.CreateBuilder()
    .AddOpenAIChatCompletion(
        modelId: "gpt-4o-mini",    // The model to use (cheap and fast for learning)
        apiKey: apiKey              // Your API key
    )
    .Build();

// ─── Step 3: Ask a simple question ───
Console.WriteLine("🤖 Semantic Kernel is ready!\n");

var response = await kernel.InvokePromptAsync(
    "Explain dependency injection in one paragraph, for a C# developer."
);

Console.WriteLine(response);
```

### Line-by-Line Explanation

| Line | What It Does | Why |
|------|-------------|-----|
| `new ConfigurationBuilder()` | Creates a configuration builder | Same pattern as ASP.NET Core |
| `.AddUserSecrets<Program>()` | Loads secrets from user secrets store | Keeps API key out of source code |
| `.AddEnvironmentVariables()` | Also reads environment variables | For production/CI environments |
| `Kernel.CreateBuilder()` | Creates a kernel builder | Like `WebApplication.CreateBuilder()` |
| `.AddOpenAIChatCompletion(...)` | Registers OpenAI as the chat service | Like `services.AddScoped<IService, Impl>()` |
| `.Build()` | Builds the immutable kernel | Like `builder.Build()` |
| `kernel.InvokePromptAsync(...)` | Sends the prompt and gets a response | The actual AI call |

### Run It

```bash
dotnet run
```

Expected output:
```
🤖 Semantic Kernel is ready!

Dependency injection (DI) is a design pattern where an object's dependencies are 
provided from the outside rather than created internally. In C#, this is typically 
done through constructor injection, where required services are declared as 
constructor parameters and resolved by a DI container like the built-in 
IServiceCollection in ASP.NET Core...
```

🎉 **Congratulations — you just called an LLM from C# using Semantic Kernel!**

---

## 5.4 Understanding the Kernel in Depth

The `Kernel` object is the heart of Semantic Kernel. Let's understand it better.

### What's Inside the Kernel?

```csharp
var kernel = Kernel.CreateBuilder()
    .AddOpenAIChatCompletion("gpt-4o-mini", apiKey)
    .Build();

// The kernel contains:
// 1. AI Services (registered via builder)
var chatService = kernel.GetRequiredService<IChatCompletionService>();

// 2. Plugins (registered later)
kernel.Plugins.AddFromObject(new MyPlugin());

// 3. Internal service provider (for DI)
var services = kernel.Services;
```

### Kernel Builder Methods

```csharp
var builder = Kernel.CreateBuilder();

// ─── Register AI Services ───
builder.AddOpenAIChatCompletion("gpt-4o", apiKey);           // OpenAI
builder.AddAzureOpenAIChatCompletion("gpt-4o", endpoint, key); // Azure OpenAI
builder.AddOpenAITextEmbeddingGeneration("text-embedding-3-small", apiKey);

// ─── Register Regular .NET Services ───
builder.Services.AddLogging(b => b.AddConsole());            // Logging
builder.Services.AddSingleton<IMyService, MyService>();      // Your services
builder.Services.AddHttpClient();                            // HttpClientFactory

// ─── Build ───
var kernel = builder.Build();
```

> 💡 `builder.Services` is a real `IServiceCollection` — the same one you use in ASP.NET Core. You can register any service you want.

---

## 5.5 Chat History — Multi-Turn Conversations

A single prompt is useful, but real applications need **conversations** — where the AI remembers previous messages.

```csharp
using Microsoft.SemanticKernel;
using Microsoft.SemanticKernel.ChatCompletion;

var kernel = Kernel.CreateBuilder()
    .AddOpenAIChatCompletion("gpt-4o-mini", apiKey)
    .Build();

var chatService = kernel.GetRequiredService<IChatCompletionService>();

// ─── Create a chat history (like a conversation thread) ───
var chatHistory = new ChatHistory();

// System message: Sets the AI's behavior (like middleware for every request)
chatHistory.AddSystemMessage(
    "You are a helpful .NET architect. Be concise and provide C# examples when relevant."
);

// ─── Interactive conversation loop ───
Console.WriteLine("🤖 .NET Architect AI (type 'exit' to quit)\n");

while (true)
{
    Console.Write("You: ");
    var userInput = Console.ReadLine();
    
    if (string.IsNullOrWhiteSpace(userInput) || userInput.Equals("exit", StringComparison.OrdinalIgnoreCase))
        break;

    // Add user message to history
    chatHistory.AddUserMessage(userInput);

    // Get AI response
    var response = await chatService.GetChatMessageContentAsync(chatHistory);

    // Add AI response to history (so it remembers in the next turn)
    chatHistory.AddAssistantMessage(response.Content!);

    Console.WriteLine($"\nAI: {response.Content}\n");
}
```

### How Chat History Works

```
Turn 1:
  History: [System: "You are a .NET architect"]
  User sends: "What is CQRS?"
  History: [System, User: "What is CQRS?"]
  AI responds: "CQRS stands for..."
  History: [System, User: "What is CQRS?", Assistant: "CQRS stands for..."]

Turn 2:
  User sends: "Show me a C# example"
  History: [System, User: "What is CQRS?", Assistant: "CQRS stands for...", User: "Show me a C# example"]
  AI responds with CQRS C# example (because it has context from Turn 1!)
```

### Backend Analogy

Chat history is like **session state** in a web application:

| Web Session | Chat History |
|-------------|-------------|
| `HttpContext.Session` | `ChatHistory` |
| Session cookie identifies the user | Chat history is per-conversation |
| Session stores user preferences | Chat history stores previous messages |
| Session expires after timeout | Chat history fills up the context window |

> ⚠️ **Important**: Every message in the history counts as tokens. A very long conversation will eventually fill the context window. You'll need strategies to manage this (truncation, summarization) — covered in Part 18.

---

## 5.6 Execution Settings — Controlling the AI

You can fine-tune how the AI responds using `PromptExecutionSettings`:

```csharp
using Microsoft.SemanticKernel.Connectors.OpenAI;

// Configure how the AI should behave
var settings = new OpenAIPromptExecutionSettings
{
    Temperature = 0.1,        // Low creativity (good for RAG)
    MaxTokens = 500,          // Maximum response length
    TopP = 0.95,              // Nucleus sampling (usually leave at default)
    FrequencyPenalty = 0.0,   // Don't penalize repeated words
    PresencePenalty = 0.0,    // Don't force topic diversity
};

var chatService = kernel.GetRequiredService<IChatCompletionService>();

var response = await chatService.GetChatMessageContentAsync(
    chatHistory,
    executionSettings: settings
);
```

### Settings Explained

| Setting | What It Controls | Good Value for RAG |
|---------|-----------------|-------------------|
| `Temperature` | Randomness/creativity | `0.0 - 0.3` (factual) |
| `MaxTokens` | Max length of response | `500 - 2000` (depends on use case) |
| `TopP` | Alternative to temperature | `0.95` (usually leave default) |
| `FrequencyPenalty` | Discourages repeating words | `0.0` |
| `PresencePenalty` | Encourages new topics | `0.0` for RAG |

> 💡 For RAG systems, keep temperature low (0.0-0.3) and let the context drive the answer.

---

## 5.7 Streaming Responses

For a better user experience, you can **stream** responses token by token (like ChatGPT's typing effect):

```csharp
var chatService = kernel.GetRequiredService<IChatCompletionService>();

Console.Write("AI: ");

// Stream the response (IAsyncEnumerable)
await foreach (var chunk in chatService.GetStreamingChatMessageContentsAsync(chatHistory))
{
    Console.Write(chunk.Content);
}

Console.WriteLine();
```

### Backend Analogy

Streaming is exactly like **Server-Sent Events (SSE)** in ASP.NET Core:

```csharp
// ASP.NET Core SSE
app.MapGet("/stream", async (HttpContext context) =>
{
    context.Response.ContentType = "text/event-stream";
    await foreach (var data in GetDataStream())
    {
        await context.Response.WriteAsync($"data: {data}\n\n");
        await context.Response.Body.FlushAsync();
    }
});

// SK streaming uses the same IAsyncEnumerable pattern
await foreach (var chunk in chatService.GetStreamingChatMessageContentsAsync(history))
{
    yield return chunk.Content;
}
```

---

## 5.8 Project Structure — Evolving Toward Clean Architecture

Now that we understand the basics, let's organize the code properly. Here's how to evolve from a console app to a clean architecture:

### Phase 1: Console App (What we built above)

```
RagLearning.Console/
├── Program.cs              ← Everything in one file
├── RagLearning.Console.csproj
└── appsettings.json
```

### Phase 2: Organized Console App (Next step)

```
RagLearning.Console/
├── Program.cs              ← Entry point only
├── Services/
│   ├── ChatService.cs      ← Wraps SK chat operations
│   └── PromptBuilder.cs    ← Builds prompts from templates
├── Configuration/
│   └── AiSettings.cs       ← Options pattern for AI config
├── RagLearning.Console.csproj
└── appsettings.json
```

### Phase 3: Clean Architecture (For the RAG API project in Parts 11-13)

```
RagLearning/
├── RagLearning.sln
│
├── src/
│   ├── RagLearning.Domain/           ← Entities, interfaces
│   │   ├── Models/
│   │   │   ├── DocumentChunk.cs
│   │   │   ├── SearchResult.cs
│   │   │   └── RagResponse.cs
│   │   └── Interfaces/
│   │       ├── IRagService.cs
│   │       ├── IDocumentParser.cs
│   │       ├── IChunkingService.cs
│   │       └── IVectorStore.cs
│   │
│   ├── RagLearning.Application/      ← Use cases, business logic
│   │   ├── Services/
│   │   │   ├── RagQueryService.cs
│   │   │   ├── DocumentIngestionService.cs
│   │   │   └── PromptBuilderService.cs
│   │   └── DTOs/
│   │       ├── AskQuestionRequest.cs
│   │       └── AskQuestionResponse.cs
│   │
│   ├── RagLearning.Infrastructure/   ← External integrations
│   │   ├── AI/
│   │   │   ├── SemanticKernelConfig.cs
│   │   │   └── OpenAiEmbeddingService.cs
│   │   ├── Storage/
│   │   │   ├── S3DocumentStore.cs
│   │   │   └── PgVectorStore.cs
│   │   ├── Parsing/
│   │   │   └── PdfParser.cs
│   │   └── DependencyInjection.cs    ← Infrastructure DI registration
│   │
│   └── RagLearning.Api/              ← ASP.NET Core Web API
│       ├── Controllers/
│       │   ├── DocumentsController.cs
│       │   └── QuestionsController.cs
│       ├── Program.cs
│       └── appsettings.json
│
└── tests/
    ├── RagLearning.Application.Tests/
    └── RagLearning.Infrastructure.Tests/
```

### Key Principle

> 💡 Don't try to build the clean architecture on Day 1. Start with Phase 1 (console app), understand the concepts, then refactor into clean architecture when you build the API. **Architecture should emerge from understanding, not from templates.**

---

## 5.9 Configuration Best Practices

### The Options Pattern (appsettings.json)

```json
{
  "AiSettings": {
    "Provider": "OpenAI",
    "ModelId": "gpt-4o-mini",
    "EmbeddingModelId": "text-embedding-3-small",
    "Temperature": 0.1,
    "MaxTokens": 1000
  },
  "VectorDb": {
    "Provider": "pgvector",
    "ConnectionString": "Host=localhost;Database=ragdb;Username=postgres;Password=xxx"
  }
}
```

### The Settings Class

```csharp
public class AiSettings
{
    public string Provider { get; set; } = "OpenAI";
    public string ModelId { get; set; } = "gpt-4o-mini";
    public string EmbeddingModelId { get; set; } = "text-embedding-3-small";
    public double Temperature { get; set; } = 0.1;
    public int MaxTokens { get; set; } = 1000;
    
    // API key should come from user secrets or environment variables, not appsettings
    public string ApiKey { get; set; } = null!;
}
```

### Registration

```csharp
// In Program.cs or DependencyInjection.cs
builder.Services.Configure<AiSettings>(builder.Configuration.GetSection("AiSettings"));

// Bind API key from secrets
builder.Services.PostConfigure<AiSettings>(settings =>
{
    settings.ApiKey = builder.Configuration["OpenAI:ApiKey"]
        ?? throw new InvalidOperationException("OpenAI API key not configured");
});
```

---

## 5.10 Adding Logging

Semantic Kernel uses the standard `ILogger` infrastructure:

```csharp
using Microsoft.Extensions.Logging;

var builder = Kernel.CreateBuilder();

// Add logging
builder.Services.AddLogging(logging =>
{
    logging.AddConsole();
    logging.SetMinimumLevel(LogLevel.Information);
    
    // To see what SK is doing internally:
    // logging.AddFilter("Microsoft.SemanticKernel", LogLevel.Debug);
});

builder.AddOpenAIChatCompletion("gpt-4o-mini", apiKey);

var kernel = builder.Build();
```

When you enable Debug logging for SK, you'll see:
- What prompts are being sent
- Token counts
- Which services are being called
- Execution timing

This is **invaluable for debugging** RAG issues (more in Part 17).

---

## 5.11 Complete Working Example

Here's a complete, well-structured console app that brings everything together:

```csharp
// Program.cs
using Microsoft.Extensions.Configuration;
using Microsoft.Extensions.DependencyInjection;
using Microsoft.Extensions.Logging;
using Microsoft.SemanticKernel;
using Microsoft.SemanticKernel.ChatCompletion;
using Microsoft.SemanticKernel.Connectors.OpenAI;

// ══════════════════════════════════════════════════════════════
// CONFIGURATION
// ══════════════════════════════════════════════════════════════
var configuration = new ConfigurationBuilder()
    .AddJsonFile("appsettings.json", optional: true)
    .AddUserSecrets<Program>()
    .AddEnvironmentVariables()
    .Build();

var apiKey = configuration["OpenAI:ApiKey"]
    ?? throw new InvalidOperationException("Set OpenAI:ApiKey in user secrets");

// ══════════════════════════════════════════════════════════════
// BUILD KERNEL
// ══════════════════════════════════════════════════════════════
var kernel = Kernel.CreateBuilder()
    .AddOpenAIChatCompletion("gpt-4o-mini", apiKey)
    .Build();

// Add logging
kernel.LoggerFactory.CreateLogger("Program");

var chatService = kernel.GetRequiredService<IChatCompletionService>();

// ══════════════════════════════════════════════════════════════
// EXECUTION SETTINGS
// ══════════════════════════════════════════════════════════════
var settings = new OpenAIPromptExecutionSettings
{
    Temperature = 0.3,
    MaxTokens = 800
};

// ══════════════════════════════════════════════════════════════
// CHAT LOOP
// ══════════════════════════════════════════════════════════════
var chatHistory = new ChatHistory(
    "You are a senior .NET backend engineer and architect. " +
    "You give concise, practical advice with C# code examples. " +
    "Focus on real-world patterns, not academic theory."
);

Console.WriteLine("╔══════════════════════════════════════════════════╗");
Console.WriteLine("║       🤖 .NET Architecture Assistant            ║");
Console.WriteLine("║       Type 'exit' to quit                       ║");
Console.WriteLine("╚══════════════════════════════════════════════════╝\n");

while (true)
{
    Console.ForegroundColor = ConsoleColor.Cyan;
    Console.Write("You: ");
    Console.ResetColor();
    
    var input = Console.ReadLine();
    if (string.IsNullOrWhiteSpace(input) || input.Equals("exit", StringComparison.OrdinalIgnoreCase))
        break;

    chatHistory.AddUserMessage(input);

    Console.ForegroundColor = ConsoleColor.Green;
    Console.Write("\nAI:  ");
    Console.ResetColor();

    // Stream the response
    var fullResponse = new System.Text.StringBuilder();
    await foreach (var chunk in chatService.GetStreamingChatMessageContentsAsync(
        chatHistory, executionSettings: settings))
    {
        Console.Write(chunk.Content);
        fullResponse.Append(chunk.Content);
    }

    // Add to history for context
    chatHistory.AddAssistantMessage(fullResponse.ToString());
    
    Console.WriteLine("\n");
}

Console.WriteLine("\n👋 Goodbye!");
```

---

## 5.12 Exercises

### Exercise 1: Run the Basic App
Create the console app from Section 5.3. Run it and verify you get a response. Then change the model to `gpt-4o` and notice:
- Is the response different?
- Is it slower?
- (Check your OpenAI dashboard to see token usage)

### Exercise 2: Add a System Prompt
Modify the chat app (Section 5.5) to be a "Code Review Assistant." 
- Set the system message to act as a strict code reviewer
- Ask it to review a piece of C# code
- See how the system message affects the response style

### Exercise 3: Experiment with Temperature
Ask the same question 3 times with:
1. Temperature 0.0
2. Temperature 0.5
3. Temperature 1.0

Compare the responses. Which is most appropriate for a RAG system that answers questions from company documents?

---

> **Next**: [Part 6 — Using OpenAI from C#](Part-06_Using-OpenAI.md) — where we dive deeper into OpenAI's capabilities and compare with Azure OpenAI.
