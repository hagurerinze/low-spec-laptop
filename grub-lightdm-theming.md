# GRUB Icons and LightDM Greeter on Debian

Notes from my theming session. Theme used: Cerydra.

## 1. GRUB icons

GRUB shows an icon when:

- the menu entry has `--class name`
- the theme has `icons/name.png`
- `theme.txt` sets an icon size

My theme already had the icons. It had no icon size, and some entries had no class.

### Backup

Keep the backup outside `/etc/grub.d`.

```bash
mkdir -p ~/grub-backup
sudo cp /usr/share/grub/themes/Cerydra/theme.txt /etc/grub.d/10_linux /etc/grub.d/30_uefi-firmware /etc/grub.d/40_custom ~/grub-backup/
```

### Add icon size

```bash
sudo sed -i '/item_icon_space/a \  icon_width = 32\n  icon_height = 32' /usr/share/grub/themes/Cerydra/theme.txt
```

### Add classes

Run each command only once.

```bash
sudo sed -i '/gettext_printf "Advanced options for/ s/\\\$menuentry_id_option/--class edit &/' /etc/grub.d/10_linux
sudo sed -i "/'uefi-firmware'/ s/\\\\\$menuentry_id_option/--class efi &/" /etc/grub.d/30_uefi-firmware
sudo sed -i "s/'Shutdown' {/'Shutdown' --class shutdown {/; s/'Reboot' {/'Reboot' --class restart {/" /etc/grub.d/40_custom
sudo update-grub
```

| Entry | Class |
|---|---|
| Debian | `debian` |
| Advanced options | `edit` |
| Windows | `windows` |
| UEFI Firmware | `efi` |
| Shutdown | `shutdown` |
| Reboot | `restart` |

## 2. Change greeter: Slick to GTK

I wanted the panel at the bottom. As far as I know, Slick Greeter cannot do this.

```bash
sudo apt install lightdm-gtk-greeter
sudo mkdir -p /etc/lightdm/lightdm.conf.d
echo -e "[Seat:*]\ngreeter-session=lightdm-gtk-greeter" | sudo tee /etc/lightdm/lightdm.conf.d/99-greeter.conf
printf "[greeter]\npanel-position=bottom\n" | sudo tee -a /etc/lightdm/lightdm-gtk-greeter.conf
```

**Problem:** line 105 in `/etc/lightdm/lightdm.conf` still forced Slick Greeter. This file wins over `lightdm.conf.d`.

```bash
grep -n "^greeter-session" /etc/lightdm/lightdm.conf
sudo sed -i '105s/^greeter-session=slick-greeter/#&/' /etc/lightdm/lightdm.conf
sudo reboot
```

Your line number may be different.

## 3. Greeter background

```bash
sudo mkdir -p /usr/share/backgrounds
sudo cp "/home/hagure/Pictures/Dark Mode Fox-Eared Catgirl Dreamscape.png" /usr/share/backgrounds/greeter.png
sudo chmod 644 /usr/share/backgrounds/greeter.png
sudo sed -i '/^panel-position=bottom/a background=/usr/share/backgrounds/greeter.png\nuser-background=false' /etc/lightdm/lightdm-gtk-greeter.conf
```

### Wallpaper behavior

| Case | Result |
|---|---|
| Set greeter background only | Desktop wallpaper does not change |
| `user-background=false` | Greeter and desktop each have their own wallpaper |
| `user-background=true` (default) | Login screen can follow the desktop wallpaper |

It goes one way only: desktop to login screen.

## 4. Final look

- Panel at the bottom: "Hagure" on the left, date and time in the center, icon on the right
- Login box position: 60,60
- Session badges: I kept the default dot
