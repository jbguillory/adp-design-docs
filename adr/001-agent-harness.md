# ADR-001: Agent harness

Status: Proposed · Date: `<date>`

## Context

The harness is the agent loop: it calls the model, uses tools, edits files and runs commands. It must run headless in a sandbox, support the authorized model endpoint (ADR-004), take policy it can't override (09 L2), run deterministic hooks, and emit traces (10).

Headless modes skip the interactive trust prompts. A harness that clones a repo and runs headless may therefore execute config the repo supplies (hooks, MCP servers, project settings). Agent workflows also run repository-controlled code, so anything in the job environment, including model API keys, is readable by that code. Both points are selection criteria below.

## Options

### A: Vendor CLI agent in headless mode (e.g. Claude Code `-p`)
- **Pros:**
  - mature;
  - non-interactive mode;
  - **managed settings** that override repo and user config. A self-hosted runner reads the managed settings file in its image;
  - hooks (after edits; before stop) and permission allow/deny rules;
  - `--permission-mode dontAsk` denies anything that would prompt, documented as "useful for locked-down CI runs";
  - the `system/init` event reports `mcp_server_errors`, so a CI gate can fail closed when a configured MCP server didn't start;
  - supports major cloud model endpoints through standard cloud credentials;
  - OTel export.
- **Cons:**
  - Tied to one vendor's agent loop; you depend on its release cadence.
  - **Repo-config execution trap.** Without `--bare`, a `-p` session "runs the hooks in a project's `.claude/settings.json` and connects the servers in its `.mcp.json`", with no trust dialog and no per-server approval.
  - **`--bare` vs hooks trade-off.** `--bare` skips that auto-discovery (and CLAUDE.md, skills, subagents), but it also disables hooks passed via `--settings`, plugin hooks and Agent SDK hook callbacks. A platform that enforces policy with hooks must either put them in managed settings baked into the runner image, or run without `--bare` and rely on an explicit MCP config plus managed settings to block repo config. Whether managed-settings hooks run under `--bare` is not documented; test it.
  - In `--bare` mode the Anthropic API takes only `ANTHROPIC_API_KEY` or an `apiKeyHelper`; cloud endpoints (Bedrock and others) read their own provider credentials.
- Maturity / version checked: flag behavior as of Dec 2026 (v2.1.25x–v2.1.30x builds); verify against current docs, since these flags change monthly.

### B: kagent 1.0
- **Pros:**
  - Kubernetes-native (CRDs);
  - a harness abstraction that can wrap vendor CLIs (`claude`, `codex`, bring-your-own);
  - MCP tools as resources.
- **Cons:**
  - in 1.0 it runs agents on Agent Substrate, whose documentation (as of Dec 2026) covers GKE only, so check support for your distribution;
  - some model providers are supported only through API-key or bearer-token auth (check yours).

### C: Stacklok Mecatl
- **Pros:** separates the agent loop from execution; a tool catalog; an agent identity design (SPIFFE-based, still a draft).
- **Cons:**
  - 0.0.x;
  - the server is unauthenticated by default and meant for local use;
  - it has its own loop, so it doesn't run vendor CLIs;
  - check provider coverage for your endpoint.

### D: Custom loop on an agent SDK
- **Pros:** full control; minimal dependencies.
- **Cons:** you own the loop, the tool plumbing, policy enforcement and upgrades. Usually not worth it for an MVP.

### E: OpenAI Codex CLI in headless mode (`codex exec`)
- **Pros:**
  - mature headless entry point with JSONL events and schema-conforming output;
  - built-in sandbox modes (`read-only` default, `workspace-write`);
  - **safer default for repo config:** project config and project-defined MCP servers load only with `--trust`;
  - a first-party CI action.
- **Cons:**
  - tied to one vendor's loop and models; check support for your authorized endpoint and its auth method (ADR-004);
  - `--full-auto` is being removed in favor of `--sandbox workspace-write`;
  - a user report (unconfirmed) says MCP tool calls in `codex exec` can be auto-cancelled because no config key suppresses the approval prompt.
- Maturity / version checked: as of Dec 2026; verify against current docs.

### Other harnesses noted, not recommended for new paths
- **Gemini CLI:** consumer tiers were sunset on 2026-06-18, about 30 days after the announcement, in favor of Antigravity CLI. It stays available through paid API keys. The lesson is the short notice: a vendor can reposition a CLI quickly.
- **OpenHands:** headless mode always runs in always-approve mode, so policy rests entirely on the sandbox.

### API keys in workflows that run repository code (any option)
Both leading vendors say not to put model API keys in job-level environment variables in workflows that run repository-controlled code. Prefer gateway- or proxy-held credentials (ADR-005, ADR-006) to any key in the sandbox.

## Criteria

| Criterion | Weight | A | B | C | D | E |
|---|---|---|---|---|---|---|
| Works with the authorized model endpoint and its auth method | must | | | | | |
| Policy the agent can't override (managed config) | must | | | | | |
| Repo-supplied config (hooks, MCP servers, settings) does not run headless, or can be reliably disabled | must | | | | | |
| Deterministic hooks in the loop, compatible with that lockdown | high | | | | | |
| Headless and batch operation | must | | | | | |
| No model API key in the job environment | high | | | | | |
| OTel tracing | high | | | | | |
| Runs on our Kubernetes distribution | must | | | | | |
| Maturity / support | high | | | | | |
| Lock-in | medium | | | | | |

## Default recommendation

**A for the MVP** (unchanged), wrapped in a thin path runner the platform owns. The runner handles inputs, outputs, run records and budgets, so the harness can be swapped later. **The platform's eval suite (10) is the gate for any harness switch.** Gemini CLI's short-notice sunset shows the wrapper is required, not optional.

Configure A for headless use as follows (flags as of Dec 2026; verify against current docs):

- Bake managed settings, including any policy hooks, into the runner image.
- Either run with `--bare` and an explicit MCP config, or confirm that managed settings block the repo's `.claude/settings.json` hooks and `.mcp.json` servers. Record which one the platform chose and why.
- Use `--permission-mode dontAsk` and an explicit tool allowlist.
- Fail the run if `system/init` reports any `mcp_server_errors`.
- Keep model credentials out of the job environment (ADR-006).

Watch B, C and E. E is the closest alternative if the authorized endpoint supports it.

## Consequences

- The `--bare` vs hooks choice must be tested before the MVP, because it decides where L2 policy lives (09).
- Harness flags change monthly, so pin the harness version per path version and re-check flags on each upgrade.
- The wrapper and eval suite cost some work up front but turn a forced migration into a routine change.

## Revisit when

- kagent supports your distribution.
- Mecatl reaches a stable release with authentication and your provider.
- The vendor documents whether managed hooks run under `--bare`, or makes `--bare` the default for `-p` (the docs say it will).
- A vendor announces a deprecation or tier change for the harness you use.

## Sources

- [Claude Code: run programmatically (headless)](https://code.claude.com/docs/en/headless)
- [Claude Code settings](https://code.claude.com/docs/en/settings)
- [Codex non-interactive mode](https://learn.chatgpt.com/docs/non-interactive-mode)
- [openai/codex issue #24135 (user report)](https://github.com/openai/codex/issues/24135)
- [Google: transitioning Gemini CLI to Antigravity CLI](https://developers.googleblog.com/an-important-update-transitioning-gemini-cli-to-antigravity-cli/)
- [The Register: Gemini CLI via paid API keys](https://www.theregister.com/ai-ml/2026/05/20/bye-bye-gemini-cli-google-nudges-devs-toward-antigravity/5243605)
- [OpenHands headless](https://docs.openhands.dev/openhands/usage/cli/headless)
- [kagent core concepts](https://kagent.dev/docs/kagent/latest/about/core-concepts.md)
- [kagent agent harness](https://kagent.dev/docs/kagent/latest/agents/agent-harness.md)
- [kagent model providers](https://kagent.dev/docs/kagent/latest/setup/model-providers/about-model-providers.md)
- [GKE: About Agent Substrate](https://docs.cloud.google.com/kubernetes-engine/ai-ml/about-agent-substrate)
- [Mecatl (pkg.go.dev)](https://pkg.go.dev/github.com/stacklok/mecatl)
- [Mecatl on Kubernetes](https://mecatl.dev/docs/operating/mecak8s)
- [Mecatl agent identity draft](https://github.com/stacklok/mecatl/blob/v0.0.53/docs/drafts/agent-identity/README.md)
- [CNCF: The case for a cloud native agent harness](https://cncf.io/blog/2026/09/28/the-case-for-a-cloud-native-agent-harness)
