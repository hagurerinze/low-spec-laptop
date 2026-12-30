# Cara Dasar Kerja zram

Zram membuat "disk swap" yang sebenarnya ada di dalam RAM, tetapi datanya **dikompres**. Jadi RAM terasa lebih lega.

## Alur kerja

1. Kernel membuat perangkat blok virtual bernama `/dev/zram0`. Ukurannya ditentukan sendiri (misalnya 1 GB).
2. Perangkat itu dipakai sebagai swap, sama seperti partisi swap biasa (`mkswap` lalu `swapon`).
3. Saat RAM mulai penuh, kernel memindahkan halaman memori yang jarang dipakai ke swap, yaitu ke zram.
4. Sebelum disimpan, data dikompres dulu (biasanya dengan lz4 atau zstd). Rasio rata-rata sekitar 2:1 sampai 3:1.
5. Saat data dibutuhkan lagi, kernel mendekompres dan mengembalikannya ke RAM biasa.

## Kenapa berguna

- Kompres/dekompres di CPU jauh lebih cepat daripada baca/tulis ke HDD, jadi swap ke zram terasa lebih ringan daripada swap ke disk.
- Zram hanya memakai RAM sebesar data terkompres yang tersimpan. Contoh: 1 GB data terkompres jadi sekitar 400 MB, maka RAM yang terpakai hanya sekitar 400 MB.
- Tidak ada tulis ke disk, jadi HDD tidak aus dan tidak ikut terdampak masalah mati lampu.

## Kekurangan

- Memakai CPU untuk kompresi. Di CPU lemah (misalnya Celeron) ada overhead, tetapi biasanya masih lebih menguntungkan daripada swap ke HDD.
- Data yang sudah terkompres (video, JPEG, zip) hasil kompresinya kecil, jadi untungnya sedikit.
- Ukuran zram yang terlalu besar tidak berguna kalau RAM asli sudah habis. Itu hanya menunda, bukan menambah RAM sungguhan.

## Pengaturan yang biasanya diatur

| Pengaturan | Fungsi |
|---|---|
| `disksize` | Ukuran zram (umumnya 50-100% dari RAM) |
| `comp_algorithm` | `lz4` (cepat) atau `zstd` (kompresi lebih kuat, sedikit lebih berat) |
| `swappiness` | Dinaikkan (misalnya 100+) supaya kernel lebih mau memakai zram, karena zram murah dibanding swap disk |
| Prioritas swap | Zram diberi prioritas lebih tinggi daripada swap disk, jadi terisi lebih dulu |

## Ringkas

Zram = swap di dalam RAM yang dikompres. Lebih cepat dari swap HDD, tidak menulis ke disk, tetapi memakai sedikit CPU dan bukan pengganti RAM sungguhan.
