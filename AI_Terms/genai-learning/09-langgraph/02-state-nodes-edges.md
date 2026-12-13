[← Previous: Why LangGraph](./01-why-langgraph-mental-model.md) | [Next: Conditional Edges & Parallel →](./03-conditional-edges-parallel.md)

# LangGraph Primitives: State, Reducers, Nodes & Edges

## TL;DR

Every LangGraph application defines three things:
1. **`State`**: A `TypedDict` (or Pydantic model) schema with **Reducers** (`Annotated[list, operator.add]`) controlling how updates merge.
2. **`Nodes`**: Python functions taking `state` and returning **only a partial dict** of changed keys.
3. **`Edges`**: Transitions (`START → node_a → node_b → END`).

> **Analogy:** **State** is a shared whiteboard with labeled boxes; **Reducers** are the rules on each box (*"erase & replace"* vs *"append to list"*); **Nodes** are workers who read the board and write updates only to their own boxes.

---

## Why Reducers Matter (Overwrite vs Append)

By default, returning `{"draft": "new"}` **overwrites** `state["draft"]`. For lists like `messages` or `logs`, overwriting would wipe out prior history! Attaching a reducer like `operator.add` (or LangGraph's `add_messages`) tells LangGraph to **append** instead of overwrite — which is essential when parallel nodes update the same list.

---

## Real Python Example: Complete Working `StateGraph`

```python
import operator
from typing import Annotated, TypedDict
from langgraph.graph import END, START, StateGraph

# 1. Define State Schema + Reducers
class SupportState(TypedDict):
    ticket: str
    category: str
    draft: str
    logs: Annotated[list[str], operator.add]  # Append reducer!

# 2. Define Nodes (return ONLY partial updates!)
def classify_node(state: SupportState) -> dict:
    cat = "billing" if "refund" in state["ticket"].lower() else "general"
    return {"category": cat, "logs": [f"Classified as {cat}"]}

def draft_node(state: SupportState) -> dict:
    reply = f"Handling your {state['category']} request: we'll review right away."
    return {"draft": reply, "logs": ["Draft generated"]}

# 3. Build & Compile Graph
builder = StateGraph(SupportState)
builder.add_node("classify", classify_node)
builder.add_node("draft", draft_node)

builder.add_edge(START, "classify")
builder.add_edge("classify", "draft")
builder.add_edge("draft", END)

graph = builder.compile()

# 4. Run
result = graph.invoke({"ticket": "Need a refund for invoice #42", "logs": []})
print(result)
# logs -> ['Classified as billing', 'Draft generated'] (appended, not overwritten!)
```

---

## Graph Flow

```mermaid
flowchart LR
    S(("START")) --> C["classify_node\nreturns {category, logs}"]
    C --> D["draft_node\nreturns {draft, logs}"]
    D --> E(("END"))
```

---

## Common Pitfalls

- **Returning the entire copied `state` from every node (`return {**state, "draft": ...}`):** If a node runs in parallel and returns untouched keys, it triggers invalid concurrent overwrite errors (`InvalidUpdateError`)! Always return **only the keys that node changed**.
- **Forgetting a reducer on `messages` / `logs`:** Without `operator.add` or `add_messages`, every node overwrites previous messages.
- **Forgetting `.compile()`:** Adding nodes/edges only configures the builder — you must call `builder.compile()` before `.invoke()` or `.stream()`.

---

## Hinglish Summary

LangGraph ke 3 basic parts hain: **State** (ek `TypedDict` schema jisme **Reducers** batate hain field overwrite hogi ya append hogi — jaise `Annotated[list[str], operator.add]`), **Nodes** (Python functions jo `state` padh kar **sirf badli hui fields** ka dict return karti hain), aur **Edges** (`START -> node -> END` connections). Hamesha partial dict return karo, poora state copy karke return mat karo — warna parallel nodes mein state conflict aata hai!

---

## Interview Corner

**Q1: Why should a LangGraph node return a partial dictionary instead of the full mutated state?**
> LangGraph merges partial updates through field reducers. Returning untouched keys creates false write conflicts when multiple nodes execute concurrently in the same super-step, and makes node responsibilities unclear.

**Q2: What is a Reducer in LangGraph State?**
> A merge function (attached via `typing.Annotated`, e.g., `operator.add` or `add_messages`) that defines how a node's update combines with the existing field value (append, dedupe, sum) instead of overwriting it.

---

[← Previous: Why LangGraph](./01-why-langgraph-mental-model.md) | [Next: Conditional Edges & Parallel →](./03-conditional-edges-parallel.md)
