# Blokria

Game sandbox blok 2D yang dimainkan langsung di browser HP dan desktop.
Jalan, lompat, hancurkan blok, lalu bangun sesukamu. Dunia tersimpan otomatis
di browser (localStorage).

Main langsung: https://affiliateasuna.github.io/blokria/

## Cara main

- **HP:** tombol ◀ ▶ buat jalan, ⬆ buat lompat. Pilih blok di hotbar bawah,
  atur mode **Hancur/Pasang** di tombol atas, lalu tap blok di dunia.
  Tahan tap buat hancur/pasang berulang.
- **Desktop:** A/D atau ←/→ jalan, Spasi lompat, klik kiri hancurkan,
  klik kanan pasang, tombol 1–9 pilih blok.
- Tombol **↺ Dunia** membuat ulang dunia (bangunan lama hilang).
- Tombol **⛶** masuk fullscreen landscape.

## Teknis

Satu file `index.html`, canvas 2D, tanpa aset eksternal dan tanpa build step.
Semua blok, karakter, dan suara digambar/dibuat dari kode. FPS mengikuti
refresh rate layar. Ukuran dunia 220 × 64 blok.

Blokria adalah game orisinal yang terinspirasi mekanik sandbox blok secara
umum; tidak memakai aset, nama, logo, atau musik dari game lain.

Riwayat perubahan ada di [UPDATE_LOG.md](UPDATE_LOG.md).
