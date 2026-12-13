[← Previous: Tracing, Caching & Cost Optimization](../14-llm-evals-and-observability/03-tracing-caching-cost-optimization.md) | [Next: Quantization, Local LLMs & SLMs →](./02-quantization-local-llms-and-slms.md)

# Fine-Tuning Explained: SFT, RLHF / DPO & LoRA / QLoRA

## TL;DR

You don't need to train an LLM from scratch to customize weights. **Fine-tuning** takes an already pre-trained model and adapts it: **SFT (Supervised Fine-Tuning)** teaches task format/style on `(input, ideal_output)` pairs; **RLHF / DPO** aligns tone and helpfulness using preference pairs (`chosen` vs `rejected`); and **LoRA / QLoRA** freezes 99% of weights while training tiny low-rank adapter matrices — cutting GPU memory from 100GB+ down to a single consumer GPU!

> **Analogy:** **Full Fine-Tuning** rebuilds the entire car engine; **LoRA** bolts on a lightweight tuning chip without touching original engine parts — cheap to train, easy to swap per task!

---

## Where SFT and Preference Tuning Fit

```mermaid
flowchart LR
    B["Base Model\n(Next-token predictor)"] --> SFT["1. SFT (Supervised Fine-Tuning)\nTrain on curated (prompt -> ideal response) pairs"]
    SFT --> AL["2. Alignment (RLHF / DPO)\nTeach model to prefer helpful/safe replies\nover bad/unsafe ones"]
    AL --> FT["Domain-Specialized\nInstruct Model"]
```

| Stage | Dataset Format | What It Teaches |
|---|---|---|
| **SFT** | `{"messages": [user, ideal_assistant]}` | Format, tone, JSON structure, niche domain jargon, tool syntax |
| **RLHF / PPO** | Human preference ranking + Reward Model | Harmlessness, helpfulness, refusing unsafe requests |
| **DPO (Direct Preference Optimization)** | `(prompt, chosen_reply, rejected_reply)` | Same alignment goal as RLHF, simpler & stabler (no separate reward model!) |

---

## How LoRA & QLoRA Make Fine-Tuning Accessible

Full fine-tuning updates *every* billion-parameter weight ($W$), requiring massive multi-GPU VRAM for weights + gradients + optimizer states.

- **LoRA (Low-Rank Adaptation):** Freezes the huge pre-trained matrix $W$ ($4096 \times 4096$) and injects two tiny trainable matrices $A \times B$ (e.g., rank $r=16$: $4096 \times 16$ and $16 \times 4096$) — often training `< 1%` of parameters!
- **QLoRA (Quantized LoRA):** Loads the frozen base weights in **4-bit precision (NF4)** while training 16-bit LoRA adapters — letting you fine-tune a 7B–8B parameter model on a single 16GB–24GB GPU (or free Colab/T4 for smaller models)!

### Conceptual LoRA Config (`peft` Style in Python)

```python
# Conceptual Hugging Face PEFT LoRA setup (requires transformers + peft)
from peft import LoraConfig, TaskType

lora_config = LoraConfig(
    task_type=TaskType.CAUSAL_LM,
    r=16,              # Rank of adapter matrices (typical: 8, 16, 32)
    lora_alpha=32,     # Scaling factor (often 2 * r)
    lora_dropout=0.05,
    target_modules=["q_proj", "v_proj", "k_proj", "o_proj"],
)
```

---

## Common Pitfalls

- **Fine-tuning on messy or tiny unverified data:** 500 clean, hand-verified `(input, output)` examples consistently crush 50,000 noisy auto-generated rows.
- **Catastrophic Forgetting:** Over-training on one narrow JSON task can degrade the model's general English/reasoning ability unless you mix in general instruction data or use LoRA.

---

## Hinglish Summary

**Fine-tuning** matlab pre-trained model ke weights ko thoda aur train karke specific style, format, ya domain behavior sikhana. **SFT** `(input -> ideal_output)` examples par train karta hai; **RLHF / DPO** model ko pasandida vs kharab jawab (`chosen` vs `rejected`) dikha kar align karta hai. Full fine-tuning bahut mehengi hoti hai, isliye industry mein **LoRA / QLoRA** use hota hai — jisme 99% model frozen rehta hai aur sirf chhote adapter layers train hote hain (even single GPU par!). Yaad rakho: 500 clean examples > 50,000 kachra examples.

---

## Interview Corner

**Q1: Why is LoRA much cheaper than Full Fine-Tuning?**
> Full fine-tuning updates all model weights and stores optimizer states for billions of parameters in VRAM. **LoRA** freezes the base model weights and trains tiny low-rank adapter matrices (`<1%` of parameters), drastically cutting GPU memory, training cost, and storage (each task only saves a small adapter file).

**Q2: What is the difference between SFT and DPO?**
> **SFT** learns by imitating a single gold-standard target completion per prompt. **DPO (Direct Preference Optimization)** learns from contrastive pairs `(chosen, rejected)`, optimizing the model to increase the probability of preferred responses over dispreferred ones without needing RLHF's separate reward model.

---

[← Previous: Tracing, Caching & Cost Optimization](../14-llm-evals-and-observability/03-tracing-caching-cost-optimization.md) | [Next: Quantization, Local LLMs & SLMs →](./02-quantization-local-llms-and-slms.md)
