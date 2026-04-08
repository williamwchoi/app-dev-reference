# 4. Authentication & Authorization

## Why This Matters
Auth is the gatekeeper. Get it wrong and everything else is exposed. Get it right once and reuse the pattern.

---

## Authentication vs Authorization

- **Authentication (AuthN):** "Who are you?" — Verifying identity
- **Authorization (AuthZ):** "What can you do?" — Checking permissions

---

## Authentication Patterns

### JWT (JSON Web Tokens) — Our Default
```
Client → Login with credentials → Server validates → Returns JWT
Client → Sends JWT in Authorization header → Server verifies → Grants access
```

**Structure:**
```
Header.Payload.Signature

Payload: {
  "sub": "user_123",
  "email": "william@pathlight.ai",
  "role": "admin",
  "client_id": "client_456",
  "exp": 1712534400,
  "iat": 1712448000
}
```

**JWT Rules:**
- Short expiry (15-30 min for access tokens)
- Use refresh tokens (7-30 days) to get new access tokens
- Store access token in memory, refresh token in httpOnly cookie
- Never store JWTs in localStorage (XSS vulnerable)
- Include only what you need in the payload (keep it small)

### Session-Based Auth
- Server stores session state
- Client gets a session cookie
- Better for server-rendered apps
- Simpler but harder to scale horizontally

### OAuth 2.0 / OpenID Connect
For "Login with Google/GitHub" or third-party API access:

```
User → Redirect to provider → User authorizes → Provider redirects back with code
Server → Exchange code for tokens → Get user info → Create/match local account
```

**OAuth flows we use:**
- **Authorization Code + PKCE** — Web apps (most secure for SPAs)
- **Client Credentials** — Server-to-server (n8n → our API)

### API Keys
For service-to-service or developer APIs:
- Generate per-client, not per-user
- Hash before storing (like passwords)
- Prefix for identification: `pk_live_abc123`
- Support rotation without downtime

---

## Authorization Models

### Role-Based Access Control (RBAC)
```
Roles: admin, manager, member, viewer
Permissions: create_workflow, view_workflow, delete_workflow, manage_users

admin    → all permissions
manager  → create, view, edit workflows + view users
member   → create, view, edit own workflows
viewer   → view only
```

**Implementation:**
```python
# FastAPI dependency
async def require_role(roles: list[str]):
    async def checker(current_user: User = Depends(get_current_user)):
        if current_user.role not in roles:
            raise HTTPException(403, "Insufficient permissions")
        return current_user
    return checker

@app.delete("/api/workflows/{id}", dependencies=[Depends(require_role(["admin", "manager"]))])
async def delete_workflow(id: str):
    ...
```

```typescript
// Next.js middleware
export function withAuth(handler, allowedRoles: string[]) {
  return async (req, res) => {
    const user = await getUser(req)
    if (!user) return res.status(401).json({ error: 'Unauthorized' })
    if (!allowedRoles.includes(user.role)) return res.status(403).json({ error: 'Forbidden' })
    return handler(req, res, user)
  }
}
```

### Attribute-Based Access Control (ABAC)
More flexible than RBAC — decisions based on attributes:
- User attributes (role, department, client_id)
- Resource attributes (owner, status, sensitivity)
- Context (time, IP, device)

**Use when:** RBAC isn't granular enough (e.g., "managers can only edit workflows they created")

---

## Multi-Tenant Auth

Every request must be scoped to a tenant:

```python
# Middleware that sets tenant context
async def tenant_middleware(request: Request, call_next):
    user = await get_current_user(request)
    # Set tenant context for Row Level Security
    await db.execute(f"SET app.current_client_id = '{user.client_id}'")
    response = await call_next(request)
    return response
```

**Rules:**
- Never trust client-provided tenant IDs — derive from the auth token
- Every DB query should be tenant-scoped (RLS handles this)
- Test that tenant A cannot see tenant B's data

---

## Password Handling

- **Hash with bcrypt or argon2** (never MD5/SHA)
- Minimum 12 characters
- Check against breached password lists (HaveIBeenPwned API)
- Rate limit login attempts (5 per minute)
- Implement account lockout after N failures

---

## Token Storage Cheat Sheet

| Token Type | Storage | Why |
|------------|---------|-----|
| Access JWT | Memory (JS variable) | Short-lived, XSS can't persist |
| Refresh Token | httpOnly cookie | Not accessible to JS |
| API Key | Server-side only | Never expose to client |
| OAuth tokens | Encrypted in DB | Needed for ongoing API access |

---

## Auth Libraries We Use

| Stack | Library |
|-------|---------|
| Next.js | NextAuth.js / Auth.js |
| FastAPI | python-jose + passlib |
| General | Clerk, Supabase Auth (managed) |

---

## Anti-Patterns
- **Rolling your own crypto** — Use established libraries
- **JWT in localStorage** — XSS can steal it
- **No refresh token rotation** — Stolen refresh tokens live forever
- **Checking permissions in the frontend only** — Always enforce server-side
- **Shared API keys** — One key per client, with rotation
