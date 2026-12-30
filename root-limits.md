# How Far Can a Rooted Android Device Go?

Root gives you full control of the Android software layer. It does not give you control of everything on the phone.

## What root can do

- Remove bloatware.
- Edit system files (`/system`, `build.prop`, hosts file).
- Use Magisk modules and LSPosed/Xposed to change how apps and the system work.
- Back up apps and their data fully. Read or edit the data of any app.
- Use a firewall per app, block ads for the whole system, and use automation tools.
- Change the CPU governor, I/O scheduler, and zram. Overclock or undervolt if the kernel allows it.
- Run a full Linux chroot or proot with proper permissions.

## Where root stops

- **The kernel is the limit.** Root runs on top of the stock kernel. To go deeper (new CPU speeds, new drivers, new features) you need a custom kernel. For that you need an unlocked bootloader and kernel source (or a build) for your device.
- **Hardware has its own layers.** The modem (baseband), TrustZone/TEE, and secure bootloader are mostly out of reach, even with root.
- **Apps can detect root.** Banking apps, Google Wallet, and some games check Play Integrity. Hiding root can work, but it is a never-ending game. On newer devices, hardware-backed attestation makes it harder.
- **Updates and safety.**
  - OTA updates usually break root.
  - A bad system edit can cause a bootloop.
  - Any app you give root access to can do anything on your phone.

## Going further than root

1. Custom recovery, then a custom ROM (for example LineageOS).
2. Custom kernel.
3. Low-level flashing (EDL / fastboot) to restore or change partitions. This depends on the chipset.

## Summary

Root is the middle step. Real "full control" comes from an unlocked bootloader, a custom ROM, and a custom kernel.
