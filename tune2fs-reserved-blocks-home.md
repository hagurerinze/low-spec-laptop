# Get Back Disk Space on /home with tune2fs -m 1

Date: 2026-12-19

## What is this?

On ext4, some disk space is kept for the root user. This is called
"reserved blocks". The default is 5% of the partition.

This space is useful on `/` (root), so the system can still work when the disk
is full. But on a `/home` partition, nobody needs it. So I lowered it to 1%.

On a 500GB disk, 5% is about 25GB. After the change I got about 5GB back on
the laptop I tested.

## Command

First, check which partition is /home:

```bash
lsblk -f
```

Look at the reserved blocks before the change:

```bash
sudo tune2fs -l /dev/sdXN | grep -i "reserved block count"
```

Change reserved blocks to 1%:

```bash
sudo tune2fs -m 1 /dev/sdXN
```

Check again:

```bash
sudo tune2fs -l /dev/sdXN | grep -i "reserved block count"
df -h /home
```

Replace `sdXN` with your own /home partition (for example `/dev/sda4`).

## Notes

- The change works right away. No unmount and no reboot.
- Only for ext4 (and ext2/ext3). Not for btrfs or xfs.
- Do this on `/home` only. Do not make it this small on `/` (root).
  Keep root at 2-5%.
- `-m 0` also works for a pure home partition. I chose 1% to keep a small
  safety space.
- This is not about fsck. For fsck, I use `tune2fs -c 0 -i 2w`
  (a different option).

## Status on my laptops

| Laptop    | Status |
|-----------|--------|
| Acer N3K  | Done   |
| Acer i3   | Done   |
| Dell      | Not yet |

## Reminder

Dell is the last one. Check `lsblk -f` first, then run the same steps.
