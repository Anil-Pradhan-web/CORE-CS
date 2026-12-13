[← Previous: Tool Schemas, Validation & Auth](./02-schema-lifecycle-validation.md) | [Next: What is an Agent? →](../07-agentic-ai/01-what-is-an-agent.md)

# Module 06 Cheat Sheet: Tool Calling

## TL;DR

**LLM = Decider** (picks tool + guesses arguments); **Your Code = Executor** (validates schema, enforces auth, runs logic, returns result). Wrap this single round-trip inside a model-controlled loop and you step into **Agentic AI**.

---

## End-to-End Tool Loop Summary

```mermaid
flowchart LR
    U["User Prompt"] --> LLM["LLM + Tool Schemas"]
    LLM -->|"finish_reason='tool_calls'"| V["Validate + Server Auth"]
    V -->|"Invalid"| E["Return error JSON"] --> LLM
    V -->|"Valid"| RUN["Execute Function"] --> R["Return tool result"] --> LLM
    LLM -->|"finish_reason='stop'"| OUT["Final Answer"]
```

---

## 5 Golden Rules for Production Tools

| Rule | Why It Matters |
|---|---|
| **1. Crystal-clear descriptions + examples** | Description is the *only* thing the LLM reads to pick tools |
| **2. Keep tool count small (`<= 15`)** | Too many overlapping schemas confuse selection and waste tokens |
| **3. Pydantic-validate all arguments** | LLMs hallucinate field names, date formats, and types |
| **4. Enforce auth & tenant ID server-side** | Never let the LLM control `user_id` or permissions |
| **5. Confirm destructive writes + cap retries** | Prevent infinite retry loops or accidental deletions/payments |

---

## Hinglish Summary

Tool calling ka poora saar: **LLM sirf decide karta hai, execute aapka code karta hai.** Clear descriptions likho, kam aur sharp tools expose karo, har argument Pydantic se check karo, security/auth hamesha server-side rakho, aur errors ko crash ki jagah structured error message ke roop mein wapas LLM ko bhejo. Isi single round-trip ko `while` loop mein daal doge toh agla chapter (**Agentic AI**) shuru hota hai!

---

## Mini Practice Challenge

Design 2 Python tool schemas + Pydantic models for a simple student portal:
1. `get_exam_schedule(course_code: str)` (read-only)
2. `drop_course(course_code: str, confirm: bool)` (destructive)
Write a dispatcher function that validates both with Pydantic, blocks `drop_course` unless `confirm=True` (returning a clear error-as-message asking for user confirmation), and pulls `student_id` strictly from a server parameter.

---

[← Previous: Tool Schemas, Validation & Auth](./02-schema-lifecycle-validation.md) | [Next: What is an Agent? →](../07-agentic-ai/01-what-is-an-agent.md)
