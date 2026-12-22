# Changelog

## 1.5.0 — 2026-12-11

**Gaya kartun buah 3D.** Kalau user minta "drama buah", "karakter buah", atau "style buah", tokohnya
jadi buah utuh berkulit mulus dengan mata, hidung, dan mulut langsung di kulitnya. Lahir dari satu
proyek sungguhan, "Halo, Ma": tiga rancangan tokoh gagal dulu — manusia bersisik, lalu anak kecil
bertudung buah — sebelum bentuknya ketemu.

- `references/gaya-buah.md`: tujuh aturan rupa, kalimat prompt yang merusak bentuknya, pilihan buah
  (dan yang dihindari karena tripofobia), bentuk blok cast, template sheet dan plate, blok prompt
  video yang berubah, aturan cerita, checklist, dan tabel gejala.
- Jangkar gaya: sheet tokoh baru dibuat dengan melampirkan `pisang_sheet.png`, supaya semua tokoh
  terlihat satu dunia.
- `assets/contoh/gaya-buah/`: lima sheet, satu plate, cuplikan video, dan prompt aslinya.
- `check_prompts.py`: kalau Look di `brief.md` memuat kata "buah", sheet wajib menaruh fitur di kulit
  buah, buahnya utuh, badannya dewasa, tanpa kata foto realistis; CRITICAL wajib melarang wajah
  manusia. Panel kiri boleh ditulis `close-up` tanpa `tight`.
- `SKILL.md` aturan 21; `brief.md`, `cast.md`, `prompt-aset.md`, dan `prompt-video.md` menunjuk ke
  panduan ini. Alur live-action tidak berubah.

**Satu prompt video sekarang 4–45 detik**, naik dari 30. Banyak AI video masih berhenti di 30 detik,
jadi skill menyebutkan ke user kalau sebuah scene butuh durasi lebih panjang. Pengecek, template, dan
tabel pembagian scene ikut disesuaikan.

## 1.4.0 — 2026-11-28

**Pengambilan gambar yang hidup.** Hasil generate terasa kaku: kamera seperti dikunci di tripod,
tokoh berdiri dulu baru bergerak, dan yang tidak bicara membeku. Penyebabnya ada di teks — CAMERA
membatasi semua shot ke slow push di dolly dan melarang handheld, shot dimulai dari pose, durasinya
sama rata, dan CRITICAL menulis `everyone else stays still and listens`.

- `references/prompt-video.md`: bagian baru "Pengambilan gambar yang hidup — delapan prinsip".
  Tiap shot dibuka dalam gerakan; gerak kamera mengikuti aksi (travelling untuk orang berjalan,
  handheld untuk kontak fisik, slow push-in hanya saat kalimat mendarat, statis hanya untuk
  insert); eyeline ke tepi frame.
- Anatomi baris SHOT baru: `SHOT n (a-bs) · UKURAN, titik potong, sisi, tinggi, gerak · aksi yang
  sudah bergerak; yang soft di mana; kapan suara mulai`. Timecode boleh satu desimal; tabel
  durasi shot per jenis.
- MOVEMENT NOTE lima bagian: `In frame only:` (peta ruang), `Opening:` (yang sudah bergerak di
  detik nol), satu kalimat `<NAMA> is out to <tujuan>, with <kualitas>.` per tokoh, ritme dan
  figuran, `Pace:`.
- Dialog pindah ke bagian `LINES` di akhir SHOT BREAKDOWN: `S<n> (a-bs) PEMBICARA to LAWAN,
  arahan: "kalimat"`, kartu suara di baris pertama tiap pembicara. LANGUAGE memuat hitungan bicara
  per tokoh dan `Only the words inside double quotation marks are ever spoken aloud`.
- OPTICS: lensa mengikuti ukuran shot, tidak diulang di tiap baris. LIGHTING: pembuka
  `lit only by this place's named sources`. CRITICAL: yang dikunci cukup mulutnya.
- `check_prompts.py`: timecode desimal; dialog hanya di LINES dan di dalam jendela shot-nya;
  frasa wajib `opens in motion`, `In frame only:`, `Opening:`, `is out to`, `Pace:`; menolak
  `stays still and listens`.
- Template `prompt-video.md` dan `naskah.md` (kolom *Gerak kamera* dan *Pembuka*); `konsep.md`
  aturan shot list; `verifikasi.md` checklist dan tabel gejala; `SKILL.md` aturan 19–20.
- Contoh Unit 7 dan tiga episode `alamat-yang-sama` ditulis ulang ke bentuk baru; lolos pengecek.

## 1.3.0 — 2026-11-12

**Tokoh tanpa tanda di wajah.** Bentuk panjang tokoh tidak lagi wajib memuat "satu ciri unik". AI
gambar dan video selalu melebih-lebihkan tanda kecil — luka 1 cm jadi codet, tahi lalat jadi
bisul — dan contoh lama (Rafa dengan luka di atas alis) membuat tokoh utama di proyek baru hampir
selalu ikut diberi luka yang sama.

- `references/cast.md`: daftar wajib tinggal enam hal; bagian baru "Tanpa tanda di wajah". Wajah
  dikunci oleh gambar sheet; tokoh dibedakan lewat usia, rambut, bangun badan, dan wardrobe.
  Tanda wajah hanya boleh kalau punya fungsi di naskah, ditulis kecil dan disebut di CRITICAL.
- Template `cast.md`: slot ciri unik dihapus.
- Contoh Unit 7: luka Rafa dan tahi lalat Bu Dian dihapus dari teks; `rafa_sheet.png` ditandai
  sebagai acuan tata letak saja.
- Contoh `alamat-yang-sama`: tahi lalat Adit dan Ibu tetap, dicatat sebagai pengecualian karena
  fungsi cerita.
- `SKILL.md` aturan 9 dan daftar ditolak; `verifikasi.md` checklist dan tabel gejala.

## 1.2.0 — 2026-10-31

**Pelajaran dari empat uji generate sungguhan.** Satu scene microdrama — tujuh shot, dua plate lokasi
dalam satu generate — di-generate empat kali dengan prompt yang diperbaiki bertahap, lalu dibedah per
shot: titik potong, lembar kontak, dan transkrip dialog.

- Blok opsional `CONTINUITY` di antara LOCATION dan AUDIO: posisi tokoh, dan benda yang harus bertahan
  antar potongan.
- Peta referensi di awal LOCATION dan tag lokasi di tiap baris SHOT — wajib kalau satu generate memakai
  lebih dari satu plate lokasi. Tanpa itu tokoh bocor ke sisi pintu yang salah.
- Shot lewat celah atau kaca hanya menulis apa yang terlihat; ketiadaan benda ditulis sebagai permukaan
  rata; benda tidak ditegaskan berulang-ulang.
- Tabel shot berisiko di gerbang 4 (`references/konsep.md`, bagian baru di `naskah.md`): tujuh faktor
  rawan plot hole, alternatifnya, dan keputusan user.
- Memperbaiki prompt setelah generate (`references/verifikasi.md`): bedah dulu, satu-dua kalimat per
  masalah, simpan versi baru, kembali kalau memburuk. Tujuh gejala baru di tabel gejala → penyebab.
- Tips sudut plate di `references/prompt-aset.md`: ambil plate dari sudut shot wide terpenting.
- `check_prompts.py` menerima CONTINUITY dan menolak prompt berlokasi ganda tanpa tag, peta, atau
  CONTINUITY.
- Contoh `alamat-yang-sama` ep 01 memakai bentuk baru, dan `naskah.md`-nya mencatat shot berisiko.

## 1.1.0 — 2026-10-31

**Hasil uji jalan dengan proyek "Alamat yang Sama"** — microdrama 3 episode × 30 detik.

- Brief jadi dua kartu, karena alat tanya maksimal empat pertanyaan. Jawaban yang saling bentrok
  disebutkan ke user, tidak dipilih diam-diam.
- Satu prompt video = satu generate = 4–30 detik. Episode yang lebih panjang dipecah mengikuti alur.
- Beat penting tidak boleh bergantung pada tulisan di layar.
- Properti berulang (kendaraan, paket, foto) dikunci seperti tokoh, ditulis di LOCATION, boleh berpelat.
- Blok set wajib memuat semua jalan masuk yang dipakai arc; gerbang 4 boleh menambah elemen set.
- MOVEMENT NOTE selalu ada; baris SCENE tanpa nomor; rubrik ditambah baris Konsisten dan Tanpa teks.
- `assets/tools/check_prompts.py`: pengecek gerbang 7, Python 3 tanpa dependensi.
- Contoh proyek lengkap `assets/contoh/alamat-yang-sama/`.

## 1.0.0 — 2026-10-31

Rilis pertama. Tujuh gerbang dengan tiga persetujuan, tiga preset (microdrama, short movie,
scene/trailer), cast bible bentuk panjang dan pendek, sheet karakter tiga panel dengan nama tercetak di
gambar, prompt video sebelas blok yang ditulis general untuk AI video mana pun, template, dan contoh
seri "Unit 7".
