# Catatan Sesi: Install Linux Mint di Laptop Owner (BIOS/MBR + HDD Bermasalah)

Sesi dadakan membantu install Linux Mint di laptop orang lain. Ternyata ada dua masalah berlapis: salah paham mode boot (BIOS vs UEFI) dan HDD yang kondisinya memburuk.

## 1. Perangkat

| Item | Keterangan |
|---|---|
| Laptop | Advan Soulmate (G4i-35132T) |
| CPU | Intel Core i3 350 (generasi pertama, sekitar 2010) |
| Firmware | Phoenix SecureCore Setup Utility (BIOS Legacy) |
| Storage | HDD 320 GB |
| SATA mode | AHCI (sudah dari awal) |
| Media install | Ventoy + ISO Linux Mint |

## 2. Masalah 1: Install gagal di ESP

**Gejala:** Installer Mint gagal di tahap ESP, padahal partisi sudah terbentuk.

**Diagnosis:**
```
[ -d /sys/firmware/efi ] && echo UEFI || echo BIOS
```
Hasilnya `BIOS`. Jadi laptop ini mode Legacy. Installer mencoba membuat ESP (hanya dibutuhkan UEFI), sehingga gagal berulang.

**Konfirmasi di BIOS:** menu Advanced, `Legacy OS Boot: [Enabled]`. Teks bantuan BIOS: Enabled = coba Legacy OS Boot saja. Pengaturan ini dibiarkan, tidak diubah.

**Hal yang sempat membingungkan:**
- Menu Ventoy dan menu Mint ("compatibility mode") dibiarkan default. Compatibility mode di menu Mint hanya soal grafis, bukan BIOS/UEFI.
- Mode BIOS vs UEFI ditentukan dari cara USB di-boot (entri USB tanpa tulisan "UEFI" = Legacy).
- QuickBoot, DVMT, dan Graphics Memory tidak berhubungan dengan masalah ini.

**Solusi yang benar:**
1. Boot USB dalam mode Legacy.
2. Hapus partisi lama (termasuk sisa ESP), setelah owner setuju datanya dihapus.
3. Buat tabel partisi baru **MBR (msdos)**, bisa lewat `sudo parted /dev/sda mklabel msdos`.
4. Partisi `/` ext4 (swap opsional), **tanpa ESP**.
5. Bootloader dipasang ke disk (`/dev/sda`), bukan ke partisi.

## 3. Konsep: BIOS vs UEFI, ESP, MBR vs GPT

- **BIOS (Legacy):** membaca 512 byte pertama disk (MBR) yang berisi kode bootloader. Cocok dengan tabel partisi MBR. Tidak butuh ESP.
- **UEFI:** mencari partisi **ESP** (FAT32) dan menjalankan file `.efi` di dalamnya. Cocok dengan GPT. Butuh ESP.
- **Reliabilitas:** UEFI/GPT lebih modern (salinan header GPT di akhir disk, boot lebih cepat, disk >2 TB). Tetapi di laptop lama yang hanya BIOS, Legacy/MBR justru paling aman dan sederhana. Memaksa UEFI di hardware seperti ini lebih rawan masalah.
- Kalau `Legacy OS Boot` di-Disabled, BIOS mencoba EFI dulu baru Legacy. Risikonya Ventoy dan live Mint ikut mode UEFI sehingga installer minta ESP lagi.

## 4. Masalah 2: HDD bermasalah

### Kondisi SMART HDD owner (320 GB)

| Waktu | Reallocated (5) | Pending (197) |
|---|---|---|
| Awal (sebelum install) | 77 | 8 |
| Setelah sekitar 3-4 kali percobaan install | 77 | 10 |

- `dmesg` mencatat **97 I/O error**.
- Install macet di tahap multimedia codecs. Penyebab paling mungkin bukan internet, tetapi disk yang retry baca/tulis di sektor bermasalah.
- Percobaan install berulang memaksa disk menyentuh area yang sama sehingga ikut memicu sektor pending baru.

### Keputusan
Install **dihentikan** (disetujui owner juga untuk melindungi disk). Owner sudah diberi tahu.

### Status HDD: belum bisa dipastikan
- Belum bisa dipastikan apakah HDD ini akan mati atau bisa stabil.
- Pending yang naik dan 97 I/O error menunjukkan kerusakan **masih aktif**, bukan sudah berhenti.
- Dugaan: HDD ini generasi lebih lama dibanding milik sendiri (Laptop 1). Ini baru dugaan dan belum diverifikasi. Bisa dicek lewat `Power_On_Hours` dan model/tahun di `smartctl -a`.

## 5. Perbandingan dengan HDD Laptop 1 milik sendiri

| | HDD owner | HDD Laptop 1 |
|---|---|---|
| Reallocated | 77 | 1160 |
| Pending | 8 lalu 10 (naik) | 0 |
| I/O error | 97 | tidak ada |
| Tren | masih memburuk | stabil |

**Penjelasan:** angka Reallocated bukan ukuran kekuatan disk, tetapi riwayat kerusakan yang sudah ditambal. Yang menentukan adalah apakah kerusakan masih berlanjut.

- 1160 yang stabil dengan Pending 0 = luka lama yang sudah menutup.
- 77 dengan Pending naik = luka yang masih terbuka, jadi lebih berbahaya meski angkanya kecil.
- "Stabil" bukan jaminan. Disk Laptop 1 tetap perlu dipantau (atribut 5, 197, 198) dan datanya dibackup.

## 6. Rekomendasi untuk owner

1. Jangan install ulang atau menulis apa pun lagi ke disk itu.
2. Kalau ada data penting, selamatkan dengan `ddrescue` ke disk lain (bukan copy biasa).
3. Ganti disk: SSD SATA 2.5" 120-240 GB cocok untuk laptop ini dan akan terasa jauh lebih cepat.
4. Kalau tetap memakai disk lama: risiko mati/corrupt kapan saja, jangan simpan data penting di situ.
5. Opsi sementara: live USB, atau Mint di flash drive persistent sampai disk diganti.
6. Setelah disk baru terpasang, ulangi langkah yang sama: Legacy, MBR, tanpa ESP.

## 7. Perintah yang dipakai

```bash
# Cek mode boot
[ -d /sys/firmware/efi ] && echo UEFI || echo BIOS

# Info disk dan partisi
lsblk -f
sudo parted -l

# SMART
sudo smartctl -a /dev/sda
sudo smartctl -A /dev/sda
sudo smartctl -t short /dev/sda
sudo smartctl -t long /dev/sda

# Cek error disk di log
sudo dmesg | grep -i -E "I/O error|failed command|exception Emask|UNC|medium error" | tail -20
sudo dmesg | grep -c "I/O error"

# Simpan log (jangan ke HDD yang rusak)
sudo dmesg > /tmp/a.txt
sudo smartctl -a /dev/sda > /tmp/smart.txt
cp /tmp/a.txt /tmp/smart.txt /media/mint/NAMA_DRIVE/
```

## 8. Pelajaran

- Cek mode boot dulu (BIOS atau UEFI) sebelum mengutak-atik partisi.
- Cek SMART **sebelum** install di laptop orang, bukan sesudah gagal berkali-kali.
- Catat angka awal sebagai pembanding, lalu pantau perubahannya.
- Kalau Pending naik dan I/O error banyak, berhenti. Percobaan lanjutan hanya memperburuk disk.
- Log di live USB hilang saat restart, simpan ke flash drive. Saat menyalin, perhatikan nama path (underscore dan spasi).
