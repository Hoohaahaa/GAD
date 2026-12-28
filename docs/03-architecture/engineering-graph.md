# Engineering graph — canonical project model

## Purpose
The engineering graph is the persistent, versioned representation connecting what the customer asked for to what GAD designed, checked, changed and delivered. It is the core of the platform, not a visual graph widget.

## Minimum node types
- Project
- Requirement
- Part
- Assembly
- GeometryArtifact
- Feature
- Parameter
- Constraint
- Material
- ProcessPlan
- ManufacturingOperation
- DFMRule
- DFMFinding
- Tool / Mould
- ToolComponent
- Drawing
- BOMItem
- SimulationRun
- CostEstimate
- MachineCapability
- Supplier
- Revision
- Decision
- Evidence
- Approval
- ExportJob

## Minimum relationships
- satisfies: Requirement → Feature/Part
- derived_from: GeometryArtifact → GeometryArtifact
- contains: Assembly → Part; Tool → ToolComponent
- constrained_by: Feature/Part → Constraint
- uses_material: Part → Material
- manufactured_by: Part → ProcessPlan
- checked_by: Part/Tool → DFMRule
- produces_finding: DFMRule → DFMFinding
- affects: Revision → affected entities
- supported_by: Decision/Finding → Evidence
- approved_by: Artifact/Decision → Approval
- exported_as: Entity → ExportJob

## Required metadata
Every engineering object should carry:
- stable ID and schema version;
- project and tenant scope;
- creation/update timestamps;
- units and coordinate reference where relevant;
- source/provenance;
- author or agent identity;
- model/tool/kernel/solver version where relevant;
- revision and parent references;
- confidence/uncertainty when inferred;
- approval state;
- access and retention policy.

## Revision semantics
A revision is immutable. New edits create a new revision with a structured diff. The system should be able to answer:
- What changed?
- Why did it change?
- Which requirements does it affect?
- Which DFM checks must be rerun?
- Which tooling/drawings/BOM items may be stale?
- Who approved the change?

## Rule and evidence model
A DFM finding should include rule ID/version, input entities, measurement method, units, thresholds, result, severity, explanation, geometry references, assumptions and whether the result is deterministic, heuristic or simulation-derived.

## Why this matters
This graph enables traceability, change impact, collaborative review, API interoperability, production feedback and a future digital thread. A prompt transcript alone cannot provide these guarantees.
