# Catatan Sesi: Conky Kiri Bawah + App Finder (rofi / dmenu)

Desktop: bspwm + polybar (di sisi kanan), resolusi 1366x768.
Wallpaper: ungu lavender dengan aksen pink.

## 1. Ide posisi conky

Area aman supaya tidak menutupi karakter di wallpaper:

- Pojok kiri atas (ada doodle kucing dan hati): cocok untuk widget kecil.
- Kiri bawah (area selimut ungu gelap): cocok untuk info mendatar.
- Hindari tengah dan kanan karena wajah dan ekor karakter ramai.

Jam tidak dimasukkan karena sudah ada di polybar.

Palet warna yang dipakai:

| Nama | Kode | Fungsi |
|------|------|--------|
| default_color | `c8b8ff` | teks biasa (lavender) |
| color1 | `ff7eb6` | label (pink) |
| color2 | `8a7bd4` | garis dan aksen (ungu) |

## 2. Nama interface jaringan

Nama yang benar adalah `wlp...` (WiFi) dan `enp...` (kabel LAN), bukan `ensp` atau `wlps`.
Angkanya beda tiap laptop, misalnya `wlp3s0` atau `enp2s0`.

Cek interface yang sedang dipakai internet:

```bash
ip route get 1.1.1.1 | grep -o 'dev [^ ]*'
```

Lihat semua interface:

```bash
ip -br link
```

Lalu ganti `wlp3s0` di conky dengan nama interface sendiri.

## 3. Conky versi kiri bawah (dipilih)

Simpan di `~/.config/conky/conky.conf`:

```lua
conky.config = {
  alignment = 'bottom_left',
  gap_x = 20, gap_y = 14,
  minimum_width = 520, maximum_width = 560,
  update_interval = 2,
  double_buffer = true,
  own_window = true,
  own_window_type = 'desktop',
  own_window_transparent = true,
  own_window_hints = 'undecorated,below,sticky,skip_taskbar,skip_pager',
  draw_shades = false, draw_outline = false,
  use_xft = true,
  font = 'JetBrains Mono:size=9',
  default_color = 'c8b8ff',
  color1 = 'ff7eb6',
  color2 = '8a7bd4',
  cpu_avg_samples = 2,
  net_avg_samples = 2,
}

conky.text = [[
${color1}CPU ${color}${cpu cpu0}%${goto 105}${color1}RAM ${color}${memperc}%${goto 200}${color1}ZRAM ${color}${swapperc}%${goto 305}${color1}TMP ${color}${hwmon 0 temp 1}°C${goto 410}${color1}UP ${color}${uptime_short}
${color1}DSK ${color}${fs_used_perc /}%${goto 105}${color1}↓ ${color}${downspeedf wlp3s0}k${goto 200}${color1}↑ ${color}${upspeedf wlp3s0}k${goto 305}${color2}${time %a, %d %b}
${color2}♪ ${color}${execi 5 playerctl metadata --format '{{artist}} - {{title}}' 2>/dev/null | cut -c1-60}
]]
```

Yang perlu disesuaikan:

- `wlp3s0`: ganti dengan nama interface sendiri.
- `hwmon 0 temp 1`: cek dengan `sensors`, bisa beda tiap laptop.
- Baris `♪` butuh `playerctl` (`sudo apt install playerctl`). Kalau tidak perlu, hapus barisnya.

Jalankan untuk tes:

```bash
conky -c ~/.config/conky/conky.conf
```

Autostart di bspwm, tambahkan di `bspwmrc`:

```bash
conky -c ~/.config/conky/conky.conf &
```

Kalau teks terlalu ramai di atas wallpaper:

- Kecilkan font ke `size=8`.
- Atau tambah `own_window_argb_visual = true` dan `own_window_argb_value = 90` untuk background gelap tipis.

## 4. App finder dengan rofi

Install dan tes:

```bash
sudo apt install rofi
rofi -show drun -show-icons
```

Shortcut di `~/.config/sxhkd/sxhkdrc`:

```
super + space
    rofi -show drun -show-icons
```

Reload sxhkd:

```bash
pkill -USR1 -x sxhkd
```

Tema ungu-pink di `~/.config/rofi/config.rasi`:

```css
configuration {
  modi: "drun,run,window";
  show-icons: true;
  font: "JetBrains Mono 10";
}

* {
  bg: #1a1424ee;
  fg: #c8b8ff;
  accent: #ff7eb6;
  background-color: transparent;
  text-color: @fg;
}

window {
  width: 420px;
  background-color: @bg;
  border: 2px;
  border-color: #8a7bd4;
  border-radius: 12px;
}

inputbar { padding: 10px; }
prompt { text-color: @accent; }
listview { lines: 8; padding: 6px; }
element { padding: 6px; border-radius: 8px; }
element selected { background-color: #8a7bd466; text-color: @accent; }
```

### Mode grid 4 kolom

Tes cepat tanpa mengubah config:

```bash
rofi -show drun -show-icons -theme-str 'listview {columns: 4;}'
```

Versi lebih lengkap (grid 4x4, ikon di atas nama, mirip app drawer Android):

```bash
rofi -show drun -show-icons \
  -theme-str 'window {width: 720px;} listview {columns: 4; lines: 4;} element {orientation: vertical;} element-icon {size: 48px;} element-text {horizontal-align: 0.5;}'
```

Kalau sudah cocok, pindahkan ke `config.rasi`:

```css
window { width: 720px; }
listview { columns: 4; lines: 4; }
element { orientation: vertical; }
element-icon { size: 48px; }
element-text { horizontal-align: 0.5; }
```

## 5. dmenu (alternatif ringan)

dmenu versi Debian (`suckless-tools`) bisa dicustom lewat argumen, tapi terbatas:
hanya warna, font, posisi, dan jumlah baris. Tidak ada ikon, border radius, atau grid.

```bash
dmenu_run -fn 'JetBrains Mono:size=10' \
  -nb '#1a1424' -nf '#c8b8ff' \
  -sb '#ff7eb6' -sf '#1a1424' \
  -p 'run:'
```

Arti opsi:

| Opsi | Fungsi |
|------|--------|
| `-fn` | font |
| `-nb` / `-nf` | warna latar / teks biasa |
| `-sb` / `-sf` | warna latar / teks yang dipilih |
| `-p` | teks prompt |
| `-l 10` | daftar vertikal 10 baris |
| `-b` | tampil di bawah layar |
| `-i` | pencarian tidak peka huruf besar/kecil |

Untuk bentuk yang lebih bebas, dmenu harus di-patch dan di-compile sendiri.
Kalau butuh ikon atau grid, rofi lebih praktis.

## 6. Ringkasan cepat

| Kebutuhan | Pilihan |
|-----------|---------|
| Widget info di wallpaper | conky kiri bawah |
| App finder cantik, ada ikon | rofi `drun` |
| App finder paling ringan | dmenu atau `xfce4-appfinder` |
| Mirip app drawer Android | rofi grid 4x4 |

## 7. Yang belum dicoba / masih perlu dicek

- [ ] Nama interface jaringan asli (`ip -br link`)
- [ ] Sensor suhu yang benar (`sensors`)
- [ ] Tampilan conky di kiri bawah (ukuran font dan transparansi)
- [ ] Tampilan rofi grid 4 kolom, lalu rapikan ukuran dan jarak
