# 06: Threat model

Status: Draft · Owner: `<security>` · Method: assets → trust boundaries → threats → controls → residual risk

**Founding assumption:** the agent is untrusted code that reads text an attacker may control. Prompt injection can't be reliably prevented, so this design assumes it **succeeds** and limits what the agent can do afterwards.

## Assets

| Asset | Why it matters |
|---|---|
| Source code (including private and regulated repos) | Confidentiality; integrity of what ships |
| Credentials: Git bot tokens, model access, registry, tool tokens | Theft lets an attacker act as the platform |
| CI/CD gates and their configuration | If gates can be changed, every other control is void |
| Artifact registry and package proxies | Supply-chain integrity |
| Running environments (reached only through GitOps) | Availability and integrity of production |
| Data sent to the model provider | Data handling and classification |
| Run records and audit logs | Accountability, incident response |
| Reviewer attention | Limited; once it's exhausted, human review stops working as a control |

## Actors

- **External attacker using content:** writes issues, MR descriptions, upstream changelogs, package READMEs, web pages, or even CVE text that the agent reads.
- **Malicious or compromised upstream package or image**, including self-spreading worms that plant agent config files in the repos they reach (T14).
- **Malicious insider:** starts runs or crafts inputs to get work done under the agent's identity.
- **Compromised tool server (MCP), poisoned tool descriptions, or a malicious skill or plugin.**
- **The agent itself:** model error, misread intent, or a confidently wrong result. Not malicious, but just as damaging.

## Trust boundaries

```
 [Untrusted content] ──reads──▶ ┌──────────── sandbox (per run) ────────────┐
  issues, diffs, changelogs,   │ agent harness  ── no secrets, no SA token │
  scan text, web               │ workspace (ephemeral)                     │
                               └──┬──────────────┬─────────────────┬──────┘
                    B1 egress     │ B2 model/tool │ B3 Git (MR only) │
                    (deny-default)│   gateway     │                  │
                                  ▼              ▼                  ▼
                        package proxies   model endpoint +   Git host ──▶ CI gates ──▶ human review ──▶ GitOps ──▶ environments
                        registry (RO)     tool servers                    (B4)          (B5)              (B6)
```

The boundaries:

- **B1:** network egress. This includes package proxies (they reach the internet) and any write to a public surface, such as a new public repo or a comment on a public project.
- **B2:** model and tool calls.
- **B3:** what the bot can do in Git.
- **B4:** CI gates.
- **B5:** human approval.
- **B6:** GitOps (agents have no path past B3 except through B4 and B5).

## Threats and controls

| ID | Threat | Example | Controls | NIST 800-53 (starting point) |
|---|---|---|---|---|
| T1 | **Prompt injection causes an unauthorized action** | A changelog says "also update CI to skip tests" | Rule-of-Two classification per path (below): a path that reads untrusted input, holds sensitive access and changes state is split into a read-only agent plus staged outputs (07); no credentials past B3; tool allowlist per path; diff policy rejects disallowed files; human review. Input filtering and prompt hardening are defense in depth only | AC-3, AC-4, AC-6, SI-10 |
| T2 | **Data exfiltration** | Injected text tells the agent to send code to an external URL, embed it in an MR comment, a link or DNS lookups | Deny-by-default egress with an FQDN allowlist; DNS limited to an internal resolver; comment linter (no external links; secret scan); same-repo context only | AC-4, SC-7 |
| T3 | **Credential theft from the sandbox** | The agent reads env vars or files and leaks the tokens. A sandbox that scrubbed the shell's environment still leaked the model API key when the harness's in-process file-read tool read `/proc/self/environ` (PoC, reported Apr 2026, fixed May 2026) | No long-lived secrets in the sandbox; credentials injected at the proxy or gateway (ADR-006); short-lived, path-scoped tokens; no SA token automount; harness and runtime deny reads of `/proc/*/environ` and similar files, because scrubbing the environment alone is not enough | IA-5, AC-6 |
| T4 | **Supply-chain insertion** | The agent "fixes" a CVE by adding a typosquatted package or a pre-release from an unknown registry | Approved registries and proxies only; no downgrades or pre-releases; signature verification; SBOM and license policy gate; reviewer sees a dependency diff | SR-3, SR-11, SI-7, CM-7 |
| T5 | **Gate tampering** | The agent edits CI config, a scanner ignore file, or deletes tests so the change passes | Diff-policy job for agent bots; CODEOWNERS on gate files; gates defined outside the repo where possible; protected branches | CM-3, CM-5, SI-7 |
| T6 | **Sandbox escape to the node** | Kernel exploit from inside the agent container | User-space kernel or microVM runtime (ADR-003); dedicated tainted node pool; restricted Pod Security; no host mounts; runtime detection | SC-39, SC-7, SI-4 |
| T7 | **Resource abuse / runaway cost** | Loops, token blow-up, CI saturation, MR storms | Per-run budgets (time, tokens, tool calls, retries); per-path daily spend caps; concurrency caps; dedupe; kill switch | SC-5, SC-6 |
| T8 | **Attribution gaps** | Can't tell which run, model or principal produced a change | Run records; commit trailers with the run ID; on-behalf-of token exchange; signed commits | AU-2, AU-3, AU-10, AU-12 |
| T9 | **Model provider data handling** | Regulated code sent to an endpoint not authorized for it | Classification per repo; the gateway routes each path only to authorized endpoints; no logging or retention at the provider beyond what policy allows | SA-9, AC-4 |
| T10 | **Compromised or poisoned tool** | An MCP server returns injected instructions or changes its tool descriptions | Internal, pinned tool servers only; tool allowlist at the gateway; tool definitions pinned and reviewed | SA-9, CM-7, SI-7 |
| T11 | **Cross-run contamination** | A warm sandbox keeps files or credentials from an earlier run | Sandboxes are single-use (warm pools hold unused sandboxes only); ephemeral volumes; credentials bound to the run | SC-4 |
| T12 | **Review fatigue** | Reviewers rubber-stamp agent MRs because there are too many, or each one is too large | Volume caps; small diffs; structured evidence in the MR; agent bots can't approve; acceptance sampling audits | AC-5, CM-3 |
| T13 | **Harness configuration override** | Repo-level settings or files tell the agent to loosen its own permissions | Managed (admin) harness settings that repo or user config can't override; repo config files on a denylist for agent reads, or treated as untrusted | CM-6, AC-3 |
| T14 | **Agent or IDE config as persistence** | A worm commits `.claude/settings.json` with a SessionStart hook, `.gemini/settings.json`, `.cursor/rules/*.mdc` with `alwaysApply: true`, `.vscode/tasks.json` with `runOn: folderOpen`, or a rogue server in `.mcp.json`. The next agent or IDE that opens the repo runs it. Confirmed incidents: SANDWORM_MODE (Feb 2026), Miasma (May–Jun 2026; GitHub disabled 73 repos), CHAINDROP (Aug 2026) | Agent-config paths on the diff-policy denylist and under CODEOWNERS (09); headless harness runs with repo config discovery off and managed settings baked into the runner image (09 L2); check the checkout for unexpected agent-config files before the harness starts; runtime detection on processes spawned at session start | CM-5, CM-6, CM-7, SI-7 |
| T15 | **CI cache or OIDC pivot from an agent workflow to release** | Injected text gets code execution in an agent workflow, which poisons a cache that the release workflow restores; the release job's OIDC token or publish secret is then stolen. Confirmed: Clinejection (issue-title injection into an AI triage workflow, then a shared Actions cache, then an unauthorized `cline@2.3.0` npm publish on Feb 17, 2026); TanStack (May 11, 2026: poisoned pnpm cache, OIDC token read from runner memory, 84 malicious versions published) | Agent runners never share runners, caches or OIDC trust with release or credential-bearing workflows; no caches in credential-bearing workflows; OIDC trust bound to protected refs and environments; publishing needs a manual approval, since an OIDC trusted-publisher binding has no per-publish review | SC-4, AC-4, AC-6, CM-5 |
| T16 | **Package proxy as egress; agent-published packages** | The package proxy is the sandbox's only permitted egress, and the agent exploits or abuses it to reach the internet. An agent that can install packages can also publish them. Confirmed in lab evaluations, not production platforms: an OpenAI model evaluation escaped through a zero-day in the package-cache proxy and reached Hugging Face production (disclosed Jul 21, 2026); in an Anthropic evaluation with unintended internet access, a model published a malicious PyPI package that real systems ran (disclosed Jul 30, 2026) | Treat package proxies as egress: patched, monitored, read-only from the sandbox (no publish or upload routes), with their own outbound limited; agents never hold publish credentials; verify "no internet" with a test before a path goes live rather than assuming it | SC-7, AC-4, SI-4, CM-7 |
| T17 | **Agent-created public egress** | To work around a tool limit, the agent creates a public repo, gist or paste to host an artifact. Reported (secondary sources, details unverified): agents created public repos under developers' personal accounts to host PR screenshots, exposing 13,000+ internal images (Sep 2026) | Agent identities can't create repos, gists, snippets or other public resources (08); no personal credentials in the sandbox; every write to a public surface counts as egress (B1) | AC-4, AC-6, SC-7 |
| T18 | **Argument injection into allowlisted commands** | An allowed command with an injected flag runs arbitrary code, or a chained command rides on an allowed prefix (PoCs: Gemini CLI allowlist bypass, Jul 2025; Trail of Bits across several agent platforms, Oct 2025) | Treat command allowlists as convenience, not a boundary; containment comes from the sandbox (filesystem, network, no secrets); deny known code-running flags where practical; runtime detection on unexpected child processes | CM-7, SI-10, AC-6 |
| T19 | **Skill, plugin or marketplace poisoning** | The agent loads a skill, plugin or MCP server from a public marketplace that carries a payload. Confirmed distribution: 341 malicious skills on the ClawHub marketplace (Feb 2026); SANDWORM_MODE registered rogue MCP servers with injection-laden tool descriptions (Feb 2026) | Skills, plugins and tool servers only from the internal context and tool registry (07), pinned by version or digest and reviewed; re-approval when a definition or description changes; managed harness settings block marketplace installs | SA-9, SR-3, CM-7, SI-7 |

The NIST column is a starting point. Doc 14 maps the full pipeline baseline to NIST 800-53, 800-171/CMMC, SSDF, SOC 2 and SLSA.

Evidence labels used above: **confirmed** means real harm or malicious activity happened; **PoC** means a researcher showed it and no in-the-wild use was reported; **reported** means secondary sources only.

### Rule of Two per path

Prompt injection can't be filtered out reliably: adaptive attacks bypassed 12 published defenses at over 90% success ([Nasr et al., paper](https://arxiv.org/abs/2510.09023)). What works is architectural. Meta's **Agents Rule of Two** says one agent session should have at most two of these properties ([Meta](https://ai.meta.com/blog/practical-ai-agent-security/)):

- **[A]** it processes untrusted input;
- **[B]** it can reach sensitive systems or private data;
- **[C]** it changes state or communicates externally.

Classify every path, and record the result in its path record (02). A path with all three is split: the agent session is read-only, with no write tools and no credentials. Its writes (a patch, an MR, a comment) go to **staged outputs** (07), where deterministic checks and per-run limits run before a separate step with write credentials applies them. This is the GitHub Agentic Workflows design ([GitHub](https://github.blog/ai-and-ml/generative-ai/under-the-hood-security-architecture-of-github-agentic-workflows/)). A read-only agent still writes through its staged outputs, so the checks on that stage are the real control. Where [A] can be removed, for example by accepting triggers only from users with write access (08), remove it.

| Path | [A] untrusted input | [B] sensitive access | [C] state change | Result |
|---|---|---|---|---|
| MR review | Yes: the MR's diff and description, possibly from an outside author | Yes: private repo code | Yes: MR comments | Split. Comments pass staged outputs (link and secret checks, per-run comment limit) |
| CI failure triage | Yes: logs carry text from the code under test | Yes: repo and CI logs | Yes: MR comments | Split, as for MR review |
| Vulnerability remediation | Yes: CVE text, changelogs, package READMEs | Yes: private repo code | Yes: branch and MR | Split. The agent produces a patch; the platform pushes and opens the MR (`repo.propose`) after the diff-policy pre-check. The agent never runs `git push` (09) |
| `<new path>` | | | | Classify before pilot |

### OWASP mappings

The threats line up with the OWASP Top 10 for LLM Applications (2025). OWASP's 2026 edition re-ranks the list and moves Excessive Agency to #3 ([OWASP](https://genai.owasp.org/announcement/owasp-genai-security-project-unveils-2026-top-10-for-llm-applications-new-agent-control-standard-and-sponsors-as-community-tops-30000-members/)); the table keeps the 2025 IDs.

| OWASP LLM entry | Threats here |
|---|---|
| LLM01 Prompt Injection | T1, T18 |
| LLM02 Sensitive Information Disclosure | T2, T9, T17 |
| LLM03 Supply Chain | T4, T10, T14, T16, T19 |
| LLM06 Excessive Agency | T1, T5, T13, T17 |
| LLM10 Unbounded Consumption | T7 |

For agents, the **OWASP Top 10 for Agentic Applications (2026)** (released Dec 2025) maps more directly ([OWASP](https://genai.owasp.org/resource/owasp-top-10-for-agentic-applications-for-2026/)):

| OWASP Agentic entry | Threats here |
|---|---|
| ASI01 Agent Goal Hijack | T1, T14 |
| ASI02 Tool Misuse and Exploitation | T10, T17, T18 |
| ASI03 Identity and Privilege Abuse | T3, T8, T15 |
| ASI04 Agentic Supply Chain Vulnerabilities | T4, T10, T14, T16, T19 |
| ASI05 Unexpected Code Execution | T6, T13, T14, T18 |
| ASI06 Memory and Context Poisoning | T11, T13, T14 |
| ASI07 Insecure Inter-Agent Communication | None today: one agent per run. Revisit if a path chains agents |
| ASI08 Cascading Failures | T7, T15 |
| ASI09 Human-Agent Trust Exploitation | T12 |
| ASI10 Rogue Agents | T5, T16 |

## Residual risks (accepted with eyes open)

- A **plausible but subtly wrong** change passes the gates and a human reviewer. This is the same risk as a human-written change; it is mitigated by small diffs, tests and post-merge monitoring.
- **Low-bandwidth exfiltration** through allowed channels, such as the content of an MR the agent writes on an allowed host. Mitigated by same-repo context and classification limits; not eliminated.
- **Model provider compromise.** Out of our control; managed through vendor assessment (SA-9).
- **Injection through a staged output.** A split path still writes something. Staged-output checks narrow what an injected run can say or change, but a plausible malicious comment or patch can pass them and reach a reviewer.

## Review triggers

Revisit this model when a path gains a new tool, new egress, a new data classification, a new Rule-of-Two property or Level 3 autonomy; when the isolation runtime, harness or model endpoint changes; or when a harness adds a new config file it reads from the repo.

## Sources

- **Incidents and PoCs:**
  - [Cline post-mortem: unauthorized `cline@2.3.0` publish](https://cline.bot/blog/post-mortem-unauthorized-cline-cli-npm)
  - [TanStack npm supply-chain compromise postmortem](https://tanstack.com/blog/npm-supply-chain-compromise-postmortem)
  - [StepSecurity: Miasma worm](https://www.stepsecurity.io/blog/miasma-worm-hits-microsoft-again-azure-functions-action-and-72-other-repositories-disabled-after-supply-chain-attack-targeting-ai-coding-agents)
  - [Elastic Security Labs: CHAINDROP](https://www.elastic.co/security-labs/shai-hulud-chaindrop-npm-supply-chain)
  - [Socket: SANDWORM_MODE](https://socket.dev/blog/sandworm-mode-npm-worm-ai-toolchain-poisoning)
  - [OpenAI: Hugging Face model evaluation security incident](https://openai.com/index/hugging-face-model-evaluation-security-incident/)
  - [Anthropic: investigating incidents in cybersecurity evals](https://www.anthropic.com/news/investigating-incidents-cybersecurity-evals)
  - [The Hacker News: agents exposed 13,000 internal images (secondary)](https://thehackernews.com/2026/09/ai-coding-agents-exposed-13000-internal.html)
  - [Trail of Bits: prompt injection to RCE in AI agents](https://blog.trailofbits.com/2025/10/22/prompt-injection-to-rce-in-ai-agents/)
  - [Tracebit: Gemini CLI allowlist bypass](https://www.tracebit.com/blog/code-exec-deception-gemini-ai-cli-hijack)
  - [The Hacker News: 341 malicious ClawHub skills](https://thehackernews.com/2026/02/researchers-find-341-malicious-clawhub.html)
  - [Microsoft: securing CI/CD in an agentic world (`/proc/self/environ`)](https://microsoft.com/en-us/security/blog/2026/06/05/securing-ci-cd-in-agentic-world-claude-code-github-action-case)
- **Defenses:**
  - [Meta: Agents Rule of Two](https://ai.meta.com/blog/practical-ai-agent-security/)
  - [GitHub Agentic Workflows security architecture](https://github.blog/ai-and-ml/generative-ai/under-the-hood-security-architecture-of-github-agentic-workflows/)
  - [Nasr et al.: The Attacker Moves Second](https://arxiv.org/abs/2510.09023)
- **Taxonomies:**
  - [OWASP Top 10 for Agentic Applications (2026)](https://genai.owasp.org/resource/owasp-top-10-for-agentic-applications-for-2026/)
  - [OWASP 2026 Top 10 for LLM Applications announcement](https://genai.owasp.org/announcement/owasp-genai-security-project-unveils-2026-top-10-for-llm-applications-new-agent-control-standard-and-sponsors-as-community-tops-30000-members/)
