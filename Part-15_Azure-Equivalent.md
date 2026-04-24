# Part 15 — Azure Equivalent

> **Goal**: Map every AWS service from the previous part to its Azure equivalent. Understand when to choose AWS vs Azure for RAG systems.

---

## 15.1 Service Mapping — The Complete Table

| Purpose | AWS Service | Azure Service | Notes |
|---------|-------------|---------------|-------|
| **LLM (Chat)** | Bedrock (Claude, Llama) | Azure OpenAI (GPT-4o) | Azure gives you OpenAI models with enterprise SLA |
| **Embeddings** | Bedrock (Titan Embed) | Azure OpenAI (text-embedding-3-small) | Same OpenAI embedding models |
| **Document Storage** | S3 | Azure Blob Storage | Virtually identical in capability |
| **Vector Database** | RDS PostgreSQL + pgvector | Azure Database for PostgreSQL + pgvector | Same pgvector extension |
| **Vector Database (Alternative)** | OpenSearch Service | Azure AI Search | Managed search with vector support |
| **Container Hosting** | ECS Fargate | Azure Container Apps | Serverless containers |
| **Serverless Functions** | Lambda | Azure Functions | Short-lived compute |
| **API Gateway** | API Gateway | Azure API Management | API management and routing |
| **Secrets** | Secrets Manager | Azure Key Vault | Secret storage |
| **Logging** | CloudWatch | Azure Monitor + App Insights | Observability |
| **Authentication** | IAM | Microsoft Entra ID (Azure AD) | Identity and access |
| **Container Registry** | ECR | Azure Container Registry (ACR) | Docker image storage |
| **Networking** | VPC | Virtual Network (VNet) | Network isolation |
| **Load Balancer** | ALB | Azure Front Door / App Gateway | Traffic distribution |
| **Queue** | SQS | Azure Service Bus / Storage Queue | Async messaging |

---

## 15.2 Azure Architecture Diagram

```
┌──────────────────────────────────────────────────────────────────────┐
│                       AZURE PRODUCTION ARCHITECTURE                   │
├──────────────────────────────────────────────────────────────────────┤
│                                                                      │
│   Users                                                              │
│     │                                                                │
│     ▼                                                                │
│  ┌─────────────────────┐                                             │
│  │  Azure Front Door   │  (CDN + WAF + Load Balancing)               │
│  └──────────┬──────────┘                                             │
│             │                                                        │
│             ▼                                                        │
│  ┌──────────────────────────────────────────────┐                    │
│  │        Azure Container Apps                   │                    │
│  │                                               │                    │
│  │   ┌─────────────────────────────────┐        │                    │
│  │   │  PolicyBot.Api                  │        │                    │
│  │   │  (ASP.NET Core container)       │        │                    │
│  │   └─────────┬──────────┬────────────┘        │                    │
│  └─────────────│──────────│─────────────────────┘                    │
│                │          │                                           │
│     ┌──────────▼──┐  ┌───▼───────────┐  ┌───────────────────┐       │
│     │  Azure      │  │  Azure Blob   │  │  Azure Database   │       │
│     │  OpenAI     │  │  Storage      │  │  for PostgreSQL   │       │
│     │             │  │               │  │  + pgvector        │       │
│     │  • GPT-4o   │  │  • Raw docs   │  │                   │       │
│     │  • Embedding│  │  • Uploads    │  │  • Chunks          │       │
│     └─────────────┘  └───────────────┘  │  • Embeddings      │       │
│                                          └───────────────────┘       │
│                                                                      │
│  ┌─── OR (Azure-native vector search) ──────────────────────────┐   │
│  │  Azure AI Search (instead of pgvector)                        │   │
│  │  Built-in vector search + semantic ranking + hybrid search    │   │
│  └───────────────────────────────────────────────────────────────┘   │
│                                                                      │
│  Supporting Services:                                                │
│  • Azure Key Vault (secrets)                                        │
│  • Azure Monitor + Application Insights (observability)             │
│  • Microsoft Entra ID (authentication)                              │
│  • Azure Container Registry (Docker images)                         │
│                                                                      │
└──────────────────────────────────────────────────────────────────────┘
```

---

## 15.3 Key Differences in Code

### LLM Integration

```csharp
// ═══════════ AWS Bedrock ═══════════
var bedrockClient = new AmazonBedrockRuntimeClient(RegionEndpoint.USEast1);
// Uses IAM role credentials (no API key)
// Multiple model providers (Claude, Llama, Titan)

// ═══════════ Azure OpenAI ═══════════
builder.AddAzureOpenAIChatCompletion(
    deploymentName: "gpt4o-deployment",
    endpoint: "https://myresource.openai.azure.com/",
    credentials: new DefaultAzureCredential()  // Managed Identity (no API key)
);
// Only OpenAI models (GPT-4o, GPT-4o-mini)
```

### Document Storage

```csharp
// ═══════════ AWS S3 ═══════════
var s3Client = new AmazonS3Client();
await s3Client.PutObjectAsync(new PutObjectRequest
{
    BucketName = "policybot-documents",
    Key = "documents/handbook.pdf",
    InputStream = fileStream
});

// ═══════════ Azure Blob Storage ═══════════
var blobClient = new BlobServiceClient(connectionString);
var container = blobClient.GetBlobContainerClient("documents");
var blob = container.GetBlobClient("handbook.pdf");
await blob.UploadAsync(fileStream);
```

### Secrets

```csharp
// ═══════════ AWS Secrets Manager ═══════════
var smClient = new AmazonSecretsManagerClient();
var secret = await smClient.GetSecretValueAsync(
    new GetSecretValueRequest { SecretId = "policybot/db-password" });

// ═══════════ Azure Key Vault ═══════════
var kvClient = new SecretClient(
    new Uri("https://policybot-vault.vault.azure.net/"),
    new DefaultAzureCredential());
var secret = await kvClient.GetSecretAsync("db-password");
```

---

## 15.4 Azure AI Search — Azure's Native Vector DB

Azure AI Search (formerly Cognitive Search) is Azure's managed search service with built-in vector support. It's the main alternative to pgvector when on Azure.

### Why Azure AI Search?

| Feature | pgvector | Azure AI Search |
|---------|---------|-----------------|
| **Setup** | Need PostgreSQL | Fully managed |
| **Hybrid search** | Vector only | Vector + keyword + semantic |
| **Built-in AI** | Manual | Built-in document cracking and enrichment |
| **Scaling** | Manual | Auto-scale partitions |
| **Cost** | Cheaper | More expensive but more features |

```csharp
using Azure.Search.Documents;
using Azure.Search.Documents.Models;
using Azure;

// Create client
var searchClient = new SearchClient(
    new Uri("https://policybot-search.search.windows.net"),
    "policy-chunks",
    new AzureKeyCredential("api-key")
);

// Vector search
var vectorQuery = new VectorizedQuery(queryEmbedding)
{
    KNearestNeighborsCount = 5,
    Fields = { "contentVector" }
};

var options = new SearchOptions
{
    VectorSearch = new() { Queries = { vectorQuery } },
    Select = { "content", "sourceName", "section" }
};

var results = await searchClient.SearchAsync<SearchResult>(null, options);

await foreach (var result in results.Value.GetResultsAsync())
{
    Console.WriteLine($"Score: {result.Score}");
    Console.WriteLine($"Content: {result.Document.Content}");
}
```

---

## 15.5 When to Choose AWS vs Azure

### Choose AWS When:

| Reason | Details |
|--------|---------|
| **Multi-model strategy** | Bedrock gives you Claude, Llama, Mistral, and Titan — Azure locks you into OpenAI |
| **Already on AWS** | Your infrastructure is AWS; avoid multi-cloud complexity |
| **Cost optimization** | Bedrock's pay-per-use with no model deployment needed |
| **Open models** | You want open models (Llama, Mistral) on managed infrastructure |
| **S3 dependency** | Your data pipeline already uses S3 |

### Choose Azure When:

| Reason | Details |
|--------|---------|
| **OpenAI models** | You specifically want GPT-4o/GPT-4 with enterprise SLA |
| **Already on Azure** | Your infrastructure is Azure |
| **Microsoft ecosystem** | You use Microsoft 365, Teams, or Power Platform |
| **Azure AI Search** | You need hybrid search (vector + keyword + semantic) |
| **Managed Identity** | Azure's identity integration is very mature for .NET apps |
| **Compliance** | Azure has broader compliance certifications in some industries |

### The Pragmatic Answer

```
Most real-world decision:

  "Which cloud is your company already using?"
  
  If AWS → Use AWS Bedrock
  If Azure → Use Azure OpenAI
  If neither → Start with OpenAI direct, deploy to whichever cloud 
               your team knows better
```

---

## 15.6 Multi-Cloud Configuration Pattern

If you want your code to work on either cloud:

```csharp
public static class AiServiceRegistration
{
    public static IServiceCollection AddRagServices(
        this IServiceCollection services,
        IConfiguration config)
    {
        var provider = config["AI:Provider"];

        var kernelBuilder = services.AddKernel();

        switch (provider)
        {
            case "OpenAI":
                kernelBuilder
                    .AddOpenAIChatCompletion(config["AI:ModelId"]!, config["AI:ApiKey"]!)
                    .AddOpenAITextEmbeddingGeneration(
                        config["AI:EmbeddingModel"]!, config["AI:ApiKey"]!);
                break;

            case "AzureOpenAI":
                kernelBuilder
                    .AddAzureOpenAIChatCompletion(
                        config["AI:DeploymentName"]!, config["AI:Endpoint"]!, 
                        new DefaultAzureCredential())
                    .AddAzureOpenAITextEmbeddingGeneration(
                        config["AI:EmbeddingDeployment"]!, config["AI:Endpoint"]!,
                        new DefaultAzureCredential());
                break;

            case "Bedrock":
                // Register custom Bedrock service
                services.AddSingleton<IChatCompletionService>(sp =>
                {
                    var client = new AmazonBedrockRuntimeClient(
                        RegionEndpoint.GetBySystemName(config["AI:Region"]!));
                    return new BedrockChatCompletionService(client, config["AI:ModelId"]!);
                });
                break;

            case "Ollama":
                kernelBuilder
                    .AddOpenAIChatCompletion(config["AI:ModelId"]!, "local",
                        new Uri(config["AI:Endpoint"]!))
                    .AddOpenAITextEmbeddingGeneration(
                        config["AI:EmbeddingModel"]!, "local",
                        new Uri(config["AI:Endpoint"]!));
                break;
        }

        return services;
    }
}
```

---

## 15.7 Cost Comparison

| Service | AWS Monthly Cost | Azure Monthly Cost |
|---------|-----------------|-------------------|
| LLM (100K requests) | Bedrock Claude Haiku: ~$50 | Azure OpenAI GPT-4o-mini: ~$40 |
| Embeddings (100K) | Titan Embed: ~$5 | text-embedding-3-small: ~$4 |
| Document Storage | S3: ~$0.25 | Blob Storage: ~$0.25 |
| Vector DB (pgvector) | RDS t3.medium: ~$35 | Azure PostgreSQL: ~$40 |
| Vector DB (managed) | OpenSearch: ~$80 | AI Search (Basic): ~$75 |
| Container Hosting | ECS Fargate: ~$30 | Container Apps: ~$25 |
| **Total (pgvector)** | **~$120** | **~$110** |
| **Total (managed search)** | **~$165** | **~$145** |

> Prices are approximate and vary by region and usage patterns.

---

## 15.8 Exercises

### Exercise 1: Service Mapping
Without looking at the table, write down the Azure equivalent for each AWS service: S3, Bedrock, ECS Fargate, RDS, Secrets Manager, CloudWatch.

### Exercise 2: Architecture Diagram
Draw the Azure production architecture for PolicyBot. Label each service with its Azure name.

### Exercise 3: Configuration
Write the `appsettings.json` and `appsettings.Production.json` for a RAG API that uses:
- Azure OpenAI for the LLM
- Azure Blob Storage for documents
- Azure Database for PostgreSQL for vector storage

---

> **Next**: [Part 16 — Common Beginner Mistakes](Part-16_Common-Mistakes.md) — where we learn what goes wrong and how to avoid it.
