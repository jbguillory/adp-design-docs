# ADR-003: Isolation runtime

Status: Proposed · Date: `<date>`

## Context

Agent pods run model-chosen commands on untrusted input. A shared host kernel (plain `runc`) is too weak a boundary (06 T6). The runtime is selected per pod through `RuntimeClass`. Sandbox controllers (ADR-002) delegate isolation to that `RuntimeClass` rather than providing it themselves.

## Options

### A: runc + hardening only (seccomp, AppArmor/SELinux, restricted PSS)
- **Pros:** no compatibility issues; no overhead.
- **Cons:** shares the host kernel, so a kernel bug means escaping to the node.

### B: gVisor (`runsc`)
- **Pros:**
  - A user-space kernel that intercepts syscalls; strong isolation without hardware virtualization.
  - Works on ordinary cloud VMs.
  - Some managed offerings support it natively.
  - agent-sandbox runs gVisor in its periodic E2E tests, and gVisor entered the CNCF Sandbox in Nov 2026.
- **Cons:**
  - Not every syscall is supported; some workloads behave differently.
  - I/O-heavy builds have overhead.
  - Building container images inside needs a rootless builder.

### C: Kata Containers / microVMs
- **Pros:** each pod gets its own guest kernel inside a lightweight VM, the strongest boundary of the three. Good compatibility.
- **Cons:**
  - Needs hardware virtualization: bare-metal nodes or nested virtualization.
  - Higher per-pod overhead.
  - More moving parts.
- **Other VM-based RuntimeClasses:** agent-sandbox publishes examples for an AWS Nitro isolated RuntimeClass on EKS and for Hyperlight (as of Dec 2026). Treat them as examples to evaluate, not supported defaults.

### Hosted sandbox services (not recommended for regulated code)
Hosted providers (Firecracker, gVisor or Kata based) remove the operational work, but the market churned in 2026: Daytona's open-source repo was archived in June 2026 and Runloop is winding down (per a vendor-authored comparison). For a regulated delivery system, that churn and the data boundary favor self-hosted sandboxes on your own Kubernetes.

## Criteria

| Criterion | Weight | A | B | C |
|---|---|---|---|---|
| Isolation strength | must | low | high | highest |
| Available on our node types | must | ✓ | | |
| Path workloads (build/test) run correctly | must | ✓ | test | ✓ |
| Overhead | medium | none | low–med | med |
| Operational complexity | medium | low | med | high |

## Default recommendation

**B (gVisor)** as the default (unchanged), if the path workloads pass a compatibility spike. Use **C** for paths that need full syscall compatibility, where bare metal or nested virtualization is available. Never A alone for agent pods. Self-host rather than depend on a hosted sandbox service.

## Consequences

- Suspend and resume do not preserve a running agent. agent-sandbox suspend/resume (v1.0.12) keeps the claim and volumes, but "running processes and memory don't survive suspend unless paired with pod snapshots", and pod snapshots are GKE-specific as of Dec 2026. Design long or parked runs to restart from disk state.
- gVisor checkpoint/restore is what gives Agent Substrate (ADR-002) its process-level resume, so choosing Substrate also commits you to gVisor or its microVM option.

## Spike checklist

- [ ] Each path's build and test commands run under the runtime; record their duration against runc.
- [ ] A rootless image build works, or image builds go to CI instead.
- [ ] Egress policy and DNS behave as expected under the runtime.
- [ ] Runtime detection (eBPF) still sees what it needs to. Some sensors see less inside gVisor; check yours.
- [ ] Run SandboxEscapeBench (UK AISI, built on Inspect) against the chosen runtime and configuration to measure container-breakout resistance with a capable model.
- [ ] If runs will be suspended, confirm what survives resume on your platform.

## Revisit when

- An upstream (not GKE-specific) pod snapshot API lands, making process-level resume portable.
- A VM-based RuntimeClass (Kata, Nitro, Hyperlight) becomes available on your node types at acceptable overhead.

## Sources

- [agent-sandbox releases](https://github.com/kubernetes-sigs/agent-sandbox/releases)
- [agent-sandbox docs](https://agent-sandbox.sigs.k8s.io/docs/getting_started/overview/)
- [Google Open Source: Sandboxing untrusted AI agents at scale](https://opensource.googleblog.com/2026/11/sandboxing-untrusted-ai-agents-at-scale.html)
- [Upstash: AI agent sandboxes compared (vendor)](https://upstash.com/blog/ai-agent-sandbox-providers-compared-2026)
- [UK AISI: SandboxEscapeBench](https://www.aisi.gov.uk/blog/can-ai-agents-escape-their-sandboxes-a-benchmark-for-safely-measuring-container-breakout-capabilities)
