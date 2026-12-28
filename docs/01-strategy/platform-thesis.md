# GAD — Platform thesis

## The category we are defining

**GAD is the intelligence and coordination layer between product creation and industrial production.**

GAD is not positioned as another CAD authoring tool, a replacement for established engineering systems, or a generic AI copilot. It is a product-to-production platform that connects the people, software, industrial knowledge, decisions, assets and operational systems involved in bringing a physical product into the world.

> Autodesk helps create the design. GAD helps coordinate the life of the product.

This is a strategic positioning statement, not a claim that GAD already performs every capability described here.

## The gap

A physical product passes through multiple domains: product intent and requirements; industrial design and engineering; CAD, simulation and documentation; materials and process selection; tooling and mould engineering; suppliers and procurement; production planning and factory operations; quality and corrective action; logistics, cost and commercial performance.

These domains use different tools, teams, files, vocabularies and sources of truth. Important decisions are distributed across CAD files, spreadsheets, email, messaging, ERP/PLM systems, workshop expertise and human memory.

The opportunity is not simply to put all these screens in one dashboard. It is to connect their underlying context: what a product is, why a decision was made, what changed, who is affected, what it costs, what must happen next and whether the result is ready to move downstream.

## The product promise

GAD aims to provide a persistent, traceable context for the industrial life of a product. It should help organisations understand product intent and constraints; coordinate engineering work across disciplines and organisations; connect design artefacts to materials, processes, tooling and production capabilities; understand the cost, schedule and impact of decisions; preserve provenance, approvals and revision history; identify downstream consequences when something changes; connect existing specialist tools; and learn from production and quality feedback.

## The platform model

- **Context layer:** product identity, requirements, decisions, evidence and revisions.
- **Engineering intelligence:** reasoning over geometry, constraints, process knowledge and change impact.
- **Coordination layer:** tasks, handoffs, approvals, responsibilities and dependencies.
- **Industrial operations context:** suppliers, machines, capacity, materials, cost, quality and production status.
- **Integration layer:** CAD, CAE, PLM, ERP, MES, QMS, procurement and supplier systems.
- **Experience layer:** role-aware workspaces and visual representations of the product lifecycle.

## What GAD is not

- Not a replacement for every CAD, CAE, PLM, ERP or MES system.
- Not a generic chatbot placed on top of manufacturing data.
- Not a marketplace as its initial product.
- Not an autonomous authority for safety-critical engineering decisions.
- Not a promise to automate every manufacturing process at launch.

## Initial entry point

The initial commercial wedge remains injection-moulded products and the workflows around mould-making workshops. This is a focused environment in which GAD can learn the real relationships between part design, tooling, supplier capability, cost, revisions and production outcomes. The wedge is a way into the platform, not the limit of the long-term vision.

## Strategic moat hypotheses

Potential defensibility may emerge from a structured, permissioned product-to-production context graph; accumulated process and supplier capability data; traceable decision and change histories; embedded cross-company workflows; integrations into existing engineering and operational systems; and feedback connecting design intent to real production outcomes. These are hypotheses to validate through customer discovery and deployment, not existing assets or guaranteed advantages.

## Architecture principle

GAD should be designed as a platform of connected domains, not a monolith of unrelated features. A common identity, semantic model, permission system, event history and evidence model should connect specialised modules.

The architecture must distinguish system of record from derived interpretation; deterministic engineering result from AI-generated hypothesis; verified fact from estimate; recommendation from approved decision; and internal data from shared supplier/customer data.

## Positioning in one sentence

GAD connects the intelligence, decisions and operational systems behind a physical product — from its original intent to its industrial life.
