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
`FW_VERSION_GET`, `SYS_START`, `PARAM_GET` `CORD_OPENREG`, `HS_REGISTERED`, `HS_IN_RANGE` and the result element
holds for our chip. The rest is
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

**Registering a handset, measured.** A Telstra 8950 handset (sold
paired with its own base) registered to ours:

| Direction | Event | Parameters |
|---|---|---|
| to chip | `CORD_OPENREG`, 9 | element 24 = 32-bit seconds; we sent 600 |
| from chip | 10 | element 22 = 0: registration open |
| from chip | 273 (`0x111`) | element 49 = 1, element 100 = 23 bytes (not known) |
| from chip | 146 (`0x92`) | element 63 = 10 bytes (not known) |
| from chip | 276 (`0x114`) | element 49 = 1 |
| from chip | 11 | element 75 = 1: registration closed, a handset registered |
| from chip | 273 | as above |
| from chip | `HS_IN_RANGE`, 8 | element 24 = 32 bits, 1 |
| from chip | `HS_REGISTERED`, 7 | element 15 = 14 bytes, first byte 1 (handset number), then the handset's identity; element 22 = 0 |

- **The window ends early.** Two tries with 600 s each closed with
  event 11, element 75 = 0, after at most about 5½ minutes, with no handset
  attempt. Keep the handset ready before opening, and reopen if needed.
  Event 9 can be sent again without restarting the base.
- **The chip reported nothing about a failed attempt.** A first try that
  ended in "Registration not possible" on the handset (its own base was
  still powered) left no trace on the serial line.
- **The registration is kept by the chip.** After a reset pulse, `HELLO`
  and `SYS_START`, it sends event 273 and `HS_IN_RANGE` (handset 1) within
  20 s, without any data from the host.
- On the handset: power off its own base, then Menu → Registration → OK,
  choose a free base number, and enter the PIN if asked (we don't know this
  chip's default; 0000 is common).
  Holding PAGE on the handset's own base only puts *that* base in
  registration mode.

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

1. Find out how a handset's voice reaches the PCM bus: time slots, with the
   SoC as clock master. Then calls (events 46-50, channels 61/65 in
   `dvf99.c`).
2. Learn to list and delete registered handsets.
3. Read the chip's marking.
