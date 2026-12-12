---
name: chrome-devtools-performance
description: Use when debugging a running website in Chrome DevTools, investigating console and network errors, measuring Core Web Vitals, profiling WebGL animation, and diagnosing memory leaks.
---

# Chrome DevTools — Debugging & Performance

Project-adapted from the official ChromeDevTools `chrome-devtools-mcp` project. The upstream tool is an MCP server/CLI plus bundled skills; this folder is a lightweight project guide.

## What to inspect
- Console: uncaught exceptions, warnings, shader compile/link errors.
- Network: failed requests, oversized images, font loading, API latency, caching.
- Performance trace: long tasks, dropped frames, layout shifts, animation cost.
- Core Web Vitals: LCP, INP, CLS.
- Memory: detached DOM nodes, retained textures, WebGL resource leaks.
- Rendering: paint flashing, layer count, compositing and GPU load.

## Dynamic website profiling
1. Measure a baseline before optimizing.
2. Record a trace while the user performs the key interaction (scroll scene, drag pattern, complete a question).
3. Identify the actual bottleneck before changing code.
4. Test desktop and a representative mobile device profile.
5. Repeat the same trace after the change.
6. Keep before/after evidence.

## WebGL checks
- Verify shader compile and program link status.
- Check WebGL context loss and restoration.
- Cap device pixel ratio on mobile.
- Stop animation loops when the scene is not visible or the route changes.
- Dispose textures, geometries, materials, framebuffers, and render targets.
- Profile GPU and CPU separately; do not assume a slow animation is caused by the shader alone.

## Privacy note
Chrome DevTools MCP can inspect browser page contents, requests, and data. Do not use it while private survey responses or other sensitive personal information are open unless the user has knowingly authorized that inspection. Review the upstream telemetry settings and privacy notes before enabling the MCP server.
