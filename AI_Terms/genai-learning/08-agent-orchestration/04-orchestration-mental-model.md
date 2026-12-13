[← Previous: Retries, Error Paths & HITL](./03-retries-error-paths-hitl.md) | [Next: Why LangGraph & Mental Model →](../09-langgraph/01-why-langgraph-mental-model.md)

# Module 08 Cheat Sheet: Agent Orchestration

## TL;DR

**Orchestration** owns **State** (shared run data), **Nodes** (work units), **Routing** (fixed or conditional transitions), **Parallelism** (`fan-out / fan-in`), **Error Paths**, and **HITL Checkpoints**. Everything here is framework-independent — **Module 09 (LangGraph)** simply turns these exact concepts into a stateful graph library.

---

## Concept → LangGraph Preview Map

| Orchestration Concept | Plain Python | LangGraph Equivalent (Next Module) |
|---|---|---|
| Shared run data | `@dataclass` / `dict` | `TypedDict` / Pydantic **`State`** + **Reducers** |
| Single step | `async def node(state)` | **`Node`** |
| Next step | Function call order | **`Edge`** |
| Dynamic branching | `if / else` router | **`Conditional Edge`** |
| Concurrent steps | `asyncio.gather(...)` | **`Fan-Out / Fan-In` Super-step** |
| Save & pause for human | Save JSON to Postgres | **`Checkpointer` + `interrupt()`** |

---

## Orchestration Design Checklist

- [ ] **Workflow first, Agent second:** Are known steps coded deterministically?
- [ ] **Clean State Schema:** Every node returns only the fields it modifies.
- [ ] **Parallelism where safe:** Independent steps run concurrently with explicit merge rules.
- [ ] **Error Classification:** Transient errors retry; permanent errors fail fast to an error node.
- [ ] **Targeted HITL:** Only high-risk writes pause for approval using persisted checkpoints.

---

## Hinglish Summary

Module 08 ka poora concept ek checklist mein: **Workflow vs Agent** mein hamesha predictable option chuno; **State** ko clean struct rakho; independent nodes ko parallel chalao (**fan-out/fan-in**); aur har node ka failure aur HITL plan pehle se likho. Agar tumhe ye 6 concepts (**State, Nodes, Routing, Parallel, Error Paths, Checkpoints**) samajh aa gaye, toh agla module (**LangGraph**) sirf inhi concepts ko code karne ka ek library wrapper hai!

---

## Mini Practice Challenge

Sketch (in plain Python or pseudocode) a 4-node **Job Application Screener** workflow:
1. `parse_resume` (Node 1)
2. Parallel fan-out: `check_python_skills` + `check_genai_projects` (Nodes 2a & 2b)
3. `score_and_route` (Conditional route: `score >= 8` → `pause_for_recruiter_approval`, else → `send_polite_rejection`).

---

[← Previous: Retries, Error Paths & HITL](./03-retries-error-paths-hitl.md) | [Next: Why LangGraph & Mental Model →](../09-langgraph/01-why-langgraph-mental-model.md)
