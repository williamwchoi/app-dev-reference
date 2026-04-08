# 12. Error Handling & Observability

## Why This Matters
You can't fix what you can't see. Good error handling prevents crashes. Good observability tells you what's happening in production.

---

## Error Handling Philosophy

1. **Fail fast** — Catch errors at the boundary, not deep in the stack
2. **Fail loudly** — Log errors with context, don't swallow them
3. **Fail gracefully** — Show users a helpful message, not a stack trace
4. **Fail once** — Fix the root cause, not the symptom

---

## Error Handling Patterns

### Backend (Python/FastAPI)

```python
# Structured error hierarchy
class AppError(Exception):
    def __init__(self, message: str, code: str, status: int = 400, context: dict = None):
        self.message = message
        self.code = code
        self.status = status
        self.context = context or {}

class ValidationError(AppError):
    def __init__(self, message: str, field: str = None):
        super().__init__(message, "VALIDATION_ERROR", 400, {"field": field})

class NotFoundError(AppError):
    def __init__(self, resource: str, id: str):
        super().__init__(f"{resource} not found", "NOT_FOUND", 404, {"resource": resource, "id": id})

class ExternalServiceError(AppError):
    def __init__(self, service: str, message: str):
        super().__init__(f"{service} error: {message}", "EXTERNAL_ERROR", 502, {"service": service})

# Global exception handler
@app.exception_handler(AppError)
async def handle_app_error(request: Request, exc: AppError):
    logger.error(f"{exc.code}: {exc.message}", extra={"context": exc.context, "path": request.url.path})
    return JSONResponse(
        status_code=exc.status,
        content={"error": {"code": exc.code, "message": exc.message}}
    )

@app.exception_handler(Exception)
async def handle_unexpected_error(request: Request, exc: Exception):
    logger.exception("Unexpected error", extra={"path": request.url.path})
    return JSONResponse(
        status_code=500,
        content={"error": {"code": "INTERNAL_ERROR", "message": "An unexpected error occurred"}}
    )
```

### Frontend (React/Next.js)

```typescript
// Error boundary for component errors
'use client'
export default function ErrorBoundary({ error, reset }: { error: Error; reset: () => void }) {
  useEffect(() => { reportError(error) }, [error])
  return (
    <div className="p-8 text-center">
      <h2>Something went wrong</h2>
      <p className="text-muted-foreground">{error.message}</p>
      <Button onClick={reset}>Try Again</Button>
    </div>
  )
}

// API error handling
async function apiCall<T>(url: string, options?: RequestInit): Promise<T> {
  const response = await fetch(url, options)
  if (!response.ok) {
    const error = await response.json().catch(() => ({}))
    throw new ApiError(
      error.error?.message || 'Request failed',
      error.error?.code || 'UNKNOWN',
      response.status
    )
  }
  return response.json()
}
```

---

## Logging

### Structured Logging
```python
import structlog

logger = structlog.get_logger()

# Always use structured logs — not string interpolation
logger.info("workflow_created",
    workflow_id=workflow.id,
    client_id=user.client_id,
    trigger_type=data.trigger_type,
)

logger.error("workflow_execution_failed",
    workflow_id=workflow.id,
    error=str(exc),
    duration_ms=elapsed,
)
```

### Log Levels
| Level | When | Example |
|-------|------|---------|
| **DEBUG** | Detailed diagnostic info | "Query returned 42 rows in 12ms" |
| **INFO** | Normal operations | "Workflow created", "User logged in" |
| **WARNING** | Unexpected but handled | "Rate limit approaching", "Retry attempt 2/3" |
| **ERROR** | Something broke | "DB connection failed", "External API 500" |
| **CRITICAL** | System is down | "Cannot connect to database", "Out of memory" |

### What to Log
```
✓ Request ID (for tracing)
✓ User/client ID (for context)
✓ Operation name (what happened)
✓ Duration (how long it took)
✓ Status (success/failure)
✓ Error details (for failures)

✗ Passwords or tokens
✗ Full request/response bodies (unless debug)
✗ PII without masking
```

---

## Request Tracing

```python
import uuid
from starlette.middleware.base import BaseHTTPMiddleware

class RequestIdMiddleware(BaseHTTPMiddleware):
    async def dispatch(self, request, call_next):
        request_id = request.headers.get("X-Request-ID", str(uuid.uuid4()))
        # Bind to all logs in this request
        structlog.contextvars.bind_contextvars(request_id=request_id)
        response = await call_next(request)
        response.headers["X-Request-ID"] = request_id
        return response
```

This lets you trace a single request across all log entries.

---

## Health Checks & Liveness

```python
@app.get("/health")
async def health_check():
    checks = {}
    try:
        await db.execute("SELECT 1")
        checks["database"] = "healthy"
    except Exception:
        checks["database"] = "unhealthy"

    try:
        await redis.ping()
        checks["cache"] = "healthy"
    except Exception:
        checks["cache"] = "unhealthy"

    all_healthy = all(v == "healthy" for v in checks.values())
    return JSONResponse(
        status_code=200 if all_healthy else 503,
        content={"status": "healthy" if all_healthy else "degraded", "checks": checks}
    )
```

---

## Alerting Rules

| Condition | Severity | Action |
|-----------|----------|--------|
| Error rate > 5% for 5 min | High | Page on-call |
| P95 latency > 2s for 10 min | Medium | Slack alert |
| Health check failing | Critical | Auto-restart + page |
| Disk usage > 80% | Medium | Slack alert |
| Zero traffic for 15 min | Low | Investigate |

---

## Tools We Use

| Purpose | Tool |
|---------|------|
| Logging | structlog (Python), pino (Node.js) |
| Error tracking | Sentry |
| Uptime monitoring | Better Uptime, Uptime Robot |
| Metrics | Prometheus + Grafana |
| Log aggregation | Datadog, Logtail, or Loki |

---

## Anti-Patterns
- **Catching and ignoring** — `except: pass` is a crime
- **Generic error messages** — "Something went wrong" helps nobody
- **No request IDs** — Can't trace issues without them
- **Logging too much** — Log noise drowns out signals
- **No alerts** — Logs without alerts means no one sees them
