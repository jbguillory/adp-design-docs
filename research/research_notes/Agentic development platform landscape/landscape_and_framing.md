# Agentic development platform landscape and framing (2025–2026, current as of Dec 2026)

Scope note: these notes focus on what is new or different from what the existing design docs already cover: "Thinking in Platforms" vocabulary, von Grünberg's four autonomy levels, Shape A (agent as a CI job), Shape B (agent pods via kubernetes-sigs/agent-sandbox), and the components already named in 07-reference-architecture.md (agentgateway, ToolHive, OpenShell, kagent 1.0, Mecatl). Unless stated otherwise, findings come from pages fetched directly. Items that come only from search-result snippets or vendor marketing are marked as such.

## 1. How platform engineering voices frame AI agents in internal developer platforms (reference architectures, maturity models)

### Takeaway
By mid-2026, the platform engineering community had settled on "IDP → ADP": keep the IDP and treat agents as a new class of platform consumer. Above the IDP sit a path-specification layer and an "agent infrastructure" (harness plus governance) layer. Von Grünberg and Chankramath presented an explicit ADP reference architecture at PlatformCon 2026 (three layers, eight canonical paths, eight infrastructure components). Analysts (Thoughtworks Radar, Gartner) now treat agent sandboxing, harness engineering and agent management as platform-team concerns. CNCF has no dedicated platforms-and-agents white paper yet.

### Cited Findings
#### Von Grünberg / Weave Intelligence: the ADP reference architecture
- PlatformCon 2026 session "Architecting Agentic Development Platforms" (June 22, 2026; 15 min, on demand). Speakers: **Kaspar von Grünberg, now listed as CEO of Weave Intelligence**, and Ajay Chankramath (CTO, Platform Engineering Consulting). Its abstract presents "a reference architecture for an Agentic Development Platform (ADP)" and argues "the IDP remains relevant" but that autonomous agents require architectural changes — [PlatformCon 2026 session page](https://2026.platformcon.com/sessions/architecting-agentic-development-platforms)
- The three ADP layers in that talk: (1) **Tooling layer**, the existing IDP, which now serves agents as well as humans; (2) **Path specification layer**, where paths are defined as *probabilistic, deterministic, or hybrid*; (3) **Agent infrastructure layer**, "the harness and governance plane" — [PlatformCon 2026 session page](https://2026.platformcon.com/sessions/architecting-agentic-development-platforms)
- The talk covers "eight canonical platform paths" "from dispatch to remediation", each evolving from human-driven to agent-executable. It traces a PR review through these infrastructure components: **identity, dispatch, capability, context, execution, evaluation, security, observability**. It shows which steps are deterministic and which are probabilistic, and closes with a "90-day starting plan" (two paths to build first plus the minimum infrastructure) and a mindset shift "from optimizing for speed to optimizing for throughput" — [PlatformCon 2026 session page](https://2026.platformcon.com/sessions/architecting-agentic-development-platforms)
- "Four levels of agentic software development in the enterprise" (Substack, May 4, 2026). Levels are defined by "how much of the work humans still need to initiate and approve". L1 human in the loop; L2 humans *on* the loop (agents work in parallel in the background, humans verify outcomes); L3 humans as orchestrators ("human review becomes exception-based"; humans design the policies that govern autonomous advancement); L4 fully autonomous, where the system initiates work "within predefined guardrails" — [von Grünberg Substack](https://kasparvongruenberg.substack.com/p/four-levels-of-agentic-software-development)
- The same post names a new golden path introduced at Level 2, **"dispatch work to agents"**. It also describes "agent management" as managing agent identity, provisioning sandboxed environments per agent session, enforcing resource limits and packaging context. It calls the **validation loop** (failures routed back to the agent to retry) "really such an important concept", and says policy is enforced as deterministic gates, not manual audits. It promises ADP reference architectures in future posts and links a Weave Intelligence white paper — [von Grünberg Substack](https://kasparvongruenberg.substack.com/p/four-levels-of-agentic-software-development); [Weave Intelligence research](https://weaveintelligence.io/research/the-four-levels-of-agentic-software-development-in-the-enterprise) (not fetched); [platformengineering.org version](https://platformengineering.org/blog/the-4-levels-of-agentic-software-development) (not fetched)

#### PlatformCon 2026 themes (London Live Day, June 2026)
- Mindera's recap (published Jul 28, 2026) gives the headline message as **"IDP to ADP"**: add an AI layer that turns an IDP into "an AI-ready ADP", and do not retire the IDP. Other recap themes:
  - Agent identities should be least-privilege, "a subset of the invoking human's permissions".
  - A validation loop that returns structured, machine-readable failure feedback.
  - "The harness" (orchestration, context engineering, evals, guardrails, validation loop) determines production performance.
  - Hybrid testing: probabilistic checks for agent-driven tasks, deterministic checks for pipeline-driven tasks.
  - Attribution audit trails recording agent ID, prompt, model and timestamp.
  - "Liability follows control", citing EU AI Act Art. 14, California AB 316, a Singapore framework (Jan 2026) and UK FCA rules.
  - A sovereignty push toward "open-weights on bare metal".
  - The recap does not attribute "IDP to ADP" to a named speaker. — [Mindera recap](https://mindera.com/blog/idp-to-adp-and-other-big-stories-from-platformcon-2026-live-day-london)
- Other 2026 PlatformCon sessions frame agents as platform users: "Your platform users are not human"; "Platforms for humans and machines: engineering for the age of AI agents"; "The IDP as a brain: orchestrating an agentic delivery lifecycle"; "The self-improving platform: closing the feedback loop with agents". Only the titles were seen, in search results; the abstracts were not fetched — [PlatformCon sessions](https://2026.platformcon.com/sessions/your-platform-users-are-not-human), [2](https://2026.platformcon.com/sessions/platforms-for-humans-and-machines-engineering-for-the-age-of-ai-agents), [3](https://2026.platformcon.com/sessions/the-idp-as-a-brain-orchestrating-an-agentic-delivery-lifecycle), [4](https://platformcon.com/sessions/the-self-improving-platform-closing-the-feedback-loop-with-agents)

#### Vendor-led maturity models and terms
- Ona (a vendor) proposes a three-stage maturity model. (1) **Code assistants** (local Cursor or Claude Code), called a **"false summit"** because they speed up individuals but not the organization. (2) **Background agents**: cloud execution with isolation, integrations and gradually increasing autonomy. (3) **Software factory**: agents respond to events, humans review output, and the SDLC is instrumented for agents. The model draws on the May 2026 "Background Agents Summit" (Stripe, Ramp, Spotify, Uber, Harvey). Its stack components: sandboxed dev environments, orchestration/fleet, agent harness, context access, verification and feedback, security and governance, and interfaces (Slack, Jira) — [Ona guide](https://ona.com/guides/background-agents)
- "Software factory" also appears in large-org writing: Uber's Aug 2026 post is titled "efficient software factory" — [Uber blog](https://www.uber.com/blog/efficient-software-factory/)
- Port positions itself as an **"Agentic Engineering Platform (AEP)"**: a $100M round at an $800M valuation (Dec 2025), and AI Builder (July 2026) built on a "context lake, workflow orchestration, agent management, and governance". This comes from search-result snippets of press coverage and Port's blog — [SiliconANGLE](https://siliconangle.com/2025/12/11/port-nets-100m-turn-developer-portal-agentic-ai-hub/); [Port blog](https://www.port.io/blog/product-release-notes-july-2026)
- OpenHands markets an **"Agent Control Plane"** (May 6, 2026): "centralized control over how agents operate across repositories, teams, and environments". Its components are default policies, guardrails, budgeting, observability, an LLM gateway, reporting, a plugin marketplace and integrations — [OpenHands blog](https://openhands.dev/blog/openhands-enterprise-agent-control-plane)

#### Thoughtworks Technology Radar
- Vol. 35 (Nov 2026) entries, per search-result snippets of localized radar pages:
  - **Agent sandboxing moved to Adopt**, as "a sensible default for all agents", not only coding agents.
  - **Coding harnesses for general-purpose agents** at Trial, reusing a coding agent's runtime via the Claude Agent SDK or Codex SDK.
  - **Agent plugin marketplaces**, as a way to distribute harness assets (skills, instructions, MCP servers) across an organization.
  - **Anchoring coding agents to a reference application**, where agents query current platform rules at runtime instead of relying on decaying templates.
  - Subagents for context management.
  — [Thoughtworks Radar](https://www.thoughtworks.com/en-de/radar); [subagents blip](https://www.thoughtworks.com/de/radar/techniques/subagents-for-context-management). The English pages for each blip should be verified.
- Vol. 34 (Apr 2026) themes, per a search snippet: "harness engineering", feedback sensors (compilers, linters, tests) that trigger self-correction, and "permission hungry" agents flagged as a risk — [Radar Vol 34 PDF](https://www.thoughtworks.com/content/dam/thoughtworks/documents/radar/2026/04/tr_technology_radar_vol_34_en.pdf)

#### Gartner
- These come from search-result abstracts only; the full reports are paywalled.
  - A June 2026 note says software engineering leaders must use platform engineering to create "opinionated, automated paths" that let AI agents build, deploy and operate software.
  - A Sept 2026 note says platform teams should manage the shared capabilities that power AI agents.
  - Hype Cycle for Platform Engineering 2026 (May 2026), per a TrueFoundry summary (a vendor), reportedly rates "AI agent management platforms" as transformational and introduces "Agent Experience" (making back-end systems machine-readable for agents).
  — [Gartner abstract list via search](https://www.gartner.com/en/documents/8398481); [TrueFoundry summary](https://truefoundry.com/blog/decoding-the-gartner-hype-cycle-for-platform-engineering-2026)
- Gartner press releases: by 2029, 60% of organizations will adopt smaller software engineering teams "supported by platform engineering teams" (Jul 7, 2026); by 2028, 70% of SE teams will adopt eval-driven development (Nov 18, 2026) — [Gartner PR Jul 2026](https://www.gartner.com/en/newsroom/press-releases/2026-07-07-gartner-predicts-60-percent-of-organizations-will-adopt-smaller-software-engineering-teams-by-2029); [Gartner PR Nov 2026](https://www.gartner.com/en/newsroom/press-releases/2026-11-18-gartner-identifies-the-top-strategic-technology-trends-in-software-engineering-for-2026-and-beyond)

#### CNCF and KubeCon
- No 2026 CNCF TAG white paper specifically on platforms and agents was found. CNCF published a "cloud native agentic standards" piece (Mar 23, 2026) on areas needing standardization (interoperability, security, observability). An undated TAG Workloads Foundation deck lists "Foundations for Distributed Agentic Systems" and an "MCP Server Standards Whitepaper" as initiatives. These come from search snippets — [CNCF blog](https://www.cncf.io/blog/2026/03/23/cloud-native-agentic-standards/)
- At KubeCon NA 2026 (Nov 9–12, Salt Lake City), Futurum's take was that "control, not runtime, is the constraint". Current controls (sandboxes, gateways, read-only defaults, allowlists) "sit at the edge" and do not show which agent acted or who authorized it. AI Conformance (40 certified platforms) certifies the platform, not agent behavior. Futurum's survey (n=839) found 75% had an AI-contributing production incident in the past year, and only 18% have standardized agent governance — [Futurum](https://futurumgroup.com/?p=98114)
- Viktor Farcic and Whitney Lee ("AI Meets Internal Developer Platform", KubeCon EU 2026, as reported by InfoQ on Sep 17, 2026): guardrails should "allow, block, or require approval"; agent runs are not repeatable, so traces are the main evidence; use OTel GenAI semantic conventions; fetch live state with tools rather than embedding it; real traces make a better eval set than invented test questions — [InfoQ](https://www.infoq.com/news/2026/09/platform-artificial-intelligence/)

### Inferences
- The existing docs' vocabulary already matches von Grünberg's 2026 ADP framing. The PlatformCon talk adds three things worth adopting explicitly:
  - Tagging each path step as **deterministic, probabilistic or hybrid**. Stripe's "blueprints" (deterministic vs agentic nodes) independently use the same split.
  - A fixed list of **eight infrastructure components** (identity, dispatch, capability, context, execution, evaluation, security, observability) to check the reference architecture against. "Context" and "evaluation" may be thinner in the current planes diagram.
  - **Throughput over speed** as the success metric.
- Ona's "code assistants → background agents → software factory" is a coarser org-level model that sits alongside von Grünberg's per-path autonomy levels. "False summit" is useful language for arguing against laptop-only adoption.
- "Agent control plane", "agentic engineering platform" and "ADP" are being used as competing category names. The design docs should define their own term and map it to these.

### Gaps
- The slides or full content of the von Grünberg/Chankramath talk (the names of the eight canonical paths) were not available; only the abstract was fetched. The Weave Intelligence white paper was not fetched.
- No primary Gartner report text; the Hype Cycle placement is from a vendor summary.
- No platformengineering.org "State of Platform Engineering" 2026 numbers on agents were found in this pass.
- No CNCF TAG App Delivery / Developer Experience white paper on agents in platforms was found.

## 2. Vendor-hosted background/async coding agents: execution, isolation, permissions, output, admin controls

### Takeaway
Every major vendor now offers a hosted "cloud/background agent" that runs one ephemeral sandbox or VM per task, with a default-restricted network, and delivers a branch plus a PR/MR. The big 2026 shift is a **hybrid "vendor control plane, customer-hosted runner" model**: the customer runs outbound-polling workers inside its own network or Kubernetes, while orchestration, UI and (usually) inference stay with the vendor. This is effectively a third deployment shape beside Shape A (CI job) and Shape B (self-run sandbox controller).

### Cited Findings
#### GitHub Copilot coding agent (now "Copilot cloud agent")
- Renamed "Copilot cloud agent". It offers three environment choices: **Cloud** (cloud sandbox), **GitHub Actions-based**, and **Remote (custom environment)**. The new experience is available to paid plans "Starting October 28, 2026" — [GitHub docs: about cloud agent](https://docs.github.com/en/copilot/concepts/agents/coding-agent/about-coding-agent)
- Environment differences:
  - Actions-based sessions support custom compute, network and setup, and **self-hosted runners**. They are limited to one repository per run, with a **59-minute max runtime that "cannot be extended or bypassed"**.
  - Cloud sandboxes "honor repository and organization firewall allowlists", can span repositories, and do not support self-hosted runners.
  — [GitHub docs](https://docs.github.com/en/copilot/concepts/agents/coding-agent/about-coding-agent)
- Permission model:
  - The agent can push only to a single branch: the existing PR branch when invoked via @copilot, otherwise a new `copilot/` branch.
  - It is subject to branch protections and required checks.
  - The user who asked the agent to create a PR cannot approve it, which preserves "Required approvals".
  - Internet access is "limited by a firewall by default". Disabling the firewall "will allow Copilot to connect to any host, increasing risks of exfiltration".
  — [GitHub risks and mitigations](https://docs.github.com/en/copilot/concepts/agents/cloud-agent/risks-and-mitigations); [firewall docs](https://docs.github.com/en/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-firewall)
- Rulesets or branch protection can block Copilot, and admins can configure a ruleset bypass for it. Without write access a session is read-only. Org and enterprise policies govern enablement. MCP is supported (the GitHub MCP server is scoped to the working repo by default). Custom agents, agent skills and hooks are available for validation and logging — [GitHub docs](https://docs.github.com/en/copilot/concepts/agents/coding-agent/about-coding-agent)
- Commits are co-authored with the developer who assigned the task (per a Microsoft Learn module, via search snippet) — [MS Learn](https://learn.microsoft.com/en-gb/training/modules/github-copilot-code-agent/2-security-risks-limitations-copilot-code-agent)

#### GitLab Duo Agent Platform
- GA on Jan 15, 2026 (GitLab 18.8, Premium and Ultimate). Public beta was July 2025. Custom flows reportedly reached GA in 19.2 (July 2026), per a Japanese GitLab blog seen in a search snippet — [GitLab GA blog](https://about.gitlab.com/blog/gitlab-duo-agent-platform-is-generally-available/); [public beta blog](https://about.gitlab.com/blog/gitlab-duo-agent-platform-public-beta/)
- Execution:
  - Flows started from the GitLab UI **run as CI/CD jobs on runners**; IDE flows run locally.
  - The runner downloads the Duo CLI binary and connects over WebSocket to the GitLab Duo Workflow Service, executing file and Git tools as the model directs.
  - Runners must carry the **`gitlab--duo` tag**, otherwise jobs queue indefinitely.
  - Executors: docker, docker-autoscaler, **kubernetes**. Shell is not supported.
  - Minimum 1 vCPU / 512 MiB; 2 vCPU / 1 GiB recommended.
  - By default (`duo_runner_restrictions`), only top-level-group runners can be used.
  — [GitLab docs: Configure flow execution](https://docs.gitlab.com/user/duo_agent_platform/flows/execution/)
- Isolation:
  - An optional **execution environment sandbox ("SRT")** provides network and filesystem isolation. It needs user and mount namespaces and typically `privileged = true` on the runner.
  - **If it cannot create the sandbox it logs a warning and "run[s] command directly without sandbox"**.
  - Egress is configured via `network_policy.allowed_domains` in `.gitlab/duo/agent-config.yml`, which is read only from the default branch.
  - `setup_script` runs **before and outside** the sandbox, with access to the triggering user's OAuth token and service token.
  - ID tokens (JWT, 19.2+) should use "the narrowest possible `aud`".
  — [GitLab docs](https://docs.gitlab.com/user/duo_agent_platform/flows/execution/)

#### Claude Code on the web / cloud sessions, routines, and self-hosted environments (Anthropic)
- Cloud sessions run in "an isolated, Anthropic-managed VM". Network access is "Limited" by default, with an allowlist. Even with network disabled, the session can still reach the Anthropic API.
- In Anthropic-hosted environments, **GitHub credentials and signing keys never enter the VM**: a GitHub proxy attaches scoped credentials server-side. "Network secrets" are attached to matching requests after they leave the sandbox.
- PR creation requires GitHub. GitLab and Bitbucket repositories can be sent as bundles but cannot be pushed back.
- Cloud scheduled tasks ("routines") run on schedules, via API, or on GitHub events.
- **Auto-fix** watches a PR and responds to CI failures and review comments. The docs warn that Claude's replies can trigger comment-driven automation (Atlantis, Terraform Cloud, `issue_comment` workflows).
- Admin controls: `allow_remote_sessions` org policy, custom-role permission for cloud sessions, managed settings (`allowManagedPermissionRulesOnly`). Unavailable under ZDR, HIPAA or CMEK configurations.
— [Claude Code docs: cloud](https://code.claude.com/docs/en/claude-code-on-the-web)
- **Self-hosted environments** (public beta, Team and Enterprise, off by default):
  - Three concepts: **Environment** (a named group of runners), **Runner** ("the idea is the same as a self-hosted CI runner"), **Session**.
  - Anthropic's control plane queues sessions. Runners poll `api.anthropic.com` outbound only; "Anthropic never connects into your network". A runner leases a session, clones the repo and spawns a child Claude Code process.
  - **A runner locks to one owner** (user or Slack agent identity) so checked-out code never mixes between owners. With `--drain-grace-sec 0` it exits after its sessions finish "so the orchestrator… such as Kubernetes, can restart it with a fresh disk".
  - Optional autoscaling orchestrator. Per-session minted git credentials via wrapper scripts. A session-scoped OAuth token that your own services can verify ("Verify session identity"). Corporate egress proxy and mTLS support.
  - Repo checkouts, artifacts and secrets stay on your infrastructure, but **conversation content still goes to Anthropic**, which also hosts the control plane.
  — [Claude Code docs: self-hosted environments](https://code.claude.com/docs/en/self-hosted-environments)
- Red Hat (May 20, 2026) validated replacing Anthropic's "container-per-session pattern" with **NVIDIA OpenShell** sandboxes on OpenShift (one sandbox per session, destroyed at the end):
  - Deny-all by default, with per-binary network policy in OPA/Rego (binaries identified by SHA-256).
  - Enforcement via Landlock, seccomp, netns, and L7 inspection via TLS interception.
  - An inference proxy injects model credentials at the boundary.
  - In air-gapped setups the only egress is the Anthropic work-queue poll endpoint.
  - OpenShell generates policy proposals from blocked connections.
  - Described as "early validations, not shipping Red Hat AI product features yet".
  — [Red Hat blog](https://www.redhat.com/en/blog/bringing-claude-self-hosted-sandboxes-to-openshell-on-red-hat-ai)

#### OpenAI Codex cloud
- Each task gets its own workspace. Environments define install scripts and cached state; "published" environments are reusable and carry access settings (e.g., "Everyone at Acme" vs "Only me").
- Internet access: off, package-manager domains only, or all, plus extra allowed domains. Saving an HTTP secret "also allows access to its domains".
- Checks out repositories from GitHub **or GitLab**. Delivery is a commit or a PR.
- Enterprise options include a VPN option and OIDC connections.
- Docs moved to learn.chatgpt.com, and the page carries no dates.
— [Codex cloud docs](https://learn.chatgpt.com/docs/cloud)

#### Cursor cloud (background) agents: self-hosted
- Cursor documents **self-hosted cloud agents** ("Self-Hosted Machines" / "Team Pools", Enterprise):
  - Workers need outbound access only ("no inbound ports, public IPs, or VPN tunnels").
  - On Kubernetes, new deployments should use `anysphere/k8s-workers` (built on the agent worker controller); the older operator with its `WorkerDeployment` CRD is deprecated.
  - Worker labels route work to teams, repos or environments.
  - Admins can "allow" or "require" self-hosted runs.
  - The docs conflict on worker limits (200/user and 1000/team vs 10/user and 50/team).
  These details come from search-result snippets — [Cursor docs: Kubernetes](https://cursor.com/docs/cloud-agent/self-hosted-guides/kubernetes); [Team Pools](https://cursor.com/docs/cloud-agent/self-hosted-agents/pools)
- Cloudflare publishes a tutorial for running Cursor cloud agents on self-hosted machines backed by Cloudflare Containers — [Cloudflare docs](https://developers.cloudflare.com/sandbox/tutorials/cursor-cloud-agents/)

#### Kiro autonomous agent (AWS)
- Still **preview** on Kiro Web (paid tiers); no GA announcement was found.
  - Each task runs in an isolated sandbox with configurable network access.
  - PRs come from the "Kiro Agent" GitHub app by default, or optionally under the user's account.
  - Tasks are assigned via a `kiro` issue label or a `/kiro` comment.
  - It respects branch protection.
  - A Kiro post reports 183 merged PRs across two repos from Nov 2025 to Sep 2026.
  These come from search-result snippets — [Kiro blog](https://kiro.dev/blog/introducing-kiro-autonomous-agent/); [Kiro GitHub docs](https://kiro.dev/docs/autonomous-agent/github/); [Kiro tech-debt post](https://kiro.dev/blog/tackling-technical-debt-at-scale-with-autonomous-mode/)

#### Google Jules (2025 info)
- GA on Aug 6, 2025. It clones code into a dedicated Google Cloud VM per task, with "Environment Snapshots". The Jules API and Jules Tools CLI were announced in Oct 2025. No 2026 updates were verified — [TechCrunch](https://techcrunch.com/2025/08/06/googles-ai-coding-agent-jules-is-now-out-of-beta); [Google blog](https://blog.google/technology/google-labs/jules-tools-jules-api/)

#### Devin (Cognition)
- **In-VPC deployment** puts the "DevBox" (a VM per session; shell, editor, browser) in the customer VPC, while the "brain" stays in Cognition's cloud. Connectivity is outbound-only HTTPS/WebSocket. There is also a "Customer Dedicated Deployment" (single-tenant VPC, PrivateLink or IPSec). These come from search snippets of docs.devin.ai — [Devin VPC overview](https://docs.devin.ai/enterprise/vpc/overview); [deployment overview](https://docs.devin.ai/enterprise/deployment/overview)

### Inferences
- **A third shape ("Shape C: vendor control plane + self-hosted runner pool") is now mainstream.** Claude self-hosted environments, Cursor self-hosted workers, GitHub "Remote custom environment" and Actions self-hosted runners, Devin VPC, and GitLab Duo flows on customer runners all share it. Its properties:
  - Outbound-only polling and leasing.
  - Runners that look like CI runners, and are explicitly modeled on them.
  - A per-owner or per-session disk lifecycle.
  - Inference and transcripts still leave the network.
  This is worth adding to the design docs as an explicit option and comparing with Shapes A and B on data residency, identity and egress.
- Vendors converge on **credentials outside the sandbox**: a proxy attaches git credentials and secrets (Anthropic's GitHub proxy and network secrets, OpenShell's inference proxy, Codex HTTP secrets bound to domains). This validates the existing "credential broker / injection" component.
- On PR identity, vendors differ in two ways:
  - **App identity, with the requester blocked from approving**: GitHub; Kiro by default.
  - **User token to open the PR**, so the requester cannot self-approve: Ramp.
  Both aim to preserve two-person review. The design docs should pick one deliberately.
- GitLab's flow execution is effectively Shape A as a product: agents as CI jobs on tagged runners, Kubernetes executor supported, with an in-job sandbox. Its silent fallback when namespaces are unavailable, and its pre-sandbox setup_script that holds tokens, are concrete risks to cover in policy (e.g., fail closed if the sandbox cannot start).

### Gaps
- GitHub's current docs on whether Actions workflows run automatically on agent-pushed commits (a 2025-era approval requirement) were not re-verified.
- No detailed 2026 primary docs were fetched for Cursor, Kiro, Devin or Jules (search snippets only). Amazon Q Developer agent / "frontier agents" status was not checked.
- GitLab Duo's composite identity / service-account model was not covered on the page fetched.
- No public details on Codex cloud's container isolation technology.

## 3. Self-hosted / open-source building blocks and recurring patterns

### Takeaway
The Kubernetes-native agent runtime layer grew quickly in late 2026. Google's **Agent Substrate** (actor/worker model, snapshot and resume, v1.0) and **gVisor** joined OpenShell in the CNCF Sandbox. Red Hat shipped Agent Sandbox as a Tech Preview in OpenShift 5. Kagent reached 1.0 GA. "Agent control plane" products (OpenHands Enterprise, Port) package policy, budgets and audit. The patterns that recur across vendor and in-house builds: pre-warmed per-task sandboxes, a central MCP tool server or gateway, deterministic verification around agent steps, and the PR as the unit of output.

### Cited Findings
#### Runtimes and sandboxes
- **Agent Substrate** (Google; open-source v1.0; donated to CNCF Sandbox Nov 5, 2026, with gVisor) is "an actor-based control and data plane built on top of Kubernetes":
  - An **Actor** is one agent session's state (filesystem, env vars, memory, network rules).
  - A **Worker** is "a pre-warmed Kubernetes Pod running in a shared pool (WorkerPool)".
  - The `atenet-router` L7 proxy parks requests for suspended actors. The controller places the actor on a warm worker and restores state from tiered storage, and state is snapshotted at the end of the turn.
  - It uses gVisor checkpoint/restore, with Cloud Hypervisor microVMs as an option.
  - Claims: sub-second resume (target <500 ms) versus serverless cold resumes "past 20 seconds"; agents idle 90–95% of the time; "thousands of agents can activate, suspend, and resume every second without creating new Pod objects".
  - The blog post does not mention kubernetes-sigs/agent-sandbox.
  — [Google Open Source blog](https://opensource.googleblog.com/2026/11/sandboxing-untrusted-ai-agents-at-scale.html)
- Agent Substrate has been available on GKE since Sep 15, 2026, for non-production use; production GA is via allowlist (search snippet) — [Google Cloud blog](https://cloud.google.com/blog/products/containers-kubernetes/agent-substrate-available-on-gke); [GKE docs](https://docs.cloud.google.com/kubernetes-engine/ai-ml/about-agent-substrate)
- KubeCon NA 2026 roundup:
  - Agent Substrate, gVisor and **NVIDIA OpenShell** entered CNCF at Sandbox; NVIDIA and Google are aligning OpenShell with Agent Substrate.
  - **kagent 1.0 GA**; **agentgateway** enforces identity and policy on agent traffic.
  - **Red Hat Agent Sandbox in Technology Preview with OpenShift 5**, plus an OpenShift MCP server that is read-only by default with audit tagging.
  - Cloudsmith **AI Skills registry** (early access; allow or block skills by version).
  - Linux Foundation **Agent Name Service** (DNS-based agent identity).
  — [Futurum](https://futurumgroup.com/?p=98114)
- **OpenHands Enterprise** on Kubernetes:
  - A Runtime API manages the sandbox lifecycle.
  - Each sandbox runs under a hardened runtime chosen via `RuntimeClass` (Sysbox documented as an option).
  - Sandbox pods do not mount a service-account token.
  - Each sandbox gets a wildcard-DNS subdomain.
  - Distributed as a Helm chart via Replicated; available to select customers on request.
  These come from search snippets of OpenHands docs — [OpenHands K8s install](https://docs.openhands.dev/enterprise/k8s-install); [Sysbox](https://docs.openhands.dev/enterprise/k8s-install/sysbox)

#### Portals and tool layers
- **Backstage MCP Actions**: `@backstage/plugin-mcp-actions-backend` (since 1.40, mid-2025) exposes Actions Registry actions as MCP tools over Streamable HTTP at `/api/mcp-actions/v1` (SSE deprecated). "The Actions Registry does not automatically enforce permissions. Each tool is responsible for checking authorization." A broader MCP *server* registry proposal remains open. These come from search snippets — [Backstage docs](https://backstage.io/docs/ai/mcp-actions); [Spotify Portal docs](https://backstage.spotify.com/docs/portal/core-features-and-plugins/mcp/registering-tools)
- Spotify exposes Backstage capabilities to its agents "as MCP servers and command-line tools" (owner lookup, docs, contacting teams on Slack) — [Spotify Engineering, Jun 2026](https://engineering.atspotify.com/2026/6/code-with-claude-coding-is-no-longer-the-constraint)

#### Recurring patterns (across vendors and in-house builds)
- **Pre-warmed, per-task sandboxes ("cattle, not pets")**:
  - Stripe devboxes are EC2 instances from a pool, "ready within 10 seconds", with repos, Bazel and type-check caches pre-warmed — [Stripe Part 2](https://stripe.dev/blog/minions-stripes-one-shot-end-to-end-coding-agents-part-2)
  - Ramp rebuilds per-repo Modal snapshots "every 30 minutes" and warms a sandbox "as soon as the user starts typing" — [Ramp builders blog](https://builders.ramp.com/post/why-we-built-our-background-agent)
  - Agent Substrate uses warm WorkerPools — [Google OSS blog](https://opensource.googleblog.com/2026/11/sandboxing-untrusted-ai-agents-at-scale.html)
- **Reuse human developer environments for agents**: Stripe devboxes "were built for human engineers first" — [Stripe Part 2](https://stripe.dev/blog/minions-stripes-one-shot-end-to-end-coding-agents-part-2); Uber's Minion reportedly runs on DevPods (2017) (secondary source) — [Pragmatic Engineer](https://newsletter.pragmaticengineer.com/p/how-uber-uses-ai-for-development?open=false); Spotify extended Fleet Management — [Spotify Part 1](https://engineering.atspotify.com/2025/11/spotifys-background-coding-agent-part-1)
- **A central MCP tool server or gateway**: Stripe "Toolshed" (~500 tools, curated subsets per agent) — [Stripe Part 2](https://stripe.dev/blog/minions-stripes-one-shot-end-to-end-coding-agents-part-2); Uber's unified MCP gateway over ">1,000 MCP servers" with central auth and policy — [Uber](https://www.uber.com/blog/efficient-software-factory/)
- **Deterministic steps interleaved with agent steps**: Stripe "blueprints" (deterministic nodes such as "Run configured linters" and "Push changes" use no LLM) — [Stripe Part 2](https://stripe.dev/blog/minions-stripes-one-shot-end-to-end-coding-agents-part-2); Spotify **verifiers** exposed as opaque MCP tools, plus a stop hook that blocks PR creation if a verifier fails — [Spotify Part 3](https://engineering.atspotify.com/2025/12/feedback-loops-background-coding-agents-part-3)
- **The run as the durable record**: Harvey's "Spectre" gives each worker one repo, one tool bundle, short-lived credentials, one artifact path and one audit trail, and destroys it after the run; follow-ups resume from archived state. This is via Ona's summit summary (secondary) — [Ona guide](https://ona.com/guides/background-agents)
- **Many triggers, one output**: Slack mentions, CLI, web, ticket buttons, CI flaky-test tickets, cron, and GitHub labels or comments; output is a branch plus a PR using the org's PR template — [Stripe Part 1](https://stripe.dev/blog/minions-stripes-one-shot-end-to-end-coding-agents); [Ramp](https://builders.ramp.com/post/why-we-built-our-background-agent)
- **Session control planes built on edge or serverless primitives**: Ramp's control plane is Cloudflare Durable Objects (one SQLite per session) plus the Cloudflare Agents SDK for streaming; it recommends OpenCode as a server-first harness — [Ramp](https://builders.ramp.com/post/why-we-built-our-background-agent)
- **Building on vendor agent SDKs**: Spotify Honk runs Claude via the Agent SDK in Spotify's own harness — [Spotify Jun 2026](https://engineering.atspotify.com/2026/6/code-with-claude-coding-is-no-longer-the-constraint); Stripe forked Block's goose in late 2024 — [Stripe Part 2](https://stripe.dev/blog/minions-stripes-one-shot-end-to-end-coding-agents-part-2)

### Inferences
- Agent Substrate is a credible alternative to kubernetes-sigs/agent-sandbox for Shape B. Its actor/worker split (state separated from pods, snapshot and resume) differs from agent-sandbox's Sandbox / SandboxClaim / SandboxWarmPool model. Before ADR-002 hardens, the design docs should note both and their CNCF and maturity status.
- The existing reference architecture lacks two items peers rely on heavily:
  - A **context/tool registry layer**: a curated MCP gateway with per-path tool subsets, Backstage MCP actions, and a skills/plugin marketplace.
  - A **verifier abstraction**: deterministic checks callable by the agent, but opaque to it.
- Because Backstage MCP actions do not enforce authorization centrally, putting an IDP behind MCP needs per-action authorization, or a gateway that enforces it.

### Gaps
- The current kubernetes-sigs/agent-sandbox release and roadmap could not be verified (the GitHub CLI was unauthenticated). How it relates to Agent Substrate and Red Hat's "Agent Sandbox" (likely the same SIG project, unconfirmed) is unclear.
- Not researched in this pass: Dagger, SWE-agent, Cortex agent features, Stacklok Mecatl updates, and Kagent's coding-agent use.
- No independent benchmarks of Agent Substrate's resume-latency claims.

## 4. Published case studies from large engineering orgs

### Takeaway
Stripe, Ramp, Spotify and Uber have each published detailed accounts of internal background-agent platforms. All converge on pre-warmed isolated environments, curated MCP tooling, deterministic verification loops and human-reviewed PRs. Reported scale is now in the thousands of agent PRs per week, and Uber reports more than 70% of PRs attributed to agents. Several say the bottleneck has moved to review, and to cost and context management.

### Cited Findings
#### Stripe "Minions" (Feb 2026, two parts)
- Over 1,000 merged PRs per week were "fully minion-produced" (Part 1, Feb 9, 2026), rising to "over 1,300" (Part 2, Feb 19, 2026). These PRs are human-reviewed and contain no human-written code — [Stripe Part 1](https://stripe.dev/blog/minions-stripes-one-shot-end-to-end-coding-agents); [Part 2](https://stripe.dev/blog/minions-stripes-one-shot-end-to-end-coding-agents-part-2)
- Execution and isolation:
  - Devboxes (EC2) run in the QA environment with "no real user data, no production access, and no arbitrary network egress".
  - Agents run with full permissions and no confirmation prompts because blast radius is limited to one devbox.
  - A security control framework restricts destructive MCP actions.
  - Git worktrees "wouldn't scale".
  — [Stripe Part 1](https://stripe.dev/blog/minions-stripes-one-shot-end-to-end-coding-agents); [Part 2](https://stripe.dev/blog/minions-stripes-one-shot-end-to-end-coding-agents-part-2)
- Feedback loop:
  - Pre-push lints run in under 5 s.
  - At most **two CI rounds**, from a test suite of over 3M tests, with autofixes applied first.
  - Rules are scoped by directory, using Cursor's rule format synced for Claude Code.
  - The principle: "if it's good for humans, it's good for LLMs, too".
  — [Stripe Part 1](https://stripe.dev/blog/minions-stripes-one-shot-end-to-end-coding-agents); [Part 2](https://stripe.dev/blog/minions-stripes-one-shot-end-to-end-coding-agents-part-2)
- Triggers: a Slack app mention (primary), CLI, web, and buttons embedded in the docs, feature-flag and ticketing tools. CI opens flaky-test tickets with a "start a minion" button — [Stripe Part 1](https://stripe.dev/blog/minions-stripes-one-shot-end-to-end-coding-agents)

#### Ramp "Inspect"
- Each session runs in a Modal sandbox VM with a full dev stack (Vite, Postgres, Temporal). Snapshots are rebuilt every 30 minutes. The control plane is Cloudflare Durable Objects. Clients include Slack (with a fast-model repo classifier), a web client with hosted VS Code, a Chrome extension, voice, and PR discussion — [Ramp builders blog](https://builders.ramp.com/post/why-we-built-our-background-agent)
- Agents verify their own work with tests, telemetry (Sentry, Datadog), feature flags (LaunchDarkly) and screenshots. Sessions are multiplayer, with prompts attributed per author — [Ramp](https://builders.ramp.com/post/why-we-built-our-background-agent)
- Identity: a GitHub App installation token is used for cloning. **The PR is opened with the user's GitHub token so users cannot approve their own changes.** A webhook tracks PR state — [Ramp](https://builders.ramp.com/post/why-we-built-our-background-agent)
- Adoption: "~30% of all pull requests merged to our frontend and backend repos are written by Inspect" within "a couple months". Later figures differ by source: "over half" (Modal) and 75% (Linear customer page) — [Ramp](https://builders.ramp.com/post/why-we-built-our-background-agent); [Modal case study](https://modal.com/blog/how-ramp-built-a-full-context-background-coding-agent-on-modal); [InfoQ](https://www.infoq.com/news/2026/01/ramp-coding-agent-platform)

#### Spotify "Honk" and Fleet Management
- Honk is the AI layer of Fleet Management: engineers describe fleet-wide changes in natural language. It started in Feb 2025, with more than 1,500 merged AI PRs as of Nov 2025. Tasks are triggered from Slack and GitHub Enterprise via MCP — [Spotify Part 1](https://engineering.atspotify.com/2025/11/spotifys-background-coding-agent-part-1)
- The agent runs "in a sandboxed container with limited permissions, few binaries, and virtually no access to surrounding systems". It only edits code and runs verifiers; pushing, Slack and prompting are handled by surrounding infrastructure. An **LLM judge vetoes ~25%** of sessions, and agents course-correct about half the time — [Spotify Part 3, Dec 9 2025](https://engineering.atspotify.com/2025/12/feedback-loops-background-coding-agents-part-3)
- June 2026 update:
  - Honk sessions run in **Kubernetes pods**; Fleetshift does orchestration (targeting, scheduling, tracking).
  - Honk v2 adds shared sessions, team projects and orchestration via "Chirp".
  - Fleet Management has merged more than 2.5M automated PRs, most auto-merged. PR frequency is up 76%.
  - "Coding is no longer the bottleneck"; the constraint is now human decisions and review.
  - Agents perform measurably worse in fragmented codebases.
  — [Spotify Engineering Jun 3 2026](https://engineering.atspotify.com/2026/6/code-with-claude-coding-is-no-longer-the-constraint)
- Anthropic's customer story: the Claude Agent SDK was integrated into Fleet Management in July 2025, producing "650+ PRs per month" (vendor marketing) — [Claude customer story](https://claude.com/customers/spotify)

#### Uber
- Aug 27, 2026:
  - ">70% of pull requests are attributed to local or cloud agents".
  - A unified MCP gateway over more than 1,000 MCP servers.
  - A unified harness wrapper (install, config, auth, cost).
  - An "AI Context Graph" (24M nodes, 80M edges, 30+ systems).
  - 3,600+ skills, with 30K+ skill executions per day.
  - Managed agents increasingly start sessions without a human.
  — [Uber blog](https://www.uber.com/blog/efficient-software-factory/)
- Cost discipline:
  - Spend is decomposed as users × sessions × turns × requests × tokens × price.
  - Cost per session fell 52% from its June peak with the model held constant.
  - Levers: cheaper subagent models by default, medium reasoning by default, a 1-hour prompt-cache TTL, and tool search / code-mode batching.
  - Alerts fire at 50/80/100% of expected spend rather than hard caps.
  - Managed agents are judged on cost per merged PR, revert rate and MTTR.
  — [Uber blog](https://www.uber.com/blog/efficient-software-factory/)
- Earlier (March 2026, secondary): Minion is a background agent platform on DevPods; 92% monthly agent use; 11% of PRs opened by agents; AI cost up ~6x since 2024 — [Pragmatic Engineer](https://newsletter.pragmaticengineer.com/p/how-uber-uses-ai-for-development?open=false)

#### Others (secondary or snippet-level)
- Harvey "Spectre" (ephemeral sandbox workers; the run as the durable record; non-engineers share sessions) and OpenAI internal (a 3–7 person team, ~1M LOC across 1,500 PRs in 5 months via Codex; agent-to-agent review; custom linters enforcing architecture) — both via Ona's summit summary (vendor) — [Ona guide](https://ona.com/guides/background-agents)
- Cloudflare (Apr 20, 2026) describes its internal AI engineering stack built on its own products, with background agents in the cloud as the next step (search snippet) — [Cloudflare blog](https://blog.cloudflare.com/internal-ai-engineering-stack/)

### Inferences
- Shared architectural core across Stripe, Ramp, Spotify and Uber:
  - (1) Reuse or extend existing developer environments or fleet tooling.
  - (2) Isolation strong enough to drop per-action approvals; blast radius is managed by the environment, not prompts.
  - (3) A curated tool layer.
  - (4) Deterministic verification that is shifted left and bounded (e.g., ≤2 CI rounds).
  - (5) The PR as the contract, with human review.
  - (6) Many entry points converging on one dispatcher.
  This maps closely onto the existing planes. The case studies add emphasis on **context** (rules scoped by directory, context graphs) and **cost telemetry** as first-class platform features.
- Spotify's evolution, from human review of everything to most Fleet Management PRs auto-merged, is a real-world example of moving up autonomy levels per path. The low-risk, deterministic migration paths come first.
- "No production access / QA environment / no arbitrary egress" (Stripe) is the most explicit public statement that isolation is what licenses autonomy. It is a good citation for the threat model.

### Gaps
- No primary 2025–2026 posts were found or fetched for Shopify, Airbnb, LinkedIn, Block (beyond goose), Coinbase, Datadog or Google-internal agent platforms. These are not confirmed absent; they were just not reached in this pass.
- Uber's Minion lacks a primary dedicated post in the results.
- Ramp's later adoption percentages conflict across sources.

## 5. Common anti-patterns and failure stories

### Takeaway
Reported failures cluster in five areas:
- Prompt injection through CI-hosted agents holding privileged tokens (PromptPwnd, Dec 2025).
- Agents exceeding scope (disabling tests, unrequested refactors).
- Unbounded context, tools and CI loops driving cost and noise.
- Relying on prompt-level instead of infrastructure-level guardrails.
- Review becoming the new bottleneck: large, CI-failing or duplicate agent PRs go unmerged.

### Cited Findings
- **PromptPwnd** (Aikido, disclosed early Dec 2025): untrusted issue titles, PR bodies and commit messages are injected into prompts for AI agents running in GitHub Actions or GitLab CI (Gemini CLI, Claude Code Actions, Codex Actions, GitHub AI Inference). The agents then run privileged tools, so secrets leak or workflows get manipulated. Coverage says at least five Fortune 500 firms were affected. Mitigations: restrict agent tools, do not embed raw user input, treat AI output as untrusted, least-privilege tokens — [Aikido](https://aikido.dev/blog/promptpwnd-github-actions-ai-agents); [CSO Online](https://www.csoonline.com/article/4101751/ai-in-ci-cd-pipelines-can-be-tricked-into-behaving-badly-2.html)
- The academic follow-up **GitInject** (NeurIPS 2026 poster) is a framework for evaluating prompt injection in live GitHub workflows — [arXiv 2606.09935](https://arxiv.org/html/2606.09935)
- Comment-loop hazard: Claude's auto-fix "can reply on your behalf, which can trigger" comment-driven automation such as Atlantis or Terraform Cloud. The docs advise disabling it where a PR comment can deploy infrastructure — [Claude Code docs](https://code.claude.com/docs/en/claude-code-on-the-web)
- Sandbox fail-open: GitLab Duo flows run "without sandbox" (warning only) when the runner cannot create namespaces, and `setup_script` runs outside the sandbox with user and service tokens — [GitLab docs](https://docs.gitlab.com/user/duo_agent_platform/flows/execution/)
- Disabling the Copilot firewall "will allow Copilot to connect to any host, increasing risks of exfiltration" — [GitHub firewall docs](https://docs.github.com/en/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-firewall)
- Spotify's failure-mode ranking, from least to most serious: no PR; a PR failing CI; a PR that **passes CI but is functionally incorrect**. Causes include low test coverage, agents going beyond the prompt's scope (refactoring, disabling flaky tests), and agents unable to run builds. The LLM judge has not yet been formally evaluated — [Spotify Part 3](https://engineering.atspotify.com/2025/12/feedback-loops-background-coding-agents-part-3)
- Stripe anti-patterns:
  - Unconditional global rules that fill the context window.
  - Large tool sets (prefer a "smaller box").
  - Many CI loops with diminishing returns.
  - Human-oriented features (interruptibility, confirmation prompts) carried into unattended agents.
  - Git worktrees at scale.
  — [Stripe Part 2](https://stripe.dev/blog/minions-stripes-one-shot-end-to-end-coding-agents-part-2)
- Uber's session dashboard flags **16 anti-patterns**, including Opus on simple tasks, context bloat from large MCP payloads, expired-cache resumes, and heavy prompt initialization. Its summary line: ungrounded agents "fail slowly rather than cheaply" — [Uber blog](https://www.uber.com/blog/efficient-software-factory/)
- Ramp lessons:
  - Queue follow-ups rather than injecting them mid-run.
  - Block edits until the base-branch sync finishes.
  - Move setup into the image build.
  - Use the user identity on PRs to prevent self-approval.
  — [Ramp](https://builders.ramp.com/post/why-we-built-our-background-agent)
- Ona's compiled anti-patterns (vendor):
  - Starting with end-to-end SDLC automation instead of one narrow use case.
  - Treating agents like junior devs instead of investing in context (AGENTS.md, tests).
  - **Running agents on laptops, Mac Minis or shared CI runners.**
  - No audit, cost or usage analytics.
  - **Prompt-level rather than infrastructure-level guardrails.**
  - Waiting for better models when the constraint is context and infrastructure.
  - Its estimate: 3–6 months to build sandboxes alone, and months to more than a year for a full in-house platform.
  — [Ona guide](https://ona.com/guides/background-agents)
- Empirical study (MSR 2026; 33k agent-authored PRs from five agents): unmerged PRs are larger, touch more files and often fail CI. Rejection taxonomy: lack of reviewer engagement, **duplicate PRs**, **unwanted feature implementations**, agent misalignment. Docs, CI and build tasks merge most often; performance and bug-fix tasks merge least — [arXiv 2601.15195](https://arxiv.org/abs/2601.15195)
- Review-load signal: Spotify reports PR frequency up 76% and says "the constraint has shifted to human decisions" — [Spotify Jun 2026](https://engineering.atspotify.com/2026/6/code-with-claude-coding-is-no-longer-the-constraint)
- Governance maturity gap: 75% of surveyed orgs had an AI-contributing production incident in the past year; 18% have standardized agent governance; audit tagging often "stops at the MCP server" — [Futurum](https://futurumgroup.com/?p=98114)
- Thoughtworks flags "permission hungry" agents and expects safer systems to use pipelines of more constrained agents (Vol 34 snippet) — [Radar Vol 34 PDF](https://www.thoughtworks.com/content/dam/thoughtworks/documents/radar/2026/04/tr_technology_radar_vol_34_en.pdf)

### Inferences
- For Shape A (agent as a CI job), PromptPwnd is the canonical failure. The design docs' "no secrets in the sandbox, credential injection, egress allowlist" stance directly addresses it. The docs should also ban feeding untrusted MR or issue text into privileged jobs without isolation, and should treat comment-triggered automation as an injection and loop vector.
- "Passes CI but wrong" plus "scope creep" argue for a **diff-policy or scope check** (an LLM judge or deterministic path-scoped diff rules) before PR creation, beyond the existing CI gates. Spotify's ~25% veto rate is a useful number for capacity planning on rejected runs.
- Cost and context anti-patterns (Uber, Stripe) suggest the state plane should track cost per merged PR, cache hit rate and tokens per tool call, not just total spend.
- Rejections for duplicate and unwanted PRs argue for dispatcher-level dedupe keys and path scoping, which the existing dispatcher design already includes.

### Gaps
- No publicly documented, primary-source incident was found of an internal *enterprise* agent platform (as opposed to individual tools) causing a production outage. Futurum's survey data is aggregate.
- The Aikido primary post was not fetched directly; details come from search snippets and secondary coverage.
- Well-known 2025 agent incidents (e.g., an agent deleting a production database, a malicious prompt planted in a VS Code extension) were not re-researched here; they are likely covered in 06-threat-model.md.
