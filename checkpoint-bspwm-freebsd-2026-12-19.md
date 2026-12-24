# Checkpoint: bspwm + tint2 di FreeBSD (19 Des 2026)

Laptop ketiga (Acer Aspire i3 gen 3), FreeBSD 15.1, login lewat LightDM.
Tujuan: pindah dari XFCE ke bspwm supaya RAM lebih lapang.

## Status singkat

| Bagian | Status |
|---|---|
| bspwm + sxhkd + tint2 jalan | Selesai |
| tint2 vertikal di kiri, ikon saja, nomor desktop 01-10 | Selesai |
| Rofi (Arc-Dark) dan alt-Tab | Sudah dibuat, dipakai |
| Tema gelap GTK (Arc-Dark) | Config sudah dibuat, hasil belum dikonfirmasi satu per satu |
| Monocle sebagai layout default | Perintah sudah diberikan, hasil belum dikonfirmasi |
| Ganti shell fish ke bash (`chsh`) | Perintah sudah diberikan, hasil belum dikonfirmasi |
| Conky untuk jam dan tanggal | Belum dikerjakan |
| Cek RAM dibanding XFCE | Belum dikerjakan |
| Eksperimen kompres swap (zram-like, `mdconfig`) | Masih draft |

## 1. Install paket

```sh
sudo pkg install bspwm sxhkd tint2 rofi feh picom xterm xorg-minimal xf86-input-libinput
```

**Masalah:** `kitty` menarik `linux_base-rl9` dan `linux-slang` (lapisan kompatibilitas Linux), lalu gagal dengan
`Cannot install package: kernel missing 64-bit Linux support`.
**Solusi:** jangan install kitty. Sebelum install paket baru, cek dulu dengan `sudo pkg install -n <paket>` dan lihat apakah ada baris `linux`.

Rollback sisa percobaan:
```sh
sudo sysrc -x linux_enable
sudo kldunload linux64
sudo pkg remove linux_base-rl9 linux-slang   # kalau sempat terpasang
```
`linuxkpi_video.ko` harus tetap ada (dipakai driver grafis `i915kms`).

## 2. bspwm dan sxhkd

```sh
mkdir -p ~/.config/bspwm ~/.config/sxhkd ~/.config/tint2
cp /usr/local/share/examples/bspwm/bspwmrc ~/.config/bspwm/
cp /usr/local/share/examples/bspwm/sxhkdrc ~/.config/sxhkd/
chmod +x ~/.config/bspwm/bspwmrc
```

Tambahan di akhir `bspwmrc`:
```sh
xrdb -merge ~/.Xresources
sxhkd &
tint2 &
feh --bg-fill ~/wallpaper.png &
```

Session LightDM (`/usr/local/share/xsessions/bspwm.desktop`):
```
[Desktop Entry]
Name=bspwm
Exec=bspwm
Type=Application
```

Terminal di `sxhkdrc`: `super + Return` memanggil `xterm`.

## 3. Tema gelap

Paket tema di FreeBSD namanya beda: `arc-theme` tidak ada, yang ada **`gtk-arc-themes`**.

```sh
sudo pkg install gtk-arc-themes adwaita-icon-theme lxappearance
ls /usr/local/share/themes/
```

`~/.config/gtk-3.0/settings.ini`:
```
[Settings]
gtk-theme-name=Arc-Dark
gtk-icon-theme-name=Adwaita
gtk-application-prefer-dark-theme=1
```

`~/.gtkrc-2.0`:
```
gtk-theme-name="Arc-Dark"
gtk-icon-theme-name="Adwaita"
```

GTK4: `export GTK_THEME=Arc-Dark` di `bspwmrc`. xterm gelap lewat `~/.Xresources`.

## 4. sxhkd: alt-Tab dan launcher

```
alt + {_,shift + }Tab
	bspc node -f {next,prev}.local.!hidden.window

super + space
	rofi -show drun

super + Tab
	rofi -show window
```
Reload: `pkill -USR1 -x sxhkd`.

Rofi (`~/.config/rofi/config.rasi`):
```
configuration {
    modi: "drun,run,window";
    show-icons: true;
}
@theme "Arc-Dark"
```
Catatan: komentar `/* ... */` boleh dibiarkan, tapi `timeout { }` dan `filebrowser { }` harus berada di dalam satu blok `configuration { }`.

## 5. tint2 (bagian yang paling lama)

Hasil akhir yang jalan (nilai penting di `~/.config/tint2/tint2rc`):
```
panel_items = T
panel_size = 100% 48
panel_position = center left vertical
panel_dock = 0
task_text = 0
taskbar_name = 1
```
`T` = hanya taskbar. Systray dan jam tidak ada (jam nanti pakai conky).

### Kenapa lama? Kronologi masalah

1. **`panel_dock = 1`** di config awal. Opsi ini khusus WindowMaker dan membuat posisi/ukuran panel diabaikan, jadi panel melayang di tengah. Harus `0`.
2. **Urutan `panel_size` terbalik.** Di tint2 17.0.2 untuk panel vertikal: angka pertama = **tinggi**, angka kedua = **lebar**. Jadi `100% 48`, bukan `48 100%`.
3. **`sed -i` di FreeBSD butuh `''`.** Perintah `sed -i 's/a/b/' file` gagal dengan `extra characters at the end of h command`, jadi file tidak pernah berubah. Yang benar:
   ```sh
   sed -i '' 's/^panel_size = .*/panel_size = 100% 48/' ~/.config/tint2/tint2rc
   ```
4. Perubahan `panel_dock` perlu restart penuh: `killall tint2; sleep 1; tint2 &`.
5. Beberapa perintah ditempel sekaligus, jadi error sed sempat terlewat. Lebih aman satu langkah per satu.

### Alat diagnosis yang berguna
```sh
xwininfo -name tint2 | grep -E 'Absolute|Width|Height'
xprop -name tint2 _NET_WM_STRUT_PARTIAL
pgrep -l tint2
```
Hasil benar: `X: 0`, `Y: 0`, `Width: 48`, `Height: 768`, strut kiri `48`.

### Celah di sebelah kiri terminal
Padding monitor di bspwm masih menyimpan sisa lama: `left 180` dan `bottom 30`, padahal `bspc config left_padding` terbaca 0.
Cek: `bspc query -T -m | head -c 250`
Perbaikan:
```sh
bspc config -m eDP-1 left_padding 0
bspc config -m eDP-1 bottom_padding 0
```
Asal angka 180/30 belum diketahui pasti (`grep` di `~/.config/bspwm` dan `sxhkd` kosong). Kalau muncul lagi setelah login ulang, cari sumbernya.

## 6. Nomor desktop dan layout

Nama desktop jadi angka, di `bspwmrc`:
```sh
bspc monitor -d 01 02 03 04 05 06 07 08 09 10
```
Nama desktop tampil di tint2 dengan `taskbar_name = 1`.

Monocle sebagai default (taruh setelah baris `bspc monitor -d`):
```sh
bspc query -D | xargs -I{} bspc desktop {} -l monocle
```
`super + m` (`bspc desktop -l next`) bergantian monocle dan tiled, hanya untuk desktop yang aktif.

## 7. Ganti shell ke bash

```sh
which bash
grep bash /etc/shells
chsh -s /usr/local/bin/bash
echo $SHELL
```
Alasan: di fish, `clear` hanya membersihkan layar, jadi `ctrl + a` ikut memilih teks lama. Di bash scrollback ikut bersih. Kalau masih ada sisa: `printf '\033c'` atau `reset`.
Bash sebagai login shell membaca `~/.bash_profile`; isi dengan `[ -f ~/.bashrc ] && . ~/.bashrc`.

## 8. Pelajaran

- Cek dengan `pkg install -n` sebelum install, supaya paket yang menarik `linux_base` ketahuan.
- Perintah GNU tidak selalu jalan di BSD (`sed -i`, dan lainnya). Selalu baca output error.
- Tint2 dan bspwm sendiri berperilaku sama seperti di Linux. Masalahnya ada di config dan perintah, bukan di FreeBSD.

## 9. Langkah berikutnya

1. Pastikan bash aktif setelah login ulang.
2. Pastikan semua desktop monocle dan `super + m` bekerja.
3. Conky untuk jam dan tanggal.
4. Bandingkan RAM idle bspwm dengan XFCE: `top -b | head -20`.
5. Eksperimen kompres swap (`mdconfig`) kalau RAM masih kurang.
