# Hi, I'm Furkan 👋

ML Engineer with 4+ years of software engineering experience across backend systems, distributed
architectures, cloud infrastructure, and production AI platforms.

- 🤖 Currently building an on-premise AI software-engineering platform: an LLM coding-agent engine,
  secure sandboxes, self-hosted LLM inference, and evaluation benchmarks
- ☁️ Previously built a serverless, AWS-based media-authenticity platform as a founding engineer
- 🧠 Background in Java/Go microservices, event-driven systems, enterprise auth, resilience patterns,
  and full-stack development
- 🎓 B.Sc. in Computer Engineering
- 🌍 Open to ML engineering, backend, and distributed systems roles

## 🧰 Tech Stack

**ML / AI Systems**
![Python](https://img.shields.io/badge/-Python-3776AB?style=flat-square&logo=python&logoColor=white)
![FastAPI](https://img.shields.io/badge/-FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white)
![LangGraph](https://img.shields.io/badge/-LangGraph-1C3C3C?style=flat-square&logo=langchain&logoColor=white)
![vLLM](https://img.shields.io/badge/-vLLM-30A2FF?style=flat-square)
![MCP](https://img.shields.io/badge/-MCP-000000?style=flat-square)
![Qdrant](https://img.shields.io/badge/-Qdrant-DC244C?style=flat-square)
![SageMaker](https://img.shields.io/badge/-SageMaker-232F3E?style=flat-square&logo=amazonaws&logoColor=white)

**Backend & Distributed Systems**
![Java](https://img.shields.io/badge/-Java-ED8B00?style=flat-square&logo=openjdk&logoColor=white)
![Go](https://img.shields.io/badge/-Go-00ADD8?style=flat-square&logo=go&logoColor=white)
![C](https://img.shields.io/badge/-C-A8B9CC?style=flat-square&logo=c&logoColor=white)
![TypeScript](https://img.shields.io/badge/-TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white)
![Spring Boot](https://img.shields.io/badge/-Spring%20Boot-6DB33F?style=flat-square&logo=springboot&logoColor=white)
![Quarkus](https://img.shields.io/badge/-Quarkus-4695EB?style=flat-square&logo=quarkus&logoColor=white)
![gRPC](https://img.shields.io/badge/-gRPC-4285F4?style=flat-square&logo=google&logoColor=white)
![Kafka](https://img.shields.io/badge/-Kafka-231F20?style=flat-square&logo=apachekafka&logoColor=white)

**Cloud, Infrastructure & DevOps**
![AWS](https://img.shields.io/badge/-AWS-232F3E?style=flat-square&logo=amazonaws&logoColor=white)
![Docker](https://img.shields.io/badge/-Docker-2496ED?style=flat-square&logo=docker&logoColor=white)
![Kubernetes](https://img.shields.io/badge/-Kubernetes-326CE5?style=flat-square&logo=kubernetes&logoColor=white)
![Helm](https://img.shields.io/badge/-Helm-0F1689?style=flat-square&logo=helm&logoColor=white)
![Terraform](https://img.shields.io/badge/-Terraform-7B42BC?style=flat-square&logo=terraform&logoColor=white)
![Pulumi](https://img.shields.io/badge/-Pulumi-8A3391?style=flat-square&logo=pulumi&logoColor=white)
![Linux](https://img.shields.io/badge/-Linux-FCC624?style=flat-square&logo=linux&logoColor=black)
![GitHub Actions](https://img.shields.io/badge/-GitHub%20Actions-2088FF?style=flat-square&logo=githubactions&logoColor=white)
![Bitbucket](https://img.shields.io/badge/-Bitbucket%20Pipelines-0052CC?style=flat-square&logo=bitbucket&logoColor=white)
![Jenkins](https://img.shields.io/badge/-Jenkins-D24939?style=flat-square&logo=jenkins&logoColor=white)

**Data & Observability**
![PostgreSQL](https://img.shields.io/badge/-PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white)
![DynamoDB](https://img.shields.io/badge/-DynamoDB-4053D6?style=flat-square&logo=amazondynamodb&logoColor=white)
![Redis](https://img.shields.io/badge/-Redis-DC382D?style=flat-square&logo=redis&logoColor=white)
![MySQL](https://img.shields.io/badge/-MySQL-4479A1?style=flat-square&logo=mysql&logoColor=white)
![Prometheus](https://img.shields.io/badge/-Prometheus-E6522C?style=flat-square&logo=prometheus&logoColor=white)
![Grafana](https://img.shields.io/badge/-Grafana-F46800?style=flat-square&logo=grafana&logoColor=white)
![Jaeger](https://img.shields.io/badge/-Jaeger-66CFE3?style=flat-square&logo=jaeger&logoColor=black)

**Frontend & Game Dev**
![React](https://img.shields.io/badge/-React-61DAFB?style=flat-square&logo=react&logoColor=black)
![Next.js](https://img.shields.io/badge/-Next.js-000000?style=flat-square&logo=nextdotjs&logoColor=white)
![Vite](https://img.shields.io/badge/-Vite-646CFF?style=flat-square&logo=vite&logoColor=white)
![Unity](https://img.shields.io/badge/-Unity-000000?style=flat-square&logo=unity&logoColor=white)
![C#](https://img.shields.io/badge/-C%23-512BD4?style=flat-square&logo=dotnet&logoColor=white)

## 🚀 What I Work On

### 🤖 AI Coding Agents
- Agent loops in Python (FastAPI, LangGraph) with tool calling against self-hosted vLLM endpoints
- File, edit, and shell tools behind permission rules; context compaction for long sessions;
  resumable sessions; specialised sub-agents for planning and review
- MCP tool integration and LSP diagnostics fed back into the agent loop
- Quality gates on generated changes: test runs compared against a pre-change baseline, static
  type checks (mypy, tsc), and headless-browser runtime checks
- Loop detection with targeted recovery when an agent stops making progress

### 🛡️ Sandboxed Execution
- Per-language Docker images (Python, Node/TS, Java, Kotlin, Go, .NET, PHP, Dart) bundling
  toolchains and language servers
- Network isolation per sandbox with egress through a proxy, a local package mirror, refusal of
  secret files, and append-only audit logging

### 📏 LLM Evaluation & Inference
- Spec-to-code benchmarks scored by hidden tests across many languages and frameworks
- A/B comparisons against open-source agents and public benchmarks (e.g. Aider polyglot)
- Self-hosted LLM and embedding serving on shared GPUs, per-model context budgets, and
  concurrency that adapts to inference load

### ☁️ Cloud & Platform Engineering
- Serverless AWS (Lambda, DynamoDB, S3, CloudFront) with least-privilege IAM, provisioned with
  Pulumi and Terraform
- GPU-backed SageMaker inference endpoints for ML models
- Media-authenticity checks combining metadata analysis, C2PA provenance, compression-artifact
  analysis, and AI-generation detection into a single scored verdict
- Helm charts, air-gapped installs, self-hosted CI runners, and Prometheus/Grafana monitoring
- CI quality and security tooling: GitHub Actions, SonarCloud, gitleaks, and Architecture Decision
  Records

### 🌐 Backend & Distributed Systems
- Spring Boot and Quarkus microservices, including a Spring Boot → Quarkus migration with Panache ORM
- Retry and circuit-breaker patterns, message routing and transformation pipelines, and
  LDAP/OAuth2/JWT authentication
- Go/gRPC/Protobuf leaderboard and tournament services with DynamoDB and Redis cache-aside,
  deployed with Kubernetes, Helm, and Terraform, observed with Prometheus/Grafana/Loki, and
  validated with load and chaos testing

### 🎮 Game Development
- Unity 6 / C# mobile puzzle game on an engine-independent rules core
- Best-first search solver that proves every level solvable, and a seeded procedural generator
  that fits levels to a difficulty curve
- Custom HLSL/ShaderLab shaders, edit/play-mode and screenshot tests, and Android/iOS build
  automation

## 📫 Connect

[![LinkedIn](https://img.shields.io/badge/-LinkedIn-0077B5?style=flat-square&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/ffbilsel/)
