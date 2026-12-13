[← Previous: Hallucinations & Module 01 Cheat Sheet](../01-llm-fundamentals/05-hallucination-and-mental-model.md) | [Next: Zero/Few-Shot, Roles & Delimiters →](./02-zero-few-shot-roles-delimiters.md)

# Prompt Anatomy: Instructions, Context & Constraints

## TL;DR

**Prompt engineering** is writing a clear **engineering specification** for a stateless model — not chatting casually. Every reliable production prompt specifies four things: **Role** (persona/domain), **Instruction** (exact task), **Context** (input material), and **Constraints** (boundaries, format, and escape hatch).

> **Analogy:** Treat the LLM like a brilliant new contractor with total amnesia on Day 1. Saying *"Check this bug"* produces guesswork; handing a crisp ticket with repo context, acceptance criteria, and output format produces reliable work.

---

## Why Vague Prompts Break Apps

An LLM sees only the token sequence you send in that single API call. When instructions are underspecified, the model fills missing decisions using average internet patterns — giving random length, extra chatty intros (`"Sure! Here is..."`), or guessed facts.

```mermaid
flowchart LR
    A["Vague Prompt\n'Summarize this ticket'"] --> B["Unpredictable Output\nRandom length, guesses cause"]
    C["Spec-Driven Prompt\nRole + Task + Context + Constraints"] --> D["Consistent Output\nExact fields, safe fallback"]
```

---

## The 4-Part Prompt Blueprint (Python Example)

Instead of gluing raw strings blindly, separate your prompt sections cleanly:

```python
def build_support_prompt(ticket_text: str) -> str:
    return f"""
You are a Tier-2 SaaS customer support triage specialist.  # 1. ROLE

Task:
Extract the customer's core issue and urgency level from the ticket below.  # 2. INSTRUCTION

Constraints:
- Base your answer ONLY on the ticket text provided.
- Urgency must be one of: LOW, MEDIUM, HIGH.
- If the ticket lacks enough detail, set core_issue to "INSUFFICIENT_INFO".
- Do NOT include greeting text or markdown prose.  # 4. CONSTRAINTS

Ticket:
\"\"\"
{ticket_text}
\"\"\"  # 3. CONTEXT (safely wrapped in delimiters)
""".strip()
```

### Prompt Engineering vs Fine-Tuning (Quick Check)

| Factor | Prompt Engineering | Fine-Tuning |
|---|---|---|
| **Turnaround time** | Seconds (edit string, re-run) | Hours/days (curate dataset + train) |
| **Best used for** | Task rules, format, dynamic context | Fixed tone/style, specialized classification at high volume |
| **Teaches new facts?** | Yes (via context / RAG) | Poorly — weights update style better than changing facts |

---

## Common Pitfalls & Debugging

- **Longer ≠ Better:** Overloading a prompt with contradictory rules dilutes attention. Keep rules short, numbered, and non-overlapping.
- **Negative-only rules ("Don't write paragraphs"):** Models respond better to positive constraints (*"Return exactly 3 bullet points under 15 words each"*) than vague prohibitions.
- **No escape hatch:** Always define what the model should say when data is missing (`"INSUFFICIENT_INFO"` / `"I don't know"`) so it doesn't invent values.

---

## Hinglish Summary

**Prompt engineering** matlab LLM ko casual sawal ki jagah ek proper **specification** dena. Har reliable prompt ke 4 parts hote hain: **Role** (kaun hai tu), **Instruction** (exactly kya karna hai), **Context** (data/document kya hai), aur **Constraints** (kya limit hai, kya format chahiye, aur data missing ho toh kya bolna hai). Hamesha positive rules likho (*"3 bullets do"*) aur ek escape hatch zaroor do taaki model guess na maare.

---

## Interview Corner

**Q1: Why is prompt engineering preferred before fine-tuning in a new GenAI feature?**
> Prompting is free, takes minutes to iterate, handles dynamic facts via context, and immediately proves whether the task is feasible. Fine-tuning only makes sense once prompts + RAG hit a plateau or you need lower latency/cost on a high-volume fixed pattern.

**Q2: What happens if you omit an "escape hatch" constraint in an extraction prompt?**
> The model tries to be helpful and invents plausible-looking values for missing fields instead of returning `null` or `"unknown"`.

---

[← Previous: Hallucinations & Module 01 Cheat Sheet](../01-llm-fundamentals/05-hallucination-and-mental-model.md) | [Next: Zero/Few-Shot, Roles & Delimiters →](./02-zero-few-shot-roles-delimiters.md)
