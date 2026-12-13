[← Previous: Why Multiple Agents](./01-why-multiple-agents-roles.md) | [Next: Shared State, Failures & Decision Guide →](./03-shared-state-failure-when-to-use.md)

# Multi-Agent Coordination Patterns: Orchestrator, Supervisor & Handoff

## TL;DR

There are three primary ways agents coordinate:
1. **Code Orchestrator:** Your deterministic Python code runs specialists sequentially or in parallel (highest reliability).
2. **Supervisor Pattern:** A central LLM **Supervisor** inspects state and routes tasks to specialist agents in a loop until returning `FINISH`.
3. **Handoff (Swarm) Pattern:** A specialist directly transfers control (plus context) to a peer agent (`Command(goto="billing_agent")`) without returning to a central boss every time.

> **Analogy:** **Orchestrator** = automated factory conveyor belt; **Supervisor** = a triage receptionist calling specialists one by one and reviewing results; **Handoff** = customer support transferring your call directly to Billing when they realize it's a billing issue.

---

## Coordination Patterns Compared Visually

```mermaid
flowchart LR
    subgraph SUP["Supervisor (Hub & Spoke)"]
        S["Supervisor LLM"] <--> A1["Researcher"]
        S <--> A2["Coder"]
        S -->|"FINISH"| F1["Final Answer"]
    end

    subgraph HND["Handoff (Peer-to-Peer)"]
        T["Triage Agent"] -->|"handoff"| B["Billing Agent"]
        B -->|"handoff"| TECH["Tech Support"]
    end
```

| Pattern | Who Routes? | Predictability | Best For |
|---|---|---|---|
| **Orchestrator (Code)** | Your Python / DAG code | **Highest** | Known pipelines (e.g., Draft → Fact-check → Format) |
| **Supervisor** | Central LLM router | Medium | Open-ended tasks needing dynamic delegation & synthesis |
| **Handoff** | Active specialist agent | Lower-Medium | Multi-department customer support where the active specialist talks directly to the user |
| **Parallel Panel + Merge** | Code fan-out/fan-in | High | Multi-perspective reviews (Security + Perf + Style reviewers running simultaneously) |

---

## Real Python Example: LangGraph Supervisor & Handoff via `Command`

LangGraph's `Command(goto=..., update=...)` lets a node return **both** a state update and the next destination cleanly:

```python
from typing import Literal, TypedDict
from langgraph.graph import END, START, StateGraph
from langgraph.types import Command

class TeamState(TypedDict):
    task: str
    research_notes: str
    draft: str
    next_agent: str

# --- SUPERVISOR PATTERN ---
def supervisor_node(state: TeamState) -> Command[Literal["researcher", "writer", "__end__"]]:
    # In real apps, an LLM with structured output chooses next_agent
    if not state.get("research_notes"):
        return Command(goto="researcher")
    if not state.get("draft"):
        return Command(goto="writer")
    return Command(goto=END)

def researcher_node(state: TeamState) -> Command[Literal["supervisor"]]:
    notes = f"Verified facts for: {state['task']}"
    return Command(update={"research_notes": notes}, goto="supervisor")

def writer_node(state: TeamState) -> Command[Literal["supervisor"]]:
    draft = f"Article based on [{state['research_notes']}]"
    return Command(update={"draft": draft}, goto="supervisor")

# --- HANDOFF PATTERN (Direct Peer Transfer) ---
def triage_handoff_node(state: TeamState) -> Command[Literal["billing_agent", "tech_agent"]]:
    target = "billing_agent" if "refund" in state["task"].lower() else "tech_agent"
    return Command(goto=target)
```

---

## Common Pitfalls

- **Letting Supervisor + Specialists ping-pong forever (`A -> Supervisor -> A -> Supervisor`):** Always enforce a `max_turns` / `recursion_limit` and track completed subtasks in state!
- **Giving every specialist identical descriptions in the Supervisor prompt:** If two agents have blurry overlap, the Supervisor routes randomly between them. Keep boundaries crisp.

---

## Hinglish Summary

Multi-agent coordination ke 3 main patterns hain: **1) Code Orchestrator** (sabse reliable — tumhara code decide karta hai kaunsa agent kab chalega), **2) Supervisor** (ek central LLM state padh kar specialist agents ko baari-baari kaam deta hai aur end mein `FINISH` bolta hai), aur **3) Handoff** (active agent khud seedha doosre peer agent ko control pass karta hai, jaise customer support call transfer). LangGraph mein `Command(goto=...)` se Supervisor aur Handoff dono cleanly implement ho jaate hain!

---

## Interview Corner

**Q1: Compare the Supervisor pattern vs the Handoff pattern.**
> In the **Supervisor** pattern, a central coordinator routes to specialists and always regains control after each specialist finishes to decide the next step or synthesize the final answer. In the **Handoff** pattern, specialists transfer control directly peer-to-peer (and can talk directly to the user), eliminating the extra supervisor hop on every turn.

**Q2: Why do many production teams prefer a deterministic Code Orchestrator over an LLM Supervisor?**
> Whenever you already know the sequence (e.g., Research → Draft → Review), hardcoding transitions in Python/LangGraph removes an entire LLM routing call per step, cutting cost, latency, and routing errors.

---

[← Previous: Why Multiple Agents](./01-why-multiple-agents-roles.md) | [Next: Shared State, Failures & Decision Guide →](./03-shared-state-failure-when-to-use.md)
