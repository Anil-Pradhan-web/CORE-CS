[← Previous: What is an LLM?](./02-what-is-an-llm.md) | [Next: Training, Inference & Sampling →](./04-training-inference-temperature.md)

# Tokens & Context Window

## TL;DR

LLMs do not read words — they read **tokens** (sub-word pieces converted into integer IDs). The **Context Window** is the hard cap on total tokens (`input + output`) a model can see in a single request. Everything — system prompt, chat history, retrieved RAG chunks, tool schemas, and the model's reply — shares that same budget.

> **Analogy:** **Tokens** are Lego bricks; the **Tokenizer** breaks English/code into bricks; the **Context Window** is the table size. Anything overflowing the table falls off — the model cannot see it at all.

---

## How Tokenization Works

Sub-word tokenizers (like **BPE — Byte Pair Encoding**) keep common words as 1 token and split rare/long words or code symbols into smaller chunks:

- `"hello"` → `1` token
- `"unbelievable"` → `3` tokens (`"un"`, `"believ"`, `"able"`)
- **Rule of thumb (English):** `1 token ≈ 4 characters ≈ 0.75 words` (`100 tokens ≈ 75 words`).
- **Trap for Indian/non-English languages & JSON:** Hindi/Devanagari or dense JSON punctuation can consume **2x–4x more tokens** per word than plain English!

### Real Python Example: Counting Tokens Before Calling an API

Never guess token size with `len(text.split())` in production — use the tokenizer (`tiktoken` for OpenAI-style models, or the provider's `count_tokens` endpoint):

```python
import tiktoken

enc = tiktoken.get_encoding("cl100k_base")

texts = [
    "Hello world",
    "unbelievable tokenization",
    "नमस्ते दुनिया",  # Non-ASCII uses significantly more tokens
]

for text in texts:
    token_ids = enc.encode(text)
    decoded_pieces = [enc.decode([tid]) for tid in token_ids]
    print(f"{text!r} -> {len(token_ids)} tokens: {decoded_pieces}")
```

---

## Context Window Layout & Cost Impact

Every single API call pays for (and fits inside) the combined context:

```mermaid
flowchart LR
    subgraph Window["Context Window (e.g., 128K tokens max)"]
        direction LR
        S["System Prompt\n+ Tool Schemas"] --> H["Chat History\n(Trimmed/Summarized)"]
        H --> R["Retrieved Docs\n(RAG Chunks)"]
        R --> U["Current User Query"]
        U --> O["Generated Output\n(max_tokens)"]
    end
```

### Important Context Limits You Hit in Production

1. **Context Overflow (`400 Bad Request`):** If `input_tokens + max_tokens > model_context_limit`, the API throws an error (or silently truncates old messages if your code forgets to trim).
2. **"Lost in the Middle" Effect:** Models recall instructions/facts at the **start** and **end** of a massive prompt far better than details buried in the middle of a 100K-token dump.
3. **Quadratic Cost/Latency Scaling (and KV Cache):** Larger context means higher latency, higher API bills (output tokens typically cost 3x–5x more than input tokens), and more noise for attention to wade through.

---

## Token vs Embedding (Top Fresher Confusion)

| Concept | What Is It? | Produced By | Used For |
|---|---|---|---|
| **Token** | A piece of text mapped to an integer ID (e.g., `15496`) | **Tokenizer** (deterministic split) | Feeding text into/out of an LLM & billing |
| **Embedding** | A dense float vector representing *semantic meaning* (e.g., 1536 numbers) | **Embedding model** (neural network) | Semantic search, similarity, RAG retrieval |

---

## Production Token Budgeting Tips

- **Always set `max_tokens`** on API calls so runaway generation cannot exhaust your budget or stall a worker.
- **Trim or summarize chat history** instead of sending all 100 previous turns on every turn.
- **Place critical instructions at the top (System) or very end**, and keep retrieved RAG chunks focused (`top_k` = 3–8) rather than stuffing 50 pages into a giant window.

---

## Hinglish Summary

LLM words nahi balki **tokens** padhta hai (chhote sub-word pieces — roughly 1 token ≈ 0.75 English words, par Hindi/JSON mein zyada tokens lagte hain). **Context window** ek API call ki maximum memory limit hai jisme **system prompt + chat history + RAG chunks + user question + output** sab milakar fit hona chahiye. Agar context bahut lamba bhej doge toh cost badhegi, latency badhegi, aur **"Lost in the Middle"** problem ki wajah se model beech ka data miss kar sakta hai.

---

## Interview Corner

**Q1: If a model has a 128K or 1M context window, why do we still need RAG instead of pasting entire PDFs?**
> First, **cost & latency**: paying for 200K input tokens on every user question is expensive and slow. Second, **accuracy**: "Lost in the Middle" degrades recall when irrelevant noise crowds the context. Third, **scale**: company knowledge bases often have millions of tokens.

**Q2: What is the difference between a token and an embedding?**
> A **token** is a discrete text chunk (input/output unit created by a tokenizer); an **embedding** is a high-dimensional numeric vector capturing semantic meaning, created by an embedding model for similarity search.

---

[← Previous: What is an LLM?](./02-what-is-an-llm.md) | [Next: Training, Inference & Sampling →](./04-training-inference-temperature.md)
