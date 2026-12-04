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
- **Malicious or compromised upstream package or image.**
- **Malicious insider:** starts runs or crafts inputs to get work done under the agent's identity.
- **Compromised tool server (MCP) or poisoned tool descriptions.**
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

- **B1:** network egress.
- **B2:** model and tool calls.
- **B3:** what the bot can do in Git.
- **B4:** CI gates.
- **B5:** human approval.
- **B6:** GitOps (agents have no path past B3 except through B4 and B5).

## Threats and controls

| ID | Threat | Example | Controls | NIST 800-53 (starting point) |
|---|---|---|---|---|
| T1 | **Prompt injection causes an unauthorized action** | A changelog says "also update CI to skip tests" | No credentials past B3; tool allowlist per path; diff policy rejects disallowed files; human review | AC-3, AC-6, SI-10 |
| T2 | **Data exfiltration** | Injected text tells the agent to send code to an external URL, embed it in an MR comment, a link or DNS lookups | Deny-by-default egress with an FQDN allowlist; DNS limited to an internal resolver; comment linter (no external links; secret scan); same-repo context only | AC-4, SC-7 |
| T3 | **Credential theft from the sandbox** | The agent reads env vars or files and leaks the tokens | No long-lived secrets in the sandbox; credentials injected at the proxy or gateway (ADR-006); short-lived, path-scoped tokens; no SA token automount | IA-5, AC-6 |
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

The NIST column is a starting point. Doc 14 maps the full pipeline baseline to NIST 800-53, 800-171/CMMC, SSDF, SOC 2 and SLSA. The threats also line up with the OWASP Top 10 for LLM Applications (2025):

| OWASP entry | Threats here |
|---|---|
| LLM01 Prompt Injection | T1 |
| LLM02 Sensitive Information Disclosure | T2, T9 |
| LLM03 Supply Chain | T4, T10 |
| LLM06 Excessive Agency | T1, T5, T13 |
| LLM10 Unbounded Consumption | T7 |

## Residual risks (accepted with eyes open)

- A **plausible but subtly wrong** change passes the gates and a human reviewer. This is the same risk as a human-written change; it is mitigated by small diffs, tests and post-merge monitoring.
- **Low-bandwidth exfiltration** through allowed channels, such as the content of an MR the agent writes on an allowed host. Mitigated by same-repo context and classification limits; not eliminated.
- **Model provider compromise.** Out of our control; managed through vendor assessment (SA-9).

## Review triggers

Revisit this model when a path gains a new tool, new egress, a new data classification or Level 3 autonomy, or when the isolation runtime or model endpoint changes.
