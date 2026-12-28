# GAD agent and specialist map

## Important distinction

GAD needs both **software agents** and **human specialist roles**. An agent is not a replacement for a discipline. It is a bounded software capability that helps a qualified person or team work with shared context.

## Agent families

### A. Product context agents
- **Intent Analyst:** structures briefs, references, constraints and acceptance criteria.
- **Product Context Curator:** maintains the product graph, terminology, provenance and unresolved questions.
- **Decision Historian:** links decisions to evidence, owners, alternatives and affected revisions.

### B. Engineering coordination agents
- **Engineering Coordinator:** identifies dependencies, missing inputs and next responsible roles.
- **CAD Context Agent:** interprets metadata and relationships from connected CAD artefacts; it does not claim to replace the CAD kernel.
- **Change Impact Analyst:** identifies potentially affected parts, drawings, tooling, suppliers, costs and approvals.
- **DFM Review Assistant:** organises scoped manufacturability findings with rule versions and evidence.

### C. Industrial operations agents
- **Tooling Workflow Assistant:** coordinates tooling tasks, dependencies, reviews and documentation.
- **Supplier Intelligence Agent:** structures supplier capabilities, quotes, lead times and evidence.
- **Cost & Scenario Analyst:** compares cost scenarios and exposes assumptions.
- **Production Context Analyst:** connects production status and events to the product context.
- **Quality & Feedback Analyst:** links inspection outcomes, defects and corrective actions to revisions.

### D. Platform and governance agents
- **Integration Steward:** monitors mappings, data contracts and synchronisation health.
- **Permission & Data Steward:** checks access boundaries and data-sharing policies.
- **Evidence Auditor:** checks whether claims and recommendations have supporting sources.
- **Workflow Orchestrator:** routes work between agents and people under explicit permissions.

## Human specialist map

| Human discipline | Core responsibility |
|---|---|
| Product / industrial designer | Product intent, usability, form and design rationale |
| Mechanical / product engineer | Function, structure, dimensions and engineering constraints |
| Materials engineer | Material suitability and properties |
| Process engineer | Manufacturing process selection and process windows |
| Tooling / mould designer | Tool architecture, details and manufacturability |
| Toolmaker | Practical tool construction, fitting and workshop knowledge |
| Manufacturing engineer | Production method, routing and process capability |
| Production planner | Capacity, sequencing and delivery planning |
| Quality engineer | Inspection, acceptance and corrective action |
| Procurement / sourcing | Suppliers, cost, terms and lead times |
| Factory / operations manager | Operational priorities and execution |
| Finance / commercial lead | Cost, margin, investment and commercial decisions |

## Agent operating contract

Every agent definition should specify trigger and intended user; required inputs and data permissions; bounded responsibility and prohibited actions; tools and systems it may access; output schema and evidence requirements; uncertainty representation; human approval requirements; audit and revision behaviour; failure modes and escalation route; and success metrics.

## Cross-agent workflow example

A customer changes a part dimension. The Change Impact Analyst creates an impact hypothesis. The Product Context Curator resolves the exact part revision and linked requirements. The CAD Context Agent identifies dependent geometry and drawings where integration permits. The DFM Review Assistant identifies checks that may need rerunning. The Tooling Workflow Assistant flags potentially affected tooling components. The Cost & Scenario Analyst estimates commercial implications using explicit assumptions. The Engineering Coordinator assigns reviews to the appropriate people. The Decision Historian records approvals and the resulting revision.

No agent independently releases safety-critical engineering or production changes.

## Skills and roles are different

A **skill** is a reusable procedure. An **agent** is an accountable software actor that can invoke skills and tools within a defined permission boundary. A **human role** carries professional responsibility and approval authority.
