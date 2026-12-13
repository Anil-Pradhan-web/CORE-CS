[← Previous: Message Roles & Statelessness](./02-message-roles-and-statelessness.md) | [Next: Provider Abstraction Cheat Sheet →](./04-provider-abstraction-mental-model.md)

# Model Tiers, Cost Math, Streaming, Async, Prompt Caching & Batch APIs

## TL;DR

Production LLM integration balances **Quality, Latency, and Cost**. Use **Async I/O** so slow network calls don't block your server, **Streaming (SSE)** to slash perceived latency (**TTFT**), **Prompt Caching** to cut repeated prefix costs by 50–90%, and **Batch APIs** for 50%-off offline background jobs.

> **Analogy:** **Non-streaming** is waiting 5 seconds for a full bucket of water; **Streaming** is opening the tap so water flows right away. **Prompt Caching** is keeping your giant restaurant menu pre-printed on the table instead of re-reading it from scratch for every single customer.

---

## Latency Metrics: TTFT vs TPOT

- **TTFT (Time To First Token):** How long before the user sees the *first* word (matters hugely for chat UX; target `< 500–800ms`).
- **TPOT (Time Per Output Token) / TPS:** Generation speed after the first token arrives (e.g., 60–150 tokens/sec).
- **Important Myth:** Streaming does **not** make total generation faster — it cuts **TTFT**, making UX feel responsive while total completion time stays roughly the same.

---

## Async + Streaming in Python (`AsyncOpenAI`)

LLM calls are **I/O-bound** (waiting on provider GPUs over HTTPS). In FastAPI, synchronous `OpenAI()` inside an `async def` route blocks the entire event loop! Always use `AsyncOpenAI()` for async backends.

```python
import asyncio
from openai import AsyncOpenAI

client = AsyncOpenAI()

async def stream_answer(prompt: str) -> None:
    stream = await client.chat.completions.create(
        model="gpt-4o-mini",
        messages=[{"role": "user", "content": prompt}],
        stream=True,
        stream_options={"include_usage": True},  # get token usage on final chunk!
    )
    async for chunk in stream:
        if chunk.choices and chunk.choices[0].delta.content:
            print(chunk.choices[0].delta.content, end="", flush=True)
        if chunk.usage:
            print(f"\n[Usage] in={chunk.usage.prompt_tokens}, out={chunk.usage.completion_tokens}")

# asyncio.run(stream_answer("Explain async I/O in 2 lines."))
```

---

## Two Huge Cost-Cutting Features Freshers Should Know

### 1. Prompt Caching (Prefix Caching)
When your requests share a large static prefix (a 3,000-token system prompt + tool schemas + fixed reference docs), providers cache the attention KV states for that prefix:
- **Savings:** Typically **50%–90% cheaper** on cached input tokens + much lower TTFT.
- **Golden Rule:** Always put **static content first** (System prompt, Tools, Static Knowledge) and **dynamic content last** (user query, timestamp, volatile RAG chunks). Putting `Current time: 12:04:01` at line 1 of your system prompt *destroys* cache hits!

### 2. Batch APIs (Offline Processing)
If you need to classify 50,000 support tickets or run nightly evals and don't need an instant reply (24-hour SLA):
- Submit a JSONL file to the **Batch API** → typically **50% cheaper** with separate, higher rate limits.

---

## Model Tiering Strategy

| Tier | Examples | Cost & Speed | When to Use |
|---|---|---|---|
| **Small / Fast** | `gpt-4o-mini`, `gemini-2.5-flash`, `claude-haiku` | Very cheap, lowest latency | Routing, classification, JSON extraction, simple RAG |
| **Flagship** | `gpt-4o`, `claude-sonnet`, `gemini-2.5-pro` | Medium-high cost | Complex code gen, subtle synthesis, multi-tool agents |
| **Reasoning** | `o3`/`o4-mini`, thinking models | Highest latency & output token cost | Hard debugging, math, multi-constraint planning |

---

## Common Pitfalls

- **Streaming structured JSON blindly to the frontend:** Partial JSON breaks parsers; buffer until complete or use incremental partial-JSON parsers only if the UI requires live field rendering.
- **Forgetting `stream_options={"include_usage": True}`:** Without it, streaming responses don't report token usage, breaking your cost tracking!
- **Putting dynamic variables at the start of the System Prompt:** Breaks prefix prompt caching on every request.

---

## Hinglish Summary

Backend mein LLM call ek slow **I/O task** hai — isliye FastAPI mein hamesha `AsyncOpenAI` use karo taaki baaki users block na hon. Live chat UI mein **Streaming** lagao taaki user ko pehla word turant dikhe (**TTFT** kam ho). Cost bachane ke 3 pro tareeke yaad rakho: **1) Model tiering** (simple kaam mini/flash model se, mushkil kaam flagship se), **2) Prompt Caching** (static system prompt/tools hamesha upar rakho, timestamp jaisi dynamic cheez niche), aur **3) Batch API** (overnight bulk jobs ke liye ~50% sasta).

---

## Interview Corner

**Q1: Does streaming reduce total LLM execution time or cost?**
> No — total generation time and token cost stay virtually identical. Streaming only reduces **Time To First Token (TTFT)** so users read the beginning immediately instead of waiting for the full response.

**Q2: How do you structure prompts to maximize Prompt Caching hits?**
> Keep a **strictly identical static prefix** at the top (`system` instructions + tool schemas + shared docs) and push anything request-specific (timestamps, user IDs, live RAG chunks, user query) to the bottom.

---

[← Previous: Message Roles & Statelessness](./02-message-roles-and-statelessness.md) | [Next: Provider Abstraction Cheat Sheet →](./04-provider-abstraction-mental-model.md)
