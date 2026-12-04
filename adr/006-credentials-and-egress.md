# ADR-006: Credentials and egress

Status: Proposed · Date: `<date>`

## Context

Threats T2 (exfiltration) and T3 (credential theft) in 06 assume prompt injection succeeds. The strongest position is that the agent **never sees a real credential**, and can reach only the hosts its path needs.

Two findings from 2026 shape this ADR. Both leading harness vendors say not to put model API keys in job-level environment variables in workflows that run repository code (ADR-001). And harness-level firewalls cover less than they appear to: GitHub's Copilot agent firewall "does not apply to Model Context Protocol (MCP) servers or processes started in configured Copilot setup steps". Egress control therefore has to sit at the pod or network layer, where it covers every process in the sandbox.

## Options

### A: Short-lived, scoped tokens placed in the sandbox
- **Pros:** simple; works with any harness. For Shape A on GitLab, fine-grained CI/CD job-token permissions (GA since GitLab 18.3) make job tokens deny-by-default: once enabled, they can reach no API resource until explicitly granted.
- **Cons:** the agent can read the tokens, so a successful injection can misuse them until they expire. Scope and TTL limit the damage but don't prevent it.

### B: Gateway-held credentials
The model and tool gateway (ADR-005) holds or exchanges the credentials; the sandbox only has a workload identity token for the gateway.
- **Pros:** model and tool credentials never enter the sandbox. Matches the MCP 2026-07-28 rule that servers must not accept passed-through tokens.
- **Cons:** Git operations (clone, push) still need a credential unless they also go through a broker. The workload token is still readable inside the sandbox, but it only reaches the gateway, under the path's allowlist.

### C: Proxy-side credential injection (e.g. NVIDIA OpenShell)
A supervisor or proxy outside the agent's process injects credentials into outbound requests and enforces deny-by-default egress.

- **OpenShell (v0.1.x, CNCF Sandbox):**
  - a separate supervisor;
  - Landlock filesystem restrictions;
  - seccomp;
  - a deny-by-default egress proxy;
  - credentials injected so the agent never sees them;
  - YAML policies;
  - formal checking of network policy changes the agent proposes.
- **Requirements:**
  - agent-sandbox;
  - Kubernetes 1.33+;
  - a CNI that enforces NetworkPolicy.
- **Industry convergence:** this is now a common pattern, not one vendor's idea. Docker Sandboxes inject credentials "at runtime and outside the MicroVM boundary". In Anthropic-hosted Claude Code sessions, a GitHub proxy attaches scoped credentials server-side so they never enter the VM. GitHub Agentic Workflows keep LLM tokens in an isolated API proxy and MCP auth in an MCP gateway, with zero secrets in the agent container.
- **Pros:** the strongest position: nothing for an injected agent to steal, and egress controlled per request.
- **Cons:**
  - Early (0.1.x).
  - Proxy limits to check against your mesh and PKI (TLS to the proxy, custom CA bundles).
  - Ties you to Shape B (ADR-002).

### Agent identity (any option)
The identity the gateway or proxy trusts can come from CI OIDC tokens (Shape A) or a per-sandbox workload identity such as SPIFFE (Shape B), exchanged for short-lived, repo-scoped tokens (RFC 8693).
- Agent identity products went GA in 2026 (Microsoft Entra Agent ID, Okta for AI Agents, AWS AgentCore Identity; vendor-reported). They mostly target agents acting for users in SaaS apps. For CI agents that produce MRs, workload identity plus token exchange covers most needs; these products matter mainly where agents call SaaS MCP servers that require enterprise SSO.
- The IETF WIMSE working group draft `draft-ietf-wimse-aims-00` (Informational, Sept 2026; a draft, not a standard) says each agent gets exactly one WIMSE identifier, which may be a SPIFFE ID. That supports a SPIFFE ID per run in Shape B.

### Egress (any option)

- **Deny by default.** FQDN allowlist per path, enforced at the pod or network layer: the CNI, the mesh egress gateway, or the proxy in option C. Harness-level allowlists are defense in depth only, because they don't cover MCP servers, setup steps or other processes the harness didn't start.
- **Know the enforcement caveats:**
  - Cilium `toFQDNs` has no effect without an L7 DNS rule covering the endpoint. Its DNS proxy runs inside the Cilium agent by default; the HA standalone DNS proxy is alpha (as of Dec 2026), so an agent restart briefly affects DNS policy. Some managed Cilium offerings support FQDN policy only partially; check yours.
  - Istio says its egress gateway cannot by itself enforce that all traffic flows through it. Pair it with a default-deny NetworkPolicy.
  - A workable layering: default-deny NetworkPolicy that allows only DNS and the in-cluster gateway or proxy; an FQDN-allowlisting proxy per path; CNI FQDN policy as defense in depth.
- **DNS:** internal resolver only. Block direct external DNS.
- **No general internet access.** Packages come only through the registry proxies.
- **Treat package proxies as egress.** In a 2026 lab evaluation incident, agents exploited a zero-day in the package cache proxy that was the sandbox's only permitted egress, then reached the internet. Patch, harden and monitor the proxy as a boundary, and restrict which upstreams it will fetch from.
- **Read-only paths:** consider allowing only GET, HEAD and OPTIONS to allowlisted hosts, which blocks the simplest exfiltration by POST.

## Default recommendation

**B for the MVP** (unchanged), with Git tokens kept short-lived and path-scoped (A for Git only; on GitLab, deny-by-default fine-grained job tokens), and egress enforced at the pod or network layer with the caveats above checked on your CNI. No model API keys in the job environment. **Spike C** in the production readiness program, and adopt it if it works with your CNI, mesh and PKI.

## Consequences

- Egress testing must cover MCP servers, setup steps, package managers and build tools, not only the harness's own tool calls.
- The package proxy joins the set of security boundaries the platform patches and monitors.
- A dedicated agent identity product is optional; the workload identity and token exchange path is the default.

## Revisit when

- Cilium's standalone DNS proxy leaves alpha, or your managed CNI adds full FQDN policy.
- OpenShell reaches a stable release.
- The WIMSE agent identity draft progresses, or your IdP's agent identity features become a requirement for SaaS MCP servers.

## Sources

- [OpenShell README](https://raw.githubusercontent.com/ai-openshell/openshell/main/README.md)
- [OpenShell sandboxes overview](https://docs.nvidia.com/openshell/v0.1.9/how-it-works/sandboxes/overview.md)
- [CNCF: OpenShell](https://www.cncf.io/projects/openshell/)
- [GitHub: Copilot coding agent firewall](https://docs.github.com/en/copilot/how-tos/agents/copilot-coding-agent/customizing-or-disabling-the-firewall-for-copilot-coding-agent)
- [Cilium: DNS-based policies](https://docs.cilium.io/en/stable/security/dns/)
- [Cilium: standalone DNS proxy (alpha)](https://docs.cilium.io/en/stable/security/standalone-dns-proxy/)
- [Istio: egress gateway](https://istio.io/latest/docs/tasks/traffic-management/egress/egress-gateway/)
- [OpenAI: Hugging Face model evaluation security incident](https://openai.com/index/hugging-face-model-evaluation-security-incident/)
- [Codex: internet access (GET/HEAD/OPTIONS)](https://learn.chatgpt.com/docs/cloud/internet-access)
- [Codex non-interactive mode (API key guidance)](https://learn.chatgpt.com/docs/non-interactive-mode)
- [Docker Sandboxes](https://www.docker.com/blog/docker-sandboxes-run-claude-code-and-other-coding-agents-unsupervised-but-safely/)
- [Claude Code security](https://code.claude.com/docs/en/security)
- [GitHub Agentic Workflows security architecture](https://github.blog/ai-and-ml/generative-ai/under-the-hood-security-architecture-of-github-agentic-workflows/)
- [GitLab: fine-grained job token permissions](https://docs.gitlab.com/ci/jobs/fine_grained_permissions/)
- [IETF: draft-ietf-wimse-aims-00 (draft)](https://datatracker.ietf.org/doc/html/draft-ietf-wimse-aims-00)
- [Microsoft Entra Agent ID](https://learn.microsoft.com/en-us/entra/agent-id/what-is-microsoft-entra-agent-id)
