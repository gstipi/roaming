# Project notes for Claude

- Always commit and push directly to `main`. Do not create feature branches.
- The game is a single self-contained `index.html` (vanilla JS, Canvas 2D, Web Audio). No libraries, no build step.
- PWA files (`manifest.webmanifest`, `sw.js`, icons) live next to `index.html`; bump the cache version in `sw.js` when shipping changes.
- Design reference: `DESIGN.md`.
