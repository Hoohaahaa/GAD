# Opportunity frontier — overlooked high-value workflows

This document identifies adjacent opportunities worth investigating. These are hypotheses, not commitments or validated market claims.

## 1. Engineering change intelligence
A customer asks for a small revision; the real cost is discovering every affected dimension, feature, mould component, drawing, BOM and process assumption. GAD could build a change-impact graph and produce a review package. This may be more defensible than raw geometry generation.

## 2. Manufacturability and quote intelligence
Workshops repeatedly estimate whether a part can be made, how complex the mould may be, what machine size/cavity count might be appropriate, and what drives cost or lead time. A quoting/feasibility assistant could be a valuable early paid workflow, provided estimates are clearly labelled and calibrated against workshop data.

## 3. Legacy CAD understanding
Many industrial workflows begin with an imported STEP/IGES file or imperfect model rather than a clean parametric source. Recognising geometry, reconstructing editable features, identifying missing dimensions and preparing a revision baseline could be a strong entry point.

## 4. Design-to-tooling change propagation
When the part changes, downstream tooling, drawings and checks must be revisited. A graph that identifies affected mould elements and re-runs relevant checks is a compelling platform capability.

## 5. Tolerance and inspection planning
Connect critical-to-quality dimensions, tolerances, measurement methods and inspection documentation. This creates a bridge from design intent to quality control, but requires standards and expert validation.

## 6. Workshop knowledge capture
Experienced toolmakers carry tacit rules and preferences. Capture approved workshop standards, preferred mould bases/components, machine constraints and recurring design decisions as versioned, permissioned knowledge. Do not pretend generic internet knowledge can replace this.

## 7. Supplier and machine capability graph
Represent actual workshop machines, tool sizes, materials, process limits, suppliers and lead times. This could make manufacturability recommendations more realistic and support routing to the right production partner. Start as structured data, not a marketplace.

## 8. Production feedback loop
With permission, connect trial reports, dimensional inspection, defects and tool modifications back to the original design. This creates a learning loop from engineering intent to actual production outcomes.

## 9. Digital thread and traceability
A persistent record from requirement → geometry → DFM → tooling → approval → revision → inspection. This may become the platform's central asset and enterprise value proposition.

## 10. Engineering workflow API
Expose stable, auditable operations to existing CAD/PLM/ERP/quoting tools. API-first contracts are important, but a public API business should follow a proven human workflow.

## Prioritisation rubric
Score each opportunity from 1–5 on:
- pain frequency;
- cost of current workaround;
- buyer urgency and budget;
- repeatability across customers;
- data availability;
- technical feasibility in 6 months;
- ability to validate objectively;
- strategic fit with injection moulding;
- defensibility after deployment.

Do not prioritise an idea only because it is technically impressive.
