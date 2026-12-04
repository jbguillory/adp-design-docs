# ADR-002: Execution shape (CI job vs sandbox controller)

Status: Proposed · Date: `<date>`

## Context

Runs need an isolated, short-lived, attributable environment. See 07 for the two shapes.

## Options

### A: Agent as a CI job on a dedicated, isolated runner pool
- **Pros:**
  - Triggers, logs, artifacts, retries and scoped job tokens already exist.
  - Teams already know the model.
  - Fastest route to the MVP.
- **Cons:**
  - Batch only: no interactive or long-lived sessions.
  - Cold starts.
  - Identity and tokens follow the CI system's model.
  - Harder to put a supervisor or credential proxy alongside the agent.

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

### C: Both
Shape A for batch paths, Shape B for interactive or long-running paths, with one path runner contract shared by both.

## Default recommendation

**A for the MVP. Move to C** in the production readiness program if any of these applies:

- you need interactive sessions;
- start latency hurts;
- you adopt proxy-side credential injection.

## Revisit when

- A path needs more than about 60 minutes or human interaction mid-run.
- Agent runs crowd out the CI runner pool.
- You adopt ADR-006 option C.

## Sources

- [agent-sandbox](https://github.com/kubernetes-sigs/agent-sandbox)
- [agent-sandbox docs](https://agent-sandbox.sigs.k8s.io/docs/getting_started/overview/)
