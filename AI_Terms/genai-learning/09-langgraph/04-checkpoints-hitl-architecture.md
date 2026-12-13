[← Previous: Conditional Edges & Parallel](./03-conditional-edges-parallel.md) | [Next: Why Multi-Agent Systems →](../10-multi-agent-systems/01-why-multiple-agents-roles.md)

# Checkpoints, Time-Travel & Human-in-the-Loop (`interrupt`)

## TL;DR

**Checkpointing** saves a full state snapshot after every super-step keyed by `thread_id` (using `MemorySaver` in dev, `PostgresSaver` in production). Combined with **`interrupt()`**, LangGraph can pause cleanly inside a node, free server resources for hours/days, and resume from the exact checkpoint using `Command(resume=...)` — enabling **HITL approvals, crash recovery, and time-travel debugging**.

> **Analogy:** **Checkpoints** are video-game save files per `thread_id`; **`interrupt()`** is the game pausing at *"Are you sure you want to spend 5,000 gold?"* so you can shut down the console and resume days later from that exact frame.

---

## Pause & Resume Lifecycle

```mermaid
sequenceDiagram
    participant U as User / Approver
    participant API as Backend API
    participant LG as LangGraph + PostgresSaver

    U->>API: POST /refund {thread_id: "t-42"}
    API->>LG: graph.invoke(input, config={thread_id: "t-42"})
    LG->>LG: draft_node -> checkpoint #1
    LG->>LG: approval_node calls interrupt("Approve $250 refund?")
    LG-->>API: Paused at checkpoint #2 (Worker completely free!)
    API-->>U: 202 Accepted {status: "pending_approval"}

    Note over U,LG: Hours pass... server restarts or scales down safely

    U->>API: POST /approve {thread_id: "t-42", approved: true}
    API->>LG: graph.invoke(Command(resume=True), config={thread_id: "t-42"})
    LG->>LG: Loads checkpoint #2 -> injects True -> executes refund_node -> END
    LG-->>API: Completed
```

---

## Real Python Example: Checkpointer + `interrupt()` + `Command(resume=...)`

```python
from typing import TypedDict
from langgraph.checkpoint.memory import MemorySaver  # Use PostgresSaver in production!
from langgraph.graph import END, START, StateGraph
from langgraph.types import Command, interrupt

class PaymentState(TypedDict):
    amount: float
    status: str

def approve_node(state: PaymentState) -> dict:
    if state["amount"] > 100:
        # Graph pauses cleanly here and saves checkpoint; resumes with value passed to Command(resume=...)
        is_approved = interrupt(f"Approve payment of ${state['amount']}?")
        if not is_approved:
            return {"status": "rejected_by_human"}
    return {"status": "approved"}

def execute_node(state: PaymentState) -> dict:
    if state["status"] == "rejected_by_human":
        return {"status": "cancelled"}
    return {"status": "paid"}

builder = StateGraph(PaymentState)
builder.add_node("approve", approve_node)
builder.add_node("execute", execute_node)
builder.add_edge(START, "approve")
builder.add_edge("approve", "execute")
builder.add_edge("execute", END)

# Attach checkpointer!
graph = builder.compile(checkpointer=MemorySaver())
config = {"configurable": {"thread_id": "order-thread-42"}}

# Run 1: Pauses inside approve_node
paused = graph.invoke({"amount": 250.0, "status": "new"}, config=config)
print("Paused interrupts:", paused.get("__interrupt__"))

# Run 2 (later): Resume that exact thread_id with human approval
resumed = graph.invoke(Command(resume=True), config=config)
print("Final state:", resumed)  # {'amount': 250.0, 'status': 'paid'}
```

---

## Production Checkpointer Choices & Time-Travel

| Checkpointer | Use Case |
|---|---|
| `MemorySaver` | Local learning, unit tests only (lost on restart!) |
| `SqliteSaver` | Single-node scripts / local desktop apps |
| `PostgresSaver` / `RedisSaver` | Production multi-worker APIs (durable across restarts & horizontal scaling) |

**Time-Travel Debugging:** Using `graph.get_state_history(config)`, you can inspect every past checkpoint of a `thread_id`, fork from an earlier step, or replay after fixing a prompt bug!

---

## Common Pitfalls

- **Using `MemorySaver` in production:** If you run 2 FastAPI workers or restart the container, all paused HITL threads vanish! Always use `PostgresSaver` in production.
- **Putting side effects *before* `interrupt()` inside the same node:** When resuming, LangGraph re-runs the interrupted node from its top — so if you sent an email *before* `interrupt()` in the same node, it would send twice! Put side effects in a *separate node after* approval (or guard with idempotency).
- **Forgetting `thread_id` in `config`:** Every checkpointed call requires `{"configurable": {"thread_id": "..."}}`.

---

## Hinglish Summary

LangGraph ka sabse bada production feature **Checkpointing + `interrupt()`** hai. Har node step ke baad poori state `thread_id` ke naam se save hoti rehti hai (dev mein `MemorySaver`, production mein `PostgresSaver`). Jab kisi risky step par `interrupt()` call hota hai, toh graph ruk jata hai aur server free ho jata hai — aur ghanton baad bhi `Command(resume=True)` bhej kar exact usi checkpoint se aage badh sakta hai. Golden rule: side effects (email/payment) ko `interrupt()` wale node se pehle mat likho, kyunki resume hone par node dubara run hota hai!

---

## Mini Practice Challenge

Take the `PaymentState` example above, run it with `amount = 250`, print `graph.get_state(config).next`, and test both `Command(resume=False)` (verify `status == "cancelled"`) and `Command(resume=True)` (verify `status == "paid"`).

---

## Interview Corner

**Q1: Why should you never put a non-idempotent API call *before* `interrupt()` inside the same LangGraph node?**
> When a graph resumes from an `interrupt()`, LangGraph re-executes that node from the start up to the `interrupt()` call (injecting the resume value). Any side effect placed before `interrupt()` in the same node would run twice! Always isolate side effects in a subsequent node after approval.

**Q2: What happens if you use `MemorySaver` behind a load-balanced FastAPI app?**
> In-memory checkpoints aren't shared across worker processes and vanish on restart, so a resume request hitting Worker #2 will fail to find the paused thread. Production requires a persistent shared checkpointer like `PostgresSaver`.

---

[← Previous: Conditional Edges & Parallel](./03-conditional-edges-parallel.md) | [Next: Why Multi-Agent Systems →](../10-multi-agent-systems/01-why-multiple-agents-roles.md)
