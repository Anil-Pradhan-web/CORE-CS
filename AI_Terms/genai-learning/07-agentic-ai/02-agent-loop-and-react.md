[← Previous: What is an Agent?](./01-what-is-an-agent.md) | [Next: Memory, Planning & Limits →](./03-memory-planning-limitations.md)

# The Agent Loop & ReAct Pattern

## TL;DR

**ReAct (Reason + Act)** is the foundational agent loop: **Think** about the goal and current state → **Act** by calling a tool → **Observe** the tool output appended to state → repeat until the model emits a final answer or hits `max_steps`.

> **Analogy:** Cooking *without* tasting is a one-shot LLM call; cooking *with* tasting (cook → taste → add salt → taste again → serve) is the **ReAct** loop.

---

## How ReAct Works Visually

```mermaid
flowchart TD
    S["Start: Goal + Messages"] --> LLM["1. THINK\nLLM inspects messages + observations"]
    LLM --> D{"2. Tool call\nrequested?"}
    D -- "No (Final Answer)" --> END["Return Answer"]
    D -- "Yes" --> B{"max_steps\nreached?"}
    B -- "Yes" --> STOP["Stop Safely + Partial Summary"]
    B -- "No" --> ACT["3. ACT\nValidate & Execute Tool"]
    ACT --> OBS["4. OBSERVE\nAppend tool output to messages"]
    OBS --> LLM
```

---

## Real Python Example: Minimal Production-Safe ReAct Loop

Notice how clean a real ReAct loop is without needing any framework — just a `for` loop capped at `max_steps`!

```python
import json
from openai import OpenAI

client = OpenAI()

def run_agent(user_goal: str, tools: list[dict], tool_registry: dict, max_steps: int = 8) -> str:
    messages = [
        {"role": "system", "content": "Solve the user's goal using tools. Stop once verified."},
        {"role": "user", "content": user_goal},
    ]

    for step in range(1, max_steps + 1):
        resp = client.chat.completions.create(
            model="gpt-4o-mini",
            messages=messages,
            tools=tools,
            temperature=0.0,
        )
        msg = resp.choices[0].message
        messages.append(msg)

        # No tool calls -> the agent decided it is done!
        if not msg.tool_calls:
            return msg.content or ""

        # Execute each requested tool and append observations
        for call in msg.tool_calls:
            fn = tool_registry.get(call.function.name)
            try:
                args = json.loads(call.function.arguments)
                output = fn(**args) if fn else {"error": f"Unknown tool: {call.function.name}"}
            except Exception as exc:
                output = {"error": str(exc)}

            messages.append({
                "role": "tool",
                "tool_call_id": call.id,
                "content": json.dumps(output),
            })

    return "Stopped: reached maximum step limit before completing the task."
```

---

## Why Native Tool Calling Replaced Raw Text ReAct Prompts

In older 2023 tutorials, ReAct prompted models to print literal text strings like `Thought: ... Action: search[...] Observation: ...` and parsed them with fragile regex. Modern LLMs natively support **structured tool calls** (often paired with **parallel tool calling** or hidden reasoning tokens), eliminating regex parsing bugs while keeping the exact same **Reason → Act → Observe** cycle!

---

## Common Pitfalls

- **Letting the loop run `while True:`:** Always use a bounded `for step in range(max_steps):` loop AND track cumulative tokens/dollars spent.
- **Blindly returning massive tool outputs (e.g., a 50KB webpage):** Truncate or summarize huge tool results before appending them to `messages`, or one tool call will blow out your context window!
- **Not logging the trajectory:** When an agent takes 6 steps and gives a wrong answer, you need step-by-step logs (`step 1 -> tool -> observation`) to see where it went off-track.

---

## Hinglish Summary

**ReAct (Reason + Act)** har agent ka core engine hai: **Think** (LLM state dekh kar agla step sochta hai) → **Act** (tool call karta hai) → **Observe** (tool ka result `messages` mein append hota hai) → aur repeat jab tak answer na mil jaye. Code mein ye sirf ek simple `for step in range(max_steps)` loop hai — bas 3 rules yaad rakho: `while True` kabhi mat lagao (`max_steps` zaroori hai), bade tool outputs ko truncate karo taaki context na bhare, aur har step ka log rakho.

---

## Interview Corner

**Q1: What happens internally during each iteration of a ReAct loop?**
> Each iteration makes one stateless LLM API call containing the entire accumulated `messages` history (goal + prior tool calls + prior tool observations). The LLM either emits a new `tool_call` (continuing the loop) or emits text without `tool_calls` (terminating the loop).

**Q2: How can a single tool call break an agent loop even if `max_steps` is set?**
> If a tool returns an unfiltered 100KB API dump or HTML page, appending it to `messages` immediately triggers a **context window overflow** error on the next iteration (or spikes input token costs dramatically). Always cap/summarize tool return payloads.

---

[← Previous: What is an Agent?](./01-what-is-an-agent.md) | [Next: Memory, Planning & Limits →](./03-memory-planning-limitations.md)
