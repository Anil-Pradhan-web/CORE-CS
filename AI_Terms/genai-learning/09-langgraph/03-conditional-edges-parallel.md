[← Previous: State, Nodes & Edges](./02-state-nodes-edges.md) | [Next: Checkpoints & HITL →](./04-checkpoints-hitl-architecture.md)

# Conditional Edges, Loops & Parallel Fan-Out / Fan-In

## TL;DR

**Conditional Edges** use a router function (`state -> node_name`) to branch or loop dynamically at runtime (including agent `tool_calls -> tools -> agent` cycles). **Parallel Branches (Fan-Out / Fan-In)** add multiple outgoing edges from one node so independent nodes run concurrently in the same super-step and merge cleanly via reducers.

> **Analogy:** A **conditional edge** is a railway track switch reading the train's cargo (`state`) to pick Track A or Track B; **fan-out/fan-in** splits cargo onto 3 parallel trains and recombines them at the destination station.

---

## Conditional Routing + Parallel Fan-Out Architecture

```mermaid
flowchart TD
    S(("START")) --> R["retrieve_node"]
    R -->|"Fan-Out"| S1["summarize_node"]
    R -->|"Fan-Out"| S2["policy_check_node"]
    S1 -->|"Fan-In"| D["draft_node"]
    S2 -->|"Fan-In"| D
    D --> C{"route_by_urgency(state)"}
    C -- "'high'" --> H["escalate_node"]
    C -- "'low'" --> E(("END"))
    H --> E
```

---

## Real Python Example: Conditional Routing + Parallel Fan-Out + Agent Loop

```python
import operator
from typing import Annotated, Literal, TypedDict
from langgraph.graph import END, START, StateGraph

class ReviewState(TypedDict):
    query: str
    urgency: Literal["high", "low"]
    findings: Annotated[list[str], operator.add]
    attempts: int

def retrieve_node(state: ReviewState) -> dict:
    return {"findings": ["Fetched ticket context"]}

def summarize_node(state: ReviewState) -> dict:
    return {"findings": ["Summary: billing dispute"]}

def policy_node(state: ReviewState) -> dict:
    return {"findings": ["Policy: eligible within 30d"]}

def draft_node(state: ReviewState) -> dict:
    return {"attempts": state["attempts"] + 1}

# Conditional router function (deterministic Python OR inspecting LLM tool_calls)
def route_after_draft(state: ReviewState) -> Literal["escalate", "retry_draft", "__end__"]:
    if state["urgency"] == "high":
        return "escalate"
    if state["attempts"] < 2 and len(state["findings"]) < 2:
        return "retry_draft"  # Example of a cycle/loop!
    return END

def escalate_node(state: ReviewState) -> dict:
    return {"findings": ["Escalated to senior agent"]}

builder = StateGraph(ReviewState)
for name, fn in [
    ("retrieve", retrieve_node),
    ("summarize", summarize_node),
    ("policy", policy_node),
    ("draft", draft_node),
    ("escalate", escalate_node),
]:
    builder.add_node(name, fn)

# Fan-out: retrieve triggers BOTH summarize and policy in parallel!
builder.add_edge(START, "retrieve")
builder.add_edge("retrieve", "summarize")
builder.add_edge("retrieve", "policy")

# Fan-in: draft waits until BOTH parallel branches finish
builder.add_edge(["summarize", "policy"], "draft")

# Conditional edge with mapping
builder.add_conditional_edges(
    "draft",
    route_after_draft,
    {"escalate": "escalate", "retry_draft": "draft", END: END},
)
builder.add_edge("escalate", END)

app = builder.compile()
```

### How an Agent Loop Looks in LangGraph
An agent loop is literally one conditional edge:
- `agent_node` calls the LLM with tools → `tools_condition(state)` checks `if last_message.tool_calls: return "tools" else: return END` → `"tools"` has a fixed edge back to `"agent_node"`.

---

## Common Pitfalls

- **Multiple parallel nodes modifying a non-reducer key:** If both `summarize` and `policy` return `{"status": "done"}` without a reducer, LangGraph throws `InvalidUpdateError: Can receive only one value per step`. Use `Annotated[..., operator.add]` or distinct keys!
- **Forgetting a loop exit condition / `recursion_limit`:** Always cap loop retries in state (e.g., `attempts < 3`) and pass `config={"recursion_limit": 20}` at invoke time.

---

## Hinglish Summary

**Conditional Edge** ek router function hai jo runtime par `state` padh kar batata hai agla node kaunsa chalega — isi se **branching** aur **agent loops** (`agent -> tools -> agent`) bante hain. **Parallel Fan-Out / Fan-In** mein ek node se multiple edges nikalte hain jo same super-step mein concurrently chalte hain aur aage kisi node par merge hote hain — bas dhyan rahe parallel branches alag keys update karein ya shared list par `operator.add` reducer laga ho!

---

## Interview Corner

**Q1: How do parallel nodes share updates without overwriting each other in LangGraph?**
> Either each parallel branch writes to its own distinct state key, or shared fields declare an explicit **reducer** (like `operator.add` for lists) so updates from all branches in the super-step are merged cleanly at fan-in.

**Q2: How is a ReAct agent loop implemented in LangGraph?**
> An `agent` node calls the LLM with tool schemas, a **conditional edge** checks whether the latest assistant message contains `tool_calls` (routing to a `tools` node or `END`), and a fixed edge routes `tools → agent` until `END` or `recursion_limit`.

---

[← Previous: State, Nodes & Edges](./02-state-nodes-edges.md) | [Next: Checkpoints & HITL →](./04-checkpoints-hitl-architecture.md)
