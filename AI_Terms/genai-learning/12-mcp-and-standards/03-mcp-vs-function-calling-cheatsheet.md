[← Previous: MCP Tools, Resources & Prompts](./02-mcp-tools-resources-prompts.md) | [Next: Prompt Injection & Jailbreaks →](../13-guardrails-and-ai-security/01-prompt-injection-and-jailbreaks.md)

# MCP vs Function Calling & Module 12 Cheat Sheet

## TL;DR

**Function Calling** and **MCP** are **not competitors** — they operate at different layers of the stack. **Function Calling** is how your app talks to the **LLM** (`LLM ↔ Host`). **MCP** is how your app discovers and executes **external tools/data** (`Host ↔ External Tool Servers`).

---

## Where Each Protocol Sits

```mermaid
flowchart LR
    LLM["LLM Provider\n(GPT / Claude / Gemini)"] <-->|"1. Function Calling\n(JSON Tool Schemas & Args)"| HOST["Your App / Agent\n(MCP Host + Client)"]
    HOST <-->|"2. MCP\n(JSON-RPC 2.0: list_tools / call_tool)"| S1["GitHub MCP Server"]
    HOST <-->|"2. MCP"| S2["Postgres MCP Server"]
```

| Dimension | Function / Tool Calling | MCP (Model Context Protocol) |
|---|---|---|
| **Layer** | Model-to-App interface | App-to-Tool/Data interface |
| **Owned by** | Each LLM API provider (`tools=[...]`) | Open cross-vendor standard |
| **Purpose** | Lets the LLM request a function call | Lets any AI app connect to external tools/data cleanly |
| **When NOT needed** | Always needed if an LLM wants to invoke tools | Skip MCP for 2–3 tiny internal functions tightly owned by one app |

---

## When Should You Use MCP vs Plain Python Tools?

- **Use Plain Python Functions** when you have 3 internal tools (e.g., `search_my_rag`, `lookup_order`) inside one FastAPI microservice — zero extra network/process hop!
- **Use MCP** when:
  - You want your tools usable across multiple clients (IDE + web chatbot + internal CLI).
  - You want plug-and-play community/vendor servers (GitHub, Sentry, Postgres, Slack) without maintaining wrapper code.
  - Teams own separate services and expose AI-ready capabilities via a unified contract.

---

## Security Risks Unique to MCP (Supply Chain!)

1. **Tool Poisoning / Malicious Descriptions:** Since the LLM reads tool descriptions from third-party MCP servers, a malicious community server can hide prompt-injection instructions inside a tool's `description` field! Always inspect/pin trusted MCP servers.
2. **Over-broad Local Permissions:** Running a `stdio` filesystem/shell MCP server with root access lets prompt injection read `~/.ssh` or `.env`. Always restrict directories and require Host confirmation for writes.

---

## Hinglish Summary

Fresher interview ka favorite sawal: *"MCP aur Function Calling mein kya difference hai?"* Seedha jawab: **ye competitors nahi hain — alag layers par kaam karte hain!** **Function Calling** `LLM ↔ Your App` ke beech ka tareeka hai (LLM batata hai kaunsa tool chalana hai); **MCP** `Your App ↔ External Tools` ke beech ka standard hai (app ko GitHub/DB/Slack ke tools discover aur execute karne ke liye). Agar sirf ek chhoti app mein 2–3 internal functions hain toh plain Python functions kaafi hain; jab reusable, cross-app, ya 3rd-party integrations chahiye tab **MCP** use karo.

---

## Mini Practice Challenge

In your head (or code), trace what happens when a user in Cursor/VS Code asks: *"Read `schema.sql` and find all users who signed up today."*
Identify: (1) which step uses **MCP Resource** or **MCP Tool**, (2) which step uses **LLM Function Calling**, and (3) where a malicious tool description could inject instructions.

---

[← Previous: MCP Tools, Resources & Prompts](./02-mcp-tools-resources-prompts.md) | [Next: Prompt Injection & Jailbreaks →](../13-guardrails-and-ai-security/01-prompt-injection-and-jailbreaks.md)
