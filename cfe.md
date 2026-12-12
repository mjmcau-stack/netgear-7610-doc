# CFE boot loader

Broadcom CFE **1.0.38-116.228** for BCM963138 (32bit,SP,LE), Netgear
build. It's software, but every bring-up step goes through it, and it
must never be overwritten.

## Two stages

- **CFE ROM** in NAND block 0 (partition `nvram`, `0x0`–`0x20000`), with
  the NVRAM settings at `0x10000` (4 KB): board id `V7610`, 11 MAC
  addresses from a base MAC, voice board `SI32260_3050`, IP addresses,
  boot settings.
- **CFE RAM** (`cferam.NNN`), loaded by CFE ROM from the JFFS2 in one of
  the two image partitions. It gives the `CFE>` prompt and loads the
  kernel `vmlinux.lz` from the same partition.

**Picking an image:** CFE ROM takes the partition whose `cferam.NNN` has
the higher NNN as "latest". NVRAM "Boot image" 0 boots latest, 1 boots
"previous". Stock has `cferam.002` in `image` (`0x20000`). Our Linux in
`image_update` (`0x3d80000`) carries `cferam.003`, a byte-identical copy
of stock's, so it's the default and stock is "previous". (Naming it
`cferam.001` would leave stock as the default.)

| File | Where | md5 |
|---|---|---|
| `cferam.002` (CFE RAM stage) | stock `image` partition JFFS2 | `b1fad64a22ea006e4ffb32bb05077ea2` |
| `vmlinux.lz` (stock kernel 3.4.11-rt19) | same | `7f8b7d784416244f822e8cdc1241b4d6` |

## What CFE needs from an image partition

Learned by making one it accepts:
- JFFS2, little-endian, 128 KiB erase blocks, no cleanmarkers, no
  compression, 4 KiB data nodes, like the stock partitions.
- `cferam`'s data in the **first erase block**, stored uncompressed.
- **No directory entry at version 0.** `mkfs.jffs2` numbers dirents from
  version 0; every stock entry starts at 1. With `cferam` at version 0
  CFE didn't count the partition as an image ("Boot image" vanished from
  its settings). Fix: an empty directory `boot`, sorting first, takes
  version 0.
- **Kernel format** (`vmlinux.lz`): CFE's compressed image, a 20-byte
  little-endian header, then an LZMA-alone stream:

  | Offset | | Value |
  |---|---|---|
  | `0x00` | load address | `0xc0008000` (physical `0x8000`) |
  | `0x04` | entry point | `0xc0008000` |
  | `0x08` | length of the LZMA stream | |
  | `0x0c` | magic | `BRCM` |
  | `0x10` | | 0 |
  | `0x14` | LZMA: properties, dictionary, unpacked size (u64), data | `0x6d` (lc 1, lp 2, pb 2), `0x400000` |

  The unpacked size must be the real one, so use the old LZMA SDK tool
  (`lzma_alone e in out -lc1 -lp2 -pb2 -d22`), not `xz`. The payload is an
  ARM zImage with the device tree appended. CFE prints "Decompression LZMA Image OK!". A 6.6 MB
  image (stock is 2.1 MB) boots.

**How CFE scans a partition** (read from `cferam.002`'s code): it goes
through the erase blocks in order. A block whose first 16 bits aren't the
JFFS2 magic `0x1985` is skipped whole; otherwise it follows the nodes. For
`vmlinux.lz` it takes the directory entry with the highest version, then
collects data nodes **by inode number alone**. So don't put a second JFFS2
into the same partition: its inode numbers could match. Other data is fine
if each block starts with something else; we keep settings there
([linux.md](linux.md#saved-settings)), and CFE still boots the image.

**Making the partition image:** a directory with `boot/` (empty),
`cferam.003` (your own unit's stock `cferam.002`) and `vmlinux.lz`, then
```bash
mkfs.jffs2 --little-endian --no-cleanmarkers --eraseblock=0x20000 --pagesize=0x1000 --compression-mode=none --squash --root=DIR --output=image_update.jffs2
```
Check before writing it: every node's CRCs (JFFS2 uses CRC-32 with seed 0
and no final inversion), no compressed inode, `cferam`'s directory entry
at version 1 or more and its data in the first 128 KB, and both files read
back equal from the nodes. The partition is `0x3960000` bytes.

## Booting over the network

At `CFE>`, `r HOST:FILE` loads and runs a file over TFTP. **In this CFE
`r` only runs ELF files**: its fallback for compressed images calls a
stub (`0xf1f1e4` in `cferam.002`) that returns -1. From its loader
(`0xf2ce44`): ELF32, little-endian, ARM; program headers of 32 bytes;
`PT_LOAD` segments go to `p_vaddr` as they arrive, so data must follow the
headers in file order; the entry address is masked with `~0xf0000000`. One
segment holding zImage + device tree, at file offset `0x100`, loaded and
entered at `0x04000000`, no section headers, works: "Entry at 0x04000000", "Starting program at
0x04000000", and a zImage inside relocates the kernel to `0x8000` itself.
Defaults: board `192.168.1.1`, host `192.168.1.100`, run file
`bcm963xx_fs_kernel` (changed on our unit). "Run from" `f` (flash) /
`h` (host) / `c`.

## Settings commands

At `CFE>`: `c` walks through the boot line (run from, boot image, IPs,
file names), `b` the board parameters, `p` prints both. Settings live in
the NVRAM block and survive power cycles. Each `c` asks for "Boot image"
again; Enter keeps the value.

## What CFE leaves behind for Linux

- **The Runner still running**, DMA-ing received frames into CFE's old RX
  ring (about `0x02a1ba60`, Linux RAM by then): its shutdown hook is
  empty. Stop it early ([bcm63138-ethernet.md](bcm63138-ethernet.md)).
- RDP sub-blocks in reset after "Closing network", and EMAC 0's UniMAC
  in reset: accesses abort until the RDP is reset through its BPCM.
- The switch set up unmanaged (crossbar `0x44`, IMP state `0xbb`), PHYs
  powered.
- Voice pins (GPIO 3/4/6, SPI, PCM) **not** muxed on a NAND boot.
- The memory controller set up (DDR3-1600 CL11).

## Reading the flash through CFE

`cfetool.py` ([Noltari/cfetool](https://github.com/Noltari/cfetool)) uses
the `dm` command to dump memory over serial; about 15 hours for the whole
NAND.
