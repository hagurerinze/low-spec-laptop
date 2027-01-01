# Kenapa Banyak OS Ada Tulisan "Free" di Depannya?

## Intinya

Kata **Free** di depan nama OS merujuk ke **free software** (perangkat lunak bebas), **bukan** "gratis".

> *"Free as in freedom, not free as in free beer."*

Artinya pengguna **bebas** untuk:

1. Menjalankan programnya untuk tujuan apa pun
2. Mempelajari kode sumbernya
3. Mengubah kodenya
4. Membagikan ulang (asli maupun yang sudah diubah)

Biasanya software seperti ini juga gratis, tapi yang ditekankan adalah **kebebasannya**, bukan harganya.

---

## Contoh OS dengan nama "Free"

| Nama | Dipakai untuk | Keterangan singkat |
|------|---------------|--------------------|
| **FreeBSD** | Komputer umum, server | OS lengkap turunan BSD (kernel + userland dikembangkan bareng) |
| **FreeDOS** | PC lama, update BIOS, game lama | Versi bebas dari MS-DOS |
| **FreeRTOS** | Mikrokontroler (ESP32, sensor, dll.) | OS real-time yang sangat kecil, lisensi MIT, dikelola Amazon |
| **FreeNAS** | Server penyimpanan file (NAS) | Berbasis FreeBSD + ZFS, sekarang bernama **TrueNAS** |

---

## Penjelasan tiap OS

### FreeBSD

- Lahir awal 1990-an sebagai versi BSD yang **bebas dari kode berlisensi AT&T (Unix)**.
- BSD = *Berkeley Software Distribution*.
- Lisensi: **BSD** (permisif).
- Saudaranya: **NetBSD** dan **OpenBSD** (nama beda karena fokus dan filosofinya beda).

### FreeDOS

- Pengganti bebas untuk MS-DOS.
- Berguna untuk menjalankan program/game lama, atau untuk update BIOS dari flashdisk.

### FreeRTOS

- **RTOS** = *Real-Time Operating System*: menjamin tugas dijalankan **tepat waktu** (contoh: "baca sensor tiap 10 ms, tidak boleh telat").
- Ukurannya hanya beberapa KB.
- Tidak punya desktop; hanya menjalankan program tertanam di perangkat.

### FreeNAS (sekarang TrueNAS)

- **NAS** = *Network Attached Storage*, yaitu server penyimpanan file di jaringan.
- Fitur andalan: filesystem **ZFS** yang tahan data rusak.
- Dipasang di komputer lama dengan beberapa HDD, diatur lewat browser.
- Setelah ganti nama:
  - **TrueNAS CORE**: masih berbasis FreeBSD
  - **TrueNAS SCALE**: berbasis Debian Linux

---

## Beda lisensi: BSD vs GPL

| | **BSD** (FreeBSD) | **GPL** (Linux) |
|---|---|---|
| Jenis | Permisif | Copyleft |
| Boleh diubah dan dibagikan | Ya | Ya |
| Boleh dipakai di produk tertutup | **Ya** | **Tidak**, hasil modifikasi yang dibagikan harus tetap terbuka |

Dua-duanya "free", tapi caranya berbeda.

---

## Beda struktur: FreeBSD vs Linux

- **FreeBSD**: satu sistem utuh. Kernel dan userland (tools dasar) dikembangkan bersama.
- **Linux**: hanya **kernel**. Dipadukan dengan userland lain menjadi **distro** (Debian, Ubuntu, dll.).

---

## Kesimpulan

"Free" hanya penanda **bebas**. Fungsi OS-nya bisa sangat berbeda:

- FreeBSD → untuk umum/server
- FreeDOS → untuk PC lama
- FreeRTOS → untuk chip kecil
- FreeNAS → untuk penyimpanan file
