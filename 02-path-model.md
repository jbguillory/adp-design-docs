# 02: Path model

Status: Draft · Owner: `<name>`

This doc defines how agent work is described, so that every path is designed, reviewed and measured the same way.

## What a path is

A **path** is "a reusable, governed way to get a recurring piece of work from a defined input to a guaranteed output, with the organization's constraints encoded inside it" (*Thinking in Platforms* playbook). An agent path is a path where one or more steps need judgment from a model.

## Step types

Every step in a path is one of:

| Type | Meaning | Examples |
|---|---|---|
| **D**: deterministic | A script, tool or API whose result is predictable | Fetch the finding, parse the SBOM, run the build, rescan, open the MR |
| **P**: probabilistic | Agent judgment | Find where a vulnerable package really comes from, adapt code to a breaking API change, write a review comment |
| **H**: human | A decision a person makes | Approve and merge, accept a risk, label an MR for review |

Rules:

- **Use D wherever possible.** If every step is D, it's an automation, not an agent path: use a bot or a script. Agents earn their cost on the P steps: the cases bots fail on, such as breaking changes, ambiguous origins and "no fix exists" decisions.
- **Every P step is followed by a D gate before its output leaves the sandbox.**
- **Every path ends in an H step** at Level 2. At Level 3, policy can replace H for specific outcomes (see 09).
- **Optional scope judge before the MR.** A write path can add a P step that compares the final diff with the run's intent and vetoes changes outside it: unrelated refactors, disabled or skipped tests, edits to files the task didn't need. On a veto, the agent gets the judge's reason and one chance to correct; otherwise the run ends in `report:needs-human`. Budget for vetoes: Spotify's judge vetoes about 25% of sessions, and the agent self-corrects after about half of them ([Spotify, adopter](https://engineering.atspotify.com/2025/12/feedback-loops-background-coding-agents-part-3)). The judge is a P step, so it adds a check but never replaces the D gates or human review.

The PlatformCon talks use a similar split (deterministic, probabilistic and hybrid paths). In practice almost every useful agent path is **hybrid**: a deterministic frame around a probabilistic core.

## Outcome contract

A path lists **every** outcome it can produce. "No change" outcomes are first-class. A run that ends in a clear report is a success.

**Never silently drop.** Every trigger that starts a run ends in exactly one outcome from the list, even when the agent, a tool or the input fails. If the run crashes or its output fails validation, the dispatcher emits a catch-all `report:needs-human` with whatever evidence exists. Red Hat's CI failure analyzer uses the same rule: the system "must never silently drop a failure" ([Red Hat, adopter](https://developers.redhat.com/articles/2026/09/29/how-we-cut-ci-failure-triage-from-hours-to-minutes-using-ai)).

Common outcomes:

| Outcome | Meaning |
|---|---|
| `mr-opened` / `mr-updated` | A proposed change that passed the gates |
| `comment-posted` | A read-only result |
| `report:blocked-upstream` | No fix is available from an approved source; the evidence is attached |
| `report:not-applicable` | The finding or input doesn't apply; the evidence is attached. **Never auto-suppress**: propose a suppression through an MR. |
| `report:needs-human` | The retry budget ran out, the same error repeated, the work is out of scope, or the run failed unexpectedly; the attempt and the blocker are attached |
| `aborted:policy` | A guardrail stopped the run (budget, egress, disallowed file); security is alerted if the cause is unusual |

## Failure loop

```
P step → D gate ──pass──→ next step
              └─fail──→ gate output fed back to the agent (attempt n+1)
                        n > retry budget, or same error repeated → report:needs-human
```

The loop is **bounded by default**. Returns diminish quickly, and an unbounded loop burns CI capacity and budget.

| Limit | Default | Reference point |
|---|---|---|
| In-sandbox gate retries | `<3>` per path | — |
| CI rounds after the MR is pushed | `≤ <2>` | Stripe caps runs at two CI rounds, then hands back to a human ([Stripe, adopter](https://stripe.dev/blog/minions-stripes-one-shot-end-to-end-coding-agents)) |
| Same error repeated | Hand off after `<3>` consecutive identical failures, even if retries remain | A dependency-upgrade agent hands off after the same error repeats more than 3× ([arXiv 2510.03480, paper](https://arxiv.org/html/2510.03480v2)) |

- A path can raise these limits only in its path record, with a reason.
- The feedback the agent gets is the gate's **own output**: build log tail, scanner diff, test failures. Don't summarize it, but deterministic trimming (for example, keeping the failing test's output) is fine.
- The same consecutive-failure limit applies to hooks inside the harness, so a run can't loop forever.

## Capabilities

Paths are built from reusable **capabilities**. A capability is "deterministic, bounded, and explicit about what it doesn't do." Each one is a tool, script or service with a documented interface, owned by the platform team, and shared across paths.

| Capability | Interface | Explicitly does NOT |
|---|---|---|
| `sandbox.run` | Start an isolated run from a path definition | Reuse a sandbox across runs |
| `repo.checkout` | Clone a repo at a ref into the sandbox (read-only token) | Push |
| `repo.propose` | Commit, push a branch and open or update an MR as the path's bot | Merge, approve, or push to protected branches |
| `repo.comment` | Post an MR comment or inline note | Approve, resolve threads or change labels outside an allowlist |
| `build.local` | Build or test in the sandbox with the repo's own tooling | Reach the network beyond the registry proxies |
| `scan.image` / `scan.sbom` | Run the same scanners and versions as CI | Suppress findings |
| `sbom.locate` | Map a package to the layer and file it comes from | Guess; it returns "unknown" when unsure |
| `vuln.intel` | CVE details, fixed versions, exploit data (EPSS, KEV) and a remediation plan | Decide; it informs |
| `registry.query` | List tags and digests and fetch SBOMs from approved registries only | Pull from unapproved sources |
| `ci.results` | Read pipeline and job status and logs | Retry or cancel jobs |
| `verify.run` | Run the path's deterministic verifiers (build, format, lint, tests, rescan) and return pass/fail plus trimmed output. The agent can call it as often as its budget allows. | Expose its configuration or let the agent edit it. The agent sees results, not the verifier's internals, so it can't tune its change to the check. |

**Verifiers and the stop hook.** `verify.run` is the agent's way to check its own work before the D gate does. The same verifiers also run as a **stop hook**: when the agent says it's done, the harness runs them, and if any fail, the run can't reach `repo.propose`. A failed stop hook goes back into the failure loop like any other gate. Spotify uses this pattern: verifiers are picked from the repo's contents, and a stop hook blocks PR creation if they fail ([Spotify, adopter](https://engineering.atspotify.com/2025/12/feedback-loops-background-coding-agents-part-3)).

## Path lifecycle

`proposed → pilot (1 repo, 1 team) → limited (opt-in repos) → general → (demoted | retired)`

- A path moves up only by meeting the exit criteria in its path record.
- It is **demoted** automatically when its metrics fall below thresholds, such as acceptance rate or gate-catch rate.
- Changing a path's model, prompt, harness version or tools creates a new **path version** and requires an offline eval run (10).

## Path record template

Copy this for each path. Docs 04 and 05 are filled-in examples.

```markdown
# Path: <name>  (version <x.y>)

Owner: <team>    Status: proposed | pilot | limited | general    Level: 2 | 3

## Intent
One sentence: which recurring work, for whom, and why an agent rather than a script.

## Trigger
Event source, filter, dedupe key, rate limit.

## Input contract
The fields the run receives, with types and sources. What is untrusted.

## Output contract
The full list of outcomes (see 02) and what each one contains, including the catch-all for failed runs.

## Steps
| # | Type (D/P/H) | Step | Capability / tool | Gate after |

## Guardrails
- Files the path may change (allowlist), and files it must never change
- Tools allowed (allowlist at the gateway)
- Egress allowlist
- Verifiers the agent can call and the stop hook runs; scope judge on or off
- Budgets: wall-clock, tokens, tool calls, retries, CI rounds, per-day spend

## Identity
Run identity, bot account and scope, the principal it acts for.

## Data
Highest data classification the path reads; the model endpoint it is authorized for.

## Metrics and thresholds
The metrics, the promotion criteria and the demotion criteria.

## Failure and escalation
Retry budget, CI-round cap, repeated-error limit, who gets needs-human reports, kill switch.

## Evaluation set
Where the offline cases live and how many there are.
```
