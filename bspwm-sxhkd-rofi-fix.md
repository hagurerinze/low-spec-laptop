# Fix: rofi tidak muncul setelah login (bspwm + sxhkd)

## Masalah
`Super + Space` (rofi) tidak jalan setelah login, sedangkan shortcut lain normal.
Rofi baru bisa dipanggil setelah sxhkd di-reload dengan `pkill -USR1 -x sxhkd`.

## Baris lama
```sh
pgrep -x sxhkd > /dev/null || sxhkd &
```
Sintaksnya benar, tapi kalau sxhkd sudah jalan, baris ini tidak melakukan apa-apa (config tidak dibaca ulang).

## Solusi (di `~/.config/bspwm/bspwmrc`)
```sh
if pgrep -x sxhkd > /dev/null; then
    pkill -USR1 -x sxhkd   # sudah jalan: reload config
else
    sxhkd &                # belum jalan: start
fi

(sleep 8; pkill -USR1 -x sxhkd) &   # reload lagi 8 detik setelah start
```

## Tambahan: cegah conky dobel saat bspwm di-restart
Taruh di atas baris-baris conky:
```sh
pkill -x conky; sleep 1
```

## Hasil
Semua sudah jalan dengan `sleep 8`.

## Catatan
- Penyebab pastinya belum dipastikan. Dugaan: tombol gagal di-*grab* waktu login (masih dipegang program lain, atau keymap berubah setelah sxhkd start).
- `sleep 8` adalah cara mengakali (workaround). Tunggu sekitar 8 detik setelah desktop muncul sebelum pakai rofi.

## Perintah cek
```sh
pgrep -af sxhkd
grep -B2 -A2 rofi ~/.config/sxhkd/sxhkdrc
```
