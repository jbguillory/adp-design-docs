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
run_identity: <workload identity>
inputs_digest: <sha256 of normalized inputs>
harness: { name: <harness>, version: <v>, config_digest: <sha256> }
model: { endpoint: <gateway route>, model: <model id>, version: <v> }
budgets: { tokens: <n>, wall_clock_s: <n>, retries: 3 }
events:            # appended
  - { ts, type: step, step: 2, kind: D, status: ok }
  - { ts, type: model_call, tokens_in, tokens_out, latency_ms }
  - { ts, type: tool_call, tool, args_digest, status }
  - { ts, type: gate, gate: rescan, status: fail, attempt: 1, output_ref: <artifact> }
outcome: mr-opened | report:blocked-upstream | ... | aborted:policy
artifacts: { mr: <url>, report: <ref>, transcript: <ref> }
cost: { tokens_in, tokens_out, usd }
human: { reviewer, decision: merged|closed|changes-requested, minutes_estimate, decided_at }
```

- **Store:** an append-only log or database the platform owns (for example, events to a log pipeline plus a table for querying). Keep it outside the harness and outside CI's retention.
- **Transcripts** (prompts, model output, tool I/O) take the **classification of the data the run read**. Store them with access control and a set retention period, or don't store them; the decision goes in the path record.
- **Link back from Git:** commit trailers carry `Agent-Run-Id`.

## Traces

- Use OpenTelemetry with the **GenAI semantic conventions** (some are still in development; pin the version you adopt). Spans for agent invocation, model calls (`gen_ai.request.model`, `gen_ai.usage.input_tokens`, `gen_ai.usage.output_tokens`) and tool execution (`gen_ai.tool.name`).
- One trace per run (`trace_id` ↔ `run_id`), with spans from the dispatcher, harness, gateway and CI jobs.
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
| Policy aborts | By budget type |
| Report accuracy | Share of `blocked-upstream` and `not-applicable` reports later confirmed (sampled) |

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
| **Audit sample** | Monthly | Humans review `<N>` random accepted agent MRs in depth: was it correct, minimal and well-evidenced? This catches rubber-stamping. |

## Dashboards

1. **Path scorecard:** outcomes, acceptance, cost per accepted outcome, human minutes, trend.
2. **Run explorer:** search by repo, MR, run ID or principal, and open the trace and transcript (subject to access control).
3. **Capacity:** queue, concurrency, CI minutes used by agent MRs against budget, open agent MRs per repo.
4. **Safety:** policy aborts, diff-policy failures, egress denials, runtime alerts, kill-switch state.
