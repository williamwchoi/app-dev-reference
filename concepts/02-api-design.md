# 2. API Design

## Why This Matters
APIs are the contracts between your systems. A well-designed API is intuitive, consistent, and hard to misuse.

---

## REST API Design

### Resource Naming
```
GET    /api/clients              # List all clients
GET    /api/clients/:id          # Get one client
POST   /api/clients              # Create a client
PUT    /api/clients/:id          # Full update
PATCH  /api/clients/:id          # Partial update
DELETE /api/clients/:id          # Delete a client
```

**Rules:**
- Use nouns, not verbs (`/clients` not `/getClients`)
- Plural resource names (`/clients` not `/client`)
- Nest for relationships: `/clients/:id/workflows`
- Max 2 levels of nesting — beyond that, use query params

### HTTP Status Codes (Use Correctly)
| Code | Meaning | When |
|------|---------|------|
| 200 | OK | Successful GET, PUT, PATCH |
| 201 | Created | Successful POST |
| 204 | No Content | Successful DELETE |
| 400 | Bad Request | Validation failed |
| 401 | Unauthorized | Not authenticated |
| 403 | Forbidden | Authenticated but not allowed |
| 404 | Not Found | Resource doesn't exist |
| 409 | Conflict | Duplicate or state conflict |
| 422 | Unprocessable | Valid JSON but bad data |
| 429 | Too Many Requests | Rate limited |
| 500 | Server Error | Something broke |

### Request/Response Patterns

**Consistent response envelope:**
```json
{
  "data": { ... },
  "meta": {
    "page": 1,
    "per_page": 20,
    "total": 150
  }
}
```

**Error response:**
```json
{
  "error": {
    "code": "VALIDATION_ERROR",
    "message": "Email is required",
    "details": [
      { "field": "email", "issue": "required" }
    ]
  }
}
```

### Pagination
```
GET /api/clients?page=2&per_page=20        # Offset pagination
GET /api/clients?cursor=abc123&limit=20     # Cursor pagination (preferred for large datasets)
```

### Filtering & Sorting
```
GET /api/clients?status=active&sort=-created_at   # Minus = descending
GET /api/workflows?client_id=123&type=automation
```

---

## API Versioning

**URL versioning (simplest):**
```
/api/v1/clients
/api/v2/clients
```

**When to version:** Only when making breaking changes. Don't over-version.

---

## Webhook Design

For n8n and external integrations:

```json
{
  "event": "workflow.completed",
  "timestamp": "2026-04-08T12:00:00Z",
  "data": {
    "workflow_id": "wf_123",
    "status": "success",
    "result": { ... }
  }
}
```

**Webhook best practices:**
- Include event type in the payload
- Use HMAC signatures for verification
- Implement retry with exponential backoff
- Return 200 quickly, process async
- Log all incoming webhooks for debugging

---

## FastAPI Specifics

```python
from fastapi import FastAPI, HTTPException, Depends
from pydantic import BaseModel

class ClientCreate(BaseModel):
    name: str
    email: str

class ClientResponse(BaseModel):
    id: int
    name: str
    email: str

@app.post("/api/clients", response_model=ClientResponse, status_code=201)
async def create_client(client: ClientCreate):
    # Pydantic validates input automatically
    # Return the created resource
    ...
```

**FastAPI advantages we use:**
- Auto-generated OpenAPI docs at `/docs`
- Pydantic validation on request/response
- Dependency injection for auth, DB sessions
- Async support out of the box

---

## Next.js API Routes

```typescript
// app/api/clients/route.ts
import { NextResponse } from 'next/server'

export async function GET(request: Request) {
  const { searchParams } = new URL(request.url)
  const page = parseInt(searchParams.get('page') ?? '1')
  // ...
  return NextResponse.json({ data: clients, meta: { page, total } })
}

export async function POST(request: Request) {
  const body = await request.json()
  // validate with zod
  // ...
  return NextResponse.json({ data: newClient }, { status: 201 })
}
```

---

## Anti-Patterns
- **Inconsistent naming** — Pick a convention and stick with it
- **Exposing internal IDs** — Use UUIDs or slugs for public APIs
- **Over-fetching** — Don't return the entire object when a summary will do
- **No pagination** — Every list endpoint must paginate
- **Swallowing errors** — Always return meaningful error messages
