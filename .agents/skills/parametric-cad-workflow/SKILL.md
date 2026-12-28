---
name: parametric-cad-workflow
description: Plan, generate, inspect, edit and export parametric CAD using deterministic geometry tools and a supported CAD kernel. Use for GAD geometry and CAD tasks.
---

# Parametric CAD workflow

## Inputs
Structured engineering brief, target part family, dimensions, units, material assumptions, supported kernel and export requirements.

## Workflow
1. Check that requirements are sufficient for the selected operation.
2. Select a supported kernel/backend based on license, deployment and feature support.
3. Create an explicit operation plan before geometry execution.
4. Generate geometry using deterministic kernel operations; do not treat an image or mesh as parametric CAD.
5. Validate topology, units, dimensions, constraints and feature dependencies.
6. Preserve parameters and feature history where supported; record limitations where reconstruction is approximate.
7. Export neutral formats and reopen exported files to verify them.
8. Store kernel/version, parameters, operation log, warnings and geometry hash in the project graph.

## Output
Native/neutral CAD artifacts, parameter and feature manifest, validation report, known limitations and revision diff.

## Failure modes
Stop and report invalid topology, unsupported features, ambiguous dimensions, failed regeneration or export mismatch. Never hide a failed operation with a successful-looking render.
