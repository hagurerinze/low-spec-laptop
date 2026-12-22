# WiFi Card vs USB WiFi Dongle

## WiFi card (internal, M.2 / mini PCIe)
- Installed inside the laptop.
- More stable and better signal.
- Can include Bluetooth.
- Need to open the laptop. Slot must match (M.2 key A/E, mini PCIe).
- Some old laptops block unknown cards in BIOS (whitelist).

## USB WiFi dongle
- Just plug in. Can move to other devices.
- Good for quick test or when the internal card is broken.
- Uses a USB port, can get hot, signal is usually weaker.

## Linux / BSD notes
- The chipset matters more than the shape.
- Intel card: usually works best on Linux.
- Atheros (ath9k): good support.
- Realtek dongle: often needs extra driver (DKMS).
- MediaTek (mt76x2u, mt7921u): usually works directly.
- FreeBSD: WiFi support is limited. Check the chipset first. Atheros is safer.

## Quick choice
- Laptop can be opened + need good signal: use internal card.
- Need cheap, quick, or many devices: use USB dongle (check Linux support first).

## I will post one of my WiFi Card