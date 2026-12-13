[← Previous: Zero/Few-Shot, Roles & Delimiters](./02-zero-few-shot-roles-delimiters.md) | [Next: Module 02 Cheat Sheet →](./04-prompt-engineering-mental-model.md)

# Structured Output, Prompt Chaining & Common Failures

## TL;DR

**Structured Output** forces an LLM to emit valid, schema-checked JSON (via API schema constraints + Pydantic validation) instead of prose your code can't parse. **Prompt Chaining** splits one overloaded mega-prompt into small, testable sequential steps.

> **Analogy:** Asking for prose in an app is like letting a user write a paragraph on a bank check; **Structured Output** is a strict form with typed boxes. **Chaining** is an assembly line where Station 1 extracts, Station 2 classifies, and Station 3 drafts.

---

## Why "Please Return JSON" Is Not Production-Safe

Asking `"Return JSON"` in plain text often returns markdown fences (````json ... ````), trailing commas, missing keys, or `"Here is your JSON:"` prefixes — crashing `json.loads()`.

**Production solution = Native Schema Mode (Constrained Decoding) + Pydantic Validation:**
Modern LLM APIs support **Structured Outputs**, which constrain token sampling so the model *cannot* emit invalid JSON keys or wrong enum values.

### Real Python Example: Enforced Structured Output with Pydantic

```python
from typing import Literal
from openai import OpenAI
from pydantic import BaseModel, Field

class TicketTriage(BaseModel):
    category: Literal["billing", "bug", "feature_request"]
    urgency: Literal["low", "medium", "high"]
    order_id: str | None = Field(default=None, description="Null if not mentioned")
    summary: str

client = OpenAI()

completion = client.beta.chat.completions.parse(
    model="gpt-4o-mini",
    temperature=0,
    messages=[
        {"role": "system", "content": "Extract ticket triage fields. Never invent order_id."},
        {"role": "user", "content": "Double charged on my card yesterday, please refund!"},
    ],
    response_format=TicketTriage,
)

triage: TicketTriage = completion.choices[0].message.parsed
print(triage.model_dump())
# {'category': 'billing', 'urgency': 'high', 'order_id': None, 'summary': '...'}
```

---

## Prompt Chaining: Splitting Mega-Prompts

When one prompt tries to *read a 5-page email + extract fields + check policy + translate + draft reply*, quality drops across every task. Chaining splits it into deterministic checkpoints:

```mermaid
flowchart LR
    I["Raw Customer Email"] --> S1["Step 1: Extract\n(Structured JSON)"]
    S1 --> V1{"Pydantic\nValid?"}
    V1 -- "No" --> R["Retry / Repair"]
    V1 -- "Yes" --> S2["Step 2: Classify Policy\n(Fast Cheap Model)"]
    S2 --> S3["Step 3: Draft Reply\n(With Policy Rules)"]
    S3 --> O["Final Output"]
```

### When to Chain vs Single Call

- **Use 1 call** when tasks are tightly coupled and small (e.g., summarize + extract 3 tags).
- **Chain calls** when intermediate output needs **code validation**, **database lookup**, **different models** (cheap extractor → stronger writer), or independent unit testing.

---

## Top Prompt Failure Modes & Fixes

| Failure Mode | Symptom | Root Fix |
|---|---|---|
| **Format Drift** | Random markdown wrapping or broken JSON | Use API `response_format` / schema mode + Pydantic |
| **Hallucinated Fields** | Model invents `"N/A"` or fake IDs | Explicit `str | None` schema + `"Use null if absent"` |
| **Instruction Overloading** | Model nails rule #1 and forgets rules #6–#10 | Chain into smaller steps or simplify prompt |
| **Prompt Injection** | User input overrides task rules | Wrap untrusted input in XML delimiters + server-side checks |
| **Silent Truncation** | Model forgets middle instructions | Monitor token count + keep prompt focused |

---

## Hinglish Summary

App code mein free-form text parse karna risky hai, isliye **Structured Output** use karo — sirf prompt mein *"JSON do"* likhna kaafi nahi, API ka schema/Pydantic mode (`response_format`) use karo taaki JSON guarantee se valid aaye. **Prompt Chaining** matlab ek giant mega-prompt mein 5 kaam karwane ki jagah pipeline banana (Extract → Validate → Classify → Draft). Har step chhota hoga toh accuracy badhegi, debugging aasaan hogi, aur har step par cheap vs smart model choose kar paoge.

---

## Interview Corner

**Q1: How does strict JSON Schema mode work under the hood compared to just asking for JSON in text?**
> Asking in text only biases token probabilities toward JSON. Strict schema mode uses **constrained decoding** (grammar/FSM masks over token logits) so invalid syntax or non-schema keys literally have zero probability of being sampled.

**Q2: Isn't prompt chaining slower and more expensive than one big prompt?**
> It adds network round-trips, so don't over-chain trivial steps. However, chaining often *saves* money overall because you can run earlier steps on tiny fast models and catch bad data in code before calling an expensive model.

---

[← Previous: Zero/Few-Shot, Roles & Delimiters](./02-zero-few-shot-roles-delimiters.md) | [Next: Module 02 Cheat Sheet →](./04-prompt-engineering-mental-model.md)
