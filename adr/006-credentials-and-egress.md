# ADR-006: Credentials and egress

Status: Proposed · Date: `<date>`

## Context

Threats T2 (exfiltration) and T3 (credential theft) in 06 assume prompt injection succeeds. The strongest position is that the agent **never sees a real credential**, and can reach only the hosts its path needs.

## Options

### A: Short-lived, scoped tokens placed in the sandbox
- **Pros:** simple; works with any harness.
- **Cons:** the agent can read the tokens, so a successful injection can misuse them until they expire. Scope and TTL limit the damage but don't prevent it.

### B: Gateway-held credentials
The model and tool gateway (ADR-005) holds or exchanges the credentials; the sandbox only has a workload identity token for the gateway.
- **Pros:** model and tool credentials never enter the sandbox.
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
- **Pros:** the strongest position: nothing for an injected agent to steal, and egress controlled per request.
- **Cons:**
  - Early (0.1.x).
  - Proxy limits to check against your mesh and PKI (TLS to the proxy, custom CA bundles).
  - Ties you to Shape B (ADR-002).

### Egress (any option)

- **Deny by default.** FQDN allowlist per path, enforced by the CNI, the mesh egress gateway, or the proxy in option C.
- **DNS:** internal resolver only. Block direct external DNS.
- **No general internet access.** Packages come only through the registry proxies.

## Default recommendation

**B for the MVP**, with Git tokens kept short-lived and path-scoped (A for Git only), and CNI FQDN egress. **Spike C** in the production readiness program, and adopt it if it works with your CNI, mesh and PKI.

## Sources

- [OpenShell README](https://raw.githubusercontent.com/ai-openshell/openshell/main/README.md)
- [OpenShell sandboxes overview](https://docs.nvidia.com/openshell/v0.1.9/how-it-works/sandboxes/overview.md)
- [CNCF: OpenShell](https://www.cncf.io/projects/openshell/)
