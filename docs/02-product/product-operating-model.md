# GAD product operating model

## One workspace, multiple engineering modes
The user should not navigate a collection of unrelated mini-apps. GAD presents one project workspace and activates specialised modes as the project matures.

### Modes
1. **Define:** requirements, intent, references, constraints and acceptance criteria.
2. **Design:** geometry generation, parametric editing, assemblies and drawings.
3. **Engineer:** material/process selection, DFM, tolerances and validation.
4. **Tool:** mould architecture, core/cavity, parting, sliders/lifters, gates/runners, cooling and ejection.
5. **Prepare:** BOM, manufacturing drawings, CAM handoff and documentation.
6. **Connect:** APIs, PLM/ERP, suppliers, machine capabilities and production feedback.

## The project state machine
Draft → Requirements clarified → Concept → Geometry valid → Parametric → Engineering review → DFM reviewed → Tooling review → Production validated → Released.

Transitions require evidence and may require human approval. A project can branch or return to an earlier state; no status is inferred solely from an AI response.

## Agent model
Specialised agents should be scoped to jobs:
- Intent analyst
- Geometry planner
- CAD operator
- DFM analyst
- Tooling assistant
- Drawing/documentation agent
- Cost/quoting analyst
- Change-impact analyst
- Integration agent

Agents share the project graph but have explicit tool permissions. High-risk actions require approval. Agent outputs must include structured results, evidence, uncertainty and next actions.

## Human control
Users can inspect the plan before execution, approve individual operations, compare alternatives, branch a design, undo changes and export a review package. A “one-click generate everything” experience is not a substitute for controllability.

## Product telemetry
Track task completion, operation failures, human overrides, time per workflow, acceptance rate, rework and cost per project. Do not optimise for prompt volume or visually impressive outputs.
