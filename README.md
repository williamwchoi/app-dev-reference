# App Development Reference Guide

A master reference for key concepts, models, and patterns applied when building apps. Designed as a living doc for William Choi and Claude Code to reference during development sessions.

**Stack context:** Next.js, Python/FastAPI, Docker, n8n, Claude Agent SDK, PostgreSQL

---

## Quick Index

| # | Concept | File | When to Apply |
|---|---------|------|---------------|
| 1 | [System Architecture Patterns](concepts/01-system-architecture.md) | `01` | Starting a new project or service |
| 2 | [API Design](concepts/02-api-design.md) | `02` | Building endpoints, integrations |
| 3 | [Database Design](concepts/03-database-design.md) | `03` | Schema creation, data modeling |
| 4 | [Authentication & Authorization](concepts/04-auth.md) | `04` | User systems, access control |
| 5 | [Frontend Architecture](concepts/05-frontend-architecture.md) | `05` | React/Next.js UI development |
| 6 | [Backend Architecture](concepts/06-backend-architecture.md) | `06` | API servers, service layers |
| 7 | [AI/LLM Integration Patterns](concepts/07-ai-integration.md) | `07` | Claude API, agents, tool use |
| 8 | [DevOps & Deployment](concepts/08-devops.md) | `08` | CI/CD, Docker, environments |
| 9 | [Security Fundamentals](concepts/09-security.md) | `09` | Every app, every feature |
| 10 | [Testing Strategy](concepts/10-testing.md) | `10` | Before shipping anything |
| 11 | [Performance & Optimization](concepts/11-performance.md) | `11` | Scaling, speed issues |
| 12 | [Error Handling & Observability](concepts/12-error-handling.md) | `12` | Logging, monitoring, debugging |
| 13 | [Data Flow & Integration Patterns](concepts/13-data-flow.md) | `13` | ETL, queues, webhooks, n8n |
| 14 | [Project Structure & Conventions](concepts/14-project-structure.md) | `14` | Repo setup, folder organization |
| 15 | [Product Thinking & MVP](concepts/15-product-thinking.md) | `15` | Scoping features, shipping fast |

---

## How to Use This Guide

1. **Starting a new app** — Read sections 1, 14, 15 first (architecture, structure, MVP scoping)
2. **Building a feature** — Reference the relevant concept (API, DB, frontend, etc.)
3. **Before shipping** — Review sections 9, 10, 12 (security, testing, observability)
4. **Debugging/scaling** — Sections 11, 12 (performance, error handling)
5. **AI features** — Section 7 for agent patterns and LLM integration

## Principles We Build By

- **Ship fast, iterate faster** — MVP first, polish later
- **Convention over configuration** — Follow established patterns unless there's a strong reason not to
- **Boring technology wins** — Pick proven tools; save innovation budget for the product itself
- **Security is not optional** — Validate at boundaries, encrypt secrets, never trust user input
- **Observability from day one** — If you can't see it, you can't fix it
