<!-- Pengisian (hapus komentar ini setelah diisi): durasi tiap scene 4–45 detik; baris SCENE
tanpa nomor dan timecode mulai 00:00; timecode shot satu desimal (0.0-2.5s). Tiap shot dibuka
dalam gerakan. MOVEMENT NOTE selalu ada: In frame only, Opening, tujuan tiap tokoh ("is out to
..., with ..."), ritme/figuran, Pace. Dialog hanya di LINES, dengan jendela waktu di dalam
jendela shot-nya; scene tanpa dialog memakai LANGUAGE bentuk "This scene has NO spoken dialogue"
dan LINES berisi "No speech in any shot." Properti ditulis di LOCATION. CONTINUITY opsional —
hapus kalau tidak ada benda yang harus bertahan antar potongan. Lebih dari satu plate lokasi
dalam satu generate: peta referensi di awal LOCATION, tag lokasi di tiap SHOT, dan CONTINUITY
wajib. -->


# Prompt video — Ep <NN> · <judul episode>

Generate per scene. Lampirkan berkas yang disebut di tiap judul sebagai referensi gambar, lalu
atur rasio dan durasi di pengaturan AI video sebelum generate.

---

## Scene 1 · <lokasi> · <n> detik
Lampirkan: `<nama>_sheet.png`, `<nama>_plate.png`

```
VIDEO STYLE & FORMAT
<n>-second scene in the style of <jenis tontonan>. ONE continuous <apa> — <deskripsi>,
NOT a trailer, NOT a montage — covered like a real film: cut between MULTIPLE camera
positions, angles changing every few seconds while the story flows continuously.
<tempo potongan>. <gaya akting>. Look: <grading, grain, depth of field, skin tone, cahaya>.
NOT <yang dihindari>, NO <yang dihindari>, dialogue never rushed.

LANGUAGE
All spoken dialogue in <BAHASA> only, <register>. Speak the lines exactly as written in
the breakdown below: do not translate them, do not paraphrase them, do not invent extra
lines. Only the words inside double quotation marks are ever spoken aloud; every voice
direction and every other word of this text stays silent. <NAMA> speaks aloud <n> times
between <a>s and <b>s and never again; silent before <a>s and from <b>s to the end. <NAMA
yang tidak bicara> never speak in this clip. Numbers are spoken as <bahasa> words. No
subtitles, no captions, no on-screen text of any kind burned into the frame. Character
names are never spoken aloud unless they appear inside the quotation marks.

OPTICS
Base <n>mm spherical at T<n> — <perspektif>, SHALLOW depth of field so whoever is not the
subject of the shot falls soft. The lens follows the shot size: wide and medium on <n>mm,
close on <n>mm, extreme close inserts on <n>mm. <komposisi dan karakter lensa, opsional>.
No wide-angle distortion, no fisheye, no zoom moves.

CAMERA
Every shot opens in motion — someone already mid-step, mid-turn or mid-reach, or the camera
already travelling; no shot starts from a posed stand. Every cut moves to a DIFFERENT
physical position — <daftar posisi>. Never two consecutive shots from the same position.
Movement follows the action: <gerak untuk orang berjalan>, <gerak untuk kontak fisik>, a
slow push-in only where a line lands, static only for inserts. Eyelines go to someone off
the frame edge, never into the lens. No <yang dilarang>. No slow-motion.

LIGHTING
People and set are lit only by this place's named sources: <sumber utama>, <arah>,
<kualitas>. <sisi gelap dan negative fill>. <suhu warna>; the only <hangat/dingin> note is
<satu aksen tunggal>. <low-key atau high-key>, never flat front light. <pantulan>.

CRITICAL
<jumlah> speaking characters plus <jumlah> background. Every character keeps the exact
face, hairstyle and clothing from their reference images in every shot. No face swapping,
no morphing, no duplicated faces, no extra people appearing or vanishing between cuts.
Accurate <bahasa> lip-sync — only the speaking character's mouth moves; everyone else keeps
their mouth closed while their body keeps moving with intention.

CHARACTERS (from reference images)
<NAMA> [gambar_<nama>] — <bentuk pendek dari cast.md>
BACKGROUND — <deskripsi figuran, jumlahnya, none featured>.

LOCATION (from references)
<peta referensi — hanya kalau lebih dari satu plate lokasi: plate mana, sisi mana, SHOT berapa>
<nama lokasi> [gambar_<nama>] — <blok set dari set.md>
<properti berpelat> [gambar_<nama>] — <blok properti dari set.md>
<properti teks saja> — <blok properti dari set.md>

CONTINUITY
People and objects persist between cuts exactly where they were left. Nothing appears or
disappears between cuts unless <tokoh> moves it on screen.
- <NAMA TOKOH>: <di mana dia sepanjang scene, dan ke mana dia tidak pernah pergi>.
- <BENDA>: <tempat persisnya, sejak SHOT berapa>. It is visible in <SHOT yang
  memperlihatkannya>; in the other shots it is outside the frame — never gone.

AUDIO
<ambience>. <suara spesifik>. <skor: ada, tidak ada, atau masuk di detik berapa>.
Dialogue in natural <bahasa> at <tempo>, with real silence between lines.

MOVEMENT NOTE
In frame only: <semua orang yang boleh ada di frame>. <peta ruang: benda dan tokoh dengan
screen left / screen right dan near / middle / far>.
Opening: <keadaan tiap orang di detik nol — minimal satu sudah bergerak>.
<NAMA> is out to <tujuan di adegan ini>, with <kualitas>.
<NAMA> is out to <tujuan>, with <kualitas>.
<ritme berlawanan dua tokoh utama>. The <jumlah> background NEVER react as a block —
<tiga reaksi berbeda>; never a synchronised turn.
Pace: <tempo>; every shot opens in motion, a beat only where a line lands.

SHOT BREAKDOWN

SCENE [00:00-00:<nn>] <LOKASI> — one continuous <apa>, cut between positions:

SHOT 1 (0.0-<n>s) · <UKURAN>, <titik potong / sisi / posisi>, <tinggi kamera>, <gerak> ·
<aksi yang sudah bergerak>; <orang lain soft dan letaknya>.
SHOT 2 (<n>-<n>s) · <UKURAN>, <posisi berbeda>, <tinggi kamera>, <gerak> · <aksi>, <his/her>
eyes on <NAMA> off the <left/right> edge; <his/her> voice begins at <n>s and ends at <n>s;
<latar soft>.
<lokasi ganda: SHOT 1 (0.0-<n>s) — <SISI>, <tempat>, <dilihat dari mana> — <UKURAN>, ... · ...>

LINES
S2 (<n>-<n>s) <PEMBICARA> to <LAWAN>, <jenis kelamin>, <usia>, <warna suara>, <aksen>,
<arahan>: "<dialog>"
No speech in S1, S<n>.

The clip ends <pada gerakan apa> — no freeze frame, no fade to black.
```

---

## Scene 2 · <lokasi> · <n> detik
Lampirkan: `...`

```
...
```
