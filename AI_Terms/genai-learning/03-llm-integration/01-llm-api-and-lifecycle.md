[← Previous: Module 02 Cheat Sheet](../02-prompt-engineering/04-prompt-engineering-mental-model.md) | [Next: Message Roles & Statelessness →](./02-message-roles-and-statelessness.md)

# LLM APIs & the Request–Response Lifecycle

## TL;DR

Calling an LLM in software means sending an authenticated HTTPS `POST` request from your **backend** (never the browser) containing `model`, `messages`, and generation settings, and receiving generated text plus crucial metadata (`usage` and `finish_reason`).

> **Analogy:** Calling an LLM API is like calling any external microservice (Stripe/Twilio) — except latency is measured in seconds, billing is per token, and every response must be validated because the output is non-deterministic.

---

## Architecture: Why Your Backend Must Proxy Every Call

Never expose LLM API keys in frontend JS/mobile apps — anyone can extract the key from DevTools and burn your quota in minutes. Always route `Client → Your Backend (FastAPI/Node) → LLM Provider`.

```mermaid
sequenceDiagram
    participant U as Frontend UI
    participant B as Backend API (FastAPI)
    participant P as LLM Provider (GPUs)

    U->>B: POST /chat {message} (User JWT auth)
    Note over B: Auth check, rate limit, inject system prompt & API key
    B->>P: POST /v1/chat/completions (Authorization: Bearer SK_...)
    P-->>B: 200 OK {choices, usage, finish_reason}
    Note over B: Log tokens/cost, validate output
    B-->>U: JSON / SSE Stream
```

---

## Real Python Request & Response Inspection

Always inspect **`finish_reason`** and **`usage`** — checking only `response.choices[0].message.content` hides silent truncation!

```python
import os
from openai import OpenAI

client = OpenAI(api_key=os.environ["OPENAI_API_KEY"], timeout=30.0)

response = client.chat.completions.create(
    model="gpt-4o-mini",
    temperature=0.2,
    max_tokens=200,
    messages=[
        {"role": "system", "content": "Answer in one concise sentence."},
        {"role": "user", "content": "Why do HTTP 429 errors happen?"},
    ],
)

choice = response.choices[0]
print("Answer:", choice.message.content)
print("Finish reason:", choice.finish_reason)  # "stop" | "length" | "tool_calls" | "content_filter"
print("Tokens used:", response.usage.prompt_tokens, "in /", response.usage.completion_tokens, "out")
```

### What `finish_reason` Values Mean for Your Code

| `finish_reason` | Meaning | What Your App Must Do |
|---|---|---|
| `stop` | Model finished naturally | Proceed to parse/return answer |
| `length` | Hit `max_tokens` (truncated mid-sentence or mid-JSON!) | Increase `max_tokens`, trim prompt, or warn user |
| `tool_calls` | Model paused to request a function/tool execution | Validate & execute tool, send result back |
| `content_filter` | Safety filter blocked generation | Return safe fallback message |

---

## Normal REST API vs LLM API

| Dimension | Typical CRUD REST API | LLM API |
|---|---|---|
| **Response shape** | Deterministic schema from DB | Probabilistic text / JSON |
| **Latency** | 10–100 ms | 0.5–15+ seconds |
| **Failure modes** | HTTP 4xx / 5xx | HTTP 4xx/5xx + slow stream + *valid HTTP 200 with bad content* |
| **Cost driver** | Compute/DB per request | Per input + output token |

---

## Common Pitfalls

- **Ignoring `finish_reason == "length"`:** If a JSON response cuts off at `max_tokens`, `json.loads()` fails. Always verify `finish_reason == "stop"` before parsing JSON.
- **No HTTP timeout:** Default SDK timeouts can exceed 60–600 seconds, tying up FastAPI/Gunicorn workers. Always set an explicit request timeout (e.g., `15–30s`).
- **Storing API keys in `.env` committed to Git:** Keep secrets in environment variables / secret managers and add `.env` to `.gitignore`.

---

## Hinglish Summary

LLM API call karna bilkul normal external REST API call jaisa hi hai — bas API key hamesha **backend** par rakho (frontend mein kabhi nahi), request ko explicit `timeout` do, aur response aane par sirf text mat padho: **`finish_reason`** (`stop` vs `length` vs `tool_calls`) aur **`usage`** (input/output tokens) zaroor check karo. Agar `finish_reason == "length"` aaya, matlab answer beech mein cut gaya hai!

---

## Interview Corner

**Q1: Why should you check `finish_reason` on every LLM API response?**
> Because HTTP `200 OK` only means the API request succeeded, not that the answer is complete. If `finish_reason` is `length`, your JSON or answer was cut off mid-generation; if it's `tool_calls`, you must execute a tool rather than showing `content` (which may be `None`).

**Q2: Why shouldn't a React/mobile client call OpenAI/Gemini directly?**
> Embedding API keys in client code exposes them to anyone inspecting network traffic or app bundles, and removes server-side rate limiting, auth, prompt secrecy, and cost controls.

---

[← Previous: Module 02 Cheat Sheet](../02-prompt-engineering/04-prompt-engineering-mental-model.md) | [Next: Message Roles & Statelessness →](./02-message-roles-and-statelessness.md)
