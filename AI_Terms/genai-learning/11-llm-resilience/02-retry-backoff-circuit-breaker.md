[← Previous: Why LLM Systems Fail](./01-why-llm-systems-fail.md) | [Next: Failover, Fallback & Validation →](./03-failover-fallback-validation.md)

# Retries, Exponential Backoff (+ Jitter) & Circuit Breakers

## TL;DR

Surviving single-provider hiccups requires two complementary patterns:
1. **Retry with Exponential Backoff + Jitter:** Space transient retries (`1s → 2s → 4s` + random delay) so recovering servers aren't slammed simultaneously (**thundering herd**).
2. **Circuit Breaker:** Provider-wide safety switch (`CLOSED → OPEN → HALF-OPEN`) that **fails fast** during outages instead of wasting `30s × 3` retries per user while the vendor is completely down.

> **Analogy:** **Retry + Backoff** is knocking gently with longer pauses (`1s, 2s, 4s`); **Jitter** ensures 500 users don't all knock at the exact same millisecond; **Circuit Breaker** puts a *"Closed for 30s"* sign on the door after 5 straight unanswered knocks so new customers don't stand waiting outside.

---

## Circuit Breaker State Machine

```mermaid
stateDiagram-v2
    [*] --> CLOSED
    CLOSED --> OPEN: "Failures >= threshold (e.g., 5 in a row)"
    OPEN --> HALF_OPEN: "Cooldown elapsed (e.g., 30s)"
    HALF_OPEN --> CLOSED: "Test probe succeeds"
    HALF_OPEN --> OPEN: "Test probe fails"
```

### Retry vs Circuit Breaker (How They Work Together)

| Pattern | Scope | Question It Answers | Prevents |
|---|---|---|---|
| **Retry + Backoff + Jitter** | Single request | *"Was this just a brief network/429 blip?"* | Failed UX on momentary hiccups |
| **Circuit Breaker** | Whole provider | *"Is OpenAI/Groq down right now?"* | Hanging 1,000 user threads waiting on doomed timeouts |

---

## Real Python Example: Exponential Backoff with Jitter + Minimal Circuit Breaker

```python
import random
import time
from typing import Callable, TypeVar

T = TypeVar("T")

def retry_with_backoff(fn: Callable[[], T], max_attempts: int = 3, base_delay: float = 1.0) -> T:
    """Retry transient failures with exponential backoff + full jitter."""
    for attempt in range(1, max_attempts + 1):
        try:
            return fn()
        except TransientLLMError as exc:
            if attempt == max_attempts:
                raise
            # Exponential delay (1s, 2s, 4s...) + random jitter to prevent retry storms
            delay = min(16.0, base_delay * (2 ** (attempt - 1))) + random.uniform(0, 0.5)
            time.sleep(delay)

class SimpleCircuitBreaker:
    def __init__(self, failure_threshold: int = 5, recovery_seconds: float = 30.0):
        self.failure_threshold = failure_threshold
        self.recovery_seconds = recovery_seconds
        self.failures = 0
        self.opened_at: float | None = None

    def allow_request(self) -> bool:
        if self.opened_at is None:
            return True  # CLOSED
        if (time.monotonic() - self.opened_at) >= self.recovery_seconds:
            return True  # HALF-OPEN: allow probe!
        return False     # OPEN: fail fast -> trigger failover immediately

    def record_success(self) -> None:
        self.failures = 0
        self.opened_at = None

    def record_failure(self) -> None:
        self.failures += 1
        if self.failures >= self.failure_threshold:
            self.opened_at = time.monotonic()

class TransientLLMError(Exception):
    pass
```

*(In real Python projects, libraries like **`tenacity`** implement exponential backoff + jitter cleanly with decorators.)*

---

## Common Pitfalls

- **Exponential backoff *without* jitter:** If 200 concurrent requests fail at `12:00:00`, deterministic `2s` backoff slams the provider again at `12:00:02` simultaneously (**thundering herd / retry storm**). Always add random jitter!
- **Too many retries on interactive endpoints:** `4` retries with `1 + 2 + 4 + 8 = 15s` of sleep on top of `20s` timeouts locks users for 35+ seconds. Keep interactive retries short (`1–2` quick retries, then fail over to another provider!).

---

## Hinglish Summary

Momentary glitches (429 ya timeout) handle karne ke liye **Retry with Exponential Backoff + Jitter** lagao — matlab har retry mein wait time double (`1s → 2s → 4s`) plus thoda random delay (**jitter**), taaki saare users ek hi millisecond par provider ko dubara attack na karein (**retry storm**). Lekin agar provider poora down hai, toh **Circuit Breaker** use karo: lagatar 5 failures ke baad circuit **OPEN** ho jata hai aur calls turant fail-fast hokar backup provider par shift ho jaate hain, phir 30s baad ek test probe (**HALF-OPEN**) se check karta hai ki provider theek hua ya nahi.

---

## Interview Corner

**Q1: Why is random "jitter" essential in exponential backoff?**
> Without jitter, hundreds of clients that failed at the exact same moment retry in lockstep (`+1s`, `+2s`, `+4s`), creating synchronized traffic spikes (**thundering herd**) that keep crashing the recovering provider.

**Q2: How does a Circuit Breaker save latency during an outage compared to plain retries?**
> When a provider is completely down, plain retries still burn `timeout × retries` seconds on every incoming user request. Once the circuit trips **OPEN**, requests fail in `<1ms` and route immediately to a backup provider or fallback.

---

[← Previous: Why LLM Systems Fail](./01-why-llm-systems-fail.md) | [Next: Failover, Fallback & Validation →](./03-failover-fallback-validation.md)
