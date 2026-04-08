# 11. Performance & Optimization

## Why This Matters
Speed is a feature. Users abandon slow apps. Performance optimization should be measured, not guessed.

---

## The Golden Rule

> **Measure first, optimize second.** Don't guess where the bottleneck is.

---

## Frontend Performance

### Core Web Vitals
| Metric | Target | What It Measures |
|--------|--------|-----------------|
| **LCP** (Largest Contentful Paint) | < 2.5s | How fast main content loads |
| **FID** (First Input Delay) | < 100ms | How fast it responds to interaction |
| **CLS** (Cumulative Layout Shift) | < 0.1 | Visual stability |

### Quick Wins
```typescript
// 1. Dynamic imports for heavy components
const HeavyChart = dynamic(() => import('@/components/Chart'), {
  loading: () => <Skeleton className="h-64" />,
  ssr: false,
})

// 2. Image optimization
import Image from 'next/image'
<Image src="/hero.png" width={800} height={400} priority />

// 3. Font optimization
import { Inter } from 'next/font/google'
const inter = Inter({ subsets: ['latin'] })

// 4. Prefetch critical routes
<Link href="/dashboard" prefetch={true}>Dashboard</Link>
```

### Bundle Size
```bash
# Analyze what's in your bundle
npx @next/bundle-analyzer

# Check import costs
npx import-cost  # VS Code extension also works
```

**Rules:**
- Lazy load anything below the fold
- Use tree-shakeable libraries
- Avoid importing entire libraries (`lodash` → `lodash/debounce`)
- Code split by route (Next.js does this automatically)

---

## Backend Performance

### Database Query Optimization
```sql
-- Find slow queries (PostgreSQL)
SELECT query, mean_exec_time, calls
FROM pg_stat_statements
ORDER BY mean_exec_time DESC
LIMIT 10;

-- Use EXPLAIN ANALYZE to understand query plans
EXPLAIN ANALYZE SELECT * FROM workflows
WHERE client_id = 'abc' AND status = 'active'
ORDER BY created_at DESC
LIMIT 20;
```

**Common fixes:**
- Add missing indexes (check `EXPLAIN` for Seq Scans)
- Use `SELECT` only needed columns (not `SELECT *`)
- Avoid N+1 queries (use JOINs or batch loading)
- Paginate everything

### N+1 Query Problem
```python
# BAD — N+1: 1 query for clients + N queries for workflows
clients = await db.query(Client).all()
for client in clients:
    client.workflows = await db.query(Workflow).filter_by(client_id=client.id).all()

# GOOD — Eager loading: 1-2 queries total
clients = await db.query(Client).options(selectinload(Client.workflows)).all()
```

### Connection Pooling
```python
# SQLAlchemy async pool
engine = create_async_engine(
    DATABASE_URL,
    pool_size=20,        # Max persistent connections
    max_overflow=10,     # Extra connections under load
    pool_timeout=30,     # Wait time for connection
    pool_recycle=1800,   # Recycle connections every 30 min
)
```

---

## Caching Strategy

### Cache Layers
```
Client → Browser Cache → CDN → Application Cache → Database
```

### Where to Cache What
| Data | Cache Layer | TTL |
|------|-------------|-----|
| Static assets (JS, CSS, images) | CDN + Browser | 1 year (with hash) |
| API responses (lists) | Application (Redis) | 30s-5min |
| User session data | Redis | 30 min |
| Computed/aggregated data | Redis | 5-60 min |
| Database query results | Application | 10s-5min |

### Redis Caching Pattern
```python
import redis.asyncio as redis

cache = redis.from_url(settings.redis_url)

async def get_client_workflows(client_id: str):
    # Check cache first
    cache_key = f"workflows:{client_id}"
    cached = await cache.get(cache_key)
    if cached:
        return json.loads(cached)

    # Cache miss — query DB
    workflows = await repo.get_by_client(client_id)
    await cache.setex(cache_key, 300, json.dumps(workflows))  # 5 min TTL
    return workflows

# Invalidate on write
async def create_workflow(data, client_id):
    workflow = await repo.create(data, client_id)
    await cache.delete(f"workflows:{client_id}")  # Bust cache
    return workflow
```

### HTTP Caching Headers
```python
@router.get("/api/clients/{id}")
async def get_client(id: str, response: Response):
    client = await service.get(id)
    response.headers["Cache-Control"] = "private, max-age=60"  # 1 min
    return client

@router.get("/api/config")
async def get_config(response: Response):
    response.headers["Cache-Control"] = "public, max-age=3600"  # 1 hour
    return config
```

---

## Async & Concurrency

### Python Async
```python
# Run independent tasks concurrently
import asyncio

async def get_dashboard_data(client_id: str):
    # These don't depend on each other — run in parallel
    workflows, executions, stats = await asyncio.gather(
        repo.get_workflows(client_id),
        repo.get_recent_executions(client_id),
        repo.get_stats(client_id),
    )
    return {"workflows": workflows, "executions": executions, "stats": stats}
```

### Streaming for Large Responses
```python
from fastapi.responses import StreamingResponse

@router.get("/api/exports/workflows")
async def export_workflows(client_id: str):
    async def generate():
        async for batch in repo.stream_workflows(client_id, batch_size=100):
            for workflow in batch:
                yield json.dumps(workflow) + "\n"

    return StreamingResponse(generate(), media_type="application/x-ndjson")
```

---

## Performance Checklist

### Before Launch
- [ ] Database indexes on all foreign keys and frequent WHERE columns
- [ ] No N+1 queries (check with query logging)
- [ ] API responses paginated
- [ ] Static assets on CDN
- [ ] Images optimized (WebP, proper sizing)
- [ ] Bundle size < 200KB initial JS
- [ ] Lighthouse score > 90

### Under Load
- [ ] Connection pooling configured
- [ ] Redis caching for hot data
- [ ] Background jobs for heavy processing
- [ ] Rate limiting to prevent abuse
- [ ] Horizontal scaling plan (stateless servers)

---

## Anti-Patterns
- **Premature optimization** — Profile first, optimize the actual bottleneck
- **Caching without invalidation** — Stale data is worse than slow data
- **SELECT * everywhere** — Only fetch columns you need
- **Sync in async** — Don't call blocking code in async handlers
- **No pagination** — Returning 10,000 records kills your API
