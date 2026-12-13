[← Previous: LLM API & Lifecycle](./01-llm-api-and-lifecycle.md) | [Next: Cost, Streaming, Async & Caching →](./03-model-cost-streaming-async.md)

# Message Roles, Statelessness & History Management

## TL;DR

LLM APIs are **100% stateless** — the server forgets everything the moment a request ends. Chat "memory" is an illusion created by your backend storing conversation history in a DB/Redis and **re-sending the `messages` array** (`system`, `user`, `assistant`, `tool`) on every turn.

> **Analogy:** Calling an LLM is like talking to a consultant who loses memory after every phone call. To continue a conversation, you must hand them the entire written transcript from Turn 1 before asking Turn 5's question.

---

## The 4 Message Roles

| Role | Who Creates It | Purpose |
|---|---|---|
| `system` (or `developer`) | Your backend | Fixed app instructions, persona, safety rules, output constraints |
| `user` | End user | The user's input or query (plus RAG context injected by app) |
| `assistant` | Model (replayed by backend) | Previous replies or tool-call requests from earlier turns |
| `tool` | Your backend | Result/error returned after executing a tool requested by `assistant` |

---

## How Stateless Memory Works Across Turns

Notice how **input tokens grow linearly/quadratically across turns** unless you trim old turns:

```mermaid
sequenceDiagram
    participant App as Your Backend (+ DB)
    participant LLM as Stateless LLM API

    App->>LLM: Turn 1: [system, user_1]
    LLM-->>App: assistant_1
    App->>LLM: Turn 2: [system, user_1, assistant_1, user_2]
    LLM-->>App: assistant_2
    App->>LLM: Turn 3: [system, user_1..assistant_2, user_3]
    LLM-->>App: assistant_3
```

If Turn 1 was 200 tokens and each turn adds 300 tokens, by Turn 20 you are paying to re-send ~6,000 tokens *every single message*!

---

## Production History Management (Python)

Never let `messages` grow unbounded until it crashes with a context-limit error. Two standard patterns:
1. **Sliding Window:** Always keep `system` + last `K` turns (fast, zero extra LLM calls).
2. **Rolling Summary:** Summarize older turns into a compact summary block and keep recent turns verbatim (covered further in Agent Memory).

```python
def trim_chat_history(
    system_msg: dict,
    history: list[dict],
    max_recent_messages: int = 8,
) -> list[dict]:
    """Keep the system prompt anchored and retain only the latest N messages."""
    recent = history[-max_recent_messages:] if len(history) > max_recent_messages else history

    # Safety: never start a trimmed history with an orphan 'tool' message
    while recent and recent[0]["role"] == "tool":
        recent = recent[1:]

    return [system_msg, *recent]
```

---

## Prompt vs System Prompt vs Memory

| Concept | Lifetime | Owned By | Stored Where |
|---|---|---|---|
| **System Prompt** | Fixed across requests | Developer | App config / prompt registry |
| **Conversation History** | One chat session | Backend | Redis / Postgres, trimmed & re-sent |
| **Long-Term Memory** | Across sessions/weeks | Backend + Vector/KV DB | User profile / semantic memory store |

---

## Common Pitfalls

- **Trimming away the `system` message:** Naive slicing `messages[-10:]` drops `messages[0]` (the system prompt!), breaking persona and security rules mid-chat. Always pin `system` separately.
- **Orphaned `tool` messages after slicing:** If you slice off an `assistant` tool-call message but leave its corresponding `tool` result message, APIs throw a `400 Bad Request`.
- **Treating the `system` prompt as unbreakable security:** System prompts guide behavior, they are *not* access control — enforce permissions in backend code.

---

## Hinglish Summary

LLM APIs **stateless** hote hain — server purani baatein yaad nahi rakhta. Chat app mein memory ka illusion tumhara backend banata hai: har nayi call mein `[system, user1, assistant1, user2, ...]` poora array dubara bhej kar. Isliye har turn par input tokens badhte jaate hain! Production mein hamesha history trim karo (sliding window ya summary se), par dhyan rahe `system` prompt kabhi slice na ho aur `tool` message bina apne `assistant` pair ke akela na bache.

---

## Interview Corner

**Q1: If an LLM API is stateless, why does ChatGPT remember what I said 10 messages ago?**
> The backend stores the chat transcript (in a DB/cache) and sends the conversation history (or a trimmed/summarized version) inside the `messages` array on every new request.

**Q2: What breaks if you naively do `messages = messages[-10:]` in a multi-turn agent?**
> Two things: you accidentally drop the `system` prompt at index `0`, and you can split an `assistant(tool_call)` / `tool(result)` pair, causing a strict API validation `400` error.

---

[← Previous: LLM API & Lifecycle](./01-llm-api-and-lifecycle.md) | [Next: Cost, Streaming, Async & Caching →](./03-model-cost-streaming-async.md)
