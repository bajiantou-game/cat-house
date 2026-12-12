---
name: shader-generative-visuals
description: Use when creating real-time generative visuals with GLSL/WebGL, including fluid ink, particles, procedural patterns, SDF forms, lighting, and post-processing.
license: MIT
---

# Shader Craft — Generative Visuals

Project-adapted guide based on MiniMax-AI's public `shader-dev` skill. The upstream skill contains a larger set of technique and reference files; use its official installation command for the complete library.

## Choose a technique by visual goal
- Ink / smoke / liquid: fluid simulation, domain warping, procedural noise, multipass buffers.
- Organic pattern: domain warping, FBM noise, Voronoi, polar coordinates.
- Repeating ornament: procedural 2D pattern, domain repetition, kaleidoscope mapping.
- Particles: particle system + procedural noise.
- Sculptural 3D form: SDF + ray marching + lighting + soft shadows.
- Surface finish: color palette, anti-aliasing, bloom, tone mapping, subtle grain.

## Real fluid vs. shader illusion
A single fragment shader can create a convincing moving ink-like field, but it is not a full fluid simulation. For physically responsive fluid, use ping-pong framebuffers and persistent velocity/density textures:
1. Advect velocity and ink.
2. Apply diffusion and external forces.
3. Project velocity toward a divergence-free field.
4. Inject mouse/touch velocity while dragging.
5. Add vorticity confinement for curling details.
6. Fade density carefully to prevent the whole screen saturating.

## WebGL2 implementation rules
- Use `canvas.getContext("webgl2")` and verify it exists.
- Use `#version 300 es` as the first shader line.
- Declare an explicit fragment output such as `out vec4 fragColor;`.
- Use `in` / `out`, `texture()`, and `gl_FragCoord`; do not paste ShaderToy code without adapting it.
- Check shader compile and program link logs.
- Check framebuffer completeness after creating render targets.
- Resize canvas and viewport on window resize.
- Cap device pixel ratio (for example 1.5–2) to protect mobile GPUs.
- Keep all render resources disposable; stop RAF and release GPU resources when leaving a route.

## Visual craft rules
- Avoid generic neon gradients and default purple/blue palettes.
- Make the field have a composition: quiet zone for type, active zone for the visual, and a deliberate focal point.
- Build meaningful edges, negative space, and material variation; avoid a uniform cloudy blob.
- Use a restrained palette that supports the content.
- The visual must react to a meaningful input: pointer velocity, touch drag, scroll progress, or a selected pattern parameter.

## Performance budget
- Start at a moderate render resolution and scale up only after profiling.
- Avoid unbounded nested loops.
- Use a small number of FBM octaves (typically 4–6).
- Prefer half-float render targets when supported and validate framebuffer status.
- Provide a non-WebGL fallback and a reduced-motion option.

## Ceramic pattern research rule
Do not label generated graphics as authentic historical Cizhou kiln patterns. Distinguish:
- documented historical motifs (must be supported by reliable references or supplied source material);
- contemporary design derivatives (clearly described as new interpretations);
- generative visual experiments (clearly labeled as experiments).

## Acceptance tests
- Shader compiles on target browsers.
- No black/white blank canvas if WebGL is unavailable.
- Mouse/touch input does not create unstable velocity spikes.
- Mobile frame rate is acceptable.
- Reduced-motion mode is respected.
