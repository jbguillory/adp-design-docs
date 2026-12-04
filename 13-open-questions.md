# 13: Open questions

Settle these before building. Each one links to the doc or ADR it affects.

## Model access (ADR-004)

- [ ] Which model endpoints are authorized for the highest data classification the paths will read? Which exact model versions does that authorization cover?
- [ ] Can the endpoint be reached with workload identity federation, with no static keys? Some harnesses only support API-key or bearer-token auth for some providers. Check each candidate harness against the endpoint's auth method.
- [ ] Provider data handling: retention, logging, training use, region.
- [ ] Rate limits and quotas per account, against projected volume (11).

## Isolation (ADR-003)

- [ ] Does the cluster's managed Kubernetes offering support gVisor or Kata natively? Kata needs bare-metal nodes or nested virtualization.
- [ ] Do the paths' builds and tests work under the chosen runtime? Container image builds are the usual problem.
- [ ] Performance overhead for the path workloads (compile and test times).
- [ ] For Shape B: agent-sandbox (its API is still `v1beta1`) or Agent Substrate? Which one's stability and upgrade path fit the cluster's release cadence?

## Credentials and egress (ADR-006)

- [ ] Can the Git host issue short-lived, narrowly scoped tokens per run? Can it sign bot commits on the server side?
- [ ] Does the IdP support token exchange (RFC 8693) with actor claims?
- [ ] If you're spiking proxy-side credential injection (e.g. OpenShell): is it compatible with the cluster's Kubernetes version, CNI and service mesh egress? Check its proxy limits, such as TLS to the proxy and custom CA bundles.
- [ ] Does the CNI support FQDN-based egress policy, or is a mesh egress gateway or proxy needed?

## Gateway and tools (ADR-005)

- [ ] Does the chosen gateway support the [MCP 2026-07-28 revision](https://blog.modelcontextprotocol.io/posts/2026-07-28/) (stateless requests, `Mcp-Method`/`Mcp-Name` headers, no token passthrough)? During the transition, does it need to serve both protocol versions, and for how long?

## Platform

- [ ] Is Shape C (vendor-hosted control plane, self-hosted runner pool) acceptable, given that transcripts and conversation content still leave the network (ADR-002, ADR-004)? For which data classifications?
- [ ] Which cluster(s) host agent runs? Recommendation: a management or tooling cluster, never clusters that run tenant or production workloads.
- [ ] Which CI system will run Shape A? Can it dedicate an isolated runner pool with its own runtime class and egress policy?
- [ ] Where do run records and transcripts live? What is their retention, given their classification?
- [ ] Who is on call for the agent platform?

## Governance

- [ ] Who approves new paths, and who approves path promotion or demotion?
- [ ] Does policy allow Level 3 at all for any environment? Under which compliance regimes?
- [ ] Which repos may opt in, by data classification?
- [ ] Is a dedicated security review needed for each new tool or MCP server?
- [ ] How are AI-generated changes labeled or disclosed to customers or auditors, if required?
- [ ] Which identity opens agent MRs: a per-path app or bot identity, or the requesting user's token (08)? Either way, the requester's approval must not count.
- [ ] Which commit trailer vocabulary is canonical (`Assisted-by:`, `Generated-by:`, `Co-authored-by:` or `AI-used-for:`), and how is it enforced (08)?

## Compliance (14)

- [ ] Which frameworks apply to which environments: 800-53/FedRAMP, 800-171/CMMC level, SSDF attestation, SOC 2 (Type I or II), a target SLSA level?
- [ ] Do any repos hold CUI? If so, separate runner pools and agent configuration for them, or put the whole platform in scope?
- [ ] Is the model endpoint acceptable as an external connection for each framework (FedRAMP level; DFARS 7012 FedRAMP-Moderate equivalency; SOC 2 vendor review)?
- [ ] Evidence retention period, set by the strictest framework (CMMC Level 2: six years for assessment artifacts).
- [ ] Which edition of the Five Eyes agentic AI guidance does the interim agent overlay baseline, and what triggers a re-map (SSDF v1.2 final, NIST agent overlays)?

## People

- [ ] Which pilot team? The playbook lists five criteria for picking the first team, including moderate maturity. Pick a team with real recurring toil and the patience to give feedback.
- [ ] Reviewer capacity of the pilot team (11).
- [ ] How will you measure baseline time for the manual version of each path, so savings can be shown?
