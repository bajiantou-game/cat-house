---
name: threejs-webgl-scenes
description: Use when building or debugging interactive 3D scenes in the browser with Three.js, including scene setup, cameras, materials, loaders, pointer interaction, performance, and resource cleanup.
---

# Three.js — WebGL Scene Skill

Project-adapted from MengTo's public Three.js web-design skill. See `SOURCES.md`.

## Use Three.js when
- The visual requires actual spatial depth, a camera, geometry, materials, lighting, or object interaction.
- A CSS or shader-only approach cannot deliver the intended spatial behavior.
- The 3D moment has a clear role in the story or user interaction.

Do not use Three.js merely to make a decorative background heavier.

## Core scene model
- `Scene`: root graph.
- `Camera`: perspective or orthographic view.
- `Renderer`: `WebGLRenderer`.
- `Mesh`: geometry + material.
- Lights: use only when the chosen material requires them.
- Render loop: update time-based motion, controls, mixers, then render.

## Setup checklist
- Create renderer with the supplied canvas.
- Set renderer size from the canvas client dimensions.
- Cap pixel ratio, especially on mobile.
- Update camera aspect and projection matrix on resize.
- Load models with `GLTFLoader`; use compressed assets when appropriate.
- Keep model and texture sizes appropriate for mobile.

## Interaction
- Use pointer events and raycasting for object selection.
- Use drag/touch gestures only when they add useful control.
- Provide keyboard or button alternatives for essential actions.
- Avoid making the user discover hidden controls by accident.

## Cleanup
On route changes or component unmount:
- remove event listeners;
- cancel the animation frame;
- dispose geometries, materials, and textures;
- dispose the renderer;
- kill related GSAP timelines and ScrollTriggers.

## Performance and accessibility
- Avoid excessive real-time lights and shadows.
- Use baked lighting or simpler materials when possible.
- Avoid unnecessarily high DPR.
- Respect `prefers-reduced-motion`.
- Provide a static fallback if WebGL is unavailable.

## For the Cizhou-kiln survey
Use a 3D scene only if it helps the user inspect an artifact, spatially understand a pattern, or move through a cultural scene. Keep the survey itself fast, readable, and stable.
