# Product definition and user workflow

## Primary user
Initially: a mould-design engineer or owner/engineer at a small-to-mid-sized injection-mould workshop. Secondary users include product manufacturers and industrial design/engineering offices.

## Core job
“Help me turn a part brief or existing part into a manufacturability-reviewed, editable engineering definition and a reliable starting point for mould design — without losing the assumptions and decisions.”

## Project lifecycle
1. **Create project:** text, voice, image, sketch, CAD upload or API.
2. **Clarify intent:** GAD asks for missing functional, dimensional, material, process, volume, budget and quality requirements.
3. **Create requirement record:** structured requirements with source, confidence, units and unresolved questions.
4. **Choose manufacturing route:** compare candidate processes and explain trade-offs. Initially focus on injection moulding.
5. **Generate design candidates:** geometry generated through deterministic CAD/geometry tools; AI proposes parameters and operations.
6. **Edit and version:** conversational edits plus direct parameter/feature editing; every revision is diffable and reversible.
7. **Run checks:** geometry validity, draft, wall thickness, undercuts, parting feasibility, shrinkage assumptions, gate/ejection considerations and other scoped checks.
8. **Review:** human engineer accepts, rejects or modifies findings; unresolved risks remain visible.
9. **Prepare tooling work:** progressively create parting surfaces, core/cavity concepts, mould layout and selected components.
10. **Deliver:** CAD, drawings, reports, BOM and manufacturing documentation in supported formats.
11. **Connect:** API/integrations to CAD, CAM, PLM, ERP, quoting and production tools.

## MVP boundary
The MVP should not claim universal text-to-product-to-mould automation. It should demonstrate one end-to-end workflow for a bounded class of plastic injection parts.

Candidate MVP:
- Import STEP (and optionally native files only where licensed/API-supported).
- Capture and structure part requirements.
- Inspect/repair supported geometry.
- Create or modify a limited set of parametric features.
- Generate engineering drawings with human review.
- Run a documented set of injection-mould DFM checks.
- Produce a structured report with evidence, assumptions and severity.
- Demonstrate a limited mould-design assist task selected with a partner workshop.
- Export STEP, DXF/PDF drawings and project report.

## User-facing promise
“From part intent to a manufacturing-aware engineering workflow — with editable geometry, traceable decisions and expert-controlled outputs.”

## Not in MVP
- Fully autonomous complex mould design.
- Guaranteed simulation accuracy.
- Direct unattended CNC execution.
- Every material and manufacturing process.
- Full replacement of SolidWorks, CATIA, NX, Creo, Rhino or Autodesk products.
- Claims that an AI-generated design is certified or safe without required engineering approval.

## Success measures
Use baselines from customer discovery rather than invented targets:
- Engineer-hours per part or revision.
- Time from brief/STEP import to first reviewable CAD.
- Number of manual iterations.
- DFM issues detected before tooling.
- Reported time-to-quote.
- Percentage of generated features accepted without modification.
- Rework, scrap or tool-change events where measurable.
- Repeat usage and willingness to pay.

## Product architecture principle
The user should experience one coherent workspace, while underlying CAD, DFM, simulation and manufacturing capabilities remain modular services with explicit contracts.
