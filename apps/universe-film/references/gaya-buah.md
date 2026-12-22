# Gaya kartun buah 3D

Dibaca **hanya kalau look di `brief.md` adalah kartun buah** — user minta "drama buah", "karakter
buah", "style buah", "fruit drama", atau sejenisnya. Semua gerbang tetap sama. Berkas ini
menggantikan bagian rupa saja:

| Berkas | Yang digantikan oleh berkas ini |
|---|---|
| `cast.md` | enam hal wajib di bentuk panjang (kebangsaan, warna kulit, rambut, rahang) |
| `prompt-aset.md` | template sheet karakter, baris pembuka set plate dan plate properti |
| `prompt-video.md` | isi blok VIDEO STYLE & FORMAT, CRITICAL, dan CHARACTERS |

Yang lain — sebelas blok, LINES, peta referensi, CONTINUITY, larangan rasio — dipakai apa adanya.

Hasil jadinya ada di `assets/contoh/gaya-buah/`. **Lihat `pisang_sheet.png` dan `cuplikan_video.jpg`
sebelum menulis prompt**, supaya tahu rupa yang dituju. Prompt asli yang menghasilkannya ada di
`prompt-aset.md` di folder yang sama.

## Rupa yang dikunci — tujuh aturan

1. **Kepalanya buah utuh, bukan orang berkepala buah.** Satu buah asli, utuh, tidak dikupas, tidak
   dibelah. Kulitnya jalan terus di depan, samping, dan belakang. **Tidak ada area wajah.**
2. **Fitur menempel langsung di kulit buah:** dua mata kartun besar putih beriris cokelat tua,
   kelopak mata dari kulit buah yang sama, alis tebal cokelat tua atau hitam, hidung benjolan kecil
   sewarna kulit buah, mulut garis sederhana. Tidak ada telinga, rambut, rahang, atau dagu.
3. **Tanpa leher.** Buahnya duduk langsung di kerah baju.
4. **Badan orang dewasa, kepala besar** — kira-kira sepertiga tinggi badan. Tangan dan kaki sewarna
   dan sehalus kulit buahnya, lima jari.
5. **Baju manusia biasa** yang menjelaskan perannya. Tanpa tulisan atau logo.
6. **Tekstur buah realistis, fitur kartun, cahaya film.** Bukan foto, bukan ilustrasi datar.
7. **Kulit mulus.** Banyak penonton tripofobia; lihat bagian berikutnya.

### Kalimat yang merusak bentuk ini

Semuanya sudah pernah dicoba dan gagal. Jangan ditulis lagi.

| Kalimat di prompt | Yang keluar |
|---|---|
| `a human face grows out of the fruit`, `fruit-human`, `photorealistic` | manusia bersisik yang menyeramkan |
| `the front of the fruit is a smooth, lighter cartoon face`, `cheeks`, `blush` | anak kecil memakai tudung buah |
| `realistic adult proportions, six heads tall`, `neck` | manusia berleher panjang berkulit buah |
| `headset with a microphone` tanpa jumlah dan letak | mik dobel, atau mik lepas melayang di baju |

Untuk aksesori berbagian, tulis jumlah dan tempat menempelnya: `one headband, two round ear cups, one
single microphone boom attached to the ear cup`. Di prompt video: `his only pair, worn on his head,
nothing around his collar`.

## Memilih buah

Pilih dari dua hal: **sifat tokoh** dan **beda siluet serta warna** dengan tokoh lain. Dua buah
bulat berwarna mirip dalam satu adegan akan tertukar.

| Buah | Kesan | Status |
|---|---|---|
| Pisang | jangkung, gampang dibuat memelas atau licik | teruji |
| Pepaya | keibuan, hangat | teruji |
| Semangka | besar, mengancam, bos | teruji |
| Apel | tajam, cekatan | teruji |
| Manggis | tenang, misterius | teruji |
| Mangga, pir, jambu air, lemon, jeruk | — | belum diuji |

**Hindari karena tripofobia** — kulit berbintik, bersisik, berduri, atau berlubang rapat: salak,
stroberi, nanas, nangka, sirsak, durian, rambutan, buah naga, anggur bergerombol. Juga **buah
terbelah apa pun yang bijinya terlihat**, terutama pepaya. Kalau user tetap meminta salah satunya,
sebutkan risikonya sekali, lalu ikuti pilihannya.

## Bentuk blok di `cast.md`

**Bentuk panjang** — tiga paragraf, urutannya tetap: tokoh, `BODY`, `WARDROBE`.

```
THE CHARACTER: <NAMA>, a living <buah>, <peran> about <usia> years old. His head is one real,
whole, uncut <buah>, large, <bentuk khas buah>, sitting directly on the collar with no neck,
<tangkai atau daun di atas>. The peel is smooth and even, <warna>. The cartoon features sit
directly on the peel: two large white cartoon eyes with dark brown irises and eyelids made of the
same <warna> peel; two <tebal/tipis> dark brown eyebrows; one small rounded nose bump of the same
<warna> peel; one small simple closed mouth. Expression: <ekspresi dasar>. Everything else on the
fruit is plain smooth <warna> peel.
BODY: a <bangun badan> adult <man's/woman's> body, fruit head about one third of the total height.
Arms, hands and feet are the same smooth <warna>, five fingers on each hand.
WARDROBE: <per item, lengkap warna dan bahan, tanpa tulisan>.
```

Tokoh perempuan boleh ditambah `short eyelashes`. Usia tokoh selalu ditulis dan badannya selalu
`adult` — tanpa itu kepala besar membuat semua tokoh terbaca sebagai anak-anak.

**Bentuk pendek** — sebut buahnya, bukan kulit atau wajahnya:

```
<NAMA> [gambar_<nama>] — a living <buah>, <usia>, <wardrobe ringkas>, <aksi di scene ini>.
```

## Sheet karakter

**Jangkar gaya.** Supaya semua tokoh terlihat satu dunia, sheet baru dibuat dengan melampirkan satu
sheet yang sudah jadi sebagai acuan gaya. Untuk proyek baru, jangkarnya
`assets/contoh/gaya-buah/pisang_sheet.png`; salin ke folder proyek sebagai
`jangkar_gaya_buah.png`, lalu tulis di judul tiap prompt sheet: *Lampirkan:
`jangkar_gaya_buah.png`*.

````markdown
## Sheet karakter · <NAMA>
Simpan sebagai: `<nama>_sheet.png` → token `[gambar_<nama>]`
Lampirkan: `jangkar_gaya_buah.png`

```
Create a new character reference sheet of a DIFFERENT fruit character. Use the reference image only
for the render style, the eye and eyebrow design, the grey backdrop, the lighting and the
three-panel layout. Do not copy the banana, its clothes or its headset.

Three panels side by side. LEFT PANEL: close-up, fruit head and shoulders only, whole fruit inside
the frame, hands out of frame, mouth closed, eyes looking straight into the lens. MIDDLE PANEL: the
SAME character, full body head to feet, standing straight facing the camera, arms relaxed at the
sides. RIGHT PANEL: the SAME character, full body head to feet, seen from directly behind.

<bentuk panjang dari cast.md, disalin apa adanya — termasuk BODY dan WARDROBE>

A clean white sans-serif label reading <NAMA> printed in the lower left corner of the left panel.

The same character, the same fruit, the same clothing in all three panels.

Avoid: cut fruit, visible seeds, holes, dots, speckles, clusters, a lighter coloured face patch, an
opening in the peel, a person wearing a fruit hood, hat or costume, human skin, human head, jaw,
chin, ears, hair, banana, headset, missing head, different faces between panels, more than one
character per panel, patterned background, flat 2D illustration, extra text, watermark, logo.
```
````

- Tokohnya memang pisang? Ganti kalimat `Do not copy...` jadi `It is a different banana character:
  do not copy the clothes or the headset`, dan hapus `banana` dari Avoid.
- Tokohnya memakai headset? Hapus `headset` dari Avoid.
- **User tidak bisa melampirkan gambar?** Ganti paragraf pertama dengan:
  `Character reference sheet for a 3D animated drama where the characters are real fruits with
  cartoon eyes, noses and mouths. One continuous plain neutral grey seamless backdrop across all
  three panels. High-end 3D animated feature film render, realistic fruit texture, warm soft studio
  lighting, rich saturated colour.` Sheet pertama yang disetujui lalu jadi jangkar untuk sisanya.

**Ekspresi dasar ikut terbawa ke video.** Tulis ekspresi yang paling sering dipakai tokoh itu,
bukan ekspresi adegan paling dramatis.

## Set plate dan plate properti

Baris pembuka set plate, menggantikan `Photorealistic interior photograph`:

```
High-end 3D animated feature film render of an empty interior set, absolutely no people and no
characters in frame.
```

Lanjutannya sama dengan `prompt-aset.md`: blok set, sumber cahaya, lensa 24mm, horizon rata.
Tambahkan `fruit` ke daftar Avoid. Ruangannya ruangan manusia biasa — jangan ada hiasan bertema
buah; kontras itulah yang membuat ceritanya dianggap serius.

Foto tokoh di dalam bingkai (foto keluarga, foto almarhum) dibuat sebagai plate properti, dengan
sheet anggota keluarganya sebagai lampiran, supaya kemiripannya terlihat.

## Prompt video — blok yang berubah

**VIDEO STYLE & FORMAT.** Baris pertama tetap diawali durasi. Buang `accurate Indonesian skin
tones` dan kata `photorealistic`.

```
<N>-second scene of a 3D animated <genre> whose characters are living fruits. ONE continuous
<momen>, NOT a trailer, NOT a montage. High-end 3D animated feature film render with realistic
fruit textures and cinematic lighting. Played completely straight: small, quiet, human. NOT
slapstick, NOT horror.
```

**CRITICAL.** Selalu memuat kalimat-kalimat ini, setelah jumlah tokoh:

```
Every character keeps the exact fruit, eyes, eyebrows, nose, mouth and clothing of their reference
image in every shot; their expressions change fully with the scene. Each head is a whole, uncut,
smooth-skinned fruit with the features directly on the peel: never a human face, never human skin,
never a cut fruit. Each reference sheet shows ONE character from three sides, never three
characters; the printed names and grey studio of the sheets never appear. Only the speaking
character's mouth moves. No duplicated characters.
```

`their expressions change fully with the scene` wajib ada, supaya tokoh tidak terpaku pada ekspresi
sheet-nya — penipu yang sheet-nya sedih mudah terlihat sungguh-sungguh sedih.

**SHOT BREAKDOWN.** Titik potong memakai `cut at the collar`, bukan `collarbones` atau `chin`.
Ekspresi ditulis lewat mata, kelopak, alis, dan mulut — itu semua yang tokoh ini punya:
`the panic drains out of her face, her eyebrows settling level, her eyes calm and sharp`.

## Cerita

1. **Dramanya drama manusia.** Buah hanya pemerannya. Kalau ceritanya tidak menarik saat dimainkan
   orang, ganti ceritanya. Jangan membangun plot dari lelucon buah — busuk, dijus, dirujak —
   kecuali user memintanya.
2. **Peran harus terbaca dari shot pertama.** Penonton tidak mengenal wajah-wajah ini. Penipu
   terlihat menipu: tangisnya mati saat mik ditutup, lalu dia nyengir.
3. **Perasaan tokoh cocok dengan yang dia tahu.** Tokoh yang sudah sedih sejak muncul tidak bisa
   dipakai untuk kejutan.
4. **Kejutan harus terlihat, bukan dijelaskan.** Uji dengan satu pertanyaan: apakah penonton yang
   tidak membaca konsep tetap paham?
5. Selingkuh dengan tokoh perempuan sebagai bahan olok-olok adalah plot buah yang paling umum dan
   paling sering dikritik. Jangan ditawarkan sebagai ide pertama.

## Checklist tambahan gerbang 7

- [ ] Tidak ada kata `photorealistic`, `human face` (selain sebagai larangan), `skin tone`, `cheeks`,
      atau `neck` (selain `no neck`) di blok tokoh.
- [ ] Semua tokoh `uncut`, kulitnya `smooth`, dan usianya dewasa tertulis.
- [ ] Tidak ada dua tokoh dalam satu adegan yang warna dan siluetnya mirip.
- [ ] CRITICAL memuat `never a human face` dan `their expressions change fully with the scene`.

| Gejala di hasil user | Penyebab di teks |
|---|---|
| Tokoh seperti orang memakai tudung buah | ada area wajah, pipi, atau kulit yang lebih terang di blok tokoh |
| Tokoh seperti manusia bersisik atau bertopeng | `photorealistic`, `human`, atau proporsi dan leher manusia disebut |
| Tokoh terlihat seperti anak kecil | usia dan `adult body` tidak ditulis |
| Gaya antar tokoh berbeda | sheet dibuat tanpa jangkar gaya |
| Ekspresi sama sepanjang video | `their expressions change fully with the scene` tidak ada |
