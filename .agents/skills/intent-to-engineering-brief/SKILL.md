---
name: intent-to-engineering-brief
description: Convert text, voice transcripts, images, sketches and uploaded CAD context into a structured, traceable engineering brief for GAD. Use when a new product or part project is created or requirements are incomplete.
---

# Intent to engineering brief

## Inputs
User intent; reference images/sketches; available CAD; target function; material/process preferences; volume, budget, environment, dimensions and constraints.

## Workflow
1. Separate explicit requirements, inferred assumptions and unknowns.
2. Ask only the highest-impact missing questions; do not silently invent dimensions or materials.
3. Normalise units and record source for each requirement.
4. Identify functional, geometric, material, process, cost, quality and regulatory constraints.
5. Suggest candidate manufacturing routes with trade-offs; do not select a route without user confirmation when it materially changes the design.
6. Produce a structured brief with acceptance criteria and unresolved risks.
7. Link every requirement to a source and later to geometry/features/checks.

## Output
- product/part summary;
- requirement table with ID, value, unit, source and confidence;
- constraints and assumptions;
- candidate processes;
- open questions;
- acceptance criteria;
- risk register.

## Validation
No invented critical dimensions, tolerances, material grades or certifications. Mark estimates as estimates. Preserve source images/files and revision IDs.
