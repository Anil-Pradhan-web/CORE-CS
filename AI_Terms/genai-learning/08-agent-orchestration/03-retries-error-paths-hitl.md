[← Previous: State, Nodes & Parallelism](./02-state-nodes-routing-parallel.md) | [Next: Module 08 Cheat Sheet →](./04-orchestration-mental-model.md)

# Retries, Error Paths & Human-in-the-Loop (HITL)

## TL;DR

Happy paths build demos; **unhappy paths** build production systems. Every orchestrated node needs explicit error classification (**retry transient errors, never retry permanent ones**), a fallback path when recovery fails, and **Human-in-the-Loop (HITL)** checkpoints (persist state → stop process → resume hours later when approved) for high-stakes actions.

> **Analogy:** **Error paths** are pre-planned emergency exits in a building; **HITL** is pausing a wire transfer so a finance manager can click *"Approve"* the next morning without keeping the server thread blocked all night.

---

## Error Paths & HITL Flow

```mermaid
flowchart TD
    D["Node: Draft Refund"] --> OK{"Succeeded?"}
    OK -- "Transient (429 / Timeout)" --> RT["Retry with Backoff\n(max 3 attempts)"]
    RT -->|"Still fails"| ERR["Error Path:\nAlert Ops / Queue Dead-Letter"]
    OK -- "Permanent (400 / Auth)" --> ERR
    OK -- "Yes" --> RISK{"Amount > $100?"}
    RISK -- "No" --> SEND["Auto-Execute Refund"]
    RISK -- "Yes" --> PAUSE["HITL Interrupt:\nSave State Snapshot -> Sleep"]
    PAUSE -->|"Human Approves Next Day"| RES["Resume From Checkpoint -> Execute"]
    PAUSE -->|"Human Rejects"| EDIT["Branch -> Redraft / Cancel"]
```

---

## The 3 Standard HITL Patterns

| HITL Pattern | How It Works | Example |
|---|---|---|
| **Approve / Reject** | Pause before a risky tool call; proceed only on `approved=True` | Sending bulk customer emails, issuing refunds |
| **Edit State & Continue** | Human edits the LLM's drafted text/arguments, then resumes | Editing an AI-generated SQL query or support reply |
| **Clarify / Disambiguate** | Workflow pauses to ask the user missing info and resumes with reply | *"Did you mean Order #A-102 or #A-109?"* |

---

## Why HITL Needs Persistence (Not `time.sleep()` or `input()`)

Blocking a web worker with `input()` or polling kills your backend on server restarts or timeouts. Real HITL works in 3 steps:
1. **Persist checkpoint** `{thread_id, state_snapshot, next_node}` into Postgres/Redis.
2. **Return immediately** (`status: "awaiting_approval"`) freeing server CPU/memory.
3. **Resume asynchronously** via a webhook/API call (`POST /runs/{thread_id}/approve`) that loads the saved state and continues from `next_node`.

---

## Common Pitfalls

- **Retrying `400 Bad Request` or `401 Unauthorized`:** Retrying permanent bugs burns money and delays failure alerts. Classify errors cleanly (Module 11 goes deep on this).
- **Making humans approve every trivial step:** HITL slows down throughput — put approval gates *only* on irreversible, expensive, or externally visible actions.
- **Re-running already-executed side effects on resume:** If a node before the pause sent a Slack alert, resuming must continue from the *next* node (checkpointing), not replay from Node 1!

---

## Hinglish Summary

Demo aur production mein yahi fark hota hai: **unhappy paths** pehle se design karna. Har node ke liye decide karo: transient error (timeout, `429`) par **backoff ke saath retry**; permanent error (`400`, `401`) par turant **error path**; aur risky/irreversible actions (bada refund, DB delete, external email) par **Human-in-the-Loop (HITL)**. HITL matlab server thread ko `sleep()` karke rokna nahi — balki **state database mein save karke run pause karna**, aur jab insaan approve kare (chahe agle din!), wahin se **resume** karna.

---

## Interview Corner

**Q1: Why can't you implement Human-in-the-Loop in a web app using `while not approved: time.sleep(5)`?**
> Holding HTTP workers or async tasks open for hours wastes memory, breaks across server restarts/deployments, and hits gateway timeouts. Proper HITL **persists state to storage**, terminates the active request cleanly, and resumes from the saved checkpoint when the human submits an API approval.

**Q2: What happens if a workflow crashes right after a human approves a refund?**
> With checkpointed state + **idempotency keys** on side-effect APIs (like Stripe refunds), restarting from the latest checkpoint finishes the action without charging or refunding the customer twice.

---

[← Previous: State, Nodes & Parallelism](./02-state-nodes-routing-parallel.md) | [Next: Module 08 Cheat Sheet →](./04-orchestration-mental-model.md)
