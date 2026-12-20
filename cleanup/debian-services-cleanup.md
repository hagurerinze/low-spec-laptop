# Debian: Turn Off Services I Don't Need (3 Low-Spec Laptops)

I have three low-spec Debian laptops. I call them **acer1**, **dell** and **acer2**.
I checked every systemd service one by one, turned off what I don't need, and measured the boot time and the RAM.

Date: December 2026

> **Disclaimer**
>
> - The RAM numbers in this document are **idle numbers**: taken right after login, with no apps open.
> - The screenshots in my low-spec laptop repo (folder `desktop-screenshots`) were taken after the laptop had been running for some time. Sometimes my WhatsApp bot was already online.
> - So the screenshots are only a **reference** for how many conky, panels and tray icons I use, and how I customized them. Do not use them to compare RAM.
> - The RAM number for acer1 is an **estimate** for now. I will replace it with a real number.
> - These numbers are from my own laptops. Your results will be different.

---

## My laptops

| Laptop | RAM (total) | Disk | Session used for the RAM test |
|---|---|---|---|
| acer1 | 1.8 GB | HDD | bspwm (XFCE is also installed) |
| dell | 3.7 GB | HDD | bspwm (XFCE is also installed, but not included on this markdown) |
| acer2 | 1.7 GB | HDD | XFCE now, moving to bspwm for a fair test |

---

## Result: boot time

I measured with `systemd-analyze` three times on each laptop: at the start, after turning off services, and after making the initramfs smaller.

### acer1

| | Start | After services | After initramfs |
|---|---|---|---|
| Firmware | 9.1s | 9.2s | 9.5s |
| Loader | 20.0s | 15.5s | 8.9s |
| Kernel | 13.6s | 13.4s | 11.3s |
| Userspace | 32.0s | 30.8s | 31.8s |
| **Total** | **1 min 14.8s** | **1 min 8.9s** | **1 min 1.5s** |

### dell

| | Start | After services | After initramfs |
|---|---|---|---|
| Firmware | 3.7s | 3.7s | 3.6s |
| Loader | 14.7s | 13.0s | 11.3s |
| Kernel | 13.3s | 13.4s | 11.0s |
| Userspace | 39.3s | 26.7s | 27.0s |
| **Total** | **1 min 11.0s** | **56.7s** | **52.8s** |

### acer2

| | Start | After services | After initramfs |
|---|---|---|---|
| Firmware | 3.0s | 2.5s | 2.5s |
| Loader | 10.3s | 10.2s | 9.1s |
| Kernel | 19.2s | 19.1s | 7.8s |
| Userspace | 40.9s | 21.0s | 26.7s |
| **Total** | **1 min 13.3s** | **52.6s** | **46.0s** |

### What really changed

The firmware and the loader (GRUB) time are not changed by this work. They move by a few seconds on every boot (for example, the acer1 loader was 20.0s, 15.5s and 8.9s, and I never touched GRUB). So I only count **kernel + userspace** as the real gain.

| Laptop | Total before | Total after | Total change | Real change (kernel + userspace) |
|---|---|---|---|---|
| acer1 | 1 min 14.8s | 1 min 1.5s | -13.3s | **-2.5s** |
| dell | 1 min 11.0s | 52.8s | -18.2s | **-14.7s** |
| acer2 | 1 min 13.3s | 46.0s | -27.2s | **-25.6s** |

On acer2, the userspace time went up by 5.7s in the last boot, even if I changed no service. I think this is normal change between boots on a slow HDD, but I only measured one boot for each step.

---

## What I learned

- **The same service can be harmless on one laptop and the main problem on another.**
  - On acer1, the services I turned off were not on the critical chain. The real gain is only about 2.5 seconds.
  - On dell, the chain `lxc` -> `lxc-net` -> `NetworkManager-wait-online` was delaying the login screen. Turning these off gave about 12 seconds in userspace.
  - On acer2, `preload` took 22 seconds and was on the critical chain. Turning it off was the biggest gain.
- **Use `critical-chain`, not only `blame`.** `blame` times overlap, so you cannot add them. A service with a big number in `blame` may not delay the login screen at all.
- **A smaller initramfs helps the kernel part.** It gave about 2 seconds on acer1 and dell, and 11 seconds on acer2.
- **The HDD is the real limit.** Many services wait for the disk at the same time. An SSD is the only big fix.
- **RAM:** the biggest users are apps and tray programs (Brave, fluidsynth, KDE Connect), not services.

---

## Result: RAM (idle)

| Laptop | Session | Idle RAM used | Note |
|---|---|---|---|
| acer1 | bspwm | about 500 MB | estimate, real number will be added |
| dell | bspwm | 611 MB | measured after login, Brave closed |
| acer2 | XFCE | 1.0 GB | measured after login, Brave clodes |
| acer2 | bspwm | to be added | after I move to bspwm |

Extra note: acer1 in an XFCE session (before I turned off fluidsynth and KDE Connect) used 925 MB (after a bit testing, it can idle on 600-700~ MB.

The laptops do not have the same total RAM, so compare with care.

---

## Desktop setup (for reference)

The screenshots are in the `desktop-screenshots` folder of my low-spec laptop repo. They show the conky, the panel and the tray icons of each laptop. Add the file names here.

| Laptop | Session | Panel | Conky | Tray icons | Screenshot |
|---|---|---|---|---|---|
| acer1 | bspwm | tint2 (taskbar, launcher, system tray, clock) | see screenshot | see screenshot | (file name) |
| dell | bspwm | see screenshot | not used on bspwm | see screenshot | (file name) |
| acer2 | XFCE now, bspwm planned | XFCE panel now. Planned: tint2, vertical, on the right, workspaces 1-4 | see screenshot | see screenshot | (file name) |

---

## Step 1: See what is running

Running now:

```
systemctl list-units --type=service --state=running | cat
```

Starts at boot:

```
systemctl list-unit-files --type=service --state=enabled | cat
```

User services (only for your user):

```
systemctl --user list-units --type=service --state=running | cat
```

`| cat` stops the output from being cut off.
Do not copy my list. Each laptop runs different services, so check your own first.

---

## Step 2: Turn off what I don't need

```
sudo systemctl disable --now NAME.service
```

`disable` means it will not start at boot. `--now` stops it right away.
To turn it back on: `sudo systemctl enable --now NAME.service`

Some services have a socket that can start them again. Turn off the socket too:

```
sudo systemctl disable --now avahi-daemon.socket cups.socket cups.path
```

`colord` started again by itself, so I used `mask`:

```
sudo systemctl mask colord
```

### What each service does

| Service | What it does | Why I turned it off |
|---|---|---|
| apache2 | web server | I don't run a website |
| phpsessionclean (timer) | cleans PHP sessions | I don't use PHP |
| winbind | Samba domain login | not used at home |
| lxc, lxc-net, lxc-monitord, lxcfs | containers | I only need LXC for Waydroid |
| waydroid-container | Android container | I start it by hand when I need it |
| cups, cups-browsed | printing | I don't print |
| avahi-daemon | network device discovery | not needed |
| switcheroo-control | switch between two GPUs | I have only one GPU |
| ModemManager | USB 4G/SIM modems | I don't use a modem |
| preload | loads apps into RAM early | not useful on low RAM and an HDD |
| NetworkManager-wait-online | boot waits for the network | not needed on a desktop |
| blueman-mechanism | Bluetooth manager helper | Blueman starts it again when needed |
| e2scrub_reap | checks old LVM snapshots | I don't use LVM |
| fail2ban | blocks password guessing | I don't run an SSH server (still installed, only stopped) |

### What I turned off on each laptop

- **acer1:** apache2, winbind, lxc, lxc-net, lxc-monitord, lxcfs, cups, cups-browsed, avahi-daemon, switcheroo-control, preload, NetworkManager-wait-online, blueman-mechanism, e2scrub_reap, colord (masked).
- **dell:** avahi-daemon, cups, cups-browsed, switcheroo-control, e2scrub_reap, blueman-mechanism, NetworkManager-wait-online, ModemManager, lxc, lxc-net, lxc-monitord, lxcfs, waydroid-container (start by hand), fail2ban (stopped), colord (masked). I kept `preload` on dell because it has more RAM.
- **acer2:** avahi-daemon, cups, cups-browsed, switcheroo-control, e2scrub_reap, blueman-mechanism, NetworkManager-wait-online, preload, apache2, ModemManager, phpsessionclean timer, colord (masked). `snapd` took 14-15 seconds at boot. Remove or disable it only if you do not use snaps (check with `snap list`).

### What I kept on purpose

- `dbus`, `systemd-*`, `polkit`, `udisks2`, `upower`, `accounts-daemon`
- `NetworkManager`, `NetworkManager-dispatcher`, `wpa_supplicant` (WiFi)
- `lightdm` (login screen), `cron`, `anacron`, `apparmor`
- `zram` (my swap in RAM), `lm-sensors`, `smartmontools`
- `earlyoom` and `ufw` on dell

Do **not** turn off `dbus`, `systemd-*`, `NetworkManager`, `udev`, or your display manager.

`NetworkManager-wait-online` is only safe to turn off if `/etc/fstab` has no network drives.

---

## Step 3: Read the boot time

```
systemd-analyze
systemd-analyze blame | head -20
systemd-analyze critical-chain
```

- `systemd-analyze` shows firmware, loader, kernel and userspace time.
- `blame` shows how long each service took. The times **overlap**, so you cannot add them.
- `critical-chain` shows what really delays the login screen.

Boot time does not change between XFCE and bspwm, because `systemd-analyze` stops at the login screen. Only the RAM number changes with the desktop.

---

## Step 4: Check RAM

```
free -h
ps aux --sort=-%mem | head -15
```

Take the idle number right after login, with no apps open. Wait about one minute first.

Big items I found on acer1 (the numbers are approximate, they include shared memory):

| Program | RAM | What I did |
|---|---|---|
| fluidsynth | about 175 MB | MIDI sound player. I use it only sometimes, so I turned it off |
| kdeconnectd | about 89 MB | KDE Connect. I removed it from autostart |
| blueman-applet + blueman-tray | about 100 MB | Bluetooth tray. I start it only when I need it |

`fluidsynth` was enabled for all users, so this alone did not work:

```
systemctl --user disable --now fluidsynth
```

This one keeps it off:

```
sudo systemctl --global disable fluidsynth
```

To turn it back on: `sudo systemctl --global enable fluidsynth`

---

## Step 5: Smaller initramfs (faster kernel part)

The initramfs has many drivers by default (`MODULES=most`). `MODULES=dep` only puts in the drivers this laptop needs. A smaller file loads faster from an HDD.

Make a backup first:

```
sudo cp /boot/initrd.img-$(uname -r) ~/initrd.bak
```

Then:

```
grep ^MODULES /etc/initramfs-tools/initramfs.conf
sudo sed -i 's/^MODULES=most/MODULES=dep/' /etc/initramfs-tools/initramfs.conf
sudo update-initramfs -u
ls -lh /boot/initrd.img-$(uname -r)
```

The first line should show `MODULES=most`. The new file should be smaller than the backup.

**Risk:** if you move this HDD to a different laptop, it may not boot. To go back, set `MODULES=most` and run `sudo update-initramfs -u`.

**Safety:** `update-initramfs -u` only changes the kernel you are running now. Older kernels keep their old initramfs. If it fails, choose an older kernel in GRUB under *Advanced options*.

---

## Step 6 (optional): Bluetooth on and off with one key

Idea: keep Bluetooth off, and turn it on only when I need it.

Needs: `sudo apt install rfkill` (and `dunst` if you use bspwm and want the popup message).

Script `~/.local/bin/bt-toggle`:

```
#!/bin/bash
if systemctl is-active --quiet bluetooth; then
    pkill -f blueman-applet
    pkill -f blueman-tray
    sudo /usr/bin/systemctl stop bluetooth
    notify-send "Bluetooth" "OFF" 2>/dev/null
else
    sudo /usr/bin/systemctl start bluetooth
    sudo /usr/sbin/rfkill unblock bluetooth
    (pgrep -f blueman-applet >/dev/null || blueman-applet >/dev/null 2>&1 &)
    notify-send "Bluetooth" "ON" 2>/dev/null
fi
```

```
chmod +x ~/.local/bin/bt-toggle
```

To avoid a password every time, I allow only these 3 exact commands. First check the paths with `command -v systemctl rfkill`. Then:

```
sudo visudo -f /etc/sudoers.d/bt-toggle
```

```
YOUR_USER ALL=(root) NOPASSWD: /usr/bin/systemctl start bluetooth, /usr/bin/systemctl stop bluetooth, /usr/sbin/rfkill unblock bluetooth
```

Change `YOUR_USER` to your username. Be careful with `sudoers`: only give the exact commands you need.

Key for bspwm, in `~/.config/sxhkd/sxhkdrc`:

```
super + alt + b
    ~/.local/bin/bt-toggle
```

Reload: `pkill -USR1 -x sxhkd`

In XFCE, use *Settings -> Keyboard -> Application Shortcuts* and add the full path of the script.

Tip: if `bt-toggle` says "command not found" in a terminal, `~/.local/bin` is not in your PATH yet. Log in again, or run the script with its full path.

`pkexec` did not work for me in bspwm, because there is no graphical password window. That is why I used `sudoers`.

---

## Not finished yet

- **Waydroid on dell** is not tested after turning off `lxc` and `lxc-net`. If Waydroid has no internet or gives an error, run `sudo systemctl enable lxc-net`.
- **acer1:** the real idle RAM number in bspwm.
- **acer2:** the idle RAM number in bspwm.

---

## Summary

- Turning off services is good for tidiness, but the gain depends on the laptop. It was about 2.5 seconds on acer1 and about 12 seconds on dell and acer2.
- Use `critical-chain`, not only `blame`, to see what really slows the boot.
- A smaller initramfs is an easy gain for the kernel part.
- Closing big apps gives more RAM than turning off small services.
- An SSD is the real fix for a slow boot.
