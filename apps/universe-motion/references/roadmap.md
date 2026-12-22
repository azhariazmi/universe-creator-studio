# Roadmap — development history and direction

This document helps anyone (human or AI) opening this skill later understand where it came from, what has been proven, and where refinement should go next.

## Design principles

The laws in `anti-ppt.md` and recipes in `techniques.md` address one problem: outputs that feel like presentations. The guiding principle is: **only generalized lessons belong in the skill** — not colors, brands, or wording specific to the original project.

## What has been proven (do not regress)

- One sentence + one object per scene
- `#world` camera rig (the background zooms with it); push-through only when motivated
- 3D per-word pan rationed as a special effect
- Directional motion blur via SVG filter
- Full determinism → accurate scrubbing + frame-by-frame export
- Visual verification through scrub-and-screenshot before delivery
- Investigate the original brand sources (vector logo, color tokens, feature claims)

## Development direction (rough priority order)

1. **Real audio.** Currently the spectrum/beat is procedural (sine wave + constant BPM). Add a path: load audio file → precompute per-frame FFT (offline, once) → save JSON → preserve deterministic playback. DO NOT analyze in real time inside the render loop — that destroys determinism and export.
2. **Transition library.** Currently includes push-through, 3D pan, and light leak. Candidates: horizontal whip-pan, roll (rig rotation), rack focus (blur swaps between two layers), shape match-cut (spectrum circle → round icon), zoom-through the letter O/logo hole.
3. **Concept menu, not a rundown template.** Genre-based rundown templates (e.g. hook → feature → feature → promise → logo → CTA) tend to make every opener share the same structure. Develop the menu in `opener-konsep.md`: add new concepts from successful projects; do not add a fixed sequence.
4. **Multi-file starter.** `assets/starter-opener.html` is intentionally a single file for easy copying; also provide a split-file version (structure in `architecture.md`) once the skill ecosystem supports template folders.
5. **Smoother export.** Alternatives to Puppeteer: `MediaRecorder` + `canvas.captureStream` (fast, lower quality), or WebCodecs `VideoEncoder` (best, requires more code). Also add an ffmpeg preset for vertical 1080×1920 (change the stage constants → all recipes continue to work).
6. **Review accessibility.** A small script that automatically screenshots N key moments (`tl.time(x)` → capture) and assembles a contact sheet — speeding up the currently manual visual-verification loop.
7. **Further taste calibration.** Add more failed→successful pairs from future projects to the table in `anti-ppt.md`. That table is this skill’s most valuable asset.

## Tempting anti-patterns to avoid

- **Making the starter contain overly finished sample content** — the model will copy its style literally. The starter should be content-neutral — and sequence-neutral: no sample scenes whose structure can be copied.
- **One correct answer per failure.** A failed→successful table containing only one fix becomes a new template. Present fixes as a menu (see `opener-konsep.md`).
- **Adding effects for their own sake.** Every new effect must pass this test: is it camera movement / meaning revealed, or just a gimmick? Gimmicks age within months.
- **Writing MUST/DO NOT without a reason.** This skill’s format is: rule + why + example of failure. Rules without context will be ignored by the next model.
- **Locking into one library.** GSAP + Three.js are default choices, not the identity. The principles (camera, determinism, anti-PPT) also apply to Remotion, Motion One, or plain canvas.

## Using this skill with another AI

This folder is portable: `SKILL.md` + `references/` + `assets/` + `scripts/` contain only Markdown, HTML, and scripts. For an AI without a skill system:
paste `SKILL.md` as instructions, attach `anti-ppt.md` + `techniques.md` during the design session, `architecture.md` during the coding session, and provide `starter-opener.html` as the code starting point.

## Completed work

- Explainer: two styles (cartoon + VO, journalistic photos without VO) in 9:16 — see `references/explainer.md`. No dedicated explainer starter yet; next candidate: `assets/starter-explainer.html` (9:16 stage, `say/unsay/photo/draw/cut/tint` helpers, `syncAudio`) to avoid rewriting the same setup.
- Single-file deliverable without a server; synchronous `seek()`; tabular numbers.
