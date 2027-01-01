# Power menu for bspwm (rofi)

A small menu to poweroff, restart, switch user, logout or suspend.
It uses rofi and sxhkd. No polybar needed.

## 1. Install rofi

```bash
sudo apt install rofi
```

## 2. Make the script

```bash
mkdir -p ~/.config/bspwm/scripts
cat > ~/.config/bspwm/scripts/powermenu.sh << 'EOF'
#!/bin/sh
choice=$(printf "Poweroff\nRestart\nSwitch User\nLogout\nSuspend" | rofi -dmenu -i -p "Power" -l 5)

case "$choice" in
    "Poweroff")    systemctl poweroff ;;
    "Restart")     systemctl reboot ;;
    "Switch User") dm-tool switch-to-greeter ;;
    "Logout")      bspc quit ;;
    "Suspend")     systemctl suspend ;;
esac
EOF
chmod +x ~/.config/bspwm/scripts/powermenu.sh
```

## 3. Add a shortcut

Add this to `~/.config/sxhkd/sxhkdrc`:

```
super + x
    ~/.config/bspwm/scripts/powermenu.sh
```

Reload sxhkd:

```bash
pkill -USR1 -x sxhkd
```

## How to use

- Press **Super + X**
- Use arrow keys and press **Enter**
- Press **Esc** to cancel

## Notes

- **Switch User** needs LightDM. Your session keeps running.
- There is no "are you sure?" step. Poweroff runs right away, so save your work first.
