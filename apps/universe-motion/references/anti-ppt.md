# Anti-PPT — scene design laws

This document explains why this skill exists: an output can be technically correct and still fail if it feels like a PowerPoint presentation.

## Why models keep falling into slide patterns

Models are trained to organize INFORMATION: headline → explanation → supporting evidence. That structure is good for documents and fatal for motion graphics.

A promotional video does not explain — it **declares**, one punch per shot, and lets movement + music carry the emotion. If a scene feels like it has “too little information,” that is often a sign the scene is doing its job.

## Violation → correction

| Violation | Correction |
|---|---|
| Kicker “02 — FEATURES” + two-line title + two-line body copy + four badge chips, in a left/right column layout | One sentence of ≤ 5 words near the upper center + one product object rising into the center |
| Three large lines of text containing three “NO …” claims | A two-word headline + one approach from the feature menu in `opener-konsep.md`: demonstrate one feature, swap words, transform an object, shuffle cards, tile grid… Choose per project |
| Product B’s opener uses Product A’s visual skin (same palette, glow, nebula, and font) because it was copied from an old starter/project | Derive the style from Brand B through a style brief: palette from its logo/icon, a distinctly different font, background language, and motion signature (SKILL.md Law #3) |
| Every title is ALL CAPS, wide 800-weight font, always centered, and enters with the same letter stagger — stiff and repetitive | Sentence case at weight 500; emphasize keywords (optional word highlight, or use word-by-word timing, size, pauses, or an object beside the word); no automatic full stop; vary size/direction/position (techniques.md §1) |
| Every title/claim ends with a full stop, even a two-word phrase — stiff and template-like | No full stop by default; use `?` for genuine questions; use full stops only for an intentional, consistent two-short-sentence style (techniques.md §1, rule 5) |
| A field of 96 blooming white light rods behind the title — noisy background, weak text contrast | A dark pocket beneath the text; dim particles from the darker side of the palette; ≤ 40 bright elements; reserve bloom for objects (techniques.md §1b) |
| Every opener is dark with nebulae/particles; the background is never reconsidered per segment | Choose the background from the theme (bright gradient, soft colors, color blocks, paper, photography, or dark); decide per segment in the style brief and change it behind a cut/wipe (techniques.md §7b) |
| Every opener highlights a word (underline/pill) in every sentence, or repeats the exact same pill + star from another project | Word highlighting is optional and decided in the style brief; if used, choose one treatment per video, not for every sentence; ornaments must come from the brand’s visual forms (techniques.md §1) |
| An app/SaaS opener only shows a static screenshot being zoomed or panned | Rebuild the UI from product components and use it (cursor, finger, or self-reactive UI); let data populate and let the UI drive transitions (`opener-konsep.md`, UI animation section) |
| A video is pasted full-screen with `autoplay loop`, runs on its own clock, and all other animation stops while it plays | Mount the clip with `clip()` as a timeline-bound footage layer, wrap it in an animated container/device/frame, and keep text and annotations active above it (techniques.md §9b) |
| Two openers for different products both use horizontal streaks/slashes of light (“lane” / “range”) — a side effect of the rule “an object crosses every second” | Choose background motion from techniques.md §7c (moving gradients, blobs, living grain, light sweeps, rotating shapes, rising particles, breathing grids…) and make it different from the previous project; horizontal flow belongs only to speed/flow themes |
| Transition: a giant flat-color slab/rectangle sweeps diagonally across every cut (“weird square”), or a thin line sweeps across | Use the techniques.md §4c transition menu: 3D push-through, cards rotating from depth, thick objects passing the lens, brand-shaped masks, light sweeps; use at least two types, one with depth, and no more than two wipes |
| A single flat background color (dark or bright) remains from beginning to end | Build the background from ≥ 2 surfaces using menu §7d: horizon glow, diagonal duotone, mesh blobs, spotlight + tint, layered sky, texture — colors come from the palette |
| Background is static, or its color never changes even when segment/energy changes | Background always moves (§7c); its color may change when needed, but give the change a visible trigger: an object covers the lens, UI action, push into a color field, sweeping environment, or cut on the beat (techniques.md §7b) |
| Copying the palette, font, and layout of a reference video supplied by the user | Take only its rhythm and energy; derive the visual skin from the product theme — explain that to the user in one sentence |
| Showing `com.example.app` (package name) in the CTA scene | Remove it. Viewers do not care; if necessary, show only the app-store search line |
| Text in/out with a static camera | Change shot size to the element telling the story (techniques.md §3b) + choreograph overlapping elements (§4b); use camera breathing as a base layer; use push-through only when motivated, about once per video |
| “Zoom in-out” implemented as a few-percent camera breathing — barely visible, video still feels static | Make shot-size changes clear: move close to the element (medium close-up / close-up), then pull back to wide when the composition needs the full frame; keep labels on the screen layer so they are not cropped (techniques.md §3b) |
| Four thick glow layers on every title | Clean white title + subtle drop shadow; reserve glow for OBJECTS (product objects, ornaments) |
| Background warp made of 520 long white lines | 300 short, dim particles in related colors — the background must not compete with the subject |
| Uniform flat blue background | Strong vertical gradient: near-black at the top, glowing near the lower horizon |
| UI elements (status badges) appear before the sentence they support | Attention order: sentence → main object → supporting detail |
| Push-through zoom used for EVERY transition | Motion library: spin, 3D yaw, roll, elements flying past the lens; zoom only when motivated (e.g. diving into a mockup screen). “One transition type across every cut” is a PowerPoint transition template with a higher budget |
| Translational whip-pan exposes the edge of the scene as a black gap | Reads as “turning a page.” Never move the world far enough to reveal its edge |
| Abrupt spin/yaw/roll (sudden zoom + rotation + blur on every cut) | That is video-editor PRESET language, not motion design. Replace it with camera breathing + overlapping element choreography + object wipe |
| UI demo feels static: full UI in frame, fixed camera, only cursor moves, click is too small to read | Let the camera follow the interaction when needed: move close to the click target (scale 1.4–2.2, 0.6–0.9 sec ease in-out), make the click readable, then pull back/pan to the result; not on every click (techniques.md §8) |
| Different product openers still share the same structure: text zooms in then exits left, three feature tiles, typed input box, hook → feature → feature → promise → logo → CTA — it feels templated despite new colors | Create three concept candidates from `opener-konsep.md`, choose one based on the product’s nature; give it a structural fingerprint unlike the previous opener; use at most two canonical components, and only when the concept requires them |

## Common explainer failure patterns

Example: a 30-second history explainer with six scenes that feels like a PowerPoint.

| What was built | Why it feels like PPT | What to do instead |
|---|---|---|
| 6 × `<section class="scene">` containing full-bleed photos, alternately enabled with `autoAlpha` | Replacing a section equals replacing a slide, regardless of transition | One flowing world; scenes change because the camera/world moves or whips to another angle |
| Each section: eyebrow/kicker + two-line title + credit | Three text levels create a slide layout | One large number/sentence + one label that lives in the world |
| Motion is only Ken Burns on photos (1.08 → 1.015) and a `#world` scale bump (1.12 → .96) at every cut | Same motion on every cut = template | Parallax, objects crossing, whip, instruments (map/profile/speedometer), camera breathing that varies by moment |
| Light leak on every cut | Video-editor preset | Save it for one special moment |
| No subject persists between scenes | Nothing is carried forward for the viewer | Hero remains present for > 60% of the runtime |

Lesson: narrative laws alone are insufficient; add structural prohibitions that can be checked in code (SKILL.md → “Structural prohibitions”) and a starter that enforces the correct rig (`assets/starter-explainer.html`).

## Principles that apply to any project

1. **One shot = one statement.** A sentence of ≤ 5 words is stronger than a complete sentence. “Two words. One punch.” beats “This app can do X, Y, and Z for you.”
2. **Attention hierarchy per scene:** sentence first, main object next, detail last — never reverse the order.
3. **Long text is a bug.** If a claim needs > 6 words, split it into two scenes or turn it into a visual (icon, number, mockup).
4. **Metadata is not content.** Remove package names, long URLs, versions, and footnotes. General viewers will not read them; technical viewers do not need them.
5. **UI mockups are the exception to the low-text rule.** An app screen may contain lots of small text because it is read as an IMAGE, not as text. Therefore, the mockup must faithfully match the real app (font, colors, layout).
6. **Movement is also the sentence.** Zoom in = emphasis; tracking pan = gradual reveal; pull-back = reveal; small bounce = playful. Choose motion that means the same thing as the sentence, not random movement.
7. **Use motion-designer transitions, not editor presets.** Two common failures: translational whip reveals an edge (“page turn”); abrupt spin/yaw reads as an editor preset. Correct approach: (a) the camera BREATHES — slow, continuous zoom drift, never jerky; (b) transitions are driven by overlapping choreography of elements entering/exiting; (c) OBJECT WIPE — an element/ornament sweeps close to the lens and covers the frame while the scene changes behind it; (d) fast zoom only when MOTIVATED (e.g. diving into a mockup screen). Any abrupt effect (sudden zoom/rotation + blur on every cut) is a warning sign.
8. **The camera unifies the film.** Once a camera rig moves the entire world, separate scenes feel like one film. Without it, no amount of polish per scene stops the result feeling like an autoplay deck.
9. **Asymmetric entrance/exit rhythm.** Enter slowly but decisively (0.7–1.3 sec, `power4.out`); exit quickly (0.35–0.55 sec, `power2.in`). Symmetry feels mechanical.
10. **Choose 1–2 special moments.** Expensive effects (3D per-word pan, logo build-on) should appear only once or twice. If used everywhere, they stop feeling special.
11. **When in doubt, darken the background and enlarge the text.** Contrast is the cheapest production improvement and the one most often forgotten.

## Quick feel calibration

Take a screenshot of a frame and ask:

- Could this frame work as a corporate slide without changes? → Failure; redesign it.
- Do my eyes know where to look within 0.2 seconds? → If not, remove elements.
- If all text is hidden, is the background still interesting but not noisy? → Both answers should be yes.
- Is something MOVING because of the camera, not only because elements animate themselves? → It must be yes at every transition.
