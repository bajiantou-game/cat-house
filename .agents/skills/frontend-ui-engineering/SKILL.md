---
name: frontend-ui-engineering
description: Use when architecting and implementing maintainable production frontend interfaces, components, responsive layouts, semantic HTML, state management, and code quality.
---

# Frontend UI Engineering

Project-adapted summary of the `frontend-ui-engineering` skill from Addy Osmani's public Agent Skills repository.

## Build workflow
1. Confirm the framework and existing conventions before choosing libraries.
2. Define routes, page states, reusable components, and data contracts.
3. Build one vertical slice at a time: visible UI + state + validation + tests.
4. Keep design tokens centralized.
5. Separate content, survey schema, UI components, and persistence logic.
6. Use semantic HTML and accessible primitives before custom widgets.
7. Keep animation orchestration separate from form state and data submission.
8. Add error, empty, loading, success, and offline states.
9. Review performance, accessibility, and maintainability before adding new effects.

## Architecture for this project
Suggested boundaries:
- `content/`: verified cultural content and references.
- `survey/`: the approved 20-question schema and validation rules.
- `components/`: reusable inputs, progress, navigation, consent and result charts.
- `motion/`: GSAP timelines and WebGL/Three.js scene lifecycle.
- `data/`: API client, schema, exports, and aggregate calculations.
- `admin/`: protected statistics and export screens.

## Non-negotiable rules
- The same approved question schema drives rendering, validation, export labels, and charts.
- Never hard-code survey result counts into a live dashboard.
- Never show a successful submit state before the backend confirms persistence.
- Keep the questionnaire usable if WebGL or animation libraries fail.
- Avoid giant single-file components and duplicated question logic.
- Add tests when fixing bugs; do not rely only on visual inspection.
