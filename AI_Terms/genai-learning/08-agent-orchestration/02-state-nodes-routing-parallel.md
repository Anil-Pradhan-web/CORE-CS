[← Previous: Workflow vs Agent](./01-why-orchestration-workflow-vs-agent.md) | [Next: Retries, Error Paths & HITL →](./03-retries-error-paths-hitl.md)

# State, Nodes, Routing & Sequential vs Parallel Execution

## TL;DR

Every orchestrated AI system is built on four primitives: **State** (shared typed data flowing through one run), **Nodes** (functions reading state and returning partial updates), **Routing** (code choosing the next node), and **Sequential vs Parallel** execution (**fan-out** independent steps concurrently with `asyncio.gather`, then **fan-in** merge results).

> **Analogy:** **State** is a shared patient clipboard moving through a clinic; **Nodes** are specialist stations writing notes onto their section of the clipboard; **Routing** is triage sending urgent cases to ER; **Parallelism** runs blood work and X-rays at the same time before the doctor merges both reports.

---

## Sequential vs Parallel (Fan-Out / Fan-In)

```mermaid
flowchart LR
    R["Retrieve Docs"] --> S["Summarize Docs"]
    R --> P["Check Compliance Policy"]
    R --> T["Detect User Sentiment"]
    S --> M["Merge State (Fan-In)"]
    P --> M
    T --> M
    M --> D["Draft Final Response"]
```

- **Run sequentially** when Step B needs Step A's output (e.g., `retrieve` → `draft`).
- **Run in parallel (`fan-out / fan-in`)** when branches depend only on earlier state and are independent — slashing total wall-clock latency from `t1 + t2 + t3` down to `max(t1, t2, t3)`.

---

## Real Python Example: Plain Async Orchestration

Notice how clean state, nodes, routing, and `asyncio.gather` look in plain Python (these exact concepts become `StateGraph` in Module 09!):

```python
import asyncio
from dataclasses import dataclass, field

@dataclass
class TicketState:
    ticket_text: str
    category: str = ""
    urgent: bool = False
    summary: str = ""
    policy_notes: str = ""
    errors: list[str] = field(default_factory=list)

async def classify_node(state: TicketState) -> None:
    # Node reads state & updates only its fields
    state.category = "billing"
    state.urgent = "double charged" in state.ticket_text.lower()

async def summarize_node(state: TicketState) -> str:
    await asyncio.sleep(0.2)  # simulated async LLM call
    return "Customer reports duplicate card charge."

async def check_policy_node(state: TicketState) -> str:
    await asyncio.sleep(0.2)  # simulated async RAG lookup
    return "Duplicate charges qualify for automatic reversal within 24h."

async def run_workflow(ticket_text: str) -> TicketState:
    state = TicketState(ticket_text=ticket_text)
    await classify_node(state)

    # Fan-out independent LLM/RAG nodes concurrently, then fan-in merge
    summary, policy = await asyncio.gather(
        summarize_node(state),
        check_policy_node(state),
    )
    state.summary = summary
    state.policy_notes = policy

    # Conditional routing in deterministic Python
    if state.urgent:
        print("Route -> Priority Queue / HITL")
    else:
        print("Route -> Standard Draft")
    return state
```

---

## State vs Memory vs Context (Top Interview Confusion)

| Concept | Scope | Lifespan | Example |
|---|---|---|---|
| **State** | One workflow execution | Single run (or persisted checkpoint) | `{"ticket": ..., "draft": ..., "retries": 1}` |
| **Context** | One LLM API call | Single HTTP request | `messages[]` inside the token window |
| **Memory** | Across runs / sessions | Days / months | User preferences in Postgres / Vector DB |

---

## Common Pitfalls

- **Assuming parallel nodes see each other's updates mid-step:** Parallel branches execute on the *same* pre-step snapshot and merge afterward — if two branches write to the same field without an append/merge rule, one silently overwrites the other!
- **Making every node an LLM call:** Pure Python nodes (regex checks, SQL queries, math, cost calculations) are instant, free, and 100% deterministic.

---

## Hinglish Summary

Orchestration ke 4 building blocks hain: **State** (ek run ka shared data object), **Nodes** (functions jo state padh kar apne fields update karti hain), **Routing** (conditional `if/else` jo decide karta hai agla node kaunsa chale), aur **Parallel execution** (`asyncio.gather` se independent steps ek saath chalana = **fan-out** aur results jodna = **fan-in**). Interview confusion clear rakho: **State** ek run ka data hai, **Context** ek single API call ka token window, aur **Memory** sessions ke across saved knowledge.

---

## Interview Corner

**Q1: Explain the difference between State, Context, and Memory in an AI system.**
> **Context** is the prompt payload sent inside one LLM API call. **State** is the typed data structure flowing across multiple nodes of one workflow run. **Memory** persists information across separate sessions/conversations (stored in a database or vector store).

**Q2: When does parallelizing nodes hurt rather than help?**
> When steps have data dependencies, when parallel branches race-overwrite the same state field without merge/reducer logic, or when fanning out 20 concurrent calls triggers provider HTTP `429` rate limits.

---

[← Previous: Workflow vs Agent](./01-why-orchestration-workflow-vs-agent.md) | [Next: Retries, Error Paths & HITL →](./03-retries-error-paths-hitl.md)
