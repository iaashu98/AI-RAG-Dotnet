# Part 7 — Using AWS Bedrock from C#

> **Goal**: Understand AWS Bedrock completely — what it is, what models are available, how to authenticate, how to call it from C#, and how to integrate it with Semantic Kernel.

---

## 7.1 What Is AWS Bedrock?

**AWS Bedrock** is Amazon's managed AI service that gives you access to multiple foundation models (LLMs) through a **single API**.

### The Backend Analogy

Think of Bedrock as a **managed API Gateway for AI models**:

```
Without Bedrock:
  - Sign up for OpenAI separately → manage API key
  - Sign up for Anthropic separately → manage API key
  - Sign up for Meta Llama access → figure out hosting
  - Each has different SDKs, auth, and API formats

With Bedrock:
  - One AWS account → One set of credentials
  - All models through one API → AWS SDK
  - Same auth (IAM) → Same as your other AWS services
  - Pay through your AWS bill → One invoice
```

### Why Bedrock Matters for Enterprise

| Aspect | Why It Matters |
|--------|---------------|
| **Single billing** | All AI costs on your AWS bill |
| **IAM authentication** | Same auth as your other AWS services — no separate API keys |
| **VPC integration** | Models accessible within your VPC (private network) |
| **Data privacy** | Your data is not used to train models |
| **Compliance** | Inherits AWS compliance certifications (SOC, HIPAA, etc.) |
| **No infrastructure** | Fully managed — no GPUs to provision |

---

## 7.2 How Bedrock Differs from OpenAI

| Aspect | OpenAI | AWS Bedrock |
|--------|--------|-------------|
| **Authentication** | API key (string) | IAM (roles, policies, credentials) |
| **Models available** | Only OpenAI models | Many providers (Anthropic, Meta, Amazon, etc.) |
| **Hosting** | OpenAI's infrastructure | AWS infrastructure (your region) |
| **SDK** | OpenAI SDK or REST API | AWS SDK for .NET |
| **Model access** | Instant after signup | Need to request model access in AWS console |
| **Pricing model** | Per-token | Per-token (On-Demand) or Provisioned Throughput |
| **Data residency** | US | Choose your AWS region |
| **Private network** | Public internet only | VPC endpoints available |

---

## 7.3 Available Models on Bedrock

Here are the key models you can use:

### Chat / Text Generation Models

| Provider | Model | Model ID | Use Case |
|----------|-------|----------|----------|
| **Anthropic** | Claude 3.5 Sonnet | `anthropic.claude-3-5-sonnet-20241022-v2:0` | Best overall quality |
| **Anthropic** | Claude 3 Haiku | `anthropic.claude-3-haiku-20240307-v1:0` | Fast, cheap |
| **Meta** | Llama 3.1 70B | `meta.llama3-1-70b-instruct-v1:0` | Open model, good quality |
| **Meta** | Llama 3.1 8B | `meta.llama3-1-8b-instruct-v1:0` | Open model, fast |
| **Amazon** | Titan Text Express | `amazon.titan-text-express-v1` | Amazon's own model |
| **Mistral** | Mistral Large | `mistral.mistral-large-2407-v1:0` | European provider |

### Embedding Models

| Provider | Model | Model ID | Dimensions | Use Case |
|----------|-------|----------|-----------|----------|
| **Amazon** | Titan Embed V2 | `amazon.titan-embed-text-v2:0` | 1024 | General embeddings |
| **Amazon** | Titan Embed V1 | `amazon.titan-embed-text-v1` | 1536 | Legacy |
| **Cohere** | Embed English | `cohere.embed-english-v3` | 1024 | English-focused |
| **Cohere** | Embed Multilingual | `cohere.embed-multilingual-v3` | 1024 | Multi-language |

---

## 7.4 Setting Up AWS for Bedrock

### Step 1: Enable Model Access

Before you can use any model, you need to **request access** in the AWS Console:

1. Go to **AWS Console → Amazon Bedrock**
2. Select your region (e.g., `us-east-1` — Bedrock isn't available in all regions)
3. Click **Model access** in the left sidebar
4. Click **Modify model access**
5. Check the models you want:
   - ✅ Anthropic Claude 3.5 Sonnet
   - ✅ Meta Llama 3.1
   - ✅ Amazon Titan Embed V2
6. Submit the request (most are approved instantly)

### Step 2: Create IAM Credentials

For development, create an IAM user with programmatic access:

```json
// IAM Policy for Bedrock access
{
    "Version": "2012-10-17",
    "Statement": [
        {
            "Effect": "Allow",
            "Action": [
                "bedrock:InvokeModel",
                "bedrock:InvokeModelWithResponseStream",
                "bedrock:ListFoundationModels"
            ],
            "Resource": "*"
        }
    ]
}
```

### Step 3: Configure AWS Credentials Locally

```bash
# Install AWS CLI if not already installed
brew install awscli  # macOS

# Configure credentials
aws configure
# Enter:
#   AWS Access Key ID: AKIA...
#   AWS Secret Access Key: wJar...
#   Default region name: us-east-1
#   Default output format: json

# Verify
aws bedrock list-foundation-models --query "modelSummaries[?modelName=='Claude']" --region us-east-1
```

This creates `~/.aws/credentials` and `~/.aws/config` files.

### Step 4: Verify Access

```bash
# Quick test — invoke a model
aws bedrock-runtime invoke-model \
    --model-id "anthropic.claude-3-haiku-20240307-v1:0" \
    --region us-east-1 \
    --content-type "application/json" \
    --body '{"anthropic_version":"bedrock-2023-05-31","max_tokens":100,"messages":[{"role":"user","content":"Hello, Claude!"}]}' \
    output.json

cat output.json
```

---

## 7.5 AWS SDK Setup for .NET

### Install NuGet Packages

```bash
cd RagLearning.Console

# AWS Bedrock Runtime (for calling models)
dotnet add package AWSSDK.BedrockRuntime

# AWS Bedrock (for listing models, managing)
dotnet add package AWSSDK.Bedrock

# AWS credential management
dotnet add package AWSSDK.Extensions.NETCore.Setup
```

### Basic Bedrock Client Setup

```csharp
using Amazon;
using Amazon.BedrockRuntime;
using Amazon.BedrockRuntime.Model;

// Create the Bedrock Runtime client
// It automatically uses credentials from ~/.aws/credentials
var bedrockClient = new AmazonBedrockRuntimeClient(RegionEndpoint.USEast1);
```

---

## 7.6 Calling Bedrock Models from C# — The Direct Way

Before we integrate with Semantic Kernel, let's understand how to call Bedrock directly. This helps you understand what SK does under the hood.

### Calling Claude on Bedrock

```csharp
using Amazon;
using Amazon.BedrockRuntime;
using Amazon.BedrockRuntime.Model;
using System.Text;
using System.Text.Json;

var client = new AmazonBedrockRuntimeClient(RegionEndpoint.USEast1);

// ─── Build the request ───
// Each model has its own request format — this is Claude's format
var requestBody = new
{
    anthropic_version = "bedrock-2023-05-31",
    max_tokens = 500,
    temperature = 0.1,
    messages = new[]
    {
        new
        {
            role = "user",
            content = "Explain dependency injection in C# in 3 bullet points."
        }
    }
};

var request = new InvokeModelRequest
{
    ModelId = "anthropic.claude-3-haiku-20240307-v1:0",
    ContentType = "application/json",
    Accept = "application/json",
    Body = new MemoryStream(Encoding.UTF8.GetBytes(JsonSerializer.Serialize(requestBody)))
};

// ─── Call the model ───
var response = await client.InvokeModelAsync(request);

// ─── Parse the response ───
var responseBody = await JsonSerializer.DeserializeAsync<JsonElement>(response.Body);
var text = responseBody.GetProperty("content")[0].GetProperty("text").GetString();

Console.WriteLine(text);
```

### Calling Llama on Bedrock

```csharp
// Llama has a different request format
var requestBody = new
{
    prompt = "<s>[INST] Explain dependency injection in C# in 3 bullet points. [/INST]",
    max_gen_len = 500,
    temperature = 0.1,
    top_p = 0.9
};

var request = new InvokeModelRequest
{
    ModelId = "meta.llama3-1-8b-instruct-v1:0",
    ContentType = "application/json",
    Accept = "application/json",
    Body = new MemoryStream(Encoding.UTF8.GetBytes(JsonSerializer.Serialize(requestBody)))
};

var response = await client.InvokeModelAsync(request);
var responseBody = await JsonSerializer.DeserializeAsync<JsonElement>(response.Body);
var text = responseBody.GetProperty("generation").GetString();

Console.WriteLine(text);
```

### Generating Embeddings with Titan

```csharp
// Amazon Titan Embed V2
var requestBody = new
{
    inputText = "How do I get a refund?",
    dimensions = 1024,              // Titan V2 supports variable dimensions
    normalize = true                // Normalize vectors for cosine similarity
};

var request = new InvokeModelRequest
{
    ModelId = "amazon.titan-embed-text-v2:0",
    ContentType = "application/json",
    Accept = "application/json",
    Body = new MemoryStream(Encoding.UTF8.GetBytes(JsonSerializer.Serialize(requestBody)))
};

var response = await client.InvokeModelAsync(request);
var responseBody = await JsonSerializer.DeserializeAsync<JsonElement>(response.Body);

// Extract the embedding vector
var embedding = responseBody.GetProperty("embedding")
    .EnumerateArray()
    .Select(e => e.GetSingle())
    .ToArray();

Console.WriteLine($"Embedding dimensions: {embedding.Length}");  // 1024
Console.WriteLine($"First 5 values: [{string.Join(", ", embedding.Take(5).Select(v => v.ToString("F4")))}]");
```

> 💡 **Notice the problem?** Each model has a **different request/response format**. Claude uses one JSON structure, Llama uses another, Titan uses yet another. This is exactly why Semantic Kernel is valuable — it abstracts away these differences.

---

## 7.7 Integrating Bedrock with Semantic Kernel

Now let's use Semantic Kernel to abstract away the model-specific differences.

### The Challenge

As of now, Semantic Kernel has first-class support for OpenAI and Azure OpenAI. For Bedrock, you have a few options:

1. **Use the Bedrock connector** (community/preview connectors)
2. **Use OpenAI-compatible endpoints** (Bedrock supports this for some models)
3. **Create a custom service wrapper**

### Option 1: Using the Converse API with a Custom Service

The cleanest approach is to create your own `IChatCompletionService` implementation that wraps the Bedrock SDK:

```csharp
using Amazon.BedrockRuntime;
using Amazon.BedrockRuntime.Model;
using Microsoft.SemanticKernel;
using Microsoft.SemanticKernel.ChatCompletion;
using System.Runtime.CompilerServices;
using System.Text;
using System.Text.Json;

public class BedrockChatCompletionService : IChatCompletionService
{
    private readonly AmazonBedrockRuntimeClient _client;
    private readonly string _modelId;

    public IReadOnlyDictionary<string, object?> Attributes { get; } = 
        new Dictionary<string, object?>();

    public BedrockChatCompletionService(
        AmazonBedrockRuntimeClient client, 
        string modelId)
    {
        _client = client;
        _modelId = modelId;
    }

    public async Task<IReadOnlyList<ChatMessageContent>> GetChatMessageContentsAsync(
        ChatHistory chatHistory,
        PromptExecutionSettings? executionSettings = null,
        Kernel? kernel = null,
        CancellationToken cancellationToken = default)
    {
        // Convert SK ChatHistory to Bedrock Converse API format
        var converseRequest = new ConverseRequest
        {
            ModelId = _modelId,
            Messages = ConvertMessages(chatHistory),
            InferenceConfig = new InferenceConfiguration
            {
                MaxTokens = 1000,
                Temperature = 0.1f
            }
        };

        // Add system message if present
        var systemMessage = chatHistory
            .FirstOrDefault(m => m.Role == AuthorRole.System);
        if (systemMessage != null)
        {
            converseRequest.System = new List<SystemContentBlock>
            {
                new SystemContentBlock { Text = systemMessage.Content }
            };
        }

        var response = await _client.ConverseAsync(converseRequest, cancellationToken);

        var content = response.Output.Message.Content
            .FirstOrDefault()?.Text ?? string.Empty;

        return new List<ChatMessageContent>
        {
            new ChatMessageContent(AuthorRole.Assistant, content)
        };
    }

    public async IAsyncEnumerable<StreamingChatMessageContent> 
        GetStreamingChatMessageContentsAsync(
            ChatHistory chatHistory,
            PromptExecutionSettings? executionSettings = null,
            Kernel? kernel = null,
            [EnumeratorCancellation] CancellationToken cancellationToken = default)
    {
        var converseRequest = new ConverseStreamRequest
        {
            ModelId = _modelId,
            Messages = ConvertMessages(chatHistory),
            InferenceConfig = new InferenceConfiguration
            {
                MaxTokens = 1000,
                Temperature = 0.1f
            }
        };

        var response = await _client.ConverseStreamAsync(converseRequest, cancellationToken);

        await foreach (var item in response.Stream.AsAsyncEnumerable(cancellationToken))
        {
            if (item is ContentBlockDeltaEvent deltaEvent)
            {
                yield return new StreamingChatMessageContent(
                    AuthorRole.Assistant, 
                    deltaEvent.Delta.Text
                );
            }
        }
    }

    private List<Message> ConvertMessages(ChatHistory chatHistory)
    {
        return chatHistory
            .Where(m => m.Role != AuthorRole.System)
            .Select(m => new Message
            {
                Role = m.Role == AuthorRole.User 
                    ? ConversationRole.User 
                    : ConversationRole.Assistant,
                Content = new List<ContentBlock>
                {
                    new ContentBlock { Text = m.Content }
                }
            })
            .ToList();
    }
}
```

### Registering with Semantic Kernel

```csharp
using Amazon;
using Amazon.BedrockRuntime;

// Create the Bedrock client
var bedrockClient = new AmazonBedrockRuntimeClient(RegionEndpoint.USEast1);

// Create the Bedrock chat service
var bedrockChat = new BedrockChatCompletionService(
    bedrockClient, 
    "anthropic.claude-3-5-sonnet-20241022-v2:0"
);

// Register with SK kernel
var builder = Kernel.CreateBuilder();
builder.Services.AddSingleton<IChatCompletionService>(bedrockChat);
var kernel = builder.Build();

// Now use it exactly like OpenAI!
var response = await kernel.InvokePromptAsync("What is dependency injection?");
Console.WriteLine(response);
```

### Option 2: Using the Converse API Directly (Simpler)

If you don't need the full SK abstraction, you can use the **Converse API** directly. It's a unified API that works with ALL Bedrock models:

```csharp
using Amazon.BedrockRuntime;
using Amazon.BedrockRuntime.Model;

var client = new AmazonBedrockRuntimeClient(RegionEndpoint.USEast1);

// The Converse API works the same for ALL models — Claude, Llama, Titan, etc.
var request = new ConverseRequest
{
    ModelId = "anthropic.claude-3-5-sonnet-20241022-v2:0",  // Change just this to switch models
    Messages = new List<Message>
    {
        new Message
        {
            Role = ConversationRole.User,
            Content = new List<ContentBlock>
            {
                new ContentBlock { Text = "Explain dependency injection in C#." }
            }
        }
    },
    System = new List<SystemContentBlock>
    {
        new SystemContentBlock { Text = "You are a helpful .NET architect. Be concise." }
    },
    InferenceConfig = new InferenceConfiguration
    {
        MaxTokens = 500,
        Temperature = 0.1f
    }
};

var response = await client.ConverseAsync(request);
var answer = response.Output.Message.Content[0].Text;
Console.WriteLine(answer);
```

> 💡 **The Converse API is the recommended approach** for new development. It provides a unified interface across all Bedrock models — no need to deal with model-specific JSON formats.

---

## 7.8 Bedrock Embeddings in C#

For RAG, you need embeddings. Here's how to use Amazon Titan Embed:

```csharp
public class BedrockEmbeddingService
{
    private readonly AmazonBedrockRuntimeClient _client;
    private readonly string _modelId;

    public BedrockEmbeddingService(
        AmazonBedrockRuntimeClient client,
        string modelId = "amazon.titan-embed-text-v2:0")
    {
        _client = client;
        _modelId = modelId;
    }

    public async Task<float[]> GenerateEmbeddingAsync(string text)
    {
        var requestBody = JsonSerializer.Serialize(new
        {
            inputText = text,
            dimensions = 1024,
            normalize = true
        });

        var request = new InvokeModelRequest
        {
            ModelId = _modelId,
            ContentType = "application/json",
            Accept = "application/json",
            Body = new MemoryStream(Encoding.UTF8.GetBytes(requestBody))
        };

        var response = await _client.InvokeModelAsync(request);
        var responseBody = await JsonSerializer.DeserializeAsync<JsonElement>(response.Body);

        return responseBody.GetProperty("embedding")
            .EnumerateArray()
            .Select(e => e.GetSingle())
            .ToArray();
    }

    public async Task<float[][]> GenerateEmbeddingsAsync(IEnumerable<string> texts)
    {
        // Titan processes one text at a time, so we batch manually
        var tasks = texts.Select(text => GenerateEmbeddingAsync(text));
        return await Task.WhenAll(tasks);
    }
}

// Usage
var embeddingService = new BedrockEmbeddingService(bedrockClient);

var embedding = await embeddingService.GenerateEmbeddingAsync(
    "How do I process a refund?"
);

Console.WriteLine($"Dimensions: {embedding.Length}");  // 1024
```

---

## 7.9 Complete Bedrock RAG Example

Let's tie it all together — a mini RAG system using Bedrock:

```csharp
using Amazon;
using Amazon.BedrockRuntime;
using Amazon.BedrockRuntime.Model;
using System.Text.Json;

// ═══════════════════════════════════════════════════════════
// Setup
// ═══════════════════════════════════════════════════════════
var bedrockClient = new AmazonBedrockRuntimeClient(RegionEndpoint.USEast1);
var embeddingService = new BedrockEmbeddingService(bedrockClient);

// ═══════════════════════════════════════════════════════════
// Step 1: Simulated document chunks (in reality, from a vector DB)
// ═══════════════════════════════════════════════════════════
var documentChunks = new List<string>
{
    "Our return policy allows returns within 30 days of purchase. " +
    "Items must be in original condition with tags attached.",
    
    "Shipping is free for orders over $50. Standard shipping takes " +
    "3-5 business days. Express shipping is available for $12.99.",
    
    "Our customer support hours are Monday to Friday, 9 AM to 6 PM EST. " +
    "You can reach us at support@example.com or call 1-800-555-0123.",
    
    "Premium members get free express shipping, priority support, " +
    "and extended returns up to 60 days."
};

// ═══════════════════════════════════════════════════════════
// Step 2: Generate embeddings for all chunks
// ═══════════════════════════════════════════════════════════
Console.WriteLine("Generating embeddings for document chunks...");
var chunkEmbeddings = new List<(string Text, float[] Embedding)>();

foreach (var chunk in documentChunks)
{
    var embedding = await embeddingService.GenerateEmbeddingAsync(chunk);
    chunkEmbeddings.Add((chunk, embedding));
}

// ═══════════════════════════════════════════════════════════
// Step 3: User asks a question
// ═══════════════════════════════════════════════════════════
var question = "How long do I have to return an item?";
Console.WriteLine($"\nQuestion: {question}");

// Embed the question
var questionEmbedding = await embeddingService.GenerateEmbeddingAsync(question);

// ═══════════════════════════════════════════════════════════
// Step 4: Find most similar chunks (simple cosine similarity)
// ═══════════════════════════════════════════════════════════
var scored = chunkEmbeddings
    .Select(c => (c.Text, Score: CosineSimilarity(questionEmbedding, c.Embedding)))
    .OrderByDescending(c => c.Score)
    .Take(2)
    .ToList();

Console.WriteLine("\nRetrieved chunks:");
foreach (var (text, score) in scored)
{
    Console.WriteLine($"  Score: {score:F3} | {text[..50]}...");
}

// ═══════════════════════════════════════════════════════════
// Step 5: Build prompt and call Claude
// ═══════════════════════════════════════════════════════════
var context = string.Join("\n\n", scored.Select(s => s.Text));

var converseRequest = new ConverseRequest
{
    ModelId = "anthropic.claude-3-haiku-20240307-v1:0",
    System = new List<SystemContentBlock>
    {
        new SystemContentBlock 
        { 
            Text = "Answer questions using ONLY the provided context. " +
                   "If the answer isn't in the context, say so." 
        }
    },
    Messages = new List<Message>
    {
        new Message
        {
            Role = ConversationRole.User,
            Content = new List<ContentBlock>
            {
                new ContentBlock
                {
                    Text = $"Context:\n{context}\n\nQuestion: {question}"
                }
            }
        }
    },
    InferenceConfig = new InferenceConfiguration
    {
        MaxTokens = 300,
        Temperature = 0.1f
    }
};

var response = await bedrockClient.ConverseAsync(converseRequest);
var answer = response.Output.Message.Content[0].Text;

Console.WriteLine($"\nAnswer: {answer}");

// ═══════════════════════════════════════════════════════════
// Helper: Cosine Similarity
// ═══════════════════════════════════════════════════════════
static float CosineSimilarity(float[] a, float[] b)
{
    float dotProduct = 0, normA = 0, normB = 0;
    for (int i = 0; i < a.Length; i++)
    {
        dotProduct += a[i] * b[i];
        normA += a[i] * a[i];
        normB += b[i] * b[i];
    }
    return dotProduct / (MathF.Sqrt(normA) * MathF.Sqrt(normB));
}
```

---

## 7.10 Bedrock Pricing

| Model | Input (per 1M tokens) | Output (per 1M tokens) |
|-------|----------------------|----------------------|
| Claude 3.5 Sonnet | $3.00 | $15.00 |
| Claude 3 Haiku | $0.25 | $1.25 |
| Llama 3.1 70B | $2.65 | $3.50 |
| Llama 3.1 8B | $0.22 | $0.22 |
| Titan Text Express | $0.20 | $0.60 |
| Titan Embed V2 | $0.02 | N/A |

> 💡 For RAG, your main costs are: embedding generation (cheap) + LLM calls (most of the cost). Start with Haiku or Llama 8B for learning.

---

## 7.11 Common Bedrock Issues and Solutions

| Issue | Cause | Solution |
|-------|-------|----------|
| `AccessDeniedException` | Model access not enabled | Enable model access in Bedrock console |
| `ValidationException` | Wrong request format | Use Converse API (unified format) |
| `ThrottlingException` | Rate limit exceeded | Implement retry with exponential backoff |
| `ResourceNotFoundException` | Model not available in region | Check region support, try `us-east-1` |
| Credential errors | Missing or expired AWS credentials | Run `aws configure` or check IAM role |

---

## 7.12 Exercises

### Exercise 1: Call Claude on Bedrock
Using the Converse API, call Claude 3 Haiku and ask it to explain the Strategy pattern in C#. Print the response.

### Exercise 2: Generate Embeddings
Use Titan Embed V2 to generate embeddings for 3 sentences. Calculate the cosine similarity between each pair. Which two are most similar?

### Exercise 3: Provider Comparison
Modify the code to call the same question on:
1. Claude 3 Haiku (Bedrock)
2. Llama 3.1 8B (Bedrock)

Compare: response quality, response time, and cost (estimate from token counts).

---

> **Next**: [Part 8 — Using Local Models (Gemma, Llama)](Part-08_Local-Models.md) — where we learn to run AI models on your own machine.
