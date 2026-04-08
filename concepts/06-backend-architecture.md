# 6. Backend Architecture

## Why This Matters
The backend is where business logic lives. Clean architecture here means fewer bugs, easier testing, and faster feature development.

---

## Layered Architecture (Our Default)

```
Request → Router → Controller → Service → Repository → Database
                                   ↓
                              External APIs
```

### Layer Responsibilities

| Layer | Does | Doesn't |
|-------|------|---------|
| **Router/Controller** | Parse request, validate input, return response | Business logic, DB queries |
| **Service** | Business rules, orchestration, validation | HTTP concerns, raw SQL |
| **Repository** | Database queries, data mapping | Business rules |
| **Model** | Data structure, relationships | Logic beyond validation |

### FastAPI Implementation
```python
# routers/workflows.py — Controller layer
@router.post("/workflows", status_code=201)
async def create_workflow(
    data: WorkflowCreate,
    service: WorkflowService = Depends(get_workflow_service),
    user: User = Depends(get_current_user),
):
    workflow = await service.create(data, user)
    return WorkflowResponse.from_orm(workflow)

# services/workflow_service.py — Business logic
class WorkflowService:
    def __init__(self, repo: WorkflowRepository, n8n_client: N8NClient):
        self.repo = repo
        self.n8n = n8n_client

    async def create(self, data: WorkflowCreate, user: User) -> Workflow:
        # Business rules here
        if await self.repo.count_by_client(user.client_id) >= user.plan_limit:
            raise PlanLimitExceeded("Workflow limit reached")
        workflow = await self.repo.create(data, user.client_id)
        await self.n8n.create_workflow(workflow)
        return workflow

# repositories/workflow_repo.py — Data access
class WorkflowRepository:
    def __init__(self, db: AsyncSession):
        self.db = db

    async def create(self, data: WorkflowCreate, client_id: str) -> Workflow:
        workflow = Workflow(**data.dict(), client_id=client_id)
        self.db.add(workflow)
        await self.db.commit()
        return workflow
```

---

## Dependency Injection

### FastAPI (Built-In)
```python
# Dependencies compose naturally
async def get_db() -> AsyncGenerator[AsyncSession, None]:
    async with async_session() as session:
        yield session

async def get_workflow_repo(db: AsyncSession = Depends(get_db)):
    return WorkflowRepository(db)

async def get_workflow_service(
    repo: WorkflowRepository = Depends(get_workflow_repo),
    n8n: N8NClient = Depends(get_n8n_client),
):
    return WorkflowService(repo, n8n)
```

**Why DI matters:**
- Swap real DB for test DB without changing service code
- Mock external services in tests
- Clear dependency graph

---

## Middleware Pattern

```python
# Processing pipeline for every request
app.add_middleware(CORSMiddleware, allow_origins=["*"])
app.add_middleware(TenantMiddleware)      # Set tenant context
app.add_middleware(RateLimitMiddleware)    # Rate limiting
app.add_middleware(LoggingMiddleware)      # Request/response logging

# Order matters: executes top-to-bottom on request, bottom-to-top on response
```

Common middleware:
- **CORS** — Cross-origin requests
- **Auth** — Token validation
- **Tenant** — Multi-tenant context
- **Rate limiting** — Prevent abuse
- **Logging** — Request/response tracking
- **Error handling** — Consistent error responses

---

## Background Tasks & Workers

### For Quick Tasks (FastAPI Background)
```python
from fastapi import BackgroundTasks

@router.post("/workflows/{id}/execute")
async def execute_workflow(id: str, background_tasks: BackgroundTasks):
    background_tasks.add_task(run_workflow, id)
    return {"status": "queued"}
```

### For Heavy Tasks (Task Queue)
```
Producer → Redis/RabbitMQ → Worker → Result
```

**Options:**
- **Celery** — Python standard, battle-tested
- **n8n webhooks** — Trigger automation workflows
- **Bull/BullMQ** — Node.js queue (if using Next.js API routes)

---

## Configuration Management

```python
# config.py — Pydantic Settings
from pydantic_settings import BaseSettings

class Settings(BaseSettings):
    database_url: str
    redis_url: str = "redis://localhost:6379"
    jwt_secret: str
    n8n_api_url: str
    n8n_api_key: str
    environment: str = "development"
    debug: bool = False

    class Config:
        env_file = ".env"

settings = Settings()
```

**Rules:**
- All config from environment variables
- Pydantic validates on startup (fail fast)
- Different `.env` files per environment
- Never commit `.env` files

---

## Error Handling

### Custom Exception Hierarchy
```python
class AppError(Exception):
    def __init__(self, message: str, code: str, status: int = 400):
        self.message = message
        self.code = code
        self.status = status

class NotFoundError(AppError):
    def __init__(self, resource: str, id: str):
        super().__init__(f"{resource} {id} not found", "NOT_FOUND", 404)

class PlanLimitExceeded(AppError):
    def __init__(self, message: str):
        super().__init__(message, "PLAN_LIMIT_EXCEEDED", 403)

# Global handler
@app.exception_handler(AppError)
async def app_error_handler(request, exc: AppError):
    return JSONResponse(
        status_code=exc.status,
        content={"error": {"code": exc.code, "message": exc.message}}
    )
```

---

## Request Validation

### Pydantic Models (FastAPI)
```python
from pydantic import BaseModel, Field, validator

class WorkflowCreate(BaseModel):
    name: str = Field(..., min_length=1, max_length=255)
    trigger_type: Literal["webhook", "schedule", "manual"]
    schedule: str | None = None

    @validator("schedule")
    def schedule_required_for_schedule_trigger(cls, v, values):
        if values.get("trigger_type") == "schedule" and not v:
            raise ValueError("Schedule is required for schedule triggers")
        return v
```

### Zod (Next.js API Routes)
```typescript
import { z } from 'zod'

const WorkflowSchema = z.object({
  name: z.string().min(1).max(255),
  triggerType: z.enum(['webhook', 'schedule', 'manual']),
  schedule: z.string().optional(),
}).refine(
  (data) => data.triggerType !== 'schedule' || data.schedule,
  { message: 'Schedule required for schedule triggers', path: ['schedule'] }
)
```

---

## Anti-Patterns
- **Fat controllers** — Business logic belongs in services, not route handlers
- **Direct DB in routes** — Always go through a repository/service layer
- **Catching all exceptions** — Only catch what you can handle meaningfully
- **Hardcoded config** — Use environment variables for anything that varies
- **Synchronous heavy work** — Use background tasks for anything over 500ms
