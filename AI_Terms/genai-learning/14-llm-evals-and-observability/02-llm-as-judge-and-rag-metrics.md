[← Previous: Why Evals & Golden Datasets](./01-why-evals-and-golden-datasets.md) | [Next: Tracing, Caching & Cost Optimization →](./03-tracing-caching-cost-optimization.md)

# LLM-as-a-Judge & RAG Evaluation Metrics (RAGAS)

## TL;DR

When deterministic checks aren't enough to judge prose quality or faithfulness, use **LLM-as-a-Judge** (a strong model grading outputs against a crisp rubric with structured reasons). For RAG systems specifically, separate **Retrieval Quality** (**Context Precision & Context Recall**) from **Generation Quality** (**Faithfulness & Answer Relevance**) — the classic **RAGAS** framework!

> **Analogy:** Grading an open-book essay exam requires checking two separate questions: (1) Did the student pull the right textbook pages (**Retrieval**)? (2) Did their written essay stick faithfully to those pages without making things up (**Generation**)?

---

## The 4 Core RAG Evaluation Metrics (RAGAS Triad + Recall)

```mermaid
flowchart LR
    Q["Question"] -->|"1. Context Precision &\n2. Context Recall"| RET["Retrieved Chunks"]
    RET -->|"3. Faithfulness\n(Zero Hallucination?)"| ANS["Generated Answer"]
    Q -->|"4. Answer Relevance\n(Actually answered Q?)"| ANS
```

| Metric | Layer | What It Measures | Low Score Means... |
|---|---|---|---|
| **Context Precision** | Retrieval | Are the top-ranked retrieved chunks actually relevant (not buried under noise)? | Poor ranking / need **Re-ranker** or smaller `top_k` |
| **Context Recall** | Retrieval | Did retrieval fetch *all* pieces needed compared to the ground-truth answer? | **Retrieval miss** / bad chunking / need **Hybrid Search** |
| **Faithfulness (Groundedness)** | Generation | Is every claim in the answer supported by retrieved chunks (no hallucination)? | Model ignored context & improvised! |
| **Answer Relevance** | Generation | Does the answer directly address the user's question without rambling? | Weak prompt instructions or wrong focus |

---

## Real Python Example: Structured LLM-as-a-Judge (Faithfulness Grader)

Always make the judge output **reasoning BEFORE the score** (Chain-of-Thought grading) using a **binary (`PASS`/`FAIL`) or small `1–3` rubric** rather than arbitrary `1–100` numbers!

```python
from typing import Literal
from openai import OpenAI
from pydantic import BaseModel

class FaithfulnessVerdict(BaseModel):
    unsupported_claims: list[str]
    reasoning: str
    verdict: Literal["FAITHFUL", "HALLUCINATED"]

client = OpenAI()

def judge_faithfulness(context: str, answer: str) -> FaithfulnessVerdict:
    resp = client.beta.chat.completions.parse(
        model="gpt-4o",  # Use a strong judge model!
        temperature=0.0,
        messages=[
            {
                "role": "system",
                "content": (
                    "You are a strict factual auditor. Compare <answer> against <context>. "
                    "List any claim in <answer> that is NOT explicitly supported by <context>. "
                    "If any unsupported claim exists, verdict must be HALLUCINATED."
                ),
            },
            {
                "role": "user",
                "content": f"<context>\n{context}\n</context>\n\n<answer>\n{answer}\n</answer>",
            },
        ],
        response_format=FaithfulnessVerdict,
    )
    return resp.choices[0].message.parsed
```

---

## Common Pitfalls in LLM-as-a-Judge

- **Verbose / Position Bias:** Judges often prefer *longer* answers or whichever option appears first (`A vs B`) unless instructed to ignore length and randomize order during pairwise A/B tests.
- **Using a weak model to judge a smart model:** Don't grade GPT-4o answers with a tiny 3B model. Use a stronger (or same-tier) model calibrated against 20 human-labeled examples!
- **Scoring `1–10` without rubrics:** A `7/10` means different things every run. Binary `PASS/FAIL` or `1–3` anchored rubrics yield much higher agreement with human reviewers.

---

## Hinglish Summary

RAG ko properly evaluate karne ke liye retrieval aur generation ko alag measure karo (**RAGAS metrics**): Retrieval ke liye **Context Precision** (kya top chunks sach mein kaam ke hain?) aur **Context Recall** (kya zaroori info fetch hui?); Generation ke liye **Faithfulness** (kya LLM ne sirf context se bola ya hallucinate kiya?) aur **Answer Relevance** (kya sawal ka seedha jawab diya?). Iske liye **LLM-as-a-Judge** use hota hai — hamesha strong judge model lo, `reasoning` pehle likhwao, aur `1–100` ke bajay crisp `PASS/FAIL` ya `1–3` rubric use karo!

---

## Interview Corner

**Q1: Name the 4 classic RAG evaluation metrics and split them into Retrieval vs Generation.**
> **Retrieval:** **Context Precision** (signal-to-noise in retrieved chunks) and **Context Recall** (did we retrieve all evidence required for the ground-truth answer). **Generation:** **Faithfulness** (claims stay strictly grounded in retrieved context) and **Answer Relevance** (answer directly addresses the question).

**Q2: How do you make an LLM-as-a-Judge evaluator reliable and consistent?**
> Require step-by-step `reasoning` *before* the verdict field, use **binary (`PASS/FAIL`) or narrow `1–3` anchored rubrics** instead of `1–10` scales, calibrate against a human-labeled subset, and randomize order in pairwise A/B comparisons to avoid position bias.

---

[← Previous: Why Evals & Golden Datasets](./01-why-evals-and-golden-datasets.md) | [Next: Tracing, Caching & Cost Optimization →](./03-tracing-caching-cost-optimization.md)
