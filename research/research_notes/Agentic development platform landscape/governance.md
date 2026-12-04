# Governance of Autonomous / Semi-Autonomous AI Agents in Software Development (2025–2026 guidance, current to Dec 2026)

Scope note: the existing design docs already map to NIST SP 800-53 r5, 800-171 r2/CMMC 2.0, SSDF (800-218), SOC 2, SLSA, AI RMF / AI 600-1, and OWASP LLM Top 10 2025. These notes focus on what is newer or more agent-specific. Terminology warning up front: under **EO 14434 (signed Sept 29, 2026)** U.S. executive-branch agencies now say "Super Intelligence (SI)" in place of "AI" in non-statutory materials. NIST pages, project names and center names have been renamed (CAISI → CAISSI; COSAiS → COSIS; NCCoE "Software and SI Agent Identity and Authorization"). Search and monitoring queries need both vocabularies.

## 1. Government and standards-body guidance specific to AI agents or AI in software development

### Takeaway
No binding, agent-specific control baseline exists yet. The most actionable government document is the Five Eyes **"Careful Adoption of Agentic AI Services"** (CISA/NSA plus AU/CA/NZ/UK, ~Apr 30–May 1, 2026). It gives concrete controls: a distinct identity per agent, ephemeral/JIT credentials, human approval of high-impact actions decided by designers rather than the agent, full action logging, reversibility, and graduated autonomy. NIST's agent work is still at concept, RFI or draft stage: the AI Agent Standards Initiative (Feb 2026), the NCCoE agent identity concept paper (Feb 2026), COSAiS/COSIS agent overlays (no draft yet), SSDF v1.2 (draft Dec 2025, adds "AI as code producer / process participant") and the Cyber AI Profile (preliminary draft Dec 2025).

### Cited Findings

**NIST / CAISI (now CAISSI)**
- CAISI (NIST) published "Strengthening AI Agent Hijacking Evaluations" on Jan 17, 2025, updated Dec 19, 2025. It defines agent hijacking as indirect prompt injection where "an attacker inserts malicious instructions into data that may be ingested by an AI agent". The cause is that agents mix trusted instructions and untrusted data in one input — [NIST/CAISI blog](https://www.nist.gov/news-events/news/2025/01/technical-blog-strengthening-ai-agent-hijacking-evaluations)
  - Findings: on held-out AgentDojo Workspace tasks, new adaptive attacks raised success from 11% (strongest baseline) to 81%. Retrying each attack 25 times raised average success from 57% to 80%. Lessons: evaluations must be adaptive, look at per-task impact (e.g., exfiltration), and use repeated attempts. The harness is open-sourced at github.com/usnistgov/agentdojo-inspect — [NIST/CAISI blog](https://www.nist.gov/news-events/news/2025/01/technical-blog-strengthening-ai-agent-hijacking-evaluations)
- CAISI RFI on "Securing AI Agent Systems": Federal Register Jan 8, 2026 (docket NIST-2025-0035), NIST announcement Jan 12, 2026, responses due Mar 9, 2026. It covered agent-specific threats, securing development and deployment, gaps in existing approaches, measurement, and deployment-time interventions such as constraining and monitoring agent access — [Federal Register](https://www.govinfo.gov/content/pkg/FR-2026-01-08/html/2026-00206.htm); [NIST news](https://www.nist.gov/news-events/news/2026/01/caisi-issues-request-information-about-securing-ai-agent-systems)
- The **AI Agent Standards Initiative** launched Feb 17, 2026, with three pillars: (1) industry-led agent standards and U.S. leadership in international standards bodies, (2) open-source agent protocol development, (3) research on agent security and identity. NIST promised "research, guidelines, and further deliverables" but named no titles or dates. Sector listening sessions started in April 2026 — [NIST](https://www.nist.gov/news-events/news/2026/02/announcing-ai-agent-standards-initiative-interoperable-and-secure)
- NCCoE draft concept paper **"Accelerating the Adoption of Software and AI Agent Identity and Authorization"** (Feb 5, 2026; Booth, Fisher, Galluzzo, Roberts). Comments were due Apr 2, 2026 and are now reviewed on a rolling basis, with more than 600 responses. Questions it raises: how to identify agents, which identity metadata is needed (ephemeral vs fixed), auditing and non-repudiation, and prompt-injection controls. Working hypothesis: existing standards plus profiles can work. Its follow-up blog names IETF WIMSE and the Identity Assertion JWT Authorization Grant, and flags long-lived API keys as a risk. The target output is an SP 1800 practice guide — [CSRC IPD page](https://csrc.nist.gov/pubs/other/2026/02/05/accelerating-the-adoption-of-software-and-ai-agent/ipd); [NCCoE project](https://www.nccoe.nist.gov/projects/software-and-ai-agent-identity-and-authorization); [comment summary](https://pages.nist.gov/nccoe-ai-identity/summary-of-comments.html)
- **COSAiS → COSIS** (SP 800-53 control overlays). A concept paper was published Aug 14, 2025. The only other published item is an annotated outline for "Using and Fine-Tuning Predictive AI" (Jan 8, 2026, discussion draft, feedback due Feb 13, 2026). **No public draft overlays exist** for the planned use cases "Using SI Agent Systems – Single Agent" and "– Multi-Agent", or for "Security Controls for SI Developers". The project was renamed to "Control Overlays for Super Intelligence Systems" on Oct 20, 2026 under the Sept 29, 2026 EO. Referenced inputs: SP 800-53, SP 800-218A, draft NIST AI 800-1, NIST AI 100-2e2025 — [CSRC COSAiS/COSIS project page](https://csrc.nist.gov/projects/cosais); [Predictive AI annotated outline](https://csrc.nist.gov/csrc/media/Projects/cosais/documents/COSAiS-Predictive-AI-annotated-outline-Jan2026.pdf)
- **SSDF v1.2 (SP 800-218 Rev. 1)**: initial public draft Dec 17, 2025, comments closed Jan 30, 2026, **no final listed**. SP 800-218A (GenAI and dual-use foundation model community profile) remains Final (July 26, 2024) — [CSRC SP 800-218r1 ipd](https://csrc.nist.gov/pubs/sp/800/218/r1/ipd); [SSDF publications](https://csrc.nist.gov/projects/ssdf/publications)
  - NIST's May 20, 2026 briefing (Ogata) says the v1.2 draft responds to EO 14144 (Jan 16, 2025). It adds **PO.6 Continuous Improvement** (PO.6.1 update dev environments "as new tools are included in the development process") and **PW.10 Robust and Reliable Updates** (PW.10.2 canaries and staged rollouts, PW.10.3 rollback). It updates mappings to 800-53, 800-161 and 800-181. The planned "AI update" has two focus areas: **"AI as Code Producers"** ("AI-generated code executed as the final product") and **"AI as Process Participants"** ("autonomous agents for build orchestration, testing, and deployment" and AI code analysis and testing tools) — [NIST SSDF/DevSecOps briefing PDF](https://csrc.nist.gov/csrc/media/Presentations/2026/ssdf-and-devsecops-project-updates/images-media/20260520-Ogata-SSDF-DevSecOps.pdf)
  - The NCCoE DevSecOps project (started March 2025) builds example implementations with GenAI in the pipeline: requirements generation, task decomposition, code generation, "pull and merge request support", test generation, and vulnerability remediation. Collaborators include GitLab, Microsoft, Google, Palo Alto Networks, Endor Labs, Scribe Security, CyberArk and DigiCert. Listed tools include "Attestation Signing and Verification" and "Provenance Generation and Verification" — [same briefing](https://csrc.nist.gov/csrc/media/Presentations/2026/ssdf-and-devsecops-project-updates/images-media/20260520-Ogata-SSDF-DevSecOps.pdf)
- **Cyber AI Profile (NIST IR 8596)**: preliminary draft Dec 16, 2025, comments due Jan 30, 2026. A workshop followed in Jan 2026 and NCCoE working sessions ran in spring 2026 "to inform the next draft". The NCCoE page shows "Reviewing Comments". **No final found** — [CSRC IR 8596 iprd](https://csrc.nist.gov/pubs/ir/8596/iprd); [NCCoE working-session essay](https://www.nccoe.nist.gov/sites/default/files/2026-05/discussion-essay-working-session-3-cyber-ai-profile.pdf)

**Five Eyes / CISA / NSA**
- **"Careful Adoption of Agentic AI Services"** is the first joint Five Eyes agentic guidance, from ASD's ACSC, CISA, NSA, the Canadian Cyber Centre, NCSC-NZ and NCSC-UK. The NSA press release is dated Apr 30, 2026; some coverage says May 1. Revised PDFs exist (cyber.gov.au versions dated 2026-05, 2026-10 and 2026-11), and the Canadian page was modified 2026-09-10, so cite the edition — [NSA press release](https://www.nsa.gov/Press-Room/Press-Releases-Statements/Press-Release-View/Article/4475134/); [CISA bulletin](https://content.govdelivery.com/accounts/USDHSCISA/bulletins/41544ff); [Cyber Centre (CA)](https://cyber.gc.ca/en/guidance/careful-adoption-agentic-ai); [ASD PDF (Nov 2026 version)](https://www.cyber.gov.au/sites/default/files/2026-11/Careful%20adoption%20of%20agentic%20AI%20services.pdf)
  - Five risk classes: privilege (scope creep, confused deputy, impersonation), design/configuration (unvetted third-party components, static permission checks, poor segmentation), behavioural (goal misalignment, specification gaming, deception, prompt injection, poisoning), structural (cascading failures, resource exhaustion, unsafe tool use, rogue agents), and accountability (opaque decisions, hard-to-trace actions) — [Cyber Centre](https://cyber.gc.ca/en/guidance/careful-adoption-agentic-ai)
  - Identity: each agent is "a distinct principal" with unique keys or certificates, mTLS between agents and services, a trusted agent registry (deny anything unregistered), and continuous authorization through a centralized policy decision point — [Cyber Centre](https://cyber.gc.ca/en/guidance/careful-adoption-agentic-ai)
  - Privilege: least privilege, ephemeral credentials instead of long-lived secrets, JIT credentials for high-impact actions, and **agents prohibited from modifying their own privileges** — [Cyber Centre](https://cyber.gc.ca/en/guidance/careful-adoption-agentic-ai)
  - Oversight: "Prevent agents from autonomously executing high impact actions or outputs without prior human approval". **Designers or operators, not the agent, decide when approval is required.** Requests to delete logs or audit records are quarantined until a human approves — [Cyber Centre](https://cyber.gc.ca/en/guidance/careful-adoption-agentic-ai)
  - Separation of duties across roles such as **Orchestrator / Reader / Actuator**. A secondary agent validates new tasks against policy before execution. Tools are limited to an allow-list of verified tools and versions, tool descriptions are standardized ("avoid persuasive language"), and tool responses are validated — [Cyber Centre](https://cyber.gc.ca/en/guidance/careful-adoption-agentic-ai)
  - Graduated autonomy: start with "clearly defined low risk tasks", use phased deployment with increasing access, and ensure systems approved for low-risk tasks "cannot autonomously move into higher-risk activities". Consider non-agentic alternatives. Fail safe and escalate when uncertain — [Cyber Centre](https://cyber.gc.ca/en/guidance/careful-adoption-agentic-ai)
  - It points to the OWASP Top 10 for Agentic Applications 2026 and MITRE ATLAS for threat mapping — [CyberScoop](https://cyberscoop.com/cisa-nsa-five-eyes-guidance-secure-deployment-ai-agents/)
- **EO 14409**, "Promoting Advanced Artificial Intelligence Innovation and Security" (June 2, 2026):
  - 30-day tasks (due ~July 2, 2026): prioritize cybersecurity of NSS and DoD systems, CISA Binding Operational Directives for civilian systems, an AI cybersecurity clearinghouse (Treasury/NSA/CISA), and grant funding for AI vulnerability detection.
  - 60-day tasks (due ~Aug 1, 2026): define "covered frontier models" via classified benchmarking, a voluntary 30-day pre-release government review, and a voluntary model disclosure framework.
  - The CRS summary finds **no requirements on secure software development or AI-generated code** — [CRS IF13268](https://www.congress.gov/crs_external_products/IF/HTML/IF13268.html); [govinfo text](https://www.govinfo.gov/content/pkg/DCPD-202600376/html/DCPD-202600376.htm)
- **EO 14434**, "Inaugurating the Era of Super Intelligence" (Sept 29, 2026; 91 FR 63129, Oct 2, 2026):
  - It is a terminology directive (AI → SI) and defines SI by reference to 15 U.S.C. § 9401(3). It imposes no private-sector obligations and leaves prior regulations, contracts and grants unaltered.
  - Sec. 3(b) required proposed legislative language defining SI within 60 days (~Nov 28, 2026). It was not found as of Oct 2026.
  - NIST's website now names CAISSI — [CSA research note](https://labs.cloudsecurityalliance.org/research/csa-research-note-eo14434-super-intelligence-caissi-20261007/); [White House fact sheet](https://www.whitehouse.gov/fact-sheets/2026/09/fact-sheet-president-donald-j-trump-inaugurates-the-era-of-super-intelligence/); [NIST SI page](https://www.nist.gov/super-intelligence)
- Status history: EO 14110 was rescinded by EO 14148 (Jan 20, 2025) — [CRS IF13268](https://www.congress.gov/crs_external_products/IF/HTML/IF13268.html)

**OMB**
- **M-25-21** "Accelerating Federal Use of AI through Innovation, Governance, and Public Trust" (Apr 3, 2025) "rescinds and replaces" M-24-10 — [OMB M-25-21 PDF](https://www.whitehouse.gov/wp-content/uploads/2025/02/M-25-21-Accelerating-Federal-Use-of-AI-through-Innovation-Governance-and-Public-Trust.pdf)
  - High-impact AI is AI whose "output serves as a principal basis for decisions or actions that have a legal, material, binding, or significant effect on rights or safety". A high-impact determination is possible with or without human oversight.
  - Minimum practices for high-impact AI: pre-deployment testing (alternative methods when no source or model access), AI impact assessment, ongoing monitoring that detects "changes to an AI system after deployment", operator training, "human oversight, intervention, and accountability" with an "appropriate fail-safe", remedies/appeals, and public feedback. Agencies must document implementation within 365 days and terminate non-compliant use.
  - Within 270 days agencies must update policies on "software tools, use of open source software, libraries, and code for AI development" and "continuous authorizations for AI", and develop a **generative AI acceptable-use policy**. AI use case inventories are annual (DoD and IC exempt from that inventory).
  - Source for all three sub-points: [OMB M-25-21 PDF](https://www.whitehouse.gov/wp-content/uploads/2025/02/M-25-21-Accelerating-Federal-Use-of-AI-through-Innovation-Governance-and-Public-Trust.pdf)
- **M-25-22** "Driving Efficient Acquisition of AI in Government" (Apr 3, 2025) replaces M-24-18. Contracts should bar vendors from using agency data to train or fine-tune without explicit consent, require knowledge transfer and data/model portability to avoid lock-in, and allow ongoing performance monitoring. High-impact AI contracts must meet M-25-21's minimum practices — [Hunton summary](https://www.hunton.com/privacy-and-cybersecurity-law-blog/omb-issues-revised-policies-on-ai-use-and-procurement-by-federal-agencies); [OECD.AI entry](https://oecd.ai/en/dashboards/policy-initiatives/omb-ai-acquisition-guidance-m-25-22)
- **M-26-04** "Increasing Public Trust in AI Through Unbiased AI Principles" (Dec 2025) complements M-25-22. By Mar 11, 2026 agencies must add contract requirements for LLM procurements on compliance with the Unbiased AI Principles — [OMB M-26-04 PDF](https://www.whitehouse.gov/wp-content/uploads/2025/12/M-26-04-Increasing-Public-Trust-in-Artificial-Intelligence-Through-Unbiased-AI-Principles-1.pdf)
- No 2026 OMB memo superseding M-25-21 or M-25-22 was found. A secondary 2026 review also found no rescission — [Leveraged Years analysis](https://www.theleveragedyears.com/ai-regulation-news/omb-ai-memos-m25-21-m25-22-one-year-later-2026)

**DoD ("Department of War") / CDAO**
- The DoW AI Strategy (Jan 9, 2026; some sources give Jan 12) has seven "Pace-Setting Projects", with CDAO as execution authority:
  - **"Enterprise Agents"** covers "development of a playbook for rapid and secure AI agent design and deployment" for enterprise workflows. **"Agent Network"** covers battle-management and decision-support agents.
  - It pushes ATO reciprocity (CDAO with DoW CIO) and requires AI model contracts to deliver the latest model versions within 30 days of public release.
  - Sources: [DoW AI Strategy PDF](https://media.defense.gov/2026/Jan/12/2003855671/-1/-1/0/ARTIFICIAL-INTELLIGENCE-STRATEGY-FOR-THE-DEPARTMENT-OF-WAR.PDF); [Inside Government Contracts](https://www.insidegovernmentcontracts.com/2026/02/pentagon-releases-artificial-intelligence-strategy/); [Holland & Knight](https://www.hklaw.com/en/insights/publications/2026/02/department-of-wars-ai-first-agenda-a-new-era-for-defense-contractors)
- GAO reports that the January memo clarified Responsible AI scope and directed CDAO to align all existing DoD AI policy with it — [GAO-27-107837](https://www.gao.gov/assets/gao-27-107837.pdf)

**FedRAMP**
- FedRAMP's AI prioritization targets cloud services giving federal workers access to **conversational AI engines**, and requires the ability to meet 20x authorization within two months of acceptance — [fedramp.gov/ai](https://www.fedramp.gov/ai/)
- Secondary sources say code-generation utilities are out of that track's scope. They conflict on whether the track closed in April 2026 or runs through Sept 2026 — [Knox](https://knoxsystems.com/resources/fedramp-ai-prioritization); [crashoverride](https://crashoverride.com/resources/knowledge-base/compliance/fedramp-20x-ai-coded-software)
- A coding tool handling federal data must sit inside an authorized boundary (SSP updated) or be documented as an interconnection — [crashoverride](https://crashoverride.com/resources/knowledge-base/compliance/fedramp-20x-ai-coded-software) (secondary)

**ISO/IEC**
- ISO/IEC 42005:2025 (AI system impact assessment) was published May 2025. ISO/IEC 42006:2025 (requirements for bodies certifying ISO/IEC 42001 AIMS; extends ISO/IEC 17021-1) was published July 2025. ISO/IEC 42001:2023 remains the management-system standard — [ISO 42006](https://www.iso.org/standard/42006); [ITU AI Governance Report 2025](https://www.itu.int/net/epub/TSB/2025-The-Annual-AI-Governance-Report-2025-Steering-the-Future-of-AI/files/basic-html/page26.html)

**EU AI Act**
- The Digital Omnibus on AI was adopted (EP June 16, 2026; Council June 29, 2026), entered into force July 27, 2026, and is reported as Regulation (EU) 2026/1744 — [Usercentrics](https://usercentrics.com/knowledge-hub/eu-ai-act-high-risk-delay-article-50-transparency-consent/); [Jones Walker](https://www.joneswalker.com/en/insights/blogs/ai-law-blog/yes-august-2-still-matters-the-eu-approved-a-high-risk-ai-delay-but-most-trans.html)
  - High-risk obligations moved: Annex III standalone systems to Dec 2, 2027 and Annex I product-embedded systems to Aug 2, 2028.
  - **Article 50 transparency was not postponed and applies from Aug 2, 2026.** The only relief is that Art. 50(2) machine-readable marking for systems already on the market gets until Dec 2, 2026.
  - Commission Art. 50 guidelines were adopted July 20, 2026, and a voluntary code of practice on marking AI-generated content was published June 10, 2026.
  - Source for all three sub-points: [Jones Walker](https://www.joneswalker.com/en/insights/blogs/ai-law-blog/yes-august-2-still-matters-the-eu-approved-a-high-risk-ai-delay-but-most-trans.html)
- **Article 4 (AI literacy)** has applied since Feb 2, 2025 to providers and deployers of any AI system, not only high-risk ones. It requires measures, not a guaranteed literacy level — [EC AI literacy Q&A](https://digital-strategy.ec.europa.eu/en/faqs/ai-literacy-questions-answers); [AI Act Service Desk Art. 4](https://ai-act-service-desk.ec.europa.eu/en/ai-act/article-4); [Bundesnetzagentur](https://bundesnetzagentur.de/EN/Areas/Digitalisation/AI/07_Literacy/start.html)

### Inferences
- For a platform team the Five Eyes guidance is the closest thing to a government "agent control baseline". Its controls map cleanly onto existing 800-53 families:
  - Agent-as-principal registry, mTLS and centralized PDP → IA-2/IA-3/IA-9 (device/service authentication), AC-3/AC-24.
  - "No self-privilege modification" → AC-6(10).
  - Log quarantine and no agent write access to logs → AU-9.
  - Orchestrator/Reader/Actuator split → AC-5 separation of duties.
  - Phased autonomy → CM-3/CA-7.
  - Because COSAiS/COSIS agent overlays are not yet drafted, the platform should self-document an "interim agent overlay" now and plan to re-map when NIST publishes.
- The SSDF v1.2 framing ("AI as code producer" vs "AI as process participant") is a useful taxonomy for the design docs. It separates controls on agent-authored code (review, provenance, testing) from controls on agents operating the pipeline (identity, privilege, change control). PO.6.1 explicitly anticipates new tools entering the dev environment.
- M-25-21's "high-impact" test is about outputs that are a principal basis for decisions affecting rights or safety. A coding agent in a gov-adjacent platform is therefore usually **not** high-impact by itself. The 270-day generative-AI acceptable-use policy and "continuous authorizations for AI" items still apply to agencies consuming the platform.
- EU Art. 50 (from Aug 2, 2026) mainly targets chatbots, deepfakes and AI-generated text published to inform the public. Apache's draft agent guidance cites it as a reason for named human editorial responsibility over published AI-generated text (see Q5).

### Gaps
- I could not verify a primary NIST analysis of the ~932 CAISI RFI comments. One secondary source claims one was published May 18, 2026; unconfirmed.
- No public draft of the COSAiS/COSIS single-agent or multi-agent overlays was found as of Dec 2026. I also could not confirm whether the "Security Controls for SI Developers" use case will address coding agents.
- SSDF v1.2 final status after May 2026 was not confirmed, and the AI-specific practices text in the draft was not read directly. The details come from the NIST briefing slides.
- I did not find the CISA BOD(s) issued under EO 14409 or their content. CRS links BOD 26-04 (risk-based prioritization of security updates) but does not describe it.
- I did not read the DoW "Enterprise Agents" playbook; I could not confirm it has been published.
- I found no ISO/IEC JTC 1/SC 42 standard or project specifically on AI agents.
- Whether the Digital Omnibus changed Article 4 AI literacy duties is unresolved; secondary sources conflict.
- The FedRAMP AI prioritization track status is conflicting across secondary sources. I did not find a FedRAMP policy specific to AI coding agents.

## 2. Industry frameworks (OWASP ASI, CoSAI, CSA, Google, Microsoft, Anthropic, AWS, GitHub)

### Takeaway
The agent-specific industry canon in Dec 2026 includes:
- OWASP Top 10 for Agentic Applications 2026 (ASI01–ASI10, Dec 9, 2025), plus a 2026 LLM Top 10 in which Excessive Agency moved to #3.
- CoSAI WS4 papers on MCP security (Jan 2026), Agentic IAM (Mar/Apr 2026) and an AI Shared Responsibility Framework (May 2026).
- CSA's AICM v1.1 (mid-2026) and a draft agentic AICM supplement proposing 24 new controls.
- Vendor frameworks that converge on three ideas: per-agent identity with a human sponsor, limited powers, and observable actions.

### Cited Findings

**OWASP GenAI Security Project / Agentic Security Initiative**
- Top 10 for Agentic Applications (2026 edition), released Dec 9, 2025:
  - ASI01 Agent Goal Hijack
  - ASI02 Tool Misuse
  - ASI03 Identity & Privilege Abuse
  - ASI04 Agentic Supply Chain Vulnerabilities
  - ASI05 Unexpected Code Execution
  - ASI06 Memory & Context Poisoning
  - ASI07 Insecure Inter-Agent Communication
  - ASI08 Cascading Failures
  - ASI09 Human-Agent Trust Exploitation
  - ASI10 Rogue Agents
  - Source: [OWASP GenAI blog](https://genai.owasp.org/2025/12/09/owasp-top-10-for-agentic-applications-the-benchmark-for-agentic-security-in-the-age-of-autonomous-ai/); [resource page](https://genai.owasp.org/resource/owasp-top-10-for-agentic-applications-for-2026/)
- Companion resources: Agentic AI Threats & Mitigations (first released Feb 2025; v1.1 synced at Top 10 launch), an Agentic Threat Modelling Guide, and "Securing Agentic Applications V2" (dated Nov 10, 2026) — [OWASP GenAI blog](https://genai.owasp.org/2025/12/09/owasp-top-10-for-agentic-applications-the-benchmark-for-agentic-security-in-the-age-of-autonomous-ai/); [resource page](https://genai.owasp.org/resource/owasp-top-10-for-agentic-applications-for-2026/)
- The Top 10 introduces a **"least agency"** principle, limiting agents to the minimum autonomy needed for bounded tasks — [Palo Alto Networks summary](https://www.paloaltonetworks.com/blog/cloud-security/owasp-agentic-ai-security/) (secondary; the principle was not found on the OWASP blog page itself)
- Sept 1–2, 2026: OWASP announced the **2026 Top 10 for LLM Applications** with updated rankings and mappings to NIST, MITRE ATLAS, CWE and the Agentic Top 10. Excessive Agency is now #3. A donated **"Agent Control Standard" (ACS)** targets "practical runtime enforcement"; its status and controls were not described — [OWASP announcement](https://genai.owasp.org/announcement/owasp-genai-security-project-unveils-2026-top-10-for-llm-applications-new-agent-control-standard-and-sponsors-as-community-tops-30000-members/)

**CoSAI (Coalition for Secure AI, OASIS)**
- Workstreams:
  - WS2: Preparing Defenders (Zero Trust SIG, Telemetry SIG).
  - WS3: AI Security Risk Governance, including a **"Security of AI-Assisted Code Development" SIG**, the Risk-Map SIG and a Shared Responsibility/GRC SIG.
  - WS4: Secure Design Patterns for Agentic Systems (Security of Agent Development Lifecycle SIG, Agent Credentials RFC Group, Multimodal Agentic Security RFC Group).
  - Source: [CoSAI Year 2](https://www.coalitionforsecureai.org/cosai-year-2-the-future-of-agentic-security/)
- Deliverables:
  - Signing ML Artifacts (Sept 2025)
  - AI Incident Response Framework (Oct 2025)
  - MCP Security (Jan 2026)
  - The Future of Agentic Security (Mar 2026)
  - Agentic Identity and Access Management (TSC-approved Mar 20, 2026; listed Apr 2026)
  - AI Shared Responsibility Framework (May 2026)
  - Upcoming: Artifact Integrity Maturity Model (AIMM), Zero Trust for AI Systems, MCP Security Guidance v2
  - Source: [CoSAI Year 2](https://www.coalitionforsecureai.org/cosai-year-2-the-future-of-agentic-security/); [Agentic IAM PDF](https://www.coalitionforsecureai.org/wp-content/uploads/2026/04/agentic-identity-and-access-control.pdf); [Future of Agentic Security PDF](https://www.coalitionforsecureai.org/wp-content/uploads/2026/03/the-future-of-agentic-security.pdf)
- CoSAI blog themes: "Treat Your Agent Like an Insider Threat: Why AI Sandboxing Can't Wait" (Aug 25, 2026) and "Why Authorization Can't Live Inside the Model" (Sept 16, 2026) — [CoSAI sandboxing post](https://www.coalitionforsecureai.org/treat-your-agent-like-an-insider-threat-why-ai-sandboxing-cant-wait/); [CoSAI Year 2](https://www.coalitionforsecureai.org/cosai-year-2-the-future-of-agentic-security/)

**Cloud Security Alliance**
- AICM v1.0 (July 2025) had 243 control objectives in 18 domains. **AICM v1.1** is dated 06/22/2026 on the artifact page and 07/14/2026 on the blog, and is described as adding a Model Security domain. A CSA research note (July 30, 2026) says that change is narrower than first framed — [AICM v1.1](https://cloudsecurityalliance.org/artifacts/ai-controls-matrix-v1-1); [CSA blog](https://cloudsecurityalliance.org/blog/2026/07/14/ai-controls-matrix-v1-1-strengthening-the-foundation-for-trustworthy-ai); [CSA note PDF](https://labs.cloudsecurityalliance.org/wp-content/uploads/2026/07/CSA_research_note_aicm_v1_1_update_20260730-csa-styled.pdf)
- An **agentic AICM supplement gap analysis** (draft, Mar 27, 2026) reviews the 243 controls and proposes **24 new agent-specific controls** — [CSA Labs](https://labs.cloudsecurityalliance.org/agentic/agentic-aicm-supplement-gap-analysis-v1/)
- The CSAI Foundation (Apr 29, 2026) announced a Catastrophic Risk Annex extending AICM and STAR for AI to loss-of-human-oversight scenarios — [CSA blog](https://cloudsecurityalliance.org/blog/2026/04/29/securing-the-agentic-control-plane-key-progress-at-the-csai-foundation)
- MAESTRO (Feb 2025) is a seven-layer agentic threat-modelling framework; no 2026 version update was found — [CSA Labs alignment matrix (draft)](https://labs.cloudsecurityalliance.org/agentic/agentic-master-framework-alignment-matrix-v1/)

**Vendors**
- **Google**, "An Introduction to Google's Approach for Secure AI Agents" (Díaz and Olive, 2025): three pillars are **well-defined human controllers, carefully limited powers, and observable actions/planning**. It combines deterministic controls with reasoning-based defenses (defense in depth) — [Google Research](https://research.google/pubs/an-introduction-to-googles-approach-for-secure-ai-agents/)
- **Microsoft Entra Agent ID / Agent 365**:
  - Each agent gets its own Entra identity for lifecycle and access management.
  - **Agent identity blueprints** are templates whose Conditional Access, API permissions and governance controls are inherited by all instances.
  - **A sponsor (an accountable human or group) is required**; owners are optional. If the sponsor leaves, sponsorship passes to their manager. Access packages requested by sponsors expire if not renewed.
  - Sources: [Agent ID governance overview](https://learn.microsoft.com/en-us/entra/id-governance/agent-id-governance-overview); [best practices](https://learn.microsoft.com/entra/agent-id/best-practices-agent-id); [create blueprint](https://learn.microsoft.com/entra/agent-id/create-blueprint)
- **Anthropic**, "Framework for developing safe and trustworthy agents": five principles are keeping humans in control, alignment with human values, securing interactions (prompt injection), transparency, and privacy. "Humans should retain control over how their goals are pursued, particularly before high-stakes decisions". Claude Code defaults to requiring approval before modifying files or systems — [Anthropic](https://www.anthropic.com/news/our-framework-for-developing-safe-and-trustworthy-agents); [Anthropic, trustworthy agents (2026)](https://www.anthropic.com/research/trustworthy-agents)
- **GitHub Copilot cloud (coding) agent** risk/mitigation controls:
  - The agent is subject to branch protections and required checks, and pushes only to a `copilot/` branch or the PR branch.
  - It **cannot approve or merge its own PRs**.
  - The **requester's approval does not count** toward required approvals.
  - An **extra approval** is required when the PR is not attributed to a person. This is on by default in rulesets (admins can turn it off) and always applies under branch protection.
  - Actions workflows wait for a human "Approve and run workflows" click (optionally configurable).
  - A firewall restricts internet access.
  - Commits are authored by Copilot with the human requester as co-author and are signed. Session logs and audit-log events are available, and each commit links to its session log.
  - Source: [GitHub Docs: risks and mitigations](https://docs.github.com/en/copilot/concepts/agents/cloud-agent/risks-and-mitigations); [GitHub changelog 2026-03-13](https://github.blog/changelog/2026-03-13-optionally-skip-approval-for-copilot-coding-agent-actions-workflows/)

### Inferences
- The industry consensus is to treat the agent as a distinct, sponsored, non-human principal (Five Eyes, NCCoE, Microsoft, CoSAI Agentic IAM). Authorization is enforced outside the model (CoSAI, Google), and agents are treated as potential insider threats (CoSAI sandboxing).
- Design docs that map only to OWASP LLM Top 10 2025 should add the Agentic Top 10 (ASI01–ASI10) and the 2026 LLM Top 10. The most relevant ASI items for a dev platform are:
  - ASI02 Tool Misuse
  - ASI03 Identity & Privilege Abuse
  - ASI04 Agentic Supply Chain (MCP servers, plugins)
  - ASI05 Unexpected Code Execution
  - ASI06 Memory/Context Poisoning (repo files, CLAUDE.md-style instructions)
  - ASI09 Human-Agent Trust Exploitation (rubber-stamp reviews)
- The CoSAI WS3 "Security of AI-Assisted Code Development" SIG is the industry workstream most directly on-topic for this platform and worth tracking.

### Gaps
- I did not read the full OWASP ASI PDF. Per-item mitigations and the exact "least agency" wording come from secondary summaries.
- The details, maturity and license of the OWASP Agent Control Standard are unknown.
- The contents of the CoSAI Agentic IAM and MCP papers were not read in depth, only titles and dates.
- I did not review Microsoft's "Taxonomy of Failure Modes in Agentic AI Systems", Google SAIF 2.0 specifics, or OpenAI's agent governance publications.

## 3. Autonomy-level frameworks and deciding what may auto-merge

### Takeaway
Three widely cited frameworks frame autonomy differently:
- **Knight Institute** (5 user-role levels: operator → collaborator → consultant → approver → observer).
- **AWS Agentic AI Security Scoping Matrix** (4 scopes: no agency → prescribed → supervised → full).
- **Five Eyes** (graduated autonomy, low-risk first, no self-escalation).

None defines an auto-merge rule. The best precedent for which changes are "low-risk enough" is open-source contribution policy (QEMU's proposed categories), combined with platform enforcement in which the agent can never approve or merge.

### Cited Findings
- **Knight First Amendment Institute**, "Levels of Autonomy for AI Agents" (Feng, McDonald, Zhang, Univ. of Washington; Knight essay July 28, 2025; arXiv 2506.12469, June 2025):
  - L1 operator: the user directs all actions.
  - L2 collaborator: the user and the agent plan and execute together.
  - L3 consultant: the agent leads and asks the user for expertise and preferences.
  - L4 approver: the agent asks for a green light only in specified risk scenarios.
  - L5 observer: full autonomy; the user only monitors.
  - Central claim: autonomy is "a deliberate design decision" separate from capability.
  - Source: [Knight Institute](https://knightcolumbia.org/content/levels-of-autonomy-for-ai-agents-1); [arXiv](https://arxiv.org/abs/2506.12469)
- **AWS Agentic AI Security Scoping Matrix**: agency (what an agent can do) and autonomy (how independently it acts) are separate axes. There are four scopes:
  - Scope 1, no agency: read-only.
  - Scope 2, **prescribed agency**: the agent recommends and a human approves each change.
  - Scope 3, **supervised agency**: the agent acts autonomously within bounds after activation; oversight shifts to monitoring and kill switches.
  - Scope 4, full agency: self-initiating.
  - Source: [AWS Security Blog](https://aws.amazon.com/blogs/security/the-agentic-ai-security-scoping-matrix-a-framework-for-securing-autonomous-ai-systems); [AWS scoping matrix page](https://aws.amazon.com/ai/security/agentic-ai-scoping-matrix/)
  - CSA critique (Dec 16, 2025): the matrix conflates read/write capability with autonomy. CSA proposes a 3×3 alternative — [CSA blog](https://cloudsecurityalliance.org/blog/2025/12/16/enhancing-the-agentic-ai-security-scoping-matrix-a-multi-dimensional-approach)
- **Five Eyes**: phased deployment with progressively increasing access and autonomy, continuous evaluation to expand or roll back autonomy, and systems approved for low-risk tasks "cannot autonomously move into higher-risk activities". It recommends prioritizing resilience and reversibility over efficiency — [Cyber Centre](https://cyber.gc.ca/en/guidance/careful-adoption-agentic-ai); [CyberScoop](https://cyberscoop.com/cisa-nsa-five-eyes-guidance-secure-deployment-ai-agents/)
- **QEMU proposed policy** (Bonzini PATCH v2, May 29, 2026; review open, merge not confirmed) allows AI-generated contributions only in these categories:
  - mechanical changes (prefer deterministic tools)
  - small bug fixes (~20 lines, excluding tests; reviewers cited GCC's ~15-line threshold)
  - documentation (substantial human review)
  - tests (checked to exercise the intended behavior)
  - Anything else needs a maintainer conversation first. The policy replaces QEMU's June 2025 blanket ban — [Patchew v2](https://patchew.org/QEMU/20260529094619.1034458-1-pbonzini@redhat.com/); [Phoronix](https://phoronix.com/news/qemu-patch-allows-some-ai); [2025 ban patch](https://patchew.org/QEMU/20250603142524.4043193-1-armbru@redhat.com/20250603142524.4043193-4-armbru@redhat.com)
- SSDF v1.2 draft PW.10.2/PW.10.3 call for tiered/staged rollouts (canaries) and robust rollback for updates. These are relevant compensating controls if any agent change is allowed to flow with reduced human gating — [NIST briefing](https://csrc.nist.gov/csrc/media/Presentations/2026/ssdf-and-devsecops-project-updates/images-media/20260520-Ogata-SSDF-DevSecOps.pdf)

### Inferences
- **Terminology collision:** the platform's "Level 2: agents propose, humans approve" matches **AWS Scope 2 (prescribed agency)** at the merge boundary. Inside the sandbox the agent effectively runs at **AWS Scope 3 (supervised agency)**, executing tool calls without per-step approval. In Knight terms it lies between L2 (collaborator) and L4 (approver), depending on how often the agent checks in. The design docs should publish an explicit crosswalk so auditors do not misread "Level 2". Knight L2 means joint planning and execution, not "agent proposes, human approves".
- A defensible auto-merge policy, if ever adopted, would follow from these sources:
  - Change classes are narrow and pre-declared: deps bumps with passing tests, formatting/mechanical refactors from deterministic tools, docs typos, test-only changes, following the QEMU categories.
  - Classes are defined by humans in policy, not by the agent (Five Eyes).
  - Size limits apply (QEMU/GCC ~15–20 lines).
  - Protected paths are excluded: CI config, IaC, auth, crypto, policy files, CODEOWNERS.
  - Staged rollout and rollback are required (SSDF v1.2 PW.10).
  - The agent never holds merge permission; a separate policy engine performs the merge.
  - This is an inference; no authoritative standard prescribes it.

### Gaps
- No government or standards body defines autonomy levels for coding agents, or criteria for agent auto-merge. SAE J3016-style analogies appear only in commentary, and I did not find a primary standard.
- I did not find published, quantitative industry data (e.g., defect or incident rates) comparing auto-merged agent PRs with human-reviewed ones.

## 4. Human-in-the-loop and approval patterns (SoD, two-person rule, CODEOWNERS, protected branches, no self-approval)

### Takeaway
The emerging norm, now built into GitHub's platform and stated in the Apache draft, Five Eyes and the Linux kernel:
- An agent may author, but cannot approve, merge, sign off or publish.
- The human who dispatched the agent cannot be the sole approver. An agent-authored change needs an *additional* independent human approval, which is effectively a two-person rule.
- Who approves what is set by system designers, not the agent.

### Cited Findings
- GitHub enforces several controls for agent PRs:
  - The agent cannot approve or merge, and cannot mark its PR "Ready for review".
  - **The person who asked the agent to create the PR cannot approve it** ("keeps the 'Required approvals' rule and branch protection controls intact").
  - **An additional approval is required** when a PR is not attributed to a person.
  - Branch protections and required checks bind the agent.
  - Workflows on agent PRs need human approval to run. Since Mar 13, 2026 admins can opt to skip this.
  - Source: [GitHub Docs](https://docs.github.com/en/copilot/concepts/agents/cloud-agent/risks-and-mitigations); [GitHub Docs: review Copilot PRs](https://docs.github.com/en/copilot/how-tos/use-copilot-agents/coding-agent/review-copilot-prs); [GitHub changelog](https://github.blog/changelog/2026-03-13-optionally-skip-approval-for-copilot-coding-agent-actions-workflows/)
- The ASF draft agent guidance ("not yet ASF guidance", 2026) says:
  - "Do not publish. Write to a branch or a drafts directory."
  - "Do not self-merge even where you have permission to."
  - A named person merges or posts. "You are not the contributor"; "An agent is not a party to the ICLA".
  - Agents should "stop and say which one" if they cannot follow a rule.
  - Merging unread agent output leaves a project with "the wording but not the substance".
  - Source: [ASF generative tooling – agents (draft)](https://apache.org/legal/generative-tooling-agents.html)
- In the Linux kernel, AI agents "MUST NOT add Signed-off-by tags". Only humans can certify the DCO, and the human submitter reviews all AI-generated code and takes full responsibility. In the bug-fix workflow (7.4-rc docs) "the assistant must never send anything itself" — [docs.kernel.org (latest)](https://docs.kernel.org/process/coding-assistants.html)
- Five Eyes says:
  - Prevent autonomous high-impact actions without prior human approval, with the thresholds set by designers or operators.
  - Separate duties across roles (Orchestrator / Reader / Actuator), and run a secondary agent that validates tasks against policy.
  - Quarantine log-deletion requests pending human approval. Agents are isolated with no write access to logs.
  - Source: [Cyber Centre](https://cyber.gc.ca/en/guidance/careful-adoption-agentic-ai)
- Microsoft requires every agent identity blueprint to have an accountable human **sponsor**, which ties each agent to a responsible person for access reviews — [Microsoft Learn](https://learn.microsoft.com/en-us/entra/id-governance/agent-id-governance-overview)
- OMB M-25-21 requires "human oversight, intervention, and accountability" plus a fail-safe for high-impact AI, and periodic training of operators so they can interpret AI output — [OMB M-25-21](https://www.whitehouse.gov/wp-content/uploads/2025/02/M-25-21-Accelerating-Federal-Use-of-AI-through-Innovation-Governance-and-Public-Trust.pdf)
- Agent hijacking success can reach 80% with repeated attempts under adaptive attack. This makes the human reviewer and deterministic gates the backstop against injected changes, not model robustness — [NIST/CAISI](https://www.nist.gov/news-events/news/2025/01/technical-blog-strengthening-ai-agent-hijacking-evaluations)

### Inferences
- Encode these as platform invariants, not conventions:
  - The agent identity lacks approve and merge permissions.
  - Approval from the dispatching human does not count.
  - At least one approver is from CODEOWNERS for the touched paths.
  - Agent-authored PRs need N+1 approvals.
  - Protected branches and required status checks apply.
  - CI on agent PRs needs human release or runs in an isolated, unprivileged runner.
  - Agent-authored changes to CODEOWNERS, branch rules, CI definitions or policy-as-code require a security owner's approval. Five Eyes' "agents cannot modify their own privileges" extends naturally to agents not editing their own guardrails.
  - These map to 800-53 AC-5 (SoD), AC-6(10), CM-3(2)/CM-5 (access restrictions for change), and SA-10/SA-11.
- ASI09 (Human-Agent Trust Exploitation) and the ASF "wording but not the substance" warning imply review-quality controls beyond the approval click:
  - required review time or diff-size limits
  - PR templates in which the agent discloses uncertainty or untested areas (the kernel requires the agent to say explicitly what could not be built or tested)
  - reviewer training (M-25-21 operator training; EU Art. 4 literacy)

### Gaps
- GitHub reportedly has a separate admin setting allowing Copilot *code review* to submit approving reviews. I could not verify its current behavior or whether such approvals count toward required reviews.
- No standard quantifies a minimum review depth for agent-authored code.

## 5. AI-generated code attribution and provenance

### Takeaway
There is no single standard trailer. Conventions in use as of Dec 2026:
- **`Assisted-by:`** for human-led work with AI help: Linux kernel (`AGENT_NAME:MODEL_VERSION [tools]`), Fedora, Rocky, and the ASF draft.
- **`Generated-by:`** when the AI originated the work: ASF.
- **`Co-authored-by:`** with the agent as author: GitHub Copilot puts the agent as author and the human as co-author.
- **`AI-used-for:`**: QEMU proposal, which explicitly rejects the other three.
- `Signed-off-by` / DCO remains human-only everywhere.

Machine-verifiable provenance for agent runs (in-toto predicates) is still at proposal stage. The CISA/G7 "AI SBOM Minimum Elements" (May–June 2026) and the CISA 2026 SBOM Minimum Elements (July 2026) are the new BOM references.

### Cited Findings
- **Linux kernel**:
  - Format `Assisted-by: AGENT_NAME:MODEL_VERSION [TOOL1] [TOOL2]`, e.g. `Assisted-by: Claude:claude-3-opus coccinelle sparse`. Basic tools (git, gcc, make, editors) are not listed.
  - AI must not add `Signed-off-by`.
  - Code must be GPL-2.0-only compatible with SPDX identifiers.
  - Source: [kernel.org v7.0 docs](https://kernel.org/doc/html/v7.0/process/coding-assistants.html)
  - Note: the 7.4-rc "latest" page I fetched did not show the Assisted-by section and instead adds an AI bug-finding procedure and a link to "Kernel Guidelines for Tool-Generated Content". The wording differs by version, so verify the current text — [docs.kernel.org latest](https://docs.kernel.org/process/coding-assistants.html)
- **Fedora**: the AI-Assisted Contributions Policy was approved by the Council Oct 22, 2025. Contributors "MAY use AI assistance". For git, the recommended disclosure is an `Assisted-by:` trailer (e.g., `Assisted-by: generic LLM chatbot`); for other work, disclosure goes in preambles or metadata. Rocky Linux adopted a derivative policy — [Fedora policy](https://docs.fedoraproject.org/ca/council/policy/ai-contribution-policy/); [Fedora Council commit](https://forge.fedoraproject.org/council/docs/commit/823e93b640dea2205d6df2bc51586552a52898d7); [Rocky Linux](https://docs.rockylinux.org/guides/contribute/ai-contribution-policy/)
- **Apache Software Foundation**: the generative tooling guidance recommends a `Generated-by: <tool>` commit token. The 2026 *draft* agent guidance distinguishes `Assisted-by` (a human decided the substance) from `Generated-by: <agent> (<model-id>)` (the agent originated the work). Apache Wayang requires `Generated-by:` — [ASF generative tooling](https://apache.org/legal/generative-tooling.html); [ASF agents draft](https://apache.org/legal/generative-tooling-agents.html); [Apache Wayang](https://wayang.apache.org/docs/community/ai-tooling-policy)
- **QEMU**: from 2023 to June 2025 the policy forbade known or suspected AI-generated code because DCO clauses (b)/(c) could not credibly be asserted. The May 2026 proposal adds `AI-used-for: code|tests|docs|research (detail)` placed before `Signed-off-by`, and explicitly does **not** use `Assisted-by`, `Co-authored-by` or `Generated-by`. `Signed-off-by` means the author "takes responsibility for the entire contents of the patch". Not confirmed merged — [Patchew v2](https://patchew.org/QEMU/20260529094619.1034458-1-pbonzini@redhat.com/); [2025 policy patch](https://patchew.org/QEMU/20250603142524.4043193-1-armbru@redhat.com/20250603142524.4043193-4-armbru@redhat.com)
- **GitHub Copilot agent**: commits are authored by Copilot, with the requesting developer as co-author, are signed ("Verified"), and link to the agent session log — [GitHub Docs](https://docs.github.com/en/copilot/concepts/agents/cloud-agent/risks-and-mitigations)
- **in-toto / SLSA**: open proposals exist but nothing is registered —
  - an `agent-decision/v0.1` predicate for runtime agent policy decisions, noting that "runtime agent decisions have no registered predicate" ([in-toto issue #554](https://github.com/in-toto/attestation/issues/554))
  - an AI code-generation provenance predicate with per-line-range human/AI attribution, distinguished from SLSA, which records how an artifact was built rather than who authored its content ([issue #604](https://github.com/in-toto/attestation/issues/604))
  - Related proposals #588, #591 and #601–603 cover tool invocations and change authorship and review ([issue #604](https://github.com/in-toto/attestation/issues/604))
  - Example implementation: an in-toto Statement v1 binding agent run, diff, PR and human approvals, signed with Sigstore ([agentattest, GitHub](https://github.com/AuroraAeon/agentattest); third-party project)
- **CISA + G7 "Software Bill of Materials for AI – Minimum Elements"** (~May 2026; co-authors Canada, France, Germany, Italy, Japan, UK, EU):
  - Voluntary and non-mandatory.
  - Seven clusters: metadata, system-level properties, models (lineage, training), dataset properties (provenance, sensitivity), infrastructure, security properties (adversarial robustness, prompt-injection risk), and KPIs.
  - Recommends that deployers use it for vendor diligence and require AI SBOM updates when models or datasets change.
  - Source: [Morgan Lewis](https://www.morganlewis.com/pubs/2026/06/us-cisa-g7-partners-in-europe-and-asia-release-minimum-elements-for-ai-software-bills-of-materials); [TechInformed](https://techinformed.com/cisa-g7-partners-outline-minimum-ai-sbom-elements/)
- **CISA 2026 Minimum Elements for an SBOM** (July 29, 2026) replaces the 2021 NTIA baseline. It adds 10 data fields and applies to AI systems and SaaS, with AI-specific fields deferred to the AI SBOM document — [CISA PDF](https://www.cisa.gov/sites/default/files/2026-07/2026_cisa_sbom_minimum_elements_508c.pdf); [ExecutiveGov](https://www.executivegov.com/articles/cisa-sbom-mimimum-elements-updated)
- **SPDX 3.0** (released Apr 16, 2024) includes AI and Dataset profiles, the SPDX realization of an AIBOM. **CycloneDX** offers ML-BOM as an alternative. The SPDX authors concede theirs is not "the definitive AIBOM solution" — [arXiv 2504.16743](https://arxiv.org/abs/2504.16743); [arXiv 2510.07070](https://arxiv.org/html/2510.07070v2)
- **Copyright**: the U.S. Copyright Office "Copyright and Artificial Intelligence, Part 2: Copyrightability" (Jan 29, 2025):
  - Human authorship is required. Purely AI-generated material without sufficient human control over expressive elements is not protectable.
  - Prompts alone generally do not suffice.
  - AI assistance, and human selection or arrangement of AI output, does not bar protection of the human contribution.
  - No sui generis protection for AI outputs.
  - Source: [Copyright Office NewsNet](https://copyright.gov/newsnet/2025/1060.html); [LoC Copyright blog](https://blogs.loc.gov/copyright/2025/02/inside-the-copyright-offices-report-copyright-and-artificial-intelligence-part-2-copyrightability/)
- **OMB M-25-21** requires agencies to share custom-developed AI code and models government-wide and, where practicable, release them as open source. It also requires inventorying "custom-developed AI code" — [OMB M-25-21](https://www.whitehouse.gov/wp-content/uploads/2025/02/M-25-21-Accelerating-Federal-Use-of-AI-through-Innovation-Governance-and-Public-Trust.pdf)

### Inferences
- Recommended platform convention, for the design docs to justify:
  - Every agent-authored commit carries a machine-parseable trailer naming agent, model ID and run ID. The kernel/ASF style is `Assisted-by: <agent>:<model-id>`, or `Generated-by:` when the agent originated the change.
  - Add a link to the session or run log, following the GitHub pattern.
  - The agent identity signs its commits.
  - A human `Signed-off-by`/approval is recorded separately and never added by the agent.
  - Pick one trailer vocabulary and enforce it with a commit-msg hook or CI check. The ecosystem is fragmented (Assisted-by vs Generated-by vs Co-authored-by vs AI-used-for), so state which one is canonical and why.
- Produce an in-toto/SLSA provenance attestation per agent run that binds:
  - inputs: issue or prompt reference, base commit, model ID and version, tool allow-list, policy version
  - outputs: diff hash, PR ID
  - the human approval event
  - Store it in the same attestation store as build provenance. Because no in-toto predicate is registered yet, use a custom predicate type URI and plan migration.
- Because purely AI-generated code may not be copyrightable, gov-adjacent customers may ask for ratios of AI to human contribution or for disclosure. Per-commit trailers plus run attestations are the cheapest way to answer that later.

### Gaps
- I did not verify the current text of the kernel's "Kernel Guidelines for Tool-Generated Content" or whether `Assisted-by` remains in the latest kernel docs.
- QEMU's 2026 relaxation is not confirmed merged.
- I did not check Gentoo, NetBSD, curl, LLVM, Rust or GCC AI policies directly.
- The exact AI SBOM publication date (May 12 vs 14, 2026) and the full field list were not verified against the CISA PDF.
- I did not review CycloneDX's ML-BOM field set or any 2025–26 CycloneDX version changes.
- No court ruling specifically on copyrightability of AI-generated source code was found.

## 6. Audit and record-keeping for agent actions; acceptable use; procurement and vendor-risk questions

### Takeaway
Guidance converges on logging everything the agent does, keeping those logs out of the agent's reach, and making actions reversible:
- prompts, tool calls, memory interactions, reasoning and actions
- identity and privilege changes
- inter-agent messages in a unified, human-readable audit trail

Procurement guidance (M-25-22, M-26-04, AI SBOM, Five Eyes) centers on:
- no training on customer data without consent
- portability and knowledge transfer
- ongoing performance monitoring
- AI SBOM and component disclosure
- verified tool and component registries

### Cited Findings
- Five Eyes logging and audit guidance:
  - "Log all agent operations, including prompts, tool calls, memory interactions, reasoning, and actions".
  - Keep unified audit logs for inter-agent interactions, log tool usage in human-readable form, and monitor and log identity and privilege changes.
  - Isolate agents with no write access to logs, and quarantine log-deletion requests.
  - Use runtime anomaly detection, flag mismatches between stated intent and behaviour, check for goal drift against approved baselines, and run multiple independent monitors.
  - Use versioning and rollback to known-good agent behaviour, and trigger-action protocols that automatically restrict permissions on unexpected behaviour.
  - Source: [Cyber Centre](https://cyber.gc.ca/en/guidance/careful-adoption-agentic-ai)
- The NCCoE agent identity paper explicitly scopes **auditing and non-repudiation** for agent actions and flags long-lived API keys as a risk — [NCCoE comment summary](https://pages.nist.gov/nccoe-ai-identity/summary-of-comments.html); [CSRC](https://csrc.nist.gov/pubs/other/2026/02/05/accelerating-the-adoption-of-software-and-ai-agent/ipd)
- GitHub's agent provides session logs and audit-log events, and each commit links to its session log — [GitHub Docs](https://docs.github.com/en/copilot/concepts/agents/cloud-agent/risks-and-mitigations)
- OMB M-25-21:
  - Ongoing monitoring must detect "changes to an AI system after deployment, or changes to the context of use". Agencies should develop "processes enabling traceability and transparency".
  - Within 270 days agencies should adopt a **generative AI acceptable-use policy** with "adequate safeguards and oversight mechanisms".
  - Agencies keep annual AI use-case inventories.
  - Source: [OMB M-25-21](https://www.whitehouse.gov/wp-content/uploads/2025/02/M-25-21-Accelerating-Federal-Use-of-AI-through-Innovation-Governance-and-Public-Trust.pdf)
- OMB M-25-22 acquisition terms: no vendor training on agency data without consent, data and model portability, knowledge transfer, and the right to monitor performance — [Hunton](https://www.hunton.com/privacy-and-cybersecurity-law-blog/omb-issues-revised-policies-on-ai-use-and-procurement-by-federal-agencies)
- OMB M-26-04: LLM contracts must include Unbiased AI Principles requirements, with agency policies updated by Mar 11, 2026 — [OMB M-26-04](https://www.whitehouse.gov/wp-content/uploads/2025/12/M-26-04-Increasing-Public-Trust-in-Artificial-Intelligence-Through-Unbiased-AI-Principles-1.pdf)
- The DoW AI Strategy requires model contracts to provide the latest model versions within 30 days of public release — [Inside Government Contracts](https://www.insidegovernmentcontracts.com/2026/02/pentagon-releases-artificial-intelligence-strategy/)
- AI SBOM guidance for deployers: ask vendors for model sources, third-party and OSS components, dataset representations, performance limitations and infrastructure dependencies. For higher-risk uses, contractually require timely AI SBOM updates when components change. Use AI SBOMs in incident response to scope a compromised model or dataset — [Morgan Lewis](https://www.morganlewis.com/pubs/2026/06/us-cisa-g7-partners-in-europe-and-asia-release-minimum-elements-for-ai-software-bills-of-materials)
- Five Eyes procurement-adjacent guidance: reference CISA SBOM guidance when procuring agentic systems, verify third-party components from trusted sources, keep a trusted component registry, and allow-list tools and versions — [Cyber Centre](https://cyber.gc.ca/en/guidance/careful-adoption-agentic-ai)
- CoSAI published an AI Incident Response Framework (Oct 2025) and an AI Shared Responsibility Framework (May 2026). The latter is relevant to defining vendor versus platform-team responsibilities — [CoSAI Year 2](https://www.coalitionforsecureai.org/cosai-year-2-the-future-of-agentic-security/)
- EU AI Act Art. 4: deployers must take measures for staff AI literacy, applicable since Feb 2, 2025 — [AI Act Service Desk](https://ai-act-service-desk.ec.europa.eu/en/ai-act/article-4)
- The EU Art. 50 transparency obligations apply from Aug 2, 2026, with guidelines adopted July 20, 2026 — [Jones Walker](https://www.joneswalker.com/en/insights/blogs/ai-law-blog/yes-august-2-still-matters-the-eu-approved-a-high-risk-ai-delay-but-most-trans.html)

### Inferences
- A minimum agent audit record per run, synthesized from Five Eyes, NCCoE and GitHub:
  - agent identity, human sponsor or requester, and approver(s)
  - model ID and version, system prompt and policy version, and the tool allow-list in force
  - the full sequence of tool calls with arguments and results (with redaction for secrets)
  - files read and written, network egress attempts (allowed or denied), and privilege or credential issuance events
  - the resulting diff hash and PR ID, and the human approval event
  - Logs go to an append-only store the agent cannot write to or delete from (AU-9, AU-10 non-repudiation, AU-11 retention), linked from the commit trailer.
- Questions for vendor-risk and procurement of AI coding tools, drawn from M-25-22, AI SBOM and Five Eyes:
  - Is customer code or prompt data used for training, and what are the opt-out and contract terms?
  - What is the data residency and authorization boundary (FedRAMP level, IL)?
  - Will the vendor provide an AI SBOM or model lineage, and notify customers of model version changes (cf. DoW's 30-day latest-model clause versus change-control stability)?
  - Can the deployment disable or allow-list tools and MCP servers?
  - Can agent session and audit logs be exported?
  - Does the agent support per-agent identity with short-lived credentials?
  - Can admins enforce no-self-approval?
  - Does the vendor publish incident response and shared-responsibility terms (CoSAI SRF)?
- An acceptable-use policy for the platform should be framed to satisfy M-25-21's GenAI policy requirement for agency customers and EU Art. 4 literacy duties. It should cover:
  - permitted data classes in prompts
  - prohibited actions (production credentials, self-modification of guardrails)
  - the disclosure trailer requirement
  - reviewer responsibilities
  - training

### Gaps
- No primary source specifies retention periods for agent logs; existing AU-11 and records schedules would govern.
- I found no FedRAMP- or CMMC-specific guidance on logging AI agent actions.
- I did not find a published, authoritative procurement questionnaire specific to AI coding agents. The questions above are synthesized.
- I did not verify whether CISA has issued an agent-specific BOD under EO 14409.
