Here is the complete, ultra-detailed master document following that exact flow—no slide formatting instructions, no outside author/vendor fluff, just the raw, exhaustive operational and engineering content ready for you to use or drop straight into Claude.

---

# MASTER BLUEPRINT: END-TO-END AGENT LIFECYCLE, TWO-BAR CERTIFICATION FRAMEWORK, AND OPEN ORGANIZATIONAL DECISIONS

## 1. CORE PERSPECTIVE: HOW OUR AGENTS WORK & WHY TWO BARS EXIST

### 1.1 The Anatomy of a Domain Agent (SOPs $\rightarrow$ Skills $\rightarrow$ Tools)
We are not building open-ended chatbots. We are building **Domain Agents** (e.g., *Eligibility Pre-Check Agent, Denial Management Agent, Underpayments Agent*) that systematically replace human workflows across Healthcare RCM, Supply Chain, and Network Strategy.
* **One Domain Agent = Multiple Workflows (Skills):** Rather than spinning up dozens of disconnected micro-agents, a single Domain Agent houses multiple **Skills**, where each Skill maps to a specific hospital Standard Operating Procedure (**SOP**)—for example, inside the *Denial Management Agent*, one Skill handles *CO-16 Missing Information Denials*, another handles *CO-197 Prior Authorization Denials*, and another handles *Timely Filing Appeals*.
* **Deterministic + LLM Execution Inside Every Skill:** Every Skill combines **deterministic execution** (SQL/Redshift queries, 270/271 and 835/837 EDI parsing, fee schedule math, timely-filing calculators, exact business rule engines) with **LLM reasoning** (routing to the right Skill, extracting clinical entities from unstructured chart notes, interpreting payer policies, drafting appeal letters).
* **The Runtime Stack:** All agents are registered and executed inside **Agent Foundry** (running on Langflow or serverless AWS Bedrock AgentCore), maintain durable workflow state and canonical schemas in **Agent OS / RCM OS** (ODS data model + Neo4j AuraDB / Cedar GraphRAG ontology), surface human-in-the-loop actions in **Agent Desk** (T1–T4 dynamic A2UI interfaces or **Lowdefy** config apps), and stream telemetry through **Langfuse OpenTelemetry (OTel)**.

### 1.2 Commercial Delivery vs. Product (Two Rhythms, Two Bars)
Our organization operates on two distinct rhythms that cannot be mixed without stalling growth:
1. **Commercial Delivery (FDEs, Customer Success, X-Ops):** Revenue-focused, driven by urgent client timelines and project milestones.
2. **Product (Domain Agents Team, Domain Products, Domain Platform):** Release-cycle driven, focused on multi-client scalability, reusable assets, and software gross margins.

Because of these two rhythms, forcing a single heavy governance gate on every client pilot chokes Commercial Delivery, while letting raw client builds go to other hospitals without hardening destroys Product scalability. Therefore, our perspective establishes **Two Distinct Bars** (each split into **Functional Domain Checks** and **Technical Engineering Checks**):

* **BAR 1: The FDE Minimum Gate *(Proposed Name: "Client-Live / Tenant-Safe Gate")***
  * **Purpose:** The mandatory bare-minimum safety, accuracy, and isolation bar an FDE build must pass before running live at **Client #1**—even if the client is happy with a rough prototype.
  * **Focus:** Solves Client #1’s problem accurately ($\ge 85\%$), zero clinical/financial hallucinations, strict PHI protection (Prompt Surface A & Tool Output Surface B), AWS Secrets Manager, least-privilege IAM, cross-tenant (CCT) isolation, Day-1 Incident Playbook for Agent Ops, and a **logged backlog of every client-specific hard-coded shortcut**.
* **BAR 2: "Hardened & Certified" *(The Agent Foundry "Blue Checkmark")***
  * **Purpose:** Our internal "Superset Blue Checkmark" stamp of quality indicating that we stand behind this agent for reuse across **Clients #2, #3, #4, and #10**.
  * **Focus:** All Client #1 hard-coded payer/schema/prompt logic is stripped out and parameterized against **RCM OS / Agent OS**; evaluations are expanded across multiple client data contexts with calibrated judges and 5-run stability (`pass^5`); tokenomics are optimized via prompt caching, context compaction, and smaller/open-weight model routing; full enterprise load, batch (2,500 records), soak (30-min), and parallel multi-tenant EKS concurrency tests pass; and reusable tools are harvested to the **Domain Platform**.

---

## 2. THE END-TO-END LIFECYCLE (STEP-BY-STEP FLOW, ARTIFACTS & HANDOFFS)

```mermaid
flowchart TB
    S1["STEP 1: Client Discovery, SOP Intake & Safety Filter<br/>(Client Consulting Teams -> Pre-Sales FDE + Data Ops)"] --> S2["STEP 2: Solution Design, Skill Mapping & Production Pilot<br/>(Senior Pre-Sales FDE + Post-Sales FDE + Domain SME)"]
    S2 --> S3["STEP 3: Client #1 Buildout & Bar 1: FDE Minimum Gate<br/>(Junior Post-Sales FDE + Agent Ops + Compliance)"]
    S3 --> S4["STEP 4: The Structured Handoff & Backlog Transfer<br/>(Post-Sales FDE -> Domain Agents Team)"]
    S4 --> S5["STEP 5: Multi-Client Hardening & Bar 2: Foundry Certification<br/>(Domain Agents Team + Domain Product / Platform)"]
    S3 --> S6["STEP 6: Daily SaaS Operations, Control Tower & Iteration<br/>(X-Ops: Agent Ops + Data Ops + Knowledge Ops + Customer Success)"]
    S5 --> S6
```

---

### STEP 1: Client Discovery, SOP Gathering & The "Should We Build This?" Filter
* **Teams Involved:** Client Account / Consulting Teams $\rightarrow$ **Senior (Pre-Sales) FDE** + **Data Ops**.
* **How It Works:** Client consulting teams on the ground identify workflows the hospital wants to automate and gather the client’s **Standard Operating Procedures (SOPs)**. Before any FDE commits to building an agent, the candidate workflow must pass a mandatory **Intake & Safety Filter** we provide to the field teams.

#### 1A. Functional Filter Criteria (Domain & SOP Readiness)
1. **Written SOP Verification:** Does a documented, step-by-step SOP actually exist for this workflow? If hospital staff execute the process purely via tribal knowledge with inconsistent rules, the workflow must be standardized before an agent is scoped.
2. **Existing Agent Skill Plug-in vs. Net-New Agent:** Can this SOP be built as a **new Skill / workflow** plugged into an existing Domain Agent (e.g., adding a new denial code workflow into the *Denial Management Agent*), or does it genuinely require a net-new agent? Default to adding Skills to existing Domain Agents.
3. **Workflow Fragility & Volatility Check:** Is the client's underlying workflow stable, or is it so sensitive that minor hospital EHR tweaks or routine payer portal edits will break the agent every week?
4. **Hard Compliance Red-Line Screen:** Immediate block on prohibited use cases that can never go through a fast path:
   * **Strictly Blocked:** Outbound calls to patients, autonomous clinical treatment decisions, automatically canceling or modifying patient appointments from raw data, or executing unapproved financial write-offs. Any grey-area workflow requires explicit upfront Compliance sign-off.
5. **Baseline Business Metric & Kill Criteria:** Document the current human baseline (cost per transaction, throughput per hour, error/denial rate) and the minimum target required for the pilot to succeed.

#### 1B. Technical Filter Criteria (Data, Risk & Platform Dependencies)
1. **Data Availability & Pipeline Check (Data Ops):** Confirm required tables and fields actually exist in Redshift, Neo4j AuraDB (Cedar), or S3, and evaluate data completeness/latency.
2. **Architectural Containment Screen ("The Rule of Two"):** Does this workflow require a single unsupervised session to combine all three of: (1) untrusted external input, (2) sensitive PHI/system access, and (3) external state changes or communications? Because text-based prompt-injection detectors fail >90% of the time under adaptive attack, any workflow touching all three must be designed with strict permission boundaries (read-only modes, split sessions, or a mandatory human gate in **Agent Desk**).
3. **Build Path & Platform Dependency Check:**
   * Classify the build path offered to the client:
     * **Light:** Lightweight configuration/agent in **Agent Desk**.
     * **Middle:** Built on **Agent OS / RCM OS** using existing approved capabilities.
     * **Bespoke:** Custom service/build ("expensive as hell").
   * **Upfront Approval Gate:** If the workflow requires net-new platform capabilities, database schema changes, or unapproved 3rd-party integrations (e.g., ElevenLabs, Twilio, new FHIR writes), leadership/platform approval must happen **before** scoping with the client.

* **Step 1 Handoff Artifacts:**
  1. *Signed Intake Filter & Red-Line Attestation*
  2. *Documented Client SOP*
  3. *Data Ops Redshift/Neo4j Readiness Sign-Off*
  4. *Build Path Classification (Skill Plug-in vs. Net-New; Light / Middle / Bespoke)*

---

### STEP 2: Solution Design, Skill Architecture & Production Pilot
* **Teams Involved:** **Senior (Pre-Sales) FDE** (Accountable Owner) + **Junior (Post-Sales) FDE** + **Domain SME** + **Agent Ops** (shared pilot infrastructure).
* **How It Works:** The Senior Pre-Sales FDE translates the SOP into a technical architecture, runs a **real production pilot** alongside the Post-Sales FDE, participates in the commercial sale, and **remains accountable for delivery even after handoff** (if post-sales implementation fails, accountability comes back to the Senior FDE).

#### 2A. Functional Architecture (SOP Decomposition & Human Gates)
1. **SOP-to-Skill & Tool Mapping:** Decompose the hospital SOP into modular **Skills**:
   * **Deterministic Steps:** SQL queries, 270/271/835 EDI parsing, benefit math, timely-filing day counts, and fixed payer rules are locked into deterministic code/tools.
   * **LLM Steps:** Intent routing across skills, unstructured clinical note/letter extraction, policy interpretation, and narrative generation.
2. **Domain Exception & Edge-Case Design:** Define exact fallback rules for inactive coverage, Coordination of Benefits (COB), missing demographics, secondary payers, and payer system downtime.
3. **High-Stakes Human-in-the-Loop (HITL) Design (`Agent Desk`):**
   * Because humans blindly approve **93%** of routine confirmation popups due to approval fatigue (and reviewing biased AI explanations drops human clinician accuracy by **11.3 points**), never place manual human gates on routine read/triage steps.
   * Gate humans in **Agent Desk** (across the T1–T4 UI tiers) *only* on irreversible, high-dollar, or high-risk actions, displaying the exact source-to-output diff and reversibility status.

#### 2B. Technical Architecture & Production Pilot (Applying Core Engineering Laws)
1. **Tool Consolidation & Schema Engineering (The #1 Accuracy Lever):**
   * Purpose-built, task-level tools improve agent solve rates far more than adding extra agents (18% vs. 11%), whereas bad search/view tools perform worse than having no tool at all (12.0% vs. 15.7%).
   * **Merge Thin Wrappers into Task-Level Tools:** Combine granular calls into single task-level tools (or let the model invoke a deterministic code sequence, cutting token usage by **37%** and preventing multi-step error compounding, where a single failed step drops recovery from **90.5% to 57.2%** and doubles cost).
   * **On-Demand Skill & Tool Loading:** Loading 50+ tools upfront consumes ~55,000 tokens before work begins. Load skill and tool schemas **on demand** for the active step (proven to increase accuracy from **49% to 74%**).
   * **Embed Parameter Usage Examples:** Include concrete parameter examples inside every tool definition (lifting complex parameter accuracy from **72% to 90%**).
   * **Bounded, High-Signal Tool Outputs:** Tools must return summarized, paginated outputs (e.g., 30–100 relevant lines)—never dump raw whole files or unpaginated tables into context.
2. **Context Window Budget & External Memory (`Agent OS / RCM OS`):**
   * Models degrade severely between **8k and 32k tokens** (long before advertised 128k+ limits), lose >20 accuracy points on facts buried mid-context ("Lost in the Middle"), and degrade from single distractor sentences or blank space ("Context Rot").
   * **Design Rule:** Enforce a strict active context budget ($\le 8\text{k}$ tokens). Save plans and intermediate step outputs to durable state in **Agent OS / RCM OS** (or external files) and **strip stale tool outputs from the conversation history** after each turn (proven to boost multi-turn eval accuracy by **39%** and cut tokens by **84%**).
3. **Single-Agent Default:**
   * Multi-agent systems burn ~15x the tokens of chat (vs. ~4x for a single agent) and break when sharing context or writing in parallel. Default to a single orchestrating agent thread; split only for isolated, read-only parallel lookups.
4. **The Production Pilot (Pricing & Tokenomics Discovery):**
   * Run the pilot on real client production data to measure **true accuracy** and **true Bedrock + Redshift cost per run**.
   * Output a formal **Production Pricing Estimate** used by Commercial to convert the pilot into a production contract.

* **Step 2 Handoff Artifacts:**
  1. *Solution & Skill Design Document (with Release Cycle Dependencies flagged)*
  2. *Tool Registry Spec (Read / Reversible Write / Irreversible Write classified)*
  3. *Pilot Accuracy & Tokenomics Pricing Estimate*

---

### STEP 3: Client #1 Buildout & BAR 1: The FDE Minimum Gate ("Client-Live / Tenant-Safe")
* **Teams Involved:** **Junior (Post-Sales) FDE** (Builder) + **Senior Pre-Sales FDE** (Accountable) + **Domain SME** + **Agent Ops** + **Compliance/Security**.
* **How It Works:** The Post-Sales FDE implements the pre-sales design to solve Client #1's problem. While building to "good enough" for Client #1's timeline, the Post-Sales FDE **must** log every client-specific shortcut they take and **must** pass **Bar 1 (The FDE Minimum Gate)** before the agent goes live in production at Client #1.

#### 3A. Bar 1 — Functional Requirements (Client #1 Domain Accuracy & Safety)
1. **Labeled Client Evaluation Set ($\ge 100$ Cases + $\ge 10$ Edge Cases):**
   * Built from real client historical records and graded by a Domain SME.
   * Must achieve **$\ge 80\%$ pass rate to enter review** and **$\ge 85\%$ accuracy on the primary task** (e.g., eligibility status, denial category, payment variance) to go live.
2. **Step-Level (Trajectory) Verification:**
   * Because final-answer grading hides silent faults in multi-step workflows, verify that the agent picked the right Skill, called the right deterministic tools with valid arguments, and followed the SOP steps—not just that the final string looked plausible.
3. **Zero Clinical or Financial Fabrications (Hard Fail = 0):**
   * Compare outputs against source ground truth for CPT/ICD-10/HCPCS codes, CARC/RARC codes, payer names, benefit terms, and dollar amounts. **Any single fabricated code, coverage term, or dollar value is an immediate blocker (0 fabrications allowed).**
4. **Edge-Case & Output Schema Completeness:**
   * Verified across $\ge 10$ documented RCM edge cases (inactive coverage, COB, missing demographics, payer downtime) with 100% of required output fields populated in the declared JSON / report / Agent Desk UI format.

#### 3B. Bar 1 — Technical Requirements (Security, PHI, Isolation & Day-1 Ops)
1. **Multi-Run Consistency (`pass^5` at Temp $\le 0.3$):**
   * Because one run proves nothing (75% single-run accuracy drops to 42% across 3 runs), run every test case **5 times (`pass^5`)**. Deterministic lookups must be **100% consistent**; narrative outputs allow $\le 10\%$ semantic variance.
2. **Calibrated LLM Judge (If Automated Grading is Used):**
   * Pair the judge with verified **SME Reference Answers** (cuts false passes from 70% to 15%), test swapped answer orderings (mitigating the 35% order-flip bias), and validate against $\ge 3$ human SMEs to achieve **chance-corrected agreement (Cohen's kappa or Scott's pi $\ge 0.60$)**.
3. **PHI Risk Surface A (Prompts — High Risk):**
   * Zero raw PII/PHI (patient names, DOBs, SSNs, MRNs) hardcoded or dynamically injected into Bedrock system or user prompts. All identifiers like `{{patientId}}` must resolve to **de-identified surrogate keys** before reaching the LLM.
4. **PHI Risk Surface B (Tool Outputs, Display & Langfuse Logs):**
   * Redshift query results, 270/271 responses, and KB outputs have PHI masked in final outputs (or confirmed within client BAA scope), **zero raw PHI is written to Langfuse trace payloads**, and SQL/tool queries enforce the **Minimum Necessary Data Principle** (never querying unused PHI columns).
5. **Cross-Tenant Data Isolation (CCT Hard-Fail Check):**
   * Tested across two simulated tenant contexts proving a CCT from Tenant A cannot retrieve or write data belonging to Tenant B across **Redshift schema routing, Neo4j AuraDB graphs, and S3 paths**.
6. **Secrets, IAM Least-Privilege & Endpoint Allowlist:**
   * All API keys, DB credentials, and tokens stored in **AWS Secrets Manager** (zero hardcoded secrets in Langflow configs, `.env` files, or prompts).
   * Bedrock IAM role scoped strictly to specific foundation model ARNs, single-tenant Redshift schema, and tenant S3 prefix (**zero `*` wildcards**).
   * All tools registered in **Agent Foundry Tool Registry**; network egress locked to approved allowlist only; zero unvetted community MCP servers.
7. **Graceful Failure, Circuit Breakers & Pinned Versions:**
   * Simulated dependency outages (**Neo4j unreachable, Redshift timeout, Bedrock throttling**) trigger circuit breakers and return clean structured errors (no infinite retry loops, no raw stack traces, no partial PHI leaks).
   * System prompts frozen and version-tagged (`v1.0.0`); exact dated Bedrock model string pinned.
8. **Day-1 Agent Ops Handover & Watch-Mode Rollout:**
   * Structured audit logging (`timestamp`, `user_id`, `CCT tenant`, `tool_called`, `data_source`) active in Langfuse/Cedar.
   * **Agent Incident Playbook** (failure modes + exact containment steps) and tested **Graduated Kill Switch** delivered to **Agent Ops** *before* deployment (never on the last day).
   * Deployed in **Watch / Shadow Mode** alongside human staff for initial cycles before running unattended.

* **Step 3 Handoff Artifacts:**
  1. *Bar 1 ("Client-Live / Tenant-Safe") Sign-Off Record*
  2. *Live Client #1 Agent + Day-1 Incident Playbook (in Agent Ops' hands)*
  3. *The Structured Generalization Backlog (Every hard-coded Client #1 rule, schema shortcut, and skipped edge case logged for Step 4)*

---

### STEP 4: The Handoff (`Post-Sales FDE` $\rightarrow$ `Domain Agents Team`)
* **Teams Involved:** **Post-Sales FDE** $\rightarrow$ **Domain Agents Team (You & Sarah)** + **Domain Product / Platform**.
* **How It Works:** Once the agent is proven at Client #1 (or when market demand says Clients #2, #3, and #4 need this workflow), the Post-Sales FDE executes a structured engineering handoff to the **Domain Agents Team**.
* **Rule — A Real Backlog, Not a "Bag of Feedback":**
  The FDE cannot just dump raw Langflow files over the wall. The handoff package must contain:
  1. **The Hard-Coding Inventory:** Exact lines/nodes where Client #1 payer rules, hospital IDs, thresholds, or custom table schemas were hard-coded.
  2. **The Eval Gap List:** Which multi-payer or cross-hospital edge cases were not covered in Client #1's 100-case eval set.
  3. **The Cost & Latency Profile:** Real Langfuse production token consumption, cache hit rates, and bottleneck steps from Client #1's live runs.
  4. **Platform Harvest Candidates:** Any custom connectors, parsers, or UI widgets built for Client #1 that should be extracted into the shared **Domain Platform**.

---

### STEP 5: Multi-Client Hardening & BAR 2: Foundry Certification ("The Blue Checkmark")
* **Teams Involved:** **Domain Agents Team** + **Domain Product / Platform Engineers** + **Agent Foundry Certification Reviewers** (*Functional SME, Compliance, Security, Performance, Final Approver*).
* **How It Works:** This is where a single-client agent is transformed into a reusable, multi-client software asset and passes the **5-Step Agent Foundry Certification Pipeline** to earn the **"Certified" Blue Checkmark** in the Agent Foundry Gallery.

#### 5A. Bar 2 — Functional Hardening & Generalization (Multi-Client Domain Readiness)
1. **Elimination of All Client-Specific Hard-Coding:**
   * Strip out every Client #1 hard-coded rule, payer list, department name, and custom SQL query identified in the Step 4 Handoff Backlog.
   * Externalize all client-specific variations into a standardized **Tenant Configuration Schema** so deploying to Clients #2, #3, and #4 requires only populating tenant config parameters.
2. **Canonical `RCM OS / Agent OS` & Certified Ontology Alignment:**
   * Refactor all data reads/writes to use the canonical **ODS / RCM OS foundation data model** and certified **Cedar / Neo4j ontology**.
3. **Multi-Client Evaluation Expansion ($\ge 85\text{–}90\%$ Across Contexts):**
   * Expand the labeled evaluation set beyond Client #1 to test diverse hospital data distributions, regional Medicare/Medicaid variations, and varied commercial payer rules.
   * Re-verify **$\ge 85\text{–}90\%$ primary task accuracy**, **0 clinical/financial fabrications**, **100% schema completeness**, and **5-run stability (`pass^5`)** with a calibrated judge ($\kappa \ge 0.60$).
4. **Reusable Packaging & Commercial Documentation:**
   * Package the agent with clear documentation on covered SOP steps, required tenant configuration inputs, and out-of-scope boundaries so Sales and Pre-Sales FDEs can deploy it rapidly without custom engineering.

#### 5B. Bar 2 — Technical Hardening, Tokenomics & Enterprise Scale (Foundry Pipeline Steps 1–5)
1. **Tokenomics & Model Cost Optimization (Owned by Domain Agents, Monitored by Agent Ops):**
   * **Prompt Caching Optimization:** Lock static system prompts, ontology schemas, and tool definitions in the cached prompt prefix (cutting Bedrock input token costs by **41%–80%** and latency by up to **67%**), while keeping dynamic tool outputs out of the cached prefix so they don't slow down inference.
   * **Context Compaction Verification:** Confirm active context stays small ($\le 8\text{k}$ tokens) across long multi-turn sessions by summarizing history, dropping stale tool outputs, and writing state to **Agent OS / RCM OS** (saving up to **84%** of tokens).
   * **Open-Weight & Small-Model Routing Strategy:** Evaluate every skill step to route routine classification, extraction, or formatting calls to fine-tuned small or open-weight models (cutting cost **2.5x–7x** and speeding up inference **2.5x** while keeping >91% agreement), reserving frontier models only for hard reasoning steps.
   * **Hard Cost-Per-Run Gate:** Total Bedrock token + Redshift query cost per invocation must sit within **$\pm 25\%$ of the target unit-economics estimate**.
2. **Enterprise Performance, Batch & Soak Testing (Foundry Step 4):**
   * **Latency Benchmarks (200x Simulated Production Load):** Measure Redshift query latency, Bedrock inference time, and total end-to-end runtime separately. **Pass Thresholds: $p50 \le 3\text{s}$, $p95 \le 8\text{s}$, $p99 \le 15\text{s}$.**
   * **Batch Throughput Test (2,500 Concurrent Records):** Run 2,500 records concurrently to verify connection pooling and Redshift concurrency slot management. **Pass Threshold: Zero memory errors and job failure/timeout rate $\le 2\%$.**
   * **Sustained Load Stability (30-Minute Soak Test):** Continuous run for 30 minutes at 50% of peak estimated load monitoring memory, errors, and latency drift. **Pass Threshold: Zero memory leaks, no rising error rate, and latency degradation $\le 20\%$.**
   * **Parallel Multi-Tenant CCT Isolation Under Load:** Run two or more tenant contexts simultaneously against the **same EKS pod** sharing connection pools and Langflow execution contexts. **Pass Threshold: Zero cross-tenant query bleed or state contamination.**
3. **Platform Harvesting (Feeding the Domain Platform Pipeline):**
   * Extract reusable sub-components discovered during hardening (e.g., contract ingestor, universal EDI parsers, reusable UI patterns) and hand them to the **Domain Platform Team** so future agents ship without needing product release cycles *(Key Platform KPI: increasing the number of production agents that ship without needing product releases)*.
4. **Final Governance Sign-Off, Immutable Record & Re-Certification Triggers (Foundry Step 5):**
   * Senior Foundry Approver verifies Steps 1–4 are `Approved` with **zero open conditionals**.
   * Generates the **Immutable Certification Artifact** (agent name, version hash, approving reviewers by role, test summaries, PHI scope, tenant deployment scope, timestamp).
   * **Locks in Mandatory Re-Certification Triggers** (without these, Certified agents silently drift):
     1. Any tool version or schema change
     2. Langflow upgrade
     3. Underlying KB or Ontology change (e.g., Cedar GraphRAG updates)
     4. Foundation model swap or provider retirement (60–180 day deprecation cycle)
     5. Any modification to system prompts
   * **Flips the Agent Gallery Bit:** Status flips from `in_review` $\rightarrow$ **`certified` (The Blue Checkmark)** in **Agent Foundry**. Certified agents become visible and launchable across all licensed clients (landing either as a **Foundry Reusable Template** for FDEs or inside a **Domain Product** like RCM OS).

---

### STEP 6: Daily SaaS Operations, The Control Tower & Continuous Iteration
* **Teams Involved:** **X-Ops** (**Agent Ops** + **Data Ops** + **Knowledge Ops**) + **Customer Success** + **Pre-Sales/Post-Sales FDEs** + **Domain Agents / Product**.
* **How It Works:** Every live agent (`Certified` or `Tenant Custom`) is operated daily like a mission-critical SaaS product on a single shared timeline (e.g., daily standup call with Pre-Sales FDE, Post-Sales FDE, Customer Success, and Agent Ops).

#### 6A. The Agent Ops Control Tower (Langfuse MCP $\rightarrow$ Superset in Agent Foundry)
* **Architecture:** Live telemetry is pulled via the **Langfuse Agent MCP** and rendered as a live **Superset Dashboard / Artifact** living inside **Agent Foundry**.
* **What Agent Ops Watches Daily Across All Deployed Client Agents:**
  1. **Tokenomics & Cost Spikes:** Live cost per run vs. budget ($\pm 25\%$ threshold), token burn per turn, prompt-cache hit rates, and infinite-loop detection.
  2. **Latency & Dependency Health:** Real-time $p50/p95/p99$ latency across Redshift, Neo4j, and Bedrock; tool-call error rates; circuit-breaker trips.
  3. **Silent Workflow Drift & Daily Eval Re-Runs:** Because hospitals silently alter workflows and cloud providers silently tweak models, Agent Ops runs daily automated eval checks and grades sampled live traces against calibrated judges.
  4. **Model Retirement & Re-Certification Alerts:** Tracks provider deprecation windows and flags agents approaching a Re-Certification Trigger.

#### 6B. Strict Incident Containment SLAs & Cross-Team Routing
1. **First-5-Minutes Containment (Owned by Agent Ops):**
   * When the Control Tower flags an incident, Agent Ops executes the **Agent Incident Playbook** under a strict containment SLA:
     * *Step 1:* Disable the specific failing write tool or integration.
     * *Step 2:* Drop the agent in **Agent Desk** to `Human-Approval Mode`.
     * *Step 3:* Hit the full **Kill Switch** (pause agent, route to human hospital fallback), freeze the release version, and preserve Langfuse traces.
2. **Routing Beyond Agent Ops Boundaries (Same Pattern as Data Ops Today, Stricter SLAs):**
   * Agent Ops has a clear boundary on what config they can touch directly; deeper issues route immediately to the code/data/domain owner:
     * **Structured / Unstructured Data Failure** $\rightarrow$ **Data Ops**
     * **Clinical SOP / Payer Rule / Ontology Update** $\rightarrow$ **Knowledge Ops / Domain SME**
     * **Agent Code / Prompt / Model Bug** $\rightarrow$ **Post-Sales FDE** (if `Tenant Custom`) or **Domain Agents / Domain Product** (if `Certified`)
   * Every incident trace is turned into a new regression test in the Eval Suite to close the loop.
3. **Customer Success Change Requests & Billable Scope Triage:**
   * **Customer Success** (retiring the old "expert services" label) owns renewals, recurring revenue, and all incoming client change requests.
   * When a client requests a change: CS logs it $\rightarrow$ routes via Agent Ops playbook $\rightarrow$ **Pre-Sales FDE** decides if it is **In-Scope** or **Out-of-Scope** (invoiced against hour buckets, e.g., $190/hr in 10-hour blocks).
4. **Rotations to Prevent Ops Burnout:**
   * Because 3 people on pure Ops will burn out and quit in 6 months, staff rotate across **Data Ops, Agent Ops, and FDE** (e.g., a senior hire or FDE spends ~2 months in Agent Ops with a planned backfill) so every builder learns what it takes to operate an agent in production.

---

## 3. concrete WORKED EXAMPLES (WALKING 2 REAL AGENTS END-TO-END)

### Example 1: Eligibility Pre-Check Agent *(Real-Time 270/271 Verification, Coverage Gaps & Patient Responsibility)*
1. **Step 1 (Intake & Filter):** Hospital client wants automated pre-registration eligibility checks. SOP is clear; data exists in Redshift + 270/271 EDI feeds; no outbound patient calls (safe); scoped as a foundational RCM Domain Agent.
2. **Step 2 (Design & Pilot):** Senior FDE decomposes SOP into 3 Skills: (1) *Deterministic 270/271 EDI Query & Parsing*, (2) *Coverage Gap & COB Detection*, and (3) *Patient Responsibility & Deductible Remaining Calculation*. Tools consolidated into 3 registered Foundry tools. Pilot run on 156 real cases proves **91.0% accuracy** and establishes Bedrock + Redshift per-run token cost.
3. **Step 3 (Client #1 Build & Bar 1 Gate):** Junior FDE builds `v1.0.0`. Passes **Bar 1**: 156/156 runs with **0 clinical/benefit fabrications**, 5x run consistency at temp $\le 0.3$, `{{patientId}}` resolved to surrogate keys on Prompt Surface A, 270/271 PHI masked in Langfuse traces on Surface B, AWS Secrets Manager verified, least-privilege IAM role scoped, CCT tenant isolation passed. *Shortcut logged in Handoff Backlog:* Client #1's specific commercial payer ID mappings and deductible rules were hardcoded in a Langflow node.
4. **Step 4 & 5 (Handoff $\rightarrow$ Hardening & Bar 2 Foundry Certification):**
   * Handed to **Domain Agents Team**. Client #1 hardcoded payer mappings are stripped out into an **RCM OS Tenant Config Table**.
   * Prompt injection battery (2 of 15 patterns showing partial drift) fixed via strict architectural tool constraints; Neo4j/Redshift/Bedrock circuit-breaker timeouts hardened.
   * Prompt caching enabled on static benefit rules; routine field formatting routed to a smaller model.
   * Passes Step 4 Load Testing (200x load at $p95 \le 8\text{s}$, 2,500-record batch at $\le 2\%$ failure, 30-min soak test, parallel EKS multi-tenant CCT isolation).
   * Passes Step 5 Final Sign-off $\rightarrow$ Flips to **`Certified` (Blue Checkmark)** in Agent Foundry Gallery for instant deployment at Clients #2, #3, and #4.

### Example 2: Denial Management / Underpayments Agent *(Multi-Skill Workflow Expansion)*
1. **Architecture:** Built as a core **Domain Agent** on **RCM OS** where FDEs plug in workflow after workflow (**Skill #1:** *Contract Variance / Underpayment Calculation* using a reusable **Contract Ingestor**; **Skill #2:** *CO-16 Missing Info Triage*; **Skill #3:** *Clinical Appeal Letter Drafting*).
2. **Hardening & Platform Harvesting:**
   * Skill #1 uses deterministic SQL/contract math; Skill #3 uses Cedar GraphRAG clinical retrieval + LLM drafting gated by a human reviewer in **Agent Desk** before any appeal is sent to a payer.
   * During Step 5 Hardening, the **Contract Ingestor** tool built for this agent is **harvested to the Domain Platform Team** so Supply Chain and Network Strategy agents can reuse the exact same ingestor without rebuilding it.

---

## 4. THE 8 UNRESOLVED OPEN QUESTIONS (DECISIONS REQUIRED FROM LEADERSHIP, ASHOK & YINGQI)

*These are the exact operational and ownership gaps where the current model is undecided and requires leadership sign-off:*

1. **Where Does the Domain Agents Team Step In—Only at Bar 2 (Certification), or Also Policing Bar 1 (FDE Client-Live Gate)?**
   * *The Dilemma:* If FDEs build Client #1 without enforcing tool consolidation, context budgets, step-level evals, and config separation at Bar 1, the agent handed over at Step 4 will require a total rewrite.
   * *Decision Needed:* Does Domain Agents define the Bar 1 checklist (enforced by Senior FDEs + Agent Ops) and only execute Bar 2, OR does Domain Agents gate both Bar 1 and Bar 2?
2. **Who Writes the Code to Strip Out Client-Specific Hard-Coding During Step 5 Hardening?**
   * *The Dilemma:* The Domain Agents Team is currently **2 people (Manthan + Sarah, temporary)**. Two people can define the architecture standards, audit the agent, run the certification harness, and issue the "Blue Checkmark"—but **cannot** manually rewrite spaghetti code across 20 FDE-built agents.
   * *Decision Needed:* When the Step 4 Handoff Backlog lists 10 hardcoded Client #1 shortcuts, who writes the code to generalize them—the **Post-Sales FDEs** (before handoff is accepted), **Domain Product / Platform Engineers**, or dedicated hardening engineers hired into **Domain Agents**?
3. **What is the Official Name for Bar 1 (FDE Single-Client Gate) vs. Bar 2 (Foundry Certified)?**
   * *Decision Needed:* Pick a distinct, unmistakable name for Bar 1 (e.g., **"Tenant-Safe Gate"** or **"Client-Live Gate"**) so commercial and product teams never confuse it with **"Foundry Certified (Blue Checkmark)"**.
4. **Where Does a Certified Agent Land by Default, and Who Owns Cross-Vertical Agents?**
   * *The Dilemma:* Once an agent earns the Blue Checkmark, does it live by default as a **Reusable Template in the Agent Foundry Library** (for FDEs to grab) or inside a **Domain Product** (e.g., RCM OS)? And when one agent spans multiple verticals (like **Underpayments** touching RCM, Network Strategy, and Contracting), who is the single accountable Product Owner?
5. **How Do Release Gates & Re-Certification Triggers Map to Fast-Path Updates?**
   * *The Dilemma:* Step 5 of the Foundry Pipeline says *any* tool, Langflow, ontology, model, or system prompt change requires re-certification. If every minor prompt tweak or payer table refresh requires 5 human reviewers, updates will stall.
   * *Decision Needed:* Confirm a tiered re-certification rule:
     * **Content / Knowledge / Ontology Refresh:** Auto-clears if automated CI `pass^5` Eval Suite + PHI scan pass.
     * **Minor Prompt / Bug Patch:** Automated CI `pass^5` Eval Suite + Step 1 Functional SME sign-off.
     * **Major Technical Change (Model swap, Langflow upgrade, new write tool, schema change):** Full 5-Step Re-Certification.
6. **Who is Accountable for Functional Domain Sign-Off and Knowledge / Ontology Quality?**
   * *The Dilemma:* Certifying an agent requires grading 100+ ground-truth RCM cases, calibrating the LLM judge, and maintaining certified ontologies in Cedar/Neo4j.
   * *Decision Needed:* Name the accountable **Domain SMEs** and **Knowledge Ops** leads per vertical who own Step 1 Functional Review and ongoing ontology hygiene.
7. **The Tooling Decision: Jira vs. ServiceNow vs. Lowdefy vs. Custom Console?**
   * *The Dilemma:* Data Ops has run on **Jira** for 9 years (great for `1 Board = 1 Agent Buildout`, works headless via MCP, but causes double-entry with firm timesheets and is weaker on contractual SLA billing). **ServiceNow** handles contractual SLAs and $190/hr 10-hour billing blocks cleanly but is heavy. **Lowdefy** (YAML config app builder) is being tested by Ashok for 2–3 days.
   * *Decision Needed:* Lock the tooling split: (a) **Jira** (`1 Board per Agent = Product per FDE`) for build & certification tracking, (b) **ServiceNow (or Jira with project-code billing hooks)** for CS change requests & SLA billing, and (c) **Superset in Agent Foundry (via Langfuse MCP)** for the live Agent Ops Control Tower.
8. **Can Pre-Approved UI Pipelines (Lowdefy / Agent Desk T1–T4) Deploy Without a Full Product Release Gate?**
   * *Decision Needed:* Get a hard **Yes or No** from Platform & Compliance gate owners: if we certify the **Lowdefy / Agent Desk runtime container once**, can FDEs ship config-driven YAML/A2UI interfaces for clients via the "Content-Only" fast path without triggering a full product release gate every time? Also document the exact definition of each of the **Four UI Tiers (T1–T4)**.
```## 5. COMPLETE TEAM-BY-TEAM OWNERSHIP, SWIMLANES & ARTIFACT HANDOFF MATRIX

To prevent Commercial Delivery, Product, and X-Ops from stepping on each other, every team has a strict swimlane, clear boundaries on what they can and cannot touch, and a mandatory artifact they must hand over before the next team takes the baton.

| Team | Org Track | Primary Mandate | What They Own & Touch | What They NEVER Do (Hard Boundary) | Exact Handoff Artifacts They Produce |
| :--- | :--- | :--- | :--- | :--- | :---
| **1. Client Consulting & Account Teams** | Commercial | Surface client pain points and gather hospital SOPs | • Client relationship & discovery<br>• Gathering raw hospital SOPs & workflow rules<br>• Bringing candidate use cases to Pre-Sales FDEs | • Never promise an agent or timeline before the Step 1 Filter & Platform Dependency check passes | • **Raw Client SOP Document**<br>• **Business Value & Baseline Metric Sheet** |
| **2. Senior (Pre-Sales) FDE** | Commercial | Scope, design, run production pilot, price the deal, stay accountable | • Runs Step 1 Intake Filter with Data Ops<br>• Decomposes SOP into Skills (Deterministic + LLM) & Tools<br>• Runs real production pilot to measure accuracy & token cost<br>• Participates in sales & pricing<br>• **Stays accountable even after handoff to Post-Sales FDE** | • Never "strategizes, says it's easy, and leaves the mess for someone else"<br>• Never scopes platform/product changes without upfront lead approval | • **Signed Step 1 Intake & Red-Line Filter**<br>• **Solution & Skill Design Doc**<br>• **Pilot Scorecard & Production Token Pricing Estimate** |
| **3. Junior (Post-Sales) FDE** | Commercial | Build to "good enough" for Client #1, pass Bar 1, log shortcuts | • Implements Senior FDE's design in Langflow / Bedrock AgentCore<br>• Wires Langfuse OTel tracing & builds 100+ case Client-1 Eval Suite<br>• Clears **Bar 1 (FDE Minimum Gate)** alongside Agent Ops<br>• Logs every client-specific hardcoded shortcut in the Handoff Backlog | • Never deploys to Client #1 without passing Bar 1 (Security, PHI Surface A/B, CCT isolation, 0 fabrications)<br>• Never hands over an undocumented mess without a backlog | • **Working Client #1 Agent (`v1.0.0`)**<br>• **Bar 1 Attestation Record**<br>• **Day-1 Incident Playbook (to Agent Ops)**<br>• **Structured Generalization Backlog (to Domain Agents)** |
| **4. Domain Agents Team (You & Sarah)** | Product (NEW) | Harden, generalize, optimize tokenomics, and certify agents for multi-client reuse (**Bar 2**) | • Owns the **Bar 1 & Bar 2 Certification Standards**<br>• Audits/orchestrates removal of Client-1 hard-coding & maps to `RCM OS / Agent OS`<br>• Expands multi-client evals (`pass^5`) & calibrated judges ($\kappa \ge 0.60$)<br>• Optimizes cost (prompt caching, context compaction, open-weight/small model routing)<br>• Runs 5-Step Foundry Certification & flips **`Certified` (Blue Checkmark)** | • **Never acts as a 2-person code-janitor rewriting 20 FDE agents from scratch**<br>• Never handles daily L1/L2 client support tickets or babysits live runs | • **Immutable Certification Record**<br>• **Certified Agent in Foundry Gallery / Domain Product**<br>• **Defined Re-Certification Triggers**<br>• **Harvested Tool PRs (to Domain Platform)** |
| **5. Domain Platform Team** | Product | Build & harvest healthcare-specific reusable capabilities | • Harvests reusable tools/components built by FDEs or Domain Agents (e.g., Contract Ingestor, universal EDI parsers, UI templates)<br>• Maintains **Agent Foundry, Agent Desk (A2UI), and Agent OS / RCM OS** foundations | • Never builds one-off bespoke client customizations | • **Pre-Certified Platform Skills, Connectors & SDKs** (enabling agents to ship without product release cycles) |
| **6. Domain Products Team** | Product | Own vertical product lines (RCM, Supply Chain, Network Strategy) | • Owns vertical product roadmaps, features, and certified dashboards/agents absorbed into the product line<br>• Connects product capabilities to market/GTM leaders | • Never pulls commercial FDE capacity off revenue-hunting work | • **Vertical Product Releases & Commercial Packaging** |
| **7. Agent Ops (Part of X-Ops)** | Operations | Daily SaaS monitoring, 5-min incident containment, tokenomics watch | • Wires shared infrastructure during Pilot & Build<br>• Monitors all live agents via the **Control Tower** (cost spikes, latency, anomalies, daily drift evals)<br>• Contains incidents within SLA using the Day-1 Playbook & **Graduated Kill Switch**<br>• Routes deep bugs to Data Ops, Knowledge Ops, or Code Owners | • Never changes underlying data models or core agent architecture directly<br>• Never accepts an agent "on the last day" without a playbook | • **Live Control Tower Telemetry**<br>• **Contained Incident Tickets & Root-Cause Routing**<br>• **Production Failure Traces (added back to Eval Suite)** |
| **8. Data Ops & Knowledge Ops (Part of X-Ops)** | Operations | Data pipelines, Redshift/Neo4j hygiene, ontologies & unstructured RAG | • **Data Ops:** Verifies Step 1 data availability; maintains structured/unstructured pipelines; fixes data incidents<br>• **Knowledge Ops / SMEs:** Curates clinical/RCM knowledge bases, Cedar GraphRAG ontologies, and ground-truth eval labels | • Never alters agent application code or bypasses ontology certification gates | • **Clean Redshift / Neo4j Schemas**<br>• **Certified Ontology Extensions & Ground-Truth Eval Sets** |
| **9. Customer Success** | Commercial | Renewals, recurring revenue, client comms & change-request funnel | • Touches every commercial team; owns post-go-live client relationship & SLAs<br>• Funnels **100% of client change requests** through the Agent Ops playbook (Pre-Sales FDE decides if in-scope or billed at $190/hr in 10-hr blocks) | • Never commits technical scope or free custom work without Pre-Sales FDE sign-off | • **Triaged Change Requests**<br>• **Billable Out-of-Scope SOW / Hour Block Orders** |

---

## 6. DETAILED JIRA BOARD ARCHITECTURE (`1 AGENT = 1 PRODUCT BOARD`)

To operationalize this without chaos, every agent buildout and certification runs on a standardized **Jira Board Template** (`1 Board per Agent Buildout`, mapping `Agent = Product per FDE`). Work is never tracked in random chat threads—a card cannot move to the next column until its mandatory Functional and Technical artifacts are attached.

### Column 1: `01_INTAKE_AND_SOP_FILTER` *(Owned by: Pre-Sales FDE + Data Ops)*
* **Subtask 1.1 [Functional]:** Attach documented client SOP and verify workflow is repeatable (not tribal knowledge).
* **Subtask 1.2 [Functional]:** Triage decision logged: **Plug-in Skill to Existing Domain Agent** vs. **Net-New Domain Agent**.
* **Subtask 1.3 [Functional]:** Hard Compliance Red-Line Screen passed (confirm zero outbound patient calls, zero autonomous clinical actions/visit cancellations).
* **Subtask 1.4 [Technical]:** Data Ops sign-off on Redshift / Neo4j AuraDB / S3 field availability and pipeline stability.
* **Subtask 1.5 [Technical]:** Architectural "Rule of Two" containment screen + Build Path selected (`Light` in Agent Desk, `Middle` on Agent OS, or `Bespoke` with upfront leadership approval).

### Column 2: `02_DESIGN_AND_PRODUCTION_PILOT` *(Owned by: Senior Pre-Sales FDE + Post-Sales FDE + SME)*
* **Subtask 2.1 [Functional]:** SOP decomposed into discrete **Skills** (Deterministic SQL/math/EDI steps separated from LLM reasoning steps).
* **Subtask 2.2 [Functional]:** Domain edge-case taxonomy defined (inactive coverage, COB, missing demographics, payer downtime) + high-stakes HITL steps mapped to **Agent Desk (T1–T4)**.
* **Subtask 2.3 [Technical]:** Tools consolidated into task-level tools, registered in **Agent Foundry Tool Registry**, tagged (`Read` / `Reversible Write` / `Irreversible Write`), with parameter examples and on-demand loading configured.
* **Subtask 2.4 [Technical]:** Context budget ($\le 8\text{k}$ active tokens) & durable state persistence in **Agent OS / RCM OS** designed (stale tool outputs dropped after each turn).
* **Subtask 2.5 [Pilot]:** Production pilot executed on real client data $\rightarrow$ **Pilot Accuracy Score + Production Tokenomics Pricing Estimate** attached.

### Column 3: `03_CLIENT_1_BUILD_AND_EVAL_ENGINEERING` *(Owned by: Junior Post-Sales FDE + SME + Agent Ops)*
* **Subtask 3.1 [Functional]:** Domain skills, prompts (`v1.0.0` tagged), and Cedar/Neo4j ontology queries implemented.
* **Subtask 3.2 [Functional]:** $\ge 100$ labeled real-world RCM test cases + $\ge 10$ documented edge cases curated and verified by Domain SME.
* **Subtask 3.3 [Technical]:** OpenTelemetry step-level tracing wired to **Langfuse** (parent agent span + child model/tool spans).
* **Subtask 3.4 [Technical]:** Automated LLM Judge calibrated against $\ge 3$ SMEs with reference answers and order-swapping (**Cohen's kappa / Scott's pi $\ge 0.60$** verified).
* **Subtask 3.5 [Technical]:** Step-level trajectory + outcome evals executed across **5 repeated runs (`pass^5` at Temp $\le 0.3$)**.
* **Subtask 3.6 [Handoff Prep]:** **Hard-Coding & Generalization Backlog Ticket** populated (logging every Client #1 payer rule, table name, or threshold hardcoded for speed).

### Column 4: `04_BAR_1_CLIENT_LIVE_GATE` *(Owned by: Post-Sales FDE + Security/Compliance + Agent Ops)*
* **Subtask 4.1 [Functional Gate]:** SME sign-off on $\ge 85\%$ primary task accuracy, 100% output schema completeness, and **0 clinical/financial fabrications**.
* **Subtask 4.2 [Technical — PHI Surface A]:** Verified zero raw PII/PHI in system/user prompts (`{{patientId}}` resolves to surrogate keys before Bedrock).
* **Subtask 4.3 [Technical — PHI Surface B]:** Verified tool outputs masked in display/BAA scope and **100% scrubbed from Langfuse traces**; minimum-necessary SQL fields enforced.
* **Subtask 4.4 [Technical — Isolation & IAM]:** Cross-tenant **CCT Isolation Hard-Fail Test** passed (Tenant A cannot access Tenant B in Redshift, Neo4j, or S3); secrets in **AWS Secrets Manager**; least-privilege IAM role (zero `*` wildcards); approved endpoint allowlist verified.
* **Subtask 4.5 [Technical — Resilience]:** Prompt injection battery + dependency circuit-breaker test passed (Neo4j/Redshift/Bedrock timeouts fail gracefully with structured errors).
* **Subtask 4.6 [Ops Gate]:** Exact Bedrock model string pinned; structured audit log verified; **Day-1 Incident Playbook + Tested Graduated Kill Switch** handed to Agent Ops; deployed to Client #1 in **Watch / Shadow Mode**.

### Column 5: `05_BAR_2_HARDENING_AND_FOUNDRY_CERTIFICATION` *(Owned by: Domain Agents Team + Product/Platform + Foundry Reviewers)*
* **Subtask 5.1 [Functional Generalization]:** All items in the *Hard-Coding Backlog* closed; Client #1 specifics moved to **Tenant Config Schema**; data reads/writes mapped to canonical **RCM OS / ODS** model and certified ontology.
* **Subtask 5.2 [Functional Multi-Client Evals]:** Eval suite expanded across multi-client data distributions; re-verified $\ge 85\text{–}90\%$ accuracy, 0 fabrications, and `pass^5` stability.
* **Subtask 5.3 [Technical Tokenomics]:** Static prompt/tool prefix locked for **Prompt Caching** (41–80% cost cut); routine steps routed to **smaller or open-weight models**; cost-per-run verified within **$\pm 25\%$ of target**.
* **Subtask 5.4 [Technical Scale — Foundry Step 4]:**
  * 200x concurrent load latency passed ($p50 \le 3\text{s}$, $p95 \le 8\text{s}$, $p99 \le 15\text{s}$).
  * 2,500-record concurrent batch test passed ($\le 2\%$ failure rate).
  * 30-minute sustained soak test at 50% peak load passed ($\le 20\%$ latency drift, 0 memory leaks).
  * Parallel multi-tenant EKS pod concurrency test passed (0 cross-tenant connection-pool bleed).
* **Subtask 5.5 [Platform Harvest]:** Reusable skills/connectors extracted and submitted to **Domain Platform Backlog**.
* **Subtask 5.6 [Final Sign-Off — Foundry Step 5]:** Immutable Certification Record signed, **Re-Certification Triggers** locked, and Agent Foundry Gallery bit flipped from `in_review` $\rightarrow$ **`certified` (Blue Checkmark)**.

---

## 7. THE AGENT OPS CONTROL TOWER SPECIFICATION (LANGFUSE MCP $\rightarrow$ SUPERSET IN AGENT FOUNDRY)

Because agents are live SaaS products requiring daily operation under strict SLAs, **Agent Ops** operates from a centralized **Control Tower** embedded inside **Agent Foundry** (powered by live telemetry pulled from the **Langfuse Agent MCP** into a live **Superset Dashboard / Artifact**).

### 7.1 The 5 Live Control Tower Panels
1. **Panel 1 — Global Fleet Health & Deployment Matrix:**
   * Displays every live agent across every hospital tenant (`Certified` Blue Checkmark agents vs. `Tenant Custom` agents).
   * Shows current version tag (`v1.0.0`), pinned Bedrock model ID, days remaining until provider model retirement (60-day / 180-day countdown), and current autonomy state (`Active`, `Watch/Shadow Mode`, `Human-Approval Fallback`, or `Kill-Switch Paused`).
2. **Panel 2 — Tokenomics, Cache Hit Rate & FinOps Watch:**
   * Tracks real-time Bedrock token consumption + Redshift query cost per run against each agent's declared baseline budget (flashing Amber at $+15\%$ and Red at $> +25\%$).
   * Monitors **Prompt Cache Hit Rate %** (ensuring changing tool outputs haven't polluted the cached prefix) and flags any runaway multi-turn agent loops burning tokens.
3. **Panel 3 — Step-Level Latency & Dependency Circuit Breakers:**
   * Real-time $p50$, $p95$, and $p99$ latency broken down by workflow step: **Redshift SQL Latency** vs. **Neo4j Cedar GraphRAG Latency** vs. **Bedrock Inference Time** vs. **Total End-to-End Time** (alerting if $p95 > 8\text{s}$ or $p99 > 15\text{s}$).
   * Tracks 429 throttling events, timeout rates, and circuit-breaker trips per external endpoint.
4. **Panel 4 — Daily Drift Evals & Calibrated Online Judge Scores:**
   * Displays results of the **daily automated regression eval suite** run against production models (catching silent provider model changes overnight).
   * Shows live sampled production accuracy graded by the calibrated LLM Judge ($\kappa \ge 0.60$), tracking **True Resolution Rate** (resolved runs divided by *all* runs), human override rates in **Agent Desk**, and **0-tolerance fabrication/hallucination alerts**.
5. **Panel 5 — Security, PHI & Containment SLA Action Console:**
   * Monitors prompt-injection block events, unauthorized endpoint call attempts, CCT tenant-isolation audit logs, and PHI masking status.
   * **The 5-Minute Containment Trigger:** Provides Agent Ops with the linked **Day-1 Incident Playbook** and 1-click **Graduated Kill Switch** controls (1. Disable Write Tool $\rightarrow$ 2. Force Human Approval in Agent Desk $\rightarrow$ 3. Full Pause to Human Workflow), plus 1-click ticket routing to **Data Ops**, **Knowledge Ops**, or **FDE/Product Engineering** with project-code time logging.
