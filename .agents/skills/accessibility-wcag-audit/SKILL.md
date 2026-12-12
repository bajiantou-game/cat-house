---
name: accessibility-wcag-audit
description: Use when auditing or improving web accessibility, especially forms, keyboard navigation, focus states, color contrast, screen-reader labels, and reduced motion under WCAG 2.2 AA.
---

# Accessibility Audit — WCAG 2.2 AA

Project-adapted from Addy Osmani's public `accessibility-engineering` skill and AccessLint's public a11y workflow. This is a project guide, not a copy of upstream source files.

## Audit phases
1. Automated scan with axe-core or an equivalent tool.
2. Manual keyboard test.
3. Screen-reader spot check when the environment supports it.
4. Fix verified issues at the source.
5. Re-run the same checks and document the result.

## Survey-specific requirements
- Every input has a persistent visible label.
- Group related radio buttons and checkboxes with `fieldset` and `legend`.
- Error messages are connected to the relevant input and announced appropriately.
- Focus is visible and follows a logical order.
- Back, next, submit, and close controls are real buttons or links with clear names.
- Progress is conveyed in text, not color alone.
- Color contrast meets WCAG AA: 4.5:1 for normal text and 3:1 for large text and essential UI graphics.
- Touch targets have sufficient size and spacing.
- The page reflows at 320 CSS px and remains usable at 200% zoom.
- `prefers-reduced-motion` disables or simplifies nonessential motion.
- Canvas/WebGL content has a meaningful text alternative or adjacent explanation.
- Do not use hover as the only way to reveal instructions or controls.

## Important distinction
Automated tools are a smoke test, not proof of full conformance. Keyboard and screen-reader behavior need manual verification. Never claim screen-reader testing was completed unless it was actually performed.

## Acceptance record
For each issue record:
- affected route and component;
- observed behavior;
- WCAG criterion if confidently identified;
- severity and impact;
- fix made;
- retest evidence.
