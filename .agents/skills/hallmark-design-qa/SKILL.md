---
name: hallmark-design-qa
description: Use when planning, designing, auditing, or refining a high-quality website. Prevent generic AI-template layouts through distinctive art direction, evidence-based content, responsive checks, and a strict visual QA pass.
---

# Hallmark-inspired Design QA（项目适配版）

This is a project-specific adaptation inspired by the public Hallmark design skill. It is not the upstream Hallmark source package.

## Mission
Create a page that feels authored by a designer, not assembled from a familiar AI landing-page recipe. The page must have one memorable visual idea, a coherent visual system, and a clear user purpose.

## Preflight
Before writing code:
1. Inspect the existing project, routes, assets, fonts, tokens, and framework.
2. Separate confirmed facts, supplied assets, placeholders, and missing evidence.
3. Identify the audience, the page's primary action, and the emotional tone.
4. For the ceramic-culture survey, keep the research purpose visible: youth understanding of traditional ceramic culture and cultural-creative product needs.

Do not invent historical facts, survey statistics, testimonials, institutional endorsements, product prices, or research findings.

## Art direction
For the current project, use:
- Direction: contemporary Eastern aesthetics × international editorial design.
- Visual voice: deliberate typography, asymmetrical composition, controlled negative space, material detail, precise image crops, restrained color.
- Avoid: generic beige-and-gold ancient-style templates, random ink splashes, decorative seals without meaning, stock-looking gradients, excessive rounded cards, floating blobs, arbitrary parallax.
- A visual effect must express content or interaction. If removing it changes nothing meaningful, remove it.

## Page structure
Do not default to `hero → three cards → CTA → footer`.
Choose the structure that fits the actual content. Make the hero distinctive, then design each following section with a different but related compositional role.

## Hero gate
Before building the rest of the page, check:
- Is the central idea identifiable in three seconds?
- Is there one memorable visual signature?
- Does the composition have hierarchy at desktop and mobile sizes?
- Is the primary action obvious?
- Is the visual specific to this project rather than interchangeable with another brand?

## Design tokens
Declare color, type, spacing, border, shadow, and motion tokens centrally. Avoid scattered one-off values. Use no more than two primary type families unless the concept requires a deliberate exception.

## Interaction and accessibility
- Interactive controls need visible keyboard focus.
- Respect `prefers-reduced-motion`.
- Never make essential information available only through hover.
- Ensure mobile touch interaction has an equivalent to desktop pointer interaction.
- Keep survey completion and answer selection easy; animation must not obstruct the task.

## Quality sweep
Review at minimum:
1. 1440×900 desktop
2. 1024×768 tablet
3. 390×844 mobile
4. keyboard-only navigation
5. reduced-motion mode
6. loading and failure states for external assets

Reject:
- generic feature-card repetition
- meaningless animation
- text too small to read
- fake data or fake citations
- visual hierarchy that collapses on mobile
- untested buttons or links

## Deliverable
Return the working page, a short design rationale, a list of tested viewports, and any remaining limitations. Do not claim a test passed unless it was actually run.
