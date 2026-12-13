[← Previous: PII, Output Guardrails & OWASP](./02-pii-output-guardrails-and-owasp.md) | [Next: Why Evals & Golden Datasets →](../14-llm-evals-and-observability/01-why-evals-and-golden-datasets.md)

# Module 13 Cheat Sheet: AI Security & Guardrails

## TL;DR

**Never use a prompt to enforce a security boundary.** Security in GenAI comes from **architecture**: server-side tenant filtering in Vector DBs, least-privilege tool allowlists, PII masking, output sanitization (no raw SQL/HTML execution), per-user rate/token caps, and HITL confirmation on risky writes.

---

## GenAI Threat & Defense Quick Reference

| Attack / Risk | Where It Strikes | Primary Engineering Defense |
|---|---|---|
| **Direct Prompt Injection** | User chat box | Delimiters + strict tool validation + no secrets in system prompt |
| **Indirect Prompt Injection** | Emails, PDFs, web pages in RAG/tools | `<data>` isolation + remove write tools during summarization + HITL |
| **Cross-Tenant Data Leak** | Multi-user RAG Vector DB | **Pre-filter `tenant_id` in DB query**, never in prompt |
| **SQLi / XSS via LLM** | Text-to-SQL or UI rendering | Parameterized SQL + read-only DB user + sanitize HTML |
| **PII Leakage to Third-Party APIs** | Raw prompts sent to cloud LLMs | Mask/redact PII before API call (regex + Presidio) |
| **Denial of Wallet** | Public LLM endpoints or agent loops | Auth + per-user rate/token limits + `max_steps` |

---

## Pre-Production Security Checklist

- [ ] **No secrets in prompts** (all API keys/tokens stay in backend env/secret manager).
- [ ] **Multi-tenant RAG isolation** enforced inside the Vector DB query filter (`tenant_id == session.tenant_id`).
- [ ] **Server-side auth on every tool** (`user_id` comes from verified JWT/session, NEVER LLM args).
- [ ] **Destructive writes gated** behind HITL confirmation or read-only DB permissions.
- [ ] **Rate limits + `max_tokens` + `max_steps`** active against Denial-of-Wallet abuse.
- [ ] **Output treated as untrusted** (escaped in UI, Pydantic-validated, parameterized in DB).

---

## Hinglish Summary

AI Security ka golden rule: **Security kabhi sirf System Prompt ke bharose mat chhodo!** Asli security backend architecture se aati hai: Vector DB mein `tenant_id` pre-filter lagao, untrusted emails/PDFs padhte waqt write tools hata do, user PII redact karke API bhejo, LLM output ko SQL/HTML mein directly mat chalao, aur har user par rate limit + token budget lagao taaki bill blast na ho.

---

## Mini Practice Challenge

You are reviewing a junior developer's **"AI HR Assistant"** PR that has:
1. A Vector DB holding all employees' salary PDFs without metadata filters (the prompt says *"Only show salaries for the signed-in employee `emp_id`"*).
2. A tool `run_hr_sql(query: str)` connected to Postgres as `admin`.
Identify the **3 critical security bugs** in this PR and write the exact fixes.

---

[← Previous: PII, Output Guardrails & OWASP](./02-pii-output-guardrails-and-owasp.md) | [Next: Why Evals & Golden Datasets →](../14-llm-evals-and-observability/01-why-evals-and-golden-datasets.md)
