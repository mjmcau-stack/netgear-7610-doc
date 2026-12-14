# Building and booting mainline Linux on the V7610

How to get from mainline sources to a kernel that CFE boots, with
everything in these notes working. Verified with Linux 7.3.6.

## What to build

1. **Kernel**, `ARCH=arm`, starting from `allnoconfig` with
   the options below and what they depend on.
2. **A device tree** that includes mainline's `bcm63138.dtsi` and adds the
   board: memory (256 MB at 0), the three reserved regions, the NAND
   partitions, and the nodes described in each part's file.
3. **User space:** static, **soft-float** (`armel`), as an initramfs built
   into the kernel. The A9 cores have no FPU, so `armhf` programs die.
4. **Wrapping** the zImage with the device tree appended, for CFE:
   [cfe.md](cfe.md).

## What mainline lacks

| Addition | Described in |
|---|---|
| Runner Ethernet driver and its firmware image | [bcm63138-ethernet.md](bcm63138-ethernet.md) |
| BCM63138 entry in `bcm_sf2` / `b53` | same |
| BCM63138 family in `phy-brcm-usb` | [bcm63138-usb.md](bcm63138-usb.md) |
| PCIe, USB and APM domains in `bcm-pmb` | [bcm63138.md](bcm63138.md#power-management-bus-pmb-and-bpcms) |
| BCM63138 variant of `pcie-brcmstb` | [bcm63138-pcie.md](bcm63138-pcie.md) |
| pin mux driver | [bcm63138.md](bcm63138.md#pin-mux) |
| APM PCM (ALSA) driver | [bcm63138-apm-pcm.md](bcm63138-apm-pcm.md) |
| optional: "leave the chip running" switch in brcmfmac, and our BCM43602 driver | [bcm43602.md](bcm43602.md) |

Order that gets results soonest: console, then NAND (read-only), PMB,
Ethernet, PCIe and Wi-Fi, USB, voice.

## Kernel options that aren't obvious

- `ARCH_BCMBCA`, `ARCH_BCMBCA_CORTEXA9`, `SMP`, `CACHE_L2X0`, the A9 and
  PL310 errata, `ARM_GLOBAL_TIMER`, `HAVE_ARM_TWD`.
- **`ARM_APPENDED_DTB=y` with `ARM_ATAG_DTB_COMPAT` off:** CFE passes
  ATAGs, which would override the device tree's command line and memory.
- `AUTO_ZRELADDR=y`. We use `KERNEL_XZ=y` and leave the initramfs inside
  uncompressed (`INITRAMFS_COMPRESSION_NONE=y`).
- `KUSER_HELPERS=y`, for the armel (pre-ARMv7) user space.
- **`COMPAT_32BIT_TIME=y`:** without it `nanosleep` in static armel
  programs fails with ENOSYS and delays silently don't happen.
- Early output: `DEBUG_LL`, `DEBUG_BCM63XX_UART`, `EARLY_PRINTK`.
- `BCM_PMB`, `RESET_SIMPLE`, `PCIE_BRCMSTB`, `PHY_BRCM_USB`,
  `NET_DSA_BCM_SF2`, `NET_DSA_TAG_BRCM`, `MDIO_BCM_UNIMAC`,
  `SPI_BCM63XX_HSSPI`, `SPI_SPIDEV`, `HW_RANDOM_IPROC_RNG200`.
- NAND: `MTD_NAND_BRCMNAND` and `MTD_NAND_BRCMNAND_BCMBCA`. To mount the
  JFFS2 partitions, even read-only, `JFFS2_FS_WRITEBUFFER=y` (JFFS2
  refuses NAND without it) and `JFFS2_SUMMARY`, `JFFS2_LZO`,
  `JFFS2_RTIME` for what the stock firmware wrote.
- spidev no longer binds to a bare `spidev` compatible; use one it lists,
  such as `silabs,si3210`.
- Command line: `console=ttyS0,115200
  earlycon=bcm63xx_uart,0xfffe8600 rdinit=/init`.

## Device tree: the board's own nodes

Besides the nodes in each part's file:
- `/memory` at 0, `0x10000000`. Reserved regions (`no-map`): see the
  [README](README.md#memory).
- Front LEDs: `gpio-leds` for the logo (GPIO 63 and 34, active high) and
  the LED controller for the rest, see [bcm63138.md](bcm63138.md#leds).
- `gpio-keys-polled`, 100 ms: reset GPIO 32, Wi-Fi 26, DECT 35, active low.
- `gpio0` and `gpio1` enabled. Naming lines 3, 4 and 6 of `gpio0`
  (`gpio-line-names`) lets user space find the voice lines.
- `hsspi` enabled, with pin groups for GPIO 123–127 (function 0) and 25
  (function 1); children on chip selects 1 (Si3050) and 2 (Si32261), both
  `silabs,si3210` for spidev, 1 MHz, `spi-cpol`, `spi-cpha`.
- The pin mux driver at `0xfffe813c` (`0xc`), with a default state putting
  GPIO 3, 4 and 6 on function 5.
- `brcm,bcm4908-misc-pcie-reset` at `0xfffe8180` (4), `#reset-cells = <1>`.
- `pmb0` widened to `0x4800c0`, size `0x40`, `#power-domain-cells = <1>`;
  `pmb1` disabled.
- `nand_controller` with `brcm,wp-not-connected`; its chip with
  `brcm,nand-ecc-use-strap` and **no** `nand-on-flash-bbt`; the partitions
  in the [README](README.md#flash-layout-nand-128-mb), all `read-only` but
  `image_update`, whose last 1 MB we make a partition of its own,
  `settings` (below).

## Saved settings

The root file system is in RAM, so settings need a place in flash. Ours is
a partition `settings` at `0x75e0000`, `0x100000` bytes: the end of stock's
`image_update`, which is then `0x3860000` bytes.

It isn't a file system. Each of the 8 erase blocks holds one copy:

| Offset | Contents |
|---|---|
| 0 | `V7610SET SEQ LENGTH MD5` and a newline, zeros to 2048 bytes |
| 2048 | a tar archive of `/run/settings`, `LENGTH` bytes, padded to a page |

`MD5` covers the text `SEQ LENGTH`, a newline and the archive.
- **Load:** the copy with a right MD5 and the highest `SEQ`.
- **Save:** erase the block after that one, write the new copy with `SEQ`
  + 1, read it back; if that fails, try the next block. The copy before
  stays until the save after. Use `nandwrite -N`, or it skips a bad block
  by writing into the next one.
- **Forget:** save without the item, then erase the other 7 blocks: they
  still hold it.

Tested with a copy cut off after its header and with resets during
continuous saving. A real power cut isn't tested. Writing a new image to
`image_update` leaves the settings as they were.

The 5 GHz access point's name, channel and key are kept there, and `/init`
starts it at boot. The key is the 256-bit one from `wpa_passphrase`
(hostapd's `wpa_psk=`), not the passphrase. It isn't encrypted, so whoever
can read the flash can join the network. `wpa_passphrase` (2.11) won't take
the passphrase from a pipe, only from a terminal or as an argument.

## SSH

Dropbear 2026.95 from [its release page](https://matt.ucc.asn.au/dropbear/releases/)
(SHA-256 and signature checked), cross-built static and soft-float:
`--enable-static`, without zlib, PAM, syslog, utmp, wtmp and lastlog;
programs `dropbear`, `dropbearkey` and `scp`.

- **Key login only, at build time.** In `localoptions.h`:
  `DROPBEAR_SVR_PASSWORD_AUTH 0`. We also turn off PAM, agent, TCP,
  stream-local and X11 forwarding, inetd mode, the message of the day and
  SFTP. Newer `scp` clients use SFTP, so they need `scp -O`.
- **An initramfs needs these** or logins fail: `/etc/passwd` with root
  (password `*`, home `/root`, shell `/bin/sh`), `/etc/group`,
  `/etc/shells` listing `/bin/sh`, devpts mounted, and `/` not writable by
  others (the kernel's root tmpfs starts with mode 1777: `chmod 755 /`).
- **LAN only:** `-l br0` (bind to the interface) and `-p 192.168.77.1:22`.
  The address alone isn't enough: Linux also accepts connections to it
  that arrive on other interfaces.
- **Keys in the [settings](#saved-settings):** `ssh/authorized_keys` and an
  Ed25519 host key, made on the board when the first key is added. Files
  mode 600, directory 700; server options `-D DIR -r HOSTKEY`.
- **No allowed key, no server.** We accept only lines of the form type,
  key, name (no options), and refuse RSA keys below 2048 bits.
- **Removing a key** erases the older settings copies and ends all open
  sessions. A script that does this inside an SSH session must ignore
  SIGHUP and SIGPIPE, or it dies before it restarts the server.

Tested: allowed key in; another key, another user and no key refused
(`publickey` is the only method offered); a connection from another
interface times out; host key and allowed keys survive a restart.

## Phones at boot

`/init` runs `voice boot` in the background after the saved settings, SSH
and Wi-Fi: reset the SLIC (`slic init`), then start our voice program
(`proslic sip`, see [si32260.md](si32260.md) and
[dect.md](dect.md#as-a-phone-line)) with its own session and its log in
`/tmp/voice.log`. Lines 1 and 2 are the phone ports, 3 the DECT handset;
`**n` calls line n. `voice down`/`up`/`restart`/`status` stop, start and
report; stopping it puts the ports in OPEN (the DECT base stays up, so a
handset shows the base but its calls go unanswered).

SIP accounts: a directory is built in `/run/voice` at each start, with
baresip's `config` from the image and `accounts` from
`/run/settings/voice/accounts` if it was saved (`voice accounts`, then
`settings save`; not encrypted), else the built-in lines 1-3 at
192.168.77.1 with no registration.

Tested on a RAM boot: running about 8 s after the kernel starts, the DECT
base and three lines up; a restart brings them back; calls between the
handset and a phone ring and cancel. Talking was tested before boot start
was added, with the same program. Flashed (kernel #107) and booted from
flash: the phones come up the same way.

## User space we use

busybox (Debian's static armel build), `iw` 6.9, hostapd and
wpa_supplicant 2.11 (static, `CONFIG_TLS=internal`, nl80211, 802.11n/ac),
mtd-utils 2.3.1, ethtool, tinyalsa 2.0.0. Debian's busybox looks for the
DHCP client script at `/etc/udhcpc/default.script`.

`/init` mounts proc, sysfs, devtmpfs and tmpfs, brings `eth0` up, bridges
`lan1`–`lan4` into `br0` with 192.168.77.1/24, brings `wan` up with no
address, and starts a shell. Firmware files go in
`/lib/firmware/brcm/`: see the radios' files and the Runner image.

## Boot and recovery

- Network-boot the ELF first; nothing in flash changes.
- Then write only the `image_update` partition
  ([mx30lf1g18ac.md](mx30lf1g18ac.md#writing)). The stock firmware in
  `image` stays and can be picked as "previous" in CFE.
- **A rare freeze (seen once, 2026-12-13, cause unknown):** one boot of 64
  stopped for good at `smp: Bringing up secondary CPUs ...`, with no
  "failed to come online", so CPU 0 itself was stuck. Only a power cycle
  helped. Mainline's `bcm63xx_pmb.c` polls the power status bits there with
  interrupts off and no limit; we now give up after 100000 polls and print
  the missing bit. 42 boots with that all came up and no limit was hit,
  which doesn't prove that the loops were the cause.
- Expect about 3 s of silence after "Starting program" while the kernel
  unpacks itself.
