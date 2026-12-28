# UX and interface principles

## Design direction
The interface should feel like an advanced engineering instrument, not a generic SaaS dashboard and not a decorative sci-fi skin.

Visual character:
- dark, deep neutral workspace with precise high-contrast typography;
- Swiss editorial hierarchy and disciplined grids;
- restrained phosphor/technical accent, not rainbow gradients;
- WebGL spatial field, particles, force/gravity metaphors and geometry traces used as meaningful feedback;
- clear separation between model space, engineering state and conversational intent;
- compact data density where engineers need it, generous hierarchy where decisions matter.

## Primary workspace concept
1. **Command / intent rail:** prompt, voice, image and file input; context-aware follow-up questions.
2. **Central spatial viewport:** 3D model, section views, exploded views, overlays, selection and camera controls.
3. **Engineering inspector:** parameters, feature tree, dimensions, materials, constraints and revision diffs.
4. **Manufacturing panel:** process, DFM findings, tooling state, machine assumptions and unresolved risks.
5. **Activity / evidence timeline:** agent actions, tool calls, results, approvals, failures and version history.

## Two linked views
- **Part engineering:** product geometry, parametric features, requirements and DFM.
- **Tooling engineering:** mould architecture, core/cavity, parting, sliders/lifters, runners/gates, cooling, ejection and documentation.

They must share the same project graph and revision context. A change to the part should visibly propagate to affected tooling elements and checks, with explicit impact review.

## Interaction rules
- Conversational commands must resolve into visible, inspectable operations.
- Show the parameters changed and why.
- Allow undo, branching, comparison and rollback.
- Mark uncertain or unverified geometry.
- Explain DFM findings with highlighted geometry and rule references.
- Never hide a failed operation behind a plausible render.
- Provide keyboard-first precision controls and direct manipulation.
- Keep a usable non-WebGL fallback for lower-powered devices.

## Motion and computational graphics
Particles/fields may communicate active computation, geometry dependencies, constraints, flow or heat, but should not distract from engineering work. Motion must be purposeful, capped for performance, and reduced under reduced-motion settings. Avoid expensive real-time effects on low-end hardware.

## Accessibility and trust
Use readable type, clear units, consistent severity labels, accessible controls, explicit loading/error states and exportable reports. The UI must communicate engineering maturity (concept, valid geometry, parametric, reviewed, production-validated) without ambiguity.
