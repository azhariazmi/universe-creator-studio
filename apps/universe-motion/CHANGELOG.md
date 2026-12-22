# Changelog

## 1.19.0 — 2026-09-15

**Shot size — camera moves toward the subject**
- “Zoom in/out” is defined as a deliberate change in shot size (wide ↔ medium close-up ↔ close-up) toward the element carrying the story, rather than an almost imperceptible camera drift of a few percent.
- Guidance covers target and timing selection, two movement tempos, a camera rig scaled from the element’s dimensions with world-edge clamps, and screen-space labels (`references/techniques.md` §3b).

## 1.18.0 — 2026-09-15

**Video as a footage layer**
- Every starter includes the `clip(el, {at, in, out, rate, hold})` helper. Video clips follow the timeline clock: synchronised during playback and accurate while scrubbing. Clips can be trimmed, slowed, held, masked, and animated alongside other elements.
- `scripts/snap.mjs` and `scripts/export-frames.mjs` wait for video frames to become ready, keeping MP4 export frame-accurate.
- Usage guidance, clip sources (local files, MCP-generated clips, and licensed stock), formats, and layout patterns are documented in `references/techniques.md` §9b.
- Deliverables remain `index.html` (plus `assets/` when clips or audio are used), with no launcher file.

## 1.17.0 — 2026-09-14

**Openers and promos**
- Choose a framework instead of inheriting one: select three concept candidates from a menu of 19, compare structural fingerprints against previous projects, use no more than two canonical components, and start from an opener template without a sample scene sequence (`references/opener-konsep.md`, `assets/starter-opener.html`).
- Concept sequences are principles, not scripts. Do not copy signature opening/closing moments; derive the palette, shapes, and props from the brand, and identify the source of each colour.
- Added guidance for app/SaaS UI animation, camera movement that follows important clicks, and opener photography (user-provided photos, MCP-generated images, or licensed stock).

**Typography, backgrounds, and rendering**
- Word highlighting is optional; titles and claims omit automatic full stops.
- Backgrounds must not remain static. Background colours may change when needed, provided there is a visible trigger. Includes grainy-gradient encoding precautions and a menu of object-rendering styles.

**Explainers**
- Six styles: continuous action, collage cartoon, visual journalism, white-catalogue, vintage sketch, and stage cartoon (`references/explainer.md`, `references/kartun-panggung.md`).

**After Effects**
- Build directly through the Higgsfield bridge/MCP (`references/ae-bridge-higgsfield.md`, `scripts/ae/bridge/`).

**Production utilities**
- Visual verification at key timestamps (`scripts/snap.mjs`), MP4 export (`scripts/export-frames.mjs`), and voice-over pause detection (`scripts/vo-pauses.html`).
