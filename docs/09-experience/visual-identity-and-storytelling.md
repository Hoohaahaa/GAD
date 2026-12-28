# Repository presentation and visual system

## Purpose

This document defines how the **GitHub repository itself** should communicate GAD. It is not a specification for the visual design of the GAD product interface.

The repository is a practical product and investment-preparation workspace. Its job is to make the concept understandable quickly, then let a reader drill down into evidence, workflows, architecture and business logic.

## Communication priorities

A reader should be able to answer these questions in order:

1. What is GAD?
2. What industrial problem or coordination gap does it address?
3. Where does it sit relative to existing software and organisations?
4. What is the first narrow commercial use case?
5. How does the proposed system work?
6. What is feasible now, what needs validation, and what is long-term vision?
7. Why could this become a viable business?

Do not make atmosphere or visual novelty compete with these answers.

## Visual direction

**Swiss editorial information design × industrial technical documentation.**

- Clear hierarchy and concise section titles.
- Calm off-white and charcoal surfaces, with one restrained signal accent.
- Strong grid, consistent spacing and readable line lengths.
- Diagrams that explain relationships, boundaries and workflows.
- Real industrial references when they add evidence or context.
- English and Persian typography treated as first-class elements.
- Consistent labels for status: confirmed, hypothesis, evidence required and future scope.

Avoid decorative futurism, random neon effects, meaningless data visualisations, generic AI imagery, emoji-heavy developer styling and oversized visual elements that delay comprehension.

## How to use visual sequences

A sequence of panels may be used only when it makes a process easier to understand — for example, showing how one engineering change affects tooling, drawings and supplier handoffs.

This is not a manga, comic-book or cinematic-scroll direction. Do not add panels, dramatic reveals or story effects as decoration. Prefer a single clear diagram when it communicates the same information faster.

## GitHub README constraints

GitHub README is a document, not a custom web application. Use native Markdown, tables, concise diagrams, and static SVG/PNG assets. Do not depend on custom JavaScript, arbitrary CSS, WebGL or scroll-triggered animation.

Prioritise:
- mobile readability;
- fast scanning;
- accessible contrast;
- descriptive links;
- diagrams that remain legible at repository width;
- a short top-level explanation before deep documentation.

If a concept requires richer interaction, provide a separate diagram or a clearly labelled design artifact rather than implying the README itself is interactive.

## Diagram standards

Every diagram should:
- have one clear question it answers;
- show direction of flow where relevant;
- distinguish systems, people, data and decisions;
- label the first-release scope separately from future scope;
- avoid implying integrations or capabilities that have not been validated;
- include a short plain-language explanation immediately nearby.

## Repository information architecture

The README is the executive overview. The Start Here page is the reading guide. Deeper documents should each own one subject and link to related documents rather than repeating the entire thesis.

Recommended reading paths:
- **Investor:** README → platform thesis → first wedge → market evidence → business model → capital plan → roadmap.
- **Technical reviewer:** README → product definition → system architecture → engineering graph → feasibility and scope.
- **Industrial expert:** README → first wedge → customer discovery → product operating model → risks and open questions.

## Acceptance criteria

The repository is ready to share when:
- GAD can be explained in one sentence and one diagram;
- the first customer and first workflow are explicit;
- product vision and first-release scope are not confused;
- system boundaries and integration assumptions are understandable;
- all market and technical claims are sourced or labelled as hypotheses;
- a reader can find the detailed answer to each major question without searching through unrelated files.
