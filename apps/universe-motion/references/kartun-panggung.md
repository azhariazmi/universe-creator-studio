# Stage cartoon — flat educational cartoon explainer, one stage per scene

The sixth explainer style. Reference figures come from two video types: a ~40-second cartoon story with one character across five environments, and an ~80-second explainer (7 stages, 2 characters, no captions). Common failures are documented below because models can easily be confident that an incorrect result is already right.

**Definition.** Each scene is its own *stage*, approximately frame-sized (1920×1080 plus overscan), drawn in vector, fully alive (≥10 moving objects), and equipped with its own camera. The camera moves only **within** the stage (zoom 1.08–1.95, never wide). Between stages: **cut**, or slide by 96 px / 72 px with blur ≤10 px. VO carries the sentence; the image carries the meaning; **no captions**.

Distinguish this from other modes in this skill:

| | Collage cartoon (`starter-explainer-kartun`) | Stage cartoon (`starter-explainer-panggung`) |
|---|---|---|
| World | one large sheet containing static cutouts | multiple stages, each one frame |
| Main movement | camera travels across static assets | stage contents act; camera follows |
| Scene change | camera push-through | cut / 96 px slide |
| Background | cream paper + grain + stains | bright flat colors, no texture |
| Text | sentence + highlighter pill | no captions; diegetic labels only |
| Assets | generated illustration → cutout | hand-drawn vectors + jointed raster heads |

## Law 1 — One stage per scene; camera is never wide

Reference-project camera plan: 1.95 → 1.08 · 1.65 → 1.14 → 1.18 · 1.90 → 1.12 → 1.36 · 1.45 → 1.57 → 1.17. **None is below 1.08.** Characters in close-up fill ~55–65% of frame height; even in wide shots they remain ~35%.

A real failure: the world was built as one giant map (20,000 px) explored by a camera at zoom 0.2–0.7. Everything moved, but half the video looked like a miniature — houses the size of a thumb, 60% empty ground. It still felt like a “slide with a small picture in the middle.” The fix is not a patch: split the world into frame-sized stages.

Camera pattern per stage: **hold 0.45–0.7 s → one movement per VO beat → hold.** Valid movements: push in toward an object (1.12 → 1.45), tilt toward a roof / underground within a stage deliberately built taller than the frame, or follow a subject (for a jump, the camera follows the arc, with loose framing while airborne). Interpolate zoom logarithmically for an even feel.

## Law 2 — Continuous within a stage; cut between stages

A change in VO sentence does not mean a change of stage. As long as the spatial or causal relationship still helps the viewer, stay on the same stage and change the **action**: a wall lifts to reveal shelves, a meter needle rises, a green light turns on, plants grow in sequence. Change stages only when the location, scale, or explanatory approach genuinely changes. Reference projects: 39.6 s = 5 stages; 81 s = 7.

Accented transitions are used only for genuine location changes (2 of 6 transitions in the reference project); the rest are direct cuts. Proven values:

```
exit    0.28 s  offset = -d · q²        (q = 0→1)
cut
enter   0.42 s  offset = +d · (1-q)³
d = 96 px horizontal or 72 px vertical, blur ≤ 10 px on the container,
NO scale bump, NO additional wipe lines.
```

Apply the offset to the stage camera rig, not by shifting an already-cropped frame. Do not fly across the world for 3 seconds (rise into the sky, dive underground, zoom out) — that is the tiring “hold → long pan while zooming → cut → repeat” pattern.

Cuts between stages do **not** violate “Structural prohibition #1” in SKILL.md as long as each stage is alive (its contents are acting). What is prohibited is a static image that is faded in.

## Law 3 — At least 10 moving objects per stage

These are not decorations: each object explains a place, activity, or relationship. Proven examples: rotating fan (`t·100°`), wobbling meter needle, pulsing status light, water droplets travelling **along a pipe path** (parametric `getPointAtLength`, not dash-offset), shifting river ripples, smoke/steam rising with keyframed opacity, windblown dust, passing birds, swaying laundry, breathing tree leaves, walking chicken with moving legs, shelf lights switching on in sequence then blinking deterministically at random, plants growing then wilting, spreading cracks (stroke-dashoffset), accumulating soil layers, falling water level.

Particles: **one movement tween + one keyframed opacity tween** (`keyframes:{opacity:[0,.9,.9,0]}`), both `repeat:-1`. Two infinite opacity tweens on the same element overwrite each other — the steam never appears.

## Law 4 — Jointed rig, not a whole-body image

A whole-body image has no joints. Proven hierarchy (local coordinates, feet at y=0):

```
root (pelvis at 0,-214)
├─ thigh_L/R  translate(±26,-214)   thigh 118 → knee at +102
│  └─ shin     translate(0,102)     calf 108 → ankle at +96
│     └─ foot  translate(0,96)
└─ torso       translate(0,-214)    body -152..+8, neck -178..-138
   ├─ arm_R    translate(50,-126)   upper arm 98 → elbow +78  (drawn BEFORE body)
   │  └─ fore  translate(0,78)      forearm 90 → wrist +74
   │     └─ hand translate(0,74)
   ├─ arm_L    (same, -50; drawn AFTER body)
   └─ head     translate(0,-160)    chin at neck joint, overlaps neck by 14 px
```

Idle motion that makes a character feel alive without “doing” anything:
body `±1.1° / 1.7 s`, head `±1.7° / 2.3 s`, arms `±1–1.5° / 1.9 s`,
**blink every ≈3.5 s for 0.13 s** (offset per character so they do not blink together).
Walking: `step = sin(t·8)`; thigh `step·15°`, calf `max(0,step)·18°`, body
bobs up and down by `|step|·3–4 px`, and the **elliptical foot shadow shifts too**.
Jumping: thighs, calves, arms, and shadow (shrinking in the air) are all functions of one `jump(t)` curve.
Small actions for each sentence: point (upper arm 6° → -72° in 0.7 s), wave, draw water (arm -62°/-10° yoyo over 0.42 s + crank `+=180°`), fan face (forearm -40° ↔ -70°, 0.35 s).

Expression = swap the head image (happy / worried / surprised), not morphing. Blink = a second head image with closed eyes, opacity 0 → 1 → 0.

Foot shadow: ellipse `rx ≈ 72·scale, ry 16, opacity .13`, drawn **before**
the character, and moves while walking.

## Law 5 — Write transforms manually; GSAP must not control joints

Two recurring traps:

1. **GSAP `transformOrigin` on SVG is relative to the bounding box**, and a group’s bounding box changes when its children move. As a result, shoulders, necks, fan axles, chicken legs — everything rotates around a shifting point: the head appears detached, fan blades float away from the axle, and feet lag behind the body.
2. **GSAP `x`/`y` tweens on a group that already has `translate(...)` overwrite that translation** (absolute value, not an addition). Power poles disappear; clouds never move.

Solution (null-per-joint pattern): each joint has a proxy `{tx,ty,x,y,r,sx,sy}` and writes its own `transform` attribute —

```js
function J(el,tx=0,ty=0){const j={el,tx,ty,x:0,y:0,r:0,sx:1,sy:1,
  apply(){el.setAttribute('transform',
    `translate(${j.tx+j.x},${j.ty+j.y}) rotate(${j.r}) scale(${j.sx},${j.sy})`);}};
  j.apply();return j;
}
tl.to(j,{r:-62,duration:.42,onUpdate:j.apply},at); // rotation axis = local origin
```

Derived rule: the **placement** group (`translate`) and the **animated** group must always be two different elements. GSAP may directly animate `opacity`, `attr`, and `x/y` on elements **without** a transform (rect/circle with `x/cx`), or `scaleX/scaleY` on a single element (whose bounding box remains fixed).

## Law 6 — No captions; text is diegetic only

The reference project has no sentences on screen. Existing text belongs to the world: an “AIRLOCK” sign, an “O2” cylinder, a “DATA CENTER” plate, a “FOR SALE” sign. VO sentences are not rewritten on screen — if the viewer needs to read, the image has not explained enough. Highlighted sentences and highlighter pills belong to collage mode, not this mode.

## Law 7 — Bright flat palette; no paper, no grain

Cream paper + grain + water stains are the skin of *collage cartoon* — they look vintage and wrong in this mode. Proven palette: pale sky gradients
(`#BFDDE3 → #F6EFDD` or `#EDB095 → #F8D8AD`), ground `#D88560`/`#E6D5AC`, cream `#FFF3DC`, navy `#345867`, teal `#237C80`, mint `#8DD3C3`, gold `#F4BC52`, coral `#E0714F`. Flat fill, no outlines, no texture, no vignette. Shadows are limited to contact ellipses on the ground and building side faces at 0.86–0.9× the base color. Choosing a palette from the fixed theme still applies (Law #3 in SKILL.md) — the only thing locked here is **no texture**.

## Character: raster head + vector body

Proven pipeline (identity can come from the user’s photo or be anonymous):

1. **Generate only the HEAD** (one image, transparent background). Successful prompt (without naming any brand):
   > ONE isolated front-facing cartoon HEAD, centered, generous margin. No body,
   > no neck below the jaw, no shoulders, no text. VERY MINIMAL flat 2D
   > educational-cartoon style: broad softly rounded head, simple small ears,
   > hair as ONE solid silhouette (no strands, no highlights), eyes ONLY TWO
   > SMALL SOLID BLACK DOTS (no sclera, iris, highlights, eyelids), two tiny
   > eyebrow strokes, nose omitted, mouth a tiny curved smile line. Flat fills,
   > ~3 colors, no gradients, no outlines, no shading. A clean silhouette for a
   > cutout animation puppet.
   Add identity traits (skin tone, hairstyle, glasses, plain single-color hijab) as separate sentences.
2. **Create expressions and blinking locally** — `scripts/kepala-ekspresi.py`: detect two pupils (dark, nearly square components near the center of the face) and the mouth (a wide, thin component below them), then redraw: blink = skin-colored ellipse + curved line; worried = concave mouth; surprised = circle. Outputs `<name>-{senang,cemas,kaget}[-kedip].png` + `kepala-meta.json` (bbox, pupils, skin color). Do not regenerate for expressions.
3. **Draw the body in vector** using the hierarchy in Law 4; attach the head at the neck joint with an `<image>` whose chin (bottom of bbox) is exactly at (0,0) and overlaps the neck by 14 px. Head width ≈150 px on a 130 px-wide body.
4. All costume variations (shirts, trousers, dresses) use body colors and paths; reuse the same head. Freeze the approved master.

Without image generation access: `character()` in the starter has a simple vector head (skin circle, hair silhouette, two dot eyes, mouth line) — sufficient for this style.

## Proven stages for a “process & impact” story

Home yard (character + phone, response bubble, flying signal) · exterior of a large machine (push-in → wall lifts → interior lights up → tilt toward roof) · riverside factory (two-way flow + circular arrows) · tower and sky (tall stage: tilt following steam toward clouds, rain, wind) · well and soil cross-section (surface at y≈520, layers accumulate, aquifer, labelled suction pipe) · dry land and drought (sun rises, cracks spread, plants wilt, character fans face) · rice-field plot map (grid fills with water in sequence, rain ribbon shifts) · return to a previous stage with a closer camera as the ending.

Character height ≈520 px at scale 1 (head 186 + body). For an underground stage: character height 0.85 and layers ≤440 px so the head and aquifer fit in one frame at zoom 1.08.

## Verification

Capture key portraits at 20–24 seconds (`scripts/snap.mjs`) → 4-column contact sheet, then inspect visually: **is any frame wide?** Are heads/towers clipped? Do characters look “detached” at joints? Are expected objects missing (a sign that a tween overwrote a translation)? For a continuous sequence, render a GIF at 8 fps for one complete stage — not a montage — to prove there are no breaks. Also run mechanical checks: `grep` should find no `transformOrigin:'0px 0px'` / `rotation:` on joints, and no `tl.to(<translated-group>,{x|y})`.
