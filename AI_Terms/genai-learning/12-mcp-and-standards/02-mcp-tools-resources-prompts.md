[← Previous: What is MCP & Architecture](./01-what-is-mcp-and-architecture.md) | [Next: MCP vs Function Calling Cheat Sheet →](./03-mcp-vs-function-calling-cheatsheet.md)

# MCP Primitives: Tools, Resources & Prompts (+ Python Example)

## TL;DR

Every MCP Server can expose three core primitives:
1. **Tools** (model-controlled actions — query DB, create GitHub issue)
2. **Resources** (application-controlled read-only data — logs, DB schemas, config files via URI like `db://users/schema`)
3. **Prompts** (user-controlled reusable prompt templates — e.g., `/review-pr` slash commands).

> **Analogy:** In a restaurant app, **Resources** are the read-only menu PDF you hand the customer, **Tools** are kitchen actions the waiter triggers (*"place order"*), and **Prompts** are saved combo templates (*"Birthday Party Package"*).

---

## The 3 MCP Primitives Compared

| Primitive | Who Triggers It? | Side Effects? | Examples |
|---|---|---|---|
| **Tools** | **LLM / Model** (via Host approval) | Can mutate state / call APIs | `run_sql`, `create_jira_ticket`, `send_slack` |
| **Resources** | **Client / App** (or user attaches) | **Read-only** | `file:///logs/app.log`, `postgres://schema/orders` |
| **Prompts** | **User** (explicitly selects template) | None (prepares prompt) | `summarize_incident`, `security_audit_template` |

---

## Real Python Example: Building an MCP Server with `FastMCP`

Using the official Python `mcp` SDK (`FastMCP`), a clean server takes under 25 lines and automatically generates JSON Schemas from Python type hints and docstrings:

```python
from mcp.server.fastmcp import FastMCP

mcp = FastMCP("support-tools")

# 1. TOOL: Model-controlled executable action
@mcp.tool()
def get_ticket_status(ticket_id: str) -> dict:
    """Fetch support ticket status and SLA deadline by ticket ID (e.g. T-104)."""
    fake_db = {"T-104": {"status": "open", "priority": "high", "owner": "billing"}}
    return fake_db.get(ticket_id, {"error": f"Ticket {ticket_id} not found"})

# 2. RESOURCE: Read-only URI-addressable context
@mcp.resource("policy://refunds/rules")
def refund_policy() -> str:
    """Company refund eligibility guidelines."""
    return "Full refunds allowed within 30 days for unused subscriptions."

# 3. PROMPT: Reusable workflow template for users/clients
@mcp.prompt()
def triage_ticket_prompt(ticket_id: str) -> str:
    """Standard template for investigating a support ticket."""
    return f"Fetch status for {ticket_id}, check refund rules, and draft a concise response."

if __name__ == "__main__":
    mcp.run(transport="stdio")
```

---

## Runtime Discovery Flow (`tools/list` → `tools/call`)

```mermaid
sequenceDiagram
    participant LLM as LLM
    participant Host as Host (MCP Client)
    participant Server as MCP Server (support-tools)

    Host->>Server: initialize + tools/list
    Server-->>Host: [{name: "get_ticket_status", inputSchema: ...}]
    Host->>LLM: User prompt + discovered tool schemas
    LLM-->>Host: Function call: get_ticket_status(ticket_id="T-104")
    Note over Host: Security check / user approval if sensitive
    Host->>Server: tools/call {name: "get_ticket_status", arguments: {"ticket_id": "T-104"}}
    Server-->>Host: {status: "open", priority: "high"}
    Host->>LLM: Return tool result -> final answer
```

---

## Common Pitfalls

- **Putting sensitive actions as `Resources`:** Resources should strictly be read-only data reads; mutations belong in `Tools` behind authorization and HITL approval.
- **Loading 40+ MCP servers blindly into one agent:** Even with MCP, dumping 100 discovered tool schemas into the LLM prompt wastes thousands of tokens and degrades tool selection accuracy! Filter or lazily load tools per task.

---

## Hinglish Summary

MCP Server 3 main cheezein expose karta hai: **Tools** (executable actions jinko LLM call kar sakta hai, jaise `run_sql`), **Resources** (read-only data URIs jaise `policy://refunds/rules` ya log files), aur **Prompts** (reusable prompt templates jo user choose kar sakta hai). Python mein official `FastMCP` library se sirf `@mcp.tool()`, `@mcp.resource()`, aur `@mcp.prompt()` decorators lagakar minutes mein standard MCP server ban jata hai!

---

## Interview Corner

**Q1: Differentiate MCP Tools vs MCP Resources.**
> **Tools** are model-controlled executable functions (similar to POST actions or API calls) that can compute or mutate state. **Resources** are application/client-controlled read-only data streams identified by URIs (similar to GET endpoints or files) injected into context.

**Q2: How does an MCP Host know what tools an MCP Server offers without hardcoding them?**
> On startup, the client sends a `tools/list` JSON-RPC request; the server dynamically returns every tool's name, description, and JSON Schema, which the Host then forwards to the LLM.

---

[← Previous: What is MCP & Architecture](./01-what-is-mcp-and-architecture.md) | [Next: MCP vs Function Calling Cheat Sheet →](./03-mcp-vs-function-calling-cheatsheet.md)
