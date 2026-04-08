# 8. DevOps & Deployment

## Why This Matters
Great code that can't be deployed reliably is useless. DevOps practices ensure your app ships consistently and recovers quickly.

---

## Docker (Our Default)

### Dockerfile Best Practices
```dockerfile
# Multi-stage build for smaller images
FROM node:20-alpine AS builder
WORKDIR /app
COPY package*.json ./
RUN npm ci                    # ci = exact versions from lock file
COPY . .
RUN npm run build

FROM node:20-alpine AS runner
WORKDIR /app
ENV NODE_ENV=production
COPY --from=builder /app/.next ./.next
COPY --from=builder /app/public ./public
COPY --from=builder /app/package*.json ./
RUN npm ci --production
EXPOSE 3000
CMD ["npm", "start"]
```

**Rules:**
- Use multi-stage builds (smaller final image)
- Copy package files first (cache dependencies layer)
- Use `.dockerignore` (exclude node_modules, .git, .env)
- Pin base image versions (`node:20-alpine`, not `node:latest`)
- Run as non-root user in production

### Docker Compose (Local Dev)
```yaml
# docker-compose.yml
services:
  app:
    build: .
    ports:
      - "3000:3000"
    environment:
      - DATABASE_URL=postgresql://user:pass@db:5432/myapp
      - REDIS_URL=redis://redis:6379
    depends_on:
      - db
      - redis
    volumes:
      - .:/app          # Hot reload in dev
      - /app/node_modules

  db:
    image: postgres:16-alpine
    environment:
      POSTGRES_DB: myapp
      POSTGRES_USER: user
      POSTGRES_PASSWORD: pass
    ports:
      - "5432:5432"
    volumes:
      - pgdata:/var/lib/postgresql/data

  redis:
    image: redis:7-alpine
    ports:
      - "6379:6379"

  n8n:
    image: n8nio/n8n
    ports:
      - "5678:5678"
    environment:
      - N8N_BASIC_AUTH_ACTIVE=true
    volumes:
      - n8n_data:/home/node/.n8n

volumes:
  pgdata:
  n8n_data:
```

---

## Environment Management

### Environment Hierarchy
```
.env.example        # Template (committed) — all vars with placeholder values
.env.local          # Local dev overrides (git-ignored)
.env.development    # Dev defaults (committed, no secrets)
.env.production     # Prod config (committed, no secrets — secrets in vault)
```

### Secret Management
- **Local:** `.env.local` (git-ignored)
- **CI/CD:** GitHub Secrets / environment variables
- **Production:** Cloud provider secrets manager (AWS SSM, Vercel env, etc.)
- **Never:** Hardcoded in code, committed to git, shared in Slack

---

## CI/CD Pipeline

### GitHub Actions (Our Default)
```yaml
# .github/workflows/ci.yml
name: CI
on:
  push:
    branches: [main]
  pull_request:
    branches: [main]

jobs:
  test:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-node@v4
        with:
          node-version: 20
          cache: 'npm'
      - run: npm ci
      - run: npm run lint
      - run: npm run type-check
      - run: npm test

  build:
    needs: test
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-node@v4
        with:
          node-version: 20
          cache: 'npm'
      - run: npm ci
      - run: npm run build

  deploy:
    needs: build
    if: github.ref == 'refs/heads/main'
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      # Deploy step varies by platform
```

### Pipeline Stages
```
Push → Lint → Type Check → Test → Build → Deploy (main only)
```

---

## Deployment Platforms

| Platform | Best For | Cost |
|----------|----------|------|
| **Vercel** | Next.js apps | Free tier, then per-use |
| **Railway** | Full-stack + DB + Redis | $5/mo + usage |
| **Fly.io** | Docker containers globally | $0 + usage |
| **AWS ECS/Fargate** | Production scale | Pay per resource |
| **DigitalOcean App Platform** | Simple Docker deploys | $5/mo+ |

### Our Typical Setup
- **Frontend:** Vercel (Next.js native, auto-preview deploys)
- **Backend API:** Railway or Fly.io (Docker, easy DB provisioning)
- **Database:** Managed PostgreSQL (Railway, Supabase, or RDS)
- **n8n:** Self-hosted on Railway/VPS with Docker

---

## Git Workflow

### Branch Strategy
```
main                    # Production — always deployable
├── develop             # Integration branch (optional)
├── feature/add-auth    # Feature branches
├── fix/login-bug       # Bug fixes
└── release/v1.2.0      # Release prep (optional)
```

### Commit Conventions
```
feat: add workflow execution history
fix: resolve auth token refresh loop
docs: update API documentation
refactor: extract workflow service layer
test: add integration tests for client API
chore: update dependencies
```

### PR Process
1. Create feature branch from `main`
2. Push and create PR
3. CI runs automatically
4. Review (or self-review for solo dev)
5. Squash merge to `main`
6. Auto-deploy triggers

---

## Monitoring & Health Checks

### Health Endpoint
```python
@app.get("/health")
async def health():
    return {
        "status": "healthy",
        "version": settings.app_version,
        "db": await check_db(),
        "redis": await check_redis(),
    }
```

### What to Monitor
- **Uptime** — Is the service responding?
- **Response time** — P50, P95, P99 latency
- **Error rate** — 5xx responses over time
- **Resource usage** — CPU, memory, disk
- **Business metrics** — Workflow executions, active clients

---

## Anti-Patterns
- **"Works on my machine"** — Docker ensures consistency
- **Manual deployments** — Automate everything through CI/CD
- **Secrets in code** — Use environment variables and secrets managers
- **No health checks** — Every service needs a `/health` endpoint
- **Deploying on Friday** — Ship when you can watch it
