# 7. AI/LLM Integration Patterns

## Why This Matters
AI features are core to Pathlight AI. Understanding the right patterns for LLM integration means better results, lower costs, and more reliable agents.

---

## Core Concepts

### The AI Integration Spectrum
```
Simple                                              Complex
Prompt → Response    Structured Output    Tool Use    Multi-Agent Systems
     ↑                    ↑                  ↑              ↑
  Chatbots          Data extraction    Code agents    Orchestration
```

---

## Pattern 1: Simple Prompt → Response

```python
import anthropic

client = anthropic.Anthropic()

response = client.messages.create(
    model="claude-sonnet-4-6",
    max_tokens=1024,
    messages=[{"role": "user", "content": "Summarize this document..."}]
)
```

**Use when:** Single-turn tasks, content generation, summarization

---

## Pattern 2: Structured Output

Force the model to return data in a specific format:

```python
response = client.messages.create(
    model="claude-sonnet-4-6",
    max_tokens=1024,
    system="Extract the following fields as JSON. Return ONLY valid JSON.",
    messages=[{"role": "user", "content": f"Extract from: {document}"}],
)

# Better: Use tool_choice to force structured output
response = client.messages.create(
    model="claude-sonnet-4-6",
    max_tokens=1024,
    tools=[{
        "name": "extract_info",
        "description": "Extract structured information",
        "input_schema": {
            "type": "object",
            "properties": {
                "company_name": {"type": "string"},
                "amount": {"type": "number"},
                "date": {"type": "string", "format": "date"},
            },
            "required": ["company_name", "amount", "date"]
        }
    }],
    tool_choice={"type": "tool", "name": "extract_info"},
    messages=[{"role": "user", "content": f"Extract from: {document}"}],
)
```

**Use when:** Data extraction, form filling, classification

---

## Pattern 3: Tool Use (Function Calling)

Let the model decide which tools to call:

```python
tools = [
    {
        "name": "search_clients",
        "description": "Search for clients by name or status",
        "input_schema": {
            "type": "object",
            "properties": {
                "query": {"type": "string"},
                "status": {"type": "string", "enum": ["active", "inactive"]}
            },
            "required": ["query"]
        }
    },
    {
        "name": "create_workflow",
        "description": "Create a new automation workflow for a client",
        "input_schema": {
            "type": "object",
            "properties": {
                "client_id": {"type": "string"},
                "name": {"type": "string"},
                "trigger_type": {"type": "string"}
            },
            "required": ["client_id", "name", "trigger_type"]
        }
    }
]

# Agentic loop
messages = [{"role": "user", "content": user_request}]

while True:
    response = client.messages.create(
        model="claude-sonnet-4-6",
        max_tokens=4096,
        tools=tools,
        messages=messages,
    )

    if response.stop_reason == "end_turn":
        break  # Model is done

    # Process tool calls
    tool_results = []
    for block in response.content:
        if block.type == "tool_use":
            result = execute_tool(block.name, block.input)
            tool_results.append({
                "type": "tool_result",
                "tool_use_id": block.id,
                "content": json.dumps(result)
            })

    messages.append({"role": "assistant", "content": response.content})
    messages.append({"role": "user", "content": tool_results})
```

**Use when:** AI assistants, chatbots that take actions, workflow builders

---

## Pattern 4: Multi-Agent Systems (Claude Agent SDK)

```python
from claude_agent_sdk import Agent, Tool

# Define specialized agents
researcher = Agent(
    name="researcher",
    model="claude-sonnet-4-6",
    instructions="You research and gather information.",
    tools=[search_tool, web_fetch_tool],
)

executor = Agent(
    name="executor",
    model="claude-sonnet-4-6",
    instructions="You execute automation tasks based on research.",
    tools=[create_workflow_tool, configure_tool],
)

# Orchestrator delegates to specialists
orchestrator = Agent(
    name="orchestrator",
    model="claude-opus-4-6",
    instructions="Coordinate the researcher and executor to fulfill user requests.",
    agents=[researcher, executor],
)
```

**Use when:** Complex tasks requiring different expertise, parallel processing

---

## Prompt Engineering Principles

### System Prompts
```python
system_prompt = """You are an automation assistant for Pathlight AI.

## Role
Help clients configure and manage their n8n automation workflows.

## Rules
- Only suggest automations within the client's current plan
- Always confirm before making changes
- Explain technical concepts in simple terms

## Context
Client: {client_name}
Plan: {plan_name}
Existing workflows: {workflow_count}
"""
```

### Key Principles
1. **Be specific** — "Extract the company name, amount, and date" not "Extract information"
2. **Provide examples** — Show input/output pairs (few-shot)
3. **Set constraints** — "Return only JSON" / "Respond in under 100 words"
4. **Give context** — Role, user info, available data
5. **Chain of thought** — For complex reasoning, ask the model to think step by step

---

## Cost & Performance Optimization

### Model Selection
| Task | Model | Why |
|------|-------|-----|
| Simple classification | Haiku | Fast, cheap |
| General tasks | Sonnet | Best cost/quality balance |
| Complex reasoning | Opus | Highest capability |

### Caching
```python
# Cache identical prompts
response = client.messages.create(
    model="claude-sonnet-4-6",
    max_tokens=1024,
    system=[{
        "type": "text",
        "text": long_system_prompt,
        "cache_control": {"type": "ephemeral"}  # Cache this block
    }],
    messages=messages,
)
```

### Token Management
- **Trim conversation history** — Keep only relevant messages
- **Summarize long contexts** — Compress past conversations
- **Stream responses** — Better UX, same cost
- **Set appropriate max_tokens** — Don't over-allocate

---

## Streaming

```python
# FastAPI streaming endpoint
from fastapi.responses import StreamingResponse

@router.post("/chat")
async def chat(request: ChatRequest):
    async def generate():
        with client.messages.stream(
            model="claude-sonnet-4-6",
            max_tokens=4096,
            messages=request.messages,
        ) as stream:
            for text in stream.text_stream:
                yield f"data: {json.dumps({'text': text})}\n\n"
        yield "data: [DONE]\n\n"

    return StreamingResponse(generate(), media_type="text/event-stream")
```

---

## Safety & Guardrails

- **Input validation** — Sanitize user input before sending to LLM
- **Output validation** — Parse and validate LLM output before acting
- **Rate limiting** — Per-user/per-client API call limits
- **Content filtering** — Check for harmful outputs
- **Human-in-the-loop** — Require confirmation for destructive actions
- **Audit logging** — Log all AI decisions and tool calls

---

## Anti-Patterns
- **Prompt injection vulnerability** — Always separate system instructions from user input
- **No output validation** — LLMs can return malformed data; always parse defensively
- **Unlimited tool loops** — Set a max iteration count for agentic loops
- **Using Opus for everything** — Match model capability to task complexity
- **No fallbacks** — Handle API errors, timeouts, and rate limits gracefully
