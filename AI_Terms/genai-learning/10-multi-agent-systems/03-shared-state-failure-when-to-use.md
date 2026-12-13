[← Previous: Multi-Agent Patterns](./02-multi-agent-patterns.md) | [Next: Module 10 Cheat Sheet →](./04-multi-agent-mental-model.md)

# Shared State, Failure Cascades & When to Use Multi-Agent

## TL;DR

Unconstrained agent chatter turns one mistake into a **hallucination cascade**. Design explicit communication via **typed shared state (whiteboard)** or **scoped handoff payloads** (pass summaries, not raw logs), validate outputs between agent boundaries, and follow the complexity ladder: `Single Prompt → Workflow → Single Agent → Multi-Agent`.

> **Analogy:** A relay team doesn't shout their entire inner monologue while running — Runner 1 hands a clean baton (**typed state / summary**) to Runner 2, and a coach catches dropped batons (**boundary validation & fallback**).

---

## Communication Models: Shared State vs Scoped Handoff

| Model | How Data Moves | Watch Out For |
|---|---|---|
| **Shared State (`TypedDict`)** | All agents read/write named keys on one graph state | Context bloat if every agent dumps raw logs into `messages` |
| **Scoped Subagent Invocation (Tool-as-Agent)** | Parent invokes Child Agent like a tool; Child runs in clean context and returns **only final summary** | Parent loses granular intermediate details unless explicitly returned |

**Pro Pattern — Subagent as a Tool:** Wrapping a specialized Researcher agent as a tool called by a Main Agent keeps the Main Agent's context window spotless!

---

## How Failures Cascade (And How to Stop Them)

```mermaid
flowchart LR
    A1["Researcher Agent\nHallucinates API Flag"] -->|"No boundary check"| A2["Coder Agent\nWrites Broken Code"]
    A2 -->|"Passes along"| A3["Reviewer Approves\nWasted 12 LLM Calls!"]

    B1["Researcher Agent"] -->|"Schema + Source Check"| G{"Valid Citations?"}
    G -- "No" --> R["Retry / Fallback / Alert"]
    G -- "Yes" --> B2["Coder Agent\nRuns Tests in Sandbox"]
```

### Failure Recovery Playbook Across Agents

| Failure Type | Recovery Action |
|---|---|
| **Agent returns malformed output** | Pydantic validation + 1 feedback retry (`"Field X missing, retry"`) |
| **Specialist stuck in loop** | Supervisor / Orchestrator stops at `max_steps` and skips or routes to fallback |
| **Hallucination between agents** | Require **tool-verified evidence / citations** in shared state before next agent acts |
| **Provider timeout / rate limit** | Per-call retries, circuit breaker, and model failover (Module 11) |

---

## Common Pitfalls

- **Treating multi-agent as automatic redundancy:** Adding 3 agents increases total failure surface unless recovery and validation live between them.
- **Letting agents "brainstorm freely" in open-ended chat rooms:** Unbounded group-chat loops burn massive tokens and drift off-goal; always use explicit state contracts and turn caps.

---

## Hinglish Summary

Multi-agent systems mein sabse bada khatra **Hallucination Cascade** hai — agar Agent 1 ne galat fact diya aur boundary par validation nahi hui, toh Agent 2 aur 3 usi jhooth par poori building bana denge! Isliye agents ko free-form chat karwane ke bajay **typed Shared State** ya **Scoped Tool-as-Agent** (sirf clean summary wapas lo, poori noisy history nahi) use karo, aur har agent ke beech schema/citation validation lagao.

---

## Interview Corner

**Q1: How do you prevent Agent A's noisy tool history from blowing up Agent B's context window?**
> Isolate each subagent's internal message history inside its own local scope (or treat the subagent as a tool call) and write **only a concise structured result / summary** into the shared parent state.

**Q2: What is a hallucination cascade in multi-agent systems and how do you mitigate it?**
> It occurs when an upstream agent invents facts or drops constraints and downstream agents treat that unverified output as truth. Mitigate it with deterministic validation (Pydantic schemas, code/test runners), required citations in state, and bounded retries/HITL gates.

---

[← Previous: Multi-Agent Patterns](./02-multi-agent-patterns.md) | [Next: Module 10 Cheat Sheet →](./04-multi-agent-mental-model.md)
