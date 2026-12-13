[← Previous: Retry, Backoff & Circuit Breaker](./02-retry-backoff-circuit-breaker.md) | [Next: Resilient Architecture Cheat Sheet →](./04-resilient-llm-architecture.md)

# Failover, Fallback & Response Validation

## TL;DR

When retries and circuit breakers say a provider is down, **Failover** switches to a backup LLM provider (`OpenAI → Gemini → Groq`) through your abstraction layer. If *all* LLMs fail, **Fallback** degrades gracefully without an LLM (cached answer, deterministic rule, or queued job). Meanwhile, **Response Validation** catches HTTP `200 OK` responses containing invalid JSON or unsafe/empty output.

> **Analogy:** **Failover** is putting on a spare tire (different wheel, still driving); **Fallback** is taking the subway when all tires are flat (degraded plan, still gets the user home); **Validation** is tasting food before serving it.

---

## Failover vs Fallback vs Retry (Clean Distinction)

| Mechanism | What Changes? | Quality Impact | Example |
|---|---|---|---|
| **Retry** | Same provider, again | None (if succeeds) | `gpt-4o-mini` timed out → wait 1s → retry `gpt-4o-mini` |
| **Failover** | **Different LLM provider/model** | Near-identical (watch prompt quirks) | OpenAI circuit open → route to `gemini-2.5-flash` |
| **Fallback** | **No LLM at all** (non-AI plan) | Degraded, 100% available | Return FAQ search snippets / cached response / `"Ticket queued"` |

---

## Real Python Example: Multi-Provider Failover + Pydantic Validation + Fallback

Notice how Module 03's `LLMProvider` abstraction makes failover trivial — and why validation sits *inside* the resilience loop!

```python
import json
from pydantic import BaseModel, ValidationError

class AnswerSchema(BaseModel):
    answer: str
    confidence: float

async def resilient_call(
    providers: list,  # e.g., [OpenAIAdapter(), GeminiAdapter()]
    messages: list[dict],
    cached_fallback: AnswerSchema,
) -> AnswerSchema:
    for provider in providers:
        if not provider.breaker.allow_request():
            continue
        try:
            raw = await provider.generate(messages)  # includes retry_with_backoff inside
            # Response Validation: catch HTTP 200 garbage / broken JSON!
            parsed = AnswerSchema.model_validate_json(raw.text)
            if not parsed.answer.strip():
                raise ValueError("Empty answer")
            provider.breaker.record_success()
            return parsed
        except (ValidationError, ValueError, json.JSONDecodeError):
            # Model error -> try repair or next provider
            continue
        except Exception:
            provider.breaker.record_failure()
            continue

    # Graceful Non-LLM Fallback if ALL providers fail
    return cached_fallback
```

---

## Response Validation Checklist

Never ship raw `response.content` straight to downstream code or users without checking:
1. **`finish_reason == "stop"`** (not truncated at `length` or blocked by `content_filter`).
2. **Schema & Types:** Valid JSON passing Pydantic constraints.
3. **Domain Sanity:** Non-empty string, valid enum value, cited IDs exist in retrieved RAG chunks.
4. **Safety Guardrail:** No leaked system prompt or disallowed PII (Module 13).

---

## Common Pitfalls

- **Assuming prompts behave identically across failover providers:** A prompt tuned tightly for Claude or GPT-4o may output slightly different markdown wrapping on a backup model — test your failover adapters against your eval dataset!
- **Silent failover without alerts:** If Primary OpenAI has been dead for 4 hours and you're silently running on an expensive backup model, ops needs an alert immediately.

---

## Hinglish Summary

**Failover** aur **Fallback** mein clear farq hai: **Failover** matlab ek LLM provider down ho toh doosre LLM provider par switch karna (OpenAI → Gemini, jo Module 03 ke `LLMProvider` abstraction se easy hota hai). **Fallback** matlab jab *saare* LLMs fail ho jayein tab bina LLM ke gracefully kaam chalana (cached reply, static FAQ links, ya request queue karna). Aur yaad rakho: HTTP `200 OK` ka matlab success nahi — har response ko **Pydantic + `finish_reason`** se validate zaroor karo!

---

## Interview Corner

**Q1: What is the difference between Failover and Fallback?**
> **Failover** switches to an alternative LLM provider/model when the primary provider fails or trips its circuit breaker. **Fallback** is a non-LLM degraded response (semantic cache hit, deterministic search links, static template, or async retry queue) used when no LLM is available or safe to use.

**Q2: Why is Response Validation part of resilience rather than just prompt engineering?**
> Because even the best prompt occasionally returns truncated JSON, empty strings, or schema violations under load — resilience requires treating HTTP `200` bad content as a recoverable failure (repair retry, failover, or safe fallback).

---

[← Previous: Retry, Backoff & Circuit Breaker](./02-retry-backoff-circuit-breaker.md) | [Next: Resilient Architecture Cheat Sheet →](./04-resilient-llm-architecture.md)
