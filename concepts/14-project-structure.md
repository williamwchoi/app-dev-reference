# 14. Project Structure & Conventions

## Why This Matters
Consistent structure means anyone (including future you) can navigate the codebase instantly. Convention eliminates decision fatigue.

---

## Next.js Full-Stack (Our Default)

```
my-app/
├── .github/
│   └── workflows/
│       └── ci.yml              # CI/CD pipeline
├── public/
│   ├── favicon.ico
│   └── images/
├── src/
│   ├── app/                    # Next.js App Router
│   │   ├── layout.tsx          # Root layout
│   │   ├── page.tsx            # Home page
│   │   ├── globals.css         # Global styles
│   │   ├── (auth)/             # Route group: auth pages
│   │   │   ├── login/page.tsx
│   │   │   └── signup/page.tsx
│   │   ├── dashboard/          # Protected pages
│   │   │   ├── layout.tsx      # Dashboard layout (sidebar, nav)
│   │   │   ├── page.tsx        # Dashboard home
│   │   │   ├── clients/
│   │   │   │   ├── page.tsx
│   │   │   │   └── [id]/page.tsx
│   │   │   └── workflows/
│   │   │       ├── page.tsx
│   │   │       └── [id]/page.tsx
│   │   └── api/                # API routes
│   │       ├── clients/route.ts
│   │       ├── workflows/route.ts
│   │       └── webhooks/
│   │           └── stripe/route.ts
│   ├── components/
│   │   ├── ui/                 # shadcn/ui base components
│   │   │   ├── button.tsx
│   │   │   ├── input.tsx
│   │   │   └── card.tsx
│   │   ├── composed/           # Reusable composed components
│   │   │   ├── data-table.tsx
│   │   │   ├── search-bar.tsx
│   │   │   └── stat-card.tsx
│   │   ├── features/           # Feature-specific components
│   │   │   ├── clients/
│   │   │   │   ├── client-list.tsx
│   │   │   │   └── client-form.tsx
│   │   │   └── workflows/
│   │   │       ├── workflow-list.tsx
│   │   │       └── workflow-builder.tsx
│   │   └── layouts/
│   │       ├── dashboard-layout.tsx
│   │       └── auth-layout.tsx
│   ├── hooks/                  # Custom React hooks
│   │   ├── use-clients.ts
│   │   ├── use-workflows.ts
│   │   └── use-auth.ts
│   ├── lib/                    # Utilities and config
│   │   ├── api.ts              # API client
│   │   ├── auth.ts             # Auth helpers
│   │   ├── db.ts               # Database client
│   │   ├── utils.ts            # General utilities
│   │   └── validations.ts      # Zod schemas
│   ├── services/               # Business logic (server-side)
│   │   ├── client-service.ts
│   │   └── workflow-service.ts
│   └── types/                  # TypeScript types
│       ├── client.ts
│       └── workflow.ts
├── prisma/
│   ├── schema.prisma           # Database schema
│   └── migrations/
├── tests/
│   ├── integration/
│   └── e2e/
├── .env.example                # Template (committed)
├── .env.local                  # Local secrets (git-ignored)
├── .gitignore
├── docker-compose.yml
├── Dockerfile
├── next.config.ts
├── package.json
├── tailwind.config.ts
├── tsconfig.json
└── README.md
```

---

## FastAPI Backend

```
my-api/
├── app/
│   ├── __init__.py
│   ├── main.py                 # FastAPI app, middleware, startup
│   ├── config.py               # Settings (Pydantic)
│   ├── dependencies.py         # Shared dependencies (auth, db)
│   ├── routers/                # API endpoints
│   │   ├── __init__.py
│   │   ├── clients.py
│   │   ├── workflows.py
│   │   └── webhooks.py
│   ├── services/               # Business logic
│   │   ├── __init__.py
│   │   ├── client_service.py
│   │   └── workflow_service.py
│   ├── repositories/           # Data access
│   │   ├── __init__.py
│   │   ├── client_repo.py
│   │   └── workflow_repo.py
│   ├── models/                 # SQLAlchemy models
│   │   ├── __init__.py
│   │   ├── client.py
│   │   └── workflow.py
│   ├── schemas/                # Pydantic schemas (request/response)
│   │   ├── __init__.py
│   │   ├── client.py
│   │   └── workflow.py
│   ├── middleware/
│   │   ├── auth.py
│   │   ├── logging.py
│   │   └── tenant.py
│   └── utils/
│       ├── security.py
│       └── helpers.py
├── migrations/                 # Alembic
│   ├── versions/
│   └── env.py
├── tests/
│   ├── conftest.py
│   ├── test_clients.py
│   └── test_workflows.py
├── .env.example
├── docker-compose.yml
├── Dockerfile
├── pyproject.toml              # or requirements.txt
└── README.md
```

---

## Naming Conventions

### Files
| Type | Convention | Example |
|------|-----------|---------|
| Components | PascalCase | `ClientForm.tsx` or `client-form.tsx` |
| Hooks | camelCase with `use-` prefix | `use-clients.ts` |
| Utilities | kebab-case | `format-date.ts` |
| Types | kebab-case | `client.ts` |
| Python modules | snake_case | `client_service.py` |
| API routes | kebab-case folders | `api/clients/route.ts` |

### Code
| Language | Variables | Functions | Classes | Constants |
|----------|-----------|-----------|---------|-----------|
| TypeScript | camelCase | camelCase | PascalCase | UPPER_SNAKE |
| Python | snake_case | snake_case | PascalCase | UPPER_SNAKE |

### Database
- Tables: `snake_case`, plural (`workflow_executions`)
- Columns: `snake_case`, singular (`client_id`)
- Indexes: `idx_{table}_{columns}` (`idx_workflows_client_id`)

---

## Essential Config Files

### .gitignore
```
# Dependencies
node_modules/
__pycache__/
*.pyc
.venv/

# Environment
.env
.env.local
.env.*.local

# Build
.next/
dist/
build/

# IDE
.vscode/settings.json
.idea/

# OS
.DS_Store
Thumbs.db

# Secrets
*.pem
*.key
credentials.json
```

### .env.example
```bash
# Database
DATABASE_URL=postgresql://user:password@localhost:5432/myapp

# Auth
JWT_SECRET=change-me-in-production
NEXTAUTH_SECRET=change-me-in-production

# External Services
N8N_API_URL=http://localhost:5678
N8N_API_KEY=your-n8n-api-key

# AI
ANTHROPIC_API_KEY=your-api-key
```

---

## Monorepo Structure (When Needed)

```
my-platform/
├── apps/
│   ├── web/                # Next.js frontend
│   ├── api/                # FastAPI backend
│   └── worker/             # Background job processor
├── packages/
│   ├── shared/             # Shared types, utils
│   ├── ui/                 # Shared UI components
│   └── config/             # Shared config (ESLint, TS)
├── docker-compose.yml
├── turbo.json              # Turborepo config
└── package.json
```

Use a monorepo when: You have 2+ apps that share code. Don't use it for a single app.

---

## Anti-Patterns
- **Everything in one folder** — Flat structures don't scale
- **Circular imports** — If A imports B and B imports A, restructure
- **Business logic in components** — Components render; services compute
- **Inconsistent naming** — Pick conventions and enforce them (ESLint, Ruff)
- **No .env.example** — New devs shouldn't have to guess what env vars exist
