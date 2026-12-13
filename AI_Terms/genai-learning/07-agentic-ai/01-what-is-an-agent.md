[← Previous: Module 06 Cheat Sheet](../06-tool-calling/03-tool-calling-mental-model.md) | [Next: The Agent Loop & ReAct →](./02-agent-loop-and-react.md)

# What is an Agent? (LLM vs Agent & Core Anatomy)

## TL;DR

An **AI Agent** is an LLM given a **goal, tools, memory, and an autonomous execution loop** with a stop condition. Unlike a one-shot prompt where *your code* dictates every step, an agent dynamically chooses its next action based on what previous tool calls observed.

> **Analogy:** A **plain LLM call** is asking a GPS for a static route printout; an **Agent** is a driver who checks live traffic after every turn, reroutes around roadblocks, stops for fuel if needed, and keeps driving until reaching the destination (or running out of budget).

---

## Agent Anatomy: The 6 Required Parts

```mermaid
flowchart TD
    G["1. Goal\n(Clear success criteria)"] --> LOOP
    subgraph LOOP["Agent Core"]
        L["2. LLM (Decision Engine)"] -->|"Chooses Action"| T["3. Tools (Capabilities)"]
        T -->|"Returns Observation"| M["4. Memory / State\n(Messages + Results)"]
        M --> L
    end
    LOOP --> S{"5. Stop Condition\nGoal Met / Max Steps / HITL?"}
    S -- "No" --> LOOP
    S -- "Yes" --> OUT["6. Final Answer / Action"]
```

| Component | Without It, What Breaks? |
|---|---|
| **Goal** | Model drifts aimlessly |
| **LLM** | Just a regular deterministic script |
| **Tools** | Just a passive chatbot (cannot read live state or act) |
| **Memory (`state`)** | Repeats the exact same tool call forever |
| **Loop** | Stops after 1 round-trip |
| **Stop Condition (`max_steps`)** | Infinite loop burning your API credit card overnight! |

---

## Plain LLM vs Single Tool Call vs Agent

| Dimension | Plain LLM | Single Tool Round-Trip | Agent |
|---|---|---|---|
| **Steps** | 1 LLM call | Fixed 2 calls (`LLM -> tool -> LLM`) | Dynamic `N` calls (`LLM <-> tools`) |
| **Who controls flow?** | Your code | Your code | **The LLM** inside loop boundaries |
| **Best for** | Summarizing, rewriting, static Q&A | Fetching 1 order or weather | Multi-step research, debugging, booking workflows |
| **Cost & latency** | Lowest | Low & predictable | `N ×` calls — variable and higher |

---

## When NOT to Build an Agent

Freshers often wrap *everything* in an agent because it sounds cool. **Rule of thumb:**
- If you already know the exact steps (`Step 1: classify -> Step 2: RAG -> Step 3: email`), **write a deterministic workflow**, NOT an agent!
- Only use an agent when the path depends unpredictably on intermediate discoveries (e.g., *"Investigate why our build failed in CI, inspect logs, search docs, and propose a fix"*).

---

## Hinglish Summary

**Agent** koi alag magic model nahi hota — ye sirf **LLM + Goal + Tools + Memory + Loop + Stop Condition** ka combination hai. Normal LLM call ek baar jawab dekar ruk jata hai; agent tab tak loop mein chalta rehta hai (socho → tool chalao → result dekho → agla step chuno) jab tak goal poora na ho ya `max_steps` limit na hit ho jaye. Golden rule: agar task ke steps pehle se fix hain, toh simple workflow banao — agent tabhi use karo jab steps runtime par depend karte hon.

---

## Interview Corner

**Q1: What is the architectural difference between Tool Calling and an Agent?**
> **Tool Calling** is a single capability: the LLM outputs a function request and your code runs it (typically one round-trip). An **Agent** wraps tool calling inside a **model-controlled loop**, feeding each tool observation back into state so the LLM chooses subsequent actions until a stop condition is reached.

**Q2: Why is `max_steps` (and a token/cost budget) mandatory on every agent loop?**
> Because LLMs can get stuck repeating failed tool calls or chasing ambiguous goals. Without hard loop and budget caps, a single buggy request can spin indefinitely and drain API quotas.

---

[← Previous: Module 06 Cheat Sheet](../06-tool-calling/03-tool-calling-mental-model.md) | [Next: The Agent Loop & ReAct →](./02-agent-loop-and-react.md)
