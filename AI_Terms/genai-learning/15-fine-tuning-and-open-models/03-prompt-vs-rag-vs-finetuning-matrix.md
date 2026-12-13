[← Previous: Quantization, Local LLMs & SLMs](./02-quantization-local-llms-and-slms.md)

# Decision Matrix: Prompting vs RAG vs Fine-Tuning (& Module 15 Cheat Sheet)

## TL;DR

Always follow the **Optimization Order** in GenAI engineering:
**1. Prompt Engineering + Structured Output → 2. Add RAG (for facts & citations) → 3. Add Evals to measure the gap → 4. Fine-Tune only when style/format/latency/cost requires weight adaptation.**

> **Analogy:** **Prompting** is giving clearer instructions; **RAG** is handing over a live reference library; **Fine-Tuning** is putting the employee through a 2-week specialized training bootcamp. Never send someone to a 2-week bootcamp when handing them a 1-page cheat sheet solves the problem!

---

## Complete Decision Flowchart

```mermaid
flowchart TD
    S["Start: LLM Output Isn't Good Enough"] --> P["Step 1: Improve Prompt,\nFew-Shot & Schema Mode\n(Measure with Evals!)"]
    P --> F{"Needs private, live,\nor citable facts?"}
    F -- "Yes" --> R["Step 2: Build / Upgrade RAG\n(Hybrid Search + Reranker)"]
    F -- "No" --> C{"Still failing on strict style,\njargon, or SLM cost/latency?"}
    R --> C
    C -- "No" --> DONE["Ship It! (Don't Over-Engineer)"]
    C -- "Yes (with 500+ clean examples)" --> FT["Step 3: Fine-Tune (LoRA / SFT)\nOften paired WITH RAG!"]
```

---

## Master Comparison Matrix (Favorite Interview Question)

| Criterion | Prompt Engineering | RAG | Fine-Tuning (SFT / LoRA) |
|---|---|---|---|
| **Setup time & cost** | Minutes, `$0` setup | Hours/days, vector DB infra | Days/weeks, dataset curation + GPU |
| **Knowledge freshness** | Context-only | **Instant** (live re-indexing) | **Stale** (frozen at training date) |
| **Source citations** | Only from provided text | **Native & accurate** | **None** (cannot reliably cite weights) |
| **Tenant / ACL security** | Per-request context | **Strict DB pre-filtering** | **Dangerous** (data baked into shared weights!) |
| **Teaches custom style / terse format / domain language** | Moderate (few-shot tokens) | Weak | **Strongest** (saves prompt tokens too!) |
| **Reduces inference latency/cost at high volume?** | Long few-shot prompts cost more | Adds retrieval hop | **Yes** (distill big prompt into small tuned SLM!) |

---

## When Fine-Tuning + RAG Work Together

- **Scenario:** A healthcare or legal SaaS assistant needs to follow strict domain terminology/JSON structure (no 2,000-token few-shot prompt every call) **AND** quote each hospital/client's live changing policies with zero cross-tenant leakage.
- **Solution:** **Fine-tune** a small/medium model on style + JSON structure + domain reasoning (`LoRA`), and feed live client policies at runtime via **RAG**!

---

## Hinglish Summary

GenAI system design ka sabse bada interview sawal: **"Prompting, RAG, aur Fine-Tuning kab use karte hain?"**
Golden order yaad rakho:
1. **Prompt Engineering** se shuru karo (free, instant — clear rules + few-shot + schema mode).
2. Agar **private, live, ya citable facts** chahiye, toh **RAG** lagao (knowledge update instant aur tenant security safe).
3. **Fine-Tuning** tabhi karo jab prompt + RAG + Evals ke baad bhi model ko **fixed style, domain language, ya small SLM par saste/fast inference** ki zaroorat ho — aur enterprise apps mein aksar **Fine-Tuning (style) + RAG (facts)** dono saath chalte hain!

---

## Mini Practice Challenge

For each scenario below, decide **Prompting**, **RAG**, **Fine-Tuning**, or **RAG + Fine-Tuning** — and defend why in 1 sentence:
1. Customer support bot answering questions about 500 changing product manuals with clickable links.
2. Classifying 10M daily tweets into 12 custom internal tags under `< 50ms` latency and tight budget.
3. Summarizing an uploaded meeting transcript into 5 bullet points.
4. Legal contract analyzer needing strict firm-specific clause formatting while citing each client's private vault docs.

---

[← Previous: Quantization, Local LLMs & SLMs](./02-quantization-local-llms-and-slms.md)
