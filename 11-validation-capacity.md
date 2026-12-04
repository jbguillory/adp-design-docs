# 11: Validation capacity

Status: Draft · Owner: `<platform>`

Von Grünberg's warning: teams that start sending work to agents at scale "hit a wall fast". CI gets saturated, and review queues explode. Agents are cheap to start; validating their work is not. Plan **validation capacity before agent capacity**.

## Load model

For each path:

```
CI minutes/day   = runs/day × P(mr) × (1 + pushes per MR after open) × pipeline minutes
review min/day   = runs/day × P(mr) × review minutes per MR
sandbox min/day  = runs/day × avg run minutes          (agent pool, not shared CI)
model spend/day  = runs/day × avg tokens × price
```

Fill in a table before turning a path on for more repos:

| Path | Runs/day | P(mr) | Pipeline min | Review min/MR | CI min/day | Review min/day | Reviewers available (min/day) |
|---|---|---|---|---|---|---|---|
| `<path>` | | | | | | | |

**Rule:** review min/day must stay below `<20>%` of the available reviewer time of the teams that receive the MRs. CI minutes/day must fit within the agent CI budget.

## Throttles

| Control | Where | Effect |
|---|---|---|
| **Validate in the sandbox first** | Harness hooks (09) | Build, test and rescan run inside the sandbox before an MR exists, so failed attempts never reach shared CI |
| Concurrency caps | Dispatcher | Per path, per repo, global |
| One open agent MR per dedupe key; update instead of reopening | Dispatcher | Prevents MR storms |
| Max open agent MRs per repo | Dispatcher | Protects reviewers |
| Batching | Dispatcher | Related findings in one MR (for example, everything fixed by the same base-image bump) |
| Priority | Dispatcher | Severity, exploitability (KEV, EPSS) and exposure decide the order when capacity is short |
| Separate CI runner pool for agent MRs | CI | Agent load can't starve human pipelines |
| Off-peak scheduling | Dispatcher | Non-urgent paths run outside working hours, and their MRs are waiting for reviewers in the morning |
| Small diffs | Path policy | Reviews stay fast and meaningful |

## Making review cheaper (without making it weaker)

Every agent MR description follows a fixed template:

1. **What and why**, in one line.
2. **Evidence:**
   - the before and after scan or test result;
   - the gate outputs;
   - the origin analysis.
3. **Risk:** what could break, and the rollback.
4. **What the agent did NOT do** (for example, "did not change tests or CI").
5. **The run ID**, with links to the trace and transcript.

Reviewers should be able to decide in under `<10>` minutes. If they routinely can't, the path is producing changes that are too large or too ambiguous; fix the path, don't add reviewers.

## When to scale up a path

Increase volume (more repos, higher rate limits) only when **all** of these hold for `<30>` days:

- Acceptance rate ≥ the promotion threshold.
- Median review time ≤ the target.
- CI minutes and reviewer load ≤ the limits above, with headroom for 2× volume.
- No gate bypasses and no unexplained policy aborts.
- The latest audit sample (10) found no rubber-stamped defects.
