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
