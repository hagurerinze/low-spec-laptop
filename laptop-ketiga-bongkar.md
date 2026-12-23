# Laptop Ketiga: Dari Cangkang Rusak Sampai Fan Nyala Lagi

Catatan bongkar laptop ketiga (Acer Aspire, Intel Core i3 gen 3).
Tanggal pastinya sudah lupa, jadi ceritanya per tahap saja.

## Kondisi Awal

Awalnya cuma laptop normal, tapi:

- Beberapa tombol keyboard hilang, dan keyboard-nya sendiri sudah malfunction
- Fan mati
- CD caddy mati

## Tahap 1: Bongkar Keyboard

Karena laptop sudah terlanjur diangkut, akhirnya kubongkar mulai dari keyboard,
sampai penahan keyboard yang warna putih juga ikut dilepas.

Hasilnya: sisa cangkang doang.

## Tahap 2: Cabut Caddy dan Bersih-bersih Ringan (beberapa bulan kemudian)

Setelah beberapa bulan, kuputuskan bongkar shell-nya.

- Cabut CD caddy
- Sedikit cleanup debu, tapi cuma di surface motherboard
- Shell bagian bawah belum tersentuh

## Tahap 3: Bongkar Massal (beberapa bulan kemudian lagi)

Dibantu **Gemini** (lupa versi apa, jangan dianggap bagus dulu, bisa aja kebetulan)
dan obeng pinjaman teman.

Langkahnya:

1. Kewalahan cari posisi mur, tapi setelah nemu step by step cabut sana-sini,
   motherboard akhirnya terangkat
2. Cabut fan
3. Bersihkan bagian bawah motherboard
4. Bersihkan ulang bagian kabel dan flexible yang diangkat. Sekarang lebih
   fleksibel kalau dipegang dan tidak lengket lagi

### Temuan

- Ada banyak debu, bahkan yang menggumpal
- Ada bentukan seperti jamur putih yang keras. Dugaanku dari lem bawaan? (belum pasti)
- **Heatpipe ternyata sangat berpengaruh**

Setelah dipasang lagi, entah kenapa **fan jadi nyala**.

Dugaan sementara (belum terbukti):

- Debu yang menghalangi fan
- Kabel fan tidak di posisi yang cocok

## Hasil

Setelah dibersihkan dan fan nyala, suhu idle benar-benar di bawah 50°C.
Pernah sampai 30-an°C. Fan dan shell fan-nya juga terasa dingin.

### Kenapa Heatpipe Penting

Sebelumnya laptop dipakai **tanpa heatpipe**, dan sempat overheat sampai **105°C**
lalu auto halt (mati sendiri).

Itu terjadi cuma dengan:

- Buka terminal dan `apt update`
- Versi kedua: buka Brave, cuma homepage (tidak searching)

Jadi beban ringan saja sudah cukup bikin overheat kalau heatpipe tidak dipasang.

## Kondisi Sekarang

Laptop dipakai **tanpa cangkang atas**, jadi motherboard langsung terlihat.

- Sisi caddy kosong karena sudah tidak dipakai lagi (caddy ditinggal di rumah)
- Touchpad: kabelnya lengket dengan shell atas, jadi tidak dibawa
  (shell atas dan keyboard juga tidak dibawa)
- Beberapa mur tidak terpasang
- Wifi card sedikit naik ke atas karena tidak ada penahan mur, tapi masih menyala
- Platform akan difoto ke depannya

## Catatan Kondisi Fisik

Yang kulihat saat bongkar (sebagian masih dugaan, tanda tanya = belum yakin):

| Bagian | Kondisi |
|---|---|
| Penutup flexible layar | Berdebu, belum dicabut. Mirip selotip, tapi versi plastik yang agak keras |
| HDD | Tampak menguning, bekas karat? (cuma bagian permukaan bawah yang kulihat, bagian lain tidak tahu) |
| Heatsink | Berkarat? Ada warna kuning, coklat, dan hitam. Beberapa sirip rusak, mungkin karena umur dan benturan dari pemilik lama |
| Slot SD card | Bersih setelah dibersihkan |
| Baterai CMOS | Bersih setelah dibersihkan |
| Port | Beberapa karat ringan. Yang paling parah cuma port VGA |

## Yang Belum Dibuka

- **Socket HDD dan HDD-nya sendiri.** Posisinya ambigu, jadi belum kubuka
- Penutup flexible layar yang berdebu (belum dicabut)

**Target berikutnya:** buka socket HDD dan HDD-nya.
