# Kevin Matos

**Full Stack & AI Engineer** · Python, TypeScript, Go · LLM agents, RAG, SaaS backends
Relocating to **Dublin, Ireland** in January 2027 and open to software engineering roles.

[Portfolio](https://comply.website/kevin) · [CV (PDF)](https://comply.website/kevin/Kevin_Matos_CV.pdf) · [LinkedIn](https://www.linkedin.com/in/kevinmatoss/) · [Email](mailto:kevinmatos2006@gmail.com)

I build products end to end and keep them running: APIs, data models, web and mobile apps, AI features and the infrastructure under them. Most of my work is in production for paying clients.

## Featured: ATLAS

**[ATLAS](https://github.com/asunavlr/atlas)** · ask a business question and six LangGraph agents investigate it: guarded text-to-SQL, hybrid RAG with reranking, a verifier that rejects unsupported claims, and a cited report with actions that wait for human approval. Traced with OpenTelemetry, measured with an eval lab (MRR 0.892 → 0.983 with reranking). Runs for $0.

**[Try the live demo](https://atlas-kevinmatos.vercel.app)** · [code](https://github.com/asunavlr/atlas)

`LangGraph` `FastAPI` `PostgreSQL + pgvector` `sqlglot` `OpenTelemetry` `Prometheus` `Grafana` `Next.js`

## In production

| Product | What it is | My part |
| --- | --- | --- |
| [Avodah SAC](https://sac.avodahoptical.com.br) | Customer service hub for an eyewear distributor: WhatsApp inbox, tickets, knowledge base, dashboards, AI agent layer | Built and run with my business partner. Next.js, PostgreSQL + pgvector, self-hosted Ubuntu |
| [Dados Fazenda](https://dadosfazenda.com.br) | Rural-data SaaS (R$1M+ ARR): 122+ data layers per property, satellite NDVI, environmental alerts | Features across the API, billing and refunds, AI workflows. FastAPI, Next.js, Supabase RLS, LangGraph |
| [AgroPujante](https://agropujante.com.br) | Legal-intelligence platform for agribusiness, indexed in Google News | Tech lead, built from scratch: semantic search, subscriptions, 12 email flows. Next.js, FastAPI, Supabase |
| [EscolaPujante](https://escolapujante.com.br) | Online school with web app, admin and Expo mobile app | Subscriptions, role-based access, admin tools, AI-assisted content |
| [Prospect Comply](https://prospect-comply-production.up.railway.app/demo) | My own lead-generation and job-search copilot | Solo. Next.js 16, SQLite, scrapers for 5 job sources |

Plus 40+ websites delivered for clients through my studio, [Comply](https://comply.website).

## Open source engineering

| Repo | Highlights | Stack |
| --- | --- | --- |
| [atlas](https://github.com/asunavlr/atlas) | Multi-agent investigations: LangGraph agents, hybrid RAG + reranking, guarded SQL, verifier, OpenTelemetry tracing, eval gate in CI | Python, LangGraph, FastAPI, pgvector, Next.js |
| [wallet-service](https://github.com/asunavlr/wallet-service) | Idempotent financial transactions over HTTP and SQS, outbox/inbox, reconciliation, 284 tests incl. race and e2e | Go, PostgreSQL, SQS, Keycloak, Prometheus |
| [rag-platform](https://github.com/asunavlr/rag-platform) | Multi-tenant RAG: hybrid vector + lexical retrieval, RRF, reranking, cited answers, retrieval eval in CI | Python, FastAPI, pgvector |
| [gaia-agent](https://github.com/asunavlr/gaia-agent) | Agent for the GAIA benchmark using headless Claude Code as the tool loop; 70% (14/20) on the HF Agents Course leaderboard | Python, Claude Code |
| [agent-flow](https://github.com/asunavlr/agent-flow) | Workflow engine for AI agents: graph runs, allowlisted tools, human approval with pause/resume | Python, FastAPI, SQLAlchemy |
| [dev-pulse](https://github.com/asunavlr/dev-pulse) | Uptime and incident monitoring with Prometheus metrics, API + worker with Terraform for AWS ECS | Python, Terraform, AWS |
| [saas-starter](https://github.com/asunavlr/saas-starter) | Multi-tenant backend: orgs and roles, JWT, plan entitlements, audit log, Redis rate limiting | Go, PostgreSQL, Redis |

## Experience

- **Founder & Full Stack AI Engineer**, Comply · Jul 2026 to present (clients include Avodah Optical)
- **Full Stack Software Engineer**, Bluetech Window Films · Jul 2026 to Oct 2026 · AI recruitment automation, Flutter apps, Linux ops
- **Full Stack Engineer & Tech Lead**, Pujante · Apr 2026 to Jul 2026 · led sprints, code review and CI; built AgroPujante
- **Full Stack Engineer**, Agrios / MeuAT · Aug 2025 to May 2026 · Dados Fazenda
- **Programming Instructor & Developer**, CTRL+PLAY · 2024 to 2025

## Certifications

| Certificate | Issuer | Verify |
| --- | --- | --- |
| AI Agents Course, Certificate of Excellence | Hugging Face | [certificate](https://comply.website/kevin/certs/hf-agents-course.pdf) |
| The LLM Course: Fundamentals of LLMs | Hugging Face | [certificate](https://comply.website/kevin/certs/hf-llm-fundamentals.jpg) |
| Claude with the Anthropic API | Anthropic | [verify](https://verify.skilljar.com/c/irbx7bmt2xxc) |
| Introduction to Model Context Protocol | Anthropic | [verify](https://verify.skilljar.com/c/7j26ddeo3dxu) |
| Claude Code in Action | Anthropic | [verify](https://verify.skilljar.com/c/6ns49ycpxey5) |
| AI Fluency: Framework & Foundations (with University College Cork) | Anthropic | [verify](https://verify.skilljar.com/c/7ostw3biyn2t) |
| Intermediate Machine Learning | Kaggle | [verify](https://www.kaggle.com/learn/certification/kevinvlr/intermediate-machine-learning) |
| English C2 Proficient (EF SET 80/100) | EF Education First | [verify](https://cert.efset.org/en/tiiCCp) |

## Stack

**Languages:** TypeScript, Python, Go, Java, C++, Dart
**Backend:** FastAPI, Node.js, NestJS, PostgreSQL, Supabase
**Messaging:** Kafka, RabbitMQ, AWS SQS, Redis, outbox/inbox
**Frontend & mobile:** React, Next.js, Tailwind, Flutter, Expo
**AI:** OpenAI, Claude, LangGraph, Agno, RAG, pgvector, Pinecone, MCP
**Infra:** Docker, AWS, Terraform, GitHub Actions, Linux, Vercel, Railway
