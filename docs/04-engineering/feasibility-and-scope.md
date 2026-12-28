# Engineering feasibility and scope

## Reality check
A compelling visual 3D model is not equivalent to an editable engineering model. An editable CAD model is not equivalent to a manufacturable part. A manufacturable part is not equivalent to a validated mould. A mould concept is not equivalent to a proven production tool.

GAD must make these maturity levels visible.

## Maturity ladder
- **L0 — Visual concept:** image or mesh for communication.
- **L1 — Geometrically valid:** watertight/valid geometry within supported kernel checks.
- **L2 — Parametric/editable:** features and parameters can be changed predictably.
- **L3 — Engineering-defined:** dimensions, materials, tolerances, interfaces and requirements are explicit.
- **L4 — Process-reviewed:** process-specific DFM checks completed with assumptions and findings.
- **L5 — Tooling-reviewed:** mould/tool concept reviewed by a qualified engineer.
- **L6 — Production-validated:** simulation, trial and measurement evidence meet agreed acceptance criteria.

Never label L0–L4 output “production-ready”.

## First process: plastic injection moulding
Initial DFM checks to investigate with practitioners:
- nominal wall thickness and variation;
- draft angles;
- ribs, bosses and transitions;
- undercuts and side actions;
- parting-line feasibility;
- gate and runner implications;
- weld/knit lines and air traps;
- shrinkage and material assumptions;
- cooling and cycle-time considerations;
- ejection and deformation risks;
- tolerance stack and critical dimensions.

The system must distinguish deterministic geometric checks from heuristic recommendations and simulation-dependent conclusions.

## Mould engineering scope
Mould design includes more than subtracting a part into core and cavity. It can involve mould base selection, cavity count, layout, parting surfaces, inserts, sliders/lifters, gates/runners, cooling circuits, venting, ejection, guiding, clamping, machine compatibility, steel/material selection, machining strategy, tolerances and maintenance. These decisions depend on part geometry, resin, machine, volume, quality, cost and workshop conventions.

Therefore:
- Start with one bounded family of parts and one partner workshop.
- Capture the workshop's actual design standards and preferred components.
- Build checklists and assisted design operations before claiming full automation.
- Require engineer approval for critical tooling decisions.
- Compare generated output against accepted historical designs and physical trials.

## Die casting
A later process module, not a toggle on injection moulding. It needs separate rules for alloy, thermal behaviour, die temperature, filling, solidification, porosity, venting, cooling, ejection, die strength and machine constraints.

## Ceramics and porcelain
Potential future vertical, but not a simple extension of injection moulding. Shrinkage, moisture, drying, firing, glaze, deformation, mould material, casting/pressing process and kiln profile create a distinct engineering model. Founder experience is useful for discovery, not proof that the current platform should include it in MVP.

## Garment patterns
Do not include garment pattern generation in GAD's initial product scope. It has different users, geometry, body measurement, grading, fabric behaviour and production workflows. Keep it as a separate opportunity, not a feature that dilutes the industrial tooling thesis.

## Build-versus-integrate
- Use an established geometry kernel rather than writing a CAD kernel.
- Evaluate open-source and commercial CAD automation options with licensing review.
- Use external solvers where appropriate; build adapters and workflow intelligence.
- Build GAD's differentiation in intent, project graph, process knowledge, orchestration, validation UX and workflow integration.
- Do not train a foundation model or custom geometry model before data and evaluation justify it.

## Technical spikes
1. STEP import, topology inspection and robust export.
2. Scripted parametric feature generation for a narrow part family.
3. Conversational edit mapped to explicit parameter/feature operations.
4. Draft and wall-thickness checks with explainable evidence.
5. One mould-assist workflow agreed with a workshop.
6. Drawing generation and revision comparison.
7. Benchmark on permissioned historical parts and engineer-reviewed expected results.

## Acceptance criteria
Each spike must have reproducible test files, expected outputs, failure cases, runtime measurement, human review and a documented limitation list.
