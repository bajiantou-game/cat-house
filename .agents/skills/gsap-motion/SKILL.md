---
name: gsap-motion
description: Use when creating professional web motion with GSAP, especially timelines, scroll-linked storytelling, pinned scenes, staggered typography, transitions, and responsive motion behavior.
license: MIT
---

# GSAP Motion & Scroll Storytelling

Project-adapted guide based on the official GSAP AI skills and public GSAP documentation. See upstream links in `SOURCES.md`.

## When to use
Use GSAP for coordinated sequences, scroll-driven scenes, reversible timelines, SVG morphing, and animation that must be controlled by user input. Use CSS for simple one-state transitions.

## Core rules
- Register plugins once: `gsap.registerPlugin(ScrollTrigger)`.
- Prefer `gsap.timeline()` for a sequence; use labels and position parameters rather than stacking arbitrary delays.
- Prefer transform properties (`x`, `y`, `scale`, `rotation`, `rotationX`, `rotationY`) and `autoAlpha`.
- Avoid animating layout-heavy properties (`width`, `height`, `top`, `left`) when transforms can achieve the same result.
- Use `gsap.matchMedia()` for responsive breakpoints and `prefers-reduced-motion`.
- In component or SPA environments, use `gsap.context()` and revert/kill animations and ScrollTriggers on cleanup.
- Call `ScrollTrigger.refresh()` after images, fonts, or layout changes have settled.

## ScrollTrigger patterns
- `scrub: true` ties animation progress directly to scroll.
- `scrub: 0.6` smooths the playhead toward scroll progress.
- `pin: true` pins the trigger; animate children rather than the pinned element itself.
- Set meaningful `start` and `end` positions; do not use pinning just to make a page feel longer.
- Use `snap` only when the content benefits from discrete chapters; do not trap users in forced scrolling.
- Remove `markers` in production.

## Example: one pinned narrative scene
```js
gsap.registerPlugin(ScrollTrigger);

const mm = gsap.matchMedia();

mm.add(
  {
    desktop: "(min-width: 900px)",
    reduceMotion: "(prefers-reduced-motion: reduce)"
  },
  ({ conditions }) => {
    if (conditions.reduceMotion) return;

    const ctx = gsap.context(() => {
      const tl = gsap.timeline({
        scrollTrigger: {
          trigger: ".ink-chapter",
          start: "top top",
          end: "+=1400",
          pin: true,
          scrub: 0.8
        }
      });

      tl.to(".ink-form", { scale: 1.35, rotation: -8, ease: "none" })
        .to(".ink-fragments", { autoAlpha: 1, stagger: 0.04 }, 0.35)
        .to(".chapter-title", { yPercent: -35, autoAlpha: 0 }, 0.55);
    });

    return () => ctx.revert();
  }
);
```

## Motion direction for the ceramic-culture project
Build one coherent sequence:
1. A brush-like stroke enters as a visual gesture.
2. The stroke expands into a pattern field.
3. Pattern parts separate to reveal structure and detail.
4. The scene resolves into verified ceramic-culture content.
5. The transition into the survey calms down and prioritizes legibility.

Do not use the same reveal animation for every section. Give each scene a purpose and a different rhythm.

## Performance and accessibility
- Animate `transform` and `opacity` where possible.
- Avoid dozens of independent ScrollTriggers; group related motion into timelines.
- Kill triggers on route changes.
- Use a static or reduced-motion alternative.
- Never hijack native scrolling or block form controls.
