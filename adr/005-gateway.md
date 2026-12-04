# ADR-005: Model and tool gateway

Status: Proposed · Date: `<date>`

## Context

Model calls and tool (MCP) calls should leave the sandbox through one controlled point. That point applies routing, per-path allowlists (09 L3), budgets, token exchange, spend tracking and tracing (10).

## Options

### A: agentgateway (Linux Foundation, Agentic AI Foundation)
- **Pros:**
  - One proxy for LLM, MCP and agent-to-agent (A2A) traffic.
  - Per-tool authorization; token exchange.
  - OTel tracing and spend tracking.
- **Cons:** a young project that moves fast; check its feature set at the version you adopt.

### B: ToolHive (Stacklok)
- **Pros:**
  - Strong on MCP: runs and isolates MCP servers.
  - Cedar default-deny policies.
  - A virtual MCP endpoint with audit events.
- **Cons:** focused on MCP; model routing may need a separate component.

### C: General API gateway or service mesh with custom filters
- **Pros:** reuses existing infrastructure.
- **Cons:** you build the LLM- and MCP-aware parts: token counting, tool-level policy, GenAI spans.

### D: No gateway (the harness calls endpoints directly)
- **Pros:** simplest.
- **Cons:**
  - No central allowlist, budgets or traces.
  - Credentials end up in the sandbox.

  Acceptable for the earliest MVP runs only, recorded as debt.

## Default recommendation

**A**, or **A + B** if you need richer MCP server management. Use D only as time-boxed MVP debt.

## Sources

- [agentgateway](https://agentgateway.dev/)
- [ToolHive](https://docs.stacklok.com/toolhive/)
