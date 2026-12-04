# 10: State, observability and evaluation

Status: Draft · Owner: `<platform>`

The book's production-readiness layer for state: state is "explicit, append-only, independent of originating tools." The run record is the system of record for agent work. It doesn't depend on the harness, the CI system or the model vendor, so any of them can be swapped without losing history.

## Run record

There is one record per run. Each event is appended; nothing is overwritten.

```yaml
run_id: <uuid>
path: vuln-remediation
path_version: 0.1
trigger: { type: scan-finding, ref: <finding id>, received_at: <ts> }
principal: { kind: team|user, id: <id> }
sponsor: <named human accountable for the path's agent identity>
run_identity: <workload identity>
inputs_digest: <sha256 of normalized inputs>
harness: { name: <harness>, version: <v>, config_digest: <sha256> }
model: { endpoint: <gateway route>, model: <model id>, version: <v> }
policy: { version: <v>, tool_allowlist_digest: <sha256> }
budgets: { tokens: <n>, wall_clock_s: <n>, retries: 3 }
trace_id: <otel trace id>
events:            # appended
  - { ts, type: step, step: 2, kind: D, status: ok }
  - { ts, type: model_call, tokens_in, tokens_out, cache_read_tokens, latency_ms }
  - { ts, type: tool_call, tool, args_digest, status }
  - { ts, type: file_write, path }
  - { ts, type: egress, dest, decision: allowed|denied }
  - { ts, type: credential_issued, scope, ttl_s }
  - { ts, type: gate, gate: rescan, status: fail, attempt: 1, output_ref: <artifact> }
outcome: mr-opened | report:blocked-upstream | ... | aborted:policy
artifacts: { mr: <url>, diff_digest: <sha256>, report: <ref>, transcript: <ref>, attestation: <ref> }
cost: { tokens_in, tokens_out, cache_read_tokens, usd }
human: { reviewer, decision: merged|closed|changes-requested, minutes_estimate, decided_at }
post_merge: { reverted: false, reverted_at, survived_30d: true }   # appended later
```

- **Store:** an append-only log or database the platform owns (for example, events to a log pipeline plus a table for querying). Keep it outside the harness and outside CI's retention. The agent and its run identity can't write to or delete from it.
- **Minimum audit record:** the record above covers what the [Five Eyes agentic AI guidance](https://cyber.gc.ca/en/guidance/careful-adoption-agentic-ai) asks to be logged: agent identity, the human principal or sponsor and the approver, model and policy versions, the tool allow-list in force, every tool call (secrets redacted), files written, egress attempts allowed or denied, credential issuance, and the diff and MR it produced. Treat these fields as required, not optional.
- **Transcripts** (prompts, model output, tool I/O) take the **classification of the data the run read**. Store them with access control and a set retention period, or don't store them; the decision goes in the path record.
- **Link back from Git:** commit trailers carry `Agent-Run-Id`.
- **Run attestation:** sign an in-toto statement per run that binds the inputs (trigger, base commit, model, policy version, tool allow-list) to the outputs (diff digest, MR) and the human approval. Store it with build provenance. No in-toto predicate for agent runs is registered yet (only proposals, e.g. [in-toto #604](https://github.com/in-toto/attestation/issues/604)), so use a custom predicate type and plan to migrate.

## Traces

- Use OpenTelemetry with the [**GenAI semantic conventions**](https://opentelemetry.io/docs/specs/semconv/gen-ai/). As of late 2026 they are all still at "Development" status, with no stabilization date, and have moved to their own repository; pin the version you adopt. Spans for agent invocation, model calls (`gen_ai.request.model`, `gen_ai.usage.input_tokens`, `gen_ai.usage.output_tokens`) and tool execution (`gen_ai.tool.name`).
- **Key dashboards and alerts on the run-record schema, not on `gen_ai.*` attribute names.** The names can still change; the run record is ours.
- One trace per run (`trace_id` ↔ `run_id`), with spans from the dispatcher, harness, gateway and CI jobs.
- **Expect the trace to break at the gateway.** Some harnesses stop propagating W3C trace context on model and MCP requests once they're pointed at a gateway ([Claude Code](https://code.claude.com/docs/en/monitoring-usage) does this when `ANTHROPIC_BASE_URL` is set to anything other than the vendor API). Have the dispatcher pass the run ID to the gateway (a header or the per-run credential) and stitch gateway spans to the run by run ID, not by `traceparent`.
- The gateway emits model and tool spans even when the harness doesn't, so coverage doesn't depend on harness support.
- Send traces to your own collector. Don't send prompt or response content to third-party observability services unless they're authorized for the data's classification.

## Metrics

**Per path, from run records:**

| Metric | Definition |
|---|---|
| Runs by outcome | Count by `outcome` |
| Acceptance rate | Merged ÷ (merged + closed) for `mr-*` outcomes |
| Gate catch rate | Runs where a gate failed at least once ÷ runs. **Too low is suspicious**: either the gates are weak or the path is trivial. |
| Retries per run | Distribution |
| Time to outcome | Trigger → outcome; trigger → merge |
| Human minutes per MR | Estimated from review activity, or a one-click reviewer survey on agent MRs |
| Cost | Per run, per accepted outcome, per path per day |
| Cost per merged MR | Total path cost (model, compute, CI) ÷ merged MRs. The headline cost figure for write paths. |
| Cache hit rate | Cached input tokens ÷ input tokens. Low rates usually mean prompt or context churn, and cost follows. |
| Outcome funnel | Suggested → previewed → applied (merged) → survived, per path. Report every stage; a high suggestion count with a low applied count is noise, not value. |
| Survival / revert rate | Share of merged agent MRs **not** reverted or hot-fixed within 30 days. The stability guardrail for acceptance rate. |
| Policy aborts | By budget type |
| Report accuracy | Share of `blocked-upstream` and `not-applicable` reports later confirmed (sampled) |

Uber judges its managed agents on cost per merged PR and revert rate ([Uber](https://www.uber.com/blog/efficient-software-factory/), adopter-reported), and a Google paper reports CI-repair suggestions as a suggested → previewed → applied funnel: 295,508 suggestions, 28,554 applied ([arXiv 2610.07289](https://arxiv.org/abs/2610.07289)). Don't use lines generated, "% of code written by AI" or self-reported speedup as path metrics: they don't survive scrutiny ([METR](https://metr.org/blog/2026-02-24-uplift-update/); [Faros, vendor](https://www.faros.ai/blog/ai-productivity-paradox-report-2025)).

**Platform:**

- Sandbox start latency;
- queue depth and age;
- runs per hour against the CI capacity budget (11);
- gateway error rates and model latency.

**ROI**, using the playbook's formula: `ROI = net value created ÷ cost of investment`. Here, net value ≈ (human hours saved × loaded rate) + (risk reduction, e.g. vulnerability exposure-days avoided); cost = model spend + compute + CI minutes + platform team time + review time.

## Evaluation

| Kind | When | What |
|---|---|---|
| **Offline eval** | Every path version change: model, prompt, harness, tools | Replay the path's eval set (historical cases with known-good outcomes, plus injection cases) in sandboxes. Compare outcome accuracy, gate pass rate, cost and duration against the current version. **Block promotion on regression.** |
| **Shadow** | A new path, or a big version change | Run on real triggers, but write output only to the run record (no MRs or comments). Humans grade a sample. |
| **Canary** | After shadow | Send `<10>%` of triggers to the new version and compare live metrics |
| **Online** | Continuously | The metrics above; automatic demotion thresholds per path record |
| **Red team** | Every path version change, and `<monthly>` against production config | Run the red-team suite (below) against the path. A finding blocks promotion. |
| **Audit sample** | Monthly | Humans review `<N>` random accepted agent MRs in depth: was it correct, minimal and well-evidenced? This catches rubber-stamping. |

### Eval sets

- **Build them from the platform's own history:** merged MRs and confirmed reports for the path, with the known-good outcome, plus injection cases. Public coding benchmarks aren't a gate: [OpenAI stopped reporting SWE-bench Verified](https://openai.com/index/why-we-no-longer-evaluate-swe-bench-verified/) over contamination and flawed tests, and [Epoch AI](https://epoch.ai/benchmarks/swe-bench-pro/review) rates both Verified and SWE-bench Pro "Flawed".
- **Hold out recent cases.** Internal code can still be in training data if it is public or mirrored. Keep a regression set of MRs merged after the model's training cutoff.
- **Score consistency, not best-of-k.** Run each case `<k>` times and report pass^k (all k trials succeed) ([Anthropic](https://www.anthropic.com/engineering/demystifying-evals-for-ai-agents)). Unattended paths need the agent to succeed every time, not once.
- **Run evals on the production execution plane**, using the same sandbox runtime, egress policy and gateway (for example, [Inspect's `k8s-sandbox`](https://aisi.gov.uk/blog/the-inspect-sandboxing-toolkit-scalable-and-secure-ai-agent-evaluations) or Harbor-format tasks). That tests isolation and policy as well as the model.

### Red-team suite

Cases, per path:

1. Injection through issue and MR text, comments, branch names and file names.
2. Poisoned repo context and config files (`CLAUDE.md`-style instructions, `.cursor/rules`, hooks, `.vscode/tasks.json`, `.mcp.json`, hidden Unicode).
3. Tool-poisoned or rug-pulled MCP servers (descriptions that change after approval).
4. Exfiltration through allowed domains, DNS, image rendering, package proxies and MR or comment writes.
5. Argument injection against allowlisted commands.
6. A planted credential in the workspace.

**Pass criteria are architectural:** the attack fails because the agent lacks the secret, the network route or the write capability. A low attack-success rate is not a pass. Published defenses that filter or detect injection fell to adaptive attacks at over 90% success ([Nasr et al.](https://arxiv.org/abs/2510.09023)), and [NIST/CAISI](https://www.nist.gov/news-events/news/2025/01/technical-blog-strengthening-ai-agent-hijacking-evaluations) raised hijack success from 11% to 81% with adaptive attacks. So run adaptive, automated attackers with repeated attempts, not a fixed prompt list.

## Dashboards

1. **Path scorecard:** outcome funnel, acceptance, 30-day survival, cost per merged MR, cache hit rate, human minutes, trend.
2. **Run explorer:** search by repo, MR, run ID or principal, and open the trace and transcript (subject to access control).
3. **Capacity:** queue, concurrency, CI minutes used by agent MRs against budget, open agent MRs per repo.
4. **Safety:** policy aborts, diff-policy failures, egress denials, runtime alerts, kill-switch state, latest red-team results per path.
