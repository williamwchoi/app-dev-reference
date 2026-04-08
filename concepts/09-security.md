# 9. Security Fundamentals

## Why This Matters
Security breaches destroy trust instantly. Building secure by default is cheaper than fixing vulnerabilities after launch.

---

## OWASP Top 10 (Condensed)

### 1. Injection (SQL, NoSQL, Command)
```python
# BAD — SQL injection
query = f"SELECT * FROM users WHERE email = '{email}'"

# GOOD — Parameterized queries
query = "SELECT * FROM users WHERE email = $1"
await db.execute(query, [email])

# GOOD — ORM (SQLAlchemy, Prisma)
user = await db.query(User).filter(User.email == email).first()
```

### 2. Broken Authentication
- Enforce strong passwords (12+ chars)
- Rate limit login attempts
- Use MFA for admin accounts
- Secure session/token management (see Section 4)

### 3. Cross-Site Scripting (XSS)
```typescript
// BAD — renders raw HTML
<div dangerouslySetInnerHTML={{ __html: userInput }} />

// GOOD — React auto-escapes by default
<div>{userInput}</div>

// If you MUST render HTML, sanitize first
import DOMPurify from 'dompurify'
<div dangerouslySetInnerHTML={{ __html: DOMPurify.sanitize(userInput) }} />
```

### 4. Insecure Direct Object References (IDOR)
```python
# BAD — user can access any workflow by guessing ID
@router.get("/workflows/{id}")
async def get_workflow(id: str):
    return await repo.get(id)

# GOOD — scope to authenticated user's tenant
@router.get("/workflows/{id}")
async def get_workflow(id: str, user: User = Depends(get_current_user)):
    workflow = await repo.get(id)
    if workflow.client_id != user.client_id:
        raise HTTPException(404)  # 404, not 403 (don't reveal existence)
    return workflow
```

### 5. Security Misconfiguration
- Remove default credentials
- Disable debug mode in production
- Set proper CORS origins (not `*` in prod)
- Keep dependencies updated
- Use security headers

### 6. Sensitive Data Exposure
- Encrypt data in transit (HTTPS everywhere)
- Encrypt sensitive data at rest
- Don't log sensitive data (passwords, tokens, PII)
- Don't return sensitive fields in API responses

---

## Security Headers

```typescript
// next.config.js
const securityHeaders = [
  { key: 'X-Frame-Options', value: 'DENY' },
  { key: 'X-Content-Type-Options', value: 'nosniff' },
  { key: 'Referrer-Policy', value: 'strict-origin-when-cross-origin' },
  { key: 'X-XSS-Protection', value: '1; mode=block' },
  { key: 'Strict-Transport-Security', value: 'max-age=63072000; includeSubDomains' },
  { key: 'Content-Security-Policy', value: "default-src 'self'; script-src 'self' 'unsafe-inline'" },
]
```

---

## Input Validation Rules

### Validate at System Boundaries
```
User Input → API Endpoint → [VALIDATE HERE] → Business Logic → Database
External API → Webhook Handler → [VALIDATE HERE] → Business Logic → Database
```

### Validation Checklist
- [ ] Type checking (string, number, boolean)
- [ ] Length limits (max length on all string fields)
- [ ] Format validation (email, URL, date patterns)
- [ ] Range validation (min/max for numbers)
- [ ] Allowlist for enums (don't accept arbitrary strings)
- [ ] File upload: type, size, and content validation

---

## Secrets Management

### The Rules
1. **Never commit secrets** — Use `.gitignore` for `.env` files
2. **Rotate regularly** — API keys, tokens, passwords
3. **Least privilege** — Each service gets only the secrets it needs
4. **Audit access** — Know who/what can access each secret

### .gitignore (Always Include)
```
.env
.env.local
.env.*.local
*.pem
*.key
credentials.json
service-account.json
```

### Pre-commit Check
```bash
# .pre-commit-config.yaml
repos:
  - repo: https://github.com/Yelp/detect-secrets
    hooks:
      - id: detect-secrets
```

---

## CORS Configuration

```python
# FastAPI
from fastapi.middleware.cors import CORSMiddleware

app.add_middleware(
    CORSMiddleware,
    allow_origins=[
        "https://app.pathlight.ai",       # Production
        "http://localhost:3000",            # Local dev
    ],
    allow_credentials=True,
    allow_methods=["GET", "POST", "PUT", "DELETE", "PATCH"],
    allow_headers=["Authorization", "Content-Type"],
)
```

**Rules:**
- Never use `allow_origins=["*"]` with credentials
- Be specific about allowed methods and headers
- Different configs for dev vs production

---

## Rate Limiting

```python
from slowapi import Limiter
from slowapi.util import get_remote_address

limiter = Limiter(key_func=get_remote_address)

@app.post("/api/auth/login")
@limiter.limit("5/minute")
async def login(request: Request):
    ...

@app.get("/api/clients")
@limiter.limit("100/minute")
async def list_clients(request: Request):
    ...
```

**Recommended limits:**
- Login: 5/minute
- API reads: 100/minute
- API writes: 30/minute
- File uploads: 10/minute
- AI endpoints: 20/minute (cost protection)

---

## Dependency Security

```bash
# Check for known vulnerabilities
npm audit                    # Node.js
pip-audit                    # Python
snyk test                    # Multi-language

# Auto-update with Dependabot
# .github/dependabot.yml
version: 2
updates:
  - package-ecosystem: "npm"
    directory: "/"
    schedule:
      interval: "weekly"
```

---

## Anti-Patterns
- **Security through obscurity** — Don't rely on hidden URLs or obfuscation
- **Client-side only validation** — Always validate server-side
- **Logging sensitive data** — Mask passwords, tokens, PII in logs
- **Trusting user input** — Validate and sanitize everything
- **Ignoring npm audit** — Fix or acknowledge every vulnerability
