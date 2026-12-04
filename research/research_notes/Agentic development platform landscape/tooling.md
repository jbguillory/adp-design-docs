# Infrastructure tooling for running AI coding agents safely and observably in CI and Kubernetes (2025 to Dec 2026)

Scope note: These notes cover tooling for a platform where agents run as CI jobs (Shape A) or as sandboxed Kubernetes pods (Shape B) and deliver work as merge/pull requests. They extend existing ADRs (001 harness, 002 execution shape, 003 isolation runtime, 004 model access, 005 gateway, 006 credentials and egress). Research date: 2026-12-04. Where a vendor or aggregator is the only source, that is flagged. Version numbers move fast in this space (Claude Code ships v2.1.3xx builds; agent-sandbox ships weekly), so pin and re-check before relying on any specific flag.

---

## 1. Agent harnesses usable headless in CI (managed settings, hooks, permission modes)

### Takeaway
Claude Code (`claude -p` / Agent SDK) and OpenAI Codex CLI (`codex exec`) are the two most mature headless harnesses with real policy surfaces (managed settings, permission modes, sandbox modes, structured JSON output, first-party CI actions). Gemini CLI was sunset for consumer tiers on 2026-06-18 in favor of Antigravity CLI, so it is a poor new bet. OpenHands, goose (now an Agentic AI Foundation project) and mini-swe-agent are credible OSS harnesses but have thinner policy controls (OpenHands headless is always-approve). The biggest cross-harness gotcha: headless modes skip interactive trust prompts, so repo-supplied config (hooks, MCP servers, project config) can execute unless you explicitly disable it.

### Cited Findings

#### Claude Code (Anthropic), proprietary CLI + Agent SDK
- `claude -p` (`--print`) runs non-interactively. The Agent SDK exposes "the same tools, agent loop, and context management that power Claude Code" as a CLI for scripts/CI and as Python and TypeScript packages. — [Claude Code docs: Run programmatically](https://code.claude.com/docs/en/headless)
- `--bare` skips auto-discovery of hooks, skills, subagents, MCP servers, auto memory and CLAUDE.md. Docs call it "the recommended mode for scripted and SDK calls" and say it "will become the default for `-p` in a future release." In bare mode only `ANTHROPIC_API_KEY` or an `apiKeyHelper` works for the Anthropic API (no OAuth/keychain); Bedrock, "Google Cloud's Agent Platform" and "Microsoft Foundry" read their own provider credentials. — [headless docs](https://code.claude.com/docs/en/headless)
- **Gotcha (repo-config execution):** "Without `--bare`, a `-p` session runs the hooks in a project's `.claude/settings.json` and connects the servers in its `.mcp.json`, even in a folder you've never trusted. A `-p` session shows no workspace trust dialog and no per-server approval prompt." — [headless docs](https://code.claude.com/docs/en/headless)
- **Gotcha (bare vs hooks):** hooks passed via `--settings`, plugin hooks, and Agent SDK hook callbacks do not run in bare mode; "Don't use bare mode for a run that needs these hooks." — [headless docs](https://code.claude.com/docs/en/headless)
- Permission behavior in `-p`: from v2.1.302, a `-p` run starts in Manual mode when nothing sets a mode; calls needing approval are denied unless a `PermissionRequest` hook or `--permission-prompt-tool` approves. `--permission-mode` options documented for headless include `auto` (a classifier reviews actions), `dontAsk` (deny anything that would prompt; "useful for locked-down CI runs"), and `acceptEdits`. `--permission-prompts none` (v2.1.259+) and the `permissions.denyInsteadOfPrompting` setting deny anything unresolved instead of waiting on a permission host. — [headless docs](https://code.claude.com/docs/en/headless)
- Structured output: `--output-format text|json|stream-json`; `--json-schema` returns schema-conforming `structured_output`; JSON output includes `total_cost_usd` and per-model cost (client-side estimates). `--max-budget-usd` caps spend. The `system/init` event exposes `mcp_servers` and `mcp_server_errors` so "a CI gate can fail on a non-empty array." — [headless docs](https://code.claude.com/docs/en/headless)
- Settings precedence (highest first): managed settings → `--settings` command line → project local → shared project → user. Managed settings arrive via `managed-settings.json`, MDM/OS policy, server-managed settings from the admin console or a self-hosted "Claude apps gateway", or an embedding host via the SDK `managedSettings` option. "A self-hosted environment also reads the managed settings file in its runner image." — [Claude Code settings](https://code.claude.com/docs/en/settings)
- Policy hardening keys: `allowManagedPermissionRulesOnly` stops merging of non-managed allow rules; `permissions.defaultMode` values `auto` and `bypassPermissions` do not take effect from project or local settings (since v2.1.257); telemetry export variables in a repo `env` block are ignored; `permissions.blockReadsOutsideWorkingDirectories` / `blockWritesOutsideWorkingDirectories` honor `true` from any scope. — [Claude Code settings](https://code.claude.com/docs/en/settings)
- First-party CI integrations exist for GitHub Actions and GitLab CI/CD. — [GitHub Actions docs](https://code.claude.com/docs/en/github-actions); [GitLab CI/CD docs](https://code.claude.com/docs/en/gitlab-ci-cd)
- Built-in OS-level sandbox: Anthropic's Sandbox Runtime (`srt`) uses bubblewrap on Linux and Seatbelt on macOS, routes traffic through localhost HTTP/SOCKS5 proxies, is Apache-2.0, and is labeled a research preview. — [anthropic-experimental/sandbox-runtime](https://github.com/anthropic-experimental/sandbox-runtime); [Claude Code sandboxing docs](https://code.claude.com/docs/en/sandboxing); [Anthropic engineering: Claude Code sandboxing](https://www.anthropic.com/engineering/claude-code-sandboxing)

#### OpenAI Codex CLI, open source (repo at github.com/openai/codex)
- `codex exec` is the scripts/CI entry point: progress to stderr, final message to stdout; `--json` emits JSONL events (`thread.started`, `turn.completed`, `error`); `-o/--output-last-message`; `--output-schema` for JSON-Schema-conforming output; `--ephemeral` avoids persisting rollouts; `--ignore-user-config`; `--ignore-rules` (skip execpolicy `.rules`); `resume --last`. — [Codex non-interactive mode](https://learn.chatgpt.com/docs/non-interactive-mode)
- Sandbox modes: `read-only` (default), `workspace-write`, `danger-full-access` (only "in a controlled environment" such as "an isolated CI runner or container"). `--approve-for-me` routes approvals through automatic review with the workspace-write sandbox. Codex requires a Git repo unless `--skip-git-repo-check`. — [Codex non-interactive mode](https://learn.chatgpt.com/docs/non-interactive-mode)
- `--trust` gates loading of project config and project-defined MCP servers ("load only for trusted projects"), i.e., Codex defaults safer than Claude Code `-p` on repo-supplied MCP servers. — [Codex non-interactive mode](https://learn.chatgpt.com/docs/non-interactive-mode)
- `--full-auto`: current doc says "No longer supported. Use `--sandbox workspace-write`"; an earlier CLI reference called it deprecated with a warning. Conflict reflects deprecation in progress. — [non-interactive](https://learn.chatgpt.com/docs/non-interactive-mode); [CLI reference](https://developers.openai.com/codex/cli/reference)
- CI auth guidance: set `CODEX_API_KEY` inline per invocation; "Don't set `OPENAI_API_KEY` or `CODEX_API_KEY` as a job-level environment variable in workflows that run repository-controlled code"; prefer the Codex GitHub Action. — [Codex non-interactive mode](https://learn.chatgpt.com/docs/non-interactive-mode)
- `openai/codex-action@v1` installs the CLI, starts a Responses API proxy when an API key is provided, and runs `codex exec` under the specified permissions; extra flags via `codex-args`, persistent config via `config.toml` in `codex-home`. — [Codex GitHub Action docs](https://developers.openai.com/codex/github-action); [openai/codex-action](https://github.com/openai/codex-action)
- Gotcha (user report, unconfirmed fix status): MCP tool calls in `codex exec` reported auto-cancelled because stdin is closed and no config key suppresses the approval prompt. — [openai/codex issue #24135](https://github.com/openai/codex/issues/24135)
- Codex telemetry is configured through the `[otel]` section of `config.toml`. — [AWS CloudWatch: coding agents / Codex](https://docs.aws.amazon.com/AmazonCloudWatch/latest/monitoring/coding-agents-codex.html)

#### Gemini CLI → Antigravity CLI (Google)
- Google announced on 2026-05-19 that Gemini CLI is transitioning to Antigravity CLI; on 2026-06-18 Gemini CLI and Code Assist IDE extensions stopped serving Google AI Pro/Ultra and free Code Assist individual users. Skills, Hooks, Subagents, and Extensions (as Antigravity plugins) carry over, without 1:1 parity at launch. — [Google Developers Blog](https://developers.googleblog.com/an-important-update-transitioning-gemini-cli-to-antigravity-cli/)
- Gemini CLI "will remain accessible via paid Gemini and Gemini Enterprise Agent Platform API keys." — [The Register, 2026-05-20](https://www.theregister.com/ai-ml/2026/05/20/bye-bye-gemini-cli-google-nudges-devs-toward-antigravity/5243605)
- Gemini Code Assist for GitHub: deprecated 2026-06-18, full shutdown 2026-07-17. — [9to5Google](https://9to5google.com/2026-06-17/gemini-cli-code-assist-shutting-down/)
- `google-github-actions/run-gemini-cli` (launched Aug 2025) runs Gemini CLI non-interactively; headless via `-p`. — [run-gemini-cli](https://github.com/google-github-actions/run-gemini-cli); [Gemini CLI headless tutorial](https://geminicli.com/docs/cli/tutorials/automation/)

#### OpenHands (All Hands AI), MIT
- Headless mode targets CI/CD, scripting, batch; "Headless mode always runs in always-approve mode" and `--llm-approve` is unavailable in headless. — [OpenHands headless docs](https://docs.openhands.dev/openhands/usage/cli/headless)
- The OpenHands Software Agent SDK and evaluation harness are MIT-licensed. — [OpenHands SDK paper, arXiv 2511.03690](https://arxiv.org/html/2511.03690v2)

#### goose (originally Block), Apache-2.0, Agentic AI Foundation
- Agentic AI Foundation (AAIF) formed under the Linux Foundation on 2025-12-09 with MCP (Anthropic), goose (Block), and AGENTS.md (OpenAI) as founding projects. — [Linux Foundation press release](https://www.linuxfoundation.org/press/linux-foundation-announces-the-formation-of-the-agentic-ai-foundation)
- Repository now at `aaif-goose/goose` (older `block/goose` redirects). — [aaif-goose/goose](https://github.com/aaif-goose/goose)
- Headless mode is the non-interactive CI/batch mode; recipes used headless must include a `prompt` field; official CI/CD tutorial uses GitHub Actions for code review. — [goose headless tutorial](https://goose-docs.ai/docs/tutorials/headless-goose); [goose CI/CD tutorial](https://goose-docs.ai/docs/tutorials/cicd)
- The goose team runs goose in GitHub Actions containers that open draft PRs when verification passes. — [DEV: How we use goose to maintain goose](https://dev.to/goose_oss/how-we-use-goose-to-maintain-goose-3j2h)

#### SWE-agent / mini-swe-agent (Princeton/Stanford), MIT
- mini-swe-agent v2 uses only bash, not the model's tool-calling interface, so it "can work with essentially any model"; project recommends it over the original SWE-agent for most uses. Latest on PyPI is 2.4.x (date unverified). — [mini-swe-agent README](https://github.com/SWE-agent/mini-swe-agent); [PyPI](https://pypi.org/project/mini-swe-agent/)
- The SWE-bench "Bash Only" leaderboard uses mini-SWE-agent as the fixed harness. — [SWE-bench Bash Only](https://swebench.com/bash-only.html)

#### Harness comparison summary

| Harness | License | Headless entry | Policy surface | Notable gotcha | Source |
|---|---|---|---|---|---|
| Claude Code | Proprietary (SDK packages public) | `claude -p`, Agent SDK | Managed settings (file/MDM/server), hooks, permission modes incl. `dontAsk`/`auto`, `--max-budget-usd` | Non-bare `-p` runs repo hooks + `.mcp.json` without trust prompt | [headless](https://code.claude.com/docs/en/headless), [settings](https://code.claude.com/docs/en/settings) |
| Codex CLI | Open source | `codex exec`, `openai/codex-action` | Sandbox modes, execpolicy rules, `--trust` gating | MCP approvals in exec (user report) | [non-interactive](https://learn.chatgpt.com/docs/non-interactive-mode) |
| Gemini CLI | Apache-2.0 | `gemini -p`, run-gemini-cli | Hooks, extensions | Consumer tiers sunset 2026-06-18 | [Google blog](https://developers.googleblog.com/an-important-update-transitioning-gemini-cli-to-antigravity-cli/) |
| OpenHands | MIT | `openhands --headless` | Sandbox only | Always-approve in headless | [docs](https://docs.openhands.dev/openhands/usage/cli/headless) |
| goose | Apache-2.0 (AAIF) | `goose run`, recipes | Recipes, extensions | Thin enterprise policy layer (inference) | [docs](https://goose-docs.ai/docs/tutorials/headless-goose) |
| mini-swe-agent | MIT | Python/CLI | None beyond sandbox | Research harness | [repo](https://github.com/SWE-agent/mini-swe-agent) |

### Inferences
- For Shape A (CI job), Claude Code with `--bare` + `--permission-mode dontAsk` + an explicit `--allowedTools` list + a managed-settings file baked into the runner image is the most locked-down documented configuration. Because bare mode disables hooks passed via `--settings`, a platform that relies on hooks for policy (e.g., PreToolUse deny rules) has to choose between bare mode and hook enforcement, or move hooks into managed settings (whether managed hooks run under `--bare` is not stated; see Gaps).
- Codex's default of loading project MCP servers only for trusted projects is a safer default for agents that clone untrusted or partly-trusted repos; with Claude Code, the equivalent is `--bare` + explicit `--mcp-config`.
- Both leading vendors now explicitly warn against job-level API keys in workflows that run repository code. This supports ADR-006's direction (proxy-side injection or gateway-held credentials) over in-sandbox model keys.
- Gemini CLI's forced migration is a reminder that vendor CLIs can be repositioned on short notice (about 30 days here). ADR-001 should treat the harness as swappable behind a thin wrapper, with an eval suite (Section 8) as the switching gate.

### Gaps
- Aider's 2026 status (release cadence, maintenance) was not researched.
- Whether managed-settings hooks run under Claude Code `--bare` is not documented on the pages fetched.
- Antigravity CLI headless/CI flags, license, and enterprise policy controls were not researched.
- kagent 1.0 and Stacklok Mecatl (named in ADR-001) were not re-verified here.
- Codex CLI's internal OS sandbox implementation details (Landlock/seccomp on Linux) were not verified in this session.

---

## 2. Sandboxing and isolation (agent-sandbox, gVisor, Kata, Firecracker, hosted sandboxes, Docker Sandboxes, warm pools, snapshots)

### Takeaway
`kubernetes-sigs/agent-sandbox` is the de facto Kubernetes-native primitive. It is on a weekly v1.0.x cadence (v1.0.13 on 2026-12-03), but its core API is still `v1beta1` and the docs call the controller "developing". Isolation is delegated to a RuntimeClass (gVisor, Kata; AWS Nitro and Hyperlight examples exist). Hosted sandboxes have split into Firecracker/microVM (E2B, Vercel, Cloudflare, Fly Sprites), gVisor (Modal, Beam) and Kata (Northflank) camps. Notable 2026 market events: Daytona's OSS repo was archived in June 2026 and Runloop is winding down. Docker Sandboxes (microVM per agent, credentials injected outside the VM) is the strongest local-developer option but is aimed at laptops, not K8s CI.

### Cited Findings

#### kubernetes-sigs/agent-sandbox (SIG Apps), Apache-2.0
- APIs: `Sandbox` (`agents.x-k8s.io/v1beta1`, single stateful pod with stable hostname/network identity and persistent storage); `SandboxTemplate`, `SandboxClaim`, `SandboxWarmPool` in `extensions.agents.x-k8s.io`. The controller "delegates container isolation to runtimes like gVisor or Kata Containers" via `RuntimeClass`. Optional Sandbox Router (HTTP reverse proxy) for cases where port-forwarding is unavailable (Kata, gVisor). Go and Python SDKs. Install examples pin v1.0.2; requires K8s 1.25+ (1.29+ recommended; Gateway API v1.5.0 bundle needs 1.31+). — [agent-sandbox overview](https://agent-sandbox.sigs.k8s.io/docs/getting_started/overview/)
- Maturity caveats: the project describes the CRD/controller as "developing"; only the latest K8s release is regularly tested; "deep hibernation", "automatic resume" and memory sharing are listed as goals, not documented capabilities. — [agent-sandbox overview](https://agent-sandbox.sigs.k8s.io/docs/getting_started/overview/)
- v0.1.0 was the first official release, introducing Sandbox plus extensions including SandboxWarmPool. — [SIG Apps announcement](https://groups.google.com/a/kubernetes.io/g/sig-apps/c/XH3OAF60WVM)
- Recent releases (GitHub shows dates without year, i.e., 2026): v1.0.13 (Dec 3) persistent `PodScheduled`/`Finished` conditions, hardened reconciliation against deletion/adoption races, router refuses to start with `ROUTER_AUTH_TOKEN` under certain authz modes; v1.0.12 (Nov 20) SDK **suspend/resume** that releases the Pod but keeps the claim and PVs ("running processes and memory don't survive suspend unless paired with pod snapshots"), sandbox-scoped v2 router tokens, per-pool warm-pool readiness grace period; v1.0.11 (Nov 12) AWS Nitro isolated RuntimeClass example on EKS; v1.0.10 (Nov 6) router port-forward for Kata and gVisor, Hyperlight and GKE GPU snapshot examples; v1.0.8 (Oct 22) `failedPodPolicy`, GKE Pod Snapshot primitives (snapshot, suspend, resume, restore) in the RL example, periodic gVisor E2E; v1.0.7 (Oct 15) optional bearer-token auth on `sandboxd`. — [agent-sandbox releases](https://github.com/kubernetes-sigs/agent-sandbox/releases)
- Kubernetes blog coverage: "Running Agents on Kubernetes with Agent Sandbox" (2026-03-20). — [kubernetes.io blog](https://kubernetes.io/blog/2026/03/20/running-agents-on-kubernetes-with-agent-sandbox)

#### Docker Sandboxes (Docker, commercial; local + cloud)
- Each agent session gets its own microVM with its own kernel and a private Docker daemon, so agents can `docker build/run/compose` without privileged Docker-in-Docker or socket mounting. Supports Claude Code, Codex, Copilot CLI, Gemini CLI, Kiro, OpenCode and others; CLI is `sbx` (`sbx run claude`). — [Docker blog: Docker Sandboxes](https://www.docker.com/blog/docker-sandboxes-run-claude-code-and-other-coding-agents-unsupervised-but-safely/); [Docker Sandboxes product page](https://www.docker.com/products/docker-sandboxes/)
- Permissive agent modes are the default because the VM is the boundary; "Credentials are injected at runtime and outside the MicroVM boundary, never baked into the environment." The Jan 2026 launch covered macOS and Windows, with Linux upcoming. — [Docker blog](https://www.docker.com/blog/docker-sandboxes-run-claude-code-and-other-coding-agents-unsupervised-but-safely/)
- Docker built its own VMM instead of Firecracker, arguing that Firecracker targets Linux/KVM cloud environments while coding agents mostly run on laptops. — [Docker blog: Why MicroVMs](https://www.docker.com/blog/why-microvms-the-architecture-behind-docker-sandboxes/)

#### Hosted sandbox providers (from a vendor-authored Sept 2026 comparison by Upstash, rechecked Nov 2026; treat as non-neutral)

| Provider | Isolation | Snapshot / persistence | Self-host / BYOC | OSS status |
|---|---|---|---|---|
| E2B | Firecracker microVM | Memory+FS snapshots, `fork()`, paused sandboxes free | BYOC AWS/GCP/Azure (Enterprise) | Apache-2.0 self-hosted runtime |
| Daytona | Hardened container default; VM classes | Disk and VM-memory snapshots; VM fork | BYOC | **OSS repo archived/unmaintained since June 2026** |
| Modal | gVisor; VM option | FS snapshots; memory snapshots alpha | Managed only | Not stated |
| Northflank | Kata + Cloud Hypervisor; gVisor for GPU | Container snapshots (Kata only) | Self-serve BYOC; bring your own K8s | Not stated |
| Vercel Sandbox | Firecracker | Persistent; auto-snapshot/resume; fork | Managed only | SDK Apache-2.0 |
| Cloudflare Sandbox | Firecracker | FS snapshots (beta) | Managed only | SDK Apache-2.0 |
| Fly.io Sprites | Firecracker | Disk checkpoints | Managed only | Not stated |
| Beam | gVisor + runc; microVM opt-in | FS+memory snapshots; fork | BYOC; self-host | Beta9 AGPL-3.0 |
| Runloop | Custom hypervisor VM | Disk snapshots | VPC (Enterprise) | **Winding down; transition support through 2026-11-13** |

— [Upstash: AI Agent Sandboxes Compared (2026)](https://upstash.com/blog/ai-agent-sandbox-providers-compared-2026)
- Cold-start claims in that comparison measure different things (create-to-first-command, resume-from-standby, agent-connected) and are mostly vendor-supplied. — [Upstash comparison](https://upstash.com/blog/ai-agent-sandbox-providers-compared-2026)
- Modal's sandbox execution engine is closed-source infrastructure behind the SDK (per a secondary comparison). — [Northflank: E2B vs Modal](https://northflank.com/blog/e2b-vs-modal)

#### Runtimes (gVisor / Kata / Firecracker): position in 2026
- agent-sandbox exercises gVisor in periodic E2E tests and supports Kata/gVisor routing; it has added AWS Nitro and Hyperlight examples. — [agent-sandbox releases](https://github.com/kubernetes-sigs/agent-sandbox/releases)
- In hosted offerings: hardware-VM isolation (E2B, Vercel, Northflank-Kata), gVisor userspace kernel (Modal, Beam), and hardened containers (Daytona default) are the three designs. — [Upstash comparison](https://upstash.com/blog/ai-agent-sandbox-providers-compared-2026)

### Inferences
- agent-sandbox's `SandboxWarmPool` + `SandboxClaim` maps directly to the Shape B dispatcher. Suspend/resume (v1.0.12) gives cheap "park and resume" for long MR-review iterations, but without pod snapshots it only preserves disk, not process state. Treat GKE Pod Snapshots as GKE-specific until an upstream snapshot API lands.
- The "v1.0.x release / v1beta1 API" split means CRD schemas could still change. Pin the controller version, and keep agent-sandbox behind the platform's own dispatcher abstraction so ADR-002 Option B stays reversible.
- Docker Sandboxes' "credentials injected outside the microVM" model is the same pattern as proxy-side injection in ADR-006 (OpenShell). It suggests the pattern is converging industry-wide, not a one-vendor idea.
- Hosted-sandbox churn (Daytona OSS archived, Runloop winding down, Portkey and Astrix acquired; see Sections 3 and 5) argues for self-hosted K8s sandboxes over a SaaS sandbox dependency for a regulated delivery system.

### Gaps
- No fresh 2026 release or version data was gathered for gVisor, Kata Containers 3.x or Firecracker themselves (ADR-003 covers the trade-offs).
- Devcontainers (spec status, CI use for agents) were not researched.
- The `Sandbox` API's path to `v1`, and whether the router or warm-pool APIs have stability guarantees, could not be confirmed.
- Independent, apples-to-apples cold-start benchmarks for warm pools and microVM sandboxes were not found.

---

## 3. LLM gateways (LiteLLM, Envoy AI Gateway / Agent Router, Kong, Portkey, cloud gateways): budgets, key virtualization, logging, guardrails

### Takeaway
The OSS LLM-gateway field consolidated in 2026. Envoy AI Gateway hit 1.0 GA (2026-06-23) and was renamed **Agent Router**, joining the AAIF (Sept 2026). agentgateway is also an AAIF project. LiteLLM remains the most feature-rich OSS virtual-key/budget proxy but suffered **two PyPI supply-chain compromises in 2026** (March and October). Portkey open-sourced its gateway in March 2026, then was acquired by Palo Alto Networks (closed 2026-05-29). Cloud gateways (AWS AgentCore Gateway/Identity, Azure APIM AI Gateway) now cover both model and MCP traffic, with Azure's AI Gateway tier still in public preview.

### Cited Findings

#### LiteLLM (BerriAI), MIT core + commercial enterprise features
- Open-source "AI Gateway" tier includes virtual keys, budgets and rate limits. Enterprise license gates SSO beyond 5 users, SCIM, audit logs, org/team admins, secret managers, IP allowlists, per-team logging, multi-region. — [LiteLLM Enterprise](https://docs.litellm.ai/docs/enterprise); [Enterprise quickstart](https://docs.litellm.ai/docs/learn/enterprise_quickstart)
- Budgets require a connected database. Keys with `team_id` draw on the team's `max_budget` pool; keys without one get personal budgets. — [LiteLLM budgets & rate limits](https://docs.litellm.ai/docs/proxy/users); [virtual keys](https://docs.litellm.ai/docs/proxy/virtual_keys)
- **Supply-chain incident 1 (2026-03-24):** malicious 1.82.7 and 1.82.8 published to PyPI after maintainer credentials were stolen via a poisoned Trivy GitHub Action in LiteLLM's CI (TeamPCP campaign); 1.82.8 used a `.pth` file that runs at every Python start; live about 2 to 3 hours; 1.82.6 is the last clean version. — [Snyk](https://snyk.io/articles/poisoned-security-scanner-backdooring-litellm); [BleepingComputer](https://bleepingcomputer.com/news/security/popular-litellm-pypi-package-compromised-in-teampcp-supply-chain-attack); [JFrog](https://research.jfrog.com/post/litellm-compromised-teampcp/)
- **Supply-chain incident 2 (2026-10-21):** malicious 1.107.0 wheels and sdist for all platforms, plus malicious Docker images; maintainers classified it SEV-0; 1.106.2 last clean. Fewer independent sources than incident 1. — [BleepingComputer](https://bleepingcomputer.com/news/security/litellm-release-pipeline-hacked-to-distribute-info-stealer-malware)

#### Envoy AI Gateway → Agent Router (Tetrate/Bloomberg-led; Apache-2.0; AAIF)
- MCP timeline: v0.4 introduced MCP Gateway with OAuth and server multiplexing; v0.5.0 (2026-01-23) fine-grained MCP authorization; v0.6 (2026-05-05) MCP header forwarding; v0.7 (2026-06-04) MCP auth filtering and quota rate limiting. — [v0.4](https://aigateway.envoyproxy.io/release-notes/v0.4); [v0.5](https://aigateway.envoyproxy.io/release-notes/v0.5/); [v0.6](https://aigateway.envoyproxy.io/release-notes/v0.6); [v0.7](https://aigateway.envoyproxy.io/release-notes/v0.7/)
- v1.0.0 (2026-06-23) = GA, with a commitment not to break APIs except for critical security issues; v1.1.0 (2026-08-21) adds token counting, per-request credentials, and OpenTelemetry GenAI tracing. — [v1.0 notes](https://aigateway.envoyproxy.io/release-notes/v1.0/); [v1.1 notes](https://aigateway.envoyproxy.io/release-notes/v1.1)
- Renamed **Agent Router** and joined AAIF (announced 2026-09-09). Code, maintainers and Apache-2.0 license unchanged; the `aigateway.envoyproxy.io` API group and CRDs are unchanged; repo moved to `theagentrouter/agent-router`. — [AAIF: Agent Router joins AAIF](https://aaif.io/blog/agent-router-joins-aaif); [Tetrate](https://tetrate.io/blog/agent-router-joins-aaif)
- v1.2.0 is the first release under the new name (MCP security hardening, caller-supplied MCP credentials, Envoy Gateway v1.9); MCP 2026-07-28 stateless spec support listed as in progress. Aggregator source only. — [Releasebot: Agent Router](https://releasebot.io/updates/agent-router)

#### Kong AI Gateway (Kong; OSS gateway + Enterprise AI plugins)
- AI MCP OAuth2 plugin is "only available as part of Kong's AI Gateway Enterprise"; it validates that access tokens were issued for the target MCP server. 3.14.0.0 (2026-04-07) added claim-to-consumer mapping; 3.16.0.0 (2026-09-15) patched a JWT security vulnerability (backported to 3.15.0.3). — [AI MCP OAuth2](https://developer.konghq.com/plugins/ai-mcp-oauth2/); [changelog](https://developer.konghq.com/plugins/ai-mcp-oauth2/changelog/)
- AI MCP Proxy: 3.14.0.0 added ACL by OAuth claim; 3.15.0.0 (2026-07-02) bugfix. — [AI MCP Proxy changelog](https://developer.konghq.com/plugins/ai-mcp-proxy/changelog/)
- Kong AI Gateway 2.0 GA blog (around Sept 2026); a secondary source reports "2.2 GA on 2026-09-30", which conflicts. — [Kong blog](https://konghq.com/blog/product-releases/kong-ai-gateway-2-0-ga)

#### Portkey (now Palo Alto Networks)
- 2026-03-24: Portkey says its unified Gateway is "completely open source", including governance, observability, auth, cost controls and the MCP Gateway. — [GlobeNewswire press release](https://www.globenewswire.com/news-release/2026/03/24/3261574/0/en/Portkey-s-Gateway-is-Now-Fully-Open-Source-Processing-over-1-Trillion-Tokens-Every-Day.html)
- Contradicting review: the open-sourcing of the enterprise gateway "has not shipped since Portkey became part of Palo Alto Networks"; semantic caching, spend analytics, RBAC and SSO remain paid; the OSS gateway is MIT. Hosted product now sold as Prisma AIRS AI Gateway. — [Geekflare review](https://geekflare.com/open-source/portkey-gateway/); [Portkey buyers guide](https://portkey.ai/buyers-guide/ai-gateway-solutions)

#### Cloud provider gateways
- **AWS Bedrock AgentCore** reached GA 2025-10-13. — [AWS What's New](https://aws.amazon.com/about-aws/whats-new/2025/10/amazon-bedrock-agentcore-available)
- AgentCore Identity: bring-your-own secrets via Secrets Manager ARNs (June 2026, 14 regions); managed OAuth consent portal (Sept 2026), which requires an AgentCore Gateway with JWT inbound auth; AgentCore in GovCloud (US-West) (May 2026). — [Identity + Secrets Manager](https://aws.amazon.com/about-aws/whats-new/2026/06/agentcore-identity-secrets-manager); [consent portal](https://aws.amazon.com/about-aws/whats-new/2026/09/amazon-bedrock-agentcore/); [GovCloud](https://aws.amazon.com/about-aws/whats-new/2026/05/bedrock-agentcore-launch-aws-govcloud-us/); [AgentCore release notes](https://docs.aws.amazon.com/bedrock-agentcore/latest/devguide/release-notes.html)
- **Azure API Management AI gateway:** per-consumer token-limit policies on LLM APIs (429 + Retry-After). The new AI Gateway tier is in public preview and treats an MCP server as a governed endpoint with token/request limits. Build 2026 made content safety for MCP and A2A, extended token metrics, and the API Center MCP server GA. Preview management API `2026-05-01-preview`. — [APIM GenAI gateway capabilities](https://learn.microsoft.com/en-us/azure/api-management/genai-gateway-capabilities); [AI Gateway tier preview](https://techcommunity.microsoft.com/blog/integrationsonazureblog/ai-gateway-tier-of-api-management-now-in-public-preview/4540170); [InfoQ Build 2026](https://infoq.com/news/2026/06/azure-apim-ai-gateway-build)
- Naming shift: Claude Code docs now refer to provider backends as "Amazon Bedrock, Google Cloud's Agent Platform, and Microsoft Foundry"; Google references "Gemini Enterprise Agent Platform". — [Claude Code headless](https://code.claude.com/docs/en/headless); [The Register](https://www.theregister.com/ai-ml/2026/05/20/bye-bye-gemini-cli-google-nudges-devs-toward-antigravity/5243605)

### Inferences
- For ADR-005, Agent Router (ex-Envoy AI Gateway) is now a credible peer to agentgateway: GA, API-stability pledge, AAIF governance, MCP auth and OTel GenAI tracing. Both are Envoy/Gateway-API-shaped and fit Kubernetes. The choice may come down to whether Envoy Gateway is already in the cluster.
- LiteLLM's two 2026 compromises (one via a poisoned security-scanner Action) make it a high-value supply-chain target that sits on the path holding every provider key. If used, pin by digest, mirror internally, and keep it off any network path where the agent sandbox could reach its admin API.
- Vendor consolidation (Portkey → Palo Alto) suggests that "OSS core + SaaS control plane" gateways can change license posture after acquisition. Prefer foundation-governed projects (AAIF/LF) for the gateway that ADR-005 makes load-bearing.
- Cloud gateways (AgentCore, APIM) are strongest when the model endpoint is already that cloud's (ADR-004 Option B). They help with budgets and MCP governance but tie policy to one cloud.

### Gaps
- Google Vertex/"Agent Platform" gateway features (budgets, MCP governance) were not researched.
- Guardrail feature comparison (PII redaction, prompt-injection filters) across gateways was not researched in depth.
- No independent benchmark of gateway latency overhead was found.
- Current Agent Router and agentgateway release numbers as of Dec 2026 were not confirmed from primary release pages.

---

## 4. MCP gateways/registries and MCP authorization spec status

### Takeaway
The MCP spec's **2026-07-28** revision (final, released 2026-07-28) is a breaking architectural change. It is stateless (no `initialize`, no `Mcp-Session-Id`), adds `Mcp-Method`/`Mcp-Name` headers that gateways can route on without parsing bodies, and hardens auth: RFC 9728 Protected Resource Metadata required, RFC 8707 resource indicators required, no token passthrough, RFC 9207 `iss` validation, CIMD preferred and DCR deprecated, with Enterprise Managed Authorization as an extension. The official MCP Registry is still a **preview** (no v1 GA). The MCP gateway field is crowded: agentgateway, Agent Router, Docker MCP Gateway, Microsoft mcp-gateway, IBM ContextForge, ToolHive, Kong, plus cloud gateways. Gateways that depend on session affinity must be updated for 2026-07-28.

### Cited Findings

#### MCP specification 2026-07-28
- Released 2026-07-28. MCP moves to a request/response model: `initialize`/`initialized` and `Mcp-Session-Id` are retired; each request carries protocol version, client info and capabilities in `_meta`; optional `server/discover`; any request can hit any instance behind a round-robin load balancer. Multi Round-Trip Requests replace server-initiated elicitation/sampling/roots. — [MCP blog: 2026-07-28](https://blog.modelcontextprotocol.io/posts/2026-07-28/)
- Streamable HTTP requests must include `Mcp-Method` and `Mcp-Name` headers, so "gateways, rate limiters, and WAFs can route and meter … without parsing JSON bodies". List/read responses carry `ttlMs`/`cacheScope`. Legacy HTTP+SSE transport is deprecated with a year-long offramp. Roots, Sampling and Logging are deprecated (at least 12 months of support); a formal 12-month deprecation policy now exists. Tasks moved to the `io.modelcontextprotocol/tasks` extension. Tier-1 SDKs: TypeScript, Python, Go, C#; Rust in beta. — [MCP blog](https://blog.modelcontextprotocol.io/posts/2026-07-28/)
- Anthropic says the spec went live 2026-07-28 and is rolling out across Claude products; AAIF published a migration guide. — [Claude blog](https://claude.com/blog/bringing-mcp-2026-07-28-to-claude); [AAIF migration post](https://aaif.io/blog/mcp-2026-07-28-whats-changing-and-how-to-migrate)

#### MCP authorization (2026-07-28)
- Authorization is OPTIONAL. HTTP transports SHOULD conform; **STDIO SHOULD NOT** follow it and should get credentials from the environment. — [MCP authorization spec](https://modelcontextprotocol.io/specification/latest/basic/authorization)
- MCP servers are OAuth 2.1 resource servers and MUST implement RFC 9728 Protected Resource Metadata; clients MUST use it for AS discovery; AS MUST offer RFC 8414 or OIDC Discovery. — [spec](https://modelcontextprotocol.io/specification/latest/basic/authorization)
- Clients MUST send RFC 8707 `resource` (canonical server URI) in both authorization and token requests, "regardless of whether authorization servers support it". Servers MUST validate the token audience. Clients MUST NOT send tokens not issued by the server's AS. Servers "MUST NOT accept or transit any other tokens" (no passthrough). — [spec](https://modelcontextprotocol.io/specification/latest/basic/authorization)
- Client registration: Client ID Metadata Documents SHOULD be supported; DCR MAY and "is deprecated"; pre-registration allowed. Clients MUST validate `iss` per RFC 9207 before redeeming a code. Step-up via `403 insufficient_scope`; `client_credentials` clients "MAY attempt the step-up authorization flow or abort." — [spec](https://modelcontextprotocol.io/specification/latest/basic/authorization)
- Authorization extensions (optional, composable) live in `modelcontextprotocol/ext-auth`; Enterprise Managed Authorization (EMA) is named as one of the extensions. — [spec](https://modelcontextprotocol.io/specification/latest/basic/authorization); [ext-auth repo](https://github.com/modelcontextprotocol/ext-auth); [MCP blog](https://blog.modelcontextprotocol.io/posts/2026-07-28/)

#### Official MCP Registry
- Launched in preview 2025-09-08. — [MCP blog: registry preview](https://blog.modelcontextprotocol.io/posts/2025-09-08-mcp-registry-preview/)
- Still preview as of late 2026: "Breaking changes or data resets may occur before general availability." The working-group charter lists "Registry API v1 GA" as "Ideating" with no target date. — [MCP Registry about](https://modelcontextprotocol.io/registry/about); [Registry charter](https://modelcontextprotocol.io/community/registry/charter)

#### MCP gateways
- **agentgateway** (Solo.io → Linux Foundation Aug 2025 → AAIF hosted project mid-2026; Apache-2.0; Rust): supports MCP and A2A. The v1.0 line was announced 2026-03-12 (post references v1.0.0 alphas): K8s deployment now ships separately from kgateway, CEL refactor, Gateway API 1.5.0. — [LF press release](https://linuxfoundation.org/press/linux-foundation-welcomes-agentgateway-project-to-accelerate-ai-agent-adoption-while-maintaining-security-observability-and-governance); [agentgateway v1.0 blog](https://agentgateway.dev/blog/2026-03-12-agentgateway-v1.0/); [IT Brief: AAIF adds agentgateway](https://itbrief.com.au/story/agentic-ai-foundation-adds-agentgateway-as-hosted-project)
- **Agent Router (ex-Envoy AI Gateway):** MCP gateway with OAuth and multiplexing since v0.4; GA 1.0; see Section 3. — [v1.0 notes](https://aigateway.envoyproxy.io/release-notes/v1.0/)
- **Docker MCP Gateway** (OSS; Docker CLI plugin): runs catalog MCP servers in isolated containers behind one endpoint; `--block-secrets` on by default; `--verify-signatures`, `--log-calls`, `--interceptor when:type:path` hooks; secrets from Docker Desktop secrets API or a `.env` file; images outside the `mcp/` namespace aren't covered by Docker's signature verification. — [Docker docs: MCP Gateway](https://docs.docker.com/ai/mcp-catalog-and-toolkit/mcp-gateway/); [`docker mcp gateway run` reference](https://docs.docker.com/reference/cli/docker/mcp/gateway/run/); [Docker blog](https://www.docker.com/blog/docker-mcp-gateway-secure-infrastructure-for-agentic-ai/)
- **Microsoft mcp-gateway** (MIT): Kubernetes-native reverse proxy with control and data planes; adapters routed at `/adapters/{name}/mcp`; multi-replica via Redis; docs warn its development auth handler uses a synthetic principal and is not for production. — [microsoft.github.io/mcp-gateway](https://microsoft.github.io/mcp-gateway/); [GitHub](https://github.com/microsoft/mcp-gateway)
- **IBM ContextForge** (Apache-2.0, including SSO/teams/RBAC/audit/plugins/admin UI): 1.0.0-BETA-1 → 1.0.0-RC3 (2026-04-14) → 1.0.x; roadmap lists 1.0.4 (2026-06-22) with Rust server migration and security fixes. — [IBM Developer blog](https://developer.ibm.com/blogs/context-forge-mcp-gateway-now-available/); [ContextForge roadmap](https://ibm.github.io/mcp-context-forge/1.0.x/architecture/roadmap/); [Geekflare](https://geekflare.com/open-source/contextforge/)
- **Stacklok ToolHive** (Apache-2.0): K8s operator with `MCPServer` CRD plus `MCPServerEntry` for remote servers; CRDs graduated to `v1beta1`; Cedar policies allow/deny individual tools by user/role/group claim; operator v0.32.0 (2026-06-30). A review reports 40+ security advisories in Sept to Oct 2026, including a critical auth bypass. — [ToolHive repo](https://github.com/stacklok/toolhive); [Stacklok blog: v1beta1](https://stacklok.com/blog/toolhive-grows-up-what-the-crd-graduation-to-v1beta1-means-for-your-cluster/); [thv-operator](https://pkg.go.dev/github.com/stacklok/toolhive/cmd/thv-operator); [Geekflare](https://geekflare.com/open-source/toolhive/)
- **Kong** AI MCP Proxy + AI MCP OAuth2 (Enterprise): see Section 3. — [Kong AI MCP OAuth2](https://developer.konghq.com/plugins/ai-mcp-oauth2/)
- Others: Kuadrant `mcp-gateway` and Red Hat OpenShift MCP gateway (technology preview); a Kubernetes `mcp-lifecycle-operator` (v0.1.0, v0.2.0 announced on the K8s dev list). — [Kuadrant/mcp-gateway](https://github.com/Kuadrant/mcp-gateway); [Red Hat blog](https://www.redhat.com/fr/blog/control-your-ai-agent-traffic-scale-model-context-protocol-gateway-red-hat-openshift-now-technology-preview); [K8s dev announce](https://groups.google.com/a/kubernetes.io/g/dev/c/BPI7gghJK7s)

### Inferences
- The 2026-07-28 spec strengthens the case for an MCP gateway in ADR-005. Stateless requests plus `Mcp-Method`/`Mcp-Name` headers make per-tool allowlisting, rate limiting and audit a header-level L7 policy. The no-passthrough rule means a gateway that forwards the agent's token upstream violates spec, so gateways must do token exchange or injection (aligning with ADR-006).
- For agents in CI (no human in the loop), the relevant MCP auth paths are `client_credentials` or enterprise-managed (ID-JAG-style) grants. The browser-based authorization-code flow is not usable headless. STDIO MCP servers inside the sandbox fall outside the spec's auth model entirely (env credentials). A platform should therefore prefer remote HTTP MCP servers behind the gateway over in-sandbox STDIO servers that need secrets.
- Gateway readiness for 2026-07-28 varies (Agent Router lists it "in progress" as of v1.2). Before adopting, check whether the chosen gateway supports both the 2025-11-25 and 2026-07-28 revisions during the transition.
- Because the official registry is still preview, an internal curated registry (ToolHive Registry Server, ContextForge, Docker catalog, or a Git-versioned allowlist) is needed for "MCP servers you run and pin" (reference architecture, tool servers row).

### Gaps
- Exact support for the 2026-07-28 spec in agentgateway, ContextForge, ToolHive, Docker MCP Gateway and Microsoft mcp-gateway was not confirmed.
- The EMA extension's normative text and maturity (ext-auth repo) were not read in detail.
- The current agentgateway stable release number as of Dec 2026 was not confirmed.

---

## 5. Credential brokering and identity for agents

### Takeaway
The building blocks are mature and GA: CI OIDC federation (GitHub/GitLab id_tokens), 1-hour GitHub App installation tokens, GitLab fine-grained job-token permissions (GA in 18.3, Aug 2025), RFC 8693 token exchange, and SPIFFE/SPIRE (Red Hat ZTWIM GA; Vault Enterprise SPIFFE auth). The "agent identity" layer went GA in 2026: Microsoft Entra Agent ID GA; Okta for AI Agents Core GA on 2026-06-25, with Cross App Access built on the still-draft ID-JAG; AWS AgentCore Identity. The IETF AI-agent auth work consolidated into the WIMSE WG draft `draft-ietf-wimse-aims-00` (Sept 2026), which names a WIMSE/SPIFFE ID as the agent identifier. The vendor market is consolidating fast (Cisco–Astrix).

### Cited Findings

#### CI-native identity
- GitHub App installation access tokens expire after one hour. — [GitHub docs: installation access tokens](https://docs.github.com/en/apps/creating-github-apps/authenticating-with-a-github-app/generating-an-installation-access-token-for-a-github-app)
- GitHub Actions can mint OIDC tokens for federation to cloud providers without stored secrets. — [GitHub docs: OIDC](https://docs.github.com/en/actions/security-for-github-actions/security-hardening-your-deployments/about-security-hardening-with-openid-connect)
- GitLab CI `id_tokens` provide OIDC JWTs for federation. — [GitLab docs: OIDC ID tokens](https://docs.gitlab.com/ci/secrets/id_token_authentication/)
- GitLab fine-grained permissions for CI/CD job tokens went GA in GitLab 18.3 (2025-08-26). Once enabled, job tokens "have no ability to access any API resources until you explicitly grant them permissions". Enablement is at group level (Owner); available on Free, Premium, Ultimate across .com, Self-Managed and Dedicated. — [GitLab blog](https://about.gitlab.com/blog/fine-grained-job-tokens-ga/); [GitLab docs](https://docs.gitlab.com/ci/jobs/fine_grained_permissions/)
- GitLab fine-grained personal access tokens GA in 19.2 (Aug 2026), a separate feature. — [GitLab blog](https://about.gitlab.com/blog/fine-grained-pats/)

#### Standards
- RFC 8693 OAuth 2.0 Token Exchange. — [RFC 8693](https://www.rfc-editor.org/rfc/rfc8693)
- `draft-klrc-aiagent-auth` ("AI Agent Authentication and Authorization"; versions 00 to 03 in 2026; authors including Kasselman, Lombardo, Rosomakho, Campbell, Steele, Parecki) is expired and replaced by **`draft-ietf-wimse-aims-00`** (WIMSE WG, Informational, Sept 2026, expires 2027-03-19). The draft profiles existing IETF/CNCF/OIDF specs: an agent "MUST be assigned exactly one WIMSE identifier, which MAY be a SPIFFE ID"; credentials bound via WIMSE X.509/Workload Identity Tokens or SPIFFE SVIDs; OAuth delegation and transaction tokens for authorization. — [datatracker: draft-klrc-aiagent-auth](https://datatracker.ietf.org/doc/draft-klrc-aiagent-auth/); [draft-ietf-wimse-aims-00](https://datatracker.ietf.org/doc/html/draft-ietf-wimse-aims-00)
- ID-JAG (Identity Assertion JWT Authorization Grant) remains an IETF draft (reported at draft-04, 2026-05-21 by a third party). — [datatracker: draft-ietf-oauth-identity-assertion-authz-grant](https://datatracker.ietf.org/doc/draft-ietf-oauth-identity-assertion-authz-grant/); [WorkOS](https://workos.com/blog/agent-sso-resource-app-side)
- OAuth Transaction Tokens draft (for propagating call-chain context). — [datatracker: draft-ietf-oauth-transaction-tokens](https://datatracker.ietf.org/doc/draft-ietf-oauth-transaction-tokens/)

#### Agent identity products
- **Microsoft Entra Agent ID:** listed as generally available; provides agent identities and agent identity blueprints; Conditional Access for agents needs Entra ID P1 and ID Protection for agents needs P2; includes sidecar/federation patterns for AWS, GCP, n8n. Agent 365 becomes the unified registry/control plane, with Entra Agent ID as the identity foundation (March 2026). Public preview was at Ignite 2025. — [Entra Agent ID: What's new](https://learn.microsoft.com/en-us/entra/agent-id/whats-new-agent-id); [What is Entra Agent ID](https://learn.microsoft.com/en-us/entra/agent-id/what-is-microsoft-entra-agent-id); [Entra March 2026 update](https://techcommunity.microsoft.com/t5/microsoft-entra-blog/what-s-new-in-microsoft-entra-march-2026/ba-p/4502150)
- **Okta:** Cross App Access (XAA) builds on IETF ID-JAG and extends to MCP servers; "Okta for AI Agents – Core" GA 2026-06-25. A separate XAA GA date was not found. — [Okta blog: Cross App Access](https://www.okta.com/blog/product-innovation/cross-app-access-enterprise-ai/); [Okta release overview](https://www.okta.com/en-in/products/release-overview/)
- **AWS AgentCore Identity:** credential providers with Secrets Manager BYO secrets and a managed consent portal (Section 3). — [AWS What's New](https://aws.amazon.com/about-aws/whats-new/2026/06/agentcore-identity-secrets-manager)
- **Aembit** (independent): agentic-AI release gives each agent a cryptographically verified identity, ephemeral credentials and runtime policy, optionally bound to the represented human. — [CSO Online](https://www.csoonline.com/article/4082320/aembit-introduces-identity-and-access-management-for-agentic-ai.html)
- **Astrix:** Cisco announced intent to acquire (2026-05-04, about $400M); Astrix ended standalone sales of new licenses effective 2026-06-30. — [astrix.security](https://astrix.security/); [CSA research note](https://labs.cloudsecurityalliance.org/research/csa-research-note-cisco-astrix-ai-agent-identity-market-cons/)

#### SPIFFE/SPIRE and secrets managers
- Red Hat's Zero Trust Workload Identity Manager (built on SPIRE) is GA on OpenShift. Red Hat's emerging-tech team published a SPIFFE + token exchange + Kagenti pattern for agents (2026-06-10). — [Red Hat ZTWIM GA](https://www.redhat.com/en/blog/zero-trust-workload-identity-manager-generally-available-red-hat-openshift); [Red Hat next](https://next.redhat.com/2026/06/10/wiring-zero-trust-identity-for-ai-agents-spiffe-token-exchange-and-kagenti/)
- Vault Enterprise added native SPIFFE auth in 1.21 and a SPIFFE secrets engine in 2.0. — [HashiCorp blog](https://hashicorp.com/blog/spiffe-securing-the-identity-of-agentic-ai-and-non-human-actors)
- OpenBao + SPIRE pattern: OpenBao PKI/Transit holds signing keys while SPIRE authenticates via Kubernetes auth (undated how-to). — [Control Plane](https://control-plane.io/posts/securing-agent-identity-openbao-spire/)
- CSA (Oct 2026) warns that SPIRE needs ongoing operational upkeep (workload registration, maintenance). — [CSA article](https://cloudsecurityalliance.org/articles/everyone-wants-spiffe-almost-no-one-can-afford-to-build-it-right)
- Palo Alto Networks argues OAuth alone doesn't give agents their own identity and issues SPIFFE IDs to agents (vendor). — [PANW blog](https://www.paloaltonetworks.com/blog/identity-security/ai-agent-security-spiffe-machine-identity/)

### Inferences
- For Shape A, the minimal viable identity chain is: the CI job's OIDC token → the credential broker/gateway (RFC 8693 exchange) → a short-lived GitHub App installation token or GitLab project/job token scoped to one repo, held by the proxy rather than the sandbox. GitLab's deny-by-default fine-grained job tokens are directly usable as the "per-run identity" in the reference architecture.
- `draft-ietf-wimse-aims` choosing WIMSE/SPIFFE IDs as the agent identifier supports using SPIFFE (or the K8s ServiceAccount → SPIFFE mapping) as the per-sandbox identity in Shape B. Agent-sandbox's stable hostname/identity per Sandbox maps naturally onto a SPIFFE ID per run.
- Commercial "agent identity" products (Entra Agent ID, Okta, Aembit) mostly target SaaS/enterprise-app agents acting for users. For autonomous CI agents producing MRs, workload identity + token exchange covers most needs without a new IdP product. Okta/Entra matter mainly where agents call SaaS MCP servers that require enterprise SSO (ID-JAG/EMA).
- Market consolidation (Astrix → Cisco) means standalone NHI vendors carry acquisition risk. Prefer standards-based brokers.

### Gaps
- OpenBao's 2026 release status, governance home, and dynamic-secrets support for Git hosts were not confirmed.
- Whether GitHub or GitLab added agent-specific token types (e.g., per-agent scoped tokens for coding agents) in 2026 was not researched.
- The precise GA date for Entra Agent ID and for Okta XAA was not found.
- `draft-oauth-ai-agents-on-behalf-of-user` and other individual drafts were not re-checked for status.

---

## 6. Egress control (Cilium FQDN, Istio egress gateway, Copilot-style firewalls, allowlist proxies)

### Takeaway
FQDN-based egress allowlisting is the industry norm for coding agents. GitHub's Copilot cloud agent ships a default "recommended allowlist" and, since April 2026, org-level firewall settings. The well-documented gotchas: Copilot's firewall covers only processes started by the agent's Bash tool, **not MCP servers or setup steps**; Cilium `toFQDNs` needs a companion L7 DNS rule, runs its DNS proxy in-agent by default (the HA standalone proxy is alpha), and some managed K8s platforms can't enable it; Istio's egress gateway is not a security boundary without NetworkPolicy.

### Cited Findings
- **GitHub Copilot cloud agent firewall:** recommended allowlist on by default (OS package repos for Debian/Ubuntu/Red Hat, Playwright browser-download hosts, etc.); custom allowlist entries allow the domain and all subdomains; disabling the recommended list increases risk. — [Customize the agent firewall](https://docs.github.com/en/copilot/how-tos/use-copilot-agents/cloud-agent/customize-the-agent-firewall); [Copilot allowlist reference](https://docs.github.com/en/enterprise-cloud@latest/copilot/reference/copilot-allowlist-reference)
- **Gotcha:** the firewall "only applies to processes started by the agent via its Bash tool" and "does not apply to Model Context Protocol (MCP) servers or processes started in configured Copilot setup steps." — [GitHub docs (legacy page)](https://docs.github.com/en/copilot/how-tos/agents/copilot-coding-agent/customizing-or-disabling-the-firewall-for-copilot-coding-agent)
- Org admins can manage the agent firewall across all repos and decide whether repos may add entries (2026-04-03). — [GitHub changelog](https://github.blog/changelog/2026-04-03-organization-firewall-settings-for-copilot-cloud-agent/)
- **Cilium `toFQDNs`:** enforced via an in-agent DNS proxy by default; the Standalone DNS Proxy for HA is **alpha** and depends on gRPC to the agent; `toFQDNs` has no effect without an L7 DNS rule covering the endpoint; `matchName` is exact and `matchPattern` takes wildcards; the effect of `toFQDNs` "may change long after a policy is applied, as DNS data changes". — [Cilium: DNS-based policies](https://docs.cilium.io/en/stable/security/dns/); [Cilium: Standalone DNS Proxy (alpha)](https://docs.cilium.io/en/stable/security/standalone-dns-proxy/)
- Managed-platform constraints: AKS managed Cilium supports wildcard FQDN policies only partially; CoreWeave's managed Cilium requires `enable-bpf-tproxy=false` for the L7 DNS proxy (not user-changeable); on DigitalOcean DOKS, DNS-based policies reportedly don't work with the default install (`--enable-l7-proxy` not enabled). — [AKS FQDN filtering concepts](https://learn.microsoft.com/en-us/azure/aks/container-network-security-fqdn-filtering-concepts); [CoreWeave](https://docs.coreweave.com/products/networking/cilium-network-policy-cks-patterns); [DigitalOcean community](https://www.digitalocean.com/community/questions/cilium-dns-based-egress-rules-don-t-work-on-doks)
- Upstream K8s: NPEP-133 proposes an FQDN selector for egress in the Network Policy API (portable FQDN policy). — [NPEP-133](https://network-policy-api.sigs.k8s.io/npeps/npep-133)
- **Istio egress gateway:** Istio docs note that Istio cannot securely enforce that all egress traffic flows through the egress gateway; it must be combined with Kubernetes NetworkPolicy or similar. — [Istio egress gateway task, additional security considerations](https://istio.io/latest/docs/tasks/traffic-management/egress/egress-gateway/)
- **Proxy-based allowlists inside the sandbox:** Anthropic `srt` routes all sandboxed traffic through localhost HTTP/SOCKS5 proxies with domain allowlists (bubblewrap network namespace on Linux). — [sandbox-runtime](https://github.com/anthropic-experimental/sandbox-runtime)
- Docker Sandboxes injects credentials outside the microVM (an egress-proxy-plus-injection pattern). — [Docker blog](https://www.docker.com/blog/docker-sandboxes-run-claude-code-and-other-coding-agents-unsupervised-but-safely/)

### Inferences
- The Copilot firewall gap (MCP servers and setup steps not covered) generalizes: harness-level allowlists cover only the harness's own tool processes. Egress must be enforced at the pod/network layer (CNI FQDN policy or a mandatory egress proxy) so that MCP servers, package managers and build tools started inside the sandbox are also covered.
- Layering suggestion consistent with ADR-006: (1) default-deny CNI NetworkPolicy permitting only the in-cluster gateway/proxy and DNS; (2) an FQDN-allowlisting egress proxy (OpenShell/Envoy/Squid) per path; (3) optionally Cilium `toFQDNs` as defense in depth. Because the standalone DNS proxy is alpha, a Cilium agent restart is a brief DNS-policy availability risk for running agents.
- The Copilot recommended allowlist reference is a practical starting point for the "package proxies" allowlist, but a platform with internal package mirrors should allowlist only the mirrors.

### Gaps
- No 2026 primary-source comparison of Squid vs Envoy vs dedicated agent egress proxies (e.g., TLS interception vs SNI-only filtering) was found.
- Istio ambient-mode egress (waypoints) status for FQDN allowlisting was not researched.
- Whether Kubernetes NPEP-133 has shipped in any Network Policy API release was not confirmed.

---

## 7. Agent observability (OTel GenAI semconv, Langfuse, Phoenix, LangSmith, Braintrust, Datadog, Claude Code OTel)

### Takeaway
OpenTelemetry GenAI semantic conventions (including agent and MCP spans) are still all at **Development** status, with no stabilization date. In June 2026 (semconv v1.42.0) they moved to a separate `semantic-conventions-genai` repo. Despite that, backends converged on ingesting them: Datadog natively since v1.37, plus Langfuse, LangSmith and Braintrust via OTLP. Claude Code exports OTel metrics and events (traces in beta), redacts content by default, and lets managed settings lock destinations, which makes it the most enterprise-ready harness telemetry found. Langfuse (MIT, acquired by ClickHouse Jan 2026) is the default self-hosted choice. Phoenix is Elastic License 2.0. LangSmith self-hosting is Enterprise-only.

### Cited Findings

#### OpenTelemetry GenAI semantic conventions
- GenAI spans are marked "Status: Development"; agent spans cover `create_agent`, `invoke_agent`, `invoke_workflow`, `plan`, `execute_tool`; MCP has its own client/server span and metric conventions. — [OTel semconv: GenAI](https://opentelemetry.io/docs/specs/semconv/gen-ai/); [GenAI agent spans](https://opentelemetry.io/docs/specs/semconv/gen-ai/gen-ai-agent-spans/)
- In semconv v1.42.0 (2026-06-12), GenAI, OpenAI-specific and MCP conventions moved to a separate `open-telemetry/semantic-conventions-genai` repo; secondary sources say no GenAI attribute is Stable and no public stabilization timeline exists. — [semantic-conventions-genai repo](https://github.com/open-telemetry/semantic-conventions-genai); [Greptime (May 2026)](https://greptime.com/blogs/2026-05-09-opentelemetry-genai-semantic-conventions); [Dash0 (Sept 2026)](https://www.dash0.com/knowledge/opentelemetry-genai-semantic-conventions-explained)

#### Claude Code OTel export
- Signals: metrics and logs/events (OTLP, Prometheus, console); traces in **beta** (`CLAUDE_CODE_ENHANCED_TELEMETRY_BETA=1`, `OTEL_TRACES_EXPORTER`). Enable with `CLAUDE_CODE_ENABLE_TELEMETRY=1`. — [Claude Code monitoring](https://code.claude.com/docs/en/monitoring-usage)
- Metrics include `claude_code.session.count`, `lines_of_code.count`, `pull_request.count`, `commit.count`, `cost.usage` (USD), `token.usage` (input/output/cacheRead/cacheCreation), `code_edit_tool.decision`, `active_time.total`. Events include `user_prompt`, `tool_result` (tool_name, success, duration_ms, decision_source), `api_request` (cost_usd, tokens, model), `api_error`, `tool_decision`, `mcp_server_connection`, `managed_settings_resolved`, `subagent_completed`. — [monitoring docs](https://code.claude.com/docs/en/monitoring-usage)
- Content redacted by default: prompts (`OTEL_LOG_USER_PROMPTS`), responses, tool details (`OTEL_LOG_TOOL_DETAILS`), tool output (`OTEL_LOG_TOOL_CONTENT`, requires tracing) and raw API bodies are all opt-in; content truncated at 60 KB. — [monitoring docs](https://code.claude.com/docs/en/monitoring-usage)
- Governance: when managed settings set the OTLP endpoint/protocol/credentials, conflicting developer-set variables are removed. Repo settings "cannot enable telemetry, set destinations, or capture content" (a repo can only disable a signal). `otelHeadersHelper` supplies dynamic auth headers. `OTEL_*` vars are not passed to subprocesses (Bash, hooks, MCP servers). — [monitoring docs](https://code.claude.com/docs/en/monitoring-usage)
- Trace propagation: W3C `TRACEPARENT` goes to Bash subprocesses, and to model and HTTP MCP requests **only when `ANTHROPIC_BASE_URL` is unset or points at the Anthropic API**. GenAI semconv support is partial (`gen_ai.system`, `gen_ai.request.model`, `gen_ai.response.id`, `gen_ai.response.finish_reasons`, `gen_ai.tool.call.id`). — [monitoring docs](https://code.claude.com/docs/en/monitoring-usage)

#### Other harness/gateway telemetry
- Codex CLI: OTel via `[otel]` in `config.toml`; AWS CloudWatch documents coding-agent monitoring for Codex. — [AWS CloudWatch](https://docs.aws.amazon.com/AmazonCloudWatch/latest/monitoring/coding-agents-codex.html)
- Envoy AI Gateway / Agent Router v1.1 adds OpenTelemetry GenAI tracing at the gateway. — [v1.1 notes](https://aigateway.envoyproxy.io/release-notes/v1.1)

#### Backends
- **Langfuse:** acquired by ClickHouse (announced 2026-01-16); "No licensing changes planned"; MIT; self-hosting remains "first-class". — [Langfuse: joining ClickHouse](https://langfuse.com/blog/joining-clickhouse); [ClickHouse blog](https://clickhouse.com/blog/clickhouse-acquires-langfuse-open-source-llm-observability)
- Langfuse is MIT "except for its ee folders"; Arize Phoenix is listed as **Elastic License 2.0** (source-available); MLflow is Apache-2.0 (comparison by MLflow, a competitor). — [MLflow articles: Arize Phoenix](https://mlflow.org/articles/tags/arize-phoenix/)
- **Datadog LLM Observability** natively supports OTel GenAI semconv v1.37+ via the Collector or the Agent in OTLP mode (2025-12-01). — [Datadog blog](https://www.datadoghq.com/blog/llm-otel-semantic-convention/); [Datadog docs](https://docs.datadoghq.com/llm_observability/instrumentation/otel_instrumentation/)
- **LangSmith:** self-hosted and hybrid deployment are Enterprise-plan only; accepts OTLP spans. — [LangSmith pricing](https://www.langchain.com/pricing-langsmith); [MLflow comparison](https://mlflow.org/articles/braintrust-vs-langsmith-vs-langfuse-agent-observability/)
- **Braintrust:** OTLP traces ingest endpoint; Enterprise offers self-hosted/BYOC; one secondary source says hybrid self-hosting is closed to new customers from 2026-11-04 (unverified). — [MLflow comparison](https://mlflow.org/articles/braintrust-vs-langsmith-vs-langfuse-agent-observability/)

### Inferences
- **Gotcha for ADR-005:** routing Claude Code through a model gateway (setting `ANTHROPIC_BASE_URL`) stops trace-context propagation on model and MCP requests. End-to-end traces then have to be stitched at the gateway, e.g., by correlating gateway OTel GenAI spans with run IDs/session IDs, not by `traceparent`.
- Since GenAI semconv is unstable and now versioned in a separate repo, the state plane should store raw OTLP plus a platform-owned run-record schema (run ID, path, MR, cost, outcome) rather than keying dashboards solely on `gen_ai.*` attribute names, which may change.
- Claude Code's "repo cannot enable telemetry or capture content" rule, plus managed endpoint locking, fits a multi-tenant platform. Opting into prompt/tool-content capture should be a per-path decision because of the data classification in 06-threat-model.
- Langfuse self-hosted (MIT, ClickHouse-backed) is the low-lock-in default for an on-prem state plane. Phoenix's ELv2 restricts offering it as a managed service, which matters only if the platform is exposed to external customers.

### Gaps
- Honeycomb's LLM/agent observability features were not researched.
- Whether Langfuse, Phoenix or others natively parse Claude Code's `claude_code.*` events (vs generic OTLP logs) was not confirmed.
- Arize Phoenix's license was taken from a competitor's comparison, not Arize's own LICENSE file.

---

## 8. Evaluation frameworks for coding agents (SWE-bench family, Terminal-Bench, Inspect, promptfoo, DeepEval, repo-specific eval sets)

### Takeaway
Public coding benchmarks lost credibility in 2026. OpenAI stopped reporting SWE-bench Verified (2026-02-23) over contamination and flawed tests, and Epoch AI rates both Verified and SWE-bench Pro "Flawed" (audits estimate 30% or more of Pro tasks broken). Contamination-resistant options are SWE-bench-Live, SWE-rebench and Terminal-Bench 2.x (via the Harbor framework). For a platform, the actionable tooling is a harness that runs real agents in sandboxes: Inspect (UK AISI) with its Kubernetes sandbox plugin and Inspect SWE (runs Claude Code and Codex CLI), Harbor, or promptfoo (being acquired by OpenAI, stated to stay open source). The emerging practice is repo-specific eval sets mined from merged PRs and replayed with multiple trials (pass^k).

### Cited Findings

#### Public benchmarks
- OpenAI stopped reporting SWE-bench Verified (2026-02-23), citing training contamination from public repos and flawed tests in an audit of 138 problems; it recommends SWE-bench Pro until better uncontaminated evals exist. — [OpenAI: Why we no longer evaluate SWE-bench Verified](https://openai.com/index/why-we-no-longer-evaluate-swe-bench-verified/)
- SWE-bench Pro (Scale AI): 1,865 tasks (731 public, 276 commercial/private, 858 held-out). — [SWE-bench Pro paper](https://arxiv.org/html/2509.16941v2); [Epoch review](https://epoch.ai/benchmarks/swe-bench-pro/review)
- Epoch AI rates SWE-bench Verified "Flawed" (assume all models trained on its codebases) and SWE-bench Pro "Flawed" (audits estimate 30% or more of tasks broken, including OpenAI's July 2026 audit). — [Epoch: Verified review](https://epoch.ai/benchmarks/swe-bench-verified/review); [Epoch: Pro review](https://epoch.ai/benchmarks/swe-bench-pro/review)
- SWE-bench-Live (Microsoft): 1,890 tasks from GitHub issues created since 2024 across 223 repos, each with its own Docker image; the best early pairing scored 19.25% vs much higher on Verified. — [Microsoft Research](https://www.microsoft.com/en-us/research/publication/swe-bench-goes-live/); [arXiv 2505.23419](https://arxiv.org/html/2505.23419v2)
- SWE-rebench (Nebius): automated pipeline mining fresh GitHub tasks for a decontaminated leaderboard; dataset of 21,000+ interactive Python SWE tasks. — [arXiv 2505.20411](https://arxiv.org/html/2505.20411v2)
- Terminal-Bench 2.0 and the Harbor framework launched 2025-11-07; leaderboard submissions must run `terminal-bench@2.0` through Harbor, and the official leaderboard shows the agent harness and verified trajectories. Terminal-Bench 2.1 modifies 26 tasks (bugs, timeouts, reward-hacking robustness); community submissions to 2.1 are currently closed. — [tbench.ai announcement](https://www.tbench.ai/news/announcement-2-0); [tbench.ai leaderboard](https://tbench.ai/leaderboard); [terminal-bench-2-1](https://github.com/harbor-framework/terminal-bench-2-1)
- SWE-bench "Bash Only" leaderboard fixes the harness (mini-SWE-agent) to compare models. — [SWE-bench Bash Only](https://swebench.com/bash-only.html)

#### Eval harnesses
- **Inspect (UK AI Security Institute):** `inspect-k8s-sandbox` runs agentic evals in Kubernetes (0.4.0, 2026-03-04, requires inspect-ai 0.3.161+); other sandboxes include Docker (default), EC2, Proxmox, Modal; the Inspect Sandboxing Toolkit gives guidance on choosing isolation. — [PyPI: inspect-k8s-sandbox](https://pypi.org/project/inspect-k8s-sandbox); [AISI: Inspect Sandboxing Toolkit](https://aisi.gov.uk/blog/the-inspect-sandboxing-toolkit-scalable-and-secure-ai-agent-evaluations); [Inspect extensions](https://inspect.aisi.org.uk/extensions/)
- **Inspect SWE** (Meridian) runs Claude Code and Codex CLI as agents inside Inspect; AISI also published SandboxEscapeBench (container-breakout capability benchmark built in Inspect). — [Inspect extensions](https://inspect.aisi.org.uk/extensions/extensions_content.html); [AISI: SandboxEscapeBench](https://www.aisi.gov.uk/blog/can-ai-agents-escape-their-sandboxes-a-benchmark-for-safely-measuring-container-breakout-capabilities)
- **METR Hawk** runs Inspect evals as isolated Kubernetes pods on EKS. — [METR/hawk](https://github.com/METR/hawk)
- **promptfoo:** OpenAI announced its acquisition (2026-03-09), to integrate into OpenAI Frontier; OpenAI said it would remain open source under its current license. Deal-close confirmation not found. — [OpenAI: to acquire Promptfoo](https://openai.com/index/openai-to-acquire-promptfoo/); [The Next Web](https://thenextweb.com/news/openai-acquires-promptfoo-ai-security-frontier)

#### Building repo-specific eval sets
- Anthropic's guidance: effective coding-agent evals "usually rely on well-specified tasks, stable test environments, and thorough tests for the generated code"; separate transcript from outcome; favor consistency metrics (pass^k) for production. — [Anthropic engineering: Demystifying evals for AI agents](https://www.anthropic.com/engineering/demystifying-evals-for-ai-agents)
- Practitioner pattern (vendor guide): build from roughly the last 50 merged PRs, reset to the parent commit, replay with candidate agents several times from clean checkouts, and score golden-PR replay, tool-call correctness, multi-file coherence, plan coherence and rollback discipline. — [Future AGI guide (vendor)](https://futureagi.com/blog/evaluating-coding-agents-2026/)
- Tiny Eval (OSS) builds compact benchmarks from historical GitHub PRs with isolated repo snapshots and judges candidate diffs against the merged PR. — [Tiny Eval](https://tiny-eval.vercel.app/index.html)
- LangChain (July 2026) describes a skill that has coding agents build evals from repository context and agent traces, output as Harbor-format tasks; "the first verifier was rarely the final one". LangChain also published ReviewBench for code-review agents. — [LangChain: automating eval engineering](https://langchain.com/blog/towards-automating-eval-engineering); [LangChain: ReviewBench](https://langchain.com/blog/evaluating-code-review-agents-with-reviewbench)
- Operational caveat: one engineering leader reports agent evals were hard to make reliable enough to block CI and considered pass-at-least-once-in-three-tries gating. — [Lethain: Building an internal agent: evals](https://lethain.com/agents-evals/)

### Inferences
- For the platform's harness-selection and change-management gate (ADR-001 revisit triggers), public SWE-bench numbers should not be decisive. A small internal suite drawn from the platform's own paths fits better, e.g., past vulnerability-remediation MRs (04-path) and MR reviews (05-path), each with deterministic graders (tests pass, scanner finding cleared, diff-policy job passes) and multiple trials.
- Harbor's task format and Inspect's `k8s-sandbox` both run inside the same agent-sandbox/gVisor/Kata infrastructure as production. Running evals on the production execution plane also tests isolation and egress policy, not just model quality.
- The vulnerability-remediation path has a natural automated oracle (re-scan shows the CVE closed + CI green). It is the cheapest place to start a repo-specific eval set.
- Benchmark contamination applies to internal repos too, if they are public or mirrored into training data. Hold out recent MRs (after the model's training cutoff) for regression sets.

### Gaps
- DeepEval (Confident AI) license, 2026 status, and coding-agent features were not researched.
- promptfoo's current license name (MIT vs other) and deal-close status were not confirmed.
- No primary-source case study was found of a large org's internal repo-specific coding-agent eval program with published methodology and numbers.
- Current SWE-bench Pro and Terminal-Bench 2.x leaderboard standings as of Dec 2026 were not captured.
