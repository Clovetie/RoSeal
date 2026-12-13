# Agent instructions

- Follow the repository's existing Bun, TypeScript, Preact, build, and manifest conventions. Check `package.json` and relevant entry points before adding dependencies or changing architecture.
- For any proposed browser 3D/WebGL scene, read [`docs/agent-guide-3d-web-scenes.md`](docs/agent-guide-3d-web-scenes.md) first. In particular, there is no Three.js/R3F dependency by default; preserve DOM fallbacks, extension CSP/asset constraints, reduced-motion support, and GPU cleanup.
- Keep changes focused, validate them with the appropriate repository scripts, and do not include generated build artifacts unless the task requires them.
