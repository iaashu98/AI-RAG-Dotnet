# Part 6 — Using OpenAI from C#

> **Goal**: Master OpenAI integration with Semantic Kernel — from simple chat completion to multi-turn conversations, structured output, and then understand how Azure OpenAI differs.

---

## 6.1 OpenAI API Basics

### Getting Your API Key

1. Go to [platform.openai.com](https://platform.openai.com)
2. Sign up / Sign in
3. Navigate to **API Keys** → **Create new secret key**
4. Save the key securely — you'll see it only once

### Store It Safely

```bash
# Using .NET User Secrets (recommended for development)
cd RagLearning.Console
dotnet user-secrets set "OpenAI:ApiKey" "sk-your-actual-key-here"
```

> ⚠️ **Never commit API keys to Git.** Use user secrets for development, environment variables for production.

### Understanding the Cost Model

OpenAI charges per token:

| Model | Input Cost (per 1M tokens) | Output Cost (per 1M tokens) | Notes |
|-------|---------------------------|----------------------------|-------|
| gpt-4o | $2.50 | $10.00 | Most capable |
| gpt-4o-mini | $0.15 | $0.60 | Best for learning & cost-sensitive use |
| gpt-3.5-turbo | $0.50 | $1.50 | Older, still decent |

For learning, **gpt-4o-mini** is ideal — cheap, fast, and capable enough.

### Quick Math

```
Typical RAG request:
  System prompt:    ~200 tokens
  Context chunks:   ~2,000 tokens
  User question:    ~50 tokens
  Response:         ~500 tokens
  ─────────────────────────────
  Total:            ~2,750 tokens

Cost with gpt-4o-mini: ~$0.0005 per request (half a cent!)
At 1,000 requests/day:  ~$0.50/day
```

---

## 6.2 Chat Completion — The Core API

Chat completion is what you'll use 95% of the time. Let's understand it deeply.

### The Message Structure

Every chat completion call sends a list of messages with roles:

| Role | Purpose | Example |
|------|---------|---------|
| `system` | Sets behavior/persona for the AI | "You are a technical support agent" |
| `user` | The human's message | "How do I reset my password?" |
| `assistant` | Previous AI responses (for context) | "To reset your password, go to..." |

```csharp
using Microsoft.SemanticKernel.ChatCompletion;

var chatHistory = new ChatHistory();

// System message — sets the "personality" and rules
chatHistory.AddSystemMessage("""
    You are a technical documentation assistant.
    Rules:
    - Only answer based on information provided to you
    - If you don't know, say "I don't have that information"
    - Be concise and use bullet points when appropriate
    - Include code examples in C# when relevant
    """);

// User message — the actual question
chatHistory.AddUserMessage("What is the difference between IOptions and IOptionsSnapshot?");

// Get the response
var chatService = kernel.GetRequiredService<IChatCompletionService>();
var response = await chatService.GetChatMessageContentAsync(chatHistory);

Console.WriteLine(response.Content);
```

### The System Message is Crucial for RAG

In a RAG system, the system message does heavy lifting:

```csharp
// RAG-specific system message
chatHistory.AddSystemMessage("""
    You are a company knowledge assistant. Your role is to answer questions 
    about company policies, procedures, and documentation.

    IMPORTANT RULES:
    1. ONLY use information from the provided context to answer questions
    2. If the context doesn't contain the answer, say: 
       "I don't have enough information in the available documents to answer that."
    3. When possible, cite which document or section the answer came from
    4. Do not make up or infer information that isn't explicitly stated
    5. If the question is ambiguous, ask for clarification
    6. Keep answers concise but complete
    """);
```

---

## 6.3 Simple Prompt Example

Here's a complete, focused example:

```csharp
using Microsoft.Extensions.Configuration;
using Microsoft.SemanticKernel;

var config = new ConfigurationBuilder().AddUserSecrets<Program>().Build();
var apiKey = config["OpenAI:ApiKey"]!;

var kernel = Kernel.CreateBuilder()
    .AddOpenAIChatCompletion("gpt-4o-mini", apiKey)
    .Build();

// Simple one-shot prompt
var result = await kernel.InvokePromptAsync("""
    Explain the Repository Pattern in C# in 3 bullet points.
    Each bullet should be one sentence.
    """);

Console.WriteLine(result);
```

Output:
```
• The Repository Pattern abstracts data access logic behind an interface, 
  separating it from business logic for cleaner architecture.
• It provides a collection-like API (Add, Remove, Get) for working with 
  domain entities without exposing the underlying data store.
• This pattern makes your code more testable by allowing you to mock the 
  repository interface in unit tests instead of hitting a real database.
```

---

## 6.4 Multi-Turn Conversation

Let's build a proper multi-turn conversation that maintains context:

```csharp
using Microsoft.SemanticKernel;
using Microsoft.SemanticKernel.ChatCompletion;
using Microsoft.SemanticKernel.Connectors.OpenAI;

var kernel = Kernel.CreateBuilder()
    .AddOpenAIChatCompletion("gpt-4o-mini", apiKey)
    .Build();

var chat = kernel.GetRequiredService<IChatCompletionService>();

var settings = new OpenAIPromptExecutionSettings
{
    Temperature = 0.3,
    MaxTokens = 1000
};

var history = new ChatHistory("You are a C# tutor. Explain concepts progressively.");

// Turn 1: Ask about a concept
history.AddUserMessage("What is middleware in ASP.NET Core?");
var response1 = await chat.GetChatMessageContentAsync(history, settings);
history.AddAssistantMessage(response1.Content!);
Console.WriteLine($"Turn 1: {response1.Content}\n");

// Turn 2: Follow up (the AI remembers Turn 1!)
history.AddUserMessage("Can you show me a simple example?");
var response2 = await chat.GetChatMessageContentAsync(history, settings);
history.AddAssistantMessage(response2.Content!);
Console.WriteLine($"Turn 2: {response2.Content}\n");

// Turn 3: Go deeper (the AI remembers Turns 1 AND 2!)
history.AddUserMessage("How would I add error handling to that middleware?");
var response3 = await chat.GetChatMessageContentAsync(history, settings);
Console.WriteLine($"Turn 3: {response3.Content}\n");

// Check how many tokens we've used
Console.WriteLine($"Messages in history: {history.Count}");
```

### What's Actually Being Sent to OpenAI

By Turn 3, the API receives ALL previous messages:

```json
{
  "model": "gpt-4o-mini",
  "messages": [
    { "role": "system", "content": "You are a C# tutor..." },
    { "role": "user", "content": "What is middleware in ASP.NET Core?" },
    { "role": "assistant", "content": "Middleware is a component..." },
    { "role": "user", "content": "Can you show me a simple example?" },
    { "role": "assistant", "content": "Here's a simple middleware..." },
    { "role": "user", "content": "How would I add error handling to that middleware?" }
  ]
}
```

> ⚠️ **This is why context windows matter!** Each turn adds more tokens. In a long conversation, you'll eventually need to truncate or summarize earlier messages.

---

## 6.5 Prompt Templates with Variables

For reusable prompts (essential for RAG), use templates:

```csharp
// Define a reusable prompt template
var ragTemplate = kernel.CreateFunctionFromPrompt("""
    You are a {{$role}} assistant.
    
    Use ONLY the following context to answer the question.
    If the answer is not in the context, say "I don't have that information."
    
    ## Context
    {{$context}}
    
    ## Question
    {{$question}}
    
    ## Answer
    """,
    functionName: "RagAnswer",
    description: "Answers questions using provided context"
);

// Use the template with different inputs
var result = await kernel.InvokeAsync(ragTemplate, new KernelArguments
{
    { "role", "technical support" },
    { "context", "The XYZ API supports rate limits of 100 requests per minute per API key. " +
                  "Rate-limited requests receive a 429 status code with a Retry-After header." },
    { "question", "What happens when I exceed the rate limit?" }
});

Console.WriteLine(result);
// Output: "When you exceed the rate limit of 100 requests per minute, 
//          you'll receive a 429 status code. The response will include 
//          a Retry-After header indicating when you can retry."
```

---

## 6.6 Structured Output (JSON Mode)

Sometimes you need the LLM to return structured data, not free text:

```csharp
using System.Text.Json;

var settings = new OpenAIPromptExecutionSettings
{
    Temperature = 0.0,
    ResponseFormat = "json_object"  // Forces JSON output
};

var history = new ChatHistory();
history.AddSystemMessage("""
    You are a data extraction assistant. 
    Always respond in valid JSON format.
    """);

history.AddUserMessage("""
    Extract the key information from this text:
    "John Smith, Senior Developer at Acme Corp, has 8 years of experience 
     in C# and .NET. He specializes in microservices and cloud architecture. 
     Contact: john@acme.com"
    
    Return JSON with fields: name, title, company, yearsExperience, skills[], email
    """);

var chat = kernel.GetRequiredService<IChatCompletionService>();
var response = await chat.GetChatMessageContentAsync(history, settings);

// Parse the structured response
var extracted = JsonSerializer.Deserialize<JsonElement>(response.Content!);
Console.WriteLine(JsonSerializer.Serialize(extracted, new JsonSerializerOptions { WriteIndented = true }));
```

Output:
```json
{
  "name": "John Smith",
  "title": "Senior Developer",
  "company": "Acme Corp",
  "yearsExperience": 8,
  "skills": ["C#", ".NET", "microservices", "cloud architecture"],
  "email": "john@acme.com"
}
```

> 💡 **Structured output is very useful in RAG** — for example, returning an answer with confidence scores, source citations, and follow-up suggestions as structured data.

---

## 6.7 Best Practices for OpenAI Integration

### 1. Always Set Temperature Appropriately

```csharp
// ❌ Bad: Default temperature (1.0) for factual Q&A
var response = await kernel.InvokePromptAsync("What is our refund policy?");

// ✅ Good: Low temperature for factual answers
var settings = new OpenAIPromptExecutionSettings { Temperature = 0.1 };
var response = await chat.GetChatMessageContentAsync(history, settings);
```

### 2. Set MaxTokens to Control Costs

```csharp
// ❌ Bad: No limit — the model might generate a 5000-token response
var settings = new OpenAIPromptExecutionSettings { };

// ✅ Good: Set a reasonable limit
var settings = new OpenAIPromptExecutionSettings { MaxTokens = 800 };
```

### 3. Use System Messages Effectively

```csharp
// ❌ Bad: No system message (model uses generic behavior)
history.AddUserMessage("What is our return policy?");

// ✅ Good: Clear instructions in system message
history.AddSystemMessage("""
    You are a customer support agent for AcmeCorp.
    Answer questions using ONLY the provided context.
    Be concise. Use bullet points for lists.
    If unsure, say "Let me connect you with a human agent."
    """);
```

### 4. Handle Errors Gracefully

```csharp
try
{
    var response = await chat.GetChatMessageContentAsync(history, settings);
    return response.Content;
}
catch (HttpOperationException ex) when (ex.StatusCode == System.Net.HttpStatusCode.TooManyRequests)
{
    // Rate limited — wait and retry
    await Task.Delay(TimeSpan.FromSeconds(5));
    return await RetryAsync(history, settings);
}
catch (HttpOperationException ex) when (ex.StatusCode == System.Net.HttpStatusCode.BadRequest)
{
    // Usually means token limit exceeded
    _logger.LogError("Token limit exceeded. Prompt too large.");
    throw new TokenLimitExceededException("Reduce context size");
}
catch (Exception ex)
{
    _logger.LogError(ex, "OpenAI API call failed");
    throw;
}
```

### 5. Use HttpClientFactory

```csharp
// ❌ Bad: SK creates its own HttpClient (less control)
builder.AddOpenAIChatCompletion("gpt-4o-mini", apiKey);

// ✅ Good: Use HttpClientFactory for retries, timeouts, logging
builder.Services.AddHttpClient("OpenAI")
    .AddStandardResilienceHandler(); // Polly-based retry

builder.AddOpenAIChatCompletion("gpt-4o-mini", apiKey, httpClient: httpClientFactory.CreateClient("OpenAI"));
```

---

## 6.8 How Azure OpenAI Differs

Now let's see how the same code changes when using **Azure OpenAI** instead of OpenAI directly.

### What Is Azure OpenAI?

Azure OpenAI gives you the **same OpenAI models** (GPT-4o, etc.) but hosted **in your Azure subscription**. This means:

| Aspect | OpenAI Direct | Azure OpenAI |
|--------|-------------|--------------|
| **Hosting** | OpenAI's servers | Your Azure subscription |
| **Data residency** | US | Choose your region |
| **Compliance** | OpenAI's policies | Your Azure compliance (HIPAA, SOC2, etc.) |
| **Network** | Public internet | Can use private endpoints (VNET) |
| **Billing** | OpenAI account | Azure subscription |
| **SLA** | Best effort | 99.9% SLA |
| **Models** | Instant access | Need to deploy model first |
| **Rate limits** | Per-account | Per-deployment, configurable |

### The Key Difference: Model Deployment

With Azure OpenAI, you don't just call a model by name. You first **deploy** the model in your Azure portal, which creates a deployment name:

```
OpenAI:    model = "gpt-4o"     (global model name)
Azure:     deployment = "my-gpt4o-deployment"  (your deployment name)
           model = "gpt-4o"     (underlying model)
```

### Code Comparison

```csharp
// ═══════════════════════════════════════════════
// OpenAI Direct
// ═══════════════════════════════════════════════
var kernel = Kernel.CreateBuilder()
    .AddOpenAIChatCompletion(
        modelId: "gpt-4o-mini",
        apiKey: "sk-your-openai-key"
    )
    .Build();

// ═══════════════════════════════════════════════
// Azure OpenAI
// ═══════════════════════════════════════════════
var kernel = Kernel.CreateBuilder()
    .AddAzureOpenAIChatCompletion(
        deploymentName: "my-gpt4o-deployment",       // Your deployment name
        endpoint: "https://my-resource.openai.azure.com/", // Your Azure endpoint
        apiKey: "your-azure-openai-key"              // Azure key (not OpenAI key!)
    )
    .Build();

// ═══════════════════════════════════════════════
// The rest of your code is IDENTICAL
// ═══════════════════════════════════════════════
var response = await kernel.InvokePromptAsync("What is dependency injection?");
Console.WriteLine(response);
```

### Azure OpenAI Setup

```csharp
// Full Azure OpenAI configuration
var builder = Kernel.CreateBuilder();

// Chat completion (for answering questions)
builder.AddAzureOpenAIChatCompletion(
    deploymentName: configuration["Azure:ChatDeployment"]!,
    endpoint: configuration["Azure:Endpoint"]!,
    apiKey: configuration["Azure:ApiKey"]!
);

// Embedding generation (for RAG)
builder.AddAzureOpenAITextEmbeddingGeneration(
    deploymentName: configuration["Azure:EmbeddingDeployment"]!,
    endpoint: configuration["Azure:Endpoint"]!,
    apiKey: configuration["Azure:ApiKey"]!
);

var kernel = builder.Build();
```

### Configuration for Azure

```json
{
  "Azure": {
    "Endpoint": "https://my-resource.openai.azure.com/",
    "ChatDeployment": "gpt4o-deployment",
    "EmbeddingDeployment": "embedding-deployment",
    "ApiKey": "stored-in-user-secrets-or-key-vault"
  }
}
```

### Using Azure Managed Identity (No API Key!)

In production Azure, you should use Managed Identity instead of API keys:

```csharp
using Azure.Identity;

var kernel = Kernel.CreateBuilder()
    .AddAzureOpenAIChatCompletion(
        deploymentName: "my-gpt4o-deployment",
        endpoint: "https://my-resource.openai.azure.com/",
        credentials: new DefaultAzureCredential()  // Uses Managed Identity
    )
    .Build();
```

> 💡 `DefaultAzureCredential` tries multiple auth methods: Managed Identity → Azure CLI → Visual Studio → etc. It works seamlessly in both development and production.

---

## 6.9 When to Choose OpenAI vs Azure OpenAI

| Scenario | Recommendation | Why |
|----------|---------------|-----|
| Learning / prototyping | OpenAI Direct | Simpler setup, no Azure subscription needed |
| Enterprise production | Azure OpenAI | SLA, compliance, VNET, managed identity |
| Data residency requirements | Azure OpenAI | Choose your region |
| Multi-cloud (AWS primary) | OpenAI Direct | Avoid Azure dependency |
| Maximum model availability | OpenAI Direct | New models available sooner |
| HIPAA / SOC2 required | Azure OpenAI | Enterprise compliance |

---

## 6.10 Quick Provider Swap Pattern

Here's a clean pattern to make your app work with either provider:

```csharp
public static class AiServiceRegistration
{
    public static IKernelBuilder AddChatCompletion(
        this IKernelBuilder builder, 
        IConfiguration configuration)
    {
        var provider = configuration["AI:Provider"];
        
        return provider switch
        {
            "OpenAI" => builder.AddOpenAIChatCompletion(
                configuration["AI:ModelId"]!,
                configuration["AI:ApiKey"]!),
            
            "AzureOpenAI" => builder.AddAzureOpenAIChatCompletion(
                configuration["AI:DeploymentName"]!,
                configuration["AI:Endpoint"]!,
                configuration["AI:ApiKey"]!),
            
            _ => throw new InvalidOperationException($"Unknown AI provider: {provider}")
        };
    }
}

// Usage
var kernel = Kernel.CreateBuilder()
    .AddChatCompletion(configuration)
    .Build();
```

---

## 6.11 Exercises

### Exercise 1: Build a Code Explainer
Create a console app that:
1. Accepts C# code as input
2. Uses a system prompt to act as a code reviewer
3. Returns an explanation of what the code does, any issues, and suggestions

### Exercise 2: Structured Output
Create a prompt that takes a free-text job posting and extracts:
- Job title
- Required skills (as an array)
- Experience level
- Salary range (if mentioned)

Return the result as JSON. Deserialize it into a C# record.

### Exercise 3: Multi-Turn with Context Management
Build a chat application that:
1. Keeps conversation history
2. After 10 messages, summarizes the first 5 messages and replaces them with the summary (to manage token usage)
3. Logs the total conversation token estimate

---

> **Next**: [Part 7 — Using AWS Bedrock from C#](Part-07_AWS-Bedrock.md) — where we learn to use enterprise-grade AI models on AWS.
