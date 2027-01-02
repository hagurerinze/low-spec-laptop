# Debian: Login Screen, Conky Battery, Disk and Theme Notes

## 1. Login panel (LightDM GTK Greeter)

Goal: `Hagure` on the left, date and time in the center, icons on the right.

File: `/etc/lightdm/lightdm-gtk-greeter.conf`

```ini
[greeter]
indicators = ~host;~spacer;~clock;~spacer;~session;~a11y;~power
clock-format = %a, %d %b %Y  %H:%M
panel-position = bottom
theme-name = Adwaita-dark
hide-user-image = false
position = 60,start 60,start
```

`~host` shows the hostname. To change it:

```bash
sudo hostnamectl set-hostname Hagure
sudo nano /etc/hosts   # change the name on the 127.0.1.1 line
```

## 2. Login picture (AccountsService)

Make the picture square, then set it:

```bash
sudo apt install imagemagick accountsservice
cd ~/Pictures
convert "Moonlit Fox Girl with Milk Tea.png" -resize 256x256^ -gravity center -extent 256x256 avatar.png
sudo busctl call org.freedesktop.Accounts /org/freedesktop/Accounts/User$(id -u hagure) org.freedesktop.Accounts.User SetIconFile s /home/hagure/Pictures/avatar.png
```

## 3. Conky battery

Add inside `conky.text`:

```
BATTERY${goto 112}${battery_short BAT0}
```

- `C` = charging, `D` = discharging, `F` = full, `U` = unknown
- An empty line adds space.
- Check the battery name with `ls /sys/class/power_supply/`.

## 4. Rofi and `.desktop` files (draft, not tested yet)

- Put the file in `~/.local/share/applications/`.
- `Terminal=true` runs the app inside a terminal.
- Set the terminal in `~/.config/rofi/config.rasi`:

```
configuration {
    terminal: "xterm";
}
```

## 5. More free space on /home (tune2fs)

My `/home` is `/dev/sda8` (ext4). Check yours with `findmnt /home`.

```bash
sudo tune2fs -m 1 /dev/sda8
```

Reserved blocks: 5% to 1%. Free space is now 53G (about 3.8 GiB more).

## 6. Theme stuck on Arc-Dark

Problem: the config files say `Graphite-Dark`, but apps show Arc-Dark.

Check:

```bash
echo $GTK_THEME
```

Cause: line 5 of `~/.config/bspwm-sample/bspwmrc`:

```bash
export GTK_THEME=Arc-Dark
```

`GTK_THEME` overrides the other theme settings.

Fix:

```bash
sed -i '5{/GTK_THEME/d}' ~/.config/bspwm-sample/bspwmrc
```

Then log out and log in.
