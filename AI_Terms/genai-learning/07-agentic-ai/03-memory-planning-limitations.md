[← Previous: The Agent Loop & ReAct](./02-agent-loop-and-react.md) | [Next: Module 07 Cheat Sheet →](./04-agentic-ai-mental-model.md)

# Agent Memory, Planning & Production Limitations

## TL;DR

Agents need **Short-Term Memory** (current task `messages`/state, trimmed or summarized before overflowing context) and **Long-Term Memory** (cross-session **Semantic** facts, **Episodic** past runs, and **Procedural** rules stored in a DB/Vector Store). For complex jobs, agents combine **Planning** (upfront to-do list or reactive step-by-step) with strict guardrails against compounding errors.

> **Analogy:** **Short-term memory** is the sticky-note pad on your desk for today's task; **Long-term memory** is the filing cabinet holding customer preferences and lessons learned from last month's tasks.

---

## Short-Term vs Long-Term Agent Memory

| Memory Type | Scope | What It Stores | How It's Implemented |
|---|---|---|---|
| **Short-Term (Working)** | Single run / thread | Messages, tool results, scratchpad | `messages[]` / LangGraph `State` + sliding window or rolling summary |
| **Semantic (Long-Term)** | Across sessions | User facts & preferences (*"Prefers concise bullet points, Python 3.12"*) | Postgres / Vector DB retrieved by `user_id` |
| **Episodic (Long-Term)** | Across sessions | Past interactions / solved cases (*"Last time `db_timeout` happened, restarting pool fixed it"*) | Indexed past traces / few-shot examples |
| **Procedural (Long-Term)** | System-wide | Evolving rules / prompts (*"Never email external domains without approval"*) | Updated system prompt / rule config |

### Context Compression Pattern (Preventing Short-Term Overflow)

```python
def manage_working_memory(messages: list[dict], summarizer, max_msgs: int = 12) -> list[dict]:
    if len(messages) <= max_msgs:
        return messages
    system = messages[0]
    older = messages[1:-6]
    recent = messages[-6:]  # keep latest turns verbatim (preserving tool pairs!)
    summary_text = summarizer(older)
    return [system, {"role": "system", "content": f"Summary of earlier steps:\n{summary_text}"}, *recent]
```

---

## Planning Patterns Compared

```mermaid
flowchart LR
    P1["Plan-and-Execute\nMake full plan upfront -> run steps"] --> R1["Risk: Plan breaks when\nStep 2 finds unexpected data"]
    P2["ReAct (Reactive)\nDecide 1 step at a time"] --> R2["Risk: Can wander or lose\nbig-picture focus"]
    P3["Plan + Re-plan (Hybrid)\nDraft checklist -> update after observations"] --> R3["Best for complex research/coding,\nhigher token overhead"]
```

---

## The 6 Brutal Limitations of Agents (Know These for Interviews)

1. **Compounding Errors:** If Step 1 is 90% reliable across 10 sequential steps, overall success drops ($0.9^{10} \approx 35\%$)!
2. **Looping / Wandering:** Agent calls the same broken search query 5 times in a row unless stopped or nudged.
3. **Cost & Latency Multiplication:** A 10-step agent re-sends growing history 10 times — easily costing 10x–30x a single RAG call.
4. **Tool Misuse:** Passing invalid formats or calling a write tool twice without idempotency.
5. **Over-Autonomy Risk:** Deleting data or sending wrong emails if destructive actions lack Human-in-the-Loop approval.
6. **Hard Debugging:** Non-deterministic trajectories mean you need full trace logging (Module 14) to reproduce bugs.

---

## Hinglish Summary

Agent mein **Short-term memory** matlab current task ka `messages` scratchpad (jisko overflow se bachane ke liye summarize/trim karna padta hai), aur **Long-term memory** matlab sessions ke across saved knowledge: **Semantic** (user ki preferences/facts), **Episodic** (purane solved experiences), aur **Procedural** (system rules). Planning ke 2 tareeke hain: pehle poora to-do list banana (*Plan-and-Execute*) ya ek-ek step sochna (*ReAct*). Production mein sabse badi dikkat **Compounding Errors** hoti hai ($0.9^{10} \approx 35\%$), isliye validation, `max_steps`, aur risky actions par human approval lagana zaroori hai.

---

## Interview Corner

**Q1: Explain the "compounding error" math problem in multi-step autonomous agents.**
> If each autonomous step has 90% accuracy and your agent requires 10 consecutive unverified steps, end-to-end reliability drops to $0.9^{10} \approx 35\%$. That's why production systems validate intermediate outputs, limit unnecessary autonomous steps, and use deterministic workflows wherever steps are known.

**Q2: Differentiate Semantic Memory vs Episodic Memory in an AI agent.**
> **Semantic memory** stores general facts/preferences about a user or domain (*"User works in fintech, prefers Python"*). **Episodic memory** stores specific past execution experiences (*"Last week when deployment failed with error X, approach Y resolved it"*).

---

[← Previous: The Agent Loop & ReAct](./02-agent-loop-and-react.md) | [Next: Module 07 Cheat Sheet →](./04-agentic-ai-mental-model.md)
