# btrfs vs ext4

Catatan perbandingan dua filesystem Linux: **ext4** (klasik, sederhana) dan **btrfs** (modern, banyak fitur).

---

## 1. Ringkasan singkat

| Aspek | ext4 | btrfs |
|---|---|---|
| Filosofi | Sederhana, stabil, teruji | Modern, kaya fitur |
| Cara tulis | Journaling | Copy-on-Write (CoW) |
| Snapshot | Tidak ada | Ada |
| Kompresi | Tidak ada | Ada (zstd, lzo, zlib) |
| Checksum data | Tidak ada (hanya metadata journal) | Ada (data dan metadata) |
| RAID bawaan | Tidak ada | Ada (RAID0/1/10 aman, RAID5/6 bermasalah) |
| Beban RAM/CPU | Ringan | Lebih berat |
| Alat perbaikan | `fsck` matang | `btrfs check` lebih rumit dan berisiko |
| Umur | Sejak 2008 (turunan ext2/ext3) | Sejak 2009 (masuk kernel 2.6.29) |

---

## 2. Fitur btrfs yang tidak ada di ext4

- **Snapshot**: foto kondisi sistem dalam hitungan detik. Bisa rollback setelah update yang bermasalah.
- **Subvolume**: seperti "partisi virtual" dalam satu filesystem.
- **Kompresi transparan**: hemat ruang disk. Di disk yang lambat kadang malah lebih cepat.
- **Checksum**: kalau data rusak diam-diam (*bit rot*), btrfs bisa tahu. ext4 tidak.
- **send/receive**: backup inkremental antar disk.
- **Scrub**: memeriksa seluruh data terhadap checksum.

---

## 3. Performa dan resource

- ext4 umumnya lebih ringan dan lebih cepat untuk pemakaian sehari-hari.
- btrfs punya overhead karena CoW dan checksum.
- Di **HDD**, btrfs cenderung lebih lambat karena fragmentasi akibat CoW. Di **SSD** selisihnya kecil.
- File besar yang sering ditulis ulang (database, image VM) sebaiknya diberi `nodatacow` di btrfs.
- Kompresi zstd menghemat ruang tapi memakai CPU.

---

## 4. Sisi kelam btrfs (sejarah masalah)

btrfs punya reputasi yang kurang bagus, sebagian besar berasal dari masa-masa awalnya. Sebagian sudah diperbaiki, sebagian masih jadi peringatan.

### 4.1 Lama berstatus "eksperimental"
- btrfs dikembangkan sejak 2007 (awalnya di Oracle) dan masuk kernel Linux tahun 2009.
- Format disknya baru dianggap stabil sekitar tahun 2013. Sebelum itu banyak orang memakainya dan mengalami bug.

### 4.2 Kehabisan ruang padahal masih ada sisa (ENOSPC)
- Masalah klasik: disk dilaporkan penuh, padahal `df` menunjukkan masih ada ruang kosong.
- Penyebabnya: btrfs mengalokasikan ruang dalam "chunk" terpisah untuk data dan metadata. Kalau chunk metadata habis, filesystem bisa berhenti menulis.
- Solusinya biasanya `btrfs balance`, tapi untuk pengguna awam ini membingungkan dan merepotkan.

### 4.3 RAID5/RAID6 tidak aman
- Mode RAID5/6 punya masalah **write hole**: kalau listrik mati saat menulis, data parity bisa rusak.
- Dokumentasi resmi btrfs masih memberi peringatan untuk RAID5/6. Jangan dipakai untuk data penting.
- RAID0/1/10 di btrfs tidak punya masalah ini.

### 4.4 Red Hat meninggalkan btrfs
- Red Hat menandai btrfs sebagai *deprecated* di RHEL 7.4 (2017) dan menghapusnya di RHEL 8 (2019).
- Red Hat memilih XFS sebagai gantinya. Ini pukulan besar untuk reputasi btrfs di dunia enterprise.
- Sebagai pembanding: SUSE memakai btrfs sebagai default, Fedora menjadikannya default desktop sejak Fedora 33 (2020), dan Meta/Facebook memakainya secara luas.

### 4.5 Korupsi setelah mati listrik atau disk bermasalah
- Karena CoW, btrfs sangat bergantung pada disk yang jujur soal perintah *flush*.
- Di disk dengan firmware buruk atau disk yang sekarat, tree btrfs bisa rusak dan muncul error seperti `parent transid verify failed`.
- Kalau sudah rusak parah, pemulihannya jauh lebih sulit daripada ext4. Perintah `btrfs check --repair` dianggap **jalan terakhir** karena bisa memperburuk keadaan.
- Praktik aman: selalu punya backup, jangan hanya mengandalkan snapshot (snapshot ada di disk yang sama, jadi ikut hilang kalau disk rusak).

### 4.6 Fitur yang dulu bermasalah
- **Quota (qgroups)** pernah sangat memperlambat sistem, terutama saat banyak snapshot.
- Banyak snapshot + banyak subvolume bisa memperlambat operasi tertentu (balance, delete).

### 4.7 Catatan adil
- Banyak masalah di atas sudah jauh membaik di kernel baru. Untuk pemakaian umum (single disk, tanpa RAID5/6), btrfs modern sudah cukup stabil.
- Tapi reputasi "kurang bisa dipercaya" melekat karena kasus-kasus lama dan karena pemulihannya sulit kalau benar-benar rusak.

---

## 5. Sisi kelam ext4 (supaya adil)

- Tidak ada checksum data: data korup tidak ketahuan.
- Tidak ada snapshot atau kompresi bawaan.
- Batas ukuran dan fitur lebih terbatas dibanding filesystem modern.
- Kelebihannya justru: usia panjang, perilaku mudah ditebak, dan `fsck` yang matang.

---

## 6. Kapan pilih yang mana

**Pilih ext4 jika:**
- Perangkat spesifikasi rendah (RAM kecil, CPU lemah).
- Memakai HDD, terutama HDD tua.
- Ingin yang paling sederhana dan minim perawatan.
- Listrik sering mati dan ingin filesystem yang pemulihannya paling mudah.

**Pilih btrfs jika:**
- Memakai SSD dan RAM cukup.
- Butuh snapshot dan rollback (misalnya sebelum update besar).
- Ingin kompresi untuk menghemat ruang.
- Siap rutin membuat backup ke disk lain.

---

## 7. Kesimpulan

- **ext4** = sederhana, ringan, stabil, mudah dipulihkan.
- **btrfs** = fitur jauh lebih banyak, tapi lebih berat dan pemulihannya lebih rumit. Riwayatnya cukup kelam (ENOSPC, RAID5/6, ditinggalkan Red Hat).
- Jaraknya ada di **fitur dan filosofi**, bukan di kecepatan mentah.
- Untuk perangkat low-spec, ext4 hampir selalu pilihan yang lebih aman.
