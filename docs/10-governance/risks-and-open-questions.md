# Risks and open questions

## Technical risks
- Generated geometry may be visually convincing but topologically invalid or non-editable.
- Feature history may not preserve design intent across complex operations.
- DFM heuristics may be mistaken for simulation or certification.
- Mould design depends on process, machine, material, workshop standards and engineering judgement.
- CAD kernel and native-format licensing may constrain product architecture.
- API/model costs and latency may vary; local deployment may be needed for confidential files.
- Low-end hardware and connectivity may constrain the interface and cloud workflow.

## Commercial risks
- Workshops may be too customised or too small for subscription economics.
- Existing CAD vendors may add similar copilots.
- Engineers may distrust AI output or see it as extra review work.
- Customer files may be confidential and difficult to obtain.
- The economic buyer may differ from the daily user.
- Iran-specific sanctions, payment, hosting, export and vendor-access constraints need legal and operational review.

## Safety, liability and IP
- Human engineering approval is mandatory for critical outputs.
- Keep evidence, assumptions, model/tool versions and approvals.
- Define responsibility in pilot contracts.
- Do not use customer designs for model training without explicit opt-in and rights.
- Avoid claims of guaranteed safety, manufacturability or cost savings without validation.

## Open questions to resolve
1. Which part family is the best first wedge?
2. Which CAD package dominates the first target workshops?
3. Which kernel and automation stack can preserve editable features?
4. What is the first mould-design task worth automating?
5. Can a paid pilot be secured before the full product is built?
6. What hosting and data-control model will customers accept?
7. Which integrations are essential versus merely desirable?
8. What is the programme's exact investment instrument and disbursement schedule?
9. What is the actual cost of a six-month team in the intended location?
10. What market data can be verified from official and industry sources?

## Decision rule
When an open question changes architecture, budget or market positioning, record the evidence and decision in the decision log before implementing it.
