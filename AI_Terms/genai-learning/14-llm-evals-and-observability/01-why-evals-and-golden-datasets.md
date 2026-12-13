[← Previous: Module 13 Cheat Sheet](../13-guardrails-and-ai-security/03-security-cheatsheet.md) | [Next: LLM-as-a-Judge & RAG Metrics →](./02-llm-as-judge-and-rag-metrics.md)

# Why Evals Matter & Building Golden Datasets

## TL;DR

**Vibe-checking** (testing 3 prompts manually and saying *"looks good!"*) fails in AI engineering because fixing one prompt case often silently breaks five others. **LLM Evals** are automated unit/integration tests for probabilistic AI: run your system across a curated **Golden Dataset** (30–200 real test cases + expected criteria) on every prompt, chunking, or model change.

> **Analogy:** Shipping prompt edits without evals is like refactoring a backend payment service with **zero unit tests** and checking only the homepage once in Chrome.

---

## Code Unit Tests vs LLM Evals

```mermaid
flowchart LR
    D["Golden Dataset\n(50 Tricky Questions + Ground Truths)"] --> RUN["Run Pipeline\n(RAG / Agent / Prompt v2)"]
    RUN --> DET["1. Deterministic Checks\n(Valid JSON? Correct tool called? Latency?)"]
    RUN --> SEM["2. Semantic Evals\n(LLM-as-Judge / RAG Faithfulness)"]
    DET & SEM --> SCORE["Pass Rate Report\n(v1: 78% -> v2: 89% -> Ship!)"]
```

| Aspect | Traditional Software Test | LLM Eval |
|---|---|---|
| **Assertion** | Exact equality (`assert sum(2, 3) == 5`) | Deterministic checks + semantic grading |
| **Outputs** | 100% deterministic | Many valid phrasings for one answer |
| **When run** | On every commit / PR | On every prompt, retriever, or model swap |

---

## Two Types of Evals You Need

1. **Deterministic / Code Evals (Fast, Free, 100% Objective):**
   - Did the output parse against Pydantic?
   - Did the agent call `get_refund_status` (tool selection accuracy) with the exact `order_id`?
   - Did it refuse an out-of-scope question (`is_answerable == False`)?
   - Did it stay under latency (`< 2.5s`) and token limits?
2. **Semantic / Model Evals:** Grading truthfulness, tone, completeness, and groundedness when exact string matching fails (covered in the next note).

### Real Python Example: Minimal Golden Dataset Eval Runner

```python
import json
from dataclasses import dataclass

@dataclass
class EvalCase:
    id: str
    question: str
    expected_tool: str | None
    must_contain_keywords: list[str]
    should_refuse: bool = False

GOLDEN_DATASET = [
    EvalCase("c1", "Where is order A-1023?", "get_order_status", ["shipped"]),
    EvalCase("c2", "Who won the 1998 World Cup?", None, [], should_refuse=True),
]

def run_eval_suite(agent_fn) -> None:
    passed = 0
    for case in GOLDEN_DATASET:
        result = agent_fn(case.question)  # returns {"answer": str, "tools_called": list, "refused": bool}
        ok = (
            (case.expected_tool is None or case.expected_tool in result["tools_called"])
            and (result["refused"] == case.should_refuse)
            and all(kw.lower() in result["answer"].lower() for kw in case.must_contain_keywords)
        )
        passed += int(ok)
        print(f"[{ 'PASS' if ok else 'FAIL' }] {case.id}: {case.question}")
    print(f"\nScore: {passed}/{len(GOLDEN_DATASET)} ({passed / len(GOLDEN_DATASET):.0%})")
```

---

## How to Build a Good Golden Dataset (Even on Day 1)

- **Start small (`30–50` cases)** — don't wait for 1,000 rows!
- **Include ugly real-world inputs:** Typos, Hinglish/slang, missing parameters, multi-hop questions, and **negative/unanswerable cases** (where the right answer is `"I don't know"`!).
- **Every production bug becomes a new eval case:** Whenever a user reports a bad AI reply, add that exact input to your Golden Dataset so it never regresses again.

---

## Common Pitfalls

- **Testing only happy-path clean questions:** Your eval passes 100% in dev and fails 40% in production on vague user typos and unanswerable queries.
- **Evaluating only final prose instead of intermediate steps:** If your RAG retrieves garbage or your agent picks the wrong tool, grade retrieval and tool choice separately!

---

## Hinglish Summary

Sirf 2–3 prompts haath se chala kar dekhna (**vibe-checking**) production mein fail ho jata hai kyunki ek prompt sudharne par 5 purane cases toot jaate hain. **LLM Evals** AI ka automated test suite hai: ek **Golden Dataset** (30–100 tricky + unanswerable test cases) banao aur har prompt/model/chunking change par run karo. Pehle **deterministic checks** lagao (valid JSON? sahi tool call? sahi refusal?) aur uske baad semantic grading (next note).

---

## Interview Corner

**Q1: Why is exact string matching (`assert output == expected`) usually bad for LLM evaluations?**
> Because valid natural-language answers can be phrased in dozens of correct ways. Instead, evaluate **deterministic invariants** (JSON schema, tool names/args, refusal flags) alongside **semantic metrics** (faithfulness, LLM-as-a-Judge).

**Q2: What is the most important kind of test case freshers forget in a Golden Dataset?**
> **Negative / unanswerable test cases** (checking that the RAG bot says `"I don't know"` instead of hallucinating) and **regression cases** captured from real production user bugs.

---

[← Previous: Module 13 Cheat Sheet](../13-guardrails-and-ai-security/03-security-cheatsheet.md) | [Next: LLM-as-a-Judge & RAG Metrics →](./02-llm-as-judge-and-rag-metrics.md)
