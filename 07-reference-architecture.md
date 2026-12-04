# 07: Reference architecture

Status: Draft · Owner: `<platform>`

## Planes

```
                    ┌──────────────────────────── CONTROL PLANE ───────────────────────────┐
                    │ path definitions (versioned in Git) · policy · managed harness config │
                    │ budgets · kill switch                                                  │
                    └───────────────┬───────────────────────────────────────────────────────┘
                                    │
 TRIGGERS ──────▶ DISPATCHER ───────┼──▶ EXECUTION PLANE (per-run sandbox, dedicated nodes)
 scan results     queue, dedupe,    │     ┌───────────────────────────────────────────┐
 MR webhooks      rate limits,      │     │ agent harness (headless)                  │
 CI failures      budgets, path     │     │ ephemeral workspace · no secrets          │
 schedules        lookup            │     └─────┬──────────────┬──────────────┬───────┘
 manual (CLI/UI)                    │           │              │              │
                                    │     ACCESS PLANE                         │
                                    │     ┌─────▼─────┐  ┌─────▼──────┐  ┌───▼────────────┐
                                    │     │ model +   │  │ credential │  │ egress control │
                                    │     │ tool      │  │ broker /   │  │ (FQDN allow-   │
                                    │     │ gateway   │  │ injection  │  │  list, DNS)    │
                                    │     └─────┬─────┘  └─────┬──────┘  └───┬────────────┘
                                    │           ▼              ▼             ▼
                                    │     model endpoint   Git host     registry / package proxies
                                    │     tool servers        │
                                    │                         ▼
                                    │     DELIVERY PLANE (existing): MR → CI gates → human review → GitOps → envs
                                    │
                    ┌───────────────▼───────────────── STATE PLANE ────────────────────────┐
                    │ run records (append-only) · traces (OTel) · metrics · cost · audit     │
                    └────────────────────────────────────────────────────────────────────────┘
```

## Components

| Capability | Requirements | Candidate implementations (Dec 2026) | Status to assign |
|---|---|---|---|
| **Dispatcher** | Queue, dedupe keys, rate limits, budgets, path lookup, kill switch | CI pipeline triggers (Shape A); a small controller or queue worker (Shape B); Argo Events or Workflows | have / build |
| **Sandbox lifecycle** | One sandbox per run, templates, warm pools, TTL, stable identity | **kubernetes-sigs/agent-sandbox** (v1.0.x; `Sandbox`, `SandboxTemplate`, `SandboxClaim`, `SandboxWarmPool`); plain Jobs or Pods; CI runner pods | adopt |
| **Isolation runtime** | Stronger than a shared kernel | gVisor (`runsc`), Kata Containers / microVMs via `RuntimeClass` (ADR-003) | adopt |
| **Agent harness** | Headless mode, managed settings, hooks, tool permissions, OTel, supported model endpoint | A vendor CLI agent in headless mode (e.g. Claude Code `-p`); kagent 1.0; Stacklok Mecatl (0.0.x); a custom build on an agent SDK (ADR-001) | start / watch |
| **Model + tool gateway** | One egress point for model calls and tool (MCP) calls; per-path routing and allowlists; token exchange; spend tracking; OTel | agentgateway (LF / AAIF); ToolHive (MCP-focused, Cedar policies); a general API gateway (ADR-005) | adopt / spike |
| **Credential handling** | The agent never sees long-lived secrets; credentials injected or exchanged per run | Proxy-side injection (e.g. NVIDIA **OpenShell**, CNCF Sandbox, 0.1.x); short-lived scoped tokens via token exchange; workload identity federation to the cloud (ADR-006) | spike |
| **Egress control** | Deny by default; FQDN allowlist per path; internal DNS | A CNI with FQDN policies; a service mesh egress gateway; OpenShell's egress proxy | have / adopt |
| **Admission policy** | Enforce the agent pod baseline (below) | Kyverno, Gatekeeper / ValidatingAdmissionPolicy | have |
| **Runtime detection** | Alert on unexpected processes, files or network | eBPF tools (Tetragon, Falco), with a process allowlist per path | have / tune |
| **Delivery gates** | Same gates as human MRs, plus a diff-policy job for agent bots | Existing CI | have + 1 job |
| **State** | Run records, traces, metrics, cost | An OTel collector with GenAI semantic conventions; an existing metrics/logs stack; a run-record store (10) | have / build |
| **Tool servers** | Internal capabilities exposed as tools | MCP servers you run and pin: vulnerability intel, SBOM lookup, registry query | build |

## Two deployment shapes

### Shape A: agent as a CI job (start here)

The agent runs as a job on a **dedicated CI runner pool** in the cluster. The runner pods use the isolation runtime, the agent node pool and the agent egress policy.

- **What you get from CI for free:** triggers, short-lived pods, logs, artifacts, scoped job tokens, retries, an audit trail.
- **Limits:** jobs are batch only (no interactive or long sessions). Warm start depends on the runner. Per-run identity is tied to the CI job token model.
- **Fits:** all three MVP paths.

### Shape B: sandbox controller

The dispatcher creates a `SandboxClaim` from a path's `SandboxTemplate`, and agent-sandbox supplies a pod from a warm pool. The gateway and credential broker sit in front.

- **What you get:** long or interactive sessions; fast start from warm pools; a stable identity per sandbox; a natural fit for OpenShell-style supervisors.
- **Cost:** more to build and run, so move to it only when Shape A's limits bite (ADR-002).

## Kubernetes baseline for agent pods

Enforce this with admission policy for anything labeled `agent.platform/run`:

- `runtimeClassName: <gvisor|kata>` is required.
- The pod schedules only on the agent node pool (taint plus toleration, and node affinity).
- Pod Security `restricted`:
  - non-root;
  - no privilege escalation;
  - all capabilities dropped;
  - seccomp `RuntimeDefault` or stricter;
  - read-only root filesystem, with a writable `emptyDir` workspace.
- `automountServiceAccountToken: false`. When workload identity is needed, project a token **with a specific audience** (the gateway or cloud federation) and a short expiry.
- No `hostPath`, `hostNetwork`, `hostPID` or `hostIPC`.
- CPU, memory and ephemeral-storage requests and limits; `activeDeadlineSeconds`; TTL after the run finishes.
- Images only from the internal registry, signed and verified.
- The namespace starts from a default-deny NetworkPolicy; per-path FQDN allowlists are added on top.
- Separate namespaces per path, each with a ResourceQuota.

## Building inside the sandbox

Paths that build container images need a **rootless** builder (for example, BuildKit rootless) that works under the isolation runtime, or they skip image builds in the sandbox and leave them to CI. Test this early: it's the most common incompatibility between strong isolation runtimes and agent workloads.

## Sequence: a remediation run (Shape A)

```
scanner ─finding─▶ dispatcher ─(dedupe, budget ok)─▶ CI job on agent runner
  job: fetch finding + SBOM (D) → agent classifies origin, picks fix (P) via gateway
       → agent edits files (P) → build + test (D) → rescan (D) ─fail→ feedback loop (≤3)
       → push branch + open MR as bot (D)  [trailers: Agent-Run-Id, Agent-Path]
  MR pipeline: normal gates + diff-policy job → code owner review (H) → merge → GitOps
  run record written at each step; trace spans for model and tool calls
```
