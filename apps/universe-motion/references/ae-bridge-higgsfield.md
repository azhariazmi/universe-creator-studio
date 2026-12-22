# After Effects via the Higgsfield bridge — building stage cartoons directly in AE

Read this when the user has opened an After Effects project, the Higgsfield bridge (MCP `ae_*`) is connected, and they ask for the explainer to be built **directly in AE**. Reference metrics from one stage-cartoon explainer build (103 sec VO, 10 stages, 20 jointed characters, 96 PNG assets): about 67 minutes from master comp to final contact sheet, about 100 AE tool calls, and 0 Higgsfield credits. The style laws remain in `kartun-panggung.md`; this document covers only HOW to build through the bridge.

## What the bridge can and cannot do

| Can do | Cannot do (workaround) |
|---|---|
| `ae_build_scene_from_lottie` creates a comp + precomp + simple shape layers in one operation | Large Lottie files (>~60 KB): split them; use Lottie only for the **skeleton**, then fill with atomic operations |
| `ae_batch` runs dozens of operations (`add_shape_layer`, `add_null_layer`, `import_image`, `modify_layer`, `set_keyframes`, `set_expression`) in one call | `apply_gradient`, `get_layer_info`, and `export_frame` inside a batch cause the entire batch to fail; call them separately |
| `add_shape_layer` supports rectangles (with `roundness`) and ellipses, with colors `{r,g,b}` in the 0–1 range | Paths/polygons/stars, strokes, and shape gradients: draw as SVG externally, render to PNG, then import |
| `ae_import_image` supports PNG/JPG/WAV (WAV produces a harmless “hidden property” warning) | SVG (“invalid file type”); files in an agent app’s temporary/virtual folder are often invisible to AE → copy assets to a normal folder first (e.g. `C:/aset-ae/`) |
| `ae_apply_gradient` applies a 2-stop Gradient Ramp / 4-Color gradient to a static shape (sky) | Gradients on keyframed layers; gradients inside a batch |
| `set_expression` on Position/Scale/Rotation/Opacity/Anchor | Expressions on effect properties or paths; `ae_reorder_layers` always returns “layer not found” → **stack order = creation order**; create back to front |
| `ae_export_contact_sheet` (5–8 timestamps) and `ae_export_frame` → r2.dev URL | Viewing r2.dev URLs from Indonesia (blocked) → relay: `media_import_url(url)` in Higgsfield MCP → `curl https://d2ol7oe51mr4n9.cloudfront.net/<user>/<media_id>.png` → Read. Relay sometimes fails (“Something went wrong”); export again, as a new URL usually works |
| `ae_get_layer_info`, `ae_list_layers`, `ae_list_compositions` for numeric verification | Saving the project, rendering, deleting comps. The user must press **Ctrl+S**; export MP4 through Render Queue or `aerender.exe` |

The most common bridge traps:

1. **A new null starts at (960,540).** If you call `add_null_layer` and immediately parent children to it, every child without keyframes jumps −960,−540. Immediately call `modify_layer` to set anchorPoint `[0,0]` + position `[0,0]` on the null BEFORE any parenting.
2. **Parenting to an already-keyframed CAM** bakes the CAM transform into the child: its position shifts and scale shrinks. After parenting, explicitly reset the child’s position/scale (or parent first and animate CAM later).
3. **Keyframes on parented layers use parent space.** An eye inside a head is not `[932,472]` (comp space), but `[-28,-2]` (relative to the head center). Wrong coordinate space throws facial features outside the frame.
4. **Partial batches.** If one operation fails with `stopOnError:false`, other operations are still applied; inspect `results[i].ok` individually and do not rerun the entire batch.
5. **Lottie: child positions are written in comp space**, not relative to the parent; the converter also creates duplicate comps when names match and discards gradients/images/masks/expressions. `ip/op/st` on precomp layers are translated correctly — use them for master timing.
6. **A contact sheet inside a precomp zoomed by the master looks blurry** → the camera is not on the master precomp layer, but on the `CAM` null inside each stage.

## Proven architecture

```
# <title>                    master comp 1920×1080 30fps, duration = VO
├─ VO (wav)                  at second 0
└─ > P01 … > P10             precomp layers, ip/op from VO pauses, st = ip (local start 0)
     ### P01 <stage name>    precomp, duration = segment + 0.6 sec (P04 +8 sec if reused as ending)
     ├─ sky                  comp-sized rect from Lottie → ae_apply_gradient
     ├─ CAM                  null, anchor [0,0] pos [0,0]; parent ALL world layers here
     ├─ hills, ground, …     PNG 2× from SVG, scale 50, anchor from manifest, pos = comp pivot
     ├─ <character> ROOT + 29 parts   native AE shapes (see rig)
     └─ dark/morning/fire layers       PNG/rect overlays, created LAST (topmost), keyframed opacity
```

**Camera = CAM null.** To view point (x,y) at zoom z:
`CAM.Position = [960 − x·z, 540 − y·z]`, `CAM.Scale = [100z, 100z]`. Keyframe with `influence` 50–75 for easing. Zoom is never < 1.08 (Stage Cartoon Law 1).

**Reusing a comp as another stage** (the ending reuses the campfire stage):
add a second precomp layer in the master with `st` = ip − local_start_time; place ending animation at that local time (e.g. 13 sec), separated from the first scene with a double hold keyframe (12.93 → 12.967) to prevent interpolation between scenes.

**96 px slide accent** (once, for a change of era): keyframe the precomp layer Position in the master — P08 960→864 (0.3 sec, influence 70→10), P09 1056→960 (0.4 sec, influence 10→80); add Scale 100→111 and 111→100 at the same time so comp edges are not exposed.

## Workflow

0. Lock the rundown for each stage to VO pauses (`vo-pauses.html` or `ffmpeg silencedetect`), plus a camera list per stage `(t, x, y, z)`. The stage-cartoon style brief is still required.
1. **Build the skeleton with one small Lottie:** master comp + each precomp contain only the `sky` layer; precomp layers in the master use `ip/op/st`. Import the VO WAV into the master.
2. **Generate illustration assets from code** (`scripts/ae/bridge/aset-svg.py`): each asset is one drawing function (rect/ellipse/smooth path) in local coordinates with a defined pivot; the script writes SVG + `manifest.json` containing `png, pos, anchor(px 2×), scale 50`. Render all with `node scripts/ae/bridge/svg2png.cjs <folder>` (Puppeteer, transparent PNG at 2× SVG dimensions). Draw according to camera zones: anything outside zoom ≥1.08 does not need to be drawn.
3. **One `ae_batch` per stage**, ordered back to front:
   `add_null_layer CAM` → `modify_layer` CAM anchor/pos 0 → `import_image` + `modify_layer` (anchor, position, scale 50, initial opacity) for each asset → `modify_layer parentLayerName:"CAM"` for all → `set_keyframes` for camera & assets → `set_expression` for idle motion. Call `ae_apply_gradient` for the sky separately BEFORE the batch.
4. **Characters:** `python scripts/ae/bridge/rig-tokoh.py "<comp>" <prefix> <x> <gy> <scale> [variant]` prints about 90 operations; add `modify_layer <prefix> ROOT parentLayerName CAM` and reset ROOT position/scale (trap 2). Send as one `ae_batch` per character (about 15 KB). Once the rig is built, a second batch contains poses/actions + idle expressions.
5. **Verify each stage** with `ae_export_contact_sheet` at 5–8 key timestamps → relay → inspect. Check: intact rigs (no detached joints), stable background (traps 1–2), overlays on top, ≥10 moving objects. Finally, export a **master** contact sheet with one timestamp per stage + transition timestamps.
6. **Handoff:** ask the user to press Ctrl+S (the bridge cannot save), remove test comps, and render through Render Queue or:
   `"C:/Program Files/Adobe/Adobe After Effects 2026/Support Files/aerender.exe" -project … -comp "# …" -output ….mp4`.
   State any remaining compromises (e.g. layer order cannot be rearranged).

## Native character rig (`rig-tokoh.py`)

Proven pattern: **create the shape at comp position → `modify_layer` anchor = joint point (layer coordinates, relative to shape center) + position = joint point (comp coordinates) → parent**. Parenting preserves the visual position, and Rotation pivots exactly at the joint.

```
<p> ROOT (null, pelvis = gy − 214s, anchor [50,50])
├─ thigh-L/R (anchor [0,−52s], hip joints ±24s) → shin (knee gy−112s) → foot (ankle gy−16s)
└─ torso (anchor [0,76s], pelvis joint)
   ├─ arm-L/R (shoulders ±52s, gy−340s) → forearm (elbow gy−262s) → hand (wrist gy−190s)
   ├─ tunic-fringe, neck
   └─ head (anchor [0,72s], neck gy−398s)
      └─ ears, hair-1..5, beard (main/member3 variant), eyes-L/R, brows-L/R, nose, mouth
```

Creation order = stacking order: back leg (R) → back arm (R) → torso → head + face → front arm (L). Scale 0.75 (far), 0.85–0.9 (normal stage), 1.15–1.4 (close-up). Skin/tunic/hair variants in `VAR`; do not add variants named after real brands/characters.

Expression/action values used (all deterministic from `time`):

| Motion | Expression / keyframe |
|---|---|
| Breathing | torso Scale `[value[0], value[1]*(1+Math.sin(time*2.4)*0.015)]` (different phase per character) |
| Blink | eye Scale `var c=(time+0.4)%3.3; c<0.12?[value[0],value[1]*0.1]:value` |
| Walk (gated) | thigh `value ± sin((time−t0)*11)*24`, shin `max(0, ±sin(…−1))*20`, opposite arm `*18`, ROOT y `−abs(sin)*6` — only while `t0<time<t1` |
| Jump | ROOT Position 3× (0.25 sec down-up by 55 px), thigh `−abs(sin(π·2t))*25`, shin `+35` |
| Curved throw | arm Rotation 0 → −20 (wind-up) → 110 (release, influence 30) → 0; object: 3 Position keyframes (hand → apex → receiver’s hand) + Rotation 540–720 |
| Wave | arm Rotation −150 ↔ −120 every 0.3 sec |
| Hug/anxiety | arm-R −35, forearm-R −60, arm-L −70, forearm-L −40; brows ±15; mouth Scale `[70,60]` |
| Surprise/happiness | mouth Scale `[130,260]` in 0.03 sec; eyes Position shift ±10 in head space |
| Sleep | ROOT Rotation −90 (cut, double hold), eyes Scale `[110,12]`, breathing 1.6 Hz amplitude 0.03 |
| Fire | flame tongue Scale `1+sin(time*13..21)*0.07..0.18`, Rotation `sin(time*8..10)*4..5`; firelight PNG opacity 30, Scale breathes 3% |
| Flies/stars/bushes | Position `sin/cos` amplitude 30–80 px; star Opacity `value*(0.85+sin(time*2.3)*0.15)`; bush Rotation `sin(time*1.7)*2` |

## Compromises in this build (tell the user up front)

- Layer order follows creation order; an object that must pass IN FRONT OF a character must be created after the character, or recreated.
- Illustration assets are raster PNGs; to change color/shape, edit the SVG script, render again, and replace the footage. Characters remain vectors and are fully editable in AE.
- No motion blur and no effects beyond Gradient Ramp; the user adds blur/glow in AE.
- Each character requires about 15 KB of operation text to be written in full (the bridge cannot read an op file); 20 characters ≈ 300 KB. This is the largest time cost, not bridge latency (average `ae_batch` 6.5 sec, contact sheet 12 sec, relay 7 sec).

## Bridge checklist

- [ ] CAM: anchor `[0,0]`, position `[0,0]` before adding children; camera only on CAM; master precomp layer remains still (except 96 px slide accent)
- [ ] All world layers parented to CAM; after parenting, verify asset position/scale through `ae_get_layer_info` (ground should be `[0,0]`, scale `[50,50]`)
- [ ] Creation order: sky → distant background → ground → props → characters → thrown objects → light/night overlays
- [ ] Body-part keyframes use parent space; double hold (Δ1 frame) for cuts inside a reused stage
- [ ] Visually inspect each stage contact sheet (via relay if r2 is blocked), then master contact sheet with one timestamp per stage
- [ ] Never call `apply_gradient` / `get_layer_info` / `export_*` inside `ae_batch`
- [ ] Final message: Ctrl+S, remove test comp, `aerender` command, list of compromises
