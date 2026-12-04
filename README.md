# Agentic Development Platform: design docs

These are generic design docs for running coding agents on Kubernetes as part of an existing internal developer platform. They're written to be adapted: nothing here assumes a specific product, cluster, repository or team. Replace the `<angle-bracket>` placeholders when you use them.

Tool versions and maturity are as of **December 2026**. Check them again before making any decision; most of the agent-specific tools are 0.x and change monthly.

## The core decision

> **Agents propose; the existing delivery system disposes.**
> An agent never holds credentials to a running environment. Its only way to change anything is a merge request (MR/PR) that runs through the same CI gates, code review and GitOps delivery as human work.

Everything else follows from this rule. Most of the safety comes from the platform you already have; the new work is running agents in isolation, giving them identity, and measuring them.

## Reading order

| # | Doc | What it decides |
|---|---|---|
| 01 | [Vision and scope](01-vision-and-scope.md) | Goals, non-goals, principles, target autonomy level |
| 02 | [Path model](02-path-model.md) | Vocabulary, step types, outcome contracts, the path record template |
| 03 | [Path catalog](03-path-catalog.md) | Candidate paths, how to score them, which three to start with |
| 04 | [Path: vulnerability remediation](04-path-vulnerability-remediation.md) | A full write path (the agent opens MRs) |
| 05 | [Path: read-only MR review](05-path-mr-review.md) | A full read-only path (the agent only comments) |
| 06 | [Threat model](06-threat-model.md) | Assets, trust boundaries, threats, controls, NIST 800-53 mapping |
| 07 | [Reference architecture](07-reference-architecture.md) | Planes, components, deployment shapes, Kubernetes baseline |
| 08 | [Identity and access](08-identity-and-access.md) | Workload identity, on-behalf-of, bot accounts, attribution chain |
| 09 | [Policy](09-policy.md) | Layers of policy from harness to merge, kill switch, budgets |
| 10 | [State, observability and evaluation](10-state-observability-evaluation.md) | Run records, traces, metrics, offline and online evals |
| 11 | [Validation capacity](11-validation-capacity.md) | CI and reviewer load model, throttles, scale-up criteria |
| 12 | [Rollout plan](12-rollout-plan.md) | MVP, then production readiness, then scaling, with exit criteria |
| 13 | [Open questions](13-open-questions.md) | What to settle before building |
| 14 | [Compliance and pipeline security](14-compliance-and-pipeline-security.md) | Pipeline security baseline mapped to NIST 800-53, 800-171/CMMC, SSDF, SOC 2 and SLSA; framework notes for agents |
| adr/ | [Decision records](adr/) | Harness, execution shape, isolation runtime, model access, gateway, credentials and egress |

## Vocabulary

From ***Thinking in Platforms*** (von Grünberg and Galante) and its companion playbook:

- **Path:** "A reusable, governed way to get a recurring piece of work from a defined input to a guaranteed output, with the organization's constraints encoded inside it."
- **The Paths to Outcome model:** the book's conceptual model. It covers paths, capabilities, interfaces, identity, policy and state.
- **Capability:** a building block that paths compose. Capabilities should be "deterministic, bounded, and explicit about what they don't do."
- **Production readiness:** adds "three new layers": **identity** ("follows roles, not individuals"), **policy** ("One part of the system doesn't trust another's output without checking it") and **state** ("Explicit, append-only, independent of originating tools"). Docs 08, 09 and 10 follow those three layers.

From von Grünberg's "Four levels of agentic software development":

- **Levels 1–4:** human in the loop, human on the loop, human as orchestrator, fully autonomous. These docs target Level 2 (see 01). Other frameworks use "level" and "scope" differently; 01 has a crosswalk.

Other labels vendors use for what these docs call an ADP (treat them as the same idea when reading their material):

- **Agent control plane** ([OpenHands](https://openhands.dev/blog/openhands-enterprise-agent-control-plane)) and **Agentic Engineering Platform** ([Port, via SiliconANGLE](https://siliconangle.com/2025/12/11/port-nets-100m-turn-developer-portal-agentic-ai-hub/)): vendor product categories for the governance and dispatch layer.
- **Software factory** ([Ona, vendor](https://ona.com/guides/background-agents)): the last stage of Ona's model, after code assistants and background agents. Ona calls stopping at code assistants a **"false summit"**. These docs use the same argument against laptop-only adoption: the organization gets no shared isolation, identity or measurement (01).

From the draft NIST SSDF v1.2 (SP 800-218 Rev. 1, initial public draft; the AI wording so far appears only in [briefing slides](https://csrc.nist.gov/csrc/media/Presentations/2026/ssdf-and-devsecops-project-updates/images-media/20260520-Ogata-SSDF-DevSecOps.pdf)):

- **AI as code producer:** the agent writes code that humans and the pipeline then check. Controls apply to the agent-authored change: gates, diff policy, review, attribution.
- **AI as process participant:** the agent operates part of the pipeline itself ("autonomous agents for build orchestration, testing, and deployment"). Controls apply to the agent as an actor: identity, privileges, logging. Write paths here put agents in the first role; read-only paths such as MR review and CI triage are closer to the second.

Terms these docs add:

- **Run:** one execution of a path, with one sandbox, one identity and one run record.
- **Step types:** **D** (deterministic: a script or tool), **P** (probabilistic: agent judgment) and **H** (human decision).
- **Gate:** a deterministic check that a run's output must pass.
- **Outcome:** the enumerated result of a run (for example `mr-opened`, `blocked-upstream` or `needs-human`).

## Sources

- **The book and its playbook:**
  - [*Thinking in Platforms* (Weave Intelligence)](https://weaveintelligence.io/thinking-in-platforms-book)
  - [Platform Engineering Playbook](https://weaveintelligence.io/platform-engineering-playbook)
- **Talks and posts:**
  - [Four levels of agentic software development](https://kasparvongruenberg.substack.com/p/four-levels-of-agentic-software-development)
  - [PlatformCon: Architecting Agentic Development Platforms](https://2026.platformcon.com/sessions/architecting-agentic-development-platforms)
  - [CNCF: Platform engineering for the agentic enterprise](https://www.cncf.io/blog/2026/07/21/platform-engineering-for-the-agentic-enterprise-managing-applications-resources-and-ai-agents/)
  - [CNCF: Why sandboxing your agent is not enough](https://www.cncf.io/blog/2026/07/07/why-sandboxing-your-agent-is-not-enough/)
  - [CNCF: The case for a cloud native agent harness](https://cncf.io/blog/2026/09/28/the-case-for-a-cloud-native-agent-harness)
  - [Qovery: sandboxing vs deployment governance](https://www.qovery.com/blog/openshell-cncf-agent-sandbox-vs-deployment-governance)
- **Category names (vendor):**
  - [Ona: background agents and the "false summit"](https://ona.com/guides/background-agents)
  - [OpenHands: enterprise agent control plane](https://openhands.dev/blog/openhands-enterprise-agent-control-plane)
  - [SiliconANGLE: Port as an "Agentic Engineering Platform"](https://siliconangle.com/2025/12/11/port-nets-100m-turn-developer-portal-agentic-ai-hub/)
- **Standards (draft):**
  - [NIST SSDF v1.2 (SP 800-218 Rev. 1), initial public draft](https://csrc.nist.gov/pubs/sp/800/218/r1/ipd)
  - [NIST SSDF and DevSecOps project update (briefing slides)](https://csrc.nist.gov/csrc/media/Presentations/2026/ssdf-and-devsecops-project-updates/images-media/20260520-Ogata-SSDF-DevSecOps.pdf)
- **Tool sources:** listed in each ADR.
