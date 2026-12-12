# Macronix MX30LF1G18AC: 128 MB SLC NAND

**Status:** works under mainline `brcmnand` (read everywhere, write in
`image_update` only).

- 1 Gbit, 2 KB pages + 64-byte spare, 128 KB erase blocks, 1,024 blocks.
- Full ID `c2 f1 80 95`: Macronix (`c2`), 1 Gbit (`f1`), and the `80 95`
  of the MX30LF1G18AC. CFE prints "MXIC MX30LF1G08AA, id 0xc2f1", going
  by the first two bytes only. Datasheet `MX30LF1G18AC-XKI.PDF` (md5
  `dd86204b5817446457afbc94a657d9b5`).
- The stock kernel prints "UNSUPPORTED NAND CHIP 128MB on CS0" and works
  anyway (`nandConfig=25152300`).
- **ECC: BCH-4**, 64 spare bytes used per page, set by CFE's strap
  (`brcm,nand-ecc-use-strap`). Write protect isn't connected
  (`brcm,wp-not-connected`).

## Bad block tables: don't let Linux write them

CFE keeps its bad block tables in the last two blocks (`0x7fc0000`,
`0x7fe0000`) with the `Bbt0`/`1tbB` pattern at **OOB offset 1**. Linux's
default descriptor expects offset 8, so with `nand-on-flash-bbt` in the
device tree it didn't recognise CFE's tables and **wrote its own** into
those blocks on the first boot (partition read-only flags don't cover
this chip-level write). The original tables recorded no bad blocks.
Leave `nand-on-flash-bbt` out: Linux then scans the factory markers and
keeps the table in RAM.

## Layout

See the [README](README.md#flash-layout-nand-128-mb) and
[cfe.md](cfe.md). Mount the JFFS2 image partitions read-only
(`mount -t jffs2 -o ro mtd:image /mnt`): a read-write mount
garbage-collects and could move `cferam` out of the first erase block,
where CFE needs it.

## Writing

`flash_erase`, `nandwrite -p` (skips bad blocks) and `nanddump
--bb=skipbad` from mtd-utils 2.3.1, static. The order we use:
1. In the device tree make every partition `read-only` except
   `image_update` (and `settings`).
2. Check that the partition is named `image_update`, is `mtd2`, at
   `0x3d80000`, `0x3860000` bytes (our device tree keeps the last 1 MB of
   stock's partition for [settings](linux.md#saved-settings)), with 128 KiB erase blocks, and that the
   image's md5 is right and it starts with `85 19` (JFFS2).
3. `flash_erase /dev/mtd2 0 0`, then `nandwrite -p /dev/mtd2 IMAGE`.
4. `nanddump --bb=skipbad -l SIZE`, cut to the image's size, and compare
   md5s. Don't boot it if they differ.

## Dumping it without Linux

`cfetool.py` reads it through CFE's `dm` command on the serial console:
about 52 s per block, about 15 hours for the chip.
