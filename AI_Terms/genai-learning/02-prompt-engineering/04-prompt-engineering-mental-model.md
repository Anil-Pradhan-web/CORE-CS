[← Previous: Structured Output & Chaining](./03-structured-output-chaining-failures.md) | [Next: LLM API & Lifecycle →](../03-llm-integration/01-llm-api-and-lifecycle.md)

# Module 02 Cheat Sheet: Prompt Engineering Control Ladder

## TL;DR

Climb the control ladder only as high as needed: start with a clear spec, add delimiters for external data, add 2–5 balanced examples for format/edge cases, enforce JSON schemas for code integration, and chain steps when a single prompt gets overloaded.

---

## The Control Ladder

```mermaid
flowchart TD
    L1["1. Clear Spec\n(Role + Task + Constraints + Escape Hatch)"] --> L2["2. Delimiters\n(<data> tags separating untrusted text)"]
    L2 --> L3["3. Few-Shot\n(2–5 balanced examples for pattern anchoring)"]
    L3 --> L4["4. Structured Output\n(Pydantic / JSON Schema constrained decoding)"]
    L4 --> L5["5. Prompt Chaining\n(Split + validate between steps)"]
```

---

## Production Prompt Checklist (Copy Before Shipping)

- [ ] **Role & Goal:** Is the exact task unambiguous in the first 2 lines?
- [ ] **Escape Hatch:** Did you specify what to output when info is missing (`null` / `"I don't know"`)?
- [ ] **Delimiters:** Is untrusted user input or RAG context wrapped inside explicit delimiters (e.g., `<context>...</context>`)?
- [ ] **Format Contract:** Are you using `response_format` / Pydantic instead of hoping regex cleans up prose?
- [ ] **Temperature Check:** Set `temperature=0.0` for extraction/classification/code, higher only for creative copy.
- [ ] **Eval Ready:** Do you have 10+ tricky test inputs ready to verify prompt edits don't break old cases?

---

## Quick Decision Table

| Problem You See | First Lever to Pull |
|---|---|
| Output keeps adding `"Sure, here is..."` | Switch to **Structured Output** or few-shot examples |
| Model misunderstands subtle edge cases | Add **2–5 Few-Shot examples** showing those exact edge cases |
| Model obeys text pasted inside a user PDF | Wrap PDF in **XML delimiters** + reinforce system boundary |
| Model follows rules 1–3 and ignores 4–7 | **Chain** into 2 smaller, single-purpose calls |
| Model guesses fake answers when unsure | Add an explicit **escape hatch** + **RAG grounding** |

---

## Hinglish Summary

Prompt engineering mein random tricks ratne ki jagah ek **Control Ladder** follow karo: sabse pehle clear spec + escape hatch likho → external/user data ko `<tags>` delimiters mein band karo → format/edge-cases ke liye 2–5 balanced few-shot examples daalo → code integration ke liye Pydantic JSON Schema lagao → aur agar ek prompt mein bahut zyada kaam ho raha ho toh usko steps mein **chain** kar do.

---

## Mini Practice Challenge

Take this messy prompt: `"Read this resume and tell me if the candidate is good for backend python job"`
Rewrite it using:
1. A crisp Role + Constraints (`years_experience`, `matched_skills`, `missing_skills`, `fit_score: 1-5`)
2. `<resume>` delimiters
3. A Pydantic `BaseModel` schema with `Optional` / `None` handling for missing fields.

---

[← Previous: Structured Output & Chaining](./03-structured-output-chaining-failures.md) | [Next: LLM API & Lifecycle →](../03-llm-integration/01-llm-api-and-lifecycle.md)
