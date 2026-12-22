# Prompt video — gerbang 6

Berkas terpenting di skill ini. Keluarannya `epNN/prompt-video.md`.

## Batas durasi

**Satu blok prompt = satu kali generate = 4–45 detik.** Banyak AI video berhenti di 30 detik; scene
di atas 30 detik hanya untuk AI video yang menerimanya. Pembagian episode jadi scene dikerjakan di gerbang 4 — lihat
`konsep.md` bagian pemecahan scene. Di gerbang ini, tiap blok tinggal mengikuti pembagian itu.

## Bentuk berkas

Satu judul markdown + satu blok prompt, **per scene**. Judul dan catatan referensi ada di luar
blok karena itu untuk manusia; yang di dalam blok adalah satu-satunya yang di-copy user.

````markdown
## Scene 1 · Ruang rapat · 30 detik
Lampirkan: `rafa_sheet.png`, `bu_dian_sheet.png`, `ruang_rapat_plate.png`

```
VIDEO STYLE & FORMAT
...
```

## Scene 2 · Basement parkir · 25 detik
Lampirkan: `rafa_sheet.png`, `basement_plate.png`

```
VIDEO STYLE & FORMAT
...
```
````

**Jangan pernah menulis header seperti `=== PROMPT VIDEO · EP01 · SCENE 1 ===` di dalam blok.**
Model tidak memahaminya dan bisa membacanya sebagai bagian adegan — misalnya menampilkan teks itu
di layar.

## Pengambilan gambar yang hidup — delapan prinsip

Hasil yang terasa kaku hampir selalu punya penyebab yang sama di teks: kamera dikunci di tripod
sepanjang scene, tiap shot dimulai dari tokoh yang berdiri diam, shot-nya panjang dan sama rata,
dan tokoh tidak punya tujuan selain menunggu giliran bicara. Delapan prinsip ini membalik semuanya.
Contoh di berkas ini memakai adegan bengkel porselen: kolektor membalik vas, menemukan capnya, lalu
mendorong anak pemilik bengkel ke depan semua orang.

| # | Prinsip | Ditulis di | Bentuknya di prompt |
|---|---|---|---|
| 1 | **Tiap shot dibuka dalam gerakan** — orang sudah setengah melangkah, setengah menoleh, setengah meraih, atau kamera sudah bergerak. Tidak ada shot yang dimulai dari pose. | CAMERA, MOVEMENT NOTE, tiap baris SHOT | `Every shot opens in motion`; `Opening: Mr. Huang mid-stride from the door...` |
| 2 | **Gerak kamera mengikuti aksi**, bukan satu jenis untuk semua shot | CAMERA, tiap baris SHOT | travelling untuk orang berjalan, handheld untuk kontak fisik, slow push-in hanya saat kalimat mendarat, static hanya untuk insert |
| 3 | **Shot pendek dan tidak sama panjang** | SHOT BREAKDOWN | konfrontasi 1,2–4 detik per shot; insert 1–1,5 detik; close-up dialog sepanjang kalimatnya plus sedikit |
| 4 | **Tiap shot menyebut ukuran, titik potong frame, sisi, tinggi kamera, dan gerak** | tiap baris SHOT | `CLOSE, cut at the collarbones, three-quarter, slightly low, slow push-in` |
| 5 | **Orang lain di frame ditulis lembut beserta letaknya** — ruang terasa berlapis | tiap baris SHOT | `Mei soft beside it; Kai soft a step from her` |
| 6 | **Eyeline ke tepi frame, tidak pernah ke lensa** | CAMERA, baris SHOT | `his eyes on Master Fang off the left edge` |
| 7 | **Tiap tokoh punya tujuan dan kualitas** — aktingnya punya arah | MOVEMENT NOTE | `Kai is out to slip away unseen, with persistence.` |
| 8 | **Dialog punya jendela waktu sendiri** — shot cukup mencatat kapan suara mulai | LANGUAGE, LINES di SHOT BREAKDOWN | `his voice begins at 5.9s and ends at 9.4s`; `S4 (5.9-7.9s) MR. HUANG to MASTER FANG, ...: "..."` |

Prinsip 1 yang paling besar pengaruhnya. Model video mulai menggerakkan apa yang sudah bergerak di
frame pertama; tokoh yang dideskripsikan "standing" akan berdiri, menunggu, lalu baru bergerak —
dan di situlah rasa kakunya.

**Look kartun buah?** Isi VIDEO STYLE & FORMAT, CRITICAL, dan CHARACTERS mengikuti `gaya-buah.md`.
Sisanya sama.

## Sebelas blok, berurutan

Urutannya disengaja: semua aturan dulu, baru adegan. Model membaca bagian atas sebagai batasan
untuk seluruh klip.

Ada satu blok **opsional**, `CONTINUITY`, yang kalau dipakai ditulis di antara `LOCATION` dan
`AUDIO`. Kapan dipakai — lihat bagiannya di bawah.

### 1 · VIDEO STYLE & FORMAT

Menetapkan jenis tontonan, panjang, tempo, gaya akting, dan look. Wajib memuat penegasan bahwa ini
**satu cerita berkelanjutan yang diliput dari banyak sudut**, bukan trailer dan bukan montase —
tanpa itu, model memotong jadi potongan-potongan tak nyambung.

```
VIDEO STYLE & FORMAT
30-second scene in the style of a modern Indonesian short drama. ONE continuous
confrontation — a single unbroken moment in one room, NOT a trailer, NOT a montage —
covered like a real film: cut between MULTIPLE camera positions, angles changing every
few seconds while the moment flows continuously. Slow, heavy pacing with real silence
between lines. Naturalistic acting, underplayed, never theatrical. Look: cold filmic
colour grading, crushed blacks, fine film grain, shallow depth of field, accurate
Indonesian skin tones. NOT sinetron, NO dramatic zooms, NO rapid cutting, dialogue
never rushed.
```

Durasi **tetap disebut** di sini, karena timecode di `SHOT BREAKDOWN` tidak berarti tanpanya.

`Slow, heavy pacing` di contoh ini cocok untuk konfrontasi yang sunyi. Untuk konfrontasi yang
menekan, tulis tempo potongannya: `Tight, pressing cutting; every shot opens in motion.` Tempo yang
sama diulang sekali lagi di baris `Pace:` di MOVEMENT NOTE.
Rasio **tidak** disebut, termasuk kata `vertical` dan `horizontal`.

Baris `NOT ...` di akhir penting. Sebut yang khas dan harus dihindari — untuk konteks Indonesia,
`NOT sinetron` menahan model dari zoom mendadak dan akting berlebihan.

Sebut juga **genre yang bukan**, kalau premisnya bisa disalahbaca. Rumah kosong, orang mengintip
lewat celah pintu, perempuan tua yang muncul diam-diam — model akan membacanya sebagai horor
kecuali dilarang: `This is a quiet family drama, NOT horror and NOT a thriller.`

### 2 · LANGUAGE

Blok yang paling sering dilupakan dan paling menentukan apakah dialognya keluar benar.

```
LANGUAGE
All spoken dialogue in INDONESIAN (Bahasa Indonesia), neutral spoken form — not formal
news-reader Indonesian. Speak the lines exactly as written in the breakdown below: do not
translate them, do not paraphrase them, do not invent extra lines. Only the words inside
double quotation marks are ever spoken aloud; every voice direction and every other word
of this text stays silent. Mr. Huang speaks aloud 4 times between 5.9s and 18.0s and never
again; he is silent before 5.9s and from 18.0s to the end. Mei, Kai, Master Fang and the
three craftsmen never speak in this clip. Numbers are spoken as Indonesian words. No
English words. No subtitles, no captions, no on-screen text of any kind burned into the
frame. Character names are never spoken aloud unless they appear inside the quotation
marks.
```

Delapan hal yang wajib ada:
1. Bahasa apa, ditulis kapital.
2. Register — lisan atau baku, daerah mana.
3. **Ucapkan persis seperti tertulis** — jangan terjemahkan, jangan parafrase, jangan tambah baris.
4. **Hanya kata di dalam tanda kutip yang diucapkan** — arahan suara dan teks lain tetap diam.
   Tanpa kalimat ini, model kadang mengucapkan arahan seperti "calm low voice".
5. **Hitungan bicara per tokoh**: berapa kali, di jendela detik berapa, dan bahwa di luar jendela
   itu dia diam. Lalu satu kalimat untuk semua tokoh yang **tidak pernah** bicara di klip ini.
6. Angka diucapkan sebagai kata.
7. Tidak ada subtitle, caption, atau teks di layar.
8. Nama tokoh tidak diucapkan kecuali memang ada di dalam tanda kutip.

Nomor 7 adalah satu-satunya tempat kata "subtitle" boleh muncul di seluruh skill ini, dan justru
sebagai larangan.

**Scene tanpa dialog** tetap memakai blok ini, dengan bentuk lain:

```
LANGUAGE
This scene has NO spoken dialogue — no voices, no narration, no inner monologue, no
whispering. No subtitles, no captions, no on-screen text of any kind burned into the
frame.
```

Tanpa blok ini, sebagian model menambahkan narasi atau gumaman sendiri.

Kalau ada suara yang bukan tokoh — notifikasi aplikasi, pengumuman, radio — sebut di sini siapa
saja yang bersuara, dan tulis barisnya di `SHOT BREAKDOWN` seperti dialog biasa:
`PHONE VOICE (off-screen, flat, synthetic): "Pesanan baru. Alamat yang sama."`

### 3 · OPTICS

Lensa dasar untuk scene, lalu aturan lensa per ukuran shot — supaya baris SHOT tidak perlu
mengulang milimeter. Lensa ditulis di baris SHOT hanya kalau satu shot menyimpang dari aturan itu.
Komposisi dan karakter lensa juga ditulis di sini, sekali.

```
OPTICS
Base 35mm spherical at T2.0 — natural perspective, SHALLOW depth of field so whoever is
not the subject of the shot falls soft. The lens follows the shot size: wide and medium on
35mm, close on 50mm, extreme close inserts on 85mm. Framed on the rule of thirds, with a
light anamorphic character — softly oval out-of-focus highlights in the background — and
a fine 35mm film grain. No wide-angle distortion, no fisheye, no zoom moves.
```

`light anamorphic character` dan `rule of thirds` adalah pilihan look, bukan kewajiban — pakai kalau
cocok dengan look di `brief.md`.

Panduan lensa:

| Lensa | FOV | Rasa |
|---|---|---|
| 24mm | ~74° | ruang terasa luas, tokoh kecil di dalamnya, perspektif melebar |
| 35mm | ~54° | perspektif natural, lensa serba guna untuk adegan dialog |
| 50mm | ~40° | netral, dekat dengan penglihatan mata |
| 85mm | ~24° | wajah terisolasi, latar lembut |
| 135mm | ~15° | kompresi kuat, jarak emosional |
| 200mm | ~12° | kompresi berat, latar hampir rata, terasa mengintip |

Sebutkan juga bukaan (T2.0, T2.8) kalau kedalaman ruang penting.

### 4 · CAMERA

Aturan gerak: shot dibuka dalam gerakan, perpindahan posisi, gerak kamera per jenis aksi, dan
eyeline.

```
CAMERA
Every shot opens in motion — someone already mid-step, mid-turn or mid-reach, or the camera
already travelling; no shot starts from a posed stand. Every cut moves to a DIFFERENT
physical position — travelling back ahead of Mr. Huang, three-quarter and slightly low at
the crate, low under the vase, beside the shards, over Kai's shoulder, front on Master
Fang. Never two consecutive shots from the same position. Movement follows the action:
travelling with whoever walks, handheld only for physical contact, a slow push-in only
where a line lands, static only for inserts. Eyelines go to someone off the frame edge,
never into the lens. No orbit, no crane, no slow-motion.
```

Empat hal yang wajib ada:
1. **`Every shot opens in motion`** — dan sebutkan bentuknya: orang yang sudah bergerak, atau
   kamera yang sudah bergerak.
2. Daftar posisi fisik yang dipakai, dan kalimat **`Never two consecutive shots from the same
   position`**.
3. **Peta gerak kamera per jenis aksi** — bukan satu jenis gerak untuk semua shot:

   | Aksi di shot | Gerak kamera |
   |---|---|
   | tokoh berjalan atau menyeberang ruang | `travelling back ahead of him`, `travelling alongside`, `following behind` |
   | kontak fisik — mendorong, mencengkeram, merebut | `handheld` |
   | kalimat yang mendarat, keputusan, sadar sesuatu | `slow push-in` |
   | benda, tangan, detail — insert | `static` |
   | tokoh mengangkat atau menurunkan benda | `tilt up with`, `tilt down with` |
   | dua tokoh berhadapan | `over <nama>'s shoulder`, berganti sisi di shot berikutnya |

4. **Eyeline**: tokoh menatap seseorang di luar tepi frame, tidak pernah ke lensa.

Yang membuat kaku dan sudah dibuang dari bentuk lama: `Movement is limited to very slow pushes on a
dolly; no handheld` dan `Locked-off tripod shots` untuk seluruh scene. Scene yang memang sunyi tetap
boleh tenang — tulis `slow` di gerakannya — tapi tiap shot tetap dibuka dalam gerakan: tangan yang
sedang bergerak, debu yang sedang melayang, kamera yang sedang mendekat.

### 5 · LIGHTING

Bukan kata sifat. Sebutkan sumbernya, arahnya, suhu warnanya, kontrasnya.

```
LIGHTING
Single hard key: midday sun through the full-height glass wall camera-left, undiffused —
a hot white edge down the left side of every face. The ceiling fluorescent panels are OFF
because the air-conditioner is being serviced, so the right side of each face falls into
true negative fill, deep and uncorrected. Cool daylight field at 5600K; the only warm
note is one amber desk lamp at the far end of the table. Low-key, high contrast, never
flat front light. The grey marble floor bounces a thin cold sheen up onto chins.
```

Lima hal yang wajib ada:
1. **Sumber** — matahari lewat jendela, fluorescent plafon, lampu meja, layar HP, lampu jalan.
2. **Arah** — camera-left, dari atas, dari belakang, dari bawah.
3. **Suhu warna** — 3200K hangat, 5600K siang, cyan-teal dingin.
4. **Kontras dan negative fill** — low-key atau high-key, sisi gelap dibiarkan atau diisi.
5. **Satu aksen warna tunggal** — satu lampu hangat di lautan dingin, atau sebaliknya. Ini yang
   bikin frame terasa dirancang.

`dramatic lighting` tanpa menyebut sumber tidak memberi informasi apa pun ke model. Jangan dipakai.

Pembuka yang efektif: **`People and set are lit only by this place's named sources:`** lalu daftar
sumbernya — jendela kisi kayu di dinding kanan, matahari pagi yang miring ke lantai batu, dua lampu
email hangat di atas meja kerja kiri. Kata *only* menahan model dari menambah lampu studio yang
tidak ada di ruangan.

### 6 · CRITICAL

Aturan konsistensi. Selalu ada, kalimatnya hampir selalu sama.

```
CRITICAL
TWO speaking characters plus twelve silent background staff. Every character keeps the
exact face, hairstyle and clothing from their reference images in every shot. No face
swapping, no morphing, no duplicated faces, no extra people appearing or vanishing
between cuts. Accurate Indonesian lip-sync — only the speaking character's mouth moves;
everyone else keeps their mouth closed while their body keeps moving with intention.
```

Jangan tulis `everyone else stays still` — kalimat itu membekukan semua orang yang tidak bicara, dan
hasilnya kaku. Yang dikunci cukup mulutnya.

Sebut jumlah tokoh bicara dan jumlah figuran secara eksplisit. Model cenderung menambah orang
antar potongan kalau jumlahnya tidak dikunci. Kalau hanya satu tokoh, tulis `ONE character only.
Nobody else appears at any point` — lorong dan jalan yang mestinya sepi sering diisi orang lewat.

Benda berlayar — HP, laptop, TV — tulis `screen always angled away from camera, no readable
screen`. Layar yang menghadap kamera akan diisi tulisan acak.

### 7 · CHARACTERS

Bentuk pendek dari `cast.md`, satu baris per tokoh, dengan token gambar.

```
CHARACTERS (from reference images)
RAFA [gambar_rafa] — 28, dark navy technician uniform, sleeves rolled to the forearm,
name patch on the right chest, up a step-ladder holding a wrench.
BU DIAN [gambar_bu_dian] — 45, cream blazer over a white blouse, hair in a tight bun,
thin metal-framed glasses, standing with her arms folded.
BACKGROUND — twelve office staff in muted office wear, seated, silent, none featured.
```

Deskripsi fisik lengkap tidak diulang di sini. Gambar referensi yang mengunci wajah.

### 8 · LOCATION

```
LOCATION (from references)
The meeting room [gambar_ruang_rapat] — High-floor Jakarta office meeting room. One
full-height glass wall onto layered towers. Long wood table, twelve black mesh chairs.
Grey marble floor. One ceiling cassette air-conditioner with its access panel hanging open.
```

Blok set dari `set.md` disalin **apa adanya** setelah tanda pisah — jangan diringkas.

**Properti** ditulis di blok ini juga, setelah lokasinya. Properti berpelat memakai token,
properti teks saja tidak:

```
Adit's scooter [gambar_motor] — Dusty black automatic scooter with a small black top box
behind the seat, a scuffed right side panel, no logos or lettering anywhere, licence
plate blank.
The package — small brown cardboard box, roughly shoebox size, wrapped in clear packing
tape, no labels, no printed text, no logos
```

Lokasi yang hanya terlihat sekilas — misalnya ruangan yang diintip lewat celah pintu di shot
terakhir — tetap ditulis dan dilampirkan, dengan keterangan kapan ia terlihat:
`The living room, SHOT 7 only [gambar_ruang_tengah] — ...`

#### Peta referensi — kalau ada lebih dari satu lokasi dalam satu generate

Dua plate lokasi dalam satu prompt — ruangan yang diintip lewat celah, atau tempat yang sama dari
dua sisi pintu — membuat model tidak tahu plate mana berlaku di shot mana. Akibatnya tokoh "bocor"
ke sisi lain: kurir yang mestinya di teras tiba-tiba berdiri di dalam rumah.

Buka blok LOCATION dengan peta: plate mana, sisi mana, shot berapa. Setelah itu baru blok set
seperti biasa.

```
LOCATION (from references)
Two of the reference images show the SAME house from the two opposite sides of the SAME
frosted sliding door:
- [gambar_teras] is the OUTSIDE — the terrace, the fence, the lane. SHOTS 1 to 6 all
  happen here, outside the house.
- [gambar_ruang_tengah] is the INSIDE — the living room. It is used ONLY in SHOT 7, and
  only as seen from floor level through the gap under the door. No other shot shows the
  inside of the house.
Whenever the sliding door appears in SHOTS 1 to 6, it is seen from OUTSIDE.
The terrace [gambar_teras] — ...
```

Pasangannya ada dua: **tag lokasi** di tiap baris SHOT (lihat `SHOT BREAKDOWN`) dan **posisi
tokoh** di `CONTINUITY`. Ketiganya dipakai bersama — satu saja tidak cukup.

### CONTINUITY — opsional

Dipakai kalau scene punya:
- **lebih dari satu referensi lokasi** — wajib, untuk mengunci posisi tokoh;
- **benda yang harus bertahan antar potongan** — kendaraan yang diparkir, paket yang ditaruh,
  gerbang yang dibiarkan terbuka.

Scene dialog di satu ruangan tanpa properti yang berpindah tidak membutuhkannya.

```
CONTINUITY
People and objects persist between cuts exactly where they were left. Nothing appears or
disappears between cuts unless Adit moves it on screen.
- ADIT: outside the house for the WHOLE scene — in the lane or on the terrace. He never
  opens the sliding door and never steps inside.
- THE SCOOTER: from SHOT 2 to the end of the scene it stays parked IN THE LANE, directly
  in front of the gate, on the far side of the fence from the house. It is visible in
  every shot that looks toward the lane (SHOT 2 and SHOT 4); in the other shots it is
  behind the camera or outside the frame — never gone.
- THE PACKAGE: Adit carries it from SHOT 2 to SHOT 4. From SHOT 4 to the end of the scene
  it sits on the terrace floor, one step to the left of the sliding door.
```

Satu butir per tokoh atau benda: **di mana persisnya, sejak shot berapa, di shot mana ia
terlihat**, dan bahwa di shot lain ia hanya di luar frame. Kalimat terakhir itu yang mencegah
benda hilang setelah potongan.

Tulis sekali, dengan kalimat sederhana, lalu berhenti. **Jangan menumpuk penegasan.** Benda yang
terus-menerus disebut justru menjadi pegangan model untuk berbuat sesuatu — pintu yang ditegaskan
*stays closed* di tiga tempat malah dibuka. Maksimal tiga benda; lebih dari itu, kurangi benda di
naskah.

### 9 · AUDIO

Ambience, skor, dan catatan dialog. Hening juga ditulis — hening yang disengaja berbeda dari
audio yang lupa diisi.

```
AUDIO
Room tone of a sealed high-floor office with the air-conditioning OFF — no hum, noticeably
dead. Faint traffic far below the glass. A wrench set down on aluminium. Chair fabric
shifting. NO musical score at all until the final two seconds, then one low sustained
cello note. Dialogue in natural Indonesian at an unhurried pace, with real silence between
lines.
```

### 10 · MOVEMENT NOTE

**Selalu ada.** Blok ini yang mengatur blocking — siapa di mana, apa yang sudah bergerak di detik
nol, dan apa yang dikejar tiap tokoh. Lima bagian, berurutan:

1. **`In frame only:`** — semua orang yang boleh ada di frame, lalu peta ruangnya: benda dan tokoh
   ditaruh dengan `screen left` / `screen right` dan `near` / `middle` / `far`, dilihat dari posisi
   kamera pertama. Peta ini yang menjaga tokoh tidak berpindah sisi antar potongan.
2. **`Opening:`** — keadaan tiap orang di detik nol. **Minimal satu orang sudah bergerak**
   (`mid-stride`, `mid-turn`, `already reaching`). Model menggerakkan apa yang sudah bergerak di
   frame pertama.
3. **Tujuan tiap tokoh** — satu kalimat per tokoh yang punya peran:
   **`<NAMA> is out to <tujuan di adegan ini>, with <kualitas>.`** Kualitas satu kata atau frasa
   pendek: `willpower`, `resilience`, `persistence`, `grit`, `restraint`, `pride`, `patience`,
   `cunning`, `quiet warmth`. Tujuan memberi arah pada tiap gerak kecil; tanpa itu tokoh berdiri
   menunggu giliran bicara.
4. **Ritme dan figuran** — dua tokoh utama di ritme berlawanan; lebih dari dua orang **wajib**
   memecah figuran dan melarang gerakan serempak.
5. **`Pace:`** — tempo potongan dalam satu kalimat, selalu ditutup dengan
   `every shot opens in motion, a beat only where a line lands`.

Contoh untuk adegan ramai:

```
MOVEMENT NOTE
In frame only: Mei, Kai, Master Fang, Mr. Huang and three craftsmen in clay-stained
aprons. The scattered shards on the open stone floor in the middle; the work tables screen
left, the shelves of white vases screen right, the back wall far with the open crate
against it, the double front door near, screen right. Mei far, beside the open crate; Kai
a step from her; Master Fang middle left, beside the shards; Mr. Huang near right, by the
front door; the three craftsmen middle right, by the shelves.
Opening: Mr. Huang mid-stride from the door toward the open crate; Mei standing beside the
crate; Kai a step from it, his weight already shifting toward the back door; Master Fang
beside the shards, arms folded; the craftsmen by the shelves.
Mr. Huang is out to name the thief before everyone; once sure, he acts, with willpower.
Mei is out to keep the real vase safe, with resilience.
Kai is out to slip away unseen, with persistence.
Master Fang is out to keep his son, with grit.
The three craftsmen NEVER react as a block — one stares at the shards, one at Kai, one
keeps turning a lump of clay in his hands; never a synchronised turn.
Pace: tight and pressing; every shot opens in motion, a beat only where a line lands.
```

Untuk satu tokoh, bagian 4 diganti nada tubuhnya dari `cast.md` — cara berdiri, cara bergerak,
apa yang tidak pernah dia lakukan:

```
MOVEMENT NOTE
In frame only: Adit. The closed sliding door far, the gate and the lane near, the scooter
in the lane screen right.
Opening: Adit already walking through the half-open gate, the package under his arm.
Adit is out to hand the package to a person, not to a door, with patience.
His body is economical: weight on one leg when he waits, every movement small and finished.
He never sits — when he goes down, he crouches.
Pace: slow and patient; every shot opens in motion, a beat only where a line lands.
```

Tanpa blok ini di scene ramai, AI video menggerakkan figuran serempak seperti paduan suara, dan
itu penanda paling cepat bahwa hasilnya dibuat AI.

### 11 · SHOT BREAKDOWN

Judul bagiannya persis `SHOT BREAKDOWN`. Bukan `SCREENPLAY`, bukan `ACTION`, bukan `SCENE`.

Tiga bagian, berurutan: baris `SCENE`, daftar shot, lalu `LINES` — semua baris dialog dengan
jendela waktunya. Dialog **tidak** lagi diselipkan di antara shot.

```
SHOT BREAKDOWN

SCENE [00:00-00:22] BENGKEL PORSELEN — one continuous confrontation, cut between positions:

SHOT 1 (0.0-2.5s) · MEDIUM, travelling back ahead of him, eye level · Mr. Huang strides
across the stone floor to the open crate; Mei soft beside it; Kai soft a step from her.
SHOT 2 (2.5-4.5s) · MEDIUM, three-quarter, slightly low · Mr. Huang lifts the vase out of
the straw with both hands and turns it upside down; Mei soft at the left.
SHOT 3 (4.5-5.7s) · EXTREME CLOSE insert, low, looking up at the vase's underside, static ·
the vase's white unglazed foot, a small red square seal mark painted at its centre, his
gloved thumb beside it.
SHOT 4 (5.7-9.4s) · CLOSE, cut at the collarbones, three-quarter, slightly low, slow
push-in · Mr. Huang turns the vase upright again in both hands, his eyes on Master Fang off
the left edge; his voice begins at 5.9s and ends at 9.4s; the back wall soft behind him.
SHOT 5 (9.4-11.4s) · MEDIUM, three-quarter, eye level · Mr. Huang places the vase in Mei's
hands; she holds it against her chest; Kai soft behind them.
SHOT 6 (11.4-13.4s) · MEDIUM, from beside the shards, eye level, handheld · Mr. Huang's
right hand grips Kai's left shoulder and shoves him two steps forward to the edge of the
shards, facing the craftsmen; the craftsmen soft at the right.
SHOT 7 (13.4-15.9s) · CLOSE, cut at the collarbones, three-quarter, slightly low · Mr.
Huang turns his head to Master Fang off the left edge; his voice begins at 13.5s; the
shelves soft behind him.
SHOT 8 (15.9-18.1s) · MEDIUM, over Kai's shoulder, slightly low · Mr. Huang points from Kai
to Mei, Kai's shoulder soft in the near right, Mei soft far left with the vase; his voice
begins at 16.0s and ends at 18.0s.
SHOT 9 (18.1-22.0s) · CLOSE, cut at the collarbones, from the front, eye level, slow
push-in · Master Fang's eyes move from Kai at the shards to Mei holding the vase, his folded
arms tightening; the kiln door soft behind him.

LINES
S4 (5.9-7.9s) MR. HUANG to MASTER FANG, man, 50, calm low voice, neutral accent, cool and
sure: "Cap saya ada di dasarnya."
S4 (8.1-9.4s) MR. HUANG to MASTER FANG, final: "Ini vas saya."
S7 (13.5-15.8s) MR. HUANG to MASTER FANG, hard and cold: "Guru Fang. Anak Anda, atau magang ini?"
S8 (16.0-18.0s) MR. HUANG to MASTER FANG, low and pressing: "Siapa yang keluar hari ini?"
No speech in S1, S2, S3, S5, S6, S9.

The clip ends on Master Fang's arms tightening — no freeze frame, no fade to black.
```

Anatomi satu baris shot — empat bagian dipisah titik tengah ` · `:

```
SHOT <n> (<mulai>-<selesai>s) · <UKURAN>, <titik potong / sisi / posisi>, <tinggi kamera>, <gerak> · <aksi yang sudah bergerak>; <orang lain soft dan letaknya>; <kapan suara mulai dan selesai>.
```

| Bagian | Pilihan kata |
|---|---|
| Ukuran | `EXTREME CLOSE insert` (benda, tangan), `CLOSE, cut at the chin`, `CLOSE, cut at the collarbones`, `MEDIUM CLOSE, cut at the chest`, `MEDIUM` (pinggang), `MEDIUM WIDE` (lutut), `WIDE` |
| Sisi & posisi | `from the front`, `three-quarter`, `in profile`, `from behind`, `over <nama>'s shoulder`, `from beside <benda>`, `low under <benda>` |
| Tinggi kamera | `eye level`, `slightly low`, `low`, `high`, `looking up at`, `looking down at` |
| Gerak | `static` (insert saja), `slow push-in`, `travelling back ahead of him`, `travelling alongside`, `following behind`, `handheld`, `tilt up with`, `pan with` |
| Aksi | kata kerja yang **sedang** terjadi — `strides`, `lifts`, `turns`, `shoves` — bukan `stands`, `is standing`, `waits` sebagai awal shot |
| Orang lain | `<nama> soft beside it`, `<nama> soft far left`, `<nama>'s shoulder soft in the near right` |
| Eyeline | `his eyes on <nama> off the left edge` |
| Suara | `his voice begins at 5.9s and ends at 9.4s` — angkanya sama dengan baris di `LINES` |

Baris di `LINES`:

```
S<n> (<mulai>-<selesai>s) <PEMBICARA> to <LAWAN BICARA>, <arahan suara>: "<kalimat>"
```

- `S<n>` adalah nomor shot tempat kalimat itu diucapkan; jendelanya **harus di dalam** jendela shot
  itu, dan baris-baris tidak boleh tumpang tindih.
- **Baris pertama tiap pembicara** membawa kartu suaranya: jenis kelamin, usia, warna suara, aksen —
  `man, 50, calm low voice, neutral accent`. Baris berikutnya cukup arahan nadanya: `final`,
  `hard and cold`, `low and pressing`.
- Suara di luar layar ditulis sama: `S1 (0.5-2.8s) BU DIAN (off-screen) to RAFA, ...: "..."`.
- Setelah baris terakhir: `No speech in S...` — daftar semua shot tanpa dialog.
- Scene tanpa dialog: `LINES` berisi satu baris `No speech in any shot.`

Durasi shot:

| Jenis shot | Durasi wajar |
|---|---|
| insert benda atau tangan | 1–1,5 detik |
| aksi atau reaksi tanpa dialog, adegan tegang | 1,5–3 detik |
| shot berdialog | panjang kalimatnya + 0,3–0,8 detik |
| shot penutup, atau scene yang sengaja sunyi | 3–5 detik |

Shot yang semuanya sama panjang — 5, 5, 5, 5 — terasa seperti slideshow walaupun posisinya berganti.

Kalau satu generate memuat lebih dari satu referensi lokasi, tiap baris shot diberi **tag
lokasi** tepat setelah timecode — sisi mana, tempat mana, dilihat dari mana — menggantikan titik
tengah pertama:

```
SHOT 6 (23.0-26.0s) — OUTSIDE, terrace, seen from the lane — MEDIUM, from out in the lane
through the fence bars, eye level, slow push-in · ...
SHOT 7 (26.0-30.0s) — INSIDE, living-room floor, seen through the gap — WIDE, the lens at
floor level at the gap, static · ...
```

Tag ditulis di **setiap** shot, termasuk yang lokasinya terasa jelas. Pengecek menolak prompt
berlokasi ganda yang satu shot-nya tanpa tag.

Aturan:
- Baris scene ditulis `SCENE [00:00-00:NN] LOKASI` — **tanpa nomor**. Tiap prompt adalah satu
  generate yang berdiri sendiri, jadi timecode-nya selalu mulai dari 00:00, termasuk untuk scene
  kedua dan ketiga sebuah episode. Nomor scene hanya ada di judul markdown di luar blok.
- `NN` sama dengan durasi di baris pertama `VIDEO STYLE & FORMAT`, dan selalu 4–45.
- Timecode shot ditulis dengan satu desimal: `(0.0-2.5s)`. Harus bersambung tanpa celah dan tanpa
  tumpang tindih, dan shot terakhir berakhir tepat di `NN`.
- **Tiap baris shot dimulai dari aksi yang sedang terjadi.** Shot pertama mengikuti `Opening:` di
  MOVEMENT NOTE.
- **Dialog hanya di `LINES`**, nama pembicara kapital, kalimatnya dalam tanda kutip, dalam bahasa
  yang dipilih user. Baris shot cukup mencatat `his voice begins at ...s and ends at ...s`.
- Jendela dialog di `LINES` sama dengan angka di baris shot dan hitungan bicara di `LANGUAGE`.
  Tiga tempat, satu angka.
- Baris penutup selalu menjelaskan bagaimana klip berhenti, dan selalu **pada gerakan**:
  `no freeze frame, no fade to black`.
- **Shot lewat celah, kaca, jendela, atau dari mata tokoh: tulis hanya apa yang terlihat.**
  Jangan sebut nama tokoh, napasnya, matanya, atau kata tentang orang — termasuk daftar larangan
  seperti `no face, no head, nobody`. Kata-kata itu justru menanam wajah di frame. Larangan
  orang cukup sekali di CRITICAL. Kata `POV` juga tidak perlu; tulis letak lensanya.
- **Bekas atau ketiadaan benda ditulis sebagai permukaan**, bukan sebagai benda:
  `flat, level with the floor, nothing on it, not an object`. Jangan menegaskan kontrasnya
  dengan `darker` atau `deeper colour` — penegasan itu dirender jadi lempengan atau keset.
- **Sudut balik** (kamera menghadap ke arah datangnya tokoh) ditulis dengan letak kamera dan apa
  yang ada di belakang tokoh, sekali saja. Sudut yang tidak ada di plate tetap berisiko; lihat
  daftar shot berisiko di `konsep.md`.

## Yang dilarang masuk ke dalam blok prompt

| Dilarang | Alasan |
|---|---|
| Rasio — `9:16`, `vertical`, `horizontal` | diatur di pengaturan AI video sebelum generate |
| Resolusi, fps, seed, nama model | sama, itu pengaturan tool |
| Header manusia — `=== PROMPT VIDEO ... ===` | model tidak paham, bisa muncul sebagai teks di layar |
| Nama berkas — `rafa_sheet.png` | nama berkas ditulis di judul markdown di luar blok |
| Nomor episode, judul seri | tidak ada gunanya untuk model |
| `subtitle`, `caption` | kecuali di daftar larangan blok LANGUAGE |
| `8k`, `ultra realistic`, `masterpiece`, `award winning` | tidak membawa informasi, mengacaukan gaya |

## Saat menyerahkan ke user

Satu baris di atas daftar scene:

> Generate per scene. Lampirkan berkas yang disebut di tiap judul sebagai referensi gambar,
> lalu atur rasio dan durasi di pengaturan AI video sebelum generate.
