# 14: Compliance frameworks and pipeline security baseline

Status: Draft · Owner: `<security + compliance>`

This doc sets a **security baseline for build pipelines** (for human and agent changes alike) and maps each control to the frameworks an assessor is likely to use:

- **NIST SP 800-53 Rev. 5** (and FedRAMP, which is built on it);
- **NIST SP 800-171 Rev. 2 / CMMC 2.0**;
- **NIST SP 800-218 (SSDF)**;
- **SOC 2**;
- **SLSA**, an industry supply-chain framework that fills in the build-integrity detail the others leave out.

> **Caveat:** these mappings are a starting point for a conversation with your assessor, not an assessment. Each framework is interpreted by the people auditing against it, and SOC 2 criteria in particular are met by controls *your organization* defines.

## The frameworks at a glance

| Framework | What it is | Who asks for it | Evidence style |
|---|---|---|---|
| **NIST SP 800-53 Rev. 5** | Catalog of security and privacy controls for federal systems | Federal agencies; FedRAMP (cloud services sold to the federal government) | System Security Plan (SSP) + assessment of each control |
| **NIST SP 800-171 Rev. 2** | 110 requirements to protect Controlled Unclassified Information (CUI) in non-federal systems | DoD contractors (DFARS 252.204-7012) and others handling CUI | SSP + self- or third-party assessment |
| **CMMC 2.0** | DoD certification program. Level 1 = 15 basic FAR safeguarding requirements; **Level 2 = the 110 requirements of 800-171 Rev. 2**; Level 3 = Level 2 plus selected 800-172 requirements | DoD contracts (32 CFR Part 170; phased into contracts through the DFARS rule) | Level 2: self-assessment or third-party assessment (C3PAO) depending on the contract; scores and affirmation in SPRS |
| **NIST SP 800-218 (SSDF) v1.1** | Secure Software Development Framework: practices grouped as PO (Prepare the Organization), PS (Protect the Software), PW (Produce Well-Secured Software), RV (Respond to Vulnerabilities) | Software producers selling to US federal agencies (OMB M-22-18 and M-23-16, through the CISA Secure Software Development Attestation Form) | Self-attestation, with artifacts on request |
| **SOC 2** | AICPA attestation against the Trust Services Criteria (Security is required; Availability, Confidentiality, Processing Integrity and Privacy are optional) | Commercial customers | CPA report. Type I = control design at a point in time; **Type II = operating effectiveness over a period** (typically 3–12 months), so you need continuous evidence. |
| **SLSA v1.x** (OpenSSF) | Supply-chain Levels for Software Artifacts. The Build track: L1 provenance exists; L2 hosted build platform with signed provenance; L3 hardened builds (runs isolated from one another; signing material not reachable by build steps) | Increasingly asked for by customers; not a regulation | Provenance attestations that can be verified |

Frameworks specific to AI to read alongside these, mainly for the agent parts:

- **NIST AI RMF 1.0** (AI 100-1) and its **Generative AI Profile** (NIST AI 600-1).
- **OWASP Top 10 for LLM Applications (2025)**. The most relevant entries: LLM01 Prompt Injection, LLM02 Sensitive Information Disclosure, LLM03 Supply Chain, LLM05 Improper Output Handling, LLM06 Excessive Agency, LLM10 Unbounded Consumption.
- NIST SP 800-218A (an SSDF profile for generative AI) is aimed at teams *building models*, not teams *using* them to write code. It applies only if you train or fine-tune.

Version notes:

- **CMMC Level 2 is assessed against 800-171 Rev. 2**, even though Rev. 3 was published in May 2024. In CMMC, requirements are written as practice IDs (for example, `AC.L2-3.1.20`); the tables below use the bare 800-171 numbers.
- **FedRAMP** baselines are built on 800-53 Rev. 5.

## Scoping and inheritance

Decide **what's in scope** before mapping controls. Most of the cost of compliance comes from scope.

- **Shared responsibility:** with a hosted Git or CI service, some controls are **inherited** from the provider (physical security, the provider's own infrastructure), some are **shared** (access configuration, logging), and the rest are **yours** (branch protection, gates, bot permissions). Get the provider's customer responsibility matrix (FedRAMP) or its SOC 2 report and complementary user entity controls (CUECs), and map each to the tables below.
- **CMMC Level 2 asset categories** (32 CFR 170.19, Table 3). Where the pipeline and agent platform land decides how much is assessed:

  | Category | Definition (abridged from the rule) | Pipeline / agent example |
  |---|---|---|
  | CUI Assets | "Assets that process, store, or transmit CUI" (all Level 2 requirements apply) | Runners, sandboxes and model endpoints that read **CUI repos**. Source code for defense systems is often Controlled Technical Information, a CUI category. |
  | Security Protection Assets | "Assets that provide security functions or capabilities to the OSA's CMMC Assessment Scope" (only relevant requirements apply) | Scanners, policy engines, the identity provider, log pipeline, gateway: if they don't touch CUI themselves |
  | Contractor Risk Managed Assets | Can, but are not intended to, handle CUI because of policy and practices | Rarely a good fit for pipelines; avoid relying on it |
  | Out-of-Scope Assets | Can't handle CUI and don't protect CUI assets | Runners and agents dedicated to non-CUI repos, if they're actually separated (network, identity, data) |

  **Design choice:** keep CUI repos on a separate runner pool and a separate agent path configuration. Then the non-CUI agent platform can stay out of scope or count as a Security Protection Asset, instead of putting the whole platform into CUI scope.

## Pipeline security baseline

Each control applies to every pipeline. Rows marked **(agent)** apply only to agent paths. The mappings are representative, not exhaustive.

### Source and change control

| # | Control | 800-53 | 800-171 / CMMC L2 | SSDF | SOC 2 | SLSA |
|---|---|---|---|---|---|---|
| P1 | Protected default branches; no direct pushes; merges only through MR | CM-3, CM-5 | 3.4.3, 3.4.5 | PS.1.1 | CC8.1 | — |
| P2 | Required approval by someone other than the author; code owners for sensitive paths | AC-5, CM-3 | 3.1.4, 3.4.3 | PW.7.2 | CC8.1 | — |
| P3 | Signed commits; verified on merge | SI-7, AU-10 | 3.3.2 | PS.1.1 | CC8.1 | — |
| P4 | Security impact noted on the MR (template: risk, rollback) | CM-4 | 3.4.4 | PW.1.1 | CC8.1 | — |
| P5 | Pipeline and gate config lives in protected locations with code owners; changes to it are reviewed like code | CM-5, SA-10 | 3.4.5 | PO.3.2, PS.1.1 | CC8.1 | — |
| P6 **(agent)** | Diff-policy gate: agent bots can't change gates, CI config, suppression files or tests (09) | CM-5, AC-6 | 3.4.5, 3.1.5 | PO.3.2 | CC8.1 | — |

### Build integrity and provenance

| # | Control | 800-53 | 800-171 / CMMC L2 | SSDF | SOC 2 | SLSA |
|---|---|---|---|---|---|---|
| B1 | Builds run on a hosted, ephemeral build platform, never on developer machines | SA-10, CM-2 | 3.4.1, 3.4.2 | PO.5.1 | CC8.1 | Build L2 |
| B2 | Build runs isolated from each other; no shared mutable state between jobs | SC-4, SC-39 | 3.13.4 | PO.5.1 | CC6.1 | Build L3 |
| B3 | Signing keys and provenance keys not reachable by build steps (keyless, or held by the platform or KMS) | SC-12, SI-7 | 3.13.10 | PS.2.1 | CC6.1 | Build L3 |
| B4 | Provenance attestation generated and signed for every artifact | SR-4, SI-7 | 3.4.1 | PS.3.2 | CC8.1 | Build L1–L2 |
| B5 | SBOM generated for every artifact and stored with it | SR-4, CM-8 | 3.4.1 | PS.3.2 | CC7.1 | — |
| B6 | Artifacts signed; signatures verified at admission or deploy (only authorized software runs) | CM-14, SI-7 | 3.4.8 | PS.2.1 | CC6.8 | — |
| B7 | Releases archived and immutable (tags, digests) | CM-2, SI-7 | 3.4.1 | PS.3.1 | CC8.1 | — |

### Dependencies and supply chain

| # | Control | 800-53 | 800-171 / CMMC L2 | SSDF | SOC 2 | SLSA |
|---|---|---|---|---|---|---|
| D1 | Dependencies and base images come only from approved registries and proxies | SR-3, SR-11, CM-7 | 3.4.8, 3.4.9 | PW.4.1, PW.4.4 | CC9.2, CC6.8 | — |
| D2 | Base images pinned by digest; updated through MR | CM-2, SR-3 | 3.4.1 | PW.4.1 | CC8.1 | — |
| D3 | Signatures and provenance of third-party components checked where available | SR-4, SR-11 | 3.14.2 | PW.4.4 | CC9.2 | — |
| D4 | License policy gate | SR-3 | — | PW.4.1 | — | — |
| D5 **(agent)** | Agent can't add sources, downgrade, or add pre-release versions (09) | CM-7, SR-3 | 3.4.8 | PW.4.4 | CC6.8 | — |

### Testing, scanning and vulnerability management

| # | Control | 800-53 | 800-171 / CMMC L2 | SSDF | SOC 2 | SLSA |
|---|---|---|---|---|---|---|
| T1 | Unit and integration tests required to merge | SA-11 | 3.4.4 | PW.8.2 | CC8.1 | — |
| T2 | Static analysis / SAST and secret scanning on every MR | SA-11, RA-5 | 3.11.2 | PW.7.2 | CC7.1 | — |
| T3 | Image and dependency vulnerability scanning on every build **and on a schedule** for released artifacts | RA-5 | 3.11.2 | RV.1.1 | CC7.1 | — |
| T4 | Severity thresholds with defined remediation timeframes; documented exceptions with expiry | SI-2, RA-5, CA-5 | 3.11.3, 3.14.1 | PO.4.1, RV.2.2 | CC7.1, CC7.4 | — |
| T5 | Malware scanning of artifacts | SI-3 | 3.14.2 | PW.4.4 | CC6.8 | — |
| T6 | Image hardening / configuration checks (non-root, minimal packages, no SUID) | CM-6, CM-7 | 3.4.2, 3.4.6 | PW.9.1 | CC6.8 | — |
| T7 | Watch security advisories for components in use | SI-5 | 3.14.3 | RV.1.1 | CC7.1 | — |
| T8 | Root-cause analysis for recurring vulnerability classes | SI-2 | 3.14.1 | RV.3 | CC7.5 | — |

### Identity, access and secrets

| # | Control | 800-53 | 800-171 / CMMC L2 | SSDF | SOC 2 | SLSA |
|---|---|---|---|---|---|---|
| I1 | Every actor identified: users, service accounts and **processes acting on behalf of users** (agents) | IA-2, IA-9 | 3.5.1, 3.5.2 | PO.5.1 | CC6.1, CC6.2 | — |
| I2 | Least privilege for pipeline jobs and bots; no admin tokens in CI | AC-6 | 3.1.5, 3.1.2 | PO.5.1 | CC6.3 | — |
| I3 | Short-lived credentials via workload identity; no long-lived secrets in pipeline variables where avoidable | IA-5 | 3.5.2 | PO.5.1 | CC6.1 | — |
| I4 | MFA for humans with write or approve rights | IA-2(1), IA-2(2) | 3.5.3 | PO.5.2 | CC6.1 | — |
| I5 | Access reviews of repo, bot and CI permissions | AC-2 | 3.1.1 | PS.1.1 | CC6.2, CC6.3 | — |
| I6 **(agent)** | Agent bots can't approve or merge; one bot per path; on-behalf-of attribution (08) | AC-5, AC-6, AU-10 | 3.1.4, 3.1.5, 3.3.2 | PS.1.1 | CC6.3, CC8.1 | — |
| I7 | Reviewers trained on reviewing agent MRs and on prompt-injection signs; developers trained on secure pipeline use | AT-2, AT-3 | 3.2.1, 3.2.2 | PO.2.2 | CC1.4, CC2.2 | — |

### Network and environment isolation

| # | Control | 800-53 | 800-171 / CMMC L2 | SSDF | SOC 2 | SLSA |
|---|---|---|---|---|---|---|
| N1 | Build and agent runners deny egress by default; allowlist per runner pool | SC-7, AC-4 | **3.13.6**, 3.13.1, 3.1.3 | PO.5.1 | CC6.6, CC6.7 | — |
| N2 | Build and agent runners on dedicated nodes, separate from production workloads | SC-7, SC-7(21) | 3.13.1, 3.13.2 | PO.5.1 | CC6.6 | — |
| N3 | FIPS-validated cryptography where CUI is protected (TLS endpoints, signing) | SC-13 | **3.13.11**, 3.13.8 | — | — | — |
| N4 **(agent)** | Sandbox runtime isolation (gVisor/Kata); restricted pod baseline (07, ADR-003) | SC-39, CM-7 | 3.13.4, 3.4.6 | PO.5.1 | CC6.8 | — |
| N5 **(agent)** | External connections (model endpoints, tool servers) approved and limited | CA-3, SA-9, AC-20 | **3.1.20** | PO.3.2 | CC9.2 | — |

### Logging, monitoring and audit

| # | Control | 800-53 | 800-171 / CMMC L2 | SSDF | SOC 2 | SLSA |
|---|---|---|---|---|---|---|
| L1 | Pipeline, Git and registry audit logs kept for `<retention>` | AU-2, AU-11, AU-12 | 3.3.1 | PO.3.3 | CC7.2 | — |
| L2 | Actions traceable to an individual (or to the agent run and its principal) | AU-3, AU-10 | **3.3.2** | PO.3.3 | CC7.2 | — |
| L3 | Audit logs protected from changes; limited admin access | AU-9 | 3.3.8, 3.3.9 | — | CC7.2 | — |
| L4 | Runtime detection on build and agent runners | SI-4 | 3.14.6, 3.14.7 | PO.5.1 | CC7.2, CC7.3 | — |
| L5 **(agent)** | Append-only run records; traces of model and tool calls (10) | AU-2, AU-3, AU-12 | 3.3.1, 3.3.2 | PO.3.3 | CC7.2, CC8.1 | — |
| L6 | Incident response runbooks cover pipeline compromise and **agent misuse** (suspected injection, leaked bot token) | IR-4, IR-8 | 3.6.1, 3.6.2 | — | CC7.4, CC7.5 | — |

## What each framework adds for the agent platform specifically

**NIST 800-53 / FedRAMP**
- The agent platform is part of the system boundary. Its components (runners, gateway, sandbox controller, run-record store) go in the SSP's inventory and data-flow diagrams.
- The model endpoint is an **external service** (SA-9, CA-3). It needs an authorization at the system's impact level. For FedRAMP High systems, use an endpoint authorized at High.
- Agents are new **non-person entities**. Document their identification and authentication under IA-9 (service identification and authentication).

**NIST 800-171 / CMMC Level 2**
- **3.1.1 / 3.5.1** explicitly cover "processes acting on behalf of authorized users": that is the agent. Document the run identity and principal model (08).
- **3.1.3 (control CUI flow)** and **3.1.20 (external connections):** if agents read CUI repos, the model endpoint receives CUI.
  - Under DFARS 252.204-7012, a cloud service that stores, processes or transmits CUI must meet requirements **equivalent to the FedRAMP Moderate baseline**, and must meet the clause's incident-reporting and forensics requirements.
  - Confirm the endpoint meets that bar **before** any CUI repo opts in.
  - Otherwise, keep CUI repos out of agent paths. They're excluded through the opt-in classification check (13).
- **3.13.6 deny-by-default networking** fits the sandbox egress model directly. Point to it as evidence.
- **3.13.11 FIPS-validated cryptography**: check the model endpoint, the gateway and any proxy in the TLS path (an OpenShell-style proxy that terminates TLS is in scope).
- The agent platform is in the CMMC **assessment scope** when it can reach CUI. Scope it on purpose: dedicated clusters or namespaces, documented boundaries (see "Scoping and inheritance").
- **Some gaps can't be deferred to a POA&M.** Under 32 CFR 170.21, a Level 2 assessment can end in a conditional status with a POA&M only when:
  - the score is at least 0.8 of the total;
  - every POA&M item has a point value of 1;
  - every item is closed within 180 days.

  Some requirements can **never** be on a POA&M. They include **AC.L2-3.1.20 (external connections)** and **CA.L2-3.12.4 (the SSP)**. So an unapproved or undocumented model endpoint connection is a straight failure, not a fix-later item. **SC.L2-3.13.11** may be on a POA&M only when encryption is used but isn't FIPS-validated.
- **Evidence retention:** Level 2 assessment artifacts must be kept for **six years** from the CMMC Status Date. For certification assessments, the artifacts are also hashed with a NIST-approved algorithm (§ 170.16(c)(4), § 170.17(c)(4)). Size the retention of run records, CI logs and scan results to match, or export the evidence used for the assessment.

**SSDF (federal software attestation)**
- Agent-produced code is still "your" software. The same PW/PS/RV practices apply, and the attestation form doesn't change because an agent wrote the change.
- **PO.3 (toolchains)** and **PO.5 (secure environments)** cover the agent harness, the sandbox and the gateway. They're development toolchain components, and you must secure and maintain them.
- **RV.1–RV.2** is the vulnerability remediation path (04). Its run records show that vulnerabilities are found and remediated continuously.

**SOC 2**
- **CC8.1 (change management)** is the main concern: auditors sample changes and ask "who authorized this?". For agent MRs, the evidence is the MR approval by a human, plus the run record linking the change to its trigger and principal.
- **Type II** needs evidence across the whole audit period. That favors automated, append-only evidence (run records, CI logs, MR approvals) over screenshots.
- **CC9.2 (vendor risk):** the model provider and any hosted agent tooling go through vendor review, including their own SOC 2 reports and data-handling terms.
- **Confidentiality (C1)**, if in scope: show that code sent to the model endpoint is covered by retention and use terms consistent with your commitments to customers.

**SLSA**
- Agent sandboxes are **not** build platforms. Keep releases built by CI, not by agents, so provenance always names the hosted build platform.
- Build L3's isolation and "signing material not reachable by user-defined steps" match this design's rule that the sandbox holds no keys (ADR-006).

## Evidence the platform produces automatically

| Evidence | Produced by | Supports |
|---|---|---|
| MR with approvals, code-owner sign-off, linked pipeline | Git host | CM-3 / 3.4.3 / PW.7 / CC8.1 |
| Gate results: tests, SAST, scans, SBOM, license, diff policy | CI | SA-11, RA-5 / 3.11.2 / PW.7–8, RV.1 / CC7.1 |
| Signed provenance and SBOM per artifact | CI + signing service | SR-4, SI-7 / PS.2–3 / SLSA |
| Admission verification logs (signature, registry, pod baseline) | Admission controller | CM-7, SI-7 / 3.4.6, 3.4.8 / CC6.8 |
| Agent run records and traces | State plane (10) | AU-2/3/12 / 3.3.1–3.3.2 / CC7.2, CC8.1 |
| Egress policy and denial logs | CNI / mesh / proxy | SC-7, AC-4 / 3.13.1, 3.13.6 / CC6.6 |
| Vulnerability exceptions with expiry and approval | Exception workflow | CA-5, RA-5 / 3.11.3 / RV.2 / CC7.1 |
| Access reviews of bots and CI permissions | IAM process | AC-2 / 3.1.1 / CC6.2 |

## Open items

- [ ] Which frameworks apply to which environments, and which repos hold CUI or customer data in scope for SOC 2?
- [ ] Is the model endpoint authorized at the right level for each data classification (FedRAMP level, DFARS 7012 equivalency, SOC 2 vendor review)?
- [ ] Does any TLS-terminating component in the agent path need FIPS-validated cryptography?
- [ ] Target SLSA Build level for release artifacts (L2 now, L3 later?).
- [ ] Who owns the control mapping, and how often is it reviewed against assessor feedback?

## Sources

- **NIST SP 800-53:**
  - [NIST SP 800-53 Rev. 5](https://csrc.nist.gov/pubs/sp/800/53/r5/upd1/final)
- **NIST SP 800-171 and CMMC:**
  - [NIST SP 800-171 Rev. 2](https://csrc.nist.gov/pubs/sp/800/171/r2/upd1/final)
  - [CMMC program (DoD CIO)](https://dodcio.defense.gov/cmmc/about)
  - [32 CFR Part 170 (CMMC)](https://www.ecfr.gov/current/title-32/subtitle-A/chapter-I/subchapter-G/part-170)
  - [32 CFR 170.16: Level 2 self-assessment](https://www.law.cornell.edu/cfr/text/32/170.16)
  - [32 CFR 170.17: Level 2 certification assessment](https://www.law.cornell.edu/cfr/text/32/170.17)
  - [32 CFR 170.19: scoping](https://www.law.cornell.edu/cfr/text/32/170.19)
  - [32 CFR 170.21: POA&M](https://www.law.cornell.edu/cfr/text/32/170.21)
  - [DFARS 252.204-7012](https://www.acquisition.gov/dfars/252.204-7012-safeguarding-covered-defense-information-and-cyber-incident-reporting.)
- **SSDF and federal attestation:**
  - [NIST SP 800-218 (SSDF) v1.1](https://csrc.nist.gov/pubs/sp/800/218/final)
  - [CISA Secure Software Development Attestation Form](https://www.cisa.gov/secure-software-attestation-form)
- **SOC 2:**
  - [AICPA Trust Services Criteria](https://www.aicpa-cima.com/resources/download/2017-trust-services-criteria-with-revised-points-of-focus-2022)
- **SLSA:**
  - [SLSA](https://slsa.dev/)
- **AI-specific:**
  - [NIST AI RMF](https://www.nist.gov/itl/ai-risk-management-framework)
  - [NIST AI 600-1 (GenAI profile)](https://www.nist.gov/publications/artificial-intelligence-risk-management-framework-generative-artificial-intelligence)
  - [OWASP Top 10 for LLM Applications](https://genai.owasp.org/llm-top-10/)
