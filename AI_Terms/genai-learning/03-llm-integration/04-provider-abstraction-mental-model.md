[← Previous: Cost, Streaming, Async & Caching](./03-model-cost-streaming-async.md) | [Next: Embeddings & Why Keyword Search Fails →](../04-semantic-search/01-why-keyword-search-fails-and-embeddings.md)

# Provider Abstraction & Module 03 Cheat Sheet

## TL;DR

**Provider Abstraction** wraps vendor SDKs (OpenAI, Gemini, Anthropic, Groq) behind one internal `LLMService` interface (Adapter pattern) or a unified gateway (LiteLLM / OpenRouter). Your RAG/Agent code talks only to your interface — making provider swaps, A/B testing, mocking in tests, and outage **failover** one config change instead of a codebase rewrite.

> **Analogy:** Like a universal travel power adapter (or the Repository pattern in backend DBs): your application plugs into one consistent socket while adapters translate to each vendor's plug.

---

## Architecture: Decoupling App Logic from Vendors

```mermaid
flowchart TD
    App["RAG / Agents / Business Logic"] --> Interface["LLMProvider Protocol\ncomplete(messages, model, schema) -> LLMResponse"]
    Interface --> A1["OpenAIAdapter"]
    Interface --> A2["GeminiAdapter"]
    Interface --> A3["MockTestAdapter\n(Free deterministic unit tests!)"]
```

---

## Real Python Interface + Adapters

```python
from dataclasses import dataclass
from typing import Protocol

@dataclass
class LLMResponse:
    text: str
    input_tokens: int
    output_tokens: int
    provider: str

class LLMProvider(Protocol):
    async def generate(self, messages: list[dict], temperature: float = 0.0) -> LLMResponse:
        ...

class OpenAIAdapter:
    def __init__(self, client, model: str = "gpt-4o-mini"):
        self.client = client
        self.model = model

    async def generate(self, messages: list[dict], temperature: float = 0.0) -> LLMResponse:
        res = await self.client.chat.completions.create(
            model=self.model, messages=messages, temperature=temperature
        )
        return LLMResponse(
            text=res.choices[0].message.content or "",
            input_tokens=res.usage.prompt_tokens,
            output_tokens=res.usage.completion_tokens,
            provider="openai",
        )

class MockTestAdapter:
    async def generate(self, messages: list[dict], temperature: float = 0.0) -> LLMResponse:
        return LLMResponse(text='{"status": "ok"}', input_tokens=10, output_tokens=5, provider="mock")
```

### Build Your Own Adapter vs Gateway (LiteLLM / OpenRouter)

| Approach | Pros | Cons | Best When |
|---|---|---|---|
| **Custom `LLMProvider` class** | Zero lock-in, exact control over retries/telemetry | You maintain each SDK mapping | Small/medium Python backends wanting clean architecture |
| **Gateway (LiteLLM / OpenRouter)** | 100+ models behind one OpenAI-compatible API | Extra dependency / proxy hop | Rapid experimentation, multi-vendor fallback out of the box |

---

## Module 03 Integration Checklist

- [ ] API keys live exclusively on the backend (never in browser/mobile code).
- [ ] Every call sets explicit `timeout` and `max_tokens`.
- [ ] `finish_reason` and `usage` are inspected and logged on every call.
- [ ] Chat history trims older turns while pinning the `system` message.
- [ ] Async client (`AsyncOpenAI`) + SSE streaming used for concurrent user-facing routes.
- [ ] Static prompt prefix sits at the top to benefit from Prompt Caching.
- [ ] Business logic depends on an `LLMProvider` interface, not raw vendor SDKs.

---

## Hinglish Summary

Kabhi bhi poori app mein directly `openai.chat...` hardcode mat karo — ek common **`LLMProvider` interface (Adapter pattern)** banao jiske piche OpenAI, Gemini, Anthropic ya test ke liye `MockAdapter` lag sake. Isse 3 bade fayde milte hain: **1)** Ek vendor down ho toh config badal kar turant **failover** kar sakte ho, **2)** Unit tests bina paise kharch kiye mock adapter par chalte hain, aur **3)** Cost/model compare karna easy ho jata hai.

---

## Mini Practice Challenge

Take `OpenAIAdapter` above and write a second `GeminiAdapter` (or `MockFailingAdapter`) implementing the exact same `LLMProvider` protocol, then write a helper `generate_with_fallback(providers: list[LLMProvider], messages)` that tries Provider 1 and cleanly falls back to Provider 2 if Provider 1 raises a timeout/5xx error.

---

[← Previous: Cost, Streaming, Async & Caching](./03-model-cost-streaming-async.md) | [Next: Embeddings & Why Keyword Search Fails →](../04-semantic-search/01-why-keyword-search-fails-and-embeddings.md)
