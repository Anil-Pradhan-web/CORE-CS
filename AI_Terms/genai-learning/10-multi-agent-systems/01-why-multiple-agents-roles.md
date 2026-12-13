[← Previous: Checkpoints & HITL](../09-langgraph/04-checkpoints-hitl-architecture.md) | [Next: Multi-Agent Patterns →](./02-multi-agent-patterns.md)

# Why Multiple Agents? Specialization & Honest Trade-Offs

## TL;DR

A **Multi-Agent System** splits one large task across multiple focused agents (e.g., Researcher, Coder, Reviewer), each with its own concise prompt, small toolset, and clean context. **Honest engineering truth:** more agents do **not** automatically produce smarter AI — every added agent adds token cost, latency, and coordination bugs.

> **Analogy:** A solo freelancer handles small jobs fastest; a 4-person specialist team only beats the solo freelancer when the work genuinely splits into distinct specialties, tools, or isolated security boundaries.

---

## Single Agent vs Multi-Agent

```mermaid
flowchart LR
    subgraph Single["Single Agent"]
        G1["Goal"] --> A1["1 Agent\n(25 tools + giant prompt)"] --> R1["Result"]
    end

    subgraph Multi["Multi-Agent Team"]
        G2["Goal"] --> SUP["Coordinator"]
        SUP --> S1["Researcher\n(Search tools only)"]
        SUP --> S2["Coder\n(Sandbox tools only)"]
        SUP --> S3["Reviewer\n(Read-only checks)"]
        S1 & S2 & S3 --> R2["Verified Result"]
    end
```

| Dimension | Single Agent | Multi-Agent System |
|---|---|---|
| **Prompt & Tool Focus** | Crowded (many instructions & tools compete) | Sharp (each agent sees 2–5 tools & 1 role) |
| **Context Window** | One shared context fills quickly | **Context isolation** — each subagent stays clean |
| **Security Isolation** | All tools exposed to one prompt | Read-only Researcher can't call `delete_db`! |
| **Latency & Token Cost** | Lower | `N ×` higher (handoff overhead + extra calls) |
| **Debugging** | Single trace | Multi-agent coordination + state bugs |

---

## When to Split Into Multiple Agents (Real Triggers)

Only go multi-agent when at least **one** of these is true:
1. **Tool Overload (`>10–15` tools):** Tool accuracy drops when one agent juggles 25 overlapping schemas.
2. **Context Pollution:** Searching 10 webpages fills 30K tokens of noisy raw HTML — run a **Research Subagent** that returns only a clean 300-token summary to the main agent!
3. **Security / Least Privilege:** Untrusted web-browsing agent should *not* hold billing or DB-write tools.
4. **Independent Verification (Critic / Reviewer):** Using a separate fresh-context Reviewer agent catches mistakes the Writer agent is blind to.

---

## Common Pitfalls

- **"Multi-agent = production upgrade by default":** Many fast, profitable AI products run on deterministic workflows or a single well-tooled agent.
- **Passing full raw chat/tool logs between every agent:** Defeats context isolation and multiplies token bills rapidly.

---

## Hinglish Summary

**Multi-agent system** matlab ek hi agent par 20 tools aur lamba prompt laad-ne ke bajay kaam ko specialists mein baantna (jaise Researcher, Coder, Reviewer). Lekin yaad rakho: **zyada agents = behtar AI nahi!** Har extra agent cost, latency, aur coordination failures badhata hai. Multi-agent sirf tab banao jab tool count bada ho (`>15`), context isolation chahiye ho (e.g. web search ki gandagi main agent ke context mein na aaye), security separation chahiye ho, ya ek separate Reviewer agent chahiye ho.

---

## Interview Corner

**Q1: Give two practical engineering reasons to split a single agent into a multi-agent system.**
> (1) **Tool & Prompt Accuracy:** Keeping each specialist under ~5 tools and a tight role prompt avoids schema confusion. (2) **Context & Security Isolation:** A web-research subagent can chew through noisy HTML without polluting the main planner's context or holding write/payment credentials.

**Q2: What is the biggest downside of adding more agents?**
> Latency, token cost, and **compounding coordination/communication failures** — an error or hallucination in Agent A propagates silently into Agent B and C.

---

[← Previous: Checkpoints & HITL](../09-langgraph/04-checkpoints-hitl-architecture.md) | [Next: Multi-Agent Patterns →](./02-multi-agent-patterns.md)
