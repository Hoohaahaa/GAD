# GAD — Vision and product thesis

## One-line definition
GAD is an AI-native industrial product-engineering platform that converts human intent and engineering inputs into traceable, editable, manufacturable product definitions, and progressively connects those definitions to tooling and production.

## The ambition
The long-term ambition is a general system between the person who wants to make something and the industrial systems that make it. A user can describe a product in natural language, attach images/sketches/CAD, specify function, material, process, budget and production volume, then iteratively converge on an engineered design. GAD keeps manufacturing constraints active from the beginning rather than checking them only after a shape has been generated.

The platform may ultimately expose its capabilities as:
1. A human-facing engineering workspace.
2. A set of specialised engineering agents and services.
3. An API for other software, engineering teams and production systems.
4. A workflow/orchestration layer connecting CAD, CAE, CAM, PLM, ERP, quoting and shop-floor systems.

## The product is not
- Not merely text-to-image or text-to-3D.
- Not a replacement for every CAD/CAE/CAM package on day one.
- Not an autonomous engineer whose output can be trusted without verification.
- Not a marketplace or generic chatbot as its primary value proposition.
- Not a universal manufacturing platform in its first release.

## Core differentiation hypotheses
1. **Manufacturing-aware intent capture:** process, material, tolerance, volume, cost and functional constraints are structured before geometry is committed.
2. **Persistent engineering context:** requirements, geometry, decisions, checks, revisions and manufacturing knowledge share a traceable project model.
3. **Editability and design intent:** output is not only a mesh; it preserves parameters, features, constraints and revision history where the selected CAD backend supports them.
4. **Process-specific reasoning:** DFM and tooling logic is tied to actual manufacturing processes and explicit rules.
5. **Human-in-the-loop validation:** uncertainty, assumptions, failures and approvals are visible.
6. **Interoperability:** open engineering formats and integrations reduce lock-in and fit existing workshops.

## Initial wedge
Plastic injection-moulded components, with independent mould-making workshops as the first customer hypothesis. First deliverables are editable CAD and drawings, then DFM and selected mould-design tasks. Full mould automation is a long-term objective, not an MVP claim.

## Expansion logic
- Injection moulding: initial process and learning loop.
- Die casting: adjacent tooling/process family after process-specific expertise and validation.
- Ceramics/porcelain: evaluate separately; tooling, shrinkage, firing, material behaviour and process chain differ substantially.
- Other processes: add only when a repeatable customer problem, data access, engineering rules and economic case exist.

## Founder fit
The founder brings industrial-design education and exposure to porcelain/ceramics, plastic injection, printing and packaging, plus approximately five years of UI/UX/product-design work. This supports product discovery, workflow design and access to manufacturing conversations. It does not substitute for a qualified mechanical/tooling engineering team.

## Strategic principle
**Every major capability must earn its place through a customer workflow, a measurable engineering outcome, and a validation method.**
