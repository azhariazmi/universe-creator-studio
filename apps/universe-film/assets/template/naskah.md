# Naskah — Ep <NN> · <judul episode>

## Dialog

Dibaca sebagai cerita. Baris tanpa dialog tetap diberi nomor shot — diam adalah beat.

**s01** · <NAMA> *(arahan intonasi)*
"<kalimat>"

**s02** · <NAMA> — <aksi tanpa dialog>

## Shot list

| Shot | Durasi | Set | Siapa | Ukuran | Posisi kamera | Gerak kamera | Pembuka (sudah bergerak) | Dialog |
|---|---|---|---|---|---|---|---|---|
| s01 | <n> s | | | | | | | |

Durasi boleh satu desimal (`2.5 s`). Tiap shot dibuka dalam gerakan; durasinya tidak sama rata.

Total: <n> detik — target `brief.md`: <n> detik.

## Shot berisiko

Faktor dari tabel shot berisiko di `references/konsep.md`. Dilaporkan ke user bersama shot list;
user yang memutuskan. Tulis "Tidak ada" kalau memang tidak ada.

| Shot | Faktor | Keputusan user |
|---|---|---|
| s<nn> | <faktor> | <dipertahankan / diganti dengan ...> |

## Pembagian scene

Satu scene = satu prompt video = satu kali generate = **4–45 detik**. Pindah lokasi selalu scene
baru; di satu lokasi yang lebih dari 45 detik, pecah di jeda alami, tidak di tengah dialog.

| Scene | Shot | Durasi | Lokasi |
|---|---|---|---|
| 1 | s01–s0<n> | <n> s | <lokasi> |
