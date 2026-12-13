[← Previous: Tokens & Context Window](./03-tokens-and-context.md) | [Next: Hallucinations & Cheat Sheet →](./05-hallucination-and-mental-model.md)

# Training, Inference, Parameters & Sampling (`temperature`, `top_p`)

## TL;DR

**Pre-training** teaches an LLM language and world knowledge on trillions of tokens; **Post-training / Fine-tuning** teaches it to follow instructions safely; **Inference** is every live API call you make (weights are frozen — nothing is learned). At inference time, **parameters like `temperature` and `top_p`** shape randomness when sampling the next token.

> **Analogy:** **Pre-training** = general schooling; **Post-training/Fine-tuning** = specialized job onboarding; **Inference** = doing the daily job. **`temperature`** is the creativity dial on the job, not a smartness dial.

---

## Lifecycle: From Raw Text to Live API

```mermaid
flowchart LR
    A["Trillions of Web/Code Tokens"] --> B["1. Pre-training\n(Next-token prediction)"]
    B --> C["Base Model\n(Completes text, doesn't chat)"]
    C --> D["2. Post-Training\n(SFT + RLHF/DPO)"]
    D --> E["Instruct / Chat Model\n(Follows instructions & refuses harm)"]
    E -. "Weights Frozen" .-> F["3. Inference (Your API Calls)\ntemperature, top_p, max_tokens"]
```

### Base Model vs Instruct Model

- **Base Model:** Only trained to continue text. If you ask `"What is the capital of France?"`, it might continue with `"What is the capital of Germany? What is the capital of Italy?"` because it thinks it's completing a quiz document!
- **Instruct / Chat Model:** Post-trained on conversation/instruction pairs so it *answers* your question directly. Almost every API model you use in production is post-trained.

---

## How Sampling Works (`temperature` vs `top_p`)

At every step, the model outputs raw scores (**logits**) for the entire vocabulary (e.g., 100,000+ possible tokens), converts them into probabilities, and picks one token:

1. **`temperature` (`0.0` to `2.0`)**: Scales the probabilities before picking.
   - `0.0` (greedy/near-deterministic): Always picks the highest-probability token. Best for JSON extraction, SQL, classification, and unit tests.
   - `0.2 – 0.4`: Focused coding, RAG Q&A, technical writing.
   - `0.7 – 1.0`: Brainstorming, creative copy, varied conversational replies.
   - `> 1.2`: Usually produces gibberish or broken syntax.
2. **`top_p` (Nucleus Sampling, `0.0` to `1.0`)**: Only considers the smallest set of top tokens whose cumulative probability reaches `p` (e.g., `top_p=0.9` drops the long tail of weird 0.01% tokens).
   - **Best practice:** Tune **`temperature` OR `top_p`**, rarely both aggressively at the same time.

### Python Example: Deterministic Extraction vs Creative Ideation

```python
from openai import OpenAI

client = OpenAI()

# 1. Deterministic config for structured extraction / RAG / code
factual_resp = client.chat.completions.create(
    model="gpt-4o-mini",
    temperature=0.0,
    max_tokens=300,
    messages=[{"role": "user", "content": "Extract order ID from: Order #A-991 shipped."}],
)

# 2. Creative config for marketing / brainstorming
creative_resp = client.chat.completions.create(
    model="gpt-4o-mini",
    temperature=0.9,
    max_tokens=300,
    messages=[{"role": "user", "content": "Give 5 catchy taglines for a coffee app."}],
)
```

---

## Training vs Inference Comparison

| Dimension | Pre-training | Fine-tuning (SFT / LoRA) | Inference |
|---|---|---|---|
| **Who runs it?** | Frontier AI labs | Labs or your ML team | Your backend on every user request |
| **Scale & cost** | Millions of dollars, weeks on GPU clusters | Hundreds to thousands of examples | Cents per million tokens |
| **Weights change?** | Yes (creates weights) | Yes (adapts weights) | **No — completely frozen** |

---

## Common Pitfalls

- **Thinking `temperature=0` guarantees 100% identical outputs:** Floating-point GPU non-determinism (MoE routing, batching) means `temperature=0` is *nearly* deterministic, not mathematically guaranteed across every call. Always validate outputs in code.
- **Lowering temperature to cure hallucinations:** Lowering `temperature` makes the model pick its *most likely* guess consistently — if it doesn't know the fact, it will still confidently repeat the same hallucination!
- **Confusing API usage with training:** Calling an LLM API does not teach the model your data across requests (API providers usually do not train on paid API traffic; check data retention policies).

---

## Hinglish Summary

Model banne ke 3 stages samjho: **Pre-training** mein model internet padh kar language seekhta hai (**Base model**), **Post-training/Fine-tuning** mein usko instructions follow karna aur chat karna sikhaya jata hai (**Instruct model**), aur **Inference** tab hota hai jab tum live API call karte ho — yahan model ke weights frozen hote hain. **`temperature`** output ki randomness control karta hai: coding, RAG, aur JSON extraction ke liye `0.0 - 0.2` rakho, aur creative writing ke liye `0.7 - 0.9`. Yaad rakho: low temperature hallucinations ko fix nahi karta, sirf output consistent banata hai.

---

## Interview Corner

**Q1: Does setting `temperature=0` stop an LLM from hallucinating?**
> No. Temperature only controls sampling randomness. If the highest-probability continuation for an unknown fact is fabricated, `temperature=0` will deterministically pick that fabricated answer every time. To stop hallucinations, you need **grounding (RAG)** and **verification**.

**Q2: What is the difference between `temperature` and `top_p`?**
> `temperature` flattens or sharpens the entire probability distribution across tokens, while `top_p` (nucleus sampling) truncates the low-probability tail and samples only from top tokens whose probabilities sum to `p`.

---

[← Previous: Tokens & Context Window](./03-tokens-and-context.md) | [Next: Hallucinations & Cheat Sheet →](./05-hallucination-and-mental-model.md)
