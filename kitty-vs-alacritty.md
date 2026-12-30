# Kitty vs Alacritty

Kitty dan Alacritty sama-sama terminal emulator modern yang memakai akselerasi GPU (OpenGL), jadi teks dan scroll terasa cepat.

## Alacritty

- Fokus: simpel dan secepat mungkin.
- Ditulis dengan Rust.
- Konfigurasi lewat satu file TOML: `~/.config/alacritty/alacritty.toml`.
- Tidak ada tab, split, atau scrollback yang canggih. Fitur itu diserahkan ke tool lain (tmux, atau window manager seperti bspwm).
- Ringan, dependensi sedikit.

## Kitty

- Fokus: fitur lengkap tapi tetap cepat.
- Ditulis dengan C dan Python.
- Konfigurasi lewat `~/.config/kitty/kitty.conf`.
- Sudah punya tab, split/layout window, remote control, dan "kittens" (ekstensi kecil, misalnya diff, ganti tema, input unicode).
- Bisa menampilkan gambar langsung di terminal (kitty graphics protocol), cocok untuk file manager seperti ranger atau yazi.
- Mendukung ligature font dan rendering font yang lebih bagus.

## Perbandingan singkat

| | Alacritty | Kitty |
|---|---|---|
| Filosofi | Minimalis | Fitur lengkap |
| Tab / split | Tidak ada | Ada |
| Gambar di terminal | Tidak | Ya |
| Ligature font | Tidak | Ya |
| Pemakaian RAM | Lebih kecil | Sedikit lebih besar |
| Konfigurasi | TOML | Teks biasa (`kitty.conf`) |

## Mana yang cocok?

- Di laptop spek rendah dengan bspwm (window manager sudah mengatur window sendiri), **Alacritty** biasanya lebih pas: ringan dan tidak bentrok fitur.
- Pilih **Kitty** kalau mau tab/split dan gambar di terminal tanpa tmux.

## Catatan penting

Keduanya butuh OpenGL. Di GPU Intel yang sangat lama atau tanpa driver bagus, bisa error atau lambat. Cek dulu apakah OpenGL jalan normal di laptop sebelum memilih.
