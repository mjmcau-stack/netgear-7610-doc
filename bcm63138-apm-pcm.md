# BCM63138 APM: PCM (TDM) voice interface and its IUDMA

**Status:** working. Our ALSA driver `sound/arm/bcm63138-pcm.c` (patch
`0009`) gives card `bcm63138`, one PCM device, playback and capture,
2 channels (left = phone line 1, right = line 2), 8 kHz, S16_LE. It
carries the audio of the Si32261 SLIC ([si32260.md](si32260.md)): dial
tone, DTMF, ringback, and SIP calls through baresip.

The APM (audio processor module) is at `0x80100000` (`0x1000`). Its
PCM block makes the PCLK and FSYNC the SLIC needs, and its IUDMA moves the
samples.

## Power

PMB bus 1, device 0 (`BCM_PMB_APM`, patch `0005`): five zones (main,
audio, PCM, HVG, BMU), each powered on and waited for, then soft resets
0–5 pulsed (`sr_control` = `0x3f` for 10 ms, then 0): 200 MHz, BMU,
HVG A/B, PCM, audio. As the vendor `pmc_apm_power_up()`.
**Never power it off:** the SLIC's PLL runs from PCLK, and the SLIC stops
answering without it.

## Registers (offsets from the APM base)

| Register | Offset | Value / use |
|---|---|---|
| `APM_CTRL_A` | `0x004` | set bits 8–9 |
| `APM_CTRL_B` | `0x008` | clear bits 8–9 |
| `PCM_CTRL` | `0x200` | `0x23a00101` (vendor value, board flags 0), then bit 31 = enable; reads `0xa3a00101` running |
| `PCM_CHAN_CTRL` | `0x204` | channel enables, `0xffff` as stock |
| `PCM_INT_MASK` | `0x20c` | |
| `PCM_NCO_FCW` | `0x210` | `0xa7c5ac47`: 131.072 MHz (64 × 2.048 MHz) from the 200 MHz APM clock |
| `PCM_NCO_MUX` | `0x214` | `0x40000000` |
| `PCM_NCO_LOAD` | `0x218` | strobe `0xb0`, `0x30`, `0x70`, `0x30` |
| PCM PLL | `0x144`–`0x154` | unused: the V7610 passes board flags 0–2, so the NCO runs from the APM clock |
| `PCM_SLOT_ALLOC` | `0x240` | 16 words, one nibble per timeslot: `0x8 | channel` at bit `(7 − ts % 8) × 4` of word `ts / 8` |

Notes:
- **Write the slot table before enabling PCM.** Written while enabled it
  reads back 0. Oddly it still reads 0 even when written first, yet it
  works: left clear, every sample is 0.
- The other two NCO reference modes of the vendor `pcm63138_init()` don't
  work here: mode 2 leaves the SLIC's battery at 0 V, mode 1 hangs its
  init.

The bring-up is the vendor `pcm63138_init()`, decoded from the closed
`endpointdd.ko` (it keeps its symbols).

## IUDMA (at APM `+0x800`)

| Register | Offset from APM | |
|---|---|---|
| `DMA_CFG` | `0x800` | bit 0 master enable |
| `DMA_CHAN_RESET` | `0x834` | |
| `DMA_GLB_INT_MASK` | `0x844` | |
| channel c config | `0xa00 + c × 0x10` | bit 0 enable; `+0x4` interrupt status, `+0x8` interrupt mask (bit 0 buffer done), `+0xc` max burst |
| channel c state RAM | `0xc00 + c × 0x10` | `+0x0` ring base, `+0x4` state, `+0x8` length, `+0xc` current buffer |

- **RX is channel 4, TX channel 5**, max burst 4.
- **Descriptor:** word 0 = length `<< 16` | status, word 1 = buffer
  address. Status: OWN `0x8000`, EOP `0x4000`, SOP `0x2000`, WRAP
  `0x1000`.
- **Interrupt:** GIC SPI 116 (`INTERRUPT_ID_PCM_0`), the IUDMA RX
  interrupt, about once per 5 ms buffer. Found by requesting SPI 43, 116
  and 117 and counting: only 116 fires.
- Our rings: 16 descriptors × 640 bytes (5 ms) per direction, running
  continuously from probe, converted to and from the ALSA buffer on each
  RX interrupt. Without an interrupt in the device tree the driver polls
  every 2 ms.

## Frame layout (measured)

- 64,000 16-bit words per second: **16-word groups at 4 kHz** (250 µs).
- PCM channel c carries **two consecutive 8 kHz samples** in words 2c and
  2c + 1. Line 1 = words 0–1, line 2 = words 2–3; words 8–15 (channels
  4–7) are zero.
- Samples are **big-endian 16-bit linear**.
- TX uses the same layout.
- The SLIC sends line 1 on timeslot 5 and line 2 on timeslot 6 (stock
  board table); the slot table maps them to PCM channels 0 and 1
  (`brcm,timeslots = <5 6>`).

Proven with a capture of all 12 DTMF keys decoded exactly, and
corr(w2[f], w3[f]) = 0.587 = corr(w3[f], w2[f + 1]).

## Pins

PCM on GPIO 56–59 (PCLK, FSYNC, SDIN, SDOUT), function 1. CFE doesn't mux
them on a NAND boot.

## Device tree

```dts
pcm: pcm@100000 {			/* under axi@80000000 */
	compatible = "brcm,bcm63138-pcm";
	reg = <0x100000 0x1000>;
	interrupts = <GIC_SPI 116 IRQ_TYPE_LEVEL_HIGH>;
	power-domains = <&pmb0 BCM_PMB_APM>;
	pinctrl-names = "default";
	pinctrl-0 = <&pcm_pins>;
	brcm,timeslots = <5 6>;
};
```

## User space notes

- tinyalsa 2.0.0 on this kernel can't mmap the status/control pages and
  falls back to `SNDRV_PCM_IOCTL_SYNC_PTR`; its `pcm_state()` and
  `pcm_start()` then hand the kernel a stale `appl_ptr`, so capture
  returns old data and playback never starts. Fix: read `appl_ptr` back
  (`SNDRV_PCM_SYNC_PTR_APPL`) except in mmap mode (bring-up tree,
  `tools/tinyalsa/0001-…`).
- Start capture explicitly (`pcm_start()`): tinyalsa's start threshold
  (320 frames) is above 160-frame reads.
- Test: `tinycap /tmp/x.wav -D 0 -d 0 -c 2 -r 8000 -b 16 -t 5`.

## Sources

- Vendor: `pmc_apm.c` (GPL, power-up), `pcm63138_init()` in
  `endpointdd.ko` (closed, read by disassembly), `boardparms_voice.c`.
