# 13. Data Flow & Integration Patterns

## Why This Matters
Modern apps don't exist in isolation. Understanding how data flows between systems — especially with n8n — is critical for building reliable automations.

---

## Data Flow Patterns

### Request-Response (Synchronous)
```
Client → API → Process → Response
```
- Simplest pattern
- Client waits for response
- Use for: CRUD operations, data retrieval, real-time validation

### Fire-and-Forget (Async)
```
Client → API → Queue → [200 OK] → Worker processes later
```
- Client gets immediate acknowledgment
- Processing happens in background
- Use for: Email sending, report generation, non-critical logging

### Event-Driven
```
Service A → Publishes Event → Message Broker → Service B consumes
                                              → Service C consumes
```
- Decoupled producers and consumers
- Multiple consumers per event
- Use for: Notifications, audit trails, cross-service sync

### Webhook (Push)
```
External Service → HTTP POST → Your Endpoint → Process → Respond 200
```
- External system pushes data to you
- Must respond quickly (< 5s, ideally < 1s)
- Use for: Payment notifications, GitHub events, n8n triggers

---

## n8n Integration Patterns

### Pattern 1: n8n as Automation Layer
```
Your App → Webhook → n8n Workflow → External Services
                                  → Database Updates
                                  → Notifications
```

```python
# Trigger n8n workflow from your app
async def trigger_n8n_workflow(webhook_url: str, data: dict):
    async with httpx.AsyncClient() as client:
        response = await client.post(webhook_url, json=data, timeout=10)
        response.raise_for_status()
        return response.json()

# Example: Client onboarding triggers automation
async def onboard_client(client: Client):
    await db.save(client)
    await trigger_n8n_workflow(
        settings.n8n_onboarding_webhook,
        {"client_id": client.id, "name": client.name, "email": client.email}
    )
```

### Pattern 2: n8n as Scheduler
```
n8n (Cron Trigger) → Your API → Process → Store Results
```
- n8n handles scheduling and retry logic
- Your API stays simple — just receives and processes

### Pattern 3: n8n as Integration Hub
```
External API → n8n (Transform) → Your API
Your API → n8n (Transform) → External API
```
- n8n handles data transformation between systems
- Your app speaks one format; n8n translates

### Pattern 4: n8n as Error Recovery
```
Your App → Try operation → On failure → n8n webhook → Retry logic + Alerting
```

---

## ETL (Extract, Transform, Load)

### When You Need It
- Importing data from external sources
- Migrating between systems
- Building analytics/reporting pipelines
- Syncing data between services

### Pipeline Structure
```python
# Extract
async def extract_from_api(source_url: str) -> list[dict]:
    async with httpx.AsyncClient() as client:
        data = []
        page = 1
        while True:
            response = await client.get(f"{source_url}?page={page}")
            batch = response.json()["data"]
            if not batch:
                break
            data.extend(batch)
            page += 1
    return data

# Transform
def transform_records(raw: list[dict]) -> list[dict]:
    return [
        {
            "name": r["company_name"].strip(),
            "email": r["contact_email"].lower(),
            "status": "active" if r["is_active"] else "inactive",
            "imported_at": datetime.utcnow().isoformat(),
        }
        for r in raw
        if r.get("company_name")  # Filter invalid records
    ]

# Load
async def load_to_db(records: list[dict]):
    async with db.begin() as session:
        for batch in chunk(records, 100):  # Batch inserts
            await session.execute(
                insert(Client).values(batch).on_conflict_do_update(
                    index_elements=["email"],
                    set_={"name": excluded.name, "status": excluded.status}
                )
            )
```

---

## Webhook Best Practices

### Receiving Webhooks
```python
@router.post("/webhooks/stripe")
async def stripe_webhook(request: Request):
    payload = await request.body()
    sig = request.headers.get("stripe-signature")

    # 1. Verify signature
    try:
        event = stripe.Webhook.construct_event(payload, sig, webhook_secret)
    except ValueError:
        raise HTTPException(400, "Invalid payload")
    except stripe.error.SignatureVerificationError:
        raise HTTPException(401, "Invalid signature")

    # 2. Idempotency — check if already processed
    if await is_processed(event["id"]):
        return {"status": "already_processed"}

    # 3. Process async (respond fast)
    background_tasks.add_task(process_stripe_event, event)

    # 4. Mark as processed
    await mark_processed(event["id"])

    return {"status": "accepted"}
```

### Sending Webhooks
```python
async def send_webhook(url: str, event: str, data: dict):
    payload = {"event": event, "timestamp": utcnow().isoformat(), "data": data}
    signature = hmac.new(webhook_secret, json.dumps(payload).encode(), hashlib.sha256).hexdigest()

    for attempt in range(3):  # Retry logic
        try:
            async with httpx.AsyncClient() as client:
                response = await client.post(
                    url,
                    json=payload,
                    headers={"X-Webhook-Signature": signature},
                    timeout=10,
                )
                if response.status_code < 300:
                    return True
        except httpx.TimeoutException:
            await asyncio.sleep(2 ** attempt)  # Exponential backoff

    # All retries failed — queue for later
    await queue_failed_webhook(url, payload)
    return False
```

---

## Message Queue Patterns

### Work Queue (One Consumer)
```
Producer → Queue → Consumer
                   (one worker picks up each message)
```
Use for: Background jobs, email sending, report generation

### Pub/Sub (Multiple Consumers)
```
Producer → Topic → Consumer A (notifications)
                 → Consumer B (analytics)
                 → Consumer C (audit log)
```
Use for: Events that multiple systems care about

### Dead Letter Queue
```
Main Queue → Consumer → Failed? → Dead Letter Queue → Manual review
```
Always have a DLQ — messages that fail repeatedly need investigation.

---

## Data Sync Strategies

| Strategy | How | Best For |
|----------|-----|----------|
| **Real-time sync** | Webhooks/events on change | Critical data |
| **Periodic sync** | Cron job (n8n schedule) | Non-critical, batch |
| **On-demand sync** | User triggers refresh | Infrequent needs |
| **Change Data Capture** | DB triggers/WAL | Database replication |

---

## Anti-Patterns
- **Synchronous chains** — Service A calls B calls C calls D → fragile, slow
- **No idempotency** — Processing the same webhook twice creates duplicate data
- **No retry with backoff** — Hammering a failed endpoint makes things worse
- **No dead letter queue** — Failed messages disappear silently
- **Tight coupling** — Your app shouldn't know the internal format of external systems
