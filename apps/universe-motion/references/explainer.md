# Explainer — illustrated storytelling, not a promo

For flat educational cartoons with characters (style 6, **stage cartoon**: one stage per scene, jointed rigs, no captions), read [kartun-panggung.md](kartun-panggung.md).
The number of sentences does not determine the number of shots, and more camera movement does not automatically make a video more interesting. The collage recipes below are options, not mandatory patterns for every explainer.

Two commonly used explainer styles:

| | Cartoon + VO | Visual journalism (photographs) |
|---|---|---|
| Best for | science/education, ~75 s, 9:16 | news/geopolitics, ~75 s, 9:16 |
| Background | textured cream paper + color stains | deep black + subtle grain |
| Images | generated flat illustrations (GPT Image 2), background removed → cutouts | freely licensed real photographs (Wikimedia Commons, NASA, DVIDS) |
| Typography | bold Bricolage Grotesque + handwritten Caveat | bold Barlow Condensed + IBM Plex Mono (kicker) |
| Accents | colored pills (orange/teal/red/mustard), marker scribbles | yellow highlighter, red warnings, dashed lines |
| Sound | VO locked to timeline | no VO — text carries the story, 3–5 s reading beats |

An opener sells a feeling; an explainer **delivers an argument**. The anti-PowerPoint rules still apply, with two allowances: a scene may contain a sentence plus one number/annotation, and mockups/maps/charts may be visually dense because they are read as images.

## Step zero: confirm style, aspect ratio, duration, and audio

Users often only say “make an explainer about X.” If left unspecified, the model invents the style, aspect ratio, AND duration — it might become ten minutes. Before writing anything, ask ONE question (use your agent's question-and-answer mechanism if available; otherwise list the choices and wait). Include four details. Skip anything the user has already specified. If a reference video is provided, derive the style from it (its rhythm — see Law #3 in SKILL.md).

**Style** (include one recommendation line: history → 4 or 1; news → 2; product → 3; movement/routes → 5; character-led science/education → 6; light topic → 1):

| # | Style | Feel | Best for | Assets |
|---|---|---|---|---|
| 1 | Collage cartoon | cream paper, flat illustration cutouts, color pills, handwriting | science/children's education, light topics | generated illustrations → background removed |
| 2 | Visual journalism | black, real photographs, yellow highlighter, source tags | news, viral issues, geopolitics | freely licensed photos (Wikimedia/NASA) |
| 3 | White catalogue | white grid, photo cutouts, mixed typography, scribbles | products, brands, company profiles | product/people photos, background removed |
| 4 | Vintage sketch | sepia paper, engraving/etching, classic serif, rust annotations | history, biographies, inventions | generated engraving-style illustrations |
| 5 | Continuous action (vector) | flowing world, one subject, numbers inside the world, changing viewpoints | speed, routes, transport, sports, processes | 100% hand-drawn SVG, no generation |
| 6 | Stage cartoon | bright flat colors, one stage per scene, jointed characters acting, living machines/water/plants, no captions | character-led science/social education, processes and impact, stories | vector bodies and world; generated heads → local expressions |

**The other three details in the same question:**

| Detail | Choices | Default if user says “up to you” |
|---|---|---|
| Aspect ratio | 16:9 (YouTube/screens) · 9:16 (Reels/TikTok/Shorts) · 1:1 | 16:9 |
| Duration | 30 s · 60 s · 90 s | 60 s |
| Audio | silent · VO supplied by user later (build first, retime later) · music only | silent, but still write the VO script |

Do NOT ask about captions (default off) or player (default off, autoplay + loop).

**Duration guardrail:** follow the brief and VO duration; keep the default concise. Scene count is determined by changes in context. Several sentences can use one world whose activity develops. Cut excess material instead of extending the video. For a “10-minute” request, confirm, then split into chapters of at most 90 seconds with separate files.

## Delivery: include the VO script in the message; the user supplies the recording

Explainers usually end with VO supplied by the user (recorded personally or generated with their chosen TTS service). The standard sequence is therefore: build silently with reading-time timing → deliver `index.html` + the VO script IN THE closing message → ask the user to record/generate and send the audio → retime the video to that audio. Example closing message:

> VO script (one paragraph per scene; write numbers as words):
> 1. …
> 2. …
> Record or generate it with your chosen voice — speak naturally, with ~1 second between paragraphs; WAV/MP3 are both fine — then send it here. The video will be synchronised to that recording.

Save the same script as `vo-script.md`. Do not merely say “the script is in the file”: the user reads the message, not the folder.

## Start from the correct starter

An explainer ALWAYS starts from the starter for its style (in `assets/`):
`starter-explainer-kartun.html`, `starter-explainer-jurnalisme.html`, `starter-explainer-katalog.html`, `starter-explainer-sketsa.html`, or `starter-explainer.html` for continuous action. They share one rig; only the **surface** differs (background texture, asset types, fonts, colors). There are two motion modes:

| Mode | World | Main movement | Styles that use it |
|---|---|---|---|
| FLOW | parallax strips flow according to the speed profile; subject stays in frame while world objects pass | the world moves | continuous action (vector) |
| COLLAGE | stationary paper/photo/white surface containing cutouts and photos; may be larger than the frame | camera: `into` → `settle` → `look` → `home`, then HOLD; assets `fly` in and keep swaying | collage cartoon, photo journalism, white catalogue, vintage sketch |

Both may be mixed in one video (e.g. collage for history, then whip to a map simulation). The collage starter already contains the required example choreography:
start close on asset A → `look` toward asset B → `home` (finish zooming out) → only then `say` the sentence + `draw` annotation + label → `unsay` → `into`/`settle` push-through to scene 2, which is outside the frame (not a section faded in).

Scrubbing trap: GSAP `tl.pause(t)` suppresses callbacks (`suppressEvents`), so `onUpdate: applyCam` does not run during snapshots/scrubbing even though it works during normal playback. Seeking must use `tl.pause(t,false)` and then `applyCam()`. Do not write from scratch or start from the opener starter — that almost always produces “sections fading in.”

## Defaults that are often misunderstood

- **Aspect ratio: default 16:9 (1920×1080) or follow the user's screen.** 9:16 ONLY when requested (Reels/TikTok/Shorts). Do not assume every explainer is vertical.
- **No player.** Autoplay + loop; scrub panel only with `?debug=1`.
- **No subtitles/captions.** By default, do not put VO text at the bottom of the screen; captions only if requested. Information is carried by large numbers, labels that belong inside the world (station signs, nameplates), and imagery.
- **Learn principles from references; do not copy their layout devices.** Three-column panels, bottom subtitles, odometer shapes — if a reference uses them, they are examples, not recipes. Take the principle (numbers inside the world, subject always moving) and express it in your own way.
- **Scale the stage to the window with `position:absolute; left:50%; top:50%; transform:translate(-50%,-50%) scale(s)`**, not a grid with `place-items:center`. The grid cell inherits the raw stage height, pushing the stage down and cropping it.

## Structure learned from references (not copied)

Good collage and visual-journalism explainers share a backbone. This backbone may be reused:

1. **Hook** = one image + one intriguing claim (viral fact, unusual number, question).
2. **Explicit question** on screen (“How is that possible?”, “Why this year?”).
3. **Visual context**: map / location photo / illustrated world, with labels and one red circle at the key point.
4. **Large number** counts upward, then is compared (before/after bars).
5. **Timeline** with 2–3 dates, one sentence per date.
6. **Chart** draws itself (price line, area beneath it).
7. **Audience impact** (“felt in everyday spending”).
8. **Ending echoes the hook** + a small source list.

Do not take the palette, fonts, exact layout, mascot, or wording. Replace all of them.

## One scene = 3–5 accumulating elements (not one image)

A common failure: each scene contains only ONE cutout and one sentence. Even if the camera moves, viewers cannot picture what is being described — one symbol is not enough to explain it. A good journalistic explainer (~20 beats per 30 s) uses this pattern:

1. **Accumulate by phrase.** Each VO phrase ADDS one element; earlier elements remain in place. A scene ends with 3–5 elements (maximum 5) that explain the idea together: subject (photo/cutout) + evidence (document, clipping, screen) + scale (number or repeated grid) + label/date stamp + scribble. Example: “enemy messages could not be read” = ship → submarine passing → intercept radio → telegram sheet with changing cipher + SECRET stamp → sentence.
2. **Evidence, not decoration.** Choose elements that answer “what did it look like?”: typed document with stamp (case name · GUILTY), newspaper clipping with phrase highlighted, source card (media badge + headline), screen/mockup, date block. Build documents in HTML (white paper + thin border + mono font + angled red stamp) — no need to generate them.
3. **Repeat to show scale.** Multiply one image into a grid (one schoolchild photo becomes dozens; one machine rotor becomes 12 rotors) with staggered `back.out` animation — more impactful than a number alone. Keep the number, but do not make it the only evidence.
4. **Photo → document.** Zoom a photo out until it is revealed to be on a magazine/newspaper cover; a year block appears beside it. One asset, two meanings.
5. **Elements that animate independently** (deterministic from `tl.time()`): cipher letters change, then resolve into readable text; clock hands race to midnight; number counts upward; judge's gavel strikes.
6. **Keep one camera per scene**: elements accumulate in the same area; camera makes a small `look` (±200 px, z 1–1.15) to welcome a new element. A new element means a small look, not a cut.
7. **Text limits do not change**: one large sentence + one label per scene. Documents/stamps/date blocks/handwritten notes count as OBJECTS (read as images), not extra text levels — provided their content is no more than three short lines.
8. **Fast supplementary assets**: photoreal props (“studio product photo, isolated on pure white”; Higgsfield `gpt_image_2_5`, no real human faces) can be layered with `mix-blend-mode:multiply` — the white background disappears over the grid without background removal. Do not add `drop-shadow` to multiply elements (the shadow becomes rectangular); the photo already has a shadow. Archival photos with complex backgrounds still go through `image_background_remover` (requires `prompt`), then crop transparent margins (alpha bbox) so CSS dimensions match the content.
9. If `remove_background` removes the subject (ship disappears, leaving another ship's bow), do not force it — generate a replacement prop.

Helpers in `assets/starter-explainer-katalog.html`: `slam` (stamp slams down), `block` (date block revealed from left), `multiply` (staggered grid); CSS `.doc`, `.stampblk`, `.pnote`, `.grid`, `.cut.card`.

## Technical recipes

**9:16 stage:** `#stage` is 1080×1920; `fit()` is the same as 16:9. Title 88–168 px, mono kicker 26 px, photo credit 20 px bottom-left.

**Word-by-word sentence animation** (`say/unsay`): each word is a `<span class="wd">` (nowrap), entering with `yPercent 60→0, scaleY 1.3→1`, stagger 0.07–0.12, vertical blur. Highlight word: `<span class="wd hl"><i></i>word</span>` — the `<i>` is the highlighter, scaling `scaleX 0→1` from the left AFTER the words finish (`hlAt`). Do NOT combine a phrase that must wrap into one `.wd` (that causes text overflow outside a 9:16 frame).

**Photos** (`photo(sel, at, end, {from,to,x,y})`): `object-fit:cover`, enter with directional blur, then Ken Burns `scale 1→1.12–1.25` + slight movement throughout the scene (`ease:'none'`). Dark gradients at top/bottom (`.dim`, `.top`) maintain text contrast. Light grain with `mix-blend-mode:overlay`.

**Illustration cutouts** (`enter/leave`): enter from below with `back.out(1.4)` overshoot, drop-shadow on the wrapper element. Put color filters (grayscale) on `<img>`, not the wrapper — `blurTween` writes `filter` on the wrapper and removes other filters.

**SVG annotations** (`draw`): `strokeDasharray = L`, `strokeDashoffset L→0`. Set `opacity:0` until the start time — round linecaps at length 0 look like stray dots. Dashed lines cannot use dashoffset (they appear to “move”); use `clip-path: inset()` opened from the left (`drawDash`).

**Maps:** public-domain satellite imagery (NASA MODIS/Worldview) as a base + mono `.tag` labels with yellow left rule + red circle + dashed route. More accurate and faster than drawing the map yourself.

**Line charts:** calculate points from data in JS; draw the `path` using dashoffset, fade in the gradient area afterwards, stagger-pop data points, and label only 2–3 important points (start, peak, end).

**Large numbers:** tween an object `{v}` → `textContent = Math.round(v)`; use `font-variant-numeric: tabular-nums`.

**Per-scene tint:** full-frame `.tint` layer (night/cool/dark) inside `#world`, tween opacity — inexpensive and immediately changes the mood.

**Scene transitions** (`cut`): push the old world to 1.05×, then the new scene enters at 1.08–1.12× and settles to 1 over 0.8 s; old elements leave upward with blur WHILE the new ones enter. The camera keeps breathing between scenes.

**Retime to VO delivered later** (video is designed without audio first).
Without FFmpeg: open `scripts/vo-pauses.html`, choose the audio, and copy `SEG` (start of each speech segment), `PARA` (start of each paragraph = scene), and `DUR`; values match `silencedetect` (threshold -30 dB relative to peak, silence ≥0.45 s, paragraph ≥0.8 s; adjust if VO is noisy).
Do not rewrite `build()`. Wrap `tl.to/fromTo/set` with a linear per-scene position mapping `T(t)` from old scene boundaries (OLD) to new paragraph starts (NEW, from `silencedetect` silence ≥0.9 s; noisy VO may need threshold −25 dB). Tween durations stay unchanged; only their positions stretch. Calculate push-through transitions directly in the new timeline (`T(cut)-.9`) so they remain precise. One VO file is easier than eight clips.

**VO locked to timeline** (when present): one `<audio>` per clip + `syncAudio()` in the rAF loop: if timeline is playing and `t` is within the clip range → `currentTime = t - start`, play; otherwise pause. A first “Start” button is required because of autoplay restrictions. Scene duration follows clip duration (measure with ffprobe first).

## Image sources

- **Generated** (cartoon): Higgsfield `gpt_image_2` (1k, medium), use one style prefix for all assets (“flat vector, thick brown outline, warm colors, plain white background”), then `remove_background` → transparent PNG. Generate in one batch for consistency.
- **Real photos** (journalism): Wikimedia Commons API
  `action=query&generator=search&gsrnamespace=6&prop=imageinfo&iiprop=url|extmetadata&iiurlwidth=1920`
  → check `LicenseShortName` (Public domain / CC BY / CC BY-SA), download 1920 px thumbnail, and show credit on screen. NASA (MODIS/Worldview) and DVIDS/DoD are public domain. Do not use news/TV screenshots.
- If an exact location photo is unavailable, use a similar photo and label it “illustration” — never imply it is the exact place.
- **Supplementary video:** 3–8 s footage layers (see `techniques.md` §9b) — from the user, licensed stock, or generated through MCP with approval (label “illustration/reconstruction” for factual topics). Footage remains inside the scene design: card, frame, annotation, number.

## Named entities MUST appear (critical rule)

A common failure: a company is named without showing its photo, an inventor is named without showing their face, “17 factories” without showing factories, or a product is named without showing its packaging — viewers cannot connect the word to the image. Procedure:

1. From the script, write an **entity list**: people, companies, buildings/cities, products/variants, events. Each entity gets one image in its scene.
2. Source priority: freely licensed photo (Commons/NASA) → official photo from product/site/article (`og:image` from page, with credit) → user-supplied photo → generated photoreal image labelled “illustration” only for generic places/objects (factory, production line), **never** for real people's faces.
3. Photos of people from composites/memes (e.g. viral screenshots) may be cropped and background-removed as cutouts — this is actually suitable for collage style. Cite the source.
4. If all options fail, ask the user before using a silhouette/placeholder.

## Mobile readability (hard rule)

Illustration captions at 22 px and name sublabels at 26 px are nearly unreadable, especially on phones. A 9:16 video is watched on a ~6-inch screen, and safe-area scale 0.78 makes everything smaller. MINIMUM sizes on a 1080 px stage (before safe-scale):

| Text type | Minimum |
|---|---|
| Body copy / caption | 44 px |
| Name label, kicker, year | 34 px (sub-label 32 px) |
| Credit / source | 30 px, sufficient contrast (opacity ≥ .6) |
| Handwritten annotation | 48 px |
| Title | 100 px and above |

If using safe-scale, multiply by 1/0.78 first. No text below 30 px, period. If information “does not fit,” split it into another scene or remove it — do not shrink it.

## Variation, not a fixed pattern

Two habits make videos feel repetitive:

- **Ghost text / oversized year:** choose ONE style for a whole video (outline in one scene and filled in another feels inconsistent). Ensure visibility: fill opacity ≥ .18–.25, not .08–.12 where it blends into the background. Use other styles (outline, blur, cropped by edge) in other videos, not mixed in one video.
- **Circles / annotations** do not have to be dashed. Alternate: thin solid line, accent-color line, double line, corner box, hand-drawn underline, or no circle at all.

## Assets must feel alive

A cutout swaying ±10 px over 2 s looks static. Minimum: ±22–28 px sway over 1.3–1.8 s (`sine.inOut`, yoyo), plus slight ±1.5° rotation and slow scale growth 1→1.06 over the scene, and horizontal movement by several dozen pixels. Give each object a different phase/duration so they do not move in sync. For large objects (ships, cities), add directional movement (sailing, camera push) with `ease:'none'`.

## Collage camera recipe: close-up → glide → zoom out

General shot-size principles for all video types are in `techniques.md` §3b. This is one recipe for text-based collage. For character/process animation, the camera may stay put, follow the subject, or travel through the system after the initial reveal. Do not force this recipe on every segment; narrative needs must justify it.

This recipe addresses three common failures: (a) animation that only has “element enters, element exits” feels like PowerPoint; (b) after zooming out, pushing in again toward a note makes “other information get cropped”; and a direct cut from wide to close-up “feels sudden because the background suddenly zooms in.”

- Camera rig `#world` = camera: state `C={x,y,z}` (focus point in scene coordinates + zoom), applied every frame: `transformOrigin:'0 0'; scale:z; x:540-sx*z; y:960-sy*z` with (sx,sy) the focus point after safe-scale. Helper `look(at,x,y,z,dur,ease)`; `HOME` = identity position (frame center, z 1) — calculate from safe-scale, not blindly from (540,960).
- **Per-scene pattern**: begin close-up on first asset (z ≈ 1.4, settle to 1.32) → glide to second asset as it enters → zoom out to HOME as title appears → HOLD at HOME until transition. No further push after zoom-out; animate the note/route elements instead.
- **Transition = push-through** (not a jump): 0.9 s before the cut, old elements have already left and camera pushes (`power2.in`) toward the first asset of the next scene; exactly at the cut, the new scene appears in that framing and settles (`power3.out`). A continuous background makes the cut feel seamless. The first asset must enter within ≤0.1 s after the cut so the close-up is not empty.
- **Required order: finish zooming out FIRST, then show text.** Reason: text appearing during or before zoom-out feels “cropped.” Title, body, year label, handwritten note — schedule all ≥0.1 s after `home()` finishes. Keep zoom-out short (1.0–1.2 s) to leave reading time; if it does not fit, remove a sentence (the opening sentence already carried by VO is the first candidate).
- Panorama (city, ship): pan across for 2.5–3 s at z 1.3–1.5, then go HOME. Objects entering from the side are “welcomed” by a camera that moves with them.
- Required: background/paper much larger than frame (`inset:-1400px`) and vignette OUTSIDE the rig; do not stack other scale tweens on the rig (they replace the camera breathing with this choreography).

## Social formats (IG Reels / TikTok / Shorts)

- **Safe area:** wrap all scenes in `.safe{transform:scale(.78); transform-origin:50% 45%}` → top margin ~190 px, bottom ~230 px on 1080×1920 so captions/navigation do not cover content. Grid/background remains full size.
- **No controls:** no Play overlay or slider. R = replay, Space = pause. Keep `?clean=1` for rendering.
- **Audio must be audible from the start.** Browsers block audio autoplay without a gesture (also on `file://`), and users interpret “no sound” as a bug. Two layers:
  1. On page load, try `vo.play()`; if successful → play with sound from 0.
  2. If rejected: **DO NOT start silently** — hold on the opening frame with a small “tap / press any key” hint, then the first gesture starts video + audio together from 0. Playing visuals first and restarting on tap feels like missing audio.
  Do not create launcher files (`.cmd`, `.bat`, shell scripts) to force autoplay — deliverable is only `index.html` (+ `assets/`). The play-muted-then-unmute trick also fails: unmuting without a gesture is still blocked.

## Facts

News explainers require sources: research first (EIA/official institutions, major media, Wikipedia Current Events for dates), save the source list in README and show a short version on the closing card. Do not display unverified numbers — use a qualitative claim instead.

## Known pitfalls

| Symptom | Cause | Fix |
|---|---|---|
| Sentence overflows 9:16 frame | a long phrase was made one nowrap `.wd` | split it word by word |
| Phone mockup covers third title line | phone position calculated for a two-line title | measure actual title height; phone starts ≥60 px below |
| Cutout remains colored despite grayscale | `blurTween` overwrites wrapper `filter` | put color filter on `<img>` |
| Stray red dot appears before annotation draws | round linecap at zero dash length | `opacity:0` until `draw` starts |
| WebGL canvas background is unnecessary | 2D explainer | skip Three.js; use `#world` rig + tint + grain |

## Third style: “white catalogue” (photo cutouts on white)

Characteristics: white background with a fine grid, product cutouts, objects flying past the lens, dashed circles, mixed script + bold italic sans typography. Suitable for product/brand explainers (~60 s, 9:16, no VO) using real colors and photos — not black-and-white, not cartoon.

- Background `#fff` + 120 px grid `rgba(0,0,0,.07)` faded toward edges (radial mask). No grain, no vignette — clean.
- **Cutouts** = Commons photos with backgrounds removed (import URL into Higgsfield `media_import_url` → `remove_background`; more reliable than upload + PUT). Two-layer `drop-shadow` (soft distant + thin close).
- **Supporting props** (chopsticks, globe, noodle blocks) may be generated photorealistically as “studio product photo, isolated on pure white” and background-removed.
- **Mixed typography** per beat: script (Caveat) for connectors (“see how”, “then…”), 900-weight sans for subject, 900 italic for numbers/claims, wide-spaced mono-ish uppercase kicker, small gray body copy. Entry: script `scale .7→1 back.out`, bold from left with horizontal blur, body line by line.
- **Dashed circles** around main object: fixed `stroke-dasharray`, reveal with `clip-path: inset()` from left (not dashoffset).
- **Objects passing the lens** (`pass`): large cutout flies diagonally with constant horizontal blur, 1.2–1.3 s, then disappears — use 1–2 times per scene.
- SVG world map at ~.16 opacity + red dot + dashed route.
- Pitfall: tall cutouts (portrait photos) can collide with body copy — calculate height from photo ratio; put body copy ABOVE the map/object if needed.
- **Evidence elements** (historical-character explainer ~50 s, 9:16, VO): photo card (`.cut.card`: archival photo with 16 px white frame, slight grayscale), typed document (`.doc`: widely tracked Inter title + Plex Mono + red/green `.stamp` slammed down by `slam`), date block (`.stampblk` black/yellow revealed by `block`), handwritten note (`.pnote` Caveat on cream paper), repetition grid (`.grid` + `multiply`), SVG clock with hands tweened using `rotation` + `svgOrigin`. See “One scene = 3–5 accumulating elements.”
- 9:16: W=1080, H=1920, wrap `#world` in `.safe` (scale .78); scene areas 1080×1920 arranged in the world (1600 px horizontal spacing, 2400–3000 px downward so cutouts from previous scenes are not visible); grid paper is 14000×12500 px to cover all areas.

## Fourth style: “vintage sketchbook” (sepia engraving on aged paper)

Used for a historical explainer (steam engine, 64 s, 9:16, silent).

- Generate all images in one batch with the same prompt prefix:
  “Vintage 19th-century copperplate engraving illustration, fine sepia ink cross-hatching, etching style … isolated on a plain white background, no text, no border”. For historical portraits: “engraved portrait … bust inside an oval” — specify era/profession, not the person's name, then add their name as an on-screen label and credit it as “engraving-style illustration.”
- Remove backgrounds, then place cutouts with `mix-blend-mode:multiply` over a paper texture (also generated, 9:16) so the ink appears to soak into the paper; shadows only for large objects.
- Typography: bold display serif (Playfair Display 900) + italic Garamond for connecting phrases + spaced small-caps (Cinzel) for year/name labels; rust-colored handwritten annotations; transparent gold highlighter.
- Large year as an outline “ghost” at the top, “Place · Year” label below — a timeline without a timeline line.
- Generator rate limit (max 4 concurrent jobs): submit background removal in batches of 3–4.

## Fifth style: “continuous action” — one subject that never stops

A remedy for explainers that “feel like PowerPoint slides” even though the camera is choreographed. Example pattern: high-speed sports explainer (flat illustration, 16:9): all facts are delivered WITHOUT stopping the action. It can be 100% procedural SVG drawn in JS (no generated images) — that is what gives it an After Effects motion-graphics feel.

Principles (order matters):

1. **One hero from second 0 to the end.** The main subject (athlete, train, motorcycle, courier) never leaves the frame. The WORLD around it changes, not the subject. If there are 10 scenes, the hero appears in all 10.
2. **Always moving.** Background flows (2–3 parallax layers, looping), with speed lines, sparks/dust/smoke particles; the subject itself sways subtly. Not one second is completely still — even while a large number is being read.
3. **Numbers are stage props, not overlays.** A large number stands inside the world (behind the subject, with parallax depth), then the subject CROSSES IN FRONT OF IT and sweeps it away. Changing numbers (35 → 43) rotate like an odometer in place, not fade in/out.
4. **Change viewpoint, keep the subject centered.** Side → front (head-on) → angled through a turn (rotate the whole world 8–15°) → overhead (top-down). A viewpoint change marks a new scene; no cut required.
5. **Palette change = tempo change.** When the story intensifies (speed, danger), change the background color in 0.3 s + motion blur; keep the subject. Return to the original palette when the pace slows.
6. **Comparisons stay inside the same world** (comparison number stands in background, comparison object travels in another lane), not split into panels — splitting the screen feels templated and stops the world.
7. **Only two text levels:** large number + world label. No subtitles (see “Defaults that are often misunderstood”); no kicker/body/badge.

Technical recipe (HTML + GSAP):

- Hero = several PNG layers (body, head/helmet, vehicle, shadow) inside one `#hero` so each part can sway independently (`yoyo` ±6–10 px with different periods) + nudge `#hero` ±25 px.
- Background = 2–3 wide strips (`width:300%`) looped on `x` (`repeat:-1`, `ease:'none'`); rear layer moves at half the front-layer speed. Change “location” by replacing strip content while it is outside the frame.
- World numbers: elements in `.deep` layer (scale .9, moving at ¾ of foreground speed), so the foreground subject occludes them while passing. Odometer: two stacked `<span>` elements in `overflow:hidden`, tween `y`.
- Viewpoint change: prepare 2–3 hero image sets (side/front/top) generated in one batch with identical style; whip for 0.25 s (directional motion blur + 60 px shift), then the next set is already moving.
- Turn: rotate entire `#world` 8–15° over 1.5 s; subject leans slightly more (lead by 3–5°).
- Palette: all colors through CSS variables; tween `--bg`, `--ink` with GSAP (no `registerPlugin` needed; tween an object then `style.setProperty`).
- World objects get `t0` (enter) and `t1` (remove) so a mountain/portal already “passed through” is not still drawn in front of the subject.
- Hiding a view with `visibility:hidden` does NOT hide child SVG elements that have their own `visibility="visible"` attribute — the child attribute overrides the parent, so an object “bleeds” into another view (map marker appears over side-view train and looks blurred because the old view still has a filter). To show a child, REMOVE its attribute (`removeAttribute('visibility')`); do not set it to 'visible'.
- Floating buildings/platforms: use only canopy + thin posts, with no wall behind the subject and no platform floor in front of the wheels. Put windowed walls in the rear layer and platform floor in the foreground layer to cover the bogies.
- SVG groups scaled/rotated around their local (0,0) point (approaching train, leaning subject): write the `transform` attribute directly (`translate(x y) scale(s)`), do not use `gsap.set` — GSAP `transformOrigin` is measured from the element's bounding box and `svgOrigin` from global coordinates, so the object jumps or disappears when small.
- Text sizes still follow “Mobile readability.”

**Viewpoint MUST change.** “Subject from the side + text” from beginning to end feels static and monotonous even if the background flows and camera moves. Rule: no three consecutive scenes with the same angle, and each new fact should ideally have its own “instrument.” Proven viewpoint catalogue (all vector, all from the same rig):

| Fact | Viewpoint / instrument |
|---|---|
| Opening & ending | side view (visual anchor — only here may the subject simply pass through) |
| Speed | driver's cabin: speedometer needle sweeps + digital number changes; track flows through windshield |
| Route / distance / stops | map simulation: route draws, marker moves, points pop, camera zooms from start → entire route |
| Terrain / tunnel / slope | elevation profile (contour graph), route cuts through hill, tunnel is a hollow segment; longest is highlighted then zoomed |
| Time comparison | map race: three markers start simultaneously in their own lanes, one travel clock runs; winner arrives while others are only ¼ through — no panels |
| Quantity / capacity | interior: perspective cabin aisle, rows of seats illuminate in sequence, scenery flows past windows |
| Proximity / scale | front view: subject approaches from vanishing point until it fills the frame |

A good sequence: side → cabin → map → profile → map race → front → interior → side. Each view = one `<div class="view">` with its own SVG, swapped with a whip (blur + 0.3 s shift); each view remains a pure function of the same world time/distance, so VO sync is unaffected by switching views.

Cheapest way to break monotony if there is time for only one: **route-map simulation**. A stylised vector map (coastline, river, reservoir, mountain icons, thin highway, city blobs, compass + scale); route drawn with `stroke-dasharray = length` and `dashoffset` following progress; subject marker moves via `getPointAtLength` and rotates along the tangent; stations/points pop (scale 0→1 with slight overshoot) as progress passes their path fraction; map camera starts zoomed 2–2.5× at the starting point, follows the marker, then widens to the full route (`translate(center) scale(z) translate(-cx -cy)` calculated from progress). Total figures (distance, time) appear after zoom-out. Without this, “subject + text” from start to finish still feels static even with a flowing background.

Side camera must also “breathe”: keyframe sequence `[t, zoom, cx, cy]` (push in 1.06–1.12× at important moments: large number, tunnel portal, arrival) + slow ±0.6% oscillation, applied to one wrapper `<g>` around SVG contents — not to HTML text attached to the camera.

Pitfall: if the hero changes image every scene (new pose, new colors), the “one subject” effect is lost — preserve silhouette, colors, and screen position. And do not stop the background for text reading; slow it to 40% instead.

