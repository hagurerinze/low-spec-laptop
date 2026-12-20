# Live Wallpaper AI di bspwm: dari Google Flow sampai xwinwrap + mpv

Tanggal sesi: 12 Desember 2026
Sistem: Debian, bspwm, tint2, picom (glx), dua conky, layar 1366x768

## Ringkasan

Tujuan sesi ini: membuat live wallpaper dari video hasil AI yang gratis dan tanpa watermark, lalu memasangnya di bspwm tanpa mengganggu conky, tint2, dan alt+tab.

Hasil akhir:

- Video dibuat di **Google Flow** (paket gratis, tanpa watermark yang terlihat).
- Video diputar dengan **mpv** di dalam **xwinwrap** (jendela bertipe desktop).
- Ada dua script: versi ping-pong (maju lalu mundur) dan versi loop asli. Ganti versi lewat `bspwmrc`.

## 1. Mencari AI gratis tanpa watermark

Hampir semua AI video gratis menukar sesuatu: watermark, batas kredit harian, atau resolusi rendah. Hasil pengecekan (Desember 2026, bisa berubah):

| Tool | Hasil | Alasan |
|---|---|---|
| ImagineArt | Tidak bisa dipakai | Setelah login langsung diminta upgrade kredit (hasil tes sendiri) |
| PixVerse | Dicoret | Bebas watermark ditandai sebagai fitur paket berbayar di halaman langganannya |
| Runway | Dicoret | 125 kredit sekali pakai, video gratis ada watermark |
| Dreamina | Dicoret | Paket Basic gratis tidak termasuk penghapusan watermark |
| Pika | Dicoret | Paket gratis 0 kredit per bulan, harus beli paket kredit |
| Google Flow | Lolos | Lihat bagian 1.2 |

### 1.1 Salah paham soal ImagineArt

Awalnya ImagineArt dikira punya free tier yang bisa dipakai tanpa watermark. Itu keliru, dan penyebabnya jelas:

- Klaim "tanpa watermark di semua paket, termasuk gratis" berasal dari halaman dan blog ImagineArt sendiri.
- Dokumentasinya menyebut 100 kredit gratis per hari, tapi satu halaman bantuan lain menyebut 50. Angkanya tidak konsisten.
- Sumber lain bertentangan: ada review yang menyebut watermark terlihat di paket gratis, dan ada yang menyebut ekspor tanpa watermark butuh paket berbayar.
- Hasil tes langsung: baru login dan belum melakukan apa pun, sudah diminta upgrade kredit.

Kenapa akunnya diminta upgrade tidak diketahui pasti (bisa karena wilayah, kebijakan baru, atau hal lain). Kesimpulan praktisnya: klaim dari situs vendor sendiri tidak bisa dijadikan patokan sebelum dites.

Pelajaran: kalau tujuannya "gratis dan tanpa watermark", tes satu tool per satu dan lihat hasil unduhannya, jangan berhenti di halaman promosi.

### 1.2 Google Flow (yang berhasil)

Dari halaman bantuan dan halaman paket Google:

- Paket gratis: 50 kredit harian, model Veo 3.1, Text to Video, dan Frames to Video.
- Syarat: usia terverifikasi 18 tahun ke atas, browser Chromium (Chrome/Edge), dan negara yang didukung.
- Watermark: semua hasil punya watermark SynthID yang **tidak terlihat** (tidak bisa dimatikan). Watermark yang **terlihat** dikontrol lewat toggle "Visible watermarking" di menu foto profil, dan otomatis aktif hanya untuk pengguna di India, Korea Selatan, dan Vietnam.
- Kredit harian tidak menumpuk.

Langkah yang dipakai:

1. Buka Flow di Chrome, masuk dengan akun Google.
2. Pastikan "Visible watermarking" mati.
3. Pilih Frames to Video, upload gambar wallpaper.
4. Prompt gerakan kecil (rambut dan awan bergerak pelan, kamera diam).
5. Cek biaya kredit sebelum generate, lalu unduh.

Hasil tes: bagus dan tanpa watermark yang terlihat.

## 2. Menyiapkan video

### 2.1 Dependency

```bash
sudo apt install ffmpeg mpv vainfo
sudo apt install i965-va-driver   # untuk Intel lama; Intel baru: intel-media-va-driver
vainfo
```

### 2.2 Cek video asli

```bash
ffprobe -v error -show_entries stream=codec_name,width,height,r_frame_rate,duration -of default=nw=1 NAMA_FILE.mp4
```

Hasil video Flow: H.264, 1280x720, 24 fps, durasi 4 detik, ada audio AAC.

Karena sudah 720p H.264, tidak perlu di-encode ulang. Perintah awal yang memakai `fps=30` ternyata tidak cocok (24 fps dipaksa jadi 30 fps dengan menggandakan frame). Cukup buang audio tanpa encode ulang:

```bash
ffmpeg -i NAMA_FILE.mp4 -an -c:v copy wallpaper_720p24.mp4
```

Audio sebenarnya tidak wajib dibuang, karena `--no-audio` di mpv sudah mengabaikannya.

### 2.3 Versi ping-pong (supaya terasa looping)

Video 4 detik tidak loop mulus. Solusinya memutar maju lalu mundur:

```bash
ffmpeg -i wallpaper_720p24.mp4 \
  -filter_complex "[0:v]reverse[r];[0:v][r]concat=n=2:v=1:a=0[v]" \
  -map "[v]" -c:v libx264 -preset slow -crf 18 -pix_fmt yuv420p \
  wallpaper_pingpong.mp4
```

Filter `reverse` memuat semua frame ke RAM, jadi pakai klip pendek.

### 2.4 Tes dengan mpv biasa

```bash
mpv --no-audio --hwdec=vaapi --vo=gpu --profile=fast --loop-file=inf wallpaper_720p24.mp4
```

Hasil: lancar, decode hardware (vaapi) aktif.

## 3. Memasang sebagai wallpaper di bspwm

`mpvpaper` dilewati (sepengetahuan penulis ditujukan untuk compositor Wayland, bukan X11 seperti bspwm). Pakai mpv biasa.

### 3.1 Percobaan 1: mpv sebagai jendela biasa + rule bspwm

Memakai `--x11-name=wallpaper` dan `bspc rule -a mpv:wallpaper state=floating layer=below sticky=on focus=off border=off locked=on`.

Masalah:

- Conky ikut tertutup, hanya tint2 yang terlihat. Conky dikonfigurasi `own_window_type = 'desktop'`; penjelasan paling mungkin, bspwm menaruh jendela tipe desktop di dasar tumpukan, di bawah jendela mpv walau mpv di layer `below`.
- mpv muncul di tint2, terdeteksi alt+tab, dan bisa ditutup dengan super+q.
- Kursor mouse hilang di atas jendela mpv. Perbaikan: tambah `--cursor-autohide=no`.

### 3.2 Percobaan 2: menggambar langsung ke root window

`mpv --wid=<id root window>`. Tidak ada error, tapi video tidak tampil. Penyebab yang paling mungkin: `picom` (compositor) menutupi root window. Picom tidak bisa dimatikan karena conky memakai transparansi ARGB.

### 3.3 Percobaan 3: xwinwrap (berhasil)

xwinwrap membuat jendela bertipe desktop yang tidak dikelola bspwm, jadi tidak muncul di tint2, alt+tab, dan super+q.

Pemasangan (tidak ada di apt pada laptop ini, build dari sumber):

```bash
sudo apt install git build-essential libx11-dev libxext-dev libxrender-dev
cd ~
git clone https://github.com/ujjwal96/xwinwrap.git
cd xwinwrap
make
sudo make install
which xwinwrap
```

Dua catatan penting:

- Tulis `-wid WID` dengan spasi. Bentuk `--wid=WID` gagal karena xwinwrap hanya mengganti `WID` yang berdiri sendiri sebagai satu argumen.
- Jangan pakai `-ov` dan `-fs` (setup lama). Pakai `-g 1366x768+0+0` dan `-fdt` (paksa tipe desktop).

## 4. Setup final

### 4.1 Dua script

`~/.local/bin/livewallpaper-pingpong`:

```bash
#!/bin/bash
VIDEO="$HOME/Downloads/wallpaper_pingpong.mp4"

pkill -f -- '--title=livewallpaper' 2>/dev/null

exec xwinwrap -g 1366x768+0+0 -ni -nf -un -b -s -st -sp -fdt -- \
  mpv -wid WID --title=livewallpaper --no-audio --hwdec=vaapi --vo=gpu --profile=fast \
  --loop-file=inf --no-osc --no-input-default-bindings --input-cursor=no \
  --cursor-autohide=no --osd-level=0 --panscan=1.0 "$VIDEO"
```

`~/.local/bin/livewallpaper-loop`: isinya sama, hanya `VIDEO` yang beda:

```bash
VIDEO="$HOME/Downloads/Live_wallpaper_animation_settings_33f62afe.mp4"
```

Jangan lupa `chmod +x` untuk keduanya. Setiap script mematikan wallpaper sebelumnya dulu, jadi aman untuk ganti versi kapan saja.

### 4.2 bspwmrc

Wallpaper harus dijalankan **setelah** conky supaya conky tetap di atas video:

```sh
sxhkd -c ~/.config/bspwm-sample/sxhkdrc &
tint2 -c ~/.config/bspwm-sample/tint2rc &
picom --backend glx --vsync &
conky -c ~/.config/conky/identity.conf &
conky -c ~/.config/conky/telemetry.conf &
sleep 2
~/.local/bin/livewallpaper-pingpong &
#~/.local/bin/livewallpaper-loop &
```

Ganti versi: pindahkan tanda `#` ke baris lain (hanya satu baris yang aktif). Ganti langsung tanpa login ulang: jalankan script yang diinginkan di terminal.

### 4.3 Hasil

- Video tampil di belakang, conky dan tint2 di atasnya.
- Tidak muncul di tint2, tidak ikut alt+tab, tidak bisa kena super+q.
- Setelah bspwm di-restart, tampilan tetap aman.

## 5. Pelajaran

1. Klaim "gratis dan tanpa watermark" dari situs vendor harus dites sendiri.
2. Jendela tipe `desktop` (conky) tidak bisa dikalahkan urutannya oleh jendela biasa di bspwm. Solusinya membuat wallpaper juga bertipe desktop (xwinwrap) dan menjalankannya belakangan.
3. Compositor (picom) membuat trik menggambar ke root window tidak tampil.
4. Periksa fps video asli dulu sebelum menentukan perintah ffmpeg.
5. `--wid=WID` dan `-wid WID` tidak sama untuk xwinwrap.

## 6. Perintah berguna

```bash
pkill -f -- '--title=livewallpaper'          # matikan wallpaper
~/.local/bin/livewallpaper-loop &            # ganti ke versi loop
~/.local/bin/livewallpaper-pingpong &        # ganti ke versi ping-pong
htop                                         # cek pemakaian CPU mpv
```
