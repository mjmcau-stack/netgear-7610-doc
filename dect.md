# DECT base: DSP Group DCX81

**Status:** identified; it answers version queries on its UART
(2026-12-13) and reports that its base has started. Whether the radio
transmits isn't checked; no handset tried.

A separate DECT/CAT-iq chip from DSP Group (now Synaptics) with its own
firmware, not the DECT core inside the BCM63138. Public: Synaptics'
[product brief](https://synaptics.com/sites/default/files/2022-08/synaptics-DCX81-product-brief.pdf)
(ARM9 baseband and radio, CAT-iq 2.x/3.0, ULE).

## How sure is this

| Claim | Evidence |
|---|---|
| A DSP Group chip with its CMBS firmware is fitted and runs | **Measured:** the messages below |
| It's a DCX81 | Netgear's GPL code only: a start script says "CMBS democode for DCX81 test based on 63138" (stock has it too). The chip's marking hasn't been read; it isn't visible on the board photo, so probably under a heatsink or on the back |
| External, not the SoC's DECT core | The GPL build settings for this model (`BRCM_DRIVER_EXTERNAL_DECT`, `DNI_DSPG_DECT_LED_ENHANCEMENT`), and the measurement |

The GPL board table also lists the SoC's internal DECT channels. Ignore
that: the vendor code for an external chip never uses them.

## Connections

| Signal | Pin | Notes |
|---|---|---|
| Reset | GPIO 23 | active low; pin function 5. Reads high when we don't drive it |
| Chip to SoC | GPIO 27 (UART 2 SDIN) | pin function 3 |
| SoC to chip | GPIO 28 (UART 2 SDOUT) | pin function 3; confirmed, it answers what we send |
| UART 2 | `0xfffe8620`, GIC SPI 33 | `serial1` in `bcm63138.dtsi`, `/dev/ttyS1`; 115200 8N1 |
| Voice | probably the PCM bus, GPIO 56-59 | **not checked** |
| DECT button | GPIO 35 | active low, `BTN_0` |
| DECT LEDs | 11, 12, 13 | [bcm63138.md](bcm63138.md#leds) |

GPIO 23 isn't LED 23: that one is on the shift registers.

## Protocol: CMBS

The best public description is in a project for a Gigaset phone with a
similar chip (DVF9919):
[audio-dect.md](https://github.com/armSeb/maxwell10_work/blob/main/docs/en/audio-dect.md)
and its
[dvf99.c](https://github.com/armSeb/maxwell10_work/blob/main/tools/dvf99/dvf99.c).
It has the message format, event and element numbers, start-up, calls and
handset registration. What it says about framing, `TARGET_UP`, `HELLO`,
`FW_VERSION_GET`, `SYS_START`, `PARAM_GET` and the result element holds
for our chip. The rest is
untested here.

A message is `da da da da`, then little-endian 16-bit words: length (8 +
parameters), packet number (0), event, parameter length; then elements:
type, length (16 bits each), value.

**Start-up, measured.** Hold reset low for 100 ms and release it. Unlike
the Gigaset's chip, ours needs no boot command:

| Direction | Event | Parameters |
|---|---|---|
| from chip | `TARGET_UP`, 125 (`0x7d`) | none |
| to chip | `HELLO`, `0xff01` | none |
| from chip | `HELLO_RPLY`, `0xff02` | `66 03 08 00 00`: DECT stack 3.66, build 8 |
| to chip | `SYS_START`, 25 | none |
| from chip | `SYS_START_RES`, 26 | element 22 = 0: good |

Nothing more came in 20 s: no second `TARGET_UP`, and **no request for
EEPROM data** as on the Gigaset. So this chip keeps its own.

**Parameters, measured after `SYS_START`.** `PARAM_GET` (event 13, reply
14) with element 16: number (8 bits), type (8 bits, 0), data length (16
bits, 0 in the request), data.

| Number | Reply | Meaning (names inferred) |
|---|---|---|
| 1 | 5 bytes, set, unique to the unit | RFPI, the base's identity |
| 3 | 1 byte, `0x1f` on ours | RVREF, calibration |
| 4 | 1 byte, `0x2f` on ours | RXTUN, calibration (crystal) |
| 9 | 1 byte, 0 | test mode |
| 2, 7, 8, 10, 11, 12 | result 1 | – |

The names come from the order of the RFPI, RVBG, RVREF and RXTUN commands
in Netgear's `cms_msg.h` and from memory of the CMBS software. **Never set
1, 3 or 4:** the values are per unit, and we know of no backup.

**Stopping the base:** pulse the reset line. Restarting the SoC doesn't
reset this chip.

**Versions, measured.** `FW_VERSION_GET` is event 23, its reply 24. It
needs element 20 (found by trying; not in that project): module (8 bits)
and version (16 bits, 0 in the request). Without it there is no answer.
The reply has element 20 filled in and element 22, result: 0 is good.

| Module | Version | Meaning |
|---|---|---|
| 0 | `0x0366` | DECT stack |
| 1 | `0x5027` | not known |
| 2 | `0x0974` | not known |
| 3 | `0xe780` | not known |
| 4 | `0x0050` | not known |
| 5 | `0x0008` | equals the stack's build number |
| 6 | `0x000d` | not known |
| 7-15 | – | result 1 (no such module) |

**Before going further:**
- **`HELLO` can carry PCM bus settings** (6 bytes). The first says who
  drives the clock: 0 is the DECT chip, 1 the host. The Gigaset project
  uses 0. Don't do that here: if the bus is shared, as we think, the DECT
  chip would drive the clock against the SoC. An empty `HELLO` sets
  nothing.
- Don't try unknown event numbers.

## Stock software

The stock firmware (V7610-1TLAUS) was built without DECT support: no DECT
daemon or driver is on its file system, only the web pages, `dect_btn` and
settings. The GPL code has no CMBS source either; its start script copies a
test program `cmbs_tcx` if there is one.

DSP Group published `cmbs_tcx` for Linux on ARM, as a binary, in its
[ULE starter kit](https://github.com/DSPGroup/ule-starterkit/releases)
(according to the
[HANFUN-IoTivity](https://github.com/ULE-Alliance/HANFUN-IoTivity) notes;
we haven't downloaded it).

## Next

1. Open registration (event 9, see `dvf99.c`) and register a handset.
2. Find out how its voice reaches the PCM bus: time slots, with the SoC as
   clock master.
3. Read the chip's marking.
