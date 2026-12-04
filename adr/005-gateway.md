# ADR-005: Model and tool gateway

Status: Proposed · Date: `<date>`

## Context

Model calls and tool (MCP) calls should leave the sandbox through one controlled point. That point applies routing, per-path allowlists (09 L3), budgets, token exchange, spend tracking and tracing (10).

The MCP specification revision **2026-07-28** (final) changes what that point must do:

- Requests are stateless (no `initialize`, no `Mcp-Session-Id`), and Streamable HTTP requests carry `Mcp-Method` and `Mcp-Name` headers. Per-tool allowlisting, rate limiting and audit become header-level L7 policy, and gateways that depend on session affinity need updating.
- Servers "MUST NOT accept or transit any other tokens". A gateway must exchange or inject tokens, never forward the agent's token upstream.
- STDIO servers fall outside the authorization model and get credentials from the environment. That argues for remote HTTP tool servers behind the gateway over STDIO servers inside the sandbox.

## Options

### A: agentgateway (Linux Foundation, Agentic AI Foundation)
- **Pros:**
  - One proxy for LLM, MCP and agent-to-agent (A2A) traffic.
  - Per-tool authorization; token exchange.
  - OTel tracing and spend tracking.
  - Foundation-governed (AAIF hosted project).
- **Cons:** a young project that moves fast; check its feature set at the version you adopt. Support for MCP 2026-07-28 was not confirmed as of Dec 2026.

### B: ToolHive (Stacklok)
- **Pros:**
  - Strong on MCP: runs and isolates MCP servers.
  - Cedar default-deny policies.
  - A virtual MCP endpoint with audit events.
  - Kubernetes CRDs graduated to `v1beta1`.
- **Cons:** focused on MCP; model routing may need a separate component. A third-party review reports a run of security advisories in late 2026 (not verified); check its advisory history at the version you adopt.

### C: General API gateway or service mesh with custom filters
- **Pros:** reuses existing infrastructure.
- **Cons:** you build the LLM- and MCP-aware parts: token counting, tool-level policy, GenAI spans.

### D: No gateway (the harness calls endpoints directly)
- **Pros:** simplest.
- **Cons:**
  - No central allowlist, budgets or traces.
  - Credentials end up in the sandbox.

  Acceptable for the earliest MVP runs only, recorded as debt.

### E: Agent Router (formerly Envoy AI Gateway; AAIF)
- **Pros:**
  - GA at 1.0 (June 2026) with a pledge not to break APIs except for critical security issues.
  - 1.1 added token counting, per-request credentials and OpenTelemetry GenAI tracing.
  - MCP gateway with OAuth, multiplexing and fine-grained MCP authorization.
  - Renamed and moved to the AAIF in Sept 2026, with code, license, API group and CRDs unchanged.
  - Built on Envoy Gateway and the Gateway API, so a natural fit if Envoy Gateway already runs in the cluster.
- **Cons:** MCP 2026-07-28 support is listed as in progress (aggregator source as of Dec 2026; verify against release notes).
- Maturity / version checked: 1.1 (Aug 2026); later release details are from an aggregator; verify.

### Supply-chain note: LiteLLM and other key-holding proxies
LiteLLM is the most feature-rich open-source virtual-key and budget proxy, but its PyPI releases were compromised twice in 2026. In March, maintainer credentials were stolen through a poisoned Trivy GitHub Action in its own CI. A second compromise in October is reported with fewer independent sources. Whatever gateway you pick holds every provider key, which makes it a prime target. For any gateway: pin by digest, mirror internally, verify signatures where offered, and keep its admin API unreachable from agent sandboxes.

## Requirements for any option

- **MCP 2026-07-28:** header-based tool policy (`Mcp-Method`/`Mcp-Name`), no token passthrough, remote HTTP servers preferred over in-sandbox STDIO. Support the previous spec revision too during the transition.
- **Registry:** the official MCP Registry is still a preview ("breaking changes or data resets may occur"). Use an internal curated registry or a Git-versioned allowlist of MCP servers.
- **Pin MCP servers by digest** and re-approve a server when its tool descriptions change.
- **IDP actions over MCP need per-action authorization.** Backstage MCP Actions "does not automatically enforce permissions"; each exposed action must check it.

## Criteria

| Criterion | Weight | A | B | C | D | E |
|---|---|---|---|---|---|---|
| Model and MCP traffic through one point | high | | | | | |
| MCP 2026-07-28 support (headers, no passthrough) | must | | | | | |
| Token exchange or injection | must | | | | | |
| Per-path tool allowlist, budgets, GenAI tracing | high | | | | | |
| Fits existing cluster networking (e.g. Envoy Gateway) | medium | | | | | |
| Maturity, API stability, foundation governance | high | | | | | |
| Supply-chain posture (signed releases, advisory history) | high | | | | | |

## Default recommendation

**A or E**, or either **+ B** if you need richer MCP server management. Use D only as time-boxed MVP debt. *Changed:* Agent Router (E) reached GA with an API-stability pledge in 2026, so it is now a peer to agentgateway; pick E if Envoy Gateway is already in the cluster, otherwise A. Whichever you pick, confirm MCP 2026-07-28 support before production.

## Consequences

- The gateway becomes the place where MCP authorization is enforced, so it must be treated as a high-value, supply-chain-hardened component.
- Moving tool servers from STDIO in the sandbox to remote HTTP behind the gateway adds services to run, but removes secrets from the sandbox.
- Until the official registry reaches GA, the platform owns its MCP server catalog.

## Revisit when

- The chosen gateway confirms full MCP 2026-07-28 support.
- The official MCP Registry reaches v1 GA.
- A gateway project changes license, ownership or governance.

## Sources

- [agentgateway](https://agentgateway.dev/)
- [agentgateway v1.0](https://agentgateway.dev/blog/2026-03-12-agentgateway-v1.0/)
- [ToolHive](https://docs.stacklok.com/toolhive/)
- [Stacklok: ToolHive CRDs to v1beta1](https://stacklok.com/blog/toolhive-grows-up-what-the-crd-graduation-to-v1beta1-means-for-your-cluster/)
- [AAIF: Agent Router joins AAIF](https://aaif.io/blog/agent-router-joins-aaif)
- [Envoy AI Gateway v1.0 release notes](https://aigateway.envoyproxy.io/release-notes/v1.0/)
- [Envoy AI Gateway v1.1 release notes](https://aigateway.envoyproxy.io/release-notes/v1.1)
- [Releasebot: Agent Router (aggregator)](https://releasebot.io/updates/agent-router)
- [Snyk: poisoned security scanner backdooring LiteLLM](https://snyk.io/articles/poisoned-security-scanner-backdooring-litellm)
- [BleepingComputer: LiteLLM release pipeline hacked (Oct 2026)](https://bleepingcomputer.com/news/security/litellm-release-pipeline-hacked-to-distribute-info-stealer-malware)
- [MCP blog: 2026-07-28](https://blog.modelcontextprotocol.io/posts/2026-07-28/)
- [MCP authorization spec](https://modelcontextprotocol.io/specification/latest/basic/authorization)
- [MCP Registry about](https://modelcontextprotocol.io/registry/about)
- [Backstage MCP Actions](https://backstage.io/docs/ai/mcp-actions)
- [Check Point: MCPoison](https://research.checkpoint.com/2025/cursor-vulnerability-mcpoison/)
