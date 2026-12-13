[← Previous: Module 10 Cheat Sheet](../10-multi-agent-systems/04-multi-agent-mental-model.md) | [Next: Retry, Backoff & Circuit Breaker →](./02-retry-backoff-circuit-breaker.md)

# Why LLM Systems Fail: Timeouts, 429s & Model vs System Errors

## TL;DR

Every LLM call crosses the internet to busy, GPU-bound external APIs — making failures normal, not rare. Separate failures into **System Errors** (timeouts, `429` rate limits, `5xx` outages — fixed via infra resilience) and **Model Errors** (`200 OK` returning malformed JSON or hallucinations — fixed via prompts, RAG, and validation). Never retry permanent `400`/`401` errors!

> **Analogy:** Ordering food delivery: sometimes the driver gets stuck in traffic (**timeout**), sometimes the kitchen is slammed (**429 rate limit**), sometimes the restaurant closed early (**503 outage**), and sometimes the food arrives cold/wrong (**model error**).

---

## Error Classification Matrix (Critical Rule)

```mermaid
flowchart TD
    F["LLM Call Failed / Bad Output"] --> T{"Error Type?"}
    T -- "429 Rate Limit / Timeout / 5xx" --> SYS["Transient System Error\n-> Retry with Backoff + Jitter"]
    T -- "400 Bad Request / 401 Auth / 403" --> PERM["Permanent Error\n-> DO NOT Retry! Fix code/key & Alert"]
    T -- "200 OK but Invalid JSON / Hallucination" --> MOD["Model Error\n-> Validate + Retry w/ Feedback or Fallback"]
```

| Error Category | HTTP / Signal | Retryable? | Root Fix |
|---|---|---|---|
| **Rate Limit** | `429 Too Many Requests` (RPM / TPM quota hit) | **Yes** (respect `Retry-After`!) | Exponential backoff + jitter, token bucket queue |
| **Timeout** | Client timer expires (`15–30s` typical) | **Often** (with budget cap) | Streaming (lowers TTFB), smaller prompts, failover |
| **Provider Outage** | `500`, `502`, `503`, `504` | **Yes** (short cap, then failover) | Circuit breaker + multi-provider failover |
| **Client / Auth Bug** | `400`, `401`, `403`, `422` | **NEVER** | Fix API key, schema, or prompt overflow |
| **Model / Content Error** | `200 OK` + broken JSON / empty / ungrounded | **Retry once w/ feedback** | Strict schema mode, RAG grounding, Pydantic check |

---

## Two Types of Rate Limits You Will Hit

Providers don't just limit **RPM (Requests Per Minute)** — they also enforce **TPM (Tokens Per Minute)** and **Concurrency Limits**:
- Sending a 50K-token prompt hits **TPM** even at 5 requests/minute!
- Fanning out 30 parallel LangGraph nodes hits **concurrency/RPM** immediately!

### Quick Python Error Classifier

```python
import httpx

def is_retryable_status(status_code: int) -> bool:
    """Only transient server/rate errors should be retried."""
    return status_code in {408, 429, 500, 502, 503, 504}

def handle_provider_error(exc: Exception) -> str:
    if isinstance(exc, httpx.TimeoutException):
        return "retry_transient"
    if isinstance(exc, httpx.HTTPStatusError):
        return "retry_transient" if is_retryable_status(exc.response.status_code) else "fail_fast_permanent"
    return "fail_fast_permanent"
```

---

## Common Pitfalls

- **Retrying `429` immediately inside a tight `for` loop:** Firing 5 retries in 100ms makes rate-limiting worse and can trigger longer provider cooldown bans.
- **Using infinite or 10-minute default SDK timeouts:** An interactive user won't wait 120 seconds — set tight timeouts (`15–30s`) or stream responses.
- **Confusing HTTP `200` with task success:** An LLM can return `200 OK` with `"I cannot help"` or broken JSON — always validate response content separately.

---

## Hinglish Summary

Har LLM call ek busy GPU server par network request hai, isliye failures normal hain. Do types yaad rakho: **System Errors** (timeout, `429` rate limit, `5xx` outage — inhe backoff + retry / failover se handle karo) aur **Model Errors** (HTTP `200 OK` aaya par JSON toot gaya ya jawab galat hai — inhe schema mode + Pydantic validation se pakdo). Aur golden rule: **`400` ya `401` permanent error kabhi retry mat karo** — sirf `429`, `timeout`, aur `5xx` retry hote hain!

---

## Interview Corner

**Q1: Explain the difference between a System Error and a Model Error in LLM apps.**
> A **System Error** is an infrastructure failure where the API call fails to deliver a valid response (network timeout, HTTP `429`, `5xx`), solved with retries, backoff, circuit breakers, and failover. A **Model Error** returns HTTP `200`, but the generated content violates structure or grounding, solved via schema enforcement, RAG, validation, and targeted repair prompts.

**Q2: Why shouldn't you retry an HTTP `400 Bad Request` or `401 Unauthorized`?**
> Those are deterministic permanent failures (invalid parameters, oversized context, or bad API key). Retrying them wastes time and compute without any chance of succeeding unless the payload or credentials change.

---

[← Previous: Module 10 Cheat Sheet](../10-multi-agent-systems/04-multi-agent-mental-model.md) | [Next: Retry, Backoff & Circuit Breaker →](./02-retry-backoff-circuit-breaker.md)
