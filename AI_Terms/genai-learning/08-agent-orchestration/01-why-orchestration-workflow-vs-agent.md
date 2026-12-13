[← Previous: Module 07 Cheat Sheet](../07-agentic-ai/04-agentic-ai-mental-model.md) | [Next: State, Nodes & Parallelism →](./02-state-nodes-routing-parallel.md)

# Why Orchestration Is Needed: Workflows vs Agents

## TL;DR

**Orchestration** is the control-flow spine of an AI application — managing which steps run, how state passes between them, where branches split, and how failures or human approvals are handled. A **Workflow** defines steps in code beforehand (predictable, cheap); an **Agent** lets the LLM choose steps at runtime (flexible, higher risk). Most production apps are **Workflows containing targeted Agent steps**.

> **Analogy:** Actors (LLMs/agents) deliver the scenes, but the **Director (Orchestrator)** holds the script, decides who enters when, cuts bad takes, and approves risky stunts.

---

## Workflow vs Agent vs Hybrid Production Pattern

```mermaid
flowchart LR
    T["Incoming Support Ticket"] --> C["1. Deterministic Node\nClassify Category (Mini LLM)"]
    C --> R["2. Deterministic Node\nRAG Policy Lookup"]
    R --> A["3. Bounded Agent Step\n(Investigate Order DB if needed)"]
    A --> G{"4. Code Gate:\nRefund > $50?"}
    G -- "Yes" --> H["5a. Pause for Human Approval"]
    G -- "No" --> S["5b. Auto-Send Reply"]
```

| Dimension | Deterministic Workflow | Autonomous Agent |
|---|---|---|
| **Control flow** | Decided by **your code** | Decided by **the LLM** |
| **Cost & latency** | Predictable & low | Variable & higher (`N ×` calls) |
| **Debugging** | Easy (fixed DAG/branches) | Harder (non-deterministic paths) |
| **When to pick** | Steps & order are known upfront | Steps depend dynamically on intermediate findings |

---

## Orchestration Does NOT Require a Framework

For small 3–5 step workflows, **plain Python async functions + Pydantic state + `if/else`** is faster, easier to debug, and zero-overhead compared to heavy frameworks. Reach for frameworks like **LangGraph** when you need resumable persistence across hours/days (HITL), complex cycles, streaming step events, or multi-branch state merging.

---

## Common Pitfalls

- **Replacing deterministic logic with an LLM agent:** Never pay an agent to figure out `"if order_amount > 50, escalate"` — that's a 1-line `if` statement in Python!
- **Putting all business logic in one giant system prompt:** Split fixed pipelines into explicit code steps so you can test, monitor, and swap models per step.

---

## Hinglish Summary

**Orchestration** AI system ka control tower hai jo decide karta hai kaunsa step kab chalega, data kaise pass hoga, aur fail hone par kya hoga. **Workflow** mein steps tumhara code decide karta hai (predictable, cheap, debug karna aasaan); **Agent** mein LLM runtime par steps chunta hai (flexible par mehenga aur risky). Production mein best sweet spot hota hai: **Workflow ke andar chhote bounded Agent steps** — aur simple workflows plain Python functions se bhi ban jaate hain, har jagah framework ki zaroorat nahi!

---

## Interview Corner

**Q1: When do you choose a Workflow over an Agent?**
> Choose a **Workflow** whenever the sequence of operations is known upfront (e.g., classify → retrieve → draft → format check). Reserve **Agents** strictly for open-ended tasks where the next tool depends on unpredictable discoveries from previous steps.

**Q2: How do workflows and agents work together in real apps?**
> Workflows provide the outer deterministic guardrails (auth checks, routing, retries, human approval gates), while an agent runs safely inside a single bounded step when dynamic tool exploration is needed.

---

[← Previous: Module 07 Cheat Sheet](../07-agentic-ai/04-agentic-ai-mental-model.md) | [Next: State, Nodes & Parallelism →](./02-state-nodes-routing-parallel.md)
