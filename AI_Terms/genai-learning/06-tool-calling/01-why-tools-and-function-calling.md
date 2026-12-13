[← Previous: Advanced RAG: Hybrid & Reranking](../05-rag/06-advanced-rag-hybrid-reranking.md) | [Next: Tool Schemas, Validation & Auth →](./02-schema-lifecycle-validation.md)

# Why Tools Exist & Function Calling

## TL;DR

**Tool / Function Calling** lets an LLM pause text generation and emit a structured JSON request (`tool_name` + `arguments`) asking **your backend** to run a real function (query a DB, fetch live APIs, calculate, create a ticket). **Crucial rule:** the LLM *never* executes anything — your code validates, executes, and feeds the result back.

> **Analogy:** The LLM is a manager locked in a glass room with no keyboard. It slips you a written form: `"Please call get_order_status(order_id='A-1023')"`. Your backend checks permissions, runs the query, hands back the JSON result, and the manager writes the user-friendly answer.

---

## Tool Calling Round-Trip (Sequence)

```mermaid
sequenceDiagram
    participant U as User
    participant App as Your Backend
    participant LLM as LLM API
    participant DB as Real Function / DB

    U->>App: "Where is order A-1023?"
    App->>LLM: messages + tool schemas
    LLM-->>App: finish_reason="tool_calls"\nget_order_status(order_id="A-1023")
    Note over App: Validate args & user auth
    App->>DB: get_order_status("A-1023")
    DB-->>App: {"status": "shipped", "eta": "Friday"}
    App->>LLM: Append assistant(tool_call) + tool(result)
    LLM-->>App: finish_reason="stop"\n"Order A-1023 shipped and arrives Friday."
    App-->>U: Final answer
```

---

## Real Python Example: Complete Tool Round-Trip

Notice how `tool_call_id` links the model's request to your backend's `role: "tool"` message:

```python
import json
from openai import OpenAI

client = OpenAI()

# 1. Real Python implementation on your backend
def get_order_status(order_id: str) -> dict:
    fake_db = {"A-1023": {"status": "shipped", "eta": "Friday"}}
    return fake_db.get(order_id, {"error": f"Order {order_id} not found"})

# 2. Schema advertised to the LLM
tools = [
    {
        "type": "function",
        "function": {
            "name": "get_order_status",
            "description": "Look up current shipping status for an order ID (e.g., A-1023).",
            "parameters": {
                "type": "object",
                "properties": {"order_id": {"type": "string"}},
                "required": ["order_id"],
                "additionalProperties": False,
            },
        },
    }
]

messages = [{"role": "user", "content": "Where is my order A-1023?"}]

# Call 1: Model chooses whether to call a tool
first = client.chat.completions.create(model="gpt-4o-mini", messages=messages, tools=tools)
assistant_msg = first.choices[0].message
messages.append(assistant_msg)

if assistant_msg.tool_calls:
    call = assistant_msg.tool_calls[0]
    args = json.loads(call.function.arguments)
    result = get_order_status(**args)

    # Send result back tied to the exact tool_call_id
    messages.append({
        "role": "tool",
        "tool_call_id": call.id,
        "content": json.dumps(result),
    })

    # Call 2: Model reads tool result and replies in natural language
    final = client.chat.completions.create(model="gpt-4o-mini", messages=messages, tools=tools)
    print(final.choices[0].message.content)
```

---

## Tool Calling vs RAG vs Agent

| Dimension | RAG | Tool Calling | Agent |
|---|---|---|---|
| **Core capability** | Retrieve static/semi-static docs | Execute live functions / external APIs | Autonomous **loop** deciding multiple steps |
| **Control flow** | Fixed pipeline | Usually 1 round-trip (`LLM -> code -> LLM`) | `while` loop until goal met or `max_steps` |
| **Example** | *"What is our return policy?"* | *"Check status of order A-1023"* | *"Check order, verify return eligibility, issue label"* |

---

## Common Pitfalls

- **Assuming the LLM executes code:** The model only outputs text/JSON asking your backend to execute. You control execution, retries, timeouts, and security.
- **Forgetting to append `assistant_msg` before `role: "tool"`:** Every `tool` response message requires the preceding `assistant` message containing that matching `tool_call_id` — otherwise the API returns `400 Bad Request`.
- **Exposing 50 tools at once:** Flooding context with dozens of schemas bloats input tokens and increases wrong-tool selection. Group or dynamically select relevant tools (`5–15` max per step).

---

## Hinglish Summary

**Tool Calling (Function Calling)** LLM ko duniya se connect karne ka tareeka hai — jaise live database query karna, weather fetch karna, ya ticket create karna. Sabse important rule: **LLM kabhi bhi code khud run nahi karta** — wo sirf JSON request bhejta hai (`"get_order_status chalao with A-1023"`), tumhara backend function execute karta hai, aur `role: "tool"` message mein result wapas bhejta hai. RAG knowledge deta hai, Tools action dete hain, aur isi ko loop mein chala do toh **Agent** banta hai!

---

## Interview Corner

**Q1: How many LLM API calls happen in a single tool-calling round-trip?**
> At least **two**: (1) Send user query + tool schemas → model returns `tool_calls`; (2) Your code runs the function and sends the result back → model reads the result and generates the final user response.

**Q2: What happens if you forget to include the `tool_call_id` or preceding `assistant` message?**
> The LLM provider rejects the request with HTTP `400`, because the API strictly enforces pairing every `tool` output message to a specific `tool_calls[i].id` emitted by the model.

---

[← Previous: Advanced RAG: Hybrid & Reranking](../05-rag/06-advanced-rag-hybrid-reranking.md) | [Next: Tool Schemas, Validation & Auth →](./02-schema-lifecycle-validation.md)
