# Agent guide: 3D scenes in websites

This guide is for coding agents working in RoSeal or building a web UI that includes 3D. It explains the scene-building workflow and the constraints that matter in this repository. It is a design and implementation guide, not a mandate to add a 3D feature.

**Research reviewed:** 2026-12-13. Recheck upstream documentation before relying on version-specific APIs.

## RoSeal-specific starting point

- RoSeal is a browser extension built with Bun, TypeScript, and Preact. `react`/`react-dom` are aliases for `@preact/compat`; do not assume React-only integrations work unchanged.
- The extension injects UI into Roblox and RoSeal pages. A canvas shares a document with a host page, so isolate its styles and DOM, avoid global CSS/reset assumptions, and clean up when the feature/page is removed or replaced.
- **There is no Three.js, React Three Fiber, or Drei dependency in `package.json` today.** Do not add a renderer/framework or large model assets just because a scene can be made with them. First establish that 3D materially improves the feature, estimate bundle and runtime cost, and get the dependency/asset approach reviewed. Prefer existing DOM, SVG, or CSS when they meet the need.
- Keep 3D browser-side. Do not depend on a remote script/CDN at runtime. Extension CSP, offline behavior, privacy, web-accessible-resource declarations, and build output all affect asset loading. Follow the existing build and manifest conventions if a bundled model or texture is justified.
- Preserve the feature's ordinary HTML/DOM behavior when graphics are unavailable. Important labels, controls, selection state, and errors must not live only in pixels.

## How to plan and build a scene

Treat scene creation as a sequence of explicit decisions; do not jump from a visual prompt straight to a large generated blob of code.

1. **Specify the outcome.** Record what the 3D view communicates, the user action it supports, its container dimensions, and what happens on small screens, low-powered devices, reduced-motion preference, and graphics failure. Decide whether it is decorative (must be removable) or conveys necessary information (needs an equivalent accessible representation).
2. **Choose the least costly representation.** For a simple diagram or icon, use DOM/SVG/CSS. If 3D is justified, select either a low-poly procedural scene (built from primitives / `BufferGeometry`) or a small, optimized, bundled model. Keep a static preview/poster available before the renderer loads.
3. **Establish the scene graph.** A typical Three.js scene has a `Scene`, `Camera`, and `Renderer`. Add reusable geometries and materials as `Mesh` objects, organize related objects under `Group`s, and make the camera framing / near-far range explicit. Start with the minimum number of lights and materials. A scene graph is structured scene data; it is not an image prompt or a reason to generate a new mesh on every frame.
4. **Make rendering responsive and bounded.** Size the canvas to its container, update the camera projection on resize, and cap the device pixel ratio (for example at 1.5–2 after testing). Prefer render-on-demand for still scenes. For animation, use one animation loop, elapsed-time/delta-based updates, and no per-frame object allocation. Pause when the document is hidden or the canvas is offscreen. Avoid expensive shadows, post-processing, huge textures, needless draw calls, and unlimited model/texture dimensions.
5. **Keep interaction semantic.** Put buttons, sliders, names, selection, focus, and status in DOM controls. Use pointer/touch input only as an enhancement, provide keyboard operation when the scene is interactive, and do not make color or camera movement the sole carrier of meaning. Honor `prefers-reduced-motion`; replace continuous decorative animation with a still or user-triggered motion.
6. **Own the lifecycle.** Register resize/visibility/intersection/input listeners and animation frames with a single, explicit cleanup path. Dispose renderer-owned GPU resources (geometries, materials, textures, render targets, controls, renderer) when the feature is torn down; account for shared/cached resources so cleanup does not break another consumer. Handle WebGL context loss or fall back to the poster/DOM representation. Keep application state outside the GPU so it survives recreation.
7. **Validate the actual embedding.** Test the target Roblox/RoSeal page, not only a standalone demo. Check extension CSP and asset paths, CSS/z-index/event conflicts, resize and host-page navigation/removal, and whether an isolated subtree/shadow root is appropriate. Verify no-WebGL, reduced-motion, hidden/offscreen, keyboard, touch, and narrow-viewport behavior. Compare bundle and runtime cost against the non-3D baseline.

## Practical implementation choices

### Vanilla Three.js

Use this only after the dependency is approved and added through the repository's package/build workflow. Its minimum conceptual setup is `scene + camera + renderer`; a mesh combines geometry and material and is attached to the scene. Keep scene construction outside the frame loop. Use `renderer.setAnimationLoop` or `requestAnimationFrame` appropriately; stop it during cleanup. Cap pixel ratio, resize to the element, and render only when state changes if the scene is static.

### React Three Fiber (R3F)

R3F represents Three.js objects as declarative elements inside `<Canvas>` and provides lifecycle hooks such as `useFrame`. The project aliases React to Preact compatibility, so first check the exact R3F, Preact compatibility, and type/runtime constraints; never assume R3F is already supported just because `react` resolves. In an R3F frame callback, mutate Three.js objects using delta time instead of setting component state every frame. Understand ownership: JSX-created resources are generally disposed on unmount; objects mounted with `<primitive>` and externally cached/shared resources need explicit ownership and disposal decisions.

### Procedural and AI-generated content

An agent can translate a visual brief into a scene plan, object transforms, materials, lighting, and animation parameters. Keep that output data-driven and reviewable (for example, a typed list of objects with a closed set of primitive kinds and bounded numeric parameters) rather than evaluating arbitrary generated JavaScript. Validate user- or model-provided values before creating geometry; clamp counts, dimensions, texture sizes, and animation rates. Treat downloaded/generated models as untrusted inputs, and do not fetch model URLs supplied by a prompt without explicit product approval and validation. Prefer procedural primitives for small, stylized scenes; use optimized GLB/glTF assets for authored detailed models only when their size, licensing, loading, and extension packaging are understood.

## Agent review checklist

Before proposing or merging a 3D change, confirm:

- [ ] 3D is necessary and the non-3D alternative was considered.
- [ ] Dependencies, package size, model licensing, CSP, manifest exposure, and build output were checked.
- [ ] The first useful/complete UI appears without waiting for WebGL; a meaningful fallback exists.
- [ ] Container resize, capped resolution, offscreen/hidden pausing, and device constraints are addressed.
- [ ] Motion preference and keyboard / touch behavior are supported.
- [ ] GPU objects, callbacks, observers, and animation frames have a correct teardown path.
- [ ] WebGL unavailability/context loss cannot hide essential content or lose user state.
- [ ] The embedded extension feature was tested on its target page and at narrow viewport sizes.

## Further reading

These upstream resources informed this guide. Follow the linked project documentation for precise API behavior.

- Three.js manual, [Creating a scene](https://threejs.org/manual/pages/creating-a-scene.html) — scene/camera/renderer, meshes, resizing, and animation loop.
- Three.js manual, [Cleanup](https://threejs.org/manual/en/cleanup.html) — GPU resource disposal and tracking.
- React Three Fiber docs, [Canvas](https://r3f.docs.pmnd.rs/api/canvas) — renderer and canvas ownership/configuration.
- React Three Fiber docs, [Performance pitfalls](https://r3f.docs.pmnd.rs/advanced/pitfalls) — avoid rerendering/allocating in frame loops and reuse resources.
- React Three Fiber docs, [Scaling performance](https://r3f.docs.pmnd.rs/advanced/scaling-performance) — demand rendering and draw-call scaling.
- MDN, [WebGL best practices](https://developer.mozilla.org/en-US/docs/Web/API/WebGL_API/WebGL_best_practices) — GPU/memory awareness, context loss, and rendering resolution.
- MDN, [`prefers-reduced-motion`](https://developer.mozilla.org/en-US/docs/Web/CSS/@media/prefers-reduced-motion) — respect motion preferences.
