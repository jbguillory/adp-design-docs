# ADR-001: Agent harness

Status: Proposed · Date: `<date>`

## Context

The harness is the agent loop: it calls the model, uses tools, edits files and runs commands. It must run headless in a sandbox, support the authorized model endpoint (ADR-004), take policy it can't override (09 L2), run deterministic hooks, and emit traces (10).

## Options

### A: Vendor CLI agent in headless mode (e.g. Claude Code `-p`)
- **Pros:**
  - mature;
  - non-interactive mode;
  - **managed settings** that override repo and user config;
  - hooks (after edits; before stop) and permission allow/deny rules;
  - supports major cloud model endpoints through standard cloud credentials;
  - OTel export.
- **Cons:** tied to one vendor's agent loop; you depend on its release cadence.

### B: kagent 1.0
- **Pros:**
  - Kubernetes-native (CRDs);
  - a harness abstraction that can wrap vendor CLIs (`claude`, `codex`, bring-your-own);
  - MCP tools as resources.
- **Cons:**
  - in 1.0 it runs agents on Agent Substrate, whose documentation (as of Dec 2026) covers GKE only, so check support for your distribution;
  - some model providers are supported only through API-key or bearer-token auth (check yours).

### C: Stacklok Mecatl
- **Pros:** separates the agent loop from execution; a tool catalog; an agent identity design (SPIFFE-based, still a draft).
- **Cons:**
  - 0.0.x;
  - the server is unauthenticated by default and meant for local use;
  - it has its own loop, so it doesn't run vendor CLIs;
  - check provider coverage for your endpoint.

### D: Custom loop on an agent SDK
- **Pros:** full control; minimal dependencies.
- **Cons:** you own the loop, the tool plumbing, policy enforcement and upgrades. Usually not worth it for an MVP.

## Criteria

| Criterion | Weight | A | B | C | D |
|---|---|---|---|---|---|
| Works with the authorized model endpoint and its auth method | must | | | | |
| Policy the agent can't override (managed config) | must | | | | |
| Deterministic hooks in the loop | high | | | | |
| Headless and batch operation | must | | | | |
| OTel tracing | high | | | | |
| Runs on our Kubernetes distribution | must | | | | |
| Maturity / support | high | | | | |
| Lock-in | medium | | | | |

## Default recommendation

**A for the MVP**, wrapped in a thin path runner the platform owns. The runner handles inputs, outputs, run records and budgets, so the harness can be swapped later. Watch B and C. Revisit when kagent supports your distribution, or when Mecatl reaches a stable release with authentication and your provider.

## Sources

- [kagent core concepts](https://kagent.dev/docs/kagent/latest/about/core-concepts.md)
- [kagent agent harness](https://kagent.dev/docs/kagent/latest/agents/agent-harness.md)
- [kagent model providers](https://kagent.dev/docs/kagent/latest/setup/model-providers/about-model-providers.md)
- [GKE: About Agent Substrate](https://docs.cloud.google.com/kubernetes-engine/ai-ml/about-agent-substrate)
- [Mecatl (pkg.go.dev)](https://pkg.go.dev/github.com/stacklok/mecatl)
- [Mecatl on Kubernetes](https://mecatl.dev/docs/operating/mecak8s)
- [Mecatl agent identity draft](https://github.com/stacklok/mecatl/blob/v0.0.53/docs/drafts/agent-identity/README.md)
- [CNCF: The case for a cloud native agent harness](https://cncf.io/blog/2026/09/28/the-case-for-a-cloud-native-agent-harness)
