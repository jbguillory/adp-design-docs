# ADR-002: Execution shape (CI job vs sandbox controller)

Status: Proposed · Date: `<date>`

## Context

Runs need an isolated, short-lived, attributable environment. See 07 for the shapes.

## Options

### A: Agent as a CI job on a dedicated, isolated runner pool
- **Pros:**
  - Triggers, logs, artifacts, retries and scoped job tokens already exist.
  - Teams already know the model.
  - Fastest route to the MVP.
  - Products already package this shape. GitLab's Duo Agent Platform runs flows as CI jobs on `gitlab--duo`-tagged runners, with Kubernetes executors supported.
- **Cons:**
  - Batch only: no interactive or long-lived sessions.
  - Cold starts.
  - Identity and tokens follow the CI system's model.
  - Harder to put a supervisor or credential proxy alongside the agent.
  - Shared CI infrastructure is an attack path. In the 2026 TanStack and Cline incidents, attackers pivoted through a shared CI cache or the OIDC token of a trusted workflow to publish packages. Agent jobs must not share runners, caches or publish-capable OIDC trust with release workflows.
  - Packaged sandboxes can fail open. GitLab Duo flows log a warning and run "without sandbox" if the runner can't create the namespaces, and `setup_script` runs outside the sandbox with the user's OAuth token. The platform must make a missing sandbox fail the run.

### B: Sandbox controller (kubernetes-sigs/agent-sandbox)
- **Pros:**
  - `SandboxTemplate` per path; `SandboxClaim` per run.
  - Warm pools for fast starts.
  - Stable per-sandbox identity.
  - Interactive and long sessions.
  - The base that OpenShell-style supervisors build on.
- **Cons:**
  - You build the dispatcher, the result handling and the lifecycle glue.
  - More moving parts to operate.
  - **Maturity:** releases are on a weekly v1.0.x cadence (v1.0.13 as of Dec 2026), but the core `Sandbox` API is still `v1beta1` and the project calls the controller "developing". CRD schemas may still change, so pin the controller version and keep it behind the platform's own dispatcher.
  - Suspend/resume (v1.0.12) keeps the claim and volumes but not running processes or memory, unless paired with pod snapshots (GKE-specific as of Dec 2026).
- Maturity / version checked: v1.0.13, Dec 2026; verify against current releases.

**Alternative for Shape B: Agent Substrate (Google, open source).** An actor-based control and data plane on Kubernetes. An actor holds one session's state; it runs on pre-warmed worker pods and is snapshotted and restored with gVisor checkpoint/restore. It is v1.0 and entered the CNCF Sandbox in Nov 2026. On GKE it has been available for non-production use since Sep 2026; production availability is reportedly by allowlist (search snippet). Google's resume-latency claims (sub-second) are vendor-reported and not independently benchmarked. Its model differs from agent-sandbox's Sandbox/Claim/WarmPool, so pick one before building the dispatcher.

### C: Both A and B (Shapes A + B in 07)
Shape A for batch paths, Shape B for interactive or long-running paths, with one path runner contract shared by both.

### D: Vendor control plane + self-hosted runner pool (Shape C in 07)
The vendor hosts orchestration, UI and usually inference. The organization runs runners in its own network or cluster that poll the vendor outbound. Examples: Claude Code self-hosted environments (public beta), Cursor self-hosted workers and Devin in-VPC (both snippet-level), and GitHub Copilot cloud agent's custom environments.
- **Pros:**
  - Little to build: the vendor supplies dispatch, UI and session handling.
  - Outbound-only connectivity; the vendor never connects into the network.
  - Repo checkouts, artifacts and secrets stay on your infrastructure. Claude Code runners lock to one owner and can exit after each session so Kubernetes restarts them on a fresh disk.
- **Cons:**
  - **Conversation content (prompts, code excerpts, tool output) still goes to the vendor.** For regulated code this decides the option, not convenience (ADR-004).
  - The vendor's control plane, identity model and policy surface replace yours; check how its runners fit ADR-006 (credential injection, egress) and your audit needs.
  - Product maturity varies (public beta or snippet-level docs as of Dec 2026).
- Maturity / version checked: as of Dec 2026; verify against current vendor docs.

## Default recommendation

**A for the MVP** (unchanged), on runners that share no cache, runner or OIDC trust with release workflows, and with any missing sandbox failing the run. **Move to C (run Shapes A and B side by side)** in the production readiness program if any of these applies:

- you need interactive sessions;
- start latency hurts;
- you adopt proxy-side credential injection.

Consider **D (Shape C in 07)** only where the data classification allows transcripts to leave the network (ADR-004).

## Consequences

- Fail-closed sandbox startup becomes a platform requirement, regardless of what a packaged product defaults to.
- Choosing B means tracking a `v1beta1` API or choosing between agent-sandbox and Agent Substrate; the dispatcher abstraction keeps that reversible.
- D trades build effort for vendor dependency and data leaving the network.

## Revisit when

- A path needs more than about 60 minutes or human interaction mid-run.
- Agent runs crowd out the CI runner pool.
- You adopt ADR-006 option C.
- Agent CI runners turn out to share caches, runners or OIDC trust with release workflows (the cache/OIDC pivot seen in the TanStack and Cline incidents).
- agent-sandbox's core API reaches `v1`, or Agent Substrate is supported on your distribution.

## Sources

- [agent-sandbox](https://github.com/kubernetes-sigs/agent-sandbox)
- [agent-sandbox docs](https://agent-sandbox.sigs.k8s.io/docs/getting_started/overview/)
- [agent-sandbox releases](https://github.com/kubernetes-sigs/agent-sandbox/releases)
- [Google Open Source: Sandboxing untrusted AI agents at scale (Agent Substrate)](https://opensource.googleblog.com/2026/11/sandboxing-untrusted-ai-agents-at-scale.html)
- [GKE: About Agent Substrate](https://docs.cloud.google.com/kubernetes-engine/ai-ml/about-agent-substrate)
- [Claude Code: self-hosted environments](https://code.claude.com/docs/en/self-hosted-environments)
- [Cursor: self-hosted workers on Kubernetes (snippet-level)](https://cursor.com/docs/cloud-agent/self-hosted-guides/kubernetes)
- [Devin: VPC deployment (snippet-level)](https://docs.devin.ai/enterprise/vpc/overview)
- [GitHub: About Copilot coding agent](https://docs.github.com/en/copilot/concepts/agents/coding-agent/about-coding-agent)
- [GitLab: Configure flow execution](https://docs.gitlab.com/user/duo_agent_platform/flows/execution/)
- [TanStack npm compromise postmortem](https://tanstack.com/blog/npm-supply-chain-compromise-postmortem)
- [Cline: unauthorized npm publish postmortem](https://cline.bot/blog/post-mortem-unauthorized-cline-cli-npm)
