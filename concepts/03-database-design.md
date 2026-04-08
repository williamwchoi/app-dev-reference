# 3. Database Design

## Why This Matters
Your database is the source of truth. Poor schema design leads to slow queries, data inconsistency, and painful migrations.

---

## Data Modeling Process

### Step 1: Identify Entities
Map your domain objects. Example for a client automation platform:
- **Client** — Company using the platform
- **User** — Person within a client org
- **Workflow** — An automation workflow
- **Execution** — A single run of a workflow
- **Integration** — External service connection

### Step 2: Define Relationships
```
Client 1:N Users
Client 1:N Workflows
Workflow 1:N Executions
Client 1:N Integrations
```

### Step 3: Design the Schema
```sql
CREATE TABLE clients (
    id          UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    name        VARCHAR(255) NOT NULL,
    slug        VARCHAR(255) UNIQUE NOT NULL,
    plan        VARCHAR(50) DEFAULT 'starter',
    created_at  TIMESTAMPTZ DEFAULT NOW(),
    updated_at  TIMESTAMPTZ DEFAULT NOW()
);

CREATE TABLE workflows (
    id          UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    client_id   UUID NOT NULL REFERENCES clients(id) ON DELETE CASCADE,
    name        VARCHAR(255) NOT NULL,
    status      VARCHAR(50) DEFAULT 'draft',
    config      JSONB DEFAULT '{}',
    created_at  TIMESTAMPTZ DEFAULT NOW(),
    updated_at  TIMESTAMPTZ DEFAULT NOW()
);

CREATE INDEX idx_workflows_client_id ON workflows(client_id);
CREATE INDEX idx_workflows_status ON workflows(status);
```

---

## Schema Design Rules

### Always Include
- `id` — UUID primary key (not auto-increment for distributed systems)
- `created_at` — TIMESTAMPTZ, always
- `updated_at` — TIMESTAMPTZ, always
- Foreign keys with proper ON DELETE behavior

### Naming Conventions
- **Tables:** plural, snake_case (`workflow_executions`)
- **Columns:** singular, snake_case (`client_id`, `created_at`)
- **Indexes:** `idx_{table}_{column}` (`idx_workflows_client_id`)
- **Foreign keys:** `{referenced_table_singular}_id` (`client_id`)

### Use the Right Types
| Data | Type | Not This |
|------|------|----------|
| IDs | UUID | SERIAL (unless perf-critical) |
| Timestamps | TIMESTAMPTZ | TIMESTAMP (loses timezone) |
| Money | NUMERIC(12,2) | FLOAT (rounding errors) |
| Status/enum | VARCHAR + CHECK | INT codes (unreadable) |
| Flexible data | JSONB | TEXT with JSON strings |
| Boolean | BOOLEAN | INT 0/1 |

---

## Normalization (Practical Guide)

### 1NF — No repeating groups
Bad: `tags: "ai,automation,webhook"`
Good: Separate `tags` table with join table

### 2NF — No partial dependencies
Every non-key column depends on the whole primary key.

### 3NF — No transitive dependencies
If column A determines B and B determines C, move C to its own table.

**Pragmatic rule:** Normalize to 3NF by default. Denormalize intentionally for read performance (and document why).

---

## Indexing Strategy

### Index These
- Foreign keys (always)
- Columns used in WHERE clauses frequently
- Columns used in ORDER BY
- Columns used in JOIN conditions

### Don't Over-Index
- Each index slows down writes
- Indexes on low-cardinality columns (boolean, status with 3 values) are usually wasteful
- Composite indexes: order matters — put the most selective column first

```sql
-- Good: composite index for common query pattern
CREATE INDEX idx_executions_workflow_status 
ON executions(workflow_id, status);

-- This index serves:
-- WHERE workflow_id = ? AND status = ?  ✓
-- WHERE workflow_id = ?                  ✓
-- WHERE status = ?                       ✗ (need separate index)
```

---

## Migrations

### Rules
- Migrations are **forward-only** in production
- Every migration must be **reversible** (write up AND down)
- Never modify a deployed migration — create a new one
- Test migrations against a copy of production data

### Tools
- **Prisma** (Next.js): `npx prisma migrate dev`
- **Alembic** (FastAPI/Python): `alembic upgrade head`
- **Raw SQL**: Version-numbered files in `/migrations`

---

## JSONB — When to Use It

**Good uses:**
- Configuration/settings that vary per record
- Metadata that doesn't need to be queried often
- API response caching
- Flexible form data

**Bad uses:**
- Data you frequently filter/sort on (use proper columns)
- Relationships (use foreign keys)
- Data that has a consistent structure (just make columns)

```sql
-- Query JSONB efficiently
CREATE INDEX idx_workflows_config ON workflows USING GIN (config);
SELECT * FROM workflows WHERE config @> '{"trigger": "webhook"}';
```

---

## Multi-Tenancy Patterns

| Pattern | How | When |
|---------|-----|------|
| **Shared DB, shared schema** | `client_id` on every table + RLS | Simple, most apps |
| **Shared DB, separate schemas** | PostgreSQL schemas per tenant | Data isolation needed |
| **Separate databases** | One DB per tenant | Strict compliance/isolation |

**Our default:** Shared DB with `client_id` column and Row Level Security (RLS).

```sql
-- Row Level Security
ALTER TABLE workflows ENABLE ROW LEVEL SECURITY;
CREATE POLICY tenant_isolation ON workflows
    USING (client_id = current_setting('app.current_client_id')::UUID);
```

---

## Anti-Patterns
- **No foreign keys** — "We'll enforce it in the app" always breaks
- **Stringly-typed data** — Use enums/check constraints, not magic strings
- **Missing indexes on FKs** — Every foreign key needs an index
- **God table** — One table with 50+ columns; split it
- **No soft deletes consideration** — Decide up front: hard delete or `deleted_at`
