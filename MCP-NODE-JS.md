End-to-End Cross-Team Swimlane: How a Solution Flows Across the 6 Functions
1,000-Foot Operating View
Function / Team
Stage 1: Data & Foundation
Stage 2: Platform & Tooling
Stage 3: Field Build & Governance
Stage 4: Runtime & Operations
1. Data Ops
Structured Data (Chandru)
EHR & Claim Ingestion
Ingests hospital 837/835 claims, accounts, billing & denial codes into Data Studio.
Redshift (OLAP Store)
Analytical read-heavy tables powering Revenue Intellect (RI) queries.
New ODS Postgres (OLTP)
Write-optimized transactional store built for high-frequency state updates.
Atomic Queue State
Receives live operator/agent writes from RCMOS work queues.
2. Knowledge Ops
Unstructured Data & Ontology
PolicyBot Snowflake Share
Scrapes & syncs 200,000+ public payer policies via Snowflake data share.
Healthcare RCM Ontology
Maps Payer → Plan (UHC/Optum) → LOB → Facility hierarchy in Neo4j.
Chunking & Entity Extraction
Extracts DRGs, CPTs & modifiers into Neo4j Graph + PGVector chunks.
Client Document Upload
Super-admin ingestion for client-specific confidential PDFs/contracts.
3. Product & Platform
Anand, Ted, Yingchi, Karthik
MCP Gateway (LiteLLM)
Exposes secure platform-owned tools (RI Redshift MCP & Neo4j Graph MCP).
4 GitHub Starter Templates
Provides simple_http, deep_http, simple_agui, deep_agui repos.
Agent Foundry Registry
Registers Langflow POCs or AgentCore ARNs + Skills (via GitHub PR).
Agent Desk (Tiers 0–3)
Renders workflows via AG-UI streaming & A2UI component catalog.
4. Forward Deployed Eng
Ashok, Gray, Jeremy, Amit
6–8 Wk Client Discovery
Maps SME/operator workflows (e.g., CSH Denials, UF Health Underpayments).
Deterministic + Custom Tools
Builds SQLite pricing engines, Account JSON builders & custom retrievers.
Code-First AgentCore Build
Uses Claude Code + LangGraph Deep Agents + Markdown Skills & Sub-Agents.
UI Delivery ("Dressing")
Deploys via Agent Desk, Lowdefy, RCMOS ARN, or custom React workspace.
5. Agent Ops
Governance & Certification
Observability (Langfuse)
Tracks tool/skill call traces, latency, and token cost per claim (<$1 target).
Evaluation & Quality Gates
Validates accuracy thresholds & security guardrails (Doppler, OAuth, PR scans).
Agent & Skill Certification
Reviews FDE-built Skills & Agents to promote from client to platform gallery.
Platform Gap Feedback Loop
Flags missing connectors/retrievers (e.g., Contract Lineage) back to Platform.
6. Domain Operators
BPaaS (Jay) & Client Analysts
Queue Ingestion
Receives prioritized worklists of denied or underpaid claims in RCMOS / UI.
Assisted Review (HITL)
Reviews AI root cause, policy citations, scenario math & draft appeal letters.
Approve / Override Feedback
Clicks Approve/Reject/Edit; annotations write back to Langfuse to refine Skills.
Downstream Execution
Submits appeal letters or rebills claims in Epic EHR / Payer Portals.