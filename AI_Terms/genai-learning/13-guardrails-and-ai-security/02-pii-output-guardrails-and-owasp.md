[← Previous: Prompt Injection & Jailbreaks](./01-prompt-injection-and-jailbreaks.md) | [Next: Security Cheat Sheet →](./03-security-cheatsheet.md)

# PII Redaction, Input/Output Guardrails & OWASP LLM Top 10

## TL;DR

**Guardrails** are deterministic + lightweight model checks sitting *around* the LLM (before input goes out, and before output reaches the user or DB). They enforce **PII redaction** (masking emails, phones, credit cards before calling external APIs), **topic/toxicity boundaries**, **schema/grounding checks**, and protection against the **OWASP Top 10 for LLM Applications**.

> **Analogy:** If the LLM is a fast sports car, **Guardrails** are seatbelts, speed governors, and highway barriers — keeping the trip safe without asking the engine to police itself.

---

## Input & Output Guardrails Architecture

```mermaid
flowchart LR
    U["User Input"] --> IG["Input Guardrails\n(PII Redact, Injection Scan,\nLength & Topic Check)"]
    IG -->|"Safe & Redacted"| LLM["LLM / RAG / Agent"]
    LLM --> OG["Output Guardrails\n(Pydantic Schema, Secret Leak Check,\nToxicity, Grounding/URL Check)"]
    OG -->|"Pass"| OUT["Return to User"]
    IG & OG -->|"Blocked"| SAFE["Safe Canned Rejection\n+ Security Log"]
```

---

## Real Python Example: Reversible PII Redaction Before Calling an External LLM

Never send raw Aadhaar/SSN/credit-card/email numbers to external SaaS LLM APIs unless contractually approved — **mask them with placeholders first and unmask locally** if needed!

```python
import re

PII_PATTERNS = {
    "EMAIL": re.compile(r"\b[A-Za-z0-9._%+-]+@[A-Za-z0-9.-]+\.[A-Za-z]{2,}\b"),
    "CARD": re.compile(r"\b(?:\d[ -]*?){13,16}\b"),
    "PHONE": re.compile(r"\b(?:\+?\d{1,3}[-.\s]?)?\d{10}\b"),
}

def redact_pii(text: str) -> tuple[str, dict[str, str]]:
    mapping: dict[str, str] = {}
    redacted = text
    for label, pattern in PII_PATTERNS.items():
        for idx, match in enumerate(pattern.finditer(redacted), start=1):
            placeholder = f"[{label}_{idx}]"
            mapping[placeholder] = match.group(0)
        redacted = pattern.sub(lambda m, lbl=label: _lookup_key(mapping, m.group(0), lbl), redacted)
    return redacted, mapping

def _lookup_key(mapping: dict[str, str], value: str, label: str) -> str:
    for k, v in mapping.items():
        if v == value and k.startswith(f"[{label}_"):
            return k
    return f"[{label}]"

clean_prompt, pii_map = redact_pii("Email ravi.sharma@example.com about card 4111222233334444")
print(clean_prompt)  # "Email [EMAIL_1] about card [CARD_1]"
```

*(For deeper entity recognition across names/addresses, open-source tools like **Microsoft Presidio** combine regex + NER models cleanly.)*

---

## OWASP Top 10 for LLM Apps (Must-Know Items for Freshers)

1. **Prompt Injection (`LLM01`):** Direct & indirect overriding of model behavior.
2. **Sensitive Information Disclosure (`LLM02`):** Leaking system prompts, training PII, or another tenant's RAG chunks.
3. **Supply Chain (`LLM03`):** Compromised open-weights models, poisoned datasets, or untrusted MCP servers.
4. **Improper Output Handling (`LLM05`):** Passing raw LLM HTML/SQL/shell straight into `eval()`, `dangerouslySetInnerHTML`, or raw SQL → **XSS & SQL Injection via LLM!** Always parameterize SQL and sanitize HTML!
5. **Excessive Agency (`LLM06`):** Giving an agent unnecessary read/write/delete tools without HITL confirmation or least-privilege scopes.
6. **System Prompt Leakage (`LLM07`):** Relying on hidden prompts for business logic or secrets.
7. **Unbounded Consumption (`LLM10`):** Missing rate limits / token caps letting attackers trigger giant prompts or infinite agent loops (**Denial of Wallet**).

---

## Common Pitfalls

- **Treating LLM output as trusted code/HTML/SQL:** Even if a prompt says *"write safe SQL"*, **never concatenate LLM output into SQL** — use parameterized queries or strict read-only DB roles + allowlisted schemas.
- **Forgetting "Denial of Wallet" limits:** A single unauthenticated endpoint without per-user token/request quotas can rack up thousands of dollars overnight.

---

## Hinglish Summary

**Guardrails** LLM ke aage aur piche lagne wale security checks hain. **Input Guardrails** user input bahar bhejne se pehle **PII (email, phone, card number) redact** karte hain aur injection/off-topic abuse pakadte hain. **Output Guardrails** LLM ke jawab ko user ya DB tak bhejne se pehle schema, leaked secrets, aur toxicity check karte hain. Freshers ke liye **OWASP LLM Top 10** ke 4 big items zaroor yaad rakho: **Prompt Injection**, **Sensitive Data Disclosure** (tenant isolation!), **Improper Output Handling** (LLM se aaya SQL/HTML kabhi blindly execute mat karo!), aur **Excessive Agency** (agent ko zaroorat se zyada permissions mat do).

---

## Interview Corner

**Q1: What is "Improper Output Handling" in the OWASP LLM Top 10, and how do you prevent it?**
> It happens when an application trusts LLM output and passes it directly into SQL engines, HTML DOMs (`innerHTML`), or shell commands — allowing prompt injection to escalate into **SQL Injection, XSS, or RCE**. Prevent it by treating LLM output as untrusted input: use parameterized queries, HTML escaping/sanitization, strict schema validation, and sandboxed execution.

**Q2: What is "Excessive Agency" in agentic systems?**
> Granting an LLM agent overly broad tools, write permissions, or autonomous actions (like deleting records or transferring funds) without scoping permissions, validating arguments server-side, or requiring human confirmation.

---

[← Previous: Prompt Injection & Jailbreaks](./01-prompt-injection-and-jailbreaks.md) | [Next: Security Cheat Sheet →](./03-security-cheatsheet.md)
