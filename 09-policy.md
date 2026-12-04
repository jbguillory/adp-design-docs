# 09: Policy

Status: Draft · Owner: `<platform + security>`

The book's production-readiness layer for policy says: "One part of the system doesn't trust another's output without checking it." This applies at every layer. No single layer is trusted on its own, and each assumes the one before it may have failed.

## Policy layers (inside out)

| # | Layer | Enforced by | What it decides | Agent can change it? |
|---|---|---|---|---|
| L1 | **Path policy** | Path definition (versioned in Git) | Triggers, tools, file allowlist, budgets, retry limit, outcomes | No (MR to the platform repo, reviewed) |
| L2 | **Harness policy** | Managed (admin) settings baked into the runner image, plus hooks | Which built-in tools and commands are allowed or denied; that repo config is not loaded; hooks that run D checks after edits and before finishing | No: managed settings beat repo and user settings |
| L3 | **Tool policy** | Gateway, from the context / tool registry (07); staged outputs | Which tools, MCP servers and skills each path may call, with which arguments; rate limits; per-run write limits | No |
| L4 | **Network policy** | CNI / mesh / egress proxy | Which hosts the sandbox may reach | No |
| L5 | **Admission policy** | Admission controller | The pod baseline (07): runtime class, security context, image source | No |
| L6 | **Runtime detection** | eBPF sensor | Alerts or kills on processes, files or connections outside the path's profile | No |
| L7 | **Delivery gates** | CI | Build, tests, scans, SBOM and license policy, **diff policy for agent bots** | No: gates live in protected config, with code owners |
| L8 | **Human approval** | Git host protected branches | Merge | No |
| L9 | **Autonomy policy** | Control plane | Which outcomes may advance without L8 (Level 3 only) | No |

Every policy is **code in Git**, reviewed like any change. An agent may *propose* a policy change through an MR, like anything else, but it never applies one.

## Harness configuration (L2)

Headless harnesses skip the interactive trust prompts, so repo files can configure the agent unless the platform stops them (06, T13 and T14). As of Dec 2026, a Claude Code `-p` session without `--bare` runs the hooks in the repo's `.claude/settings.json` and connects the servers in its `.mcp.json`, with no trust dialog ([Claude Code headless docs](https://code.claude.com/docs/en/headless)). Harness flags change monthly, so verify every flag below against current docs.

- **Don't load repo config.** Run with `--bare`, or with an explicit MCP config, so repo hooks, MCP servers and settings don't load. Codex loads project config and MCP servers only with `--trust`, so don't pass it ([Codex docs](https://learn.chatgpt.com/docs/non-interactive-mode)).
- **Deny instead of prompting.** Use `--permission-mode dontAsk`, which the docs describe as "useful for locked-down CI runs", with an explicit tool allowlist.
- **Bake managed settings into the runner image.** They take precedence over everything else.
- **Fail the run on MCP errors.** The `system/init` event reports `mcp_server_errors`; a non-empty list ends the run as `aborted:policy`.
- **No model API keys in job-level environment variables** in workflows that run repo code. Both vendors say this. Keys live at the gateway (ADR-006).
- **Fail closed if the sandbox can't start.** The runner and admission policy (L5) refuse to run an agent step without the isolation runtime. GitLab Duo flows log a warning and run "without sandbox" when they can't create namespaces; that must be an error here ([GitLab docs](https://docs.gitlab.com/user/duo_agent_platform/flows/execution/)).
- **Setup steps hold no tokens.** Anything that runs before or outside the sandbox (GitLab's `setup_script` runs outside it with the user's OAuth token) gets no user or service credentials.
- **No comment loops.** Where MR comments trigger automation (Atlantis, Terraform Cloud, `issue_comment` workflows), turn off agent comment replies, and set that automation to ignore agent bot accounts ([Claude Code docs](https://code.claude.com/docs/en/claude-code-on-the-web)).

**Trade-off to record in ADR-001:** `--bare` also disables hooks passed with `--settings`, plugin hooks and Agent SDK hook callbacks. The docs don't say whether managed-settings hooks run under `--bare`. Pick one:

- `--bare` plus an explicit MCP config, with the in-loop checks moved to the verifier tool and the stop hook enforced by the path runner; or
- no `--bare`, with hooks only in managed settings, and a platform step that fails the run if the checkout contains agent-config files the path doesn't expect.

## Harness hooks (L2): deterministic checks inside the loop

Hooks catch mistakes early and cheaply, before shared CI sees them:

- **After every file edit:**
  - parse or lint the edited file;
  - reject edits to denied paths (a second layer behind the diff policy).
- **Before the agent may finish:**
  - run the path's fast gates (build, focused tests, rescan) and send failures back to the agent;
  - stop blocking after `<3>` consecutive failures and end with `report:needs-human`, so a run can't loop forever.
- **Before a command or file read runs:** deny network tools (`curl`, `wget`, `nc`, …), package-manager installs from non-proxy sources, `git push` (pushing is the platform's job, not the agent's), and reads of `/proc/*/environ` and similar files (06, T3). Command allowlists are a convenience, not a boundary (06, T18).

## Dependencies in the sandbox (L2 and L4)

- **Install scripts off.** Lockfile-only installs with lifecycle scripts disabled (`npm ci --ignore-scripts` or the package manager's equivalent). npm 12 turns dependency lifecycle scripts off by default (announced Jun 2026; verify the version in your images) ([GitHub changelog](https://github.blog/changelog/2026-06-24-upcoming-breaking-changes-for-npm-v12/)).
- **Cooldown.** New versions resolve only after `<N days>`, enforced at the package proxy where possible, with an exception path for security fixes. pnpm has `minimumReleaseAge` (from 10.16) ([Socket](https://socket.dev/blog/pnpm-10-16-adds-new-setting-for-delayed-dependency-updates)); npm, Yarn and Bun have similar settings, but check current docs for names and versions.
- **The proxy is egress.** Sandboxes reach package proxies read-only, with no publish or upload routes (06, T16).

## Diff policy (L7)

A CI job that runs only for MRs authored by agent bots. It fails the MR if:

- a changed file is outside the path's allowlist, or on the global denylist (CI config, scanner ignore files, CODEOWNERS, policy, test deletions, and agent and IDE config: `.claude/`, `.gemini/`, `.cursor/`, `.vscode/tasks.json`, `.vscode/settings.json`, `.mcp.json`, `CLAUDE.md`, `AGENTS.md`). Worms planted exactly these files in 2026 (06, T14) ([StepSecurity](https://www.stepsecurity.io/blog/miasma-worm-hits-microsoft-again-azure-functions-action-and-72-other-repositories-disabled-after-supply-chain-attack-targeting-ai-coding-agents));
- the diff exceeds the path's size limit;
- the diff **weakens tests**: loosened mocks, removed or weakened assertions, added skips (`skip`, `xfail`, `@Disabled`, `.only`), widened tolerances or timeouts, or lowered coverage thresholds. Developers rejected flaky-test fixes that did this ([arXiv 2511.14002, paper](https://arxiv.org/html/2511.14002v1)). A path whose job is to change tests can route these matches to a code owner instead of failing;
- a dependency is added from a source outside the approved registries;
- a newly added dependency doesn't exist in the approved registry, or its version is younger than `<N days>` (the cooldown's security-fix exception applies). Models hallucinate package names at 5.2% or more for commercial models ([USENIX Security 2025, paper](https://www.usenix.org/conference/usenixsecurity25/presentation/spracklen));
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
| Spend alerts per path | Gateway / metrics | 50%, 80% and 100% of `<expected spend>` |
| Concurrent runs per path / per repo | Dispatcher | `<N>` / `<N>` |
| Open agent MRs per repo | Dispatcher | `<N>` |

A budget hit ends the run as `aborted:policy`, posts the partial report, and emits a metric. Repeated hits page the path owner.

Spend alerts warn before the hard cap stops runs. Uber alerts at 50/80/100% of expected spend instead of capping ([Uber, adopter-reported](https://www.uber.com/blog/efficient-software-factory/)); this design keeps both.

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
- the diff touches no protected path: nothing on the diff-policy denylist, and no dependency manifests unless the class is a dependency bump;
- the target is not a production branch in a regulated environment, or the environment's compliance regime explicitly allows it;
- the change rolls out in stages, automatic rollback exists, and a sample of merged changes is audited after the fact;
- the merge is performed by a separate policy engine with its own identity, **never** by the agent or its bot account.

Candidate classes to seed from, after QEMU's proposed AI policy (a proposal, not confirmed merged): mechanical changes, small fixes of about `<20>` lines, docs-only changes, and tests-only changes ([Patchew](https://patchew.org/QEMU/20260529094619.1034458-1-pbonzini@redhat.com/)). People, not the agent, decide which classes may skip approval. The Five Eyes "Careful Adoption of Agentic AI Services" guidance says designers or operators set those thresholds, and agents can't change their own privileges (2026; revised several times, so cite the edition you use) ([Cyber Centre](https://cyber.gc.ca/en/guidance/careful-adoption-agentic-ai)). NIST briefing slides on the draft SSDF v1.2 describe new practices for staged rollout and rollback (draft, not final) ([NIST briefing](https://csrc.nist.gov/csrc/media/Presentations/2026/ssdf-and-devsecops-project-updates/images-media/20260520-Ogata-SSDF-DevSecOps.pdf)). No standard defines auto-merge criteria; this list is our inference.

Start with **none**. Add classes one at a time, each through an ADR, and each justified by that class's survival and revert data (10).
