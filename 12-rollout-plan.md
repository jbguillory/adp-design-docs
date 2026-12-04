# 12: Rollout plan

Status: Draft · Owner: `<platform lead>`

The plan follows the three programs in the *Thinking in Platforms* playbook: **MVP Program → Production Readiness Program → Platform Scaling Program.** Durations are estimates.

## Program 1: MVP (≈ 3 months; 3 people; 3 paths)

The playbook's "3x3x3": three people build three paths in three months. Its MVP step is "Three paths, roughly two weeks each, one team, no generalization."

**Team:** one person acting as product manager (a pilot team's needs, interviews, metrics); one "calm builder" (platform and systems); one security or compliance partner, part-time but involved from the start.

**Scope:**

- Shape A only: agents run as CI jobs on a dedicated, isolated runner pool (ADR-002).
- **Paths:**
  - MR review (read-only);
  - CI failure triage (read-only);
  - vulnerability remediation (MRs), in that order;
  - for **one pilot team**, on `<2–5>` repos.
- **Pick pilot repos that agents can succeed in:** good test coverage, fast CI, loose coupling. [DORA 2025](https://blog.google/technology/developers/dora-report-2025/) calls AI an "amplifier" of existing practices, and [Spotify](https://engineering.atspotify.com/2026/6/code-with-claude-coding-is-no-longer-the-constraint) reports agents do measurably worse in fragmented codebases. A pilot on a repo with weak tests measures the repo, not the platform.
- Model access through the gateway, or directly with workload identity if the gateway isn't ready (record that as debt).
- Run records as structured logs; basic dashboards.
- Diff-policy CI job; harness managed settings and hooks.

**Exit criteria:**

- [ ] Each path has ≥ `<30>` real runs, and a filled-in path record (02).
- [ ] The read-only paths have a noise rate below `<40>%`.
- [ ] The remediation path's acceptance rate is ≥ `<50>%`, with no false "fixed".
- [ ] Zero gate bypasses; every run is attributable end to end.
- [ ] Threat model (06) reviewed by security; residual risks accepted in writing.
- [ ] The pilot team says they'd keep using it. (The playbook's MVP test is that users "would use it daily and recommend it.")

## Program 2: Production readiness (≈ 3 months)

Adds the book's three production-readiness layers.

| Layer | Work |
|---|---|
| **Identity** (08) | Per-path workload identity; token exchange for on-behalf-of; per-path bot accounts with fixed roles; signed bot commits; revocation runbook and **game day** |
| **Policy** (09) | Gateway tool and model allowlists; full budgets; kill switch at all scopes; runtime detection profiles; admission baseline enforced |
| **State** (10) | Append-only run-record store; OTel traces end to end; scorecards; offline eval harness with eval sets per path; shadow and canary process |

**Also in this program:**

- Spike the credential-injection approach (ADR-006). Adopt it if it meets the bar.
- Decide whether Shape B is needed (ADR-002). If so, build it with agent-sandbox and warm pools.
- Compliance artifacts:
  - control mapping (06 and 14);
  - data flow diagram;
  - system boundary and asset categorization update (14);
  - model endpoint authorization record (ADR-004);
  - evidence retention sized to the strictest framework that applies.
- Write runbooks: stuck run, runaway cost, suspected injection, compromised bot token, model endpoint outage.

**Exit criteria:**

- [ ] Every item in 08, 09 and 10 is implemented or has an accepted exception.
- [ ] The game day showed path disable, bot revocation and full stop all working within `<15>` min.
- [ ] Offline eval blocks a deliberately regressed path version.
- [ ] Security and compliance sign-off.

## Program 3: Scaling (ongoing)

- **Onboarding loop:** the playbook's phases are "preparation, onboarding, refinement". It also says to "Expect 10–20 repetitions before self-service onboarding is realistic." Onboard teams one at a time until opting in is self-service: a repo file declares which paths, with what limits.
- **More paths** from the catalog (03), each through the path lifecycle (02).
- **Scale volume** only when the capacity criteria in 11 hold.
- **Level 3 pilots:** signal-triggered runs whose outcomes advance under the autonomy policy (09), one narrow change class at a time, each with an ADR.
- **ROI review** quarterly (10). Retire paths whose ROI stays below 1.

## Anti-patterns to avoid

- Building a general agent platform before three paths exist. ("No generalization" in the MVP.)
- Giving any path write access before the read-only paths have proved the platform.
- Raising volume to show adoption while acceptance or review time is getting worse.
- Letting each team bring its own harness, keys and config. That rebuilds the laptop situation this platform replaces.
- Measuring MRs opened or tokens used instead of accepted outcomes.
- Relying on prompt-level guardrails ("don't touch CI config") instead of infrastructure ones (diff policy, missing credentials, egress policy). Prompt instructions are not a control.
- Running agents on laptops or on shared CI runners. Laptops are [Ona's](https://ona.com/guides/background-agents) (vendor) "false summit": individuals speed up, the organization doesn't. Shared runners let an agent job reach caches and credentials that release jobs use.
- Unconditional global rules that load into every run and fill the context window. Scope rules to paths and directories.
- Oversized tool sets. Give each path the smallest set of tools and MCP servers it needs (Stripe's "smaller box").
- Unbounded CI loops. Cap the rounds ([Stripe](https://stripe.dev/blog/minions-stripes-one-shot-end-to-end-coding-agents-part-2) allows two) and hand the failure to a human after that.
