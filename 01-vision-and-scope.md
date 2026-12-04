# 01: Vision and scope

Status: Draft · Owner: `<name>` · Reviewers: `<platform, security, compliance>` · Last reviewed: `<date>`

## Problem

Recurring engineering work, such as dependency and vulnerability remediation, review, CI failure triage and migrations, takes skilled time and builds queues. Coding agents can already do parts of it. Today, though, they usually run:

- on laptops, with the developer's personal credentials;
- with no record of what they did or on whose behalf;
- with guardrails that vary per person;
- producing output that either bypasses the delivery system or floods it.

## Vision

Agents are another kind of platform user. They do recurring work through **governed paths**. Their output enters the same delivery system as human work: as a proposed change, checked by the same gates and approved by a human.

## Target autonomy level

| Level | Human role | In scope? |
|---|---|---|
| 1. Human in the loop | Drives the agent interactively and approves each step | Already happens on laptops; out of scope for the platform |
| **2. Human on the loop** | **Starts or allows runs and decides what advances (reviews and merges)** | **Target for the first year** |
| 3. Human as orchestrator | Sets policy; signals start runs; low-risk outcomes advance on policy | Later, only for specific outcomes whose metrics justify it (see 12) |
| 4. Fully autonomous | Designs guardrails only | Out of scope |

## Goals

- **G1:** Run agent work in isolated, short-lived, attributable sandboxes, never on shared or personal credentials.
- **G2:** Deliver 3 production paths (see 03), each with an outcome contract, gates and metrics.
- **G3:** Every agent change reaches an environment only through an MR, the existing CI gates and human approval.
- **G4:** Every run can be traced end to end: trigger → principal → model calls → tool calls → commits → MR → reviewer.
- **G5:** Measure value and cost per path (acceptance rate, time to outcome, human minutes, spend), and use those numbers to decide whether to scale.

## Non-goals

- Agents merging, approving, deploying, or holding credentials to clusters or cloud accounts.
- A separate "AI platform" next to the existing one. Agents use the existing CI, registry, GitOps and policy stack.
- A general chat assistant or IDE replacement.
- Replacing human code review for agent changes.
- Building our own model or agent framework.

## Principles

1. **Proposals, not actions.** Git is the only write path. Agents get no deploy or cluster-admin credentials.
2. **Deterministic gates around probabilistic steps.** Use the agent only for the steps that need judgment. Where a script or bot does the job (Renovate, Dependabot, codemods), use the script or bot.
3. **Treat every input as untrusted.** Issues, diffs, changelogs, scan output and web pages can carry prompt injection. Design as if injection succeeds, and limit what a successful injection can do.
4. **Least privilege per run.** Credentials are short-lived, scoped to the path and preferably never visible to the agent. Network egress is denied by default.
5. **Everything is attributable.** Every run has an identity, a principal it acts for, and an append-only record.
6. **Validation before scale.** Don't raise volume until CI and reviewers can absorb it (see 11).
7. **Extend the platform you have.** Reuse identity, policy, CI, registry and observability.
8. **The model is replaceable.** Put model access behind a gateway, and pin model versions per path version.
9. **Measure outcomes, not activity.** Count merged fixes and time saved, not tokens or MRs opened.

## Success measures

| Measure | Target |
|---|---|
| MR acceptance rate per write path | `≥ <60>%` before scaling a path |
| Gate bypasses | 0 |
| Time from trigger to merged outcome | `<baseline> → <target>` |
| Human minutes per accepted MR | `< <baseline manual time>` |
| Cost per accepted outcome | `< <budget>` |
| Runs with a complete attribution chain | 100% |

## Assumptions

- Kubernetes clusters run by the platform team, with a node pool that can be dedicated to agent runs.
- Git hosting with MRs, protected branches and code owners.
- CI with existing gates: build, test, image scanning, SBOM and policy checks.
- An artifact registry with proxy caches for upstream ecosystems.
- GitOps delivery to environments.
- An identity provider that supports OAuth 2.0 token exchange (RFC 8693) or an equivalent.
- A model endpoint authorized for the classification of code the agents will read (ADR-004).

## Top risks

- **Prompt injection leads to a harmful but plausible-looking MR.** Mitigated by gates, diff policy and human review (06).
- **Review fatigue, so humans rubber-stamp agent MRs.** Mitigated by small diffs, structured evidence and volume caps (11).
- **Agent MRs saturate CI.** Mitigated by validating in the sandbox first and capping concurrency (11).
- **Tool churn, since the 0.x tools change quickly.** Mitigated by a thin integration layer and an ADR for each tool.
- **Cost runs away.** Mitigated by per-run and per-path budgets (09).
