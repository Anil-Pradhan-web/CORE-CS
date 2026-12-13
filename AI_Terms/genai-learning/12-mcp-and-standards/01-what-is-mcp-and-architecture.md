[← Previous: Module 11 Cheat Sheet](../11-llm-resilience/04-resilient-llm-architecture.md) | [Next: MCP Tools, Resources & Prompts →](./02-mcp-tools-resources-prompts.md)

# What is MCP (Model Context Protocol) & Its Architecture?

## TL;DR

**MCP (Model Context Protocol)** is an open standard (introduced by Anthropic, now widely adopted across IDEs, Claude, OpenAI, and agent frameworks) that standardizes how AI apps connect to external tools, databases, and APIs. Instead of every AI app writing custom glue code for GitHub, Postgres, and Slack ($M \times N$ problem), each tool vendor exposes one **MCP Server**, and any **MCP Host/Client** can plug into it ($M + N$ solution).

> **Analogy:** Before **USB-C**, every phone/printer/monitor needed a custom proprietary cable. **MCP is the USB-C port for AI apps**: build one GitHub MCP Server and *any* compatible AI client (Cursor, Claude Desktop, VS Code, or your own Python agent) can use it immediately.

---

## The $M \times N$ Problem MCP Solves

```mermaid
flowchart LR
    subgraph Before["Before MCP (M x N Custom Integrations)"]
        C1["App A"] --- G1["Custom GitHub Code"]
        C1 --- S1["Custom Slack Code"]
        C2["App B"] --- G2["Another GitHub Wrapper"]
        C2 --- S2["Another Slack Wrapper"]
    end

    subgraph After["With MCP (M + N Standard)"]
        H1["AI App / IDE\n(MCP Host + Client)"] <-->|"JSON-RPC 2.0"| MS1["GitHub MCP Server"]
        H1 <-->|"JSON-RPC 2.0"| MS2["Postgres MCP Server"]
        H2["Your LangGraph Agent\n(MCP Client)"] <-->|"JSON-RPC 2.0"| MS1
        H2 <-->|"JSON-RPC 2.0"| MS2
    end
```

---

## Core Architecture: Host, Client, Server & Transports

1. **MCP Host:** The user-facing AI application managing LLM calls and permissions (e.g., VS Code, Claude Desktop, or your custom FastAPI agent).
2. **MCP Client:** The protocol client living *inside* the Host, maintaining a 1:1 connection with one MCP Server (`list_tools`, `call_tool`, `read_resource`).
3. **MCP Server:** A lightweight process or remote service wrapping a capability (filesystem, PostgreSQL, GitHub, Jira) and exposing standardized capabilities over **JSON-RPC 2.0**.

### Two Transport Layers

| Transport | How It Runs | Best For |
|---|---|---|
| **`stdio`** | Host spawns the MCP server locally as a child process (`stdin`/`stdout`) | Local dev tools, IDE extensions, filesystem/git access |
| **`Streamable HTTP` (SSE)** | Remote server over HTTPS + OAuth/Bearer auth | Cloud SaaS integrations, shared company internal servers |

---

## Common Pitfalls

- **Thinking MCP replaces LLM Function Calling:** They work at *different layers*! Your Host discovers tools from MCP Servers via MCP, passes those schemas to the LLM via **Function Calling**, and when the LLM picks a tool, the Host invokes the MCP Server.
- **Exposing unauthenticated remote MCP servers:** Remote HTTP MCP servers must enforce real OAuth/JWT auth and least-privilege scopes — never let a prompt reach production DB write access blindly.

---

## Hinglish Summary

**MCP (Model Context Protocol)** ko AI world ka **USB-C port** samjho. Pehle har AI app ko GitHub, Postgres, Slack ke liye alag-alag custom wrapper code likhna padta tha. MCP ek open standard deta hai: ek baar **MCP Server** banao, aur koi bhi **MCP Host/Client** (Cursor, Claude, ya tumhara khud ka Python agent) bina extra glue code ke use kar sakta hai. Local tools ke liye **`stdio`** transport chalta hai, aur remote cloud servers ke liye **`Streamable HTTP`**.

---

## Interview Corner

**Q1: What problem does MCP solve compared to writing regular Python tool functions?**
> Regular tool functions are coupled to one codebase/app. MCP decouples tool providers from AI applications via a standard JSON-RPC protocol, turning $M \times N$ bespoke integrations into reusable $M + N$ servers and clients.

**Q2: Name the three architectural roles in MCP and the two standard transports.**
> Roles: **Host** (the AI application), **Client** (connector inside the host), and **Server** (exposes external data/tools). Transports: **`stdio`** for local subprocess servers and **`Streamable HTTP`** for remote networked servers.

---

[← Previous: Module 11 Cheat Sheet](../11-llm-resilience/04-resilient-llm-architecture.md) | [Next: MCP Tools, Resources & Prompts →](./02-mcp-tools-resources-prompts.md)
