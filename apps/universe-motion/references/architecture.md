# Architecture — project structure and rationale

Every decision here was wrong at least once before it became right. The “why” matters more than the code.

## File structure

```
project/
├── index.html          markup for all scenes + SVG motion-blur filters
├── css/app.css         colour tokens, scene layout, hidden initial states
├── js/three-scene.js   state-driven WebGL world (background, particles, ornaments, bloom)
├── js/timeline.js      the ONLY place where time is authored (GSAP master timeline)
├── js/util.js          splitChars + blurTween (directional motion blur)
├── js/main.js          glue: fit stage, render loop, control panel
└── tools/
    ├── serve.py        dev server with Cache-Control: no-store
    └── export-frames.mjs  frame-by-frame rendering (Puppeteer)
```

For prototypes, this can be condensed into one file (see `assets/starter-opener.html`). Split it into the structure above once there are more than three scenes.

## Stage: fixed at 1920×1080, then scaled

```css
#stage{position:fixed;left:50%;top:50%;width:1920px;height:1080px;
  transform:translate(-50%,-50%) scale(var(--fit));overflow:hidden}
```
```js
const s = Math.min(innerWidth/1920, innerHeight/1080);
```

**Why:** the composition must not change with the window size. A position approved on a 27-inch monitor must be identical in the recording. Window size changes only the zoom, not the layout.

## Camera rig `#world`

```
#stage
└── #world            ← camera rig: SCALED/TRANSLATED by the timeline
    ├── <canvas>      ← WebGL (3D background)
    ├── .bgfx         ← gradient overlay (screen blend)
    └── #dom          ← all scene text/UI
├── .leak             ← light leak: OUTSIDE world, topmost layer
├── .vignette, .grain
```

**Why the world also wraps the canvas:** when the camera zooms, both the text AND the background must scale. Zooming only the text layer looks fake; zooming the entire world feels like a camera move. A light leak MUST remain outside the world: it is light in front of the lens, not part of the scene.

## State-driven WebGL

The Three.js scene knows nothing about time. It exposes one object:

```js
const state = {
  grid: 0, dust: .5, nebula: .6, stars: 0, tunnel: 0, flow: 0,
  camX: 0, camY: 0, camZ: 16, camRoll: 0, bloom: .85, shake: 0,
  heroO: 0, heroS: 1, heroX: 0, heroY: 0, heroZ: 6,   // main ornament
};
```

The GSAP timeline tweens these values. The `render(t)` function receives `t = tl.time()`.

**Why:** there is one source of truth for time. Scrubbing, pausing, and exporting stay correct because WebGL does not run on its own clock.

**The `flow` rule:** moving elements (tunnels, particle rain) are stored as a tweened DISTANCE (`flow: '+=300'`). Each particle position is calculated as `(seed + flow*speed) % span`. NEVER use `pos += speed*dt`; accumulated movement makes scrubbing and export non-reproducible.

## Timeline: absolute seconds

```js
tl.fromTo(chars, {...}, {...}, 8.10);   // ← absolute time, not "+=0.3"
```

**Why:** the scene rundown contains timestamps. Using the same absolute values in code makes the sequence readable at a glance, and moving one scene does not cascade into others. Define a `DURATION` constant in one place.

## Initial state in CSS, not GSAP

```css
.hero, .line, .obj, .ornament { opacity: 0 }
```
```js
tl.fromTo(el, {opacity:0,y:60}, {opacity:1,y:0, immediateRender:false}, 8.1);
```

**Why:** with `immediateRender:false`, CSS owns the state before the tween begins. Without it, elements may flash on the first frame.

**A known trap:** an initial-state selector can lose on specificity. `.card.ghost{opacity:.85}` overrides `.card{opacity:0}`, making an element appear before its animation. Never set `opacity` in a selector more specific than the initial-state selector; let GSAP apply the final value.

## Determinism — prohibited patterns

| Avoid | Use instead |
|---|---|
| `Math.random()` in the render loop | High-frequency sine: `Math.sin(t*137.2)` |
| `Date.now()` / `performance.now()` | Pass `tl.time()` as a parameter |
| `setInterval` for scrolling/typing text | Tween `{i:0→n}` + `onUpdate` slice |
| Accumulation with `pos += v*dt` | Position = function(seed, state.flow) |
| `Math.random()` during SETUP is allowed | Generate the seed once at load, not per frame |

## The dev server must disable caching

`python -m http.server` can let the browser retain old JS modules through heuristic caching. Edits then appear to have no effect, sending you on a ghost hunt. Always use a server that sends `Cache-Control: no-store` (`scripts/serve.py`). ES modules do not work through `file://`, so a server is required during multi-file development.

## Verification vs. export — two different tasks

- **Verification** (after every batch of changes): `scripts/snap.mjs` captures 6–20 key timestamps through `OPENER.seek(t)`; inspect the results rather than treating them as final output. Without Node.js: use `?debug=1` and take manual screenshots.
- **Export** (only when the user requests MP4): render every frame. Do not confuse this with testing; a full render for a quick check creates thousands of images without adding useful evaluation.

## Export to video

Do not use screen recording for final output (it can drop frames). Because the animation is deterministic: set `tl.time(frame/fps)` → wait for two `requestAnimationFrame` cycles (one for GSAP to write styles, one for the render loop to draw) → take a screenshot → repeat. `scripts/export-frames.mjs` does this with Puppeteer; then combine the frames with:

```
ffmpeg -framerate 60 -i frames/f%05d.png -c:v libx264 -pix_fmt yuv420p -crf 16 out.mp4
```

Expose `window.OPENER = { tl, DURATION }` so the export script (and the debugging console) can control the timeline.

## Developer control panel — hidden

Do not show a player in the deliverable. Defaults: autoplay on open, loop on completion, R to restart, Space to pause. The panel (play/pause, scrub slider, `t.toFixed(2)` clock) appears only with `?debug=1`; `?clean=1` disables the panel and autoplay for export scripts. Scrubbing remains the user's primary review tool—they think in terms of “at second X”—but it is accessed through the debug URL, not the final output.

## Visual verification (mandatory)

After every batch of changes, open the project in a browser. Run `tl.pause(); tl.time(X)` in the console for each key timestamp, capture screenshots, and evaluate them using the heuristics in `anti-ppt.md`. Working code does not guarantee a good scene; nearly all user revisions come from LOOKING at the result, not from runtime errors.

## Deliverable format: one file, no server

Development may use multiple files (`css/`, `js/`) and a no-cache server. The DELIVERABLE, however, is one `index.html` that can be opened by double-clicking:

- Inline `<style>` and `<script type="module">`. Technical reason: Chrome blocks `<script type="module" src="js/app.js">` from `file://` (`origin null` → CORS), while an inline module can import from HTTPS CDNs without that issue.
- Continue using an import map and GSAP/Three.js from a CDN (internet required, server not required). Google Fonts can also be loaded from the web.
- Local assets (icons, images) can use relative paths; `<img src="icon.png">` is safe with `file://`.
- Avoid `fetch()`/XHR requests to local files; these are blocked by `file://`.
- Node/Puppeteer is only for MP4 rendering; do not let users think the opener needs `node_modules`. Explain this in the README. Without Node.js, use screen recording (noting that frames may drop). Without Python, nothing is lost: a server is only needed for local modules, and the single-file deliverable does not use them.
- Render/snapshot scripts use `pathToFileURL(process.cwd())` by default, so they work without a server. An HTTP URL can still be supplied through the `URL` environment variable.

Safe inlining workflow: read the CSS and JS, replace `<link>`/`<script src>` tags with their contents, make sure the JS does not contain `</script>`, then remove the source folders so there is only one source of truth.
