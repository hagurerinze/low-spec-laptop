# OS yang Dikenal Stabil: Debian, FreeBSD, RHEL, SLES, dan Turunannya

Catatan ini merangkum perbandingan OS yang sering diberi label "stabil".

## 1. Apa arti "stabil"?

Stabil berarti **tidak berubah-ubah dan jarang rusak**. Bukan berarti paling baru atau paling cepat. Biasanya paket dibekukan setelah rilis, dan update setelahnya hanya perbaikan bug dan patch keamanan.

Kalau butuh software terbaru, stabilitas biasanya harus dikorbankan sedikit.

## 2. Debian dan FreeBSD

### Debian
- Rilis *stable* keluar setelah fase testing yang panjang.
- Setelah rilis, versi paket dibekukan.
- Paketnya sering terasa "lama". Ini harga dari stabilitasnya.
- Jadi dasar banyak distro lain (Ubuntu, Mint, dll.).

### FreeBSD
- Bukan distro Linux, tapi satu sistem utuh: kernel, userland, dan tools dasar dirilis bersama.
- Dokumentasi (Handbook) rapi dan perubahan di sistem dasar dilakukan hati-hati.
- Aplikasi dipisah lewat ports/pkg, jadi sistem dasar tetap tenang walau aplikasi sering diupdate.
- Kuat di jaringan, storage (ZFS), dan server.

## 3. Yang juga sering dilabeli stabil

- RHEL dan turunannya (Rocky, AlmaLinux)
- Ubuntu LTS
- OpenBSD dan NetBSD
- SLES

## 4. Apa itu RHEL dan SLES?

**RHEL** (Red Hat Enterprise Linux)
- Distro Linux berbayar buatan Red Hat (sekarang di bawah IBM).
- Dipakai di perusahaan besar, bank, dan server kantor.
- Yang dibayar adalah dukungan resmi dan garansi update sekitar 10 tahun.
- Turunan gratisnya: Rocky Linux dan AlmaLinux.

**SLES** (SUSE Linux Enterprise Server)
- Konsepnya mirip RHEL, tapi buatan SUSE (Jerman).
- Versi komunitas gratisnya: openSUSE.
- Banyak dipakai di server perusahaan, terutama di Eropa dan lingkungan SAP.

## 5. Bisa pakai paket baru di OS stabil?

Bisa. Yang dibekukan hanya inti sistem (kernel, library dasar). Aplikasi bisa disegarkan lewat jalur lain.

| OS | Cara dapat paket baru |
|---|---|
| Debian | Repo *backports*, Flatpak, AppImage, compile sendiri, atau naik ke testing/unstable |
| FreeBSD | pkg/ports (branch *latest*), aplikasi relatif baru dan terus diupdate |
| RHEL / SLES | Repo tambahan seperti EPEL, atau container |

Risikonya kecil selama jalur tambahan tidak mengubah library dasar sistem.

## 6. Perbandingan Debian, RHEL, SLES

| | Debian | RHEL | SLES |
|---|---|---|---|
| Pembuat | Komunitas sukarelawan | Red Hat | SUSE |
| Biaya | Gratis | Berbayar (langganan) | Berbayar (langganan) |
| Dukungan resmi | Tanpa kontrak, andalkan komunitas | Sampai sekitar 10 tahun per versi | Sangat panjang juga |
| Siklus rilis | Stable sekitar tiap 2 tahun, dukungan sekitar 5 tahun (dengan LTS) | Rilis besar sekitar tiap 3 tahun | Rilis besar tiap beberapa tahun |
| Paket manager | apt (.deb) | dnf/yum (.rpm) | zypper (.rpm) |
| Versi gratis setara | Debian sendiri | Rocky, AlmaLinux | openSUSE Leap |
| Pemakaian | Server, desktop, dasar banyak distro | Perusahaan, bank, cloud | Perusahaan, SAP, server Eropa |
| Sertifikasi vendor | Tidak ada resmi | Banyak | Banyak, terutama SAP |

Perbedaan yang paling terasa:
- **Format paket:** Debian pakai `.deb`, RHEL dan SLES sama-sama `.rpm` tapi tool-nya beda.
- **Filosofi:** Debian mengutamakan kebebasan software dan komunitas. RHEL dan SLES mengutamakan kontrak, sertifikasi, dan jaminan perusahaan.
- **Kekhasan:** SLES punya YaST dan Btrfs dengan snapshot. RHEL punya ekosistem enterprise terbesar, jadi paling banyak dicari kerjanya.

## 7. Turunan vs Debian

| | Debian | Rocky / AlmaLinux | openSUSE Leap |
|---|---|---|---|
| Asal | Proyek komunitas mandiri | Rebuild RHEL oleh komunitas/yayasan | Proyek komunitas, berbagi basis dengan SLES |
| Biaya | Gratis | Gratis | Gratis |
| Paket manager | apt (.deb) | dnf (.rpm) | zypper (.rpm) |
| Dukungan per versi | Sekitar 5 tahun (dengan LTS) | Sekitar 10 tahun, mengikuti RHEL | Lebih pendek, beberapa tahun per rilis |
| Jumlah paket | Sangat banyak | Lebih sedikit, perlu EPEL | Cukup banyak |
| Cocok untuk | Server dan desktop | Server rasa RHEL tanpa bayar | Desktop dan server, suka tool GUI |

Catatan:
- **Rocky** berusaha sangat identik dengan RHEL. **AlmaLinux** sejak 2023 lebih longgar (kompatibel, tidak selalu persis sama).
- **openSUSE** punya YaST (konfigurasi GUI) dan Btrfs snapshot untuk rollback. Ada juga **Tumbleweed**, versi rolling yang selalu terbaru.
- **CentOS** yang dulu populer sekarang jadi *CentOS Stream*, yaitu versi pratinjau RHEL yang terus bergerak, bukan pengganti stabil. Pengguna lama biasanya pindah ke Rocky atau Alma.

## 8. Kesimpulan kasar

- Server jangka panjang dengan suasana RHEL: **Rocky / AlmaLinux**
- Desktop atau server dengan snapshot dan tool GUI: **openSUSE**
- Serba bisa, paket banyak, ringan, cocok hardware lama: **Debian**
- Sistem dasar tenang plus aplikasi segar: **FreeBSD**

Untuk belajar, Debian paling praktis. Rocky atau openSUSE cukup dicoba di mesin virtual supaya kenal bedanya `dnf` dan `zypper`.
