# GAD
### Generative Applied Design — working project

**A platform for turning human intent into manufacturable products.**

GAD is an ambitious, modular industrial product-engineering platform. It connects requirements, computational design, parametric CAD, manufacturing knowledge, validation, tooling, and production systems in one traceable workflow.

> **Product thesis:** GAD should not stop at generating geometry. It should understand what a product must do, how it can be made, what must be validated, and how its engineering definition reaches production.

## Current strategy

- **Initial manufacturing wedge:** plastic injection-moulded parts.
- **First paying customer hypothesis:** independent mould-making workshops.
- **First commercial sequence:** editable parametric CAD + engineering drawings, followed by DFM and progressively automated mould engineering and manufacturing documentation.
- **Later process expansion:** die casting, then selected ceramics/porcelain workflows where the process economics and technical fit justify it.
- **Not in the initial scope:** garment pattern generation, general-purpose entertainment, or a claim to automate every industrial process.
- **Interface direction:** a precise engineering workspace with a distinctive computational-visual layer — WebGL, particle fields, fields/forces, spatial interaction — never at the expense of clarity, performance, or engineering trust.

## Start here

1. [Vision and product thesis](docs/01-strategy/vision.md)
2. [Opportunity assessment](docs/01-strategy/opportunity-assessment.md)
3. [Product definition and workflow](docs/02-product/product-definition.md)
4. [System architecture](docs/03-architecture/system-architecture.md)
5. [Engineering scope and feasibility](docs/04-engineering/feasibility-and-scope.md)
6. [Market and customer discovery](docs/05-market/customer-discovery-iran.md)
7. [Business model and go-to-market](docs/06-business/business-model.md)
8. [Funding plan and value per billion](docs/07-funding/capital-plan.md)
9. [Roadmap and validation gates](docs/08-roadmap/roadmap.md)
10. [UX and interface principles](docs/09-experience/interface-principles.md)
11. [Risks and open questions](docs/10-governance/risks-and-open-questions.md)
12. [Decision log](docs/10-governance/decision-log.md)

## Status and evidence policy

This repository is the source of truth for the product thesis and evolving decisions. It deliberately distinguishes:
- **Confirmed:** decisions explicitly made by the founder.
- **Hypothesis:** plausible but unvalidated assumptions.
- **Evidence needed:** claims requiring interviews, measurements, technical tests, or reliable external sources.

No market-size, customer-count, performance, accuracy, or revenue figure should be presented as fact unless its source, date, geography, definition, and calculation are documented. Do not convert a global CAD market estimate into a mould-design market estimate without a defensible segmentation method.

## Naming

GAD is the repository/project codename, not yet a validated final brand expansion. The name, trademark availability, domain availability, and pronunciation should be tested separately before public launch.

## Working principles

- Start narrow; architect for expansion.
- Build on proven geometry/CAD kernels and manufacturing software where possible; do not train a CAD kernel from scratch.
- Treat AI as an orchestrator and reasoning layer, not as the source of truth for geometry or safety-critical engineering.
- Preserve design intent, constraints, provenance, versions, and human approvals.
- Never claim “production-ready” without process-specific validation and accountable engineering review.
- Measure customer value in engineering hours, iteration cycles, rework, scrap risk, and time-to-quote — not only generated-model quality.
