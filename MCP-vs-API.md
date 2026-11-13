# SPENCER'S TOP-DOWN OPERATING STRUCTURE & SWIMLANE (PLAIN-ENGLISH BRIEF FOR CLAUDE)

## 1. THE 3 MACRO PILLARS (TOP-DOWN STRUCTURE)
The organization is split from front to back into 3 macro pillars based on what drives their work:

### PILLAR 1: THE COMMERCIAL FUNCTION (Beholden to the Client Project)
All teams in the Commercial Function exist to deliver client engagements and generate revenue. They are beholden to the client project timeline, NOT the software release cycle.
There are 4 teams inside Commercial, plus 1 vertical enabling team (Customer Success) that spans across all 4 of them:

* **Enabling Vertical Across All Commercial Teams — Customer Success (Maggie's Team):**
  * Sits vertically across Project Team, FDE Team, Agent Ops, and Data Ops as an enabling function to make sure projects run smoothly.
  * Acts as the lightweight PMO and handles day-to-day client coordination so FDE engineers don't get bogged down in project management.
  * Decides when a client needs heavy implementation support or change management, and brings in the traditional Consulting Project Team to sell a consulting project.

* **Team 1: Project Team (RCM Consultants / Operators):**
  * Traditional consulting and operations teams running an engagement at a client. (Note: Not every client has a Project Team if they are just an existing Data Studio software client with no active consulting project).
  * **What they do:** Own client implementation support, change management, weekly client status PowerPoints, PMO, and hospital org redesign (for example, telling a hospital to reorganize their billing teams by Payer instead of by CARC/RARC denial code so operators can work all claim types using AI agents).

* **Team 2: FDE Team (Forward Deployed Team — 3 Sub-Roles):**
  * An engineering delivery pool (billable resources offset by investment or billed to the client) focused strictly on building and delivering the working technology solution.
  * **Sub-Role A — FDPM (Forward Deployed Product Manager):** Gathers functional requirements for the use case and manages delivery of the technical solution. Does NOT do consulting PMO, change management, or weekly fluff status decks. (Requirement gathering is a major bottleneck because agentic builds move so fast).
  * **Sub-Role B — Delivery FDE (Forward Deployed Engineer):** Builds the working capability using existing agent templates and core platform capabilities wherever possible, or builds custom code when the platform isn't extendable enough yet.
  * **Sub-Role C — Presales FDE:** Dedicated builders who only build pre-sales demos and prototypes to win new deals, separate from project delivery.
  * **Hard Rule for FDEs:** FDEs do NOT operate like a traditional consulting project. At JHS, FDEs fell into consulting habits making weekly status PowerPoints even when there was no product update. Moving forward, FDEs only get on the phone with the client every 2 weeks to show a meaningful, live working demo that progressed their use case. At UF Health, the FDE team operates independently from the on-site consulting team to deliver a working Underpayments proof of concept (pricing claims and generating appeal letters).

* **Team 3: Agent Ops:**
  * Manages agents running in production on client projects (monitoring runtime execution, quality, and logs/traces).

* **Team 4: Data Ops (Includes Knowledge Ops):**
  * Knowledge Ops is grouped inside Data Ops.
  * Handles both structured data (Redshift analytical data for Revenue Intellect + the new transactional Postgres ODS database for RCMOS work queues) and unstructured data (ingesting payer policies and contracts into the Neo4j knowledge graph and vector store).

---

### PILLAR 2: DOMAIN PRODUCT / DOMAIN AGENT TEAM (Beholden to the Release Cycle — "The Catcher's Mitt")
* **What drives them:** Beholden to the formal software release cycle and security/compliance gates (CTS / MEC), NOT an individual client project clock.
* **Core Role ("The Catcher's Mitt for the FDE Team"):**
  * Focuses on domain-specific products (specifically Healthcare Revenue Cycle: RCMOS, Denials, Underpayments).
  * Right now, FDEs sometimes build custom apps on their local laptops during an 8-week client sprint (like the UF Health Underpayments app) that have no path to long-term support, or two separate FDE teams build the same thing in isolation (for example, CommonSpirit FDEs building a web-scraper for ADR denials, and Kaiser Permanente FDEs building a similar web-scraper for Claim Status).
  * The Domain Product team acts as the "Catcher's Mitt": they look at what FDEs built in the field, catch reusable capabilities, take them through CTS / MEC security approval, and turn them into certified agents or 4 extendable templates so the next FDE pod can reuse them off the shelf instead of building bespoke engineering from scratch.

---

### PILLAR 3: DOMAIN PLATFORM TEAM (Beholden to the Release Cycle)
* **What drives them:** Beholden to the formal software release cycle. (Always called "Domain Platform" rather than just "Platform" to differentiate from central corporate IT platforms).
* **Core Role:**
  * Builds foundational enabling capabilities for the broader healthcare domain that can be used across ALL product and FDE teams (Revenue Cycle, Supply Chain, Clinical, etc.).
  * **Examples of what lives here:** Agent Foundry, Agent Desk, public Payer Policy data & the Neo4j Knowledge Graph, and AI Voice Telephony on Data Studio. (Whereas anything strictly specific to Revenue Cycle workflows goes to Domain Product).

---

## 2. HOW WORK FLOWS END-TO-END ACROSS THE SWIMLANE (USE-CASE LIFECYCLE)

1. **Client Intake & Coordination (Customer Success + Project Team):**
   * Customer Success sets expectations with the client or Project Team on the FDE operating model (2-week live demo cadence, no FDE consulting PMO). If the client needs org redesign or change management, the Project Team handles it as a traditional consulting project.
2. **Data & Requirement Setup (Data Ops + FDPM):**
   * Data Ops (and Knowledge Ops) wires up the structured claim data and policy/contract knowledge graph. The FDPM gathers the functional requirements for the use case.
3. **2-Week Sprint Execution (Delivery FDE + Agent Ops):**
   * Delivery FDEs build the solution using core platform templates where possible, showing live working demos to the client every 2 weeks, while Agent Ops monitors runtime execution.
4. **Catching & Productizing ("The Catcher's Mitt" — Domain Product):**
   * If an FDE pod had to build a net-new capability (like the CSH/KP web-scraper or UF Health underpayments logic), they hand it off to Domain Product. Domain Product generalizes it, takes it through the CTS / MEC release cycle, and certifies it into reusable Rev Cycle templates or RCMOS features.
5. **Core Healthcare Enablement (Domain Platform):**
   * Cross-healthcare capabilities and certified templates are housed in Agent Foundry / Data Studio so the next FDE team can extend the platform rather than building from scratch.

---

## 3. INSTRUCTIONS FOR ENTERPRISE CLAUDE: HOW TO BUILD THE SLIDE DECK FROM THIS BRIEF

When generating a presentation or visual from this document, follow these strict design rules:
1. **Format as Fixed 16:9 Widescreen Slides (No Vertical Scrolling):**
   * Do NOT create a long vertical scrolling document or tall top-to-bottom Mermaid flowcharts. Every slide must fit 100% inside a single 16:9 horizontal widescreen frame (`1920x1080` or `1360x760` viewport).
2. **Slide Structure to Generate:**
   * **Slide 1 (The Top-Down 3-Pillar View):** A single 1-screen horizontal visual showing Pillar 1 (Commercial — Beholden to the Project, with Customer Success as a vertical bar spanning across Project Team, FDE Team, Agent Ops, and Data/Knowledge Ops), Pillar 2 (Domain Product — "The Catcher's Mitt", Beholden to the Release Cycle), and Pillar 3 (Domain Platform — Cross-Healthcare Core Capabilities, Beholden to the Release Cycle).
   * **Slide 2 (Roles, Boundaries & What Each Team Does vs. Does Not Do):** A clean, compact matrix defining each team's exact responsibilities and hard boundaries (e.g., FDEs do 2-week live demos and tech builds; FDEs do NOT do PMO, weekly status decks, or hospital org redesign).
   * **Slide 3 (Horizontal End-to-End Swimlane):** A clean left-to-right swimlane walking real examples (CommonSpirit + Kaiser web-scrapers and UF Health Underpayments) from Commercial FDE Sprint -> Domain Product Catcher's Mitt (MEC Release) -> Domain Platform (Agent Foundry Templates).

# EXHAUSTIVE OPERATING MODEL, TEAM TOPOLOGY & SWIMLANE SPECIFICATION
(Full Context Dump for Enterprise Claude to Generate the Top-Down Operating Model Playbook & Slide Deck)

---

## PART 1: THE CORE PROBLEM WE ARE SOLVING (WHY THIS OPERATING MODEL EXISTS)

Right now, the organization is building the plane while flying it—delivering client engagements in 6-to-8-week windows while simultaneously building out the underlying products (RCMOS, Revenue Intellect, Underpayments, Denials) and the core platform (Agent Foundry, Agent Desk, Neo4j Knowledge Graph). 

Because the lines between teams have been blurry, three major operational problems happened in our first wave of projects:
1. **The JHS (Jackson Health System) Trap — FDEs Pulled Into Traditional Consulting Habits:**
   * When Forward Deployed Engineers (FDEs) landed at JHS, there was no clear boundary between an FDE tech build and a traditional consulting project.
   * The FDEs fell into traditional consulting habits: creating weekly status update PowerPoint decks for the client every single week even when there was no meaningful product update to show, and getting pulled into project management (PMO) busywork.
2. **The UF Health (University of Florida) Trap — Unsupported Local Applications on `localhost`:**
   * At UF Health, an FDE (Gray Forester) and functional lead (Janvi Chawla) were given 8 weeks to deliver a contractual Underpayments proof of concept (scoped to 2025–2026 UHC and Blue Cross Inpatient/Outpatient claims, calculating DRG + Outlier math and generating an Appeal Letter).
   * Because the core platform (Agent Foundry / Neo4j) wasn't extendable or fast enough out-of-the-box for contract lineages and Excel rate sheets within an 8-week clock, the FDE built a bespoke application locally using Claude Code, deterministic Python, and a local SQLite database.
   * **The Problem:** Now that the 8-week POC is wrapping up, the app lives on `localhost` (shared only via GitHub repo cloning), hasn't gone through Deloitte's CTS/MEC security/compliance process, and leadership has no clear runway or team to host, maintain, and support it in production if the client wants to move forward.
3. **The CommonSpirit (CSH) & Kaiser Permanente (KP) Trap — Duplicate Builds Across Siloed Pods:**
   * At CommonSpirit Health (CSH), an FDE pod built a payer portal web-scraping capability to handle ADR (Additional Documentation Request) denials.
   * Simultaneously, at Kaiser Permanente (KP), a different FDE pod built a nearly identical web-scraping capability to check Claim Status.
   * Without a dedicated middle layer ("a Catcher's Mitt") to catch what FDE pods build in the field, generalize the shared capability, push it through MEC compliance, and turn it into reusable templates, every FDE pod ends up doing bespoke engineering from scratch and duplicating work.

---

## PART 2: THE TOP-DOWN 3-PILLAR OPERATING STRUCTURE (FRONT-TO-BACK)

To solve those three problems, leadership (Spencer) is organizing the entire business from front to back into **Three Macro Pillars**, separated by what governs their daily work:
* **Pillar 1: The Commercial Function** -> Governed by and beholden to the **Client Project, Engagement Timeline, and Revenue Generation**.
* **Pillar 2: The Domain Product Function ("The Catcher's Mitt")** -> Governed by and beholden to the **Formal Software Release Cycle & CTS/MEC Compliance Gates**.
* **Pillar 3: The Domain Platform Function** -> Governed by and beholden to the **Formal Software Release Cycle & Cross-Healthcare Infrastructure Roadmap**.

Below is the exhaustive breakdown of every single team inside each of the three pillars, what they own, how they interact, and concrete examples of what they SHOULD and SHOULD NOT do.

---

### PILLAR 1: THE COMMERCIAL FUNCTION (Beholden to the Client Project & Stakeholders)

All teams inside Pillar 1 operate out in front of traditional software product development. Their boss is the client engagement and project delivery.

#### **The Enabling Vertical Across Pillar 1: Customer Success (Maggie's Team)**
* **How it sits visually & structurally:** Customer Success does NOT sit in a silo; it runs as a **vertical enabling bar spanning across all four Commercial teams** (Project Team, FDE Team, Agent Ops, and Data Ops). Note: Customer Success enables everything in Commercial, *not* the back-end Release-Cycle Product/Platform teams.
* **What Customer Success owns:**
  1. **Cross-Team Orchestration:** Coordinates across Data Ops, Agent Ops, FDEs, and the Project Team to ensure client engagements run smoothly from Day 0.
  2. **Lightweight PMO Shield for FDEs:** When an FDE pod is deployed to an existing Data Studio client where no traditional Deloitte Consulting Project Team is present, Maggie's Customer Success team acts as the PMO and manages day-to-day client communication and expectation-setting. This shields FDEs and FDPMs from having to run status calls or manage project admin.
  3. **Commercial Upsell & Routing to Consulting:** When a client says, *"We love this AI agent demo, now we need hand-holding to implement it across 200 billing clerks, redesign our department workflows, and manage change,"* the FDE team says NO. Customer Success steps in, evaluates the need, and brings in the traditional **Consulting Project Team** to sell a formal implementation contract.

#### **Commercial Team 1: The Project Team (RCM Consulting & Operate Teams — e.g., Brian Connelly)**
* **Who they are:** Traditional Deloitte Revenue Cycle consultants and operational leaders running large-scale client engagements or BPaaS (Business Process as a Service) operations. *(Context note: Brian Connelly is a Rev Cycle consultant currently loaned 50% to Converge to act as the primary consulting stakeholder for the RCMOS build-out, returning full-time to the consulting market next year).*
* **When they exist on an account:** Some accounts (like CommonSpirit or UF Health) have an active Deloitte Consulting Project Team on-site; other accounts (like an existing Data Studio software-only client) may not have a Project Team at all unless we sell them an implementation project.
* **What the Project Team SHOULD DO:**
  * Own **Client Implementation Support, Change Management, and Organizational Redesign**.
  * *Concrete Example of Consulting vs. FDE:* Suppose we deploy an agentic denial resolution capability. Currently, the hospital organizes its human billing queues by CARC/RARC denial code rather than by Payer. With agentic support, the optimal operating model for the hospital is to reorganize their billing teams **by Payer** and have each operator work every type of claim/denial within that Payer using the AI agent. Figuring out that organizational redesign, retraining the staff, managing the politics, and getting the hospital to adopt that new workflow in production is **100% a Consulting Project Team activity** (NOT an FDE activity).
  * Own traditional consulting PMO, weekly executive status PowerPoint decks, steering committees, and transformation roadmaps.
* **What the Project Team SHOULD NOT DO:**
  * Treat the FDE team like junior consulting analysts or force FDEs to produce weekly fluff status PowerPoints when there is no technical demo ready.

#### **Commercial Team 2: The FDE Team (Forward Deployed Engineering Pool — 3 Sub-Roles)**
* **Core Purpose:** A billable engineering delivery pool (either billed directly to the client or offset by internal investment) whose sole job is to **build and deliver a working technology solution** that advances the client's use case.
* **How FDEs Must Operate (The 2-Week Demo Rule):**
  * The FDE team does **NOT** operate like a consulting project. We do not create slide content for the sake of creating content, and we do not do weekly status check-ins with nothing to show.
  * Every single time the FDE team gets on the phone with the client, it must be to give a **meaningful live demonstration** of how we progressed their use case. Engagements are structured around a lightweight **2-week sprint demo & feedback cadence**.
  * Wherever possible, FDEs must use an existing **Agent Template** or **Core Platform Capability** to deliver their work. Only in unique situations where the platform is not mature or extendable enough yet should FDEs create a net-new custom capability (which must then be handed off to the Domain Product "Catcher's Mitt" team).
* **The 3 Distinct Sub-Roles Inside the FDE Team:**
  1. **FDPM (Forward Deployed Product Manager — e.g., Janvi Chawla at UF Health):**
     * **Role:** The functional requirement gatherer embedded on the project.
     * **Why this role is critical right now:** With AI/Claude-assisted development, engineers can build working agents and code so fast that **requirement gathering is now the #1 bottleneck**—the team struggles to feed clean, scoped functional requirements and SOP decision trees to the engineers fast enough.
     * **Hard Boundary:** The FDPM manages the delivery of the *technical solution* and nothing past that. **FDPMs do NOT do PMO** (PMO comes from the Project Team or Customer Success) and do NOT do hospital change management.
  2. **Delivery FDE (Forward Deployed Engineer — e.g., Ashok, Gray Forester, Jeremy Isikoff, Amit Das):**
     * **Role:** Techno-functional engineers who build the actual solution during the 6–8 week sprint.
     * **Two Flavors of Delivery FDEs:**
       * *50/50 Techno-Functional Builders (e.g., Gray):* Work closely with SMEs/FDPMs to translate RCM rules (like DRG base rates, CMS weights, and Outlier thresholds at UF Health) into deterministic Python/SQLite pricing engines, Markdown Skills, and working UIs using Claude Code.
       * *80/20 Heavy Technical Builders (e.g., Ashok, Sarah):* Build deep LangGraph orchestrators, AWS Bedrock AgentCore deployments, Neo4j graph retrievers, and deterministic Account JSON builders (like at CommonSpirit).
  3. **Presales FDE:**
     * **Role:** Dedicated technical builders hired specifically to love and execute **pre-sales work**—spinning up rapid prototypes, art-of-the-possible demos, and pitch proofs-of-concept to win new client deals, kept separate from the 8-week post-sale Delivery FDE pool.

#### **Commercial Team 3: Agent Ops (Runtime Production Management)**
* **Role:** Manages agents once they are running in production for a client project.
* **What they own:**
  * Monitoring live agent runs, session traces, tool calls, and skill invocations via **Langfuse**.
  * Tracking unit economics and cost guardrails (ensuring runtime LLM token spend stays **under $1.00 per account** so the agent remains cheaper than a $30/hr human operator).
  * Capturing Human-in-the-Loop (HITL) operator feedback (when an operator in the UI clicks Approve, Reject, or overrides a recommendation with an annotation) and routing those failure traces back to refine the agent's Skills.
  * *(Note: Ashok is helping tightly ring-fence the exact operational handoffs between Agent Ops, Data Ops, and Knowledge Ops).*

#### **Commercial Team 4: Data Ops (Includes Knowledge Ops)**
* **Structure:** Leadership groups **Knowledge Ops directly inside Data Ops** so all project data readiness (both structured tables and unstructured PDFs/graphs) lives under one roof.
* **Part A — Structured Data Ops (Led by Chandru's Pod):**
  1. **AWS Redshift (OLAP / Read-Heavy Analytical Store):** Houses the Healthcare Integrated Data Model powering **Revenue Intellect (RI)**—patient demographics, claim headers, service lines, CPT/DRG codes, billed/paid amounts, and CARC/RARC denial history. Optimized for analytical SQL reads, *not* live interactive writes.
  2. **New ODS Postgres (OLTP / Write-Heavy Transactional Store):** Newly stood up Postgres database optimized for fast, atomic transactional writes (`INSERT`/`UPDATE`). Powers operational workflow tools like **RCMOS** where 350+ operators and agents are constantly claiming worklist items, filling forms, and updating account statuses in real time.
* **Part B — Unstructured Knowledge Ops (Ontology & Graph Pipelines):**
  1. **Healthcare RCM Ontology in Neo4j:** Defines the graph nodes and relationships across the healthcare revenue cycle (*Parent Payer -> Payer Plan [UHC, Optum, Medicaid] -> Line of Business [Commercial, Medicare, Medicaid] -> Facility / Provider / DRGs / CPT Procedures*).
  2. **PolicyBot Snowflake Pipeline:** Automated pipeline connected to a third-party scraper (**PolicyBot**) via a **Snowflake data share** that ingests **200,000+ public insurance payer policies**, chunks the PDFs, extracts medical entities/codes, and populates **Neo4j** (relationships) + **PGVector** (text chunks).
  3. **Client-Specific Document & Contract Ingestion:** Ingesting client-specific confidential payer-provider contracts (300+ PDFs with complex amendment lineages where newer amendments partially supersede base contracts) and payer Excel rate sheets.

---

### PILLAR 2: THE DOMAIN PRODUCT / DOMAIN AGENT TEAM (Beholden to the Release Cycle — "The Catcher's Mitt")

* **Why This Pillar is Critical:** This is the bridge between fast, messy Commercial client work (Pillar 1) and permanent, supportable enterprise software. Unlike Pillar 1 (which is beholden to an 8-week client clock), **Domain Product is beholden to the formal Software Release Cycle and CTS / MEC security certification.**
* **Current Leadership Dynamic:** Right now, Spencer owns *both* the Commercial FDE Team and the Domain Product Team. While long-term there may need to be a "separation of church and state" between the two, having one leader over both right now enforces strict accountability—preventing the FDE group from building unmaintainable local science projects and chucking them over the fence with no way to support them.
* **Core Function ("The Catcher's Mitt for the FDE Team"):**
  * Focuses on **Healthcare Domain-Specific Products**—specifically **Revenue Cycle** (such as **RCMOS [Rev Cycle Operating System]**, **Revenue Intellect**, **Denial Resolution Agents**, and **Underpayment Adjudication Engines**).
  * **How the "Catcher's Mitt" Works in Practice (Two Concrete Examples):**
    1. **Example 1 — Catching & Generalizing Duplicate FDE Builds (The Web-Scraper Case):**
       * The FDE pod at **CommonSpirit (CSH)** builds a web-scraping capability to pull ADR denial info from payer portals.
       * The FDE pod at **Kaiser Permanente (KP)** builds a similar web-scraping capability to pull Claim Status from payer portals.
       * The **Domain Product Team** looks across both engagements and says: *"We have two FDE teams creating the same underlying capability."*
       * Domain Product catches that code, separates what is reusable from what is client-specific, takes it through the **CTS / MEC security release cycle**, and turns it into **4 certified, extendable templates** (e.g., 1 core Payer Web-Scraping capability + specific templates for ADR vs. Claim Status) so the next FDE pod can pull it off the shelf on Day 1.
    2. **Example 2 — Productizing a Standalone POC (The UF Health Underpayments Case):**
       * Gray's FDE pod builds a working 4-module Underpayments POC at UF Health (Patient/Claim Redshift lookup, Contract Workspace, Rate Sheet lookup, and SQLite DRG/Outlier Scenario Calculator + Appeal Letter generator).
       * Instead of leaving that app stranded on Gray's `localhost` laptop, **Domain Product** catches the proven modules, hardens the Contract Lineage and Rate Sheet ingestion, pushes the app through MEC, and releases it as an official supported capability for future clients like **BJC** or **Keck**.
  * **Dual Output of Domain Product:**
    1. **Creating Core Extendable Domain Capabilities** (taken through CTS/MEC).
    2. **Certifying Field Agents & Skills** built by FDE pods so other FDE pods can reuse them safely via the platform gallery.

---

### PILLAR 3: THE DOMAIN PLATFORM TEAM (Beholden to the Release Cycle — Ted Davis, Anand Naidu & Yingchi)

* **Naming & Political Rule:** Must always be referred to as **"Domain Platform"** (never just "Platform") to avoid turf wars with Deloitte's central corporate IT group (**IDT**), who will object if they think LSHC is building a generic tech platform. By framing it strictly as **Healthcare Domain Platform**, it is positioned as healthcare-specific enabling infrastructure.
* **Core Function:**
  * Builds and maintains **cross-healthcare foundational capabilities** on a formal release cycle that enable **ALL healthcare domains and functions**—not just Revenue Cycle, but also Hospital Supply Chain, Clinical Operations, etc.
* **What Lives in Domain Platform (vs. Domain Product):**
  * *Rule of Thumb:* If a capability is strictly specific to Revenue Cycle billing rules (like DRG Outlier math or RCMOS denial queues), it lives in **Domain Product**. If it is an enabling capability usable across *all* healthcare domains, it lives in **Domain Platform**.
  * **Specific Capabilities Owned by Domain Platform:**
    1. **Agent Foundry Portal:** The central registry and governance hub where FDEs register agents (via **AWS Bedrock AgentCore ARNs** or **Langflow** POCs), submit modular **Markdown Skills** (via GitHub Pull Requests), and discover certified agents/skills/tools.
    2. **Agent Desk (`AG-UI` Protocol & `A2UI` Component Catalog — Tiers 0 to 3):**
       * The built-in operator execution surface inside Agent Foundry:
         * **Tier 0:** Simple text-in, text-out chat box.
         * **Tier 1:** Free-text input with live **`AG-UI`** event streaming (showing real-time tool progress and run history).
         * **Tier 2:** Typed JSON input schema (renders a structured form) over standard HTTP, mapped to default **`A2UI`** output tables/cards.
         * **Tier 3:** Full supervised Human-in-the-Loop queue using **`AG-UI` interrupt/checkpoint events** (allowing an agent run to pause mid-workflow, maintain state for days, wait for an operator to click **Approve / Reject / Edit** with a reason in the certified **`A2UI`** catalog, and resume execution).
    3. **The 4 GitHub Starter Templates & Harness Standards (Built with Yingchi & Jeremy):**
       * Standardized code repositories (`simple_http`, `deep_http`, `simple_agui`, `deep_agui`) built on **LangChain / LangGraph Deep Agents** and hosted on **AWS Bedrock AgentCore**, giving FDEs a pre-wired starting point for orchestrators, skills, and sub-agents.
    4. **LiteLLM / AgentCore MCP Gateway:** Secure, tenant-isolated gateway exposing platform-owned **Tools** (such as the Revenue Intellect Redshift/OpenMetadata MCP and the Neo4j Knowledge Graph MCP).
    5. **Cross-Healthcare Shared Services:** Public Payer Policy data infrastructure (**PolicyBot**), **AI Voice Telephony** capabilities on Data Studio, and evaluating **Lowdefy / Appsmith** (config-first YAML/JSON web apps that can be certified once through MEC so future FDE UIs count as "Content" like Superset dashboards).

---

## PART 3: END-TO-END SWIMLANE — HOW A USE CASE MOVES ACROSS ALL TEAMS

When walking a real use case (such as **CommonSpirit Denials**, **CSH/KP Web-Scrapers**, or **UF Health Underpayments**) from initial client conversation to permanent platform asset, the work flows left-to-right across the teams in 6 steps:

1. **Step 1 — Engagement Intake & Expectation Setting (`Customer Success` + `Project Team`):**
   * Customer Success (Maggie's team) and/or the Consulting Project Team engage the client.
   * They set hard boundaries upfront: the FDE pod will operate lightweight and deliver **live working software demos every 2 weeks** (no weekly fluff status PowerPoints). If the client needs hospital org redesign (e.g., reorganizing queues by Payer vs. CARC) or change management, the Consulting Project Team scopes that as a separate consulting track.
2. **Step 2 — Data Wiring & Functional Scoping (`Data Ops / Knowledge Ops` + `FDPM`):**
   * **Data Ops** ensures structured claim data in **Redshift (OLAP)** and transactional queues in **ODS Postgres (OLTP)** are accessible, and **Knowledge Ops** syncs relevant payer policies/contracts in **Neo4j + PGVector**.
   * The **FDPM** interviews client SMEs/operators, extracts the exact revenue cycle SOPs, and maps the functional requirements fast enough to feed the engineers.
3. **Step 3 — Rapid Sprint Build & 2-Week Live Demos (`Delivery FDEs`):**
   * The **Delivery FDE** clones one of the **4 GitHub Starter Templates** (`deep_http` or `deep_agui`) into VS Code / Claude Code.
   * **Hybrid Build Pattern:** To keep latency fast (milliseconds instead of 3-minute multi-agent waits) and token cost under `$1.00/account`, the FDE implements structured data fetches and pricing math in **deterministic Python/SQL** (e.g., Account JSON Builder or SQLite DRG/Outlier pricing engine), and pairs a **LangGraph Deep Agent** with modular **Markdown Skills** and isolated **Policy/Contract Sub-Agents** on **AWS Bedrock AgentCore**.
   * The FDE "dresses the naked agent" using the appropriate surface for the engagement (Headless ARN into RCMOS, Agent Desk Tiers 1–3, Lowdefy YAML, or bespoke React workspace) and demos live working progress to the client every 2 weeks.
4. **Step 4 — Production Runtime & Feedback Loop (`Agent Ops` + `Domain Operators`):**
   * **Domain Operators** (either Deloitte's 350+ BPaaS operators in RCMOS at CSH, or hospital staff at UF Health) work accounts using the agent's recommendations and appeal letters, clicking Approve or Override.
   * **Agent Ops** monitors execution traces, latency, token spend, and operator override annotations in **Langfuse** to continuously refine the Skills.
5. **Step 5 — "The Catcher's Mitt" & MEC Productization (`Domain Product Team`):**
   * When an FDE pod builds a net-new capability during a sprint (like the CSH/KP web-scraper or UF Health's 4 underpayment modules), **Domain Product** catches it so it doesn't stay stranded on `localhost`.
   * Domain Product strips out client-specific hardcoding, takes the capability through **CTS / MEC security compliance** on a formal release cycle, and packages it into **certified Rev Cycle templates** or core **RCMOS** modules.
6. **Step 6 — Cross-Healthcare Registry & Reuse (`Domain Platform Team`):**
   * Certified agents (registered via AgentCore ARN), reusable Skills (merged via GitHub PR), and core cross-healthcare tools are published into **Agent Foundry / Data Studio**.
   * When the next FDE pod lands at the next hospital (e.g., BJC or Keck), they pull those certified templates directly off the shelf—extending the platform rather than building from scratch.

---

## PART 4: INSTRUCTIONS FOR CLAUDE — HOW TO GENERATE THE VISUAL SLIDE DECK FROM THIS DOCUMENT

Use the exhaustive context above to build an executive, information-dense **16:9 Widescreen HTML Slide Deck** (no vertical scrolling inside slides, using clean CSS grid layouts, muted matte-slate/warm-paper executive colors, and keyboard Left/Right arrow navigation):

* **Slide 1: Top-Down 3-Pillar Operating Model (Front-to-Back Architecture)**
  * Visual 3-column layout showing **Pillar 1: Commercial Function** *(Beholden to the Project/Client)*, **Pillar 2: Domain Product ("The Catcher's Mitt")** *(Beholden to the Release Cycle)*, and **Pillar 3: Domain Platform** *(Beholden to the Release Cycle)*.
  * Inside Pillar 1, clearly render **Customer Success (Maggie's Team)** as a vertical enabling bar spanning across **Project Team**, **FDE Team (FDPM, Delivery FDE, Presales FDE)**, **Agent Ops**, and **Data Ops (incl. Knowledge Ops)**.
* **Slide 2: Commercial Deep-Dive & The Hard Line Between Consulting vs. FDEs**
  * Detail the exact distinction between the **Project Team (Consulting)**, **Customer Success (Maggie)**, and the **FDE Team (FDPM, Delivery FDE, Presales FDE)**—highlighting the JHS lesson (no weekly status PowerPoints; strict 2-week live working demo cadence) and the org-redesign example (Payer vs. CARC queue restructuring belongs to Consulting, tech build belongs to FDE).
* **Slide 3: Domain Product ("The Catcher's Mitt") vs. Domain Platform (Ted & Anand)**
  * Explain how we solve the **UF Health `localhost` support problem** and the **CSH / KP duplicate web-scraper problem** by having Domain Product catch field FDE builds, run them through CTS/MEC release cycles, and turn them into certified Rev Cycle templates vs. what goes into Ted's cross-healthcare Domain Platform (Agent Foundry, Agent Desk Tiers 0–3, PolicyBot Neo4j Graph, Voice AI).
* **Slide 4: Comprehensive "Do's and Don'ts" Governance Matrix Across All Teams**
  * A dense, concrete table listing every team (Customer Success, Project Team, FDPM, Delivery FDE, Agent Ops, Data/Knowledge Ops, Domain Product, Domain Platform) with explicit bullets on **What They SHOULD Do** vs. **What They Should NOT Do**.
* **Slide 5: Master End-to-End Horizontal Swimlane (Walking Real Use Cases Across the Pillars)**
  * A visual 6-stage horizontal swimlane tracing **CSH Denials / RCMOS**, **CSH + KP Web-Scrapers**, and **UF Health Underpayments** from Step 1 (CS/Project Intake) -> Step 2 (Data Ops + FDPM) -> Step 3 (FDE 2-Week Sprint Build) -> Step 4 (Agent Ops + Operator HITL) -> Step 5 (Domain Product Catcher's Mitt & MEC) -> Step 6 (Domain Platform Reuse).

