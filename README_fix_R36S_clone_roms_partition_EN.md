# Fix R36S clone (EmuELEC) – console only sees games in a tiny 5 MB partition and ignores the big one

**Hardware:** R36S clone, motherboard **GA36-MB v1.1**
**Firmware:** **EmuELEC** (single SD)
**PC used for the fix:** Linux Mint, 128 GB MicroSD connected via card reader

---

## Prerequisite: start from the model's original image

This guide assumes the MicroSD was **first flashed with the original (recovery) image of this
model**. That image is what creates the partition layout described below (with the ~5 MB ROMS
partition as `mmcblk0p1`), and it's the starting point of the fix.

- **Original (recovery) image for R36 A33:**
  https://www.mediafire.com/file/6ynv87a26icrehx/r36-a33-recovery-img.zip/file

Steps:

1. Download and extract the `.zip` (you'll get an `.img` file).
2. Write it to the MicroSD with **balenaEtcher** (recommended, cross-platform) or with `dd`:
   ```bash
   # WARNING: check the device letter with lsblk; getting it wrong wipes the wrong disk!
   sudo dd if=r36-a33-recovery.img of=/dev/sdX bs=4M status=progress conv=fsync
   sync
   ```
3. (Optional, before the fix) grow the big partition into the card's free space and copy your
   ROMs into it, like I did.
4. At this point you end up in the situation described below: the console only sees the ~5 MB.
   Apply the fix.

---

## The symptom

The console boots, but EmulationStation only detects games when they're placed in a tiny
~5 MB partition (the first one on the card). If you create a new, large partition
(e.g. 116 GB) and copy your ROMs there, **the console ignores it completely**.

## The cause (important: applies to all these EmuELEC clones)

EmuELEC does NOT look for the ROMs partition by **label** or by **UUID**.
Looking at the actual mount script inside the system image
(`/usr/bin/mount_romfs.sh`, extracted from the `SYSTEM` squashfs) you find this line:

```bash
ROMS_PART_LABEL='mmcblk0p1'
LINE_EEROMS="$(blkid | grep "${ROMS_PART_LABEL}")"
```

In plain terms: EmuELEC mounts as `/storage/roms` **the FIRST partition of the SD card**
(`mmcblk0p1`), with the device name **hardcoded in the source**.

That's why a new partition created "afterwards" is never seen: it isn't partition #1.

> There's also a second mechanism (for external USB sticks/HDDs): EmuELEC scans for
> `/var/media/*/roms/emuelecroms`, i.e. a partition that contains a `roms/` folder with an
> empty marker file named `emuelecroms` inside it. But it's meant for external drives — it's
> not guaranteed to mount a second partition on the same boot SD.

## The solution I used (the cleanest one: ZERO data copy)

I didn't copy 116 GB and I didn't reformat anything. I simply **rewrote the "map"
(the MBR partition table)** so that entry **#1** points to the sectors where the games
already lived (my big partition), and removed the entry of the old tiny partition.

The trick is to NOT rewrite the WHOLE table (on these images that fails, because the boot
partition and the logical partitions live "inside" the extended partition's range). You modify
**just the single entry** with `sfdisk -N`, which leaves everything else untouched.

### Starting situation (output of `sudo sfdisk -d /dev/sdX`)

```
/dev/sdX1 : start=4956161,  size=11099,      type=b   <- 5 MB ROMS partition (mmcblk0p1)
/dev/sdX2 : start=73728,    size=65536,      type=6, bootable
/dev/sdX3 : start=1,        size=4956160,    type=85  (extended partition)
/dev/sdX4 : start=4968448,  size=243302400,  type=b   <- my big partition (116 GB)
/dev/sdX5..8 : ... EmuELEC system partitions (inside the extended one)
```

Note: the big partition (`sdX4`) started **right after** the tiny one (`sdX1`), so the sectors
were contiguous. That's what makes this trick possible.

### Commands (replace `sdX` with YOUR card – double-check with `lsblk`!)

```bash
# 0) Identify the card. Do NOT get the letter wrong or you'll wipe the wrong disk!
lsblk -f

# 1) BACK UP the partition table (so you can roll back)
sudo sfdisk -d /dev/sdX > ~/sd_table_backup.txt
cat ~/sd_table_backup.txt   # write down the start/size of the BIG partition

# 2) Unmount all partitions of the card
for p in 1 2 3 4 5 6 7 8; do sudo umount /dev/sdX$p 2>/dev/null; done

# 3) Delete ONLY the table entry of your big partition
#    (this removes the table row, NOT the data: the bytes stay on disk)
sudo sfdisk --delete /dev/sdX 4

# 4) Redefine entry #1 so it points EXACTLY to the big partition's sectors.
#    Use the same start= and size= the big one had in step 1!
#    (doing "umount + command together" prevents auto-mount from remounting mid-operation)
for p in 1 2 3 4 5 6 7 8; do sudo umount /dev/sdX$p 2>/dev/null; done
echo 'start=4968448, size=243302400, type=b' | sudo sfdisk --no-reread --force -N 1 /dev/sdX

# 5) Re-read the table and verify
sudo partprobe /dev/sdX
lsblk -f /dev/sdX
```

Tip: before running step 4 "for real", test it with `--no-act` (dry-run): it writes nothing
and shows you the result.

```bash
echo 'start=4968448, size=243302400, type=b' | sudo sfdisk --no-act -N 1 /dev/sdX
```

### Result

`mmcblk0p1` (partition #1) IS now the 116 GB partition with all the games already in it.
On reboot EmuELEC mounts it as `/storage/roms` and EmulationStation sees everything.
Time: a few seconds. Data copied: none.

## On the console, after the fix

Insert the SD and boot. If ES still shows the old/empty list, go to
**Game Settings -> Update Gamelists** (or reboot a second time) to regenerate the lists.

## How to roll back

```bash
for p in 1 2 3 4 5 6 7 8; do sudo umount /dev/sdX$p 2>/dev/null; done
sudo sfdisk /dev/sdX < ~/sd_table_backup.txt
```

## Warnings

- **Triple-check the device letter** (`/dev/sdX`). Getting it wrong can destroy another disk.
  Use `lsblk -f` to be sure.
- The `start=` and `size=` values in the command are MINE. Use YOURS (from step 1).
- **FAT32 has a 4 GB per-file limit.** Fine for GBA/SNES/Megadrive/compressed-PSX. If you need
  bigger files (PSP, uncompressed Dreamcast...), use **exFAT**: in that case, besides formatting
  the partition as exFAT, you must create a file named `ee_fstype` containing the word `exfat`
  on the `EMUELEC` system partition, because the mount script reads it to decide the filesystem.
- The "overlapping partitions" error shown by `partprobe` on these images is harmless: it's the
  same boot/extended overlap already present in the original factory image.

---

*Step-by-step fix. If it helped you, please share it with anyone facing the same problem.*
