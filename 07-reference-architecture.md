# 07: Reference architecture

Status: Draft · Owner: `<platform>`

## Planes

```
                    ┌──────────────────────────── CONTROL PLANE ───────────────────────────┐
                    │ path definitions (versioned in Git) · policy · managed harness config │
                    │ budgets · kill switch                                                  │
                    │ context/tool registry (MCP subsets, skills, pins) · verifier configs   │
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
                                    │     model endpoint   staged       registry / package proxies
                                    │     tool servers     outputs      (count as egress)
                                    │     verifier svc        │
                                    │                         ▼
                                    │                      Git host
                                    │                         │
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
| **Sandbox lifecycle** | One sandbox per run, templates, warm pools, TTL, stable identity | **kubernetes-sigs/agent-sandbox** (v1.0.x releases, but the core API is still `v1beta1` and the docs call the controller "developing"; `Sandbox`, `SandboxTemplate`, `SandboxClaim`, `SandboxWarmPool`); Google **Agent Substrate** (Shape B alternative, below); plain Jobs or Pods; CI runner pods | adopt (pin the version) |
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
| **Context / tool registry** | The curated list of what each path may load: per-path MCP server subsets, a skills and plugin allowlist, version or digest pins, re-approval when a tool's definition or description changes. The gateway's allowlists and the harness's managed settings are generated from it | A Git-versioned allowlist; ToolHive registry server; ContextForge; Docker MCP catalog. The official MCP Registry is still a preview, so don't depend on it | build |
| **Verifier service** | Deterministic checks (build, lint, focused tests, rescan) the agent calls as a tool (`verify.run`, 02) but can't see inside or reconfigure; the same checks run as the stop hook (09) | CI jobs or path-runner scripts exposed through the gateway as one opaque tool | build |
| **Staged outputs** | For any path that reads untrusted input (06, Rule of Two): the agent's writes (patch, MR, comments) are buffered as proposals, checked deterministically (diff-policy pre-check, link and secret stripping, per-run limits such as `<N>` comments or `<1>` MR), then applied by a separate step that holds the write credential | A small platform service in front of the credential broker; GitHub Agentic Workflows "safe outputs" is the reference design | build |

Uber's agent platform is an example of the registry at scale: one MCP gateway over more than 1,000 MCP servers ([Uber, adopter-reported](https://www.uber.com/blog/efficient-software-factory/)). Spotify exposes verifiers as opaque tools and blocks PR creation when they fail ([Spotify, adopter](https://engineering.atspotify.com/2025/12/feedback-loops-background-coding-agents-part-3)). GitHub Agentic Workflows buffers writes through a "safe outputs" server with per-run limits and a threat-detection job before they apply ([GitHub](https://github.blog/ai-and-ml/generative-ai/under-the-hood-security-architecture-of-github-agentic-workflows/)).

### Check against the eight-component list

The PlatformCon 2026 ADP reference architecture names eight infrastructure components ([PlatformCon](https://2026.platformcon.com/sessions/architecting-agentic-development-platforms)). Only the talk's abstract was available, so the mapping below is our reading of the names, not the talk's definitions.

| Component | Where it lives here |
|---|---|
| Identity | Run identity, delegated tokens, bot accounts (08); credential handling |
| Dispatch | Dispatcher |
| Capability | Tool servers; model + tool gateway; capabilities (02) |
| Context | Context / tool registry |
| Execution | Sandbox lifecycle; isolation runtime; agent harness |
| Evaluation | Verifier service (in the run); offline evals (10) |
| Security | Egress control; admission policy; runtime detection; staged outputs; delivery gates |
| Observability | State plane (10) |

## Three deployment shapes

### Shape A: agent as a CI job (start here)

The agent runs as a job on a **dedicated CI runner pool** in the cluster. The runner pods use the isolation runtime, the agent node pool and the agent egress policy.

- **What you get from CI for free:** triggers, short-lived pods, logs, artifacts, scoped job tokens, retries, an audit trail.
- **Limits:** jobs are batch only (no interactive or long sessions). Warm start depends on the runner. Per-run identity is tied to the CI job token model.
- **Fits:** all three MVP paths.
- **Watch:** Shape A is where the 2026 cache and OIDC pivots happened (06, T15). Agent runners must not share runners, caches or OIDC trust with release workflows.

GitLab's Duo Agent Platform is effectively Shape A as a product: flows run as CI jobs on tagged runners, and Kubernetes executors are supported. Two details need policy (09). If the optional sandbox can't create namespaces, the job logs a warning and runs "without sandbox". And `setup_script` runs outside the sandbox with the user's OAuth token ([GitLab docs](https://docs.gitlab.com/user/duo_agent_platform/flows/execution/)).

### Shape B: sandbox controller

The dispatcher creates a `SandboxClaim` from a path's `SandboxTemplate`, and agent-sandbox supplies a pod from a warm pool. The gateway and credential broker sit in front.

- **What you get:** long or interactive sessions; fast start from warm pools; a stable identity per sandbox; a natural fit for OpenShell-style supervisors.
- **Cost:** more to build and run, so move to it only when Shape A's limits bite (ADR-002).
- **Maturity:** agent-sandbox ships v1.0.x releases weekly (v1.0.13 on Dec 3, 2026), but its core API is `agents.x-k8s.io/v1beta1`, so CRD schemas can still change. Suspend and resume (v1.0.12) keep the disk, not running processes. Pin the controller version and keep it behind the dispatcher so the choice stays reversible ([agent-sandbox](https://agent-sandbox.sigs.k8s.io/docs/getting_started/overview/); [releases](https://github.com/kubernetes-sigs/agent-sandbox/releases)).
- **Alternative: Agent Substrate.** Google's actor-based control and data plane on Kubernetes (open-source v1.0; donated to the CNCF Sandbox on Nov 5, 2026). An actor holds one session's state; workers are pre-warmed pods in a shared pool; state is snapshotted and restored with gVisor checkpoint/restore. Its sub-second resume figures are vendor-reported, with no independent benchmark yet ([Google OSS](https://opensource.googleblog.com/2026/11/sandboxing-untrusted-ai-agents-at-scale.html)). Compare it with agent-sandbox before ADR-002 hardens.

### Shape C: vendor control plane + self-hosted runner pool

The vendor runs orchestration, the UI and usually inference. You run runners inside your network or cluster that **poll the vendor outbound** for work, clone the repo, and run the agent locally. Every major vendor ships a version of this:

- **Claude Code self-hosted environments** (public beta). Runners poll `api.anthropic.com` outbound only, lock to one owner, and can exit after each session so Kubernetes restarts them on a fresh disk. Repo checkouts and secrets stay on your side, but conversation content goes to the vendor ([Claude Code docs](https://code.claude.com/docs/en/self-hosted-environments)).
- **GitHub Copilot cloud agent.** Actions-based and "Remote (custom environment)" options ([GitHub docs](https://docs.github.com/en/copilot/concepts/agents/coding-agent/about-coding-agent)).
- **Cursor self-hosted workers** on Kubernetes, outbound access only ([Cursor docs](https://cursor.com/docs/cloud-agent/self-hosted-guides/kubernetes); from search snippets).
- **Devin in-VPC.** The work VM sits in your VPC; the "brain" stays in the vendor's cloud ([Devin docs](https://docs.devin.ai/enterprise/vpc/overview); from search snippets).

Shape C runner pods still get the agent pod baseline below, the agent node pool and the egress policy.

| | Shape A: CI job | Shape B: sandbox controller | Shape C: vendor control plane + own runners |
|---|---|---|---|
| Who runs orchestration | You (CI) | You (dispatcher + controller) | The vendor |
| Data residency | Code and transcripts stay in your network except model calls, which go only to authorized endpoints (T9) | Same as A | Code stays on your runners; **transcripts and usually inference leave your network** for the vendor |
| Identity | CI job token / OIDC per job | Pod SA or SPIFFE ID per sandbox (08) | Vendor-issued session identity, plus credentials your runner mints per session |
| Egress | Your allowlist | Your allowlist | Your allowlist **plus** the vendor's control-plane endpoint, which is always open |
| Policy surface | Managed settings in the runner image; your gates | Same as A | Managed settings in the runner image where the vendor supports it; vendor admin console for the rest |
| Harness choice | Any | Any | The vendor's |
| Fits | MVP paths | Long or interactive sessions | Repos whose classification allows the vendor to see transcripts; teams that want the vendor's UI |

Whether Shape C is acceptable turns on data handling: it is only an option for repos whose classification allows transcripts to leave the network (13).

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
       → agent edits files (P) → verify.run: build + test, rescan (D) ─fail→ feedback loop (≤3)
       → patch to staged outputs → diff-policy pre-check (D)
       → platform pushes branch + opens MR as bot (D)  [trailers: Agent-Run-Id, Agent-Path, Assisted-by]
  MR pipeline: normal gates + diff-policy job → code owner review (H) → merge → GitOps
  run record written at each step; trace spans for model and tool calls
```
