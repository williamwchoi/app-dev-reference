# 10. Testing Strategy

## Why This Matters
Tests catch bugs before users do. The right testing strategy gives confidence to ship fast without breaking things.

---

## The Testing Pyramid

```
        /  E2E  \          Few, slow, expensive
       /----------\
      / Integration \      Some, moderate speed
     /----------------\
    /    Unit Tests     \  Many, fast, cheap
   /____________________\
```

### Practical Ratios
- **Unit:** 70% — Fast, isolated, test logic
- **Integration:** 20% — Test component interactions
- **E2E:** 10% — Critical user flows only

---

## Unit Testing

### What to Unit Test
- Business logic (services, utilities)
- Data transformations
- Validation rules
- Edge cases and error handling

### What NOT to Unit Test
- Framework code (Next.js routing, FastAPI DI)
- Simple getters/setters
- Database queries (that's integration)
- Third-party library behavior

### Python (pytest)
```python
# tests/test_workflow_service.py
import pytest
from unittest.mock import AsyncMock
from services.workflow_service import WorkflowService

@pytest.fixture
def service():
    repo = AsyncMock()
    n8n = AsyncMock()
    return WorkflowService(repo=repo, n8n=n8n)

async def test_create_workflow_enforces_plan_limit(service):
    service.repo.count_by_client.return_value = 10  # At limit
    user = User(client_id="c1", plan_limit=10)

    with pytest.raises(PlanLimitExceeded):
        await service.create(WorkflowCreate(name="test"), user)

async def test_create_workflow_success(service):
    service.repo.count_by_client.return_value = 0
    service.repo.create.return_value = Workflow(id="w1", name="test")

    result = await service.create(WorkflowCreate(name="test"), user)
    assert result.name == "test"
    service.n8n.create_workflow.assert_called_once()
```

### TypeScript (Vitest)
```typescript
// __tests__/utils/format.test.ts
import { describe, it, expect } from 'vitest'
import { formatCurrency, slugify } from '@/lib/utils'

describe('formatCurrency', () => {
  it('formats whole numbers', () => {
    expect(formatCurrency(1000)).toBe('$1,000.00')
  })
  it('handles zero', () => {
    expect(formatCurrency(0)).toBe('$0.00')
  })
})

describe('slugify', () => {
  it('converts to lowercase kebab', () => {
    expect(slugify('Hello World')).toBe('hello-world')
  })
  it('strips special characters', () => {
    expect(slugify('Test! @#$ Name')).toBe('test-name')
  })
})
```

---

## Integration Testing

### API Endpoints (FastAPI)
```python
# tests/test_api_clients.py
import pytest
from httpx import AsyncClient

@pytest.fixture
async def client(app, db):
    async with AsyncClient(app=app, base_url="http://test") as client:
        yield client

async def test_create_client(client, auth_headers):
    response = await client.post("/api/clients", json={
        "name": "Test Corp",
        "email": "test@corp.com"
    }, headers=auth_headers)
    assert response.status_code == 201
    assert response.json()["data"]["name"] == "Test Corp"

async def test_create_client_duplicate_email(client, auth_headers):
    # Create first
    await client.post("/api/clients", json={"name": "A", "email": "dup@test.com"}, headers=auth_headers)
    # Duplicate should fail
    response = await client.post("/api/clients", json={"name": "B", "email": "dup@test.com"}, headers=auth_headers)
    assert response.status_code == 409
```

### Database (Real DB, Not Mocks)
```python
@pytest.fixture
async def db():
    """Use a real test database, not mocks."""
    engine = create_async_engine(TEST_DATABASE_URL)
    async with engine.begin() as conn:
        await conn.run_sync(Base.metadata.create_all)
    async with AsyncSession(engine) as session:
        yield session
    async with engine.begin() as conn:
        await conn.run_sync(Base.metadata.drop_all)
```

---

## E2E Testing

### Playwright (Our Default)
```typescript
// e2e/workflows.spec.ts
import { test, expect } from '@playwright/test'

test('user can create a workflow', async ({ page }) => {
  await page.goto('/dashboard/workflows')
  await page.click('text=New Workflow')
  await page.fill('[name="name"]', 'Test Automation')
  await page.selectOption('[name="trigger"]', 'webhook')
  await page.click('text=Create')
  await expect(page.locator('text=Test Automation')).toBeVisible()
})

test('unauthorized user redirected to login', async ({ page }) => {
  await page.goto('/dashboard')
  await expect(page).toHaveURL('/login')
})
```

### What to E2E Test
- Login/signup flow
- Core business flow (create, edit, delete main entities)
- Payment/billing flow
- Critical error states

---

## Test Organization

```
project/
├── src/
│   ├── services/
│   │   ├── workflow-service.ts
│   │   └── __tests__/
│   │       └── workflow-service.test.ts    # Unit tests colocated
│   └── lib/
│       ├── utils.ts
│       └── __tests__/
│           └── utils.test.ts
├── tests/
│   ├── integration/                         # Integration tests
│   │   └── api/
│   │       └── clients.test.ts
│   └── e2e/                                 # E2E tests
│       └── workflows.spec.ts
├── vitest.config.ts
└── playwright.config.ts
```

---

## Testing Patterns

### Arrange-Act-Assert (AAA)
```python
async def test_deactivate_workflow():
    # Arrange
    workflow = await create_workflow(status="active")

    # Act
    result = await service.deactivate(workflow.id)

    # Assert
    assert result.status == "inactive"
```

### Test Fixtures / Factories
```python
# tests/factories.py
def make_client(**overrides):
    defaults = {"name": "Test Corp", "plan": "starter", "status": "active"}
    return Client(**{**defaults, **overrides})

def make_workflow(client=None, **overrides):
    defaults = {"name": "Test Flow", "trigger_type": "webhook", "status": "draft"}
    return Workflow(client_id=client.id if client else "c1", **{**defaults, **overrides})
```

---

## CI Test Configuration

```yaml
# Run tests in CI
- run: npm test -- --coverage --reporter=verbose
- run: npx playwright test --reporter=github

# Fail CI if coverage drops
- run: |
    COVERAGE=$(npm test -- --coverage --json | jq '.total.lines.pct')
    if (( $(echo "$COVERAGE < 70" | bc -l) )); then
      echo "Coverage below 70%: $COVERAGE%"
      exit 1
    fi
```

---

## Anti-Patterns
- **Testing implementation details** — Test behavior, not internals
- **Mocking everything** — Mock boundaries (APIs, DBs), not your own code
- **No assertions** — A test without assertions proves nothing
- **Flaky tests** — Fix or delete; flaky tests erode trust
- **Testing the framework** — Don't test that React renders a div
