[← Previous: Shared State, Failures & Decision Guide](./03-shared-state-failure-when-to-use.md) | [Next: Why LLM Systems Fail →](../11-llm-resilience/01-why-llm-systems-fail.md)

# Module 10 Cheat Sheet: Multi-Agent Systems

## TL;DR

Go multi-agent **only** when a single agent hits real boundaries (**tool overload, context pollution, security isolation, or independent review**). Keep communication structured via shared state or scoped summaries, never open-ended chatter, and design boundary validation + turn limits everywhere.

---

## The GenAI Complexity Ladder (Always Climb Left-to-Right)

```mermaid
flowchart LR
    L1["1. Single Prompt\n(Cheapest)"] --> L2["2. Prompt Chain /\nRAG"] --> L3["3. Workflow\n(Known Steps)"] --> L4["4. Single Agent\n(Dynamic Steps)"] --> L5["5. Multi-Agent\n(Isolated Specialists)"]
```

---

## Quick Pattern Picker

| Situation | Best Choice |
|---|---|
| Fixed stages (`Research -> Write -> Format`) | **Code Orchestrator** (LangGraph fixed edges) |
| Dynamic routing across 3–5 specialists | **Supervisor Pattern** |
| Support bot transferring across departments | **Handoff Pattern** (`Command(goto=...)`) |
| Auditing code/content from multiple angles | **Parallel Fan-Out Critics + Merge** |

---

## Hinglish Summary

Multi-agent ka rule simple hai: hamesha **left-to-right** chalo (`Single Prompt -> RAG -> Workflow -> Single Agent -> Multi-Agent`). Sirf tab multi-agent banao jab tool count ya context isolation sach mein maang kare. Coordination ke liye known flow mein Code Orchestrator, dynamic flow mein Supervisor ya Handoff use karo, aur har agent boundary par validation + max-turn cap lagao. Ab agla step: jab ye saare agents live traffic mein hundreds of LLM calls karenge, tab outages aur 429s se system ko zinda kaise rakhein (**LLM Resilience**)!

---

## Mini Practice Challenge

You are asked to build an *"AI PR Code Reviewer"* that checks a GitHub diff for: (a) security bugs, (b) performance issues, and (c) missing unit tests, then posts one consolidated comment.
1. Would you use an **LLM Supervisor loop** or a **Parallel Fan-Out Workflow**? Why?
2. How would you merge all 3 specialist outputs in LangGraph state without overwriting?

---

[← Previous: Shared State, Failures & Decision Guide](./03-shared-state-failure-when-to-use.md) | [Next: Why LLM Systems Fail →](../11-llm-resilience/01-why-llm-systems-fail.md)
