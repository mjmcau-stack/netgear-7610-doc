# DECT base: DSP Group DCX81

**Status:** identified; it answers on its UART (2026-12-13). Not driven yet.

A separate DECT/CAT-iq chip from DSP Group (now Synaptics) with its own
firmware, not the DECT core inside the BCM63138. Public: Synaptics'
[product brief](https://synaptics.com/sites/default/files/2022-08/synaptics-DCX81-product-brief.pdf)
(ARM9 baseband and radio, CAT-iq 2.x/3.0, ULE).

## How sure is this

| Claim | Evidence |
|---|---|
| A DSP Group chip with its CMBS firmware is fitted and runs | **Measured:** the message below |
| It's a DCX81 | Netgear's GPL code only: a start script says "CMBS democode for DCX81 test based on 63138" (stock has it too). The chip's marking hasn't been read; it isn't visible on the board photo, so probably under a heatsink or on the back |
| External, not the SoC's DECT core | The GPL build settings for this model (`BRCM_DRIVER_EXTERNAL_DECT`, `DNI_DSPG_DECT_LED_ENHANCEMENT`), and the measurement |

The GPL board table also lists the SoC's internal DECT channels. Ignore
that: the vendor code for an external chip never uses them.

## Connections

| Signal | Pin | Notes |
|---|---|---|
| Reset | GPIO 23 | active low; pin function 5. Reads high when we don't drive it |
| Chip to SoC | GPIO 27 (UART 2 SDIN) | pin function 3 |
| SoC to chip | GPIO 28 (UART 2 SDOUT) | pin function 3; not confirmed, nothing has answered yet |
| UART 2 | `0xfffe8620`, GIC SPI 33 | `serial1` in `bcm63138.dtsi`, `/dev/ttyS1`; 115200 8N1 |
| Voice | probably the PCM bus, GPIO 56-59 | **not checked** |
| DECT button | GPIO 35 | active low, `BTN_0` |
| DECT LEDs | 11, 12, 13 | [bcm63138.md](bcm63138.md#leds) |

GPIO 23 isn't LED 23: that one is on the shift registers.

## What it says

Hold reset low for 100 ms, release it, and the chip sends, every time:

```
da da da da  08 00  00 00  7d 00  00 00
```

This is DSP Group's CMBS serial format: four sync bytes `0xda`, then four
little-endian 16-bit words: length (8, the header itself), packet number,
command, and length of the parameters. So command `0x7d` with no
parameters. That it means "the chip has started" is inferred from when it
comes. The names of the words are from memory of the CMBS host software.

Sent without an answer: the same header with command `0xff00`, which we
believed to be "hello".

**Don't try command numbers blindly:** CMBS has commands that erase or
change the chip's EEPROM, which holds its radio calibration and identity
(RFPI).

## Stock software

The stock firmware (V7610-1TLAUS) was built without DECT support: no DECT
daemon or driver is on its file system, only the web pages, `dect_btn` and
settings. The GPL code has no CMBS source either; its start script copies a
test program `cmbs_tcx` if there is one.

## Next

1. Read the chip's marking.
2. Get the CMBS host software or its documentation from a source that may
   be used. With the command numbers: ask for firmware and hardware
   version, start the base, register a handset.
3. Find out how its voice reaches the PCM bus (time slots, clock master).
