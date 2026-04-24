# Part 14 — AWS Hosting Deep Dive

> **Goal**: Understand how to deploy your RAG system on AWS using S3, Bedrock, ECS, and pgvector on RDS. See the full production architecture and how all services connect.

---

## 14.1 Production Architecture Overview

```
┌──────────────────────────────────────────────────────────────────────┐
│                        AWS PRODUCTION ARCHITECTURE                    │
├──────────────────────────────────────────────────────────────────────┤
│                                                                      │
│   Users                                                              │
│     │                                                                │
│     ▼                                                                │
│  ┌────────────────┐                                                  │
│  │   API Gateway   │  (or ALB — Application Load Balancer)           │
│  │   + WAF         │                                                  │
│  └────────┬───────┘                                                  │
│           │                                                          │
│           ▼                                                          │
│  ┌────────────────────────────────────────────┐                      │
│  │           ECS Fargate (or Lambda)          │                      │
│  │                                            │                      │
│  │   ┌─────────────────────────────────┐      │                      │
│  │   │  PolicyBot.Api                  │      │                      │
│  │   │  (ASP.NET Core container)       │      │                      │
│  │   │                                 │      │                      │
│  │   │  • Document upload endpoint     │      │                      │
│  │   │  • Question answering endpoint  │      │                      │
│  │   │  • Ingestion service            │      │                      │
│  │   └─────────┬──────────┬────────────┘      │                      │
│  └─────────────│──────────│───────────────────┘                      │
│                │          │                                           │
│      ┌─────────▼──┐  ┌───▼───────────┐  ┌──────────────┐           │
│      │   Amazon   │  │   Amazon      │  │   Amazon     │           │
│      │   Bedrock  │  │   S3          │  │   RDS        │           │
│      │            │  │               │  │   PostgreSQL │           │
│      │  • Claude  │  │  • Raw docs   │  │  + pgvector  │           │
│      │  • Titan   │  │  • Uploads    │  │              │           │
│      │    Embed   │  │               │  │  • Chunks    │           │
│      │            │  │               │  │  • Embeddings│           │
│      └────────────┘  └───────────────┘  │  • Metadata  │           │
│                                          └──────────────┘           │
│                                                                      │
│  ┌────────────────────────────────────────────────────────────────┐  │
│  │                     Supporting Services                        │  │
│  │  • CloudWatch (logging + monitoring)                          │  │
│  │  • Secrets Manager (API keys, DB credentials)                 │  │
│  │  • IAM (roles and policies)                                   │  │
│  │  • VPC (network isolation)                                    │  │
│  │  • SQS (optional: async document ingestion queue)             │  │
│  └────────────────────────────────────────────────────────────────┘  │
│                                                                      │
└──────────────────────────────────────────────────────────────────────┘
```

---

## 14.2 AWS Service Deep Dive

### S3 — Document Storage

**What it does**: Stores the raw uploaded documents (PDFs, text files).

**Why S3**: Durable, cheap, scalable. You don't want raw files in your database.

```csharp
using Amazon.S3;
using Amazon.S3.Transfer;

public class S3DocumentStore
{
    private readonly IAmazonS3 _s3Client;
    private readonly string _bucketName;

    public S3DocumentStore(IAmazonS3 s3Client, string bucketName)
    {
        _s3Client = s3Client;
        _bucketName = bucketName;
    }

    public async Task<string> UploadAsync(string fileName, Stream content)
    {
        var key = $"documents/{DateTime.UtcNow:yyyy/MM/dd}/{Guid.NewGuid()}/{fileName}";
        
        var transferUtility = new TransferUtility(_s3Client);
        await transferUtility.UploadAsync(content, _bucketName, key);
        
        return key; // S3 key for later retrieval
    }

    public async Task<Stream> DownloadAsync(string key)
    {
        var response = await _s3Client.GetObjectAsync(_bucketName, key);
        return response.ResponseStream;
    }

    public async Task DeleteAsync(string key)
    {
        await _s3Client.DeleteObjectAsync(_bucketName, key);
    }
}
```

**S3 Bucket Setup**:
```bash
aws s3 mb s3://policybot-documents --region us-east-1

# Enable versioning (track document changes)
aws s3api put-bucket-versioning \
    --bucket policybot-documents \
    --versioning-configuration Status=Enabled

# Block public access
aws s3api put-public-access-block \
    --bucket policybot-documents \
    --public-access-block-configuration \
    "BlockPublicAcls=true,IgnorePublicAcls=true,BlockPublicPolicy=true,RestrictPublicBuckets=true"
```

### Bedrock — AI Models

Already covered in Part 7. For production:

```csharp
// Use IAM role-based auth (no API keys in code!)
var bedrockClient = new AmazonBedrockRuntimeClient(RegionEndpoint.USEast1);
// The ECS task role provides credentials automatically
```

### RDS PostgreSQL + pgvector — Vector Storage

**Why RDS + pgvector**:
- Managed database (backups, patching, scaling)
- pgvector extension for vector search
- One database for vectors AND application metadata

```bash
# Create RDS instance with pgvector support
aws rds create-db-instance \
    --db-instance-identifier policybot-db \
    --db-instance-class db.t3.medium \
    --engine postgres \
    --engine-version 16.1 \
    --master-username postgres \
    --master-user-password "stored-in-secrets-manager" \
    --allocated-storage 20 \
    --vpc-security-group-ids sg-xxxxx \
    --db-subnet-group-name my-db-subnet-group \
    --publicly-accessible false
```

After creation, enable pgvector:
```sql
CREATE EXTENSION IF NOT EXISTS vector;
```

### ECS Fargate — Running the API

ECS Fargate runs your containerized API without managing servers.

**Dockerfile**:
```dockerfile
# Dockerfile
FROM mcr.microsoft.com/dotnet/aspnet:8.0 AS base
WORKDIR /app
EXPOSE 8080

FROM mcr.microsoft.com/dotnet/sdk:8.0 AS build
WORKDIR /src
COPY ["PolicyBot.Api/PolicyBot.Api.csproj", "PolicyBot.Api/"]
RUN dotnet restore "PolicyBot.Api/PolicyBot.Api.csproj"
COPY . .
WORKDIR "/src/PolicyBot.Api"
RUN dotnet build -c Release -o /app/build

FROM build AS publish
RUN dotnet publish -c Release -o /app/publish

FROM base AS final
WORKDIR /app
COPY --from=publish /app/publish .
ENTRYPOINT ["dotnet", "PolicyBot.Api.dll"]
```

**ECS Task Definition** (key parts):
```json
{
    "family": "policybot-api",
    "taskRoleArn": "arn:aws:iam::123456789:role/policybot-task-role",
    "executionRoleArn": "arn:aws:iam::123456789:role/ecsTaskExecutionRole",
    "networkMode": "awsvpc",
    "requiresCompatibilities": ["FARGATE"],
    "cpu": "512",
    "memory": "1024",
    "containerDefinitions": [
        {
            "name": "policybot-api",
            "image": "123456789.dkr.ecr.us-east-1.amazonaws.com/policybot:latest",
            "portMappings": [{ "containerPort": 8080 }],
            "environment": [
                { "name": "AI__Provider", "value": "Bedrock" },
                { "name": "AI__ModelId", "value": "anthropic.claude-3-haiku-20240307-v1:0" },
                { "name": "AI__Region", "value": "us-east-1" }
            ],
            "secrets": [
                {
                    "name": "ConnectionStrings__Database",
                    "valueFrom": "arn:aws:secretsmanager:us-east-1:123456789:secret:policybot/db"
                }
            ],
            "logConfiguration": {
                "logDriver": "awslogs",
                "options": {
                    "awslogs-group": "/ecs/policybot",
                    "awslogs-region": "us-east-1",
                    "awslogs-stream-prefix": "api"
                }
            }
        }
    ]
}
```

---

## 14.3 IAM — Security

### Task Role (what the container can do)

```json
{
    "Version": "2012-10-17",
    "Statement": [
        {
            "Effect": "Allow",
            "Action": [
                "bedrock:InvokeModel",
                "bedrock:InvokeModelWithResponseStream"
            ],
            "Resource": "arn:aws:bedrock:us-east-1::foundation-model/*"
        },
        {
            "Effect": "Allow",
            "Action": [
                "s3:GetObject",
                "s3:PutObject",
                "s3:DeleteObject"
            ],
            "Resource": "arn:aws:s3:::policybot-documents/*"
        },
        {
            "Effect": "Allow",
            "Action": "secretsmanager:GetSecretValue",
            "Resource": "arn:aws:secretsmanager:us-east-1:123456789:secret:policybot/*"
        }
    ]
}
```

> 💡 **Principle of Least Privilege**: Only grant the permissions your application actually needs. Don't use wildcard `*` in production Resource fields when you can be specific.

---

## 14.4 Environment Variables and Secrets

### What Goes Where

| Data | Where to Store | Why |
|------|---------------|-----|
| AI provider name | Environment variable | Not sensitive |
| Model ID | Environment variable | Not sensitive |
| AWS region | Environment variable | Not sensitive |
| Database password | Secrets Manager | Sensitive |
| API keys | Secrets Manager | Sensitive |
| S3 bucket name | Environment variable | Not sensitive |

### Reading Secrets in C#

```csharp
using Amazon.SecretsManager;
using Amazon.SecretsManager.Model;

public static class SecretsConfig
{
    public static async Task<string> GetSecretAsync(string secretName)
    {
        var client = new AmazonSecretsManagerClient();
        var response = await client.GetSecretValueAsync(
            new GetSecretValueRequest { SecretId = secretName });
        return response.SecretString;
    }
}
```

---

## 14.5 Complete Architecture Diagram

```
Internet
    │
    ▼
┌─────────┐    ┌──────────────────────────────────────────────────┐
│   ALB   │───▶│              VPC (10.0.0.0/16)                   │
│ (HTTPS) │    │                                                    │
└─────────┘    │  ┌─── Public Subnet ──────────────────────────┐   │
               │  │  NAT Gateway (for outbound internet)       │   │
               │  └────────────────────────────────────────────┘   │
               │                                                    │
               │  ┌─── Private Subnet (App) ───────────────────┐   │
               │  │                                             │   │
               │  │  ECS Fargate                                │   │
               │  │  ├── PolicyBot.Api (container)              │   │
               │  │  │   ├── Bedrock calls (via VPC endpoint)   │   │
               │  │  │   ├── S3 calls (via VPC endpoint)        │   │
               │  │  │   └── RDS calls (via security group)     │   │
               │  │  └── Auto Scaling: 2-10 tasks               │   │
               │  │                                             │   │
               │  └─────────────────────────────────────────────┘   │
               │                                                    │
               │  ┌─── Private Subnet (Data) ──────────────────┐   │
               │  │                                             │   │
               │  │  RDS PostgreSQL + pgvector                  │   │
               │  │  ├── Multi-AZ for high availability         │   │
               │  │  ├── Automated backups                      │   │
               │  │  └── Encrypted at rest                      │   │
               │  │                                             │   │
               │  └─────────────────────────────────────────────┘   │
               │                                                    │
               └────────────────────────────────────────────────────┘
```

---

## 14.6 Cost Estimation

For a small-to-medium RAG system:

| Service | Configuration | Monthly Cost (Est.) |
|---------|--------------|-------------------|
| ECS Fargate | 2 tasks, 0.5 vCPU, 1 GB RAM | ~$30 |
| RDS PostgreSQL | db.t3.medium, 20 GB | ~$35 |
| S3 | 10 GB storage | ~$0.25 |
| Bedrock (Claude Haiku) | 100K requests/month | ~$50 |
| Bedrock (Titan Embed) | 100K embed calls | ~$5 |
| ALB | Standard usage | ~$20 |
| CloudWatch | Basic logging | ~$5 |
| **Total** | | **~$145/month** |

> 💡 For learning, you can reduce this significantly by using smaller RDS instances and fewer ECS tasks. AWS Free Tier covers some of these services for 12 months.

---

## 14.7 Lambda Alternative

For lower traffic, you can use **Lambda** instead of ECS:

| Aspect | ECS Fargate | Lambda |
|--------|------------|--------|
| **Cold start** | None | 1-3 seconds (significant for .NET) |
| **Max duration** | Unlimited | 15 minutes |
| **Cost model** | Per-hour | Per-request |
| **Best for** | Consistent traffic | Sporadic traffic |
| **Scaling** | Any scale | Automatic |

```csharp
// Lambda handler for the question endpoint
public class QuestionFunction
{
    private readonly IRagService _ragService;

    public QuestionFunction()
    {
        // Build services in constructor (reused across invocations)
        var services = new ServiceCollection();
        // ... register services
        var provider = services.BuildServiceProvider();
        _ragService = provider.GetRequiredService<IRagService>();
    }

    public async Task<APIGatewayProxyResponse> HandleAsync(
        APIGatewayProxyRequest request)
    {
        var body = JsonSerializer.Deserialize<AskQuestionRequest>(request.Body);
        var response = await _ragService.AskAsync(body.Question);
        
        return new APIGatewayProxyResponse
        {
            StatusCode = 200,
            Body = JsonSerializer.Serialize(response),
            Headers = new Dictionary<string, string> 
            { 
                { "Content-Type", "application/json" } 
            }
        };
    }
}
```

---

## 14.8 Deployment Checklist

```
□ S3 bucket created with versioning and encryption
□ RDS PostgreSQL created with pgvector extension
□ Bedrock model access enabled (Claude, Titan Embed)
□ IAM roles created (task role, execution role)
□ Secrets stored in Secrets Manager
□ ECR repository created for Docker images
□ ECS cluster and service configured
□ ALB configured with HTTPS
□ CloudWatch log groups created
□ VPC endpoints configured for Bedrock and S3
□ Health check endpoint verified
□ Security groups restrict access appropriately
□ Auto-scaling policy configured
```

---

## 14.9 Exercises

### Exercise 1: Draw Your Architecture
For a RAG system that serves 500 users across 3 time zones, draw the AWS architecture. Consider: multi-AZ, caching, and async ingestion.

### Exercise 2: Cost Calculator
Calculate the monthly cost for a RAG system that:
- Handles 1,000 questions per day
- Uses Claude 3

 Haiku (average 2,500 tokens per request)
- Uses Titan Embed (average 500 tokens per embedding)
- Stores 10,000 document chunks

### Exercise 3: IAM Policy
Write the minimal IAM policy for a RAG service that needs to: read from S3, call Claude and Titan on Bedrock, and connect to RDS.

---

> **Next**: [Part 15 — Azure Equivalent](Part-15_Azure-Equivalent.md) — where we map every AWS service to its Azure counterpart.
