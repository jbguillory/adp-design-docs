# ADR-004: Model access

Status: Proposed · Date: `<date>`

## Context

The model endpoint decides where code goes. It must be authorized for the highest classification of data a path reads (06 T9). Access must use short-lived credentials, not static keys (08 I5).

## Options

### A: Model vendor's API directly
- **Pros:** newest models first; full feature set.
- **Cons:** usually API-key auth; may not be authorized for regulated data.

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
| Authorized for our highest data classification | must | | | |
| Short-lived auth (workload identity) | must | | | |
| Supported by the chosen harness (ADR-001) **with that auth method** | must | | | |
| Model quality for coding and agentic work | high | | | |
| Quotas vs projected load (11) | high | | | |
| Cost | medium | | | |

## Default recommendation

Use **whichever endpoint is authorized for the data**. For regulated code, that is usually **B** in the matching regulated region. Put it behind the gateway (ADR-005), so paths reference a *route*, not a provider. Pin the model version per path version.

## Sources

- [Anthropic: Claude in Amazon Bedrock FedRAMP High](https://www.anthropic.com/news/claude-in-amazon-bedrock-fedramp-high)
- [AWS: Bedrock models FedRAMP High and IL4/5 in GovCloud](https://aws.amazon.com/about-aws/whats-new/2025/05/amazon-bedrock-models-fedramp-high-dod-il-4-5-govcloud)
- [AWS: Additional Bedrock models at IL5](https://aws.amazon.com/about-aws/whats-new/2026/06/addl-bedrock-model-fedramp-il-5-govcloud/)
- [AWS: Claude Code with Bedrock for regulated workloads](https://aws.amazon.com/blogs/machine-learning/supercharge-regulated-workloads-with-claude-code-and-amazon-bedrock/)
