# Netgear V7610: hardware notes

> **Disclaimer:** these notes are provided as is, with no warranty of any
> kind, express or implied, and no guarantee that anything in them is
> accurate, complete or safe to act on. Any use of them, including
> opening, modifying, flashing or connecting to the hardware described,
> is entirely at the reader's own risk.

These notes describe the hardware of the Netgear V7610 (model
V7610-1TLAUS, hardware version 2), a VDSL2/ADSL2+ modem router with Wi-Fi,
two analogue phone ports and DECT. They hold what has been worked out
while bringing up mainline Linux on it. Every fact here was either
measured on this board or read from public source code, and each file
says which.

![The V7610 with its top cover off and a USB-serial adapter on the console header](netgear-7610-board-with-serial-adapter.jpg)

The V7610 with its top cover off. The serial console header is J2, the small
4-pin header left of the large heatsink; three wires (yellow, orange,
red) run from it to a USB-serial adapter on the left. The rear panel is
along the bottom edge: phone and DSL jacks, USB, the four yellow LAN
ports, the red WAN port and power. The Wi-Fi antennas are along the top.

<img src="netgear-7610-front-leds.png" width="140" alt="The V7610's front panel: Telstra logo lit blue, then Internet, WAN, Voice, Wi-Fi On/Off, WPS and DECT">

The front panel, running our Linux: the Telstra logo is the power LED, here
blue. Below it are the Internet, WAN and Voice LEDs, then three buttons,
Wi-Fi On/Off, WPS and DECT, each with its own LED. All but the logo are off
here. [bcm63138.md](bcm63138.md#leds) says how to drive them.

## How to use these notes

**There is no source code here, and ours isn't published.** The notes are
meant to be enough to write it again: registers, start-up order, data
layouts and procedures that we worked out are written out in full. Where
something is already public, such as a mainline Linux driver or Broadcom's
GPL SDK, the notes name the file to read and describe only what differs.
"Our driver" or "our firmware" in these files means that unpublished code.

Start with [linux.md](linux.md): what to build, what mainline lacks, in
which order, and the kernel options that matter. Then take one part's
file at a time.

Three things can break the unit or hang it, so read these first:
- Write only the `image_update` flash partition; never CFE
  ([mx30lf1g18ac.md](mx30lf1g18ac.md), [cfe.md](cfe.md)).
- Don't sweep the Runner's address range, and leave EMAC 0's UniMAC alone
  ([bcm63138-rdp-registers.md](bcm63138-rdp-registers.md)).
- Don't touch the BCM43602's MAC registers from the host
  ([bcm43602.md](bcm43602.md#access-rules-learned-the-hard-way)).

## Parts

| Part | Role | File | Status |
|---|---|---|---|
| Broadcom BCM63137 B0 (BCM63138 family) | SoC: 2 × Cortex-A9, DSL, Runner, switch, USB, PCIe | [bcm63138.md](bcm63138.md) | boots mainline Linux |
| ↳ Runner data path + Starfighter 2 switch + GPHYs | Ethernet: 4 LAN + 1 WAN, 1 Gb/s | [bcm63138-ethernet.md](bcm63138-ethernet.md) | working (own driver + changed `bcm_sf2`); register values in [bcm63138-rdp-registers.md](bcm63138-rdp-registers.md) |
| ↳ USB 2.0/3.0 host | back and side sockets | [bcm63138-usb.md](bcm63138-usb.md) | back socket works, side doesn't |
| ↳ PCIe Gen2 root complex (2 ports) | the two Wi-Fi radios | [bcm63138-pcie.md](bcm63138-pcie.md) | working (changed `pcie-brcmstb`) |
| ↳ APM PCM/TDM block | voice audio to the SLIC | [bcm63138-apm-pcm.md](bcm63138-apm-pcm.md) | working (own ALSA driver) |
| ↳ VDSL2/ADSL2+ PHY | DSL | [bcm63138.md](bcm63138.md#dsl) | not started |
| Broadcom BCM43602 | 2.4 GHz Wi-Fi, 3×3 802.11ac (PCIe port 1) | [bcm43602.md](bcm43602.md) | brcmfmac works; own firmware + mac80211 driver works |
| Broadcom BCM4366 rev 3 (B1) | 5 GHz Wi-Fi, 4×4 802.11ac (PCIe port 0) | [bcm4366.md](bcm4366.md) | works on stock firmware: channels 36–165, AP at 80 MHz |
| Silicon Labs Si32260/Si32261 | 2 × FXS ProSLIC (phone ports) | [si32260.md](si32260.md) | working (ring, dial tone, DTMF, SIP calls) |
| Silicon Labs Si3050 | FXO DAA (LINE jack) | [si3050.md](si3050.md) | reset released only |
| Broadcom BCM6303 | DSL line driver | [bcm6303.md](bcm6303.md) | not started |
| DSP Group DCX81 | DECT base for handsets | [dect.md](dect.md) | a handset registers and calls the base; voice both ways over PCM |
| Macronix MX30LF1G18AC | 128 MB SLC NAND | [mx30lf1g18ac.md](mx30lf1g18ac.md) | read and `image_update` write work |
| DDR3 | 256 MB DDR3-1600 CL11 | [below](#memory) | set up by CFE |
| Linux | kernel, device tree, user space | [linux.md](linux.md) | 7.3.6 boots from flash |
| CFE boot loader | Broadcom CFE 1.0.38-116.228 in NAND block 0 | [cfe.md](cfe.md) | used as is, never rewritten |

## Block diagram

```
                     ┌──────────────── BCM63137 B0 ────────────────┐
 serial 115200 8N1 ──┤ UART0 (0xfffe8600)                          │
 128 MB NAND ────────┤ NAND controller (BCH-4, 2 KB pages)         │
 256 MB DDR3 ────────┤ memory controller                           │
 DSL line ── BCM6303 ┤ VDSL2/ADSL2+ PHY  (no driver)               │
                     │                                             │
 LAN1..LAN4 ─ quad GPHY (MDIO 8-11) ─┐                             │
 WAN ──────── GPHY4      (MDIO 12) ──┤ SF2 switch ─ IMP port 8 ─ UniMAC 1 ─ Runner ─ DDR ─ CPU
                                     │  (crossbar for ports 3 and 4)
 USB back socket (port 1) ───────────┤ USB host: EHCI/OHCI/xHCI    │
 USB side socket (port 2, dead) ─────┤                             │
 PCIe port 0 ─ BCM4366 (5 GHz) ──────┤ PCIe RC 0 (0x80060000)      │
 PCIe port 1 ─ BCM43602 (2.4 GHz) ───┤ PCIe RC 1 (0x80070000)      │
 phone 1, phone 2 ─ Si32261 ─ PCM ───┤ APM PCM block + IUDMA       │
                    └──── SPI CS2 ───┤ HS-SPI                      │
 LINE jack ─ relay ─ Si3050 ─ CS1 ───┤                             │
 DECT ─ DCX81 ─ GPIO 23, 27, 28 ─────┤ UART 2                      │
 LEDs ─ serial shift register ───────┤ GPIO 0-2 and 8-13           │
 buttons: reset, Wi-Fi, DECT ────────┤ GPIO 32, 26, 35             │
                     └─────────────────────────────────────────────┘
```

## Memory

- **RAM:** 256 MB DDR3-1600 CL11 at physical 0 (CFE's boot log:
  "DDR3-1600 CL11 256MB", DDR clock 0x31f = 799 MHz). CFE sets up the
  memory controller; Linux needs nothing.
- **Reserved by the stock firmware**, and to be kept as `no-map`
  regions in the device tree:

  | Region | Size | Use |
  |---|---|---|
  | `0x0fe00000` | 2 MB | DSL PHY (stock); our PCM test rings used it during bring-up |
  | `0x0ea00000` | 20 MB | Runner TM pool (packet buffers) |
  | `0x0e600000` | 4 MB | Runner MC pool (multicast) |

  The Runner firmware image is generated for those addresses and sizes
  (see [bcm63138-ethernet.md](bcm63138-ethernet.md)).

## Address map (what we use)

| Base | Size | Block | Notes |
|---|---|---|---|
| `0x80000000` | – | AXI bus | `axi@80000000` in mainline `bcm63138.dtsi` |
| `0x80060000` | `0xa000` | PCIe RC 0 | window `0x90000000`, 256 MB |
| `0x80070000` | `0xa000` | PCIe RC 1 | window `0xa0000000`, 256 MB |
| `0x80080000` | `0x40000` | SF2 switch core | |
| `0x8000c200` | `0x100` | USB control (PHY) | |
| `0x8000c300` | `0x100` | EHCI | |
| `0x8000c400` | `0x100` | OHCI | |
| `0x8000d000` | `0x1000` | xHCI | |
| `0x800c0000` | `0x1000` | SF2 "reg" block | PHY control, crossbar, LEDs, MDIO at `+0x3c0`, interrupt controllers at `+0x340`/`+0x380` |
| `0x80100000` | `0x1000` | APM (audio, PCM, IUDMA at `+0x800`) | |
| `0x80200000` | `0x100000` | RDP: Runners, BPM, SBPM, IH, BBH, UniMACs | **don't sweep with `devmem`** |
| `0x804800c0` | `0x40` | PMB masters (both buses) | power domains, block resets |
| `0xfffe8000` | – | peripheral bus (`ubus@fffe8000`) | |
| `0xfffe8100` | `0x28` | GPIO: direction `+0x100`–`0x110`, data `+0x114`–`0x124`, 32 pins per word | mainline `brcm,bcm6345-gpio` |
| `0xfffe8300` | `0x28` | hardware RNG | `iproc-rng200` |
| `0xfffe813c` | `0xc` | GPIO test port (pin mux) | see [bcm63138.md](bcm63138.md#pin-mux) |
| `0xfffe8180` | 4 | MISC PCIe control (PERST#) | one active-low bit per port |
| `0xfffe8600` | – | UART0 | `bcm63xx_uart`, console |
| GIC | – | distributor `0x8001f000`, CPU interface `0x8001e100` | the stock log shows them at virtual `fc01f000`/`fc01e100` |

## Interrupts (GIC SPI numbers)

| SPI | Source |
|---|---|
| 46 | Runner interrupt 0 (CPU RX ring 0) |
| 58, 59 | SF2 switch interrupt controllers 0 and 1 |
| 60 | PCIe RC 0 (INTA–D all routed here) |
| 61 | PCIe RC 1 |
| 72 | OHCI |
| 73 | EHCI |
| 74 | xHCI |
| 116 | APM PCM IUDMA (`INTERRUPT_ID_PCM_0`); 43 and 117 never fire |

## GPIOs and pins

| GPIO | Use | Polarity | Pin function |
|---|---|---|---|
| 0–2 | LED serial shift registers (data, clock, latch) | – | alt1 |
| 3 | voice relay: phone port 1 from LINE jack to SLIC | active high | alt5 (GPIO) |
| 4 | Si32261 SLIC reset | active low | alt5 |
| 6 | Si3050 DAA reset | active low | alt5 |
| 8–13 | Internet and DECT LEDs ([bcm63138.md](bcm63138.md#leds)) | active low | alt4 (LED controller) |
| 23 | DECT chip reset | active low | alt5 |
| 25 | HS-SPI chip select 2 (SLIC) | – | alt1 |
| 26 | Wi-Fi button | active low | GPIO |
| 27, 28 | UART 2 to the DECT chip: RX, TX | – | alt3 |
| 32 | reset button | active low | GPIO |
| 34 | Telstra logo LED, adds red | active high | alt5 |
| 35 | DECT button | active low | GPIO |
| 56–59 | PCM: PCLK, FSYNC, SDIN, SDOUT | – | alt1 |
| 63 | Telstra logo (power) LED, blue | active high | alt5 |
| 123–127 | HS-SPI CLK, MOSI, MISO, SS0, SS1 (DAA on SS1) | – | alt0 |
| 133 | USB port 1 power enable | active high | USB function |
| 134, 135 | USB port 2 fault, power enable | – | never muxed by stock; see [bcm63138-usb.md](bcm63138-usb.md) |

Source: the stock board table (`boardparms.c` and `boardparms_voice.c` in
Netgear's GPL code, board `V7610`, voice board `SI32260_3050`), checked on
the board.

## Flash layout (NAND, 128 MB)

| Partition | Offset | Size | Contents |
|---|---|---|---|
| `nvram` | `0x0000000` | 128 KB | CFE ROM, NVRAM settings at `0x10000` (board id, MACs, boot settings) |
| `image` | `0x0020000` | `0x3d60000` | stock firmware: JFFS2 with `cferam.002` + `vmlinux.lz` + rootfs |
| `image_update` | `0x3d80000` | `0x3960000` | second image slot (stock backup; now our Linux, `cferam.003`, with our [settings](linux.md#saved-settings) in the last 1 MB) |
| `unused` | `0x76e0000` | 128 KB | |
| `misc1` | `0x7700000` | 4 MB | Netgear data |
| `data` | `0x7b00000` | 4 MB | Netgear data (JFFS2) |
| `bbt` | `0x7f00000` | 1 MB | bad block tables (last two blocks) |

The layout is the stock kernel's MTD table. How CFE picks an image is in
[cfe.md](cfe.md). Only `image_update` has ever been written by us.

## Console and boot

[v7610-startup.txt](v7610-startup.txt) is the **original boot log** of
the unit as it came, captured on the serial console: CFE ROM and RAM,
then the stock Linux 3.4.11-rt19 (Netgear firmware) up to its `Login:`
prompt. It's useful for the stock driver messages, CFE's settings and
the board's probe order. The unit's MAC address and its WPS device PIN
are masked (`xx:xx:xx:xx:xx:xx`, `XXXXXXXX`); everything else is as
captured.

- **Serial:** 3.3 V UART at 115200 8N1 on header **J2**, the 4-pin
  header just left of the large heatsink (see the photo). CFE stops at
  `*** Press any key to stop auto run ***`.

  | J2 pin | Signal | Connect to the adapter's |
  |---|---|---|
  | 1 (marked "1" on the silkscreen, the end towards the antennas) | GND | GND |
  | 2 | TX (board → adapter) | RXD |
  | 3 | RX (adapter → board) | TXD |
  | 4 (the end towards the rear panel) | not used | – |

  Worked out on 2026-12-12 from the photo of the working setup: the
  CP2102 adapter's GND, RXD and TXD go by the yellow, orange and red
  wires to J2 pins 1, 2 and 3, and the console works both ways with that
  wiring. Pin 4 hasn't been measured; leave it unconnected (it may be a
  supply rail). Don't connect the adapter's 5 V or 3V3 pins.
- **Network boot:** at `CFE>`, `r HOST:FILE` runs an ELF over TFTP; the
  ELF loads at `0x04000000`. Details in [cfe.md](cfe.md).
- **Mainline Linux 7.3.6** boots with `console=ttyS0,115200
  earlycon=bcm63xx_uart,0xfffe8600`, both A9 cores (`bcm63xx_smp.c`),
  NAND, GPIO, buttons, front LEDs and the hardware RNG all with mainline
  drivers and `arch/arm/boot/dts/broadcom/bcm63138.dtsi`. The A9s have
  no FPU (`Features: half fastmult edsp tls`), so user space is
  soft-float (`armel`).

## Public source code that helps

| Source | What's useful in it |
|---|---|
| Mainline Linux | `bcm63138.dtsi`, `bcm63xx_uart`, `brcmnand`, `bcm6345-gpio`, `bcm-pmb`, `bcm_sf2`/`b53`, `phy-brcm-usb`, `pcie-brcmstb`, `brcmfmac`, `brcmsmac` and `b43` (D11 MAC knowledge) |
| Netgear GPL code for the V7610 (`bcm963xx_.L._consumer.tar.gz`, md5 `2835e56ded80258dc2bc81170331e8d7`) | SDK 4.16L04 as shipped: board tables (`boardparms`), kernel 3.4.11-rt19, init scripts, the stock module list. Closed parts (Runner `rdpa`, voice `endpointdd`, Wi-Fi `wl`, DSL) are binaries only |
| [smx-smx/bcm63138](https://github.com/smx-smx/bcm63138) | OpenWrt-style tree around Broadcom SDK 4.16L05 (`extern/broadcom-bsp-4.16L05`, from the ASUS DSL-AC88U GPL). Its Runner data-path init (`shared/opensource/drv/dpi/bcm63138_data_path_init.c`) and `rdd` headers are what our Ethernet driver was generated from |
| [RMerl/asuswrt-merlin](https://github.com/RMerl/asuswrt-merlin) | Broadcom `bcmsrom_tbl.h` (ISC licence): the SROM layout used to turn the Wi-Fi calibration maps into NVRAM text |
| [seemoo-lab/nexmon](https://github.com/seemoo-lab/nexmon) | `b43-dasm`/`b43-asm` for D11 microcode; firmware analysis background |
| [seemoo-lab/d11-emu](https://github.com/seemoo-lab/d11-emu) | D11 microcode emulator (background only) |
| [olforu/study](https://github.com/olforu/study) `proslic_api/` | Silicon Labs ProSLIC API 9.2.0 source and Si3226x patches |

## Binary-only pieces

Nothing here is a copy of them; each file says where to get or extract
them and gives the md5 of the result:
- Wi-Fi firmware for both radios (linux-firmware), and their board
  calibration maps (stock rootfs): [bcm43602.md](bcm43602.md),
  [bcm4366.md](bcm4366.md).
- The Runner microcode, built into our firmware image from the SDK:
  [bcm63138-ethernet.md](bcm63138-ethernet.md).
- The BCM43602's ROM, read from the chip: [bcm43602.md](bcm43602.md).
- The Si3226x DSP patch (a generated C array): [si32260.md](si32260.md).
- CFE's RAM stage `cferam.002`: [cfe.md](cfe.md).

Values read from Broadcom's firmware (microcode, PHY tables, channel
tables, register traces) are not written down here. The notes say how to
regenerate them from your own copy.

## Getting the stock files

- **NAND dump:** `cfetool.py` ([Noltari/cfetool](https://github.com/Noltari/cfetool))
  reads the flash through CFE's `dm` command over the serial console:
  about 52 s per 128 KB block, about 15 hours for the whole chip. Our
  dump: 134,217,728 bytes; it holds this unit's MACs, so its md5 is
  unit-specific.
- **Stock rootfs:** the `image` partition (offset `0x20000`) is a
  little-endian JFFS2 with 128 KiB erase blocks; `jefferson` extracts it.
  It holds `cferam.002`, `vmlinux.lz`, `/etc/wlan/*_map.bin` and the
  kernel modules under `/lib/modules/3.4.11-rt19/extra/`.

## Board facts from CFE

- Chip ID `BCM63137B0`, "ARM Cortex A9 Dual Core: 1000MHz"
  (`/proc/cpuinfo`: ARMv7 `414fc091`, revision 1).
- CFE version 1.0.38-116.228 for BCM963138 (32bit,SP,LE).
- Board id `V7610`, 11 MAC addresses from the base MAC in NVRAM, voice
  board `SI32260_3050`.
- NAND reported as "MXIC MX30LF1G08AA, id 0xc2f1", but the full ID
  `c2 f1 80 95` is the MX30LF1G18AC's (see
  [mx30lf1g18ac.md](mx30lf1g18ac.md)).

## Test equipment used

- A Mac with a USB Ethernet adapter (ASIX AX88179) on `lan4`.
- A USB-serial adapter for the console.
- An RT3070 USB Wi-Fi dongle (148f:3070, `rt2800usb`, firmware
  `rt2870.bin` from linux-firmware) in the back USB socket, as a station,
  AP or monitor for testing the BCM43602.
- A Realtek RTL8851BU USB Wi-Fi 6 dongle (2.4/5 GHz, one stream, 80 MHz),
  as a station for testing the BCM4366. It plugs in as a driver CD
  (`0bda:1a2b`, "Realtek DISK"), which Linux's usb-storage ignores on
  purpose. A SCSI START STOP UNIT with the eject bit (command bytes `1b 00
  00 00 02 00` in a USB mass-storage command block, to bulk endpoint 5
  through `/dev/bus/usb`; what `usb_modeswitch -K` does) turns it into
  `3625:010b`. Needed after every plug-in or reboot. Driver: mainline
  `rtw89` (`rtw89_core`, `rtw89_usb`, `rtw89_8851b`, `rtw89_8851bu`,
  built as modules). Firmware: `rtw89/rtw8851b_fw-1.bin` 0.29.41.5 from
  linux-firmware, md5 `288ab8378f14f517b7a3ce881e27c6da`.

## Keeping these notes current

Whenever something new is found about a part (a register, a quirk, a
test result, a firmware file), add it to that part's file straight away,
with the date, in enough detail to be used without any code. Never add
values read from Broadcom's closed firmware, passphrases, or the unit's
MAC addresses.
