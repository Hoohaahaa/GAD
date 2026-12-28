---
name: injection-mould-dfm
description: Review an injection-moulded part for scoped design-for-manufacturing risks and produce explainable findings. Use when evaluating a part for injection moulding.
---

# Injection mould DFM review

## Inputs
Validated geometry, units, material grade or explicit unknown, intended process, nominal volume, quality/tolerance requirements and available machine/workshop constraints.

## Workflow
1. Confirm units, scale, geometry validity and part orientation.
2. Record material and process assumptions; request missing critical inputs.
3. Run only checks supported by available geometry and rule data.
4. Evaluate scoped topics such as wall thickness, draft, ribs/bosses, undercuts, parting feasibility and ejection risks.
5. Separate deterministic geometric measurements from heuristics and simulation-dependent conclusions.
6. Highlight findings on the geometry and attach rule ID/version, measured value, threshold, severity and explanation.
7. Recommend review actions, not unverified guarantees.
8. Require qualified engineer review for critical findings and before tooling release.

## Output
DFM report, marked-up geometry references, assumptions, rule versions, severity, unresolved questions and approval state.

## Safety
Do not claim fill, warp, cooling, weld-line or cycle-time certainty without appropriate simulation and validated boundary conditions. Do not claim a part is production-ready from a checklist alone.
