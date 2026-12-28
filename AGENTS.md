# GAD — Agent and contributor operating rules

## Mission
Help build GAD as a modular, evidence-led industrial product-engineering platform. The near-term wedge is plastic injection moulding; the long-term platform connects intent, engineering, tooling and production.

## Non-negotiable rules
1. Do not claim a geometry is manufacturable or production-ready without process-specific checks and qualified human approval.
2. Separate facts, hypotheses, estimates and founder decisions. Cite sources and dates for external factual claims.
3. Never invent market counts, customer names, savings, accuracy, performance or financial projections.
4. Preserve units, coordinate systems, tolerances, material/process assumptions and provenance.
5. Prefer deterministic geometry/CAD/engineering tools for exact operations. Use LLMs for interpretation, planning, explanation and orchestration.
6. Make every generated operation inspectable, reversible and versioned.
7. Do not use customer CAD or manufacturing data for training without explicit written permission.
8. Keep the MVP focused on injection-moulded parts and the first workshop workflow. Die casting and ceramics are expansion tracks; garment workflows are out of scope.
9. Do not add a dependency, CAD kernel, solver or vendor integration without checking license, deployment, API and data implications.
10. Do not optimise visual spectacle over engineering clarity, accessibility or low-end performance.

## Documentation workflow
- Read README and relevant docs before changing architecture or scope.
- Record material product/architecture decisions in `docs/10-governance/decision-log.md`.
- Update roadmap and risk register when scope or assumptions change.
- Market claims must include source, publication date, geography, definition and calculation.
- Budgets must state assumptions, currency, period and whether amounts are quotes or planning estimates.

## Skill usage
Project skills live under `.agents/skills/<skill-name>/SKILL.md`. A skill is a repeatable workflow, not a vague role description. It must state triggers, required inputs, steps, outputs, validation and failure modes.

## Engineering change checklist
- What user workflow does this improve?
- What engineering maturity level does it support (L0–L6)?
- What deterministic tool or source of truth is involved?
- What assumptions and units are required?
- How is correctness tested?
- What happens on failure or uncertainty?
- Can the user inspect, undo and approve the result?
- What customer evidence supports the work?
