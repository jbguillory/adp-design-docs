# 03: Path catalog

Status: Draft · Owner: `<name>`

This doc lists candidate paths, gives a way to score them, and recommends three to start with. The playbook's MVP program suggests "three people build three paths in three months," and says the build itself "should take closer to three weeks." Pick three paths that between them test the platform's read and write capabilities.

## Scoring

Score each candidate from 1 to 5 on each criterion. **Risk is scored inversely**: 5 means low risk.

| Criterion | Question |
|---|---|
| Frequency | How often does this work come up across the organization? |
| Toil | How much skilled time does each instance take today? |
| Judgment need | Does it really need P steps, or would a bot do? (A low score means "use a bot") |
| Verifiability | Can deterministic gates show the result is correct? |
| Blast radius (inverse) | What's the worst case if the agent is wrong or compromised? |
| Data sensitivity (inverse) | What's the highest classification of data it must read? |
| Measurability | Is there a clean success metric? |

## Candidates

| Path | Access | Judgment need | Verifiability | Notes |
|---|---|---|---|---|
| **MR review** (comments only) | Read and comment | High | Medium (comments are accepted or ignored) | Proves the platform with no write access. See 05. |
| **CI failure triage** | Read pipeline logs and comment | High | Medium | Posts the likely cause and a suggested fix on failed pipelines. Read-only. Deterministic steps prepare the input before the LLM sees it (see below). |
| **Vulnerability remediation** | Write, through an MR | High for unusual cases | High (rescan proves it) | Where bots fail: embedded binaries, breaking upgrades, "no fix" decisions. See 04. |
| Dependency upgrade with breaking changes | Write, through an MR | High | High (build and tests) | Picks up when the bot's MR fails CI. |
| API and manifest deprecation migration | Write, through an MR | Medium | High | For example, Kubernetes apiVersion removals, or SDK major versions. |
| **Fleet migration** | Write, one MR per repo | Medium to high | High (build and tests per repo) | The campaign form of the row above. Input: a migration spec, a target selector and a validation recipe. Output: one MR per target repo, plus a campaign dashboard (merged %, open, failed to produce). Orchestration (targeting, scheduling, progress) stays outside the agent. The strongest evidence of any write path: ~80% of migration code AI-authored and ~50% time saved ([Google, paper](https://arxiv.org/html/2501.06972v1)); 1,500+ merged agent PRs with 60–90% time saved ([Spotify, adopter](https://engineering.atspotify.com/2025/11/spotifys-background-coding-agent-part-1)). |
| Flaky test: diagnose and validated fix | Write, through an MR | Medium to high | Medium to high (reruns prove it) | Reproduce the flake, explain the root cause, and propose a fix that is accepted only if the test passes every one of `<N>` reruns; otherwise post the diagnosis or propose quarantine with evidence. **Test-weakening detection is mandatory**: flag diffs that loosen mocks, delete or relax assertions, or add retries or skips. Must never delete tests. Reference point: 1,115 attempted, 197 landed (~18% end to end), and developers rejected fixes that weakened tests ([FlakyGuard, paper](https://arxiv.org/html/2511.14002v1)). |
| Docs and runbook drift | Write, through an MR | Medium | Low | Low risk, low verifiability. |
| Issue to MR (small tickets) | Write, through an MR | High | Medium (depends on the repo's tests) | Only for well-scoped tickets that pass an intake filter (labelled, small, with acceptance criteria). Context is gathered deterministically before the run, and the CI loop is capped (02). Expect merge rates **below the human baseline**: 83.8% for agent PRs vs 91.0% for human PRs in one open-source sample, with rejections mostly about project context or PR size ([arXiv 2509.14745, paper](https://arxiv.org/html/2509.14745v3)). |
| Diff-aware test generation | Write tests only, through an MR | Medium | Medium (tests run; their value is harder to judge) | Generates tests aimed at a named risk in a diff (for example, mutation-guided tests), not raw coverage. Reference point: 73% of mutation-guided tests accepted, and 277 of 571 would have been discarded under a coverage-only criterion ([Meta ACH, paper](https://arxiv.org/html/2501.12862v1)). Expect lower acceptance for generic coverage tests. |
| Alert and incident triage summary | Read observability data | High | Low | Data sensitivity is often high. Later. |
| Plain version or digest bumps | — | **Low** | High | **Not an agent path.** Use Renovate, Dependabot or a script. |

**CI failure triage: prepare the input deterministically.** Before the LLM step, D steps fetch the logs, check that they are real logs (not an HTML error page or an empty response), and cut them down with fixed rules (for example, regexes that keep the failing step and the error lines). The LLM then gets a small, clean input, and its output is validated against a schema before it is posted. If any step fails, the run still produces an outcome (02). Red Hat's analyzer uses AI in 1 of 5 stages, compresses logs 95–98%, and found that unvalidated input produced fabricated diagnoses; its summary is "clean input to a simple model beats noisy input to a powerful one" ([Red Hat, adopter](https://developers.redhat.com/articles/2026/09/29/how-we-cut-ci-failure-triage-from-hours-to-minutes-using-ai)).

### Illustrative scores

A starting point using the criteria above (5 is best; risk criteria scored inversely). Re-score with your own frequency and toil data before choosing.

| Path | Frequency | Toil | Judgment need | Verifiability | Blast radius (inv) | Data sensitivity (inv) | Measurability | Total |
|---|---|---|---|---|---|---|---|---|
| MR review | 5 | 3 | 4 | 3 | 5 | 3 | 4 | 27 |
| CI failure triage | 5 | 3 | 4 | 3 | 5 | 3 | 4 | 27 |
| Vulnerability remediation | 4 | 3 | 3 | 5 | 3 | 4 | 5 | 27 |
| Dependency upgrade with breaking changes | 4 | 4 | 4 | 5 | 3 | 4 | 5 | 29 |
| Fleet migration | 3 | 5 | 4 | 5 | 3 | 4 | 5 | 29 |
| Flaky test: diagnose and validated fix | 4 | 4 | 4 | 4 | 4 | 4 | 4 | 28 |
| Docs and runbook drift | 3 | 2 | 3 | 1 | 5 | 4 | 2 | 20 |
| Issue to MR (small tickets) | 5 | 3 | 5 | 3 | 2 | 3 | 4 | 25 |
| Diff-aware test generation | 4 | 2 | 4 | 3 | 5 | 4 | 3 | 25 |
| Alert and incident triage summary | 3 | 4 | 5 | 2 | 4 | 1 | 2 | 21 |
| Plain version or digest bumps | 5 | 1 | 1 | 5 | 4 | 5 | 5 | n/a (use a bot) |

The total isn't the whole decision. Fleet migration and breaking-change upgrades score higher than the starting trio, but they write to many repos and need the write pieces proven first. The trio tests the platform's read and write capabilities in order, with the smallest blast radius. Issue to MR scores low on blast radius because its changes can touch whatever code the ticket points at.

## Recommended starting trio

1. **MR review (read-only).** Exercises the sandbox, egress, model access, identity and tracing with no write access.
2. **CI failure triage (read-only).** Same platform pieces, a different input source (CI logs), and a high-frequency signal. Also proves the deterministic input preparation and output validation that later paths reuse.
3. **Vulnerability remediation (write through an MR).** The first write path. Exercises the bot account, diff policy, gates, the failure loop and outcome contracts.

Build them in that order. Before the third path opens MRs, the first two should have shown that the run, identity, egress and observability pieces work.

## Next candidates

- **Fleet migration** is the natural fourth path once vulnerability remediation has proven the write pieces. It reuses the same bot account, gates and failure loop, and adds campaign orchestration. Plan reviewer capacity first (11): a campaign produces many MRs at once.
- **Flaky test: diagnose and validated fix** extends CI failure triage from a comment to an MR, once test-weakening detection is in the diff policy (09).
- **Issue to MR** and **diff-aware test generation** come later. Both have weaker verifiability, and both should be judged against the human merge rate for the same repos, not against 100%.
