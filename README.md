<div align="center">

# GAD

### سامانه هوشمندی و هماهنگی میان طراحی محصول و تولید صنعتی

**THE INTELLIGENCE & COORDINATION LAYER FOR THE INDUSTRIAL LIFE OF A PRODUCT**

*From product intent to industrial reality.*

</div>

<p align="center"><img src="assets/story/gad-signal.svg" alt="GAD — from product intent to industrial reality" width="100%" /></p>

---

## 00 / SIGNAL

A physical product begins as an idea. It becomes a design, an engineering definition, a set of materials, a tool, a production plan, a factory operation and eventually something used in the world.

But the knowledge and decisions behind that journey are scattered.

**GAD is the intelligence and coordination layer connecting that journey.**

> Autodesk helps create the design. GAD helps coordinate the life of the product.

GAD is not another CAD tool and does not aim to replace the specialist systems already used by engineers and manufacturers. It connects the context, decisions, people, data and operational systems around them.

---

## 01 / THE FRAGMENTED INDUSTRIAL WORLD

A product moves through disconnected environments:

| Product creation | Industrial engineering | Production network |
|---|---|---|
| Intent and requirements | Materials and processes | Suppliers and sourcing |
| Industrial design | CAD and simulation | Tooling workshops |
| Product definition | DFM and validation | Factory capacity |
| Design revisions | Tool and mould engineering | Production and quality |
| Product decisions | Drawings and BOM | Cost and delivery |

The problem is not simply that these teams use different software.

The deeper problem is that **context gets lost between systems and handoffs**:
- Why was this geometry chosen?
- Which requirements does this revision satisfy?
- Which tooling components are affected by a change?
- Can this supplier or machine actually make it?
- What will the change do to cost, lead time and quality?
- Which drawings, quotes and approvals are now out of date?

GAD is designed around these relationships.

---

## 02 / THE MISSING LAYER

GAD sits across existing specialist systems and connects their information through a shared product context.

| Existing systems | GAD | Industrial outcomes |
|---|---|---|
| CAD / CAE | Shared product context | Traceable engineering decisions |
| PLM / PDM | Cross-domain intelligence | Change impact visibility |
| ERP / MES | Workflow coordination | Connected operations |
| QMS / SCM | Supplier and capability context | Better handoffs and feedback |

GAD complements these systems. It does not assume that one new application should replace every system of record.

---

## 03 / THE PRODUCT GRAPH

A product is not a folder of files. It is a network of connected entities:

**Intent → Requirements → Design → Part → Material → Process → Tooling → Supplier → Machine → Production → Quality → Feedback**

Each connection carries meaning, ownership, evidence, status and revision history.

A change to one part can have consequences across tooling, supplier selection, cost, drawings, production planning and inspection. GAD's central opportunity is to make those relationships visible and actionable.

---

## 04 / ONE CHANGE. MANY CONSEQUENCES.

Imagine a product engineer changes one dimension.

That revision may affect:
- the geometry and dependent features;
- manufacturability assumptions;
- core and cavity details;
- tooling components and drawings;
- material or process assumptions;
- supplier quotations and lead times;
- production cost and schedule;
- inspection criteria and quality records.

Today, much of this impact may depend on people manually finding the right files, asking the right colleagues and remembering the right dependencies.

GAD's ambition is to maintain the context that makes those consequences discoverable.

---

## 05 / A CONNECTED INDUSTRIAL NETWORK

The product does not belong to one software package or one department.

It moves between product owners, designers, engineers, material suppliers, mould makers, manufacturers, quality teams and logistics partners.

GAD's long-term model is a controlled collaboration environment: organisations share the information required for a project without exposing everything they own.

This is not a public marketplace as a starting point. It is a product-centred network of trusted context, capabilities, responsibilities and handoffs.

---

## 06 / THE FIRST WEDGE

The initial commercial focus is **plastic injection-moulded products and the workflows around mould-making workshops**.

This is a deliberate entry point:
- a concrete industrial process;
- specialist knowledge and repeated engineering decisions;
- clear relationships between part geometry and tooling;
- downstream consequences involving suppliers, machines, cost and production;
- a reachable environment for founder-led customer discovery.

The first wedge is narrow. The platform architecture is designed to extend beyond it.

Die casting and other manufacturing processes are potential later domains, each requiring its own process knowledge and validation. They are not assumed to be interchangeable with injection moulding.

---

## 07 / THE PLATFORM HORIZON

GAD's conceptual platform is organised around connected domains:

| Domain | Responsibility |
|---|---|
| **GAD Context** | Product identity, requirements, decisions, evidence and history |
| **GAD Engineering** | Engineering artefacts, constraints, DFM and technical decisions |
| **GAD Network** | Organisations, suppliers, capabilities and relationships |
| **GAD Operations** | Cost, capacity, schedules, production and quality context |
| **GAD Intelligence** | Cross-domain reasoning, recommendations and impact analysis |
| **GAD Connect** | APIs, integrations, events and data exchange |
| **GAD Studio** | Role-aware workspaces and product lifecycle experience |

These are conceptual domains, not a claim that modules have already been implemented.

---

## 08 / PRINCIPLES

- **Connect, don't replace.** Respect specialist tools and existing systems of record.
- **Context before automation.** A useful agent needs reliable product, process and operational context.
- **Trace every decision.** Preserve sources, assumptions, owners, revisions and approvals.
- **Separate fact from inference.** Estimates and AI-generated hypotheses must never masquerade as verified engineering results.
- **Human accountability.** Qualified people retain approval authority for critical engineering and production decisions.
- **Start narrow, architect for expansion.** Prove value in a real industrial workflow before broadening the platform.

---

## 09 / EXPLORE THE THINKING

| Document | What it explains |
|---|---|
| [Platform thesis](docs/01-strategy/platform-thesis.md) | The category, opportunity and positioning |
| [Opportunity assessment](docs/01-strategy/opportunity-assessment.md) | Why this opportunity may matter |
| [Opportunity frontier](docs/01-strategy/opportunity-frontier.md) | Adjacent opportunities and hypotheses |
| [Product definition](docs/02-product/product-definition.md) | Product concept and workflows |
| [Product operating model](docs/02-product/product-operating-model.md) | Modes, states and human control |
| [Ecosystem and domain map](docs/03-architecture/ecosystem-and-domain-map.md) | The industrial world GAD connects |
| [System architecture](docs/03-architecture/system-architecture.md) | Conceptual platform architecture |
| [Engineering graph](docs/03-architecture/engineering-graph.md) | Shared product and engineering context |
| [Agent and specialist map](docs/03-architecture/agent-and-specialist-map.md) | Software agents and human expertise |
| [Feasibility and scope](docs/04-engineering/feasibility-and-scope.md) | Technical boundaries and assumptions |
| [Customer discovery — Iran](docs/05-market/customer-discovery-iran.md) | Initial customer discovery direction |
| [Business model](docs/06-business/business-model.md) | Commercial model hypotheses |
| [Capital plan](docs/07-funding/capital-plan.md) | Funding logic and use-of-funds thinking |
| [Roadmap](docs/08-roadmap/roadmap.md) | Strategic stages and validation gates |
| [Visual identity and storytelling](docs/09-experience/visual-identity-and-storytelling.md) | The visual and narrative direction |
| [Decision log](docs/10-governance/decision-log.md) | Recorded decisions |
| [Terminology atlas](docs/11-reference/terminology.md) | Product, industrial, business and investment vocabulary |

---

## 10 / PROJECT STATUS

This repository is currently a **strategy, architecture, product-definition and presentation workspace**.

It is not a running application, a deployed product or a completed engineering automation system.

The documents distinguish:
- **Confirmed direction:** decisions explicitly made by the founder.
- **Working hypothesis:** a plausible proposition requiring validation.
- **Evidence required:** a claim that needs interviews, measurements, technical proof or reliable external sources.
- **Future horizon:** a capability that belongs to the long-term platform vision, not necessarily the first product.

No market-size, customer-count, performance, accuracy or revenue figure should be presented as fact unless its source, date, geography, definition and calculation are documented.

---

<div align="center">

**GAD / PRODUCT CONTEXT FOR THE INDUSTRIAL WORLD**

سامانه‌ای برای پیوند دادن ایده، مهندسی، زنجیره تأمین و واقعیت تولید.

</div>
