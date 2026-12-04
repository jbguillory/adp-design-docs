# 08: Identity and access

Status: Draft · Owner: `<platform + IAM>`

The book's production-readiness layer for identity says: "Identity follows roles, not individuals." Agents get identities **per path** (the role), never per person and never borrowed from a person.

## Identities in a run

| # | Identity | What it is | Lifetime | Used for |
|---|---|---|---|---|
| I1 | **Run identity** | The sandbox pod's Kubernetes service account (one per path), shown to others as a workload identity (e.g. a SPIFFE ID from the mesh, or a projected SA token) | The run | Authenticating to the gateway and credential broker |
| I2 | **Principal** | The human or system the run acts for: the person who started it, or the path owner team for event-triggered runs | The run | Attribution and authorization ("may this person start this path on this repo?") |
| I3 | **Delegated token** | Issued by the IdP through token exchange (RFC 8693): subject = principal (I2), actor = run identity (I1), recorded in the `act` claim | Minutes | Calls to internal tools that need to know who the work is for |
| I4 | **Git bot account** | One per path, with a fixed role | Long-lived account; short-lived tokens per run | Push branches, open MRs, comment |
| I5 | **Model access** | Cloud IAM role through workload identity federation (I1 → cloud role), or a gateway-held credential | Minutes | Calling the model endpoint |
| I6 | **Tool access** | Per-tool scoped tokens issued by the gateway after it checks the path's tool allowlist | Per call or per run | MCP and tool calls |

**No identity in this table is a long-lived secret inside the sandbox.** Tokens are minted per run and, ideally, injected at the gateway or proxy instead of handed to the agent (ADR-006).

- **Sponsor.** Every agent identity (each path's I1 and I4) has a named human **sponsor**, recorded in the path definition. The sponsor answers access reviews for it. If the sponsor leaves, sponsorship passes to `<their manager or the path owner team>`; an identity with no sponsor is disabled. Microsoft requires the same for every agent identity blueprint ([Microsoft Learn](https://learn.microsoft.com/en-us/entra/id-governance/agent-id-governance-overview)).
- **Standards to track.** The IETF WIMSE draft `draft-ietf-wimse-aims-00` (Sep 2026; an Informational draft, not a standard) says an agent must have exactly one WIMSE identifier, which may be a SPIFFE ID ([IETF draft](https://datatracker.ietf.org/doc/html/draft-ietf-wimse-aims-00)). That matches I1 in Shape B. Track it; don't depend on it.
- **Shape A on GitLab.** Turn on fine-grained job token permissions (GA in GitLab 18.3, Aug 2025). Once enabled, a job token has no API access until permissions are granted explicitly, so the agent job's token can be held to the matrix below ([GitLab docs](https://docs.gitlab.com/ci/jobs/fine_grained_permissions/)).

## Access matrix (default per path)

| Permission | MR review | CI triage | Vuln remediation |
|---|---|---|---|
| Read repo | ✓ (target repo) | ✓ (target repo) | ✓ (target repo) |
| Push to non-protected branches | ✗ | ✗ | ✓ (`agent/<path>/*` only) |
| Open / update MR | ✗ | ✗ | ✓ |
| Comment on MR | ✓ | ✓ | ✓ (its own MRs) |
| Approve / merge | ✗ | ✗ | ✗ |
| Read CI logs | ✓ (that MR) | ✓ | ✓ (its own MRs) |
| Retry or cancel CI | ✗ | ✗ | ✗ |
| Read registry / SBOMs | ✗ | ✗ | ✓ (approved registries) |
| Cluster API access | ✗ | ✗ | ✗ |
| Cloud API (except model) | ✗ | ✗ | ✗ |
| Create repos, gists, snippets or other public resources | ✗ | ✗ | ✗ |
| Publish packages, releases or tags | ✗ | ✗ | ✗ |

Comments and MRs reach the Git host through staged outputs (07), not directly from the agent (06, Rule of Two).

## Who can trigger a run

A run whose path holds write tools or any secret can't be triggered by a user without write access to the repo (an issue author, a commenter, a fork MR author). Content from those users can still be read as data. Where a path must react to them, the run gets the read-only profile: no secrets, no write tools, writes only through staged outputs with per-run limits. Clinejection started this way: any GitHub user could trigger an AI triage workflow that had a shell (confirmed, Feb 2026) ([Cline](https://cline.bot/blog/post-mortem-unauthorized-cline-cli-npm)). GitHub's Copilot cloud agent accepts triggers only from users with write access, and never shows the agent comments from anyone else ([GitHub docs](https://docs.github.com/en/copilot/concepts/security-governance-and-network-settings/risks-and-mitigations)).

## Separation of duties

- Agent bots **can't approve or merge**: protected branches allow only humans to merge.
- **Code owners** must approve changes to sensitive files (CI config, policy, CODEOWNERS), and agent bots can't be code owners.
- An agent's MR can't be approved by the person who started the run, where the Git host supports that rule (prevents insider self-approval through the agent).
- Agent MRs need **one more approval** than the branch's normal rule (N+1), wherever the Git host supports it. GitHub builds both rules into its agent: the requester can't approve, and a PR not attributed to a person needs an additional approval ([GitHub docs](https://docs.github.com/en/copilot/concepts/agents/cloud-agent/risks-and-mitigations)).
- **Decide who opens the MR** and record it in an ADR:
  - **Bot or app identity (I4)**, with the requester blocked from approving. This is the default here. It keeps agent work visibly separate and works for event-triggered runs with no human requester. GitHub does this.
  - **The requester's own token**, so the host's "authors can't approve their own MRs" rule blocks self-approval. Ramp does this ([Ramp](https://builders.ramp.com/post/why-we-built-our-background-agent)). It reuses an existing rule, but puts a user credential on the agent's path and makes agent work harder to tell apart.
- MRs from agent bots are marked (label, author) so reviewers and the diff-policy job can tell them apart.

## Attribution chain

Every change must trace back like this:

```
trigger event ─▶ run_id ─▶ principal (I2) + run identity (I1)
   ─▶ model calls (model, version, tokens)  ─▶ tool calls (tool, args hash, result status)
   ─▶ commits (bot I4, signed, trailers)    ─▶ MR ─▶ approving human ─▶ merge SHA ─▶ deployment
```

Commit trailers:

```
Agent-Run-Id: <uuid>
Agent-Path: vuln-remediation@0.1
Agent-Principal: <user or team>
Assisted-by: <agent>:<model-id>
```

The last line is the disclosure trailer. Projects disagree on its name: `Assisted-by:` (Linux kernel, Fedora), `Generated-by:` (ASF draft), `Co-authored-by:` (GitHub), and `AI-used-for:` (a QEMU proposal). Pick one and use it everywhere. The `<agent>:<model-id>` form follows the kernel's v7.0 docs; later kernel docs word it differently, so check the version you follow ([kernel.org v7.0](https://kernel.org/doc/html/v7.0/process/coding-assistants.html); [ASF draft](https://apache.org/legal/generative-tooling-agents.html)). Agent commits never carry `Signed-off-by`: certifying the DCO is a human act.

**Author metadata proves nothing.** TanStack (May 2026) and CHAINDROP (Aug 2026) committed malicious changes as author `claude` ([TanStack](https://tanstack.com/blog/npm-supply-chain-compromise-postmortem); [Elastic](https://www.elastic.co/security-labs/shai-hulud-chaindrop-npm-supply-chain)). Only a valid bot signature or a verified app identity attributes a commit to the platform, so the diff-policy job checks signatures, not author names.

**Signing:** bot commits are signed with a key held by the credential broker (or by the Git host's server-side signing), never a key inside the sandbox.

## Revocation

Each of these must be possible within minutes:

- **Disable a path:** the dispatcher's kill switch.
- **Revoke a bot:** block the account or revoke its tokens.
- **Stop all runs:** scale the dispatcher and runners to zero; delete the sandboxes in the agent namespaces.
- **Cut off model access:** a gateway route deny.
- **Orphaned identity:** an identity whose sponsor is gone and not reassigned is disabled.

Practice these in a game day before production (12).
