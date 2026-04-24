# 🧠 AI RAG in C# — The Complete Handbook

> **From Backend Engineer to RAG Builder**
> A practical, step-by-step guide to building Retrieval-Augmented Generation systems in C# using Semantic Kernel, AWS Bedrock, Azure OpenAI, and local models.

---

## Who Is This For?

You are a **C#/.NET backend engineer** with solid experience in:
- APIs, Clean Architecture, Dependency Injection
- Async programming, distributed systems
- Cloud basics (AWS/Azure)

You have **never built a RAG system** before, and you want to learn it **properly** — not by copy-pasting, but by truly understanding every piece.

---

## What You Will Build

By the end of this handbook, you will be able to:

| Skill | Status |
|-------|--------|
| Understand how RAG works end-to-end | ✅ |
| Use Semantic Kernel confidently in C# | ✅ |
| Integrate OpenAI, Llama, Gemma, Claude | ✅ |
| Run local models via Ollama / LM Studio | ✅ |
| Use AWS Bedrock for production AI | ✅ |
| Understand Azure equivalents | ✅ |
| Build a real RAG API with ASP.NET Core | ✅ |
| Deploy to AWS (S3, ECS, Bedrock, pgvector) | ✅ |
| Debug and observe your AI system | ✅ |
| Avoid common beginner mistakes | ✅ |

---

## 📚 Table of Contents

### Foundation — Understanding AI and RAG

| Part | Title | Focus |
|------|-------|-------|
| [Part 1](Part-01_Mental-Model-of-AI-and-RAG.md) | The Mental Model of AI and RAG | What LLMs are, why RAG exists, backend analogies |
| [Part 2](Part-02_Core-AI-Concepts.md) | Core AI Concepts Explained Slowly | Tokens, embeddings, chunking, temperature — no magic |
| [Part 3](Part-03_Architecture-of-RAG.md) | The Architecture of a RAG System | End-to-end flow, where each part runs |

### C# and Semantic Kernel

| Part | Title | Focus |
|------|-------|-------|
| [Part 4](Part-04_Semantic-Kernel-Introduction.md) | C# and Semantic Kernel Introduction | What SK is, why use it, mapping to ASP.NET concepts |
| [Part 5](Part-05_Setting-Up-Semantic-Kernel.md) | Setting Up a Semantic Kernel Project | Project structure, NuGet packages, first app |
| [Part 6](Part-06_Using-OpenAI.md) | Using OpenAI from C# | Chat completion, multi-turn, Azure OpenAI comparison |

### Cloud and Local Models

| Part | Title | Focus |
|------|-------|-------|
| [Part 7](Part-07_AWS-Bedrock.md) | Using AWS Bedrock from C# | Bedrock setup, Llama/Claude/Titan, SK integration |
| [Part 8](Part-08_Local-Models.md) | Using Local Models (Gemma, Llama) | Ollama, LM Studio, Docker, connecting to SK |

### Data Pipeline — Embeddings, Vectors, Chunking

| Part | Title | Focus |
|------|-------|-------|
| [Part 9](Part-09_Embeddings-and-Vector-Databases.md) | Embeddings and Vector Databases | What embeddings are, pgvector, Qdrant, Pinecone |
| [Part 10](Part-10_Chunking-Strategy.md) | Chunking Strategy | Why chunking matters, size, overlap, good vs bad |

### Building the RAG System

| Part | Title | Focus |
|------|-------|-------|
| [Part 11](Part-11_First-RAG-App.md) | Building the First Real RAG App | End-to-end project: query PDFs with AI |
| [Part 12](Part-12_Semantic-Kernel-Memory.md) | Adding Semantic Kernel Memory | Save/retrieve embeddings, practical examples |
| [Part 13](Part-13_RAG-API.md) | Building an API Around the RAG System | ASP.NET Core API, upload + question endpoints |

### Cloud Hosting and Deployment

| Part | Title | Focus |
|------|-------|-------|
| [Part 14](Part-14_AWS-Hosting.md) | AWS Hosting Deep Dive | S3, Bedrock, ECS, pgvector, IAM, architecture |
| [Part 15](Part-15_Azure-Equivalent.md) | Azure Equivalent | Service mapping, when to choose AWS vs Azure |

### Production Skills

| Part | Title | Focus |
|------|-------|-------|
| [Part 16](Part-16_Common-Mistakes.md) | Common Beginner Mistakes | What goes wrong and how to avoid it |
| [Part 17](Part-17_Debugging-and-Observability.md) | Debugging and Observability | Inspect prompts, chunks, bad answers |
| [Part 18](Part-18_Production-Readiness.md) | Production Readiness | Caching, retry, security, cost, multi-user |

### Practice and Reference

| Part | Title | Focus |
|------|-------|-------|
| [Part 19](Part-19_Exercises-and-Projects.md) | Exercises and Mini Projects | Practice problems and capstone project |
| [Part 20](Part-20_Cheat-Sheet.md) | Final Cheat Sheet | Quick reference for everything |

---

## 🛠 How to Use This Handbook

1. **Read sequentially** — Each part builds on the previous one
2. **Type the code yourself** — Don't copy-paste; build muscle memory
3. **Do the exercises** — They reinforce understanding
4. **Build the project** — Parts 11-14 build a real system step by step
5. **Use the cheat sheet** — Part 20 is your quick reference

---

## Prerequisites

- .NET 8 SDK installed
- An IDE (Visual Studio 2022 / VS Code / Rider)
- An AWS account (free tier works for learning)
- Git basics
- Willingness to learn — that's the most important one

---

> 💡 **This handbook is written by a senior engineer, for a backend engineer who wants to build AI systems — not study AI theory.**
>
> Every concept maps back to something you already know.

Let's begin with [Part 1 — The Mental Model of AI and RAG](Part-01_Mental-Model-of-AI-and-RAG.md).
