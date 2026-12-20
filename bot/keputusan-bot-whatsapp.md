# Keputusan: Baileys vs Go untuk bot WhatsApp

Tanggal: 3 Desember 2026
Jenis catatan: sesi keputusan (bukan sesi coding). Dibahas bersama Claude.

## Keputusan

1. **Yuri dan Haku tetap di Baileys.** Satu repo, tidak dipindah.
2. **Bot ketiga memakai Go** (library: whatsmeow), di laptop ketiga (Debian). Fungsinya hardware-centric.
3. **Kemungkinan bot keempat memakai neonize** (Python di atas whatsmeow). Belum diputuskan.
4. **Yuri dan Haku baru dipindah kalau Baileys "mati".**
5. **Urutan sehat tetap dijaga:** bot ketiga dulu sampai stabil, baru memikirkan yang lain.

## Aturan supaya tidak ragu lagi

- Tidak membahas ulang pindah Yuri/Haku selama bot ketiga belum jalan stabil. Usulan: 2-3 bulan (ubah kalau perlu).
- Kalau muncul pikiran "Yuri/Haku mau kupindah ga ya" di luar syarat di bawah, tulis satu todo saja. Jangan dikerjakan.
- Definisi "Baileys mati" (usulan Claude, ubah sesuai keinginan):
  - tidak ada rilis baru lebih dari 6 bulan, **dan**
  - ada perubahan WhatsApp yang merusak bot dan belum ada perbaikan.
  - Alasan: Baileys pernah tidak dirilis lebih dari 5 bulan (sejak 21 Nov 2025) lalu aktif lagi, jadi jeda saja bukan bukti mati.
- Syarat tambahan (usulan Claude, **belum disetujui**): Baileys terbukti tidak stabil di pemakaian nyata Yuri/Haku (sering logout atau sesi rusak), atau RAM benar-benar membuat laptop Yuri bermasalah.

## Cara tes

- Laptop ketiga (Debian), RAM sekitar 1,7 GB. Yuri: sekitar 1,8 GB.
- Satu nomor cadangan, dua bot sebagai dua perangkat tertaut. Bot Baileys (`!pingjs`) dan bot Go (`!pinggo`).
- Baileys 7.0.0. Go memakai whatsmeow versi terbaru saat build.
- RSS tiap proses dicatat tiap 60 detik oleh `measure.sh`.

## Hasil sejauh ini

| Waktu | Baileys | Go |
|---|---|---|
| Awal (sekitar 5 menit setelah login) | sekitar 78 MB | sekitar 54 MB |
| Setelah dimatikan paksa dan dijalankan ulang (sekitar 1 jam) | sekitar 100 MB, hampir datar | sekitar 29 MB, datar |

- Selisih sekitar 71 MB, Go memakai sekitar sepertiga dari Baileys.
- Tes `kill -9`: keduanya langsung konek lagi **tanpa QR**.

Batas hasil ini:

- Bot hanya membalas `!ping`. Belum ada Gemini, SQLite, atau fitur grup.
- `kill -9` meniru crash proses, bukan listrik padam. Baru satu kali dicoba.
- Skrip `measure.sh` ikut mati saat `pkill`, jadi hitungan `MATI = 0` tidak valid untuk periode itu.
- Satu nomor, satu laptop, belum berhari-hari.
- Klaim RAM di internet berbeda-beda (puluhan sampai ratusan MB) dan berasal dari proyek yang punya kepentingan. Angka sendiri lebih bisa dipercaya.

## Perbandingan

| | Baileys | whatsmeow (Go) | neonize (Python) |
|---|---|---|---|
| Pemelihara | Komunitas WhiskeySockets | Satu pemelihara utama (tulir), banyak proyek bergantung padanya | Satu maintainer, membungkus whatsmeow |
| Ritme | Tidak merata, pernah jeda rilis lebih dari 5 bulan | Konsisten, commit tercatat sampai 17 Okt 2026 (dari proyek pihak ketiga) | Banyak rilis di Nov 2026, polanya bergelombang |
| Kematangan | Matang, tapi versi 7 membawa banyak perubahan besar | Matang, dipakai jembatan Matrix (mautrix) | Masih 0.x |
| Rilis | Bernomor | Tidak ada rilis bernomor, memakai snapshot commit | Bernomor (0.12.4) |
| LID (ID tersembunyi) | Sempat bermasalah, diperbaiki lewat versi 7 | Dukungan LID sudah tertanam | Ikut whatsmeow |
| Fitur "bot" baru (interactive message dll) | Biasanya lebih cepat | Lebih sedikit, panggilan belum ada | Terbatas pada yang dibungkus |
| FreeBSD | Murni JS, setahuku jalan di Node (belum dicek) | Library Go biasa, perlu dicoba `go build` (belum diuji) | Tidak ada wheel FreeBSD, paling sulit |

Catatan keamanan Baileys:

- CVE-2026-48063 diperbaiki di 6.7.22 dan 7.0.0-rc12.
- Pernah ditemukan fork palsu yang berisi kode berbahaya. Pakai paket resmi `@whiskeysockets/baileys`.

## Alasan keputusan

- Bot ketiga baru dan fungsinya sempit, jadi biaya menulis dari nol kecil.
- Di tes, Go jauh lebih hemat RAM di laptop yang paling sempit.
- Yuri dan Haku sudah punya banyak fitur (memori, database, grup, `@all`). Memindahkannya berarti menulis ulang, bukan menerjemahkan.
- Risiko terbagi: kalau satu library bermasalah, yang lain mungkin masih hidup. Nomor terpisah, jadi pembatasan di satu bot tidak menjalar.
- Go bisa dipelajari di proyek yang terkurung, tanpa mempertaruhkan bot yang sudah jalan.

## Tradeoff yang diterima

- Dua tumpukan teknologi (JS dan Go): dua cara memperbarui, dua cara debug.
- Fitur tidak bisa disalin langsung antar bot.
- Build Go di laptop 1,7 GB lambat dan memakan RAM.
- Beban kerja bertambah di tengah daftar todo yang sudah banyak.

## Cara menekan risiko

- Beri bot ketiga peran sempit. Jangan jadikan Yuri versi Go.
- Tulis daftar perintah dan perilaku tiap bot di satu `.md`, supaya mudah ditulis ulang di bahasa lain.
- Samakan polanya: `.env`, unit systemd, dan tes `!ping` yang sama.
- Kunci versi library. Uji pembaruan di bot yang paling tidak penting dulu.
- Untuk bot ketiga, pakai **whatsmeow langsung**, bukan neonize, kecuali memang butuh Python.
- Template wabot hasil fork: pakai untuk struktur saja (susunan perintah, konfigurasi). Jangan membawa dependensi lamanya.
- Keamanan bot hardware-centric:
  - hanya daftar perintah tetap;
  - jangan pernah menyambung teks dari pesan ke shell;
  - jalankan sebagai user biasa;
  - jangan beri akses root kalau tidak benar-benar perlu.

## Belum diketahui / masih perlu dicek

- Kestabilan semalam: berapa kali logout atau putus di masing-masing bot.
- Ulangi `kill -9` 3-5 kali. Gunakan `pkill -9 -f "^node bot.mjs"` dan `pkill -9 -f "^./gobot"` supaya `measure.sh` tidak ikut mati.
- Uji listrik padam sungguhan (bukan hanya `kill -9`).
- RAM saat bot sudah punya fitur nyata.
- `go build` whatsmeow di FreeBSD (opsional, proyek terpisah).

Isi nanti:

| | Baileys | Go |
|---|---|---|
| RAM puncak | | |
| RAM terakhir | | |
| Jumlah putus/logout | | |
| Masih konek tanpa QR setelah `kill -9` (berapa kali dari berapa kali) | | |
| Catatan | | |

## Sumber yang dilihat

- whatsmeow: https://github.com/tulir/whatsmeow
- Event logout dan stream replaced di whatsmeow: https://www.github.com/tulir/whatsmeow/blob/main/connectionevents.go
- neonize: https://pypi.org/project/neonize/
- Baileys rc10 (catatan rilis): https://newreleases.io/project/npm/baileys/release/7.0.0-rc10
- Baileys CVE-2026-48063: https://cve.circl.lu/cve/CVE-2026-48063
- Baileys LID: https://github.com/WhiskeySockets/Baileys/issues/1718
- Baileys sesi logout sendiri: https://github.com/WhiskeySockets/Baileys/issues/1976
- Klaim RAM (tidak independen): https://deepwiki.com/devlikeapro/waha/3-whatsapp-engines dan https://nicastelo.github.io/whatsmeow-node/docs/comparison
