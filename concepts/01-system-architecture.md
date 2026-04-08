# 1. System Architecture Patterns

## Why This Matters
Architecture decisions are the hardest to change later. Getting the big picture right early saves weeks of refactoring.

---

## Core Patterns

### Monolith (Start Here)
- **What:** Single deployable unit containing all features
- **When:** MVPs, early-stage products, teams of 1-5
- **Why:** Simpler deployment, easier debugging, faster iteration
- **Our default:** Next.js full-stack (API routes + frontend) or FastAPI monolith

```
my-app/
├── src/
│   ├── app/          # Next.js pages + API routes
│   ├── components/   # UI components
│   ├── lib/          # Shared logic
│   └── services/     # Business logic
├── prisma/           # DB schema
└── docker-compose.yml
```

### Modular Monolith
- **What:** Monolith with strict module boundaries (can split later)
- **When:** Growing app that might need microservices eventually
- **Key rule:** Modules communicate through defined interfaces, not direct DB access

### Microservices
- **What:** Independent services communicating over network
- **When:** Distinct scaling needs, separate teams, different tech stacks required
- **Warning:** Don't start here unless you have a clear reason. Distributed systems are 10x harder to debug.

### Event-Driven Architecture
- **What:** Services communicate through events/messages rather than direct calls
- **When:** Async workflows, decoupled systems, n8n automation pipelines
- **Components:** Event producers, message queues, event consumers
- **Our tools:** n8n webhooks, Redis pub/sub, PostgreSQL LISTEN/NOTIFY

---

## Decision Framework

```
Starting a new project?
├── Solo dev or small team? → Monolith
├── Need different languages/runtimes? → Microservices
├── Heavy async processing? → Event-driven + worker pattern
└── Unsure? → Monolith. You can always split later.
```

## Key Architectural Principles

### Separation of Concerns
- **Presentation layer** — UI rendering, user interaction
- **Business logic layer** — Rules, validation, workflows
- **Data access layer** — Database queries, external API calls

### Dependency Inversion
- High-level modules should not depend on low-level modules
- Both should depend on abstractions (interfaces)
- Makes swapping implementations easy (e.g., switching DBs, swapping LLM providers)

### Single Responsibility
- Each module/service/function does one thing well
- If you can't describe what it does in one sentence, it's doing too much

### Stateless Services
- Keep application servers stateless — store state in the database or cache
- Enables horizontal scaling (just add more instances)
- Sessions go in Redis or JWT tokens, not server memory

---

## Patterns for Our Stack

| Scenario | Recommended Pattern |
|----------|-------------------|
| Client portal (Pathlight AI) | Next.js full-stack monolith |
| Automation backend | FastAPI + n8n for orchestration |
| Data pipeline | Event-driven with n8n workflows |
| AI agent service | FastAPI + Claude Agent SDK |
| Multi-tenant SaaS | Modular monolith with tenant isolation |

---

## Anti-Patterns to Avoid
- **Premature microservices** — Don't split until you feel the pain
- **Shared databases between services** — Each service owns its data
- **Distributed monolith** — Microservices that all deploy together defeat the purpose
- **Big ball of mud** — No architecture at all; everything depends on everything
