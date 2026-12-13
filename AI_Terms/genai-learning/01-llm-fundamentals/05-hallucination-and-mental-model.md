[← Previous: Training, Inference & Sampling](./04-training-inference-temperature.md) | [Next: Prompt Anatomy →](../02-prompt-engineering/01-prompt-basics-instructions-context-constraints.md)

# Hallucinations, LLM Limits & Module 01 Cheat Sheet

## TL;DR

**Hallucination** is when an LLM states fabricated information (fake citations, non-existent library methods, wrong numbers) with total confidence. It isn't a rare bug — it is a direct consequence of predicting **statistically plausible** next tokens rather than querying **verified truth**.

> **Analogy:** An LLM is a charismatic improv actor, not an auditor. If you ask about a book that doesn't exist, an improv actor seamlessly invents an author name to keep the scene flowing.

---

## Why Hallucinations Happen (Root Causes)

```mermaid
flowchart TD
    Q["User Prompt"] --> K{"Does prompt + weights\ncontain verified fact?"}
    K -- "Yes (common training knowledge)" --> A1["Low Risk: Accurate Output"]
    K -- "No (private docs / recent news / obscure fact)" --> M["Model optimizes for\nfluent, plausible text"]
    M --> A2["HIGH Risk: Confident Hallucination\n(fake APIs, fake citations, wrong math)"]
```

### Core LLM Limitations Matrix

| Limitation | Why It Happens | Production Fix |
|---|---|---|
| **Hallucination** | Predicts likely text, not truth | **RAG** (grounding), citations, output validation |
| **Knowledge Cutoff** | Weights frozen after training date | **Web search tool**, live API tools, RAG |
| **No Private Data** | Never trained on your company DB/PDFs | **RAG** or SQL/API **Tool Calling** |
| **Cannot Act on Reality** | Only outputs text tokens | **Function / Tool Calling** + server execution |
| **Context Limit** | Fixed window; middle-context recall drops | **Chunking**, retrieval, history summarization |
| **Weak Exact Math / Counting** | Predicts token patterns instead of executing arithmetic | **Code interpreter / Calculator tool** |

---

## How to Detect & Reduce Hallucinations in Code

Never rely on `"Please do not lie"` alone — combine **grounding + explicit escape hatch + deterministic verification**:

```python
GROUNDED_SYSTEM_PROMPT = """
You are a customer support assistant.
Answer ONLY using the provided <context>.
Rules:
1. If the answer is not explicitly in <context>, reply: "I don't have that information in the provided documents."
2. Quote the exact policy ID supporting your answer.
3. Never guess prices, dates, or package names.
"""
```

And for **code/package hallucinations** (e.g., an LLM inventing a non-existent Python method or invalid JSON field), add **programmatic validation** (Pydantic / AST / test execution) after the model responds.

---

## Module 01 Mental Map (Quick Revision)

```mermaid
flowchart LR
    T["Transformer\n(Self-Attention)"] --> L["LLM\n(Next-Token Predictor)"]
    L --> C["Tokens & Context\n(Input + Output Budget)"]
    C --> I["Inference & Sampling\n(temperature / top_p)"]
    I --> H["Core Reality:\nPlausible != Verified Truth\n-> Need Prompts, RAG, Tools, Evals"]
```

---

## Hinglish Summary

**Hallucination** matlab LLM ka poore confidence se galat ya fake info banana (fake library method, fake book author, ya galat number). Ye koi random bug nahi — kyunki LLM "sach" nahi check karta, wo sirf **sabse likely lagne wala next token** predict karta hai. Sirf `"please sach bolna"` likhne se hallucination band nahi hota. Production mein iska asli solution hai: **1) Real facts context mein do (RAG)**, **2) Model ko `"I don't know"` bolne ka clear escape route do**, aur **3) Output ko code (Pydantic/tests) se verify karo**.

---

## Mini Practice Challenge

Take any LLM and ask: *"Give me the exact Python signature of `langgraph.magic.AutoRouter` and a citation from a 2027 paper explaining it."*
Observe how confidently it invents or guesses unless constrained — then rewrite the prompt with strict grounding rules (`"If you cannot verify this from provided context, state that you cannot verify it"`).

---

## Interview Corner

**Q1: What is the difference between lying and hallucinating in an LLM?**
> Lying implies intent to deceive while knowing the truth. An LLM has no intent or belief — hallucination is purely statistical generation producing plausible-looking fiction when factual grounding is missing.

**Q2: A user complains your chatbot invents refund policies. What 3 fixes do you apply first?**
> 1. Ground answers with **RAG** pulling live policy documents. 2. Add an explicit **escape hatch** in the system prompt (`"If not in context, say I don't know"`). 3. Enforce **citations** and run **faithfulness evals** to measure whether responses stick to retrieved context.

---

[← Previous: Training, Inference & Sampling](./04-training-inference-temperature.md) | [Next: Prompt Anatomy →](../02-prompt-engineering/01-prompt-basics-instructions-context-constraints.md)
