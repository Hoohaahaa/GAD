# GAD ecosystem and domain map

## Purpose

This document defines the conceptual domains GAD needs to understand and coordinate. It is not a commitment to build every module or integration in the first release.

## 1. Product lifecycle domains

| Domain | Core questions | Typical participants | Typical systems / artefacts |
|---|---|---|---|
| Product intent | What are we making and why? | Founder, client, product manager, designer | Briefs, references, requirements |
| Product design | What should it look and behave like? | Industrial designer, UX/product designer | CAD, sketches, design reviews |
| Product engineering | How does it function and meet constraints? | Mechanical/product engineer | CAD, calculations, drawings |
| Materials & processes | What material and process are suitable? | Materials/process engineer, supplier | Material specs, process sheets |
| Tooling | What tools are needed to manufacture it? | Tool designer, mould maker | Mould CAD, BOM, tool drawings |
| Supply network | Who can supply each input? | Procurement, supplier | Quotes, lead times, certifications |
| Production planning | Where, when and how will it be made? | Planner, factory manager | Routing, capacity, schedules |
| Manufacturing execution | What is happening on the shop floor? | Operator, production manager | Work orders, machine data |
| Quality | Does output meet requirements? | Quality engineer, inspector | Inspection plans, NCR, CAPA |
| Commercial operations | What does it cost and earn? | Finance, sales, operations | Cost models, quotes, margins |
| Delivery & service | Where is the product and what happens after sale? | Logistics, service, customer | Shipment, warranty, field feedback |

## 2. Shared platform objects

GAD should connect these domains through shared entities: Product and Product Family; Project and Program; Requirement and Acceptance Criterion; Part, Assembly and Configuration; Engineering Artifact and Revision; Material and Process; Tool, Mould and Tool Component; Supplier and Capability; Machine and Work Centre; Operation and Routing; Quote, Cost Model and Purchase Order; Work Order and Production Batch; Inspection, Defect and Corrective Action; Decision, Approval and Evidence; Change Request and Impact Assessment.

Each entity requires stable identity, ownership, access scope, provenance, timestamps and version semantics.

## 3. Relationship model

A product is not a folder of files. It is a network of relationships. A requirement is satisfied by product features; a part uses a material and is made through a process; a process requires machines, tooling and supplier capabilities; a tooling design derives from a specific part revision; a cost estimate depends on material, cycle, tooling, volume and supplier assumptions; a production issue links to a batch, machine, material lot and design revision; a change request may invalidate drawings, tooling assumptions, quotes and inspection plans.

## 4. Cross-company coordination

GAD may connect multiple organisations around a shared product without exposing all their data to one another. Participants can include product owners, design partners, tooling workshops, material suppliers, contract manufacturers, quality providers and logistics partners. The platform must eventually support scoped workspaces, granular permissions, shared artefacts, private annotations, approval boundaries and auditable handoffs.

## 5. Existing system relationships

| System category | What it is good at | GAD's relationship |
|---|---|---|
| CAD | Geometry and design authoring | Link artefacts, context, requirements and revisions |
| CAE | Engineering simulation | Connect simulation results to decisions and evidence |
| PLM / PDM | Product data and lifecycle governance | Integrate product structures and controlled revisions |
| ERP | Finance, procurement, inventory and business transactions | Connect operational and commercial context |
| MES | Production execution and shop-floor tracking | Connect production events to product and engineering context |
| QMS | Quality processes and compliance records | Connect findings and corrective actions to revisions |
| SCM / procurement | Supply chain and sourcing | Connect supplier capabilities, quotes and lead times |

GAD must not imply that these categories are interchangeable. Actual integration scope depends on each customer's systems, APIs, licensing and data governance.

## 6. Platform modules — conceptual

1. **GAD Context** — product identity, requirements, decisions, evidence and history.
2. **GAD Engineering** — engineering artefacts, constraints, DFM and technical decisions.
3. **GAD Network** — organisations, suppliers, capabilities and relationships.
4. **GAD Operations** — cost, capacity, schedules, production and quality context.
5. **GAD Intelligence** — cross-domain reasoning, recommendations and impact analysis.
6. **GAD Connect** — integrations, APIs, events and data exchange.
7. **GAD Studio** — role-based experience and visual project environment.

Module names are working labels, not final product branding.
