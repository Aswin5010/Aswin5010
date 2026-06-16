# M.S. Aswin

**Technical Architect** — Cloud-Native Platforms · AI Integration · Distributed Systems

Chennai, India · [LinkedIn](https://www.linkedin.com/in/aswin-sekar-1054) · aswin5010@gmail.com

---

## What I actually do

I own the architecture layer — the decisions that determine whether a system survives real load, real failures, and real growth. Not just design diagrams. The whole thing: cost, reliability, identity, observability, and the AI stack that's now part of every serious product.

11 years of this across healthcare, SaaS, FinTech, and AI-enabled platforms.

---

## Five things I've shipped that I can defend in any room

**→ 64% LLM cost reduction** — AI4QA platform was spending $250/month on model API calls. Designed a routing strategy: lightweight models for summarisation, larger models for test case generation and planning. Dropped to $89/month without touching output quality.

**→ p95 latency: 15 minutes → under 1 second** — GoEditGraphics was storing images as base64 blobs inside PostgreSQL. Queries were timing out at the 95th percentile. Migrated to S3 with URL references. Fixed the root cause, not the symptom.

**→ P0 resolved in 2 days** — NurtureBox (Bloom) had signup failures and auth timeouts in production. Root cause: synchronous auth SDK calls blocking FastAPI's async event loop. Diagnosed, fixed, and restored SLA compliance without downtime.

**→ ArcheHealth: MVP → multi-terabyte** — Designed the infrastructure for a clinical data platform serving major US hospital networks. Multi-environment AWS/Kubernetes, Keycloak + Azure Entra ID SSO, Prometheus/Grafana/Loki observability. Scaled from initial datasets to multi-terabyte healthcare workloads with no architecture redesign.

**→ datalake npm package** — Built a Redis-based data store for 4TB of people/company data across multiple vendor formats before RedisSearch existed. Hash-based key-value storage + set-based indexing for high-speed bulk profile search and download. Reached 50–70 downloads/week at peak.

---

## Current focus

Building **ISDP (Intelligent System Design Platform)** — an AI-driven architecture generation tool.

The idea: compress the requirement gathering → architecture design → cost estimation → diagram generation workflow into a single AI-orchestrated flow. POC includes voice-to-text input, Q&A-based requirement extraction, Miro/Lucidchart API integration, canvas drag-and-drop diagram builder, and a DSL-to-diagram rendering engine.

Published the white paper: [Why I Spent 6 Months Thinking About AI-Driven Architecture Generation](https://www.linkedin.com/pulse/why-i-spent-6-months-thinking-ai-driven-architecture-generation-f0scc)

---

## Stack I can defend technically (not just list)

| Area | Technologies |
|---|---|
| Cloud | AWS (EC2, ECS/EKS, Lambda, API Gateway, SQS/SNS, RDS, S3, CloudFront, Cognito, CloudWatch, Step Functions) · Azure (Entra ID) |
| Containers & Orchestration | Docker · Kubernetes (EKS) · Istio · Knative (scale-to-zero) · Serverless |
| CI/CD & IaC | GitHub Actions · Jenkins (self-hosted) · Terraform · Maven |
| Observability | Prometheus · Grafana · Loki · CloudWatch · distributed tracing |
| AI & LLM | OpenAI · OpenRouter · Gemini · Anthropic · AWS Bedrock · RAG pipelines · embedding generation · vector stores (pgvector, Qdrant, Elasticsearch) |
| Identity & Security | Keycloak (OIDC/SAML/SPI) · Azure Entra ID SSO · RBAC · IAM · VPC · WAF |
| Databases | PostgreSQL · MongoDB · Redis · MySQL · Elasticsearch · S3 |
| Backend | Node.js · Python (FastAPI) · Java Spring Boot · REST APIs · Event-Driven Architecture |

---

## Open to

- Freelance architecture consulting (reviews, design, second opinions)
- AI/LLM integration projects
- Keycloak IAM setup and multi-tenant identity
- Short projects · Part-time retainers · Consulting calls

📩 aswin5010@gmail.com

---

## Currently pursuing

MBA in Artificial Intelligence & Data Science — SRM Institute of Science and Technology (2027)
Focus: AI in system design and platform engineering

---

*Independent research and personal projects. All views my own.*
