# ADR-004: Model access

Status: Proposed · Date: `<date>`

## Context

The model endpoint decides where code goes. It must be authorized for the highest classification of data a path reads (06 T9). Access must use short-lived credentials, not static keys (08 I5).

The execution shape (ADR-002) also decides where code goes. In the vendor control plane + self-hosted runner shape (ADR-002 option D, Shape C in 07), repo checkouts stay on your runners but conversation content (prompts, code excerpts, tool output) goes to the vendor. Those runs must meet this ADR's classification test too.

## Options

### A: Model vendor's API directly
- **Pros:** newest models first; full feature set.
- **Cons:**
  - usually API-key auth; may not be authorized for regulated data.
  - It is the endpoint Shape C runs use by default, so choosing a vendor-hosted control plane usually means choosing A.

### B: The vendor's models through your cloud provider (e.g. Amazon Bedrock, Google Vertex AI, Azure)
- **Pros:**
  - Uses the cloud's IAM, so workload identity federation removes static keys.
  - Data stays within the cloud account boundary.
  - Regulated regions are available. For example, AWS GovCloud offers some Claude models on Bedrock at FedRAMP High and DoD IL4/5; check the exact models covered.
- **Cons:**
  - The model list and features may lag the vendor's API.
  - Per-region quotas.

### C: Self-hosted open-weight models
- **Pros:** full data control.
- **Cons:** GPU cost and operations; quality gap for agentic coding is usually significant.

## Criteria

| Criterion | Weight | A | B | C |
|---|---|---|---|---|
| Authorized for our highest data classification, including transcripts sent to a vendor control plane | must | | | |
| Short-lived auth (workload identity) | must | | | |
| Supported by the chosen harness (ADR-001) **with that auth method** | must | | | |
| Model quality for coding and agentic work | high | | | |
| Quotas vs projected load (11) | high | | | |
| Cost | medium | | | |

## Default recommendation

Use **whichever endpoint is authorized for the data** (unchanged). For regulated code, that is usually **B** in the matching regulated region. Put it behind the gateway (ADR-005), so paths reference a *route*, not a provider. Pin the model version per path version. Treat a vendor-hosted control plane (Shape C) as model access option A for classification purposes.

## Consequences

- **Model updates vs change control.** Some government AI strategies and contracts now require vendors to deliver the latest model versions within 30 days of public release (reported for a 2026 defense AI strategy). That pushes model changes faster than path change control may allow. Treat a model change as a path version change, gated by the offline eval suite (10), and keep the previous model routable until the new one passes.
- Pinning models per path version means the gateway must route several model versions at once.

## Revisit when

- The authorized endpoint adds or retires models used by a path.
- A contract or policy sets a deadline for adopting new model versions.
- You consider Shape C (ADR-002 option D) for any path.

## Sources

- [Anthropic: Claude in Amazon Bedrock FedRAMP High](https://www.anthropic.com/news/claude-in-amazon-bedrock-fedramp-high)
- [AWS: Bedrock models FedRAMP High and IL4/5 in GovCloud](https://aws.amazon.com/about-aws/whats-new/2025/05/amazon-bedrock-models-fedramp-high-dod-il-4-5-govcloud)
- [AWS: Additional Bedrock models at IL5](https://aws.amazon.com/about-aws/whats-new/2026/06/addl-bedrock-model-fedramp-il-5-govcloud/)
- [AWS: Claude Code with Bedrock for regulated workloads](https://aws.amazon.com/blogs/machine-learning/supercharge-regulated-workloads-with-claude-code-and-amazon-bedrock/)
- [Claude Code: self-hosted environments](https://code.claude.com/docs/en/self-hosted-environments)
- [Inside Government Contracts: Pentagon AI strategy](https://www.insidegovernmentcontracts.com/2026/02/pentagon-releases-artificial-intelligence-strategy/)
