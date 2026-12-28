# System architecture

## Architectural stance
Build a modular engineering platform around a persistent project graph and deterministic geometry/manufacturing services. AI agents interpret intent, plan operations, call tools, explain results and coordinate revisions. They must not be the sole authority for geometry validity or manufacturing safety.

## Logical layers
1. **Experience layer:** web workspace, conversational command surface, 3D viewport, property/feature panels, review and approval flows.
2. **Intent layer:** text/voice/image/sketch/CAD ingestion; requirement extraction; ambiguity resolution; task planning.
3. **Project graph:** requirements, parameters, geometry references, materials, processes, constraints, decisions, checks, evidence, versions, approvals and outputs.
4. **Engineering services:** CAD kernel adapters, geometry operations, feature recognition, DFM rules, mould design, drawing generation, simulation adapters and costing.
5. **Agent orchestration:** scoped agents with tool permissions, task state, retries, audit logs and human approval gates.
6. **Integration layer:** file formats, APIs, CAD/CAE/CAM, PLM/ERP, quoting and shop-floor interfaces.
7. **Platform foundations:** identity, access control, tenancy, secrets, observability, storage, job queue, billing and data governance.

## Project graph entities
- Project
- Product/Part
- Assembly
- Requirement
- Parameter
- Material
- ManufacturingProcess
- GeometryArtifact
- Feature
- Constraint
- Tooling/Mould
- Component
- DFMCheck
- SimulationRun
- Drawing
- BOM
- Revision
- Decision
- Evidence
- Approval
- Supplier/Workshop
- MachineCapability
- CostEstimate
- Export/IntegrationJob

Every object should have stable IDs, units, timestamps, provenance, version references and access policy. Relationships should be explicit, not buried in prompt history.

## Service boundaries
- **CAD adapter:** interface to one or more geometry kernels; import/export, topology operations, parametric feature operations.
- **DFM service:** versioned rules, inputs, assumptions, severity and evidence.
- **Mould service:** process-specific design tasks; never silently infer missing critical parameters.
- **Drawing service:** views, dimensions, tolerances, annotations and revision metadata.
- **Simulation adapter:** submits jobs to validated external or internal solvers; stores solver/version/mesh/boundary conditions/results.
- **AI orchestration:** selects tools and proposes operations; records prompt/model/tool versions and outcomes.
- **Integration gateway:** authenticated, scoped API and event/webhook interfaces.

## Data architecture
Use relational storage for canonical entities and transactions; object storage for CAD, drawings, meshes, images and reports; a graph representation or relational edges for dependencies; search/vector indexing only as derived indexes. Do not make a vector database the source of truth.

## API-first direction
Design internal service contracts early, but do not build a public API product before a stable workflow exists. Later API surfaces may expose:
- project creation and requirements;
- CAD generation/edit operations;
- DFM checks;
- mould-design tasks;
- export and approval;
- status, webhooks and audit history.

## Interoperability
Prioritise STEP as a neutral solid-model exchange format, DXF for supported 2D geometry, PDF for drawings/reports, and a documented internal representation for parametric intent. IGES may be supported for legacy exchange. Native CAD integration depends on vendor licensing, APIs and technical feasibility.

## Security and governance
- Tenant isolation and role-based permissions.
- Customer-controlled retention and deletion.
- Explicit consent for any use of customer data beyond service delivery.
- Encryption in transit and at rest.
- Audit trails for AI suggestions, engineer edits and approvals.
- Signed/traceable exports and revision identifiers.
- No autonomous release to production without explicit customer policy and approval.

## Technology selection rule
Select tools based on kernel reliability, licensing, deployment, file-format support, automation interface, performance and ability to preserve editable design intent. Avoid choosing a stack because it is fashionable.
