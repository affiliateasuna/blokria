# Update Log Blokria

## v0.1.0 — 28 Desember 2026 — Fondasi awal

Checkpoint pertama yang bisa di-undo: commit fondasi ini.

### Ditambah
- Dunia blok 2D 220 × 64: rumput, tanah, batu, kayu, daun, papan, kaca,
  bata, pasir, batuan dasar, lengkap dengan bukit dan pohon.
- Karakter bisa jalan kiri-kanan, lompat, gravitasi, tabrakan blok,
  kamera mengikuti, animasi jalan dan ayunan tangan saat hancur/pasang.
- Hancurkan dan pasang blok dengan jangkauan 5,5 blok, tahan untuk
  mengulang, partikel saat blok hancur, sorotan blok target dan bayangan
  blok yang akan dipasang.
- Hotbar 9 blok, mode Hancur/Pasang buat tap di HP.
- Kontrol HP: tombol sentuh besar ◀ ▶ ⬆, tap blok, fullscreen landscape
  dari tombol MAIN, pengingat putar HP bila portrait.
- Kontrol desktop: A/D atau panah, Spasi lompat, klik kiri hancur,
  klik kanan pasang, 1–9 pilih blok.
- Dunia dan posisi pemain tersimpan otomatis di localStorage, tombol
  reset dunia dengan konfirmasi.
- Suara kecil buatan kode (hancur, pasang, lompat) dengan tombol mute.
- Penghitung FPS; FPS mengikuti refresh rate layar, tanpa cap buatan.

### Diubah
- Belum ada, ini versi pertama.

### Dihapus
- Belum ada.

### Kendala/error
- Belum ditemukan saat pengujian lokal.

### Belum terverifikasi
- Rasa kontrol dan tampilan akhir di HP asli Haru (Redmi Note 13 5G).
- Multiplayer, akun, inventory terbatas, dan fitur besar lain belum ada;
  tahap berikutnya menunggu arahan Haru.

## v0.2.0 — 28 Desember 2026 — Gameplay, sistem, UI & animasi gaya Growtopia (11/12)

Checkpoint baru yang bisa di-undo ke v0.1.0 (commit `3bb67a1`).
Semua grafis, nama item, dan suara buatan kode sendiri; yang ditiru hanya
mekanik dan struktur sistemnya, bukan aset Growtopia asli.

### Ditambah
- Punch berkali-kali sesuai kekerasan blok, retakan bertahap, blok
  goyang, partikel pecahan, ayunan tangan ke arah blok.
- Item drop melayang berputar yang diambil dengan jalan melewatinya,
  masuk tas dengan stack (24 jenis item, stack maks 200).
- Gems ◆ jatuh dari blok dan panen, jadi mata uang di HUD dan Toko.
- Seed ditanam jadi pohon yang tumbuh bertahap (tunas → matang berbuah),
  daun bergoyang, panen menghasilkan blok, seed, dan gems.
- Splice dua seed berbeda jadi seed baru (6 resep dasar, contoh
  Seed Tanah + Seed Batu = Seed Rumput).
- Lapisan dinding latar (background) terpisah dari blok depan, termasuk
  Dinding Gua otomatis di bawah tanah.
- Pintu kayu, nama world, pindah world dengan mengetik nama (nama baru =
  world baru datar 100×60 dengan pintu di tengah), tiap world tersimpan
  terpisah. Simpanan v0.1.0 dimigrasikan jadi world DUNIA_LAMA, kunci
  simpanan lama tidak dihapus.
- Gembok Dunia dari Toko: mengunci world, tampil besar melayang berkilau,
  dilepas dengan dipukul berkali-kali.
- Toko: blok, seed, pintu, dinding, pakaian, dan Gembok Dunia pakai gems.
- Level dan XP dari menghancurkan blok, panen, dan splice.
- Chat lokal: bubble di atas kepala + log chat kecil. Belum multiplayer.
- Pakaian: topi, mahkota, baju warna, sayap putih berkepak; dipakai dari
  Tas dan mengubah tampilan karakter.
- Layar awal: judul, nama pemain, nama world, daftar world tersimpan,
  tombol MAIN besar masuk fullscreen landscape.
- HUD gaya Growtopia: badge level + bar XP, gems, nama world + status
  kunci, hotbar 9 slot (slot 1 tangan/pukul), tombol TAS/TOKO/CHAT/MENU,
  tombol gerak, lompat, dan PUKUL besar di HP.
- Animasi berbasis waktu (FPS ikut layar, tanpa cap): jalan ayunan kaki
  dan tangan, lompat/jatuh pose berbeda, idle bernapas, kedip, punch dan
  pasang blok, awan bergerak, matahari dan langit berubah halus, panel
  membuka halus, angka gems memantul saat bertambah.

### Diubah
- World awal bukan lagi bukit acak 220×64, melainkan world datar 100×60
  gaya Growtopia: rumput, tanah, batu, batuan dasar, pintu di tengah.
- Hotbar tidak lagi unlimited; blok harus dimiliki di tas dulu.
- Tap blok sekarang memukul; memasang hanya di petak kosong sesuai item
  terpilih di hotbar.

### Dihapus
- Mode Hancur/Pasang terpisah (diganti slot tangan + item terpilih).

### Kendala/error
- Tes headless otomatis 20/20 lulus (punch, drop, pasang, background,
  tanam, splice, panen, toko, gembok, pakaian, level, pindah world,
  simpanan, chat). Screenshot panel di headless tertangkap di tengah
  transisi buka sehingga tampak agak transparan; di perangkat asli panel
  membuka penuh dalam 0,22 detik.

### Belum terverifikasi
- Rasa kontrol, ukuran tombol, dan kelancaran animasi di HP asli Haru
  (Redmi Note 13 5G, 120 Hz) belum dites.
- Belum multiplayer: chat dan world masih lokal per perangkat/browser.
- Aset orisinal buatan kode, bukan aset Growtopia.
