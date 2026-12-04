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
| **CI failure triage** | Read pipeline logs and comment | High | Medium | Posts the likely cause and a suggested fix on failed pipelines. Read-only. |
| **Vulnerability remediation** | Write, through an MR | High for unusual cases | High (rescan proves it) | Where bots fail: embedded binaries, breaking upgrades, "no fix" decisions. See 04. |
| Dependency upgrade with breaking changes | Write, through an MR | High | High (build and tests) | Picks up when the bot's MR fails CI. |
| API and manifest deprecation migration | Write, through an MR | Medium | High | For example, Kubernetes apiVersion removals, or SDK major versions. |
| Flaky test quarantine proposal | Write, through an MR | Medium | Medium | Must never delete tests; it proposes quarantine with evidence. |
| Docs and runbook drift | Write, through an MR | Medium | Low | Low risk, low verifiability. |
| Alert and incident triage summary | Read observability data | High | Low | Data sensitivity is often high. Later. |
| Plain version or digest bumps | — | **Low** | High | **Not an agent path.** Use Renovate, Dependabot or a script. |

## Recommended starting trio

1. **MR review (read-only).** Exercises the sandbox, egress, model access, identity and tracing with no write access.
2. **CI failure triage (read-only).** Same platform pieces, a different input source (CI logs), and a high-frequency signal.
3. **Vulnerability remediation (write through an MR).** The first write path. Exercises the bot account, diff policy, gates, the failure loop and outcome contracts.

Build them in that order. Before the third path opens MRs, the first two should have shown that the run, identity, egress and observability pieces work.
