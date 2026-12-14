# DECT base: DSP Group DCX81

**Status:** working for calls from a handset (2026-12-14): a GAP handset
registers, calls the base, and voice goes both ways over the PCM bus,
clean, with the SoC as clock master. Keypad digits arrive; the base can
ring a handset, and the handset answered with audio. As line 3 of our
voice program it calls and is called by the phone ports, and through SIP.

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
| Voice | the shared PCM bus, GPIO 56-59 | **measured:** 16-bit timeslot 0; the SLIC uses 5 and 6 |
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

**Voice, measured.** The PCM bus is shared with the Si32261 SLIC
([si32260.md](si32260.md)), and the SoC drives PCLK (2.048 MHz) and FSYNC
for both ([bcm63138-apm-pcm.md](bcm63138-apm-pcm.md)). A frame is 32 bytes
= 16 slots of 16 bits. Netgear's board table
(`g_iDectStdCfg` in the GPL `boardparms_voice.c`) puts four narrowband
DECT lines on 16-bit slots 0-3, 16-bit linear, big-endian; we use the
same.

`HELLO` with 6 bytes of PCM settings, sent after `TARGET_UP`:

| Byte | Value | Meaning |
|---|---|---|
| 0 | **1** | who drives the clock: 0 = DECT chip, **1 = host**. Never 0 here: the chip would drive the clock against the SoC |
| 1 | 3 | speed: 2.048 MHz |
| 2 | 3 | frame sync type (the Gigaset project's value, "long"); worked first time, other values not tried |
| 3-4 | `0x000f` | slots the chip may use, little-endian; covers 16-bit slots 0-3 whether the unit is a byte or a 16-bit slot, and keeps the SLIC's 5 and 6 out |
| 5 | 0 | flow control: none |

The reply is the same `HELLO_RPLY` as with an empty `HELLO`. A registered
handset reports in range (event 8) within seconds of `SYS_START`.

**A call from the handset** (green key). New elements: 1 call instance
(32 bits), 5 call progress (8 bits), 8 release reason, 9 call state,
10 media channel (9 bytes: channel 32 bits, slot mask 32 bits, type 8
bits, 0 = PCM), 12 media descriptor (codec, count, then that many codecs;
6 = 16-bit linear 8 kHz).

| Direction | Event | Parameters |
|---|---|---|
| from chip | `CALL_ESTABLISH`, 46 | element 1 = call instance (1 for the first call) and others |
| to chip | `CALL_PROGRESS`, 47 | element 1; element 12 = `06 01 06`; element 5 = 2 (proceeding) |
| from chip | `CALL_MEDIA_UPDATE`, 54 | element 1; element 10 = channel 0, mask 0, type 0 |
| to chip | `CALL_ANSWER`, 48 | element 1 |
| to chip | `CHANNEL_START`, 61 | element 10 = channel 0, mask **`0x00000003`**, type 0 |
| from chip | `CALL_STATE`, 45 | element 1; element 9 = `00 03 03 01 00 00` |
| from chip | `CHANNEL_START_RES`, 62 | element 22 = 0 |
| | | *talking* |
| from chip | `CALL_STATE`, 45 | element 9 = `00 03 00 00 00 00` (handset hung up) |
| from chip | `CALL_RELEASE`, 49 | element 1; element 8 = 5 bytes of 0 |
| to chip | `CHANNEL_STOP`, 65 | element 10 = channel 0, mask 0, type 0 |
| to chip | `CALL_RELEASECOMPLETE`, 50 | element 1 |
| from chip | `CHANNEL_STOP_RES`, 66 | element 22 = 0 |

The chip's `CALL_ESTABLISH` also carries element 2, the caller:
`0b 00 01 31` = type `0x0b` (a handset), presentation 0, length 1, then
the handset number in ASCII ("1"); and element 12 = `06 04 06 02 01 07`
(preferred codec 6, then 4 codecs it offers).

**Keypad digits, measured.** Each key pressed during a call comes as
`CALL_INBANDINFO`, event 51: element 1 = call instance, element 6 = `02`,
length (1), then the key in ASCII. Digits typed before the green key
come the same way, one message each, right after the channel starts; the
`CALL_ESTABLISH` doesn't carry them. Two tests: "123" typed first, and
"456" typed during the call.

**Calling a handset (ring), measured.** The host picks the call
instance (we used `0x100`; the chip numbers its own calls from 1):

| Direction | Event | Parameters |
|---|---|---|
| to chip | `CALL_ESTABLISH`, 46 | element 1 = instance; element 2 (caller) = `00 00`, length, ASCII digits (we sent "123"); element 4 (called) = `0b 00 01 31` (handset 1, as the chip writes it); element 12 = `06 01 06` |
| from chip | `CALL_PROGRESS`, 47 | element 5 = 1 |
| from chip | `CALL_STATE`, 45 | element 9 = `00 02 01 00 00 00`, then `00 02 01 01 00 00` |
| from chip | `CALL_PROGRESS`, 47 | element 5 = 3 (ringing), element 4 = `0b 00 01 31` |
| | | *the handset rings and shows the caller* |
| from chip | `CALL_ANSWER`, 48 | element 1; element 4; element 12 = `06 01 06`; element 10 = channel 0, mask 0, type 0 |
| from chip | `CALL_STATE`, 45 | element 9 = `00 02 05 01 00 00` |

The answer carries the media channel; no `CALL_MEDIA_UPDATE` follows.
Send `CHANNEL_START` then, as for a call from the handset (mask `0x3`):
result 0, and the handset plays slot 0 (tested: the test tone heard;
hanging up on the handset then gives event 49 as before). On a first try
we sent nothing after the answer, and the handset still played the tone,
so the chip seems to connect the channel by itself too.

While ringing, `CALL_STATE` repeats the two values above every 12 s.

**Ending a call from the host, measured:** send `CALL_RELEASE` (49) with
element 1 and element 8 = 5 bytes of 0 (normal). The chip answers with
`CALL_STATE` (element 9 = `00 02 00 00 00 00`) and
`CALL_RELEASECOMPLETE` (50); after a channel start, send `CHANNEL_STOP`
first.

Element 5 values seen: 1 (from the chip, after our `CALL_ESTABLISH`),
2 (we send: proceeding), 3 (ringing). Element 9, call state, byte 1 is 3
for a call from the handset and 2 for one to it; byte 2 is 3 or 5 while
connected, 1 while setting up or ringing, 0 at the end.

The channel-start mask counts **bytes** of the frame from bit 0, so
`0x3` = bytes 0-1 = 16-bit slot 0. Answering before the media update
wasn't tried; the order above is the Gigaset project's.

What the SoC sees on its PCM channel for slot 0 (channel 2 of our sound
card): the handset microphone, 16-bit big-endian, correctly aligned (no
bit shift fits better), about 35-40 dB below full scale while talking.
What it sends on slot 0 is what the handset plays: a 440/880 Hz test tone
at about −12 dBFS was heard clean. Slot 1 isn't driven by the chip
during a narrowband call: it reads `0xffff` with stray `0x1fff` words, so
ignore it. The tone also comes back faintly in the microphone signal
(the handset's own acoustic echo).

**Host program** (ours, not published; enough to rewrite it): open
`/dev/ttyS1` raw at 115200 8N1; pulse the reset GPIO low for 100 ms (the
device tree names GPIO 23 `dect-reset`); wait for `TARGET_UP`; send the
6-byte `HELLO` above and wait for `HELLO_RPLY`; send `SYS_START` and wait
for its result. Then read messages, resynchronising on `da da da da` and
checking the length (8 to 1032), and answer calls as in the table: keep
the call instance from event 46, answer on event 54 and start the
channel there, and on event 49 stop the channel and send event 50. To
end a call, send event 49 with element 1 and element 8 (5 bytes of 0) and
wait for event 50. To ring a handset, send event 46 as in its table, and
start the channel on event 48. Print keys from event 51. Our program takes
commands ("ring H number", "hangup") from a named pipe while it runs. Registration: event 9 after
`SYS_START`, then wait for event 7 or 11. Play and record with the sound
card's channel 2 (4-channel mode) while the call is up.

## As a phone line

Our voice program (the SLIC's, see [si32260.md](si32260.md)) runs the base
in its own thread, which alone uses the UART, and treats handset 1 as
line 3:

| Handset | Line 3 |
|---|---|
| green key: event 46, then our progress; event 54, then our answer and channel start | off-hook: dial tone on sound card channel 3 (PCM slot 0) |
| keys, event 51 | digits (no DTMF detector on this line) |
| red key, event 49 | on-hook |
| — | ringing requested: event 46 to the handset, with the caller's SIP user part (or "line2") as element 2; once per request |
| answers, event 48 | off-hook; channel start |
| — | ringing request ends before the answer: event 49 (cancel) |

A second call from a handset while one is up is refused with event 49.
If the base doesn't start (no `TARGET_UP`), the program carries on with
lines 1 and 2 and a 2-channel sound card. Tested: handset → `**2` → the
phone on line 2 rang and both directions were heard; the phone → `**3` →
the handset rang showing "line2", answered, both directions; hanging up
from either end.

**Don't** try unknown event numbers.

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

1. Start the voice program at boot; a SIP call to or from line 3 with a
   real SIP phone (only local calls tested).
2. A second handset on slot 1 (mask `0xc`); wideband (codec 5, two slots).
3. Learn to list and delete registered handsets.
4. Read the chip's marking.
