<div align="center">

# GAD

### سامانه هوشمندی و هماهنگی میان طراحی محصول و تولید صنعتی

**The intelligence and coordination layer connecting product engineering with industrial production.**

</div>

<p align="center"><img src="assets/story/gad-signal.svg" alt="GAD — connected industrial product context" width="100%" /></p>

## In one sentence

**GAD connects the information, decisions and workflows surrounding a physical product — from its requirements and engineering definition to tooling, suppliers, manufacturing, cost and quality.**

It is designed to work alongside specialist CAD, CAE, PLM, ERP and manufacturing systems, not replace them.

## How to understand GAD

<pre>
PRODUCT INTENT
      ↓
REQUIREMENTS & DESIGN
      ↓
ENGINEERING DEFINITION
      ↓
MATERIALS · PROCESS · DFM
      ↓
TOOLING & SUPPLIERS
      ↓
MANUFACTURING & QUALITY
      ↓
COST · DELIVERY · FEEDBACK
</pre>

GAD maintains the shared context between these stages: what is being made, why decisions were taken, which revisions are current, who is responsible, what evidence supports a decision, and what downstream work may be affected by a change.

## The gap GAD addresses

Industrial work is distributed across specialist software, files, teams and organisations. The handoffs between them can lose requirements, revision context, decisions and dependencies.

GAD's proposed value is to make that context connected and usable across the product's industrial lifecycle.

| Existing tools | GAD's complementary role |
|---|---|
| CAD / CAE | Connect design artefacts to requirements, decisions and downstream dependencies |
| PLM / PDM | Extend product context across external organisations and operational workflows |
| ERP / MES | Connect engineering changes to cost, capacity and production context |
| Supplier and workshop systems | Make capabilities, responsibilities, quotes and handoffs part of the product context |

## First commercial entry point

**Plastic injection moulding — starting with mould-making workshops.**

The first product scope should focus on a bounded workflow where GAD can connect:
1. Part requirements and engineering inputs.
2. Part geometry, materials and manufacturing constraints.
3. DFM findings and unresolved engineering questions.
4. Mould project context, components and revision dependencies.
5. Drawings, supplier/workshop handoffs and cost-related information.

The platform vision is broader, but the first release must prove value in this specific environment. Die casting and other manufacturing processes are expansion opportunities, not assumed first-release capabilities.

## A practical example

A part dimension changes. GAD should help identify the linked requirements, geometry revision, DFM checks, mould components, drawings, supplier conversations and cost estimates that may need review.

It should show the source and confidence of each finding. It should not silently approve engineering changes or claim that a design is production-safe without validated checks and qualified human approval.

## Product model

| Domain | What it is responsible for |
|---|---|
| **Product Context** | Product identity, requirements, decisions, evidence and revision history |
| **Engineering Context** | Parts, geometry references, materials, processes, constraints and DFM |
| **Industrial Network** | Organisations, suppliers, workshops, capabilities and project relationships |
| **Operations Context** | Cost, capacity, schedules, production and quality information |
| **Intelligence & Workflow** | Cross-domain reasoning, impact analysis, task coordination and review |
| **Integration** | Connections to CAD/CAE, PLM/PDM, ERP/MES, file formats and APIs |

These are logical product domains, not a claim that separate software modules already exist.

## Architecture at a glance

The proposed architecture is centred on a persistent project/product context:

- **Experience:** project workspace, product view, task and review surfaces.
- **Intent and ingestion:** text, voice, images, sketches and imported engineering files.
- **Canonical product context:** structured entities, relationships, versions, decisions and evidence.
- **Engineering capabilities:** adapters and services for geometry, DFM, tooling, drawings and validated external solvers.
- **Intelligence and orchestration:** scoped AI agents that interpret, plan, call tools and explain results.
- **Integrations:** CAD/CAE, PLM/PDM, ERP/MES, suppliers and manufacturing systems.
- **Trust foundations:** permissions, auditability, provenance, approvals and data governance.

See [System architecture](docs/03-architecture/system-architecture.md) and [Engineering graph](docs/03-architecture/engineering-graph.md).

## What GAD is — and is not

**GAD is:**
- a product-context and coordination platform for industrial work;
- a connective intelligence layer across tools, teams and organisations;
- a system designed to make dependencies, decisions and change impact visible.

**GAD is not:**
- a replacement for Autodesk, Siemens or specialist CAD/CAE systems;
- an autonomous engineer whose output is automatically safe for production;
- a generic chatbot placed on top of manufacturing files;
- a public supplier marketplace as its initial product.

## Repository map

| Area | Contents |
|---|---|
| [00 — Start here](docs/00-start-here/README.md) | Reading guide and project status |
| [01 — Strategy](docs/01-strategy/platform-thesis.md) | Thesis, vision and opportunity assessment |
| [02 — Product](docs/02-product/product-definition.md) | Users, workflows and product boundaries |
| [03 — Architecture](docs/03-architecture/system-architecture.md) | Domain model, graph, agents and system structure |
| [04 — Engineering](docs/04-engineering/feasibility-and-scope.md) | Feasibility, constraints and technical scope |
| [05 — Market](docs/05-market/customer-discovery-iran.md) | Initial market and customer discovery |
| [06 — Business](docs/06-business/business-model.md) | Business model hypotheses |
| [07 — Funding](docs/07-funding/capital-plan.md) | Funding logic and use of funds |
| [08 — Roadmap](docs/08-roadmap/roadmap.md) | Staged validation and development |
| [09 — Experience](docs/09-experience/visual-identity-and-storytelling.md) | Repository presentation and interface principles |
| [10 — Governance](docs/10-governance/decision-log.md) | Decisions, risks and open questions |
| [11 — Reference](docs/11-reference/terminology.md) | Categorised terminology atlas |

## Status and evidence discipline

This repository is a **strategy, product-definition, architecture and investment-preparation workspace**. It is not a completed product or a working engineering automation platform.

Claims are separated into:
- **Confirmed direction** — explicitly agreed product decisions.
- **Hypothesis** — a proposition that still needs validation.
- **Evidence required** — a claim needing interviews, measurements, technical tests or reliable sources.
- **Future scope** — a longer-term capability, not a first-release promise.

Market sizes, customer counts, performance, accuracy, revenue and savings must not be presented as facts without a traceable source, date, geography, definition and calculation.

---

<div align="center">

**GAD / PRODUCT CONTEXT FOR INDUSTRIAL PRODUCTION**

از تعریف محصول تا هماهنگی مهندسی، تأمین و تولید.

</div>
