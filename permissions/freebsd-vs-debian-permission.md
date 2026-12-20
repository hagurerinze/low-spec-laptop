# Permission FreeBSD vs Debian (Catatan Sesi)

Tanggal: 1 Desember 2026
Laptop: Acer Aspire (Debian + FreeBSD UFS)

## Latar belakang

Saya heran kenapa permission default di FreeBSD beda dengan Debian. Saya juga takut command `chown`/`chmod` yang saya jalankan di FreeBSD merusak permission di partisi Debian.

## Command yang saya jalankan di FreeBSD

```sh
su -
kldload ext2fs
mkdir -p /mnt/linux
mount -t ext2fs /dev/ada0p2 /mnt/linux
# copy file dari Debian ke FreeBSD, lalu umount

chown -R $USER /home/hagure/Desktop
chmod -R u+w /home/hagure/Desktop
find /home/hagure/Desktop -type d -exec chmod 755 {} \;
find /home/hagure/Desktop -type f -exec chmod 644 {} \;
```

## Temuan

### 1. Umask

| | FreeBSD | Debian |
|---|---|---|
| umask | 022 | 002 (karena User Private Group) |
| File baru | 644 | 664 |
| Direktori baru | 755 | 775 |
| Home user | 755 | 700 |

- Debian memakai User Private Group (`USERGROUPS_ENAB yes`). Nama user sama dengan nama group (`hagure:hagure`), jadi umask jadi 002.
- FreeBSD tidak punya fitur itu. Umask tetap 022.
- Bukti di Debian: `.cache` kebaca `drwxrwxr-x` dan ada file `-rw-rw-r--`.

### 2. Kenapa `.` dan `..` beda

- `.` = direktori yang sedang dibuka (home kalau di `~`).
- `..` = direktori induknya (`/home`).
- Ini dua direktori berbeda, jadi wajar kalau permission dan owner-nya beda.

| Lokasi | `.` | `..` |
|---|---|---|
| FreeBSD home | `/home/hagure` 755 | `/home` (root wheel) 755 |
| FreeBSD Desktop | Desktop 755 | home 755 |
| Debian home | `/home/hagure` 700 | `/home` (root root) 755 |
| Debian Desktop | Desktop 755 | home 700 |

Group `wheel` (FreeBSD) dan `root` (Debian) hanya beda nama group admin bawaan.

### 3. Apakah 755 di home FreeBSD itu bawaan atau hasil ubahan saya?

Hasil pengecekan:

- History `chmod` di user dan root (sh) bersih. Hanya ada `chmod`/`find` ke `/home/hagure/Desktop`.
- History fish (user dan root) kosong untuk `chmod`.
- `/etc/pw.conf` tidak ada, jadi tidak ada aturan khusus.
- Tes user baru:

```sh
su -
pw useradd tes -m
ls -ld /home/tes      # hasil: drwxr-xr-x (755)
pw userdel tes -r
```

Home user baru juga 755. Jadi **755 adalah default FreeBSD**, bukan hasil ubahan saya.

Catatan: `stat` di home tidak bisa jadi bukti, karena waktunya ikut berubah setiap isi home berubah (misalnya `.Xauthority`, history).

## Kesimpulan: apakah ada yang rusak?

- **Partisi Debian aman.** Semua command menunjuk ke `/home/hagure/Desktop` di FreeBSD, bukan `/mnt/linux`. Bukti: file `brave-*` di Desktop Debian masih `-rwxr-xr-x` dan owner masih `hagure hagure`.
- **Owner Desktop FreeBSD benar** (`hagure hagure`).
- **User `tes` sudah dihapus** beserta home-nya.

## Catatan penting

- `chmod 644` ke semua file di Desktop menghapus bit executable (`x`). Kalau ada script yang tidak jalan:

```sh
chmod +x namafile
```

- `mount -t ext2fs ...` itu mount read-write. Kalau hanya mau copy, lebih aman:

```sh
mount -r -t ext2fs /dev/ada0p2 /mnt/linux
```

- Cek partisi sudah ter-unmount:

```sh
mount | grep linux
```

- Kalau mau home FreeBSD seketat Debian (opsional):

```sh
chmod 700 ~
```

## Kesalahan kecil yang terjadi saat sesi

- `grep -i -homemode ...` salah ketik (ada `-` di depan `homemode`), jadi muncul `Invalid argument`. Yang benar: `grep -i homemode namafile`.
- `/usr/home` tidak ada di laptop ini. `/home` adalah direktori asli, jadi pakai `ls -ld /home/*`.
- `man pw.conf` hanya menampilkan deskripsi `homemode`, angka defaultnya tidak muncul. Karena itu dipakai tes user `tes`.
