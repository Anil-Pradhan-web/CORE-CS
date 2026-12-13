[← Previous: AI, ML, DL & Transformers](./01-ai-ml-dl-to-transformer.md) | [Next: Tokens & Context Window →](./03-tokens-and-context.md)

# What is an LLM? (Plus Reasoning & Multimodal Models)

## TL;DR

A **Large Language Model (LLM)** is a Transformer with billions of learned parameters trained on massive corpora of text and code to predict the next token. Modern LLMs have evolved beyond plain text chat into **Multimodal models** (text + images + audio + PDFs) and **Reasoning models** (spending extra "thinking tokens" before answering).

> **Analogy:** An LLM is like an ultra-well-read autocomplete engine that writes one piece at a time by re-reading everything written so far — except modern versions can also *look at images* and *scratch out rough work on a notepad* before giving the final answer.

---

## Generative AI vs LLM

Freshers frequently mix these up in interviews:

| Term | Scope | Examples |
|---|---|---|
| **Generative AI** | Umbrella field — models that *create* new content (text, images, video, audio, code) | Midjourney, Sora, ElevenLabs, GPT, Gemini |
| **LLM** | The **text/code-centric** branch of Generative AI (now often multimodal too) | GPT-4o, Claude Sonnet, Gemini 2.5, Llama 3 |
| **Discriminative ML** | Models that *classify* or *score* existing inputs instead of generating content | Spam classifier, sentiment scorer |

---

## The Autoregressive Generation Loop

An LLM does **not** produce an entire paragraph in one shot. It runs a loop, generating **one token per forward pass**, appending that token to the input, and predicting again until it hits a stop token (`<eos>` / `stop`) or `max_tokens`.

```mermaid
flowchart LR
    A["Input Prompt:\n'Capital of India is'"] --> B["Transformer Forward Pass"]
    B --> C["Next-Token Probabilities\n'New': 0.88, 'Delhi': 0.09"]
    C --> D["Sample 1 Token: ' New'"]
    D --> E{"Stop token or\nmax_tokens?"}
    E -- "No (append & repeat)" --> A
    E -- "Yes" --> F["Final Output:\n'New Delhi.'"]
```

Notice why **longer answers take longer**: generating 500 output tokens requires running the model loop 500 times! (Wait-time per output token is why streaming exists.)

---

## Modern Model Types You Must Know (2025–2026)

As a fresher, you will encounter **three distinct model flavors** in APIs:

| Model Type | How It Works | Best For | Watch Out For |
|---|---|---|---|
| **Standard Chat / Instruct LLM** | Fast single-pass prediction per output token | Chatbots, summarization, RAG Q&A, extraction | Can rush complex multi-step logic or math |
| **Reasoning / Thinking Model** | Allocates hidden *test-time compute* (internal Chain-of-Thought tokens) before answering | Complex coding, debugging, math, multi-constraint planning | Higher latency & cost (you pay for thinking tokens!) |
| **Multimodal Model** | Converts text, images, audio, or PDFs into shared token embeddings | Invoice OCR, UI screenshot debugging, chart analysis | Image/video inputs consume lots of tokens |

### Quick Rule on Choosing a Model

```python
def pick_model_tier(task_type: str) -> str:
    if task_type in {"classification", "simple_extraction", "routing"}:
        return "fast_small_model"     # e.g., mini/flash tier -> cheap & low latency
    if task_type in {"architecture_design", "hard_debugging", "math_proof"}:
        return "reasoning_model"      # higher latency, deeper step-by-step thought
    return "standard_flagship_model"  # general RAG, coding, balanced tool use
```

---

## LLM vs Search Engine

| Aspect | Search Engine (Google) | LLM |
|---|---|---|
| **How it answers** | Indexes live pages and returns links/snippets | Generates brand-new text from learned weights |
| **Freshness** | Real-time (crawls web continuously) | Frozen at **knowledge cutoff** (unless given tools/RAG) |
| **Failure mode** | "No results found" | Confident wrong answer (**hallucination**) |

---

## Common Pitfalls

- **Using a Reasoning model for simple classification:** Paying 5–10x latency for a yes/no ticket router kills UX. Use fast small models for simple tasks.
- **Assuming LLMs have a built-in factual database:** Facts are compressed fuzzily inside neural weights, not stored verbatim — exact IDs, recent prices, and private docs require **RAG or Tool Calling**.
- **Forgetting output tokens drive latency:** 10,000 input tokens + 50 output tokens is often much faster than 500 input tokens + 2,000 output tokens because input is processed in parallel (*prefill*), while output is sequential (*decode*).

---

## Hinglish Summary

**LLM** ek bahut bada Transformer hai jo token-by-token agla word predict karke text generate karta hai. **Generative AI** bada umbrella hai (images, audio, video, text sab), jabki LLM specifically language/text/code models hote hain. Aajkal 3 types ke models aate hain: **Standard Instruct** (fast daily tasks), **Reasoning models** (answer dene se pehle rough work/thinking karte hain — coding/math ke liye mast, par slow aur mehenga), aur **Multimodal models** (text ke saath image/PDF/audio bhi samajhte hain).

---

## Interview Corner

**Q1: Why does generating 500 output tokens take much longer than sending 500 input tokens?**
> Input tokens are processed in parallel in one **prefill** step. Output tokens are generated **autoregressively** — one token per forward pass — because token `N+1` depends on token `N`.

**Q2: When should you avoid a reasoning/thinking model?**
> In latency-sensitive flows (live voice/chat UIs, autocomplete) or simple tasks like JSON extraction, classification, and basic summarization where a fast non-reasoning model gives the same accuracy at lower cost.

---

[← Previous: AI, ML, DL & Transformers](./01-ai-ml-dl-to-transformer.md) | [Next: Tokens & Context Window →](./03-tokens-and-context.md)
