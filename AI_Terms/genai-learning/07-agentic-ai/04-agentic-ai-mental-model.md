[← Previous: Memory, Planning & Limits](./03-memory-planning-limitations.md) | [Next: Why Orchestration & Workflow vs Agent →](../08-agent-orchestration/01-why-orchestration-workflow-vs-agent.md)

# Module 07 Cheat Sheet: Agentic AI

## TL;DR

`Agent = LLM + Goal + Tools + Memory + Loop + Stop Condition`.
Use the **simplest architecture that works**: `Single Prompt → Deterministic Workflow → Single Agent → Multi-Agent`.

---

## Architecture Decision Ladder

```mermaid
flowchart LR
    A["1. Single Prompt\n(Cheapest, Fastest)"] -->|"Need live data / private docs"| B["2. RAG / Single Tool Call"]
    B -->|"Known multi-step sequence"| C["3. Deterministic Workflow"]
    C -->|"Steps unknown upfront"| D["4. Autonomous Agent Loop"]
```

---

## Pre-Ship Agent Safety Checklist

- [ ] **Hard `max_steps` limit** (`8–15`) + **token/dollar budget cap**.
- [ ] **Tool output truncation** so one huge API/web result doesn't blow the context window.
- [ ] **Pydantic validation + error-as-message** on every tool call.
- [ ] **Human-in-the-loop (HITL)** confirmation before destructive writes (payments, DB deletes, external emails).
- [ ] **Loop / duplicate-call detector** (break if the agent calls the exact same tool + args twice in a row).
- [ ] **Full trajectory logging** (record every thought, tool call, argument, and observation).

---

## Hinglish Summary

Ek line ka formula yaad rakho: **`Agent = LLM + Goal + Tools + Memory + Loop + Stop Condition`**. Har problem ke liye agent mat banao — pehle dekho kya single prompt, RAG, ya fixed workflow se kaam chal jayega? Agent tabhi lao jab steps runtime par depend karte hon, aur launch karne se pehle `max_steps`, tool truncation, duplicate-call check, aur HITL approval zaroor lagao.

---

## Mini Practice Challenge

Modify the `run_agent()` loop from [02-agent-loop-and-react.md](./02-agent-loop-and-react.md) to add:
1. A **duplicate tool-call guard** that detects if the agent asks for the exact same `(tool_name, arguments)` twice in consecutive steps and injects `"You already tried that exact call with the same arguments; try another approach or stop."`
2. A **character cap (`4000` chars)** truncating oversized tool results cleanly.

---

[← Previous: Memory, Planning & Limits](./03-memory-planning-limitations.md) | [Next: Why Orchestration & Workflow vs Agent →](../08-agent-orchestration/01-why-orchestration-workflow-vs-agent.md)
