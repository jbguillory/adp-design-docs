# 09: Policy

Status: Draft · Owner: `<platform + security>`

The book's production-readiness layer for policy says: "One part of the system doesn't trust another's output without checking it." This applies at every layer. No single layer is trusted on its own, and each assumes the one before it may have failed.

## Policy layers (inside out)

| # | Layer | Enforced by | What it decides | Agent can change it? |
|---|---|---|---|---|
| L1 | **Path policy** | Path definition (versioned in Git) | Triggers, tools, file allowlist, budgets, retry limit, outcomes | No (MR to the platform repo, reviewed) |
| L2 | **Harness policy** | Managed (admin) settings for the harness, plus hooks | Which built-in tools and commands are allowed or denied; hooks that run D checks after edits and before finishing | No: managed settings beat repo and user settings |
| L3 | **Tool policy** | Gateway | Which tools and MCP servers each path may call, with which arguments; rate limits | No |
| L4 | **Network policy** | CNI / mesh / egress proxy | Which hosts the sandbox may reach | No |
| L5 | **Admission policy** | Admission controller | The pod baseline (07): runtime class, security context, image source | No |
| L6 | **Runtime detection** | eBPF sensor | Alerts or kills on processes, files or connections outside the path's profile | No |
| L7 | **Delivery gates** | CI | Build, tests, scans, SBOM and license policy, **diff policy for agent bots** | No: gates live in protected config, with code owners |
| L8 | **Human approval** | Git host protected branches | Merge | No |
| L9 | **Autonomy policy** | Control plane | Which outcomes may advance without L8 (Level 3 only) | No |

Every policy is **code in Git**, reviewed like any change. An agent may *propose* a policy change through an MR, like anything else, but it never applies one.

## Harness hooks (L2): deterministic checks inside the loop

Hooks catch mistakes early and cheaply, before shared CI sees them:

- **After every file edit:**
  - parse or lint the edited file;
  - reject edits to denied paths (a second layer behind the diff policy).
- **Before the agent may finish:**
  - run the path's fast gates (build, focused tests, rescan) and send failures back to the agent;
  - stop blocking after `<3>` consecutive failures and end with `report:needs-human`, so a run can't loop forever.
- **Before a command runs:** deny network tools (`curl`, `wget`, `nc`, …), package-manager installs from non-proxy sources, and `git push` (pushing is the platform's job, not the agent's).

## Diff policy (L7)

A CI job that runs only for MRs authored by agent bots. It fails the MR if:

- a changed file is outside the path's allowlist, or on the global denylist (CI config, scanner ignore files, CODEOWNERS, policy, test deletions);
- the diff exceeds the path's size limit;
- a dependency is added from a source outside the approved registries;
- a version is downgraded, or a pre-release version is introduced;
- commits lack the run trailers or a valid bot signature.

## Budgets (L1, enforced at the dispatcher, the gateway and the runtime)

| Budget | Enforced by | Default |
|---|---|---|
| Wall clock per run | `activeDeadlineSeconds` / CI timeout | `<30 min>` |
| Tokens per run | Gateway | `<N>` |
| Tool calls per run | Gateway / harness | `<N>` |
| Retries per run | Harness hook / path runner | 3 |
| Spend per path per day | Gateway | `<$>` |
| Concurrent runs per path / per repo | Dispatcher | `<N>` / `<N>` |
| Open agent MRs per repo | Dispatcher | `<N>` |

A budget hit ends the run as `aborted:policy`, posts the partial report, and emits a metric. Repeated hits page the path owner.

## Kill switch

| Scope | Mechanism |
|---|---|
| One path | A flag in the path definition, read by the dispatcher. No new runs start; running runs get a cancel signal. |
| All paths | A global dispatcher flag, and the agent runner pool scaled to 0 |
| Model access | A gateway route deny |
| Git writes | Bot accounts blocked |

## Autonomy policy (L9, Level 3 only, later)

An outcome may skip human merge only if **all** of these are true:

- the path has been `general` for `<90>` days and stayed above its promotion thresholds;
- the change belongs to a specific narrow class (for example, a base-image digest bump within the same tag where the rescan is clean and tests pass);
- the target is not a production branch in a regulated environment, or the environment's compliance regime explicitly allows it;
- automatic rollback exists, and a sample of merged changes is audited after the fact.

Start with **none**. Add classes one at a time, each through an ADR.
