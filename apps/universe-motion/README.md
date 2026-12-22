# Universe Motion

**AI-assisted motion graphics toolkit** for cinematic promos, openers, kinetic typography, product demos and explainers.

Universe Motion is the motion-graphics module inside [Universe Creator Studio](https://github.com/azhariazmi/universe-creator-studio). It is built on the open-source [Bang Motion](https://github.com/bangtutorial/bang-motion) project by Bang Tutorial.

## What it provides

- Browser-based HTML/CSS/GSAP motion graphics.
- Starter projects for openers and several explainer styles.
- Design guidance to avoid static, PowerPoint-like slide sequences.
- Deterministic timelines for accurate scrubbing and frame rendering.
- Optional scripts for frame capture, voice-over pause analysis and MP4 export.
- Optional After Effects bridge utilities.

## Quick start

1. Open the `assets/` folder and choose a starter HTML file.
2. Copy the starter into a new project folder and rename it to `index.html`.
3. Open the file in a modern browser with an internet connection (some libraries and fonts load from CDNs).
4. Edit the HTML/CSS/JavaScript to build your motion graphic.
5. Read `SKILL.md` and the relevant files in `references/` before making substantial changes.

The HTML deliverables are designed to play in a browser without requiring `npm install`. MP4 export and some automation utilities have optional Node.js, Puppeteer and FFmpeg requirements. See the source documentation and scripts for details.

## Project structure

- `SKILL.md` — core motion-design instructions for AI coding agents.
- `references/` — design principles, animation techniques and production workflows.
- `assets/` — reusable HTML starter projects.
- `scripts/` — optional preview, capture, voice-over and export utilities.
- `LICENSE` — original MIT licence notice.

## Language

The intended interface and project documentation languages are **English (default)** and **Bahasa Melayu**. The imported upstream skill and reference documents currently retain their original wording in places; bilingual localisation is still in progress. Do not assume every source document has been translated yet.

## Attribution and licence

This module includes material adapted from **Bang Motion** by **Bang Tutorial**.

- Original repository: https://github.com/bangtutorial/bang-motion
- Original author: Bang Tutorial — https://youtube.com/bangtutorial
- Licence: MIT. The original copyright and permission notice is retained in `LICENSE`.

Original upstream material remains attributed to its author. Universe Creator Studio changes and additions are maintained separately; they do not replace the original attribution.

## Current status

- [x] Module README created.
- [x] Core skill, references, starter HTML files and utility scripts imported.
- [ ] English and Bahasa Melayu localisation.
- [ ] Dependency and path review.
- [ ] Browser and export workflow testing.

Universe Motion is not yet declared production-ready.