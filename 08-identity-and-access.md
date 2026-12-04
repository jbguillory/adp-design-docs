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

## Separation of duties

- Agent bots **can't approve or merge**: protected branches allow only humans to merge.
- **Code owners** must approve changes to sensitive files (CI config, policy, CODEOWNERS), and agent bots can't be code owners.
- An agent's MR can't be approved by the person who started the run, where the Git host supports that rule (prevents insider self-approval through the agent).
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
```

**Signing:** bot commits are signed with a key held by the credential broker (or by the Git host's server-side signing), never a key inside the sandbox.

## Revocation

Each of these must be possible within minutes:

- **Disable a path:** the dispatcher's kill switch.
- **Revoke a bot:** block the account or revoke its tokens.
- **Stop all runs:** scale the dispatcher and runners to zero; delete the sandboxes in the agent namespaces.
- **Cut off model access:** a gateway route deny.

Practice these in a game day before production (12).
