# SupportMind Architecture

## Overview

SupportMind follows a modular, service-oriented architecture designed to support scalable AI customer success employees across multiple communication channels.

The platform consists of five primary layers:

1. Presentation Layer
2. Application Layer
3. AI Intelligence Layer
4. Data & Memory Layer
5. Infrastructure Layer

---

## High-Level Architecture

```text
┌─────────────────────────────┐
│     Client Applications     │
│ Dashboard • Chat • Voice UI │
└─────────────┬───────────────┘
              │
              ▼
┌─────────────────────────────┐
│         API Gateway         │
│          NestJS API         │
└─────────────┬───────────────┘
              │
     ┌────────┼────────┐
     ▼        ▼        ▼
┌────────┐ ┌────────┐ ┌──────────┐
│Support │ │Training│ │Workflow  │
│Agents  │ │Center  │ │Engine    │
└────┬───┘ └────┬───┘ └────┬─────┘
     │          │          │
     └──────────┼──────────┘
                ▼
┌─────────────────────────────┐
│      AI Intelligence        │
│ Claude • OpenAI • Gemini    │
│ Ollama • Embeddings         │
└─────────────┬───────────────┘
              │
     ┌────────┼────────┐
     ▼        ▼        ▼
┌────────┐ ┌────────┐ ┌─────────┐
│Qdrant  │ │Mem0/Zep│ │Postgres │
│Vectors │ │Memory  │ │Metadata │
└────────┘ └────────┘ └─────────┘
```

---

## Monorepo Structure

```text
supportmind/
├── apps/
│   ├── dashboard/
│   └── api/
├── packages/
│   ├── crawler/
│   ├── knowledge-engine/
│   ├── memory/
│   ├── agents/
│   ├── providers/
│   └── shared/
├── docs/
├── examples/
└── infrastructure/
```

---

## Frontend Architecture

### Dashboard (Next.js)

Responsibilities:

* Company onboarding
* Knowledge management
* Agent training configuration
* Customer conversation review
* Analytics dashboards
* Workflow management

Technology:

* Next.js
* TypeScript
* Tailwind CSS
* shadcn/ui
* TanStack Query

---

## Backend Architecture

### API Layer (NestJS)

Responsibilities:

* Authentication
* Business logic orchestration
* Provider integrations
* Workflow execution
* Event processing

Modules:

* Auth Module
* Company Module
* Knowledge Module
* Agent Module
* Memory Module
* Workflow Module
* Voice Module
* Analytics Module

---

## Knowledge Engine

Responsibilities:

* Website crawling
* Document ingestion
* Content extraction
* Chunk generation
* Embedding generation
* Retrieval pipelines

Supported Sources:

* Websites
* PDFs
* DOCX
* FAQs
* Support documents

---

## Agent Layer

Agent Types:

### Support Agent

Handles:

* Customer inquiries
* Troubleshooting
* FAQ responses

### Sales Agent

Handles:

* Lead qualification
* Upselling opportunities
* Product recommendations

### Success Agent

Handles:

* Customer follow-ups
* Retention workflows
* Satisfaction checks

### Supervisor Agent

Handles:

* Quality monitoring
* Escalation management
* Policy enforcement

---

## Memory Architecture

### Long-Term Memory

Stores:

* Customer preferences
* Historical interactions
* Behavioral patterns

### Session Memory

Stores:

* Current conversation context
* Active tasks
* Temporary state

Technologies:

* Mem0
* Zep
* PostgreSQL

---

## Retrieval Architecture

Vector Database:

* Qdrant

Embedding Providers:

* OpenAI
* Anthropic
* Ollama

Retrieval Pipeline:

1. Query Expansion
2. Semantic Search
3. Context Re-ranking
4. Response Generation

---

## Voice Infrastructure

Supported Providers:

* Twilio
* Vapi
* Retell AI

Capabilities:

* Incoming support calls
* Outbound follow-ups
* Call summaries
* Human escalation

---

## Infrastructure

Databases:

* PostgreSQL
* Redis
* Qdrant

Queues:

* BullMQ

Containerization:

* Docker
* Docker Compose

Observability:

* OpenTelemetry
* Langfuse

---

## Security Principles

* Human approval workflows
* Audit logging
* Role-based access control
* Data encryption at rest
* Data encryption in transit
* Configurable retention policies

---

## Future Considerations

* Multi-tenant architecture
* Multi-region deployments
* Agent evaluation framework
* Plugin ecosystem
* Enterprise SSO support
* Kubernetes deployment support
