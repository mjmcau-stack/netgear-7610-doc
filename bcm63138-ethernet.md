# BCM63138 Ethernet: Runner data path, SF2 switch, GPHYs

**Status:** working. Five ports (`lan1`–`lan4`, `wan`) at 1 Gb/s under
mainline DSA (`bcm_sf2`, patched), with our own out-of-tree Runner driver
`bcm63138-rdp` as the conduit `eth0`. About 488 Mbit/s TCP receive into
the board (one A9 core), 30 MB/s TCP transmit from it.

Code: `drivers/bcm63138_rdp/` (driver), `rdp-trace/` (generates its
firmware image and register tables from the SDK), `patches/0001`–`0002`
(`bcm_sf2`), all in the bring-up tree.

## Topology

```
lan1 ─ quad GPHY PHY 0 (MDIO 8)  ─ SF2 port 0 ─┐
lan2 ─ quad GPHY PHY 1 (MDIO 9)  ─ SF2 port 1 ─┤
lan3 ─ quad GPHY PHY 2 (MDIO 10) ─ SF2 port 2 ─┤
lan4 ─ quad GPHY PHY 3 (MDIO 11) ─ crossbar ─ SF2 port 3 ─┤
wan  ─ GPHY4           (MDIO 12) ─ crossbar ─ SF2 port 4 ─┤ SF2 ─ IMP port 8 ─ UniMAC 1 (EMAC 1) ─ BBH ─ Runner ─ DDR ─ CPU
                        SerDes   ─ crossbar ─ Runner EMAC 0 (WAN MAC, unused)
```

The switch reaches the CPU **only through the Runner**, Broadcom's packet
processor. There is no plain DMA Ethernet MAC. So nothing works without a
Runner driver; mainline Linux has none.

## SF2 switch (Starfighter 2)

- Core at `0x80080000` (`0x40000`), "reg" block at `0x800c0000`.
  `bcm_sf2` reports "BCM63138, rev 0", top 4.01, core 3.00.
- `b53` chip data (patch `0002`): `chip_id` `0x63138`, 4096 VLANs,
  enabled ports `0x1bf` (0–5, 7, 8), 4 ARL bins × 1024 buckets, IMP port
  8, `B53_VTA_REGS`, `B53_DUPLEX_STAT_GE`, jumbo registers as BCM7445,
  `b53_arl_ops_95`.
- Offsets in the reg block (`bcm_sf2_63138_reg_offsets`):

  | Register | Offset | Notes |
  |---|---|---|
  | `SWITCH_CNTRL` | `0x00` | |
  | `SWITCH_STATUS` | `0x04` | |
  | `DIR_DATA_WRITE` / `READ` | `0x08` / `0x0c` | |
  | `SWITCH_REVISION` | `0x18` | |
  | `PHY_REVISION` | `0x1c` | |
  | `SPHY_CNTRL` | `0x2c` | power of the single GPHY (GPHY4) |
  | RGMII 0 / 1 control | `0x70` / `0x7c` | ports 5 / 7 |
  | RGMII 11 control | `0xc8` | crossbar RGMII |
  | LED 0–4 control | `0x90`–`0xa0` | |
  | `CROSSBAR` | `0xac` | 5 × 3, 3 bits per internal port |
  | interrupt controllers | `0x340`, `0x380` | GIC SPI 58, 59 |
  | UniMAC MDIO | `0x3c0` | `brcm,unimac-mdio` |

- **Crossbar** (`0xac`): field n (3 bits at bit 3n) selects what internal
  port n connects to. Internal ports: 0 = SF2 port 3, 1 = SF2 port 4,
  2 = Runner WAN MAC. External: 0 = SerDes, 1 = GPHY4, 4 = quad GPHY's
  fourth PHY. Our setting: port 3 ← quad PHY 3, port 4 ← GPHY4, Runner WAN
  ← SerDes. CFE leaves `0x44`.
- **GPHY power:** the quad GPHY is powered separately from GPHY4. Only
  the port the crossbar gives GPHY4 to (port 4) uses `SPHY_CNTRL`.
- **PHYs:** answer at MDIO 8–12, ID `0x600d…` (Broadcom), the generic PHY
  driver is enough. The UniMAC MDIO at `+0x3c0` starts a transfer on a
  0→1 edge of its busy bit, with `MDIO_MASTER_SEL` = 0.
- **MIB counters** (safe to read): `0x80080000 + (page << 10) + (reg << 2)`
  with page `0x20 + port`. Reg `0x00` TX octets, `0x18` TX unicast,
  `0x50` RX octets, `0x94` RX unicast.
- **IMP:** CFE leaves IMP state `0xbb` at `0x80080038`. Under DSA, the
  IMP runs with Broadcom tags and pause off (port state `0x8b`). The
  Runner, in the minimal mode below, passes tagged frames unchanged.

## Runner data path (RDP)

All RDP blocks sit in one 1 MB window at `0x80200000`. **Never sweep it
with `devmem`**: a read sweep from BBH TX 0 (`0x802e8000`) hung the bus
and the board needed a power cycle. Reading single known registers is
fine.

| Block | Offset in the window | |
|---|---|---|
| Runner n memories | `n × 0x40000` | common `+0x0`, private `+0x10000`; main core instruction `+0x20000`, context `+0x28000`, prediction `+0x2c000`; pico core instruction `+0x30000`, context `+0x38000`, prediction `+0x3c000` |
| Runner n registers | `0x99000 + n × 0x1000` | |
| BPM (DDR buffer manager) | `0xc4000` | |
| SBPM (SRAM buffer manager) | `0xc8000` | |
| IH (ingress handler) | `0xd0000` | |
| DMA/SDMA n | `0xd1000 + n × 0x800` | |
| UBUS masters | `0xd2000 + (n − 1) × 0x400` | |
| UniMAC n | `0xd4000 + n × 0x1000` | n = 0 WAN, 1 LAN (SF2 IMP) |
| UniMAC n misc | `0xdb800 + n × 0x400` | |
| BBH RX n | `0xde000 + n × 0x800` | |
| BBH TX n | `0xe8000 + n × 0x2000` | |

Runner registers used (offsets in the Runner register block):

| Register | Offset | |
|---|---|---|
| global control | `0x000` | bit 0 main core enable, bit 1 pico core enable |
| CPU wake-up | `0x004` | big-endian: urgent bit 6, pico bit 5, thread bits 4–0 |
| interrupt status | `0x008` | write 1 to clear |
| interrupt mask | `0x00c` | 1 = enabled; bits 7–0 go to GIC line `RUNNER_0` (SPI 46) |
| DDR config | `0x03c` | DMA base bits 16–10 (DDR seen through a 128 MB window, base in 2 MB units); buffer size field `0x312` for 2560-byte buffers |
| timer target | `0x0f4` | bit 0: timers 5–7 to the pico core |

The Runner is **big-endian**: its memories and registers read
byte-swapped through `devmem`.

### The mode we run: the SDK's minimal "CFE" data path

`_CFE_` + `RDD_BASIC` in the SDK: no acceleration, every packet from the
switch goes to CPU RX ring 0, the CPU transmits through the LAN EMAC. This
is what CFE uses for TFTP. Runner 0's main core, which would handle WAN
RX, isn't loaded in this mode, so the Runner's WAN MAC can't be used. WAN works through the switch
instead (GPHY4 on SF2 port 4).

### Bring-up order (driver `rdp_hw.c`)

1. **Soft-reset all of RDP through its BPCM** (PMB bus 1, device 7,
   `sr_control`), as the stock `pmc_rdp_init()`. CFE's "Closing network"
   leaves sub-blocks in reset; any access to them then ends in an
   imprecise external abort (seen for UniMAC 0 and 1).
2. **Stop the Runners** if CFE left them running (it does: its shutdown
   hook is empty, and its RX ring still points into CFE memory, around
   `0x02a1ba60`, which is Linux RAM by then). The boot log then shows
   "stopping Runner 0 (ctrl 0x04031f02)" and Runner 1 (`0x04031f03`).
3. Runner memories and configuration, ingress handler, SBPM and BPM,
   the Broadbus bridges of EMAC 0 and 1 and their DMA/SDMA channels:
   generated register tables (`rdp_init_tables.c`).
4. Load the firmware image (below) into Runner memories and apply the
   address fixups.
5. RX ring 0 at our descriptors; RX interrupt coalescing; start the
   coalescing thread.
6. UniMAC 1 (the SF2 side) on. **Leave EMAC 0's UniMAC alone:** CFE
   leaves it in reset and any access aborts.
7. Start the Runners.

### Where the firmware image and tables come from

The SDK's data-path init (`bcm63138_data_path_init.c`, GPL-2.0, in
smx-smx/bcm63138 at `extern/broadcom-bsp-4.16L05`) is compiled unmodified
into a 32-bit ARM program that runs under qemu-user against simulated
registers and DDR mapped at the real bus addresses, logging every access
(`rdp-trace/`). Four runs, each changing one input, separate the kinds of
field:

| Run | Changes | Gives |
|---|---|---|
| reference | – | values and the final memory image |
| `alt` | every DDR address | the 19 words that depend on TM/MC/host-table addresses |
| `ones` | registers start as all-ones | read-modify-write masks (reset values the SDK keeps) |
| `pattern` | uninitialised locals = `0xfe` | fields the SDK fills from stack garbage, left untouched |

`mkfw.py` then writes the image: 90 memory sections, 11 fixups, 11 layout
parameters, 115 KB. The Runner microcode inside comes from the SDK as
binary arrays (no source).

- **File:** `brcm/bcm63138-rdp.bin`, Runner firmware 1.4.0.
- **md5 of our build:** `74dd74c7030e19f101f34d87b4bd2f40`.
- **Format** (little-endian): header `{magic "RDPF" 0x46504452, format 1,
  version, num_sections, num_fixups, num_params}`; sections `{offset,
  size, flags, data}` (flag bit 0: context memory, skip every 4th word);
  fixups `{offset, type, addend}` with type 1 TM base, 2 MC base, 3 TX
  data pointers, 4 TX free FIFO; params `{id, value}` (ring table, its
  size, CPU TX queue and mask, CPU TX descriptor size and thread, CPU TX
  source port, LAN EMAC, packet DDR offset, BPM buffer size, CPU TX
  absolute limit, interrupt-coalescing table, timer period and thread).
- A check (`rdp-trace/drvtest`) runs the driver's own `rdp_hw.c` and
  `rdp_fw.c` in the same harness and compares the resulting 1 MB window
  with the SDK's: only the ring size, the IH source-port map and the four
  EMAC 0 UniMAC registers differ, all on purpose.

The pools must be where the image expects them: **TM 20 MB at
`0x0ea00000`, MC 4 MB at `0x0e600000`**, 2 MB aligned, reserved
`no-map`.

### Receive

- **Ring entry** (16 bytes, ring table in Runner memory, big-endian):
  `u16 entries_counter` (11 bits), `u16 sizes` (entry size bits 15–11,
  number of entries bits 10–0), `u32 pointer`, `u16 interrupt_id`
  (bitmask), `u16 drop_counter`.
- **Descriptor** (host RAM): word 0 length bits 13–0, source port 18–14,
  "checksum verified" bit 19; word 1 reason bits 30–25; word 2 bit 31
  owned by host, address bits 30–0.
- Frames arrive **without FCS**.
- Our ring: 128 entries, each a `page_pool` page with `NET_SKB_PAD`
  headroom, buffer up to 2560 bytes, passed up without copying.
- **Interrupt:** Runner interrupt 0 (GIC SPI 46), sub-interrupt 0. Both
  Runners' `INT_CTRL`/`INT_MASK` are programmed alike, as the SDK's
  `rdd_interrupt_*()`. Level, high while unmasked status is set.
- **Coalescing:** a 4-byte entry per ring, config `u16` big-endian:
  timeout µs bits 15–6, max frames bits 5–0. 32 frames or 100 µs (the
  stock driver uses 500 µs). The Runner's coalescing thread scans every
  100 µs, so that's the granularity. `ethtool -C eth0 rx-usecs N
  rx-frames M` (0–1023 µs, 1–63 frames).
- **Checksum bit:** never set in this minimal mode (checked: no frame had
  it). The firmware presumably verifies checksums only in its full mode.

### Transmit

1. Take a DDR packet buffer from the BPM: write `REQ_PTR` (`BPM + 0x0`),
   poll for `RDY` (bit 31) / `BSY` (bit 30); `NACK` bit 15, buffer number
   bits 14–1, valid bit 0.
2. Copy the frame into the buffer (at the packet DDR offset).
3. Write the CPU TX descriptor in Runner memory: word 0 `VALID` bit 31,
   command bits 30–28, EMAC bits 26–22, queue 21–19, source port 18–14,
   length 13–0; word 1 payload offset in 2-byte units bits 22–16, buffer
   number bits 13–0. Data first, then the descriptor, with barriers.
4. Wake the CPU TX thread through the wake-up register.

No TX completion interrupt: a full queue is retried from a 50 µs timer.

### The LAN transmit stall (found 2026-12-10) and the watchdog

**Symptom:** after hours of uptime, everything the board sent arrived a
fixed number of frames late (11 at worst): ping round trips of seconds,
TCP stalls.

**Cause:** the Runner's LAN TX thread (pico thread 44,
`ETH1_TX_THREAD_NUMBER`) sends one frame per wake-up and sometimes misses
a wake-up. Frames then stay in its queue, and each new frame pushes out
one old one. It happens every 10–30 s under bulk transmit and a few times
a minute after boot.

**Where to look:**
- LAN queue 16 of `ETH_TX_QUEUES_TABLE` (Runner private A `0x7160` + 16 ×
  16 bytes; bus `0x80217260`): word 0 bits 31–16 the head (moves per
  frame sent), word 1 bits 31–16 the count.
- `ETH_TX_MAC_TABLE` (private A `0xa800` + 64 × EMAC; EMAC 2 entry at bus
  `0x8021a880`): byte 0 egress counter, byte 4 ingress counter (frames
  handed to and completed by the BBH, mod 64), byte 6 the EMAC's TX task
  number.
- UniMAC 1 TX MIB at `0x802da400` (SDK offsets: packets `0x4a8`, bytes
  `0x4e8`; big-endian).

**Manual fix:** one wake-up of thread 44 sends exactly one frame; a
wake-up on an empty queue does nothing:
```
devmem 0x80217264                    # count in byte 1
devmem 0x80299004 32 0x2c000000      # wake thread 44 (0x2c) once, byte-swapped
```

**Driver fix:** every 50 ms the driver checks the LAN EMAC's 8 queues.
A queue that held frames at the last check and still has the same head
has stalled: the driver wakes its thread (from `tx_task_number`) once per
frame, waiting up to 200 µs each time for the head to move. `ethtool -S
eth0` counts them as `tx_stall_kicks`. With this, pings stay under
1.6 ms during 200 MB transfers, and throughput is unchanged
(29.5–30.6 MB/s). In an 11-hour idle soak (2026-12-12, 1,369 samples
every 30 s) the logger saw no lag and the watchdog never had to act.

Ruled out on the way: pause frames (none), load (200,000 back-to-back
frames all reached the IMP), link drops on `lan4` (they were the Mac
going to sleep).

## Measured

Mac (USB AX88179) to the board, direct cable, `lan4`:

| Driver | TCP RX | Frames per IRQ | Ping |
|---|---|---|---|
| polled 1 ms, copy | – | – | 1.3 ms |
| IRQ, copy | 327 Mbit/s | 18 | 0.45 ms |
| IRQ, page_pool zero-copy | 445 Mbit/s | 1.6 | 0.45 ms |
| + coalescing 100 µs / 32 | 488 Mbit/s | 5.5 | 0.5 ms |

0 errors in every run. TCP RX is then bound by one A9 core.

## Without DSA

With `sf2` and `sf2-reg` in the driver's node, the driver sets the switch
up itself as CFE does (`bcm_ethsw_init()`, minus PHY power-up): unmanaged,
the four LAN ports and the IMP forwarding to each other with no tag. Then
`eth0` is the only interface.

## MAC address

CFE NVRAM holds the base MAC (11 addresses). The Runner has no address of
its own; set `local-mac-address`, or hosts keep stale ARP entries across
reboots when the driver picks a random one.

## Not done

- The Runner's own WAN MAC (EMAC 0, SerDes) and the full accelerated
  mode (`rdpa`, closed source in the stock firmware).
- Multiple RX rings, TX completion interrupts, zero-copy TX.
- Reading the MAC from the NVRAM block instead of the device tree.

## Sources

- SDK 4.16L05: `shared/opensource/drv/dpi/bcm63138_data_path_init.c`,
  `shared/broadcom/rdp/impl2/rdd/` (+ `generated/dsl_63138`),
  `rdpa_gpl` headers, `shared/opensource/drv/` UniMAC/BBH/BPM drivers.
- Stock CFE's `bcm_ethsw_init()` for the unmanaged switch set-up.
- Mainline `drivers/net/dsa/bcm_sf2*.c`, `b53`, `mdio-bcm-unimac`.
