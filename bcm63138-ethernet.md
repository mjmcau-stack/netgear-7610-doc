# BCM63138 Ethernet: Runner data path, SF2 switch, GPHYs

**Status:** working. Five ports (`lan1`–`lan4`, `wan`) at 1 Gb/s under
mainline DSA (`bcm_sf2`, with small additions), with our own Runner
driver as the conduit `eth0`. About 488 Mbit/s TCP receive into the board
(one A9 core), 30 MB/s TCP transmit from it.

To reproduce it you need three things, all described below: a firmware
image for the Runner (generated from the public SDK), a Runner driver
(none exists in mainline), and a small BCM63138 addition to mainline's
`bcm_sf2`/`b53`. The register values are in
[bcm63138-rdp-registers.md](bcm63138-rdp-registers.md).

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
- **Mainline doesn't know this chip** (`brcm,bcm63138-switch` is ours); add
  it next to the BCM4908. `b53` chip data: `chip_id` `0x63138`, 4096 VLANs,
  enabled ports `0x1bf` (0–5, 7, 8), 4 ARL bins × 1024 buckets, IMP port
  8, `B53_VTA_REGS`, `B53_DUPLEX_STAT_GE`, jumbo registers as BCM7445,
  `b53_arl_ops_95`.
- Offsets in the reg block (`bcm_sf2`'s `reg_offsets` table):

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
  `bcm_sf2` decides this by "one GPHY in total"; on this chip make it
  "port 4", in both port set-up and port disable.
- **Rest of the `bcm_sf2` entry:** `core_reg_align` 0, 256 CFP rules, 3
  internal crossbar ports with 3 bits each, port override registers as
  the BCM4908/BCM7445 (IMP: `CORE_STS_OVERRIDE_IMP`, others
  `CORE_STS_OVERRIDE_GMIIP_PORT`). The fourth to sixth register regions
  mainline wants: interrupt controllers `0x800c0340` and `0x800c0380`
  (`0x30` each), `fcb` `0x800c0500` (`0x34`, unused), `acb` `0x800c0600`
  (`0x208`). `brcm,num-gphy = <5>`, `brcm,num-rgmii-ports = <2>`.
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

### Bring-up order

All RDP accesses are 32-bit and big-endian unless stated. `TM` and `MC`
are the pools' physical addresses.

1. **Map the PMB master** of bus 1 (`0x804800e0`) without requesting the
   region (mainline's `bcm-pmb` owns it) and use the helpers in mainline
   `include/linux/reset/bcm63xx_pmb.h`.
2. **Soft-reset all of RDP through its BPCM** (device 7): write 0 to
   `SR_CONTROL` (`0x28`), wait 10 µs, write `0xffffffff`, wait 100 µs. This
   is the stock `pmc_rdp_init()`. CFE's "Closing network" leaves
   sub-blocks in reset, and any access to them then ends in an imprecise
   external abort (seen for UniMAC 0 and 1). It also stops the Runners,
   which CFE leaves running with an RX ring still pointing into CFE
   memory, around `0x02a1ba60`, Linux RAM by then. Power zones need
   nothing: CFE has used the block.
3. Set up the host's RX ring (below) and the two host tables (step 5).
4. Register table 1 (UBUS masters).
5. **Load the firmware image** (below): clear every Runner memory (in the
   context memories skip every fourth word: it isn't backed by RAM),
   write the sections, then the fixups. The fixups want two host tables
   for a transmit path we don't use but the firmware expects: 5,120
   big-endian `u32` (zero), and 5,120 big-endian `u16` holding 0, 1, 2, …
   DMA memory must be below 2 GB (31-bit addresses in the descriptors).
6. `RNR_DDR_CFG` of both Runners, then tables 2–8, with the
   address-dependent registers where the register file says.
7. **RX ring 0** entry (below).
8. Tables 9–13, then UniMAC 1 `CMD` (`0xd5008`) bits 0 and 1 (TX, RX on).
   **Leave EMAC 0's UniMAC alone.**
9. **RX interrupt coalescing:** write the ring's configuration (below),
   the scan period 100 (µs) as a big-endian `u16` at Runner 0 common
   `0xbcc`, set bit 0 of `0x990f4` (timers 5–7 to the pico core), and
   write the thread number `0x27` to Runner 0's wake-up register
   (`0x99004`). Once; later changes only rewrite the configuration.

**Stopping** (driver removal, or an error after start): clear UniMAC 1
`CMD` bits 0–1, clear bits 0–1 of both Runners' global control, write 0 to
BPM `0xc4028` and SBPM `0xc8048` (source port enables), wait 100 µs for DMA
to finish, then free the RX buffers.

### Generating the firmware image

Mainline has no Runner microcode. The public SDK
([smx-smx/bcm63138](https://github.com/smx-smx/bcm63138),
`extern/broadcom-bsp-4.16L05`, GPL-2.0) has it as arrays in
`shared/broadcom/rdp/impl2/firmware_dsl_63138/` (`runner_fw_{b,c,d}.c` and
`predict_runner_fw_{b,c,d}.c`), and the code that loads it and builds the
data structures. Rather than port that code, we run it once on a PC and
save the memory it leaves behind.

**Build** a static 32-bit ARM program (so that pointers equal bus
addresses) and run it under `qemu-arm`. Compile these SDK files
unmodified:
- `shared/opensource/drv/dpi/bcm63138_data_path_init.c`,
  `shared/opensource/drivers/bcm_misc_hw_init_impl1.c`,
  `shared/opensource/drv/unimac/unimac_drv_impl1.c`
- `shared/opensource/rdp/rdp_drv_{bbh,bpm,ih,sbpm}.c`,
  `rdp_{bbh,dma,runner}_arrays.c`
- `shared/broadcom/rdp/impl2/rdd/rdd_{init,cpu,common,tm}.c`
- the six firmware arrays

with `-D_CFE_ -DRDD_BASIC -DDSL_63138 -DCONFIG_BCM963138 -D_BCM963138_
-DBCM63138`, `-fno-strict-aliasing -ftrivial-auto-var-init=zero`, and the
SDK's include directories for `rdp`, `rdp/base`, `drv/dpi`, `drv/unimac`,
`pmc`, `bcm963xx`, `rdd`, `rdd/generated/dsl_63138`, and `rdpa_gpl`/`bdmf`.

**Supply yourself:**
- A replacement `access_macros.h`, force-included so it takes the
  original's include guard. Every `READ_*`, `WRITE_*`, `MREAD_*`,
  `MWRITE_*`, `MEMSET`, block copy and `FIELD_*` macro calls a logging
  function that does the access on simulated memory, storing 16- and
  32-bit values byte-swapped (the Runner is big-endian).
- Anonymous memory mapped with `MAP_FIXED` at `0x80200000` (1 MB, the RDP
  window), at the DDR pools, and at address 0 (64 KB of zeros: the SDK
  copies 8 KB from a NULL table into the unused core).
- A model of one register: a write to BPM `REQ_PTR` (`0xc4000`) must
  store a granted buffer (bit 0 set, the number in bits 14–1, busy clear).
- Stubs: `KMALLOC` as a bump allocator in the DDR window, `cfe_usleep` and
  cache flushes empty, K0/K1 address macros as identity, and the
  `boardparms` functions the linker asks for (never called).

**Run:** `rdp_enable_ubus_masters()`, `data_path_init()` with MTU 1536,
headroom 0, runner frequency 0, TM size 20 (MB) and the pool addresses,
then `data_path_go()` and `rdp_post_init()`. Now save the 1 MB window: its
first 512 KB (both Runners' memories) is the firmware.

**Find the addresses in it** by running again with every DDR address
moved; the words that differ are the fixups. Ours, as offsets in the
window (big-endian words):

| Offset | Must hold |
|---|---|
| `0x00bc0` | free FIFO table (the `u16` one): tail pointer |
| `0x00bc8` | data pointer table (the `u32` one) |
| `0x03f30` | free FIFO table, start |
| `0x03f34` | free FIFO table + `0x27fe`, its last entry |
| `0x1b31c`, `0x1bbfc`, `0x5a824` | TM + `0x12` |
| `0x1bc54`, `0x5a840` | TM |
| `0x1bbf4`, `0x5a754` | MC |

**Layout constants** the driver needs (from the SDK headers, for this
firmware, 1.4.0):

| What | Value |
|---|---|
| RX ring descriptor table, Runner 0 common | `0x7500`, 12 entries of 16 bytes |
| CPU TX queue, Runner 0 private | `0xad00`, 16 descriptors of 8 bytes; next = `(offset + 8) & 0xff7f` |
| CPU TX thread (pico bit included) | `0x20` |
| CPU TX source port / LAN EMAC ID | `0xc` / 2 |
| frame offset in a packet buffer | `0x12` |
| packet buffer size / count | `0xa00` (2,560) / `0x1400` (5,120) |
| interrupt coalescing table, Runner 0 common | `0x980`, 4 bytes per ring |
| coalescing scan period, address / value | `0xbcc` / 100 |
| coalescing thread | `0x27` |

Store it in any form you like. Ours, `brcm/bcm63138-rdp.bin` (114,952
bytes, md5 `74dd74c7030e19f101f34d87b4bd2f40`), is the non-zero runs of the
eight memories of each Runner as `{offset, size, flags, data}` sections,
then the fixups and constants above. The md5 is only useful for that
layout; compare memory contents instead.

**How the register values were separated** from what the SDK merely
happens to write, with the same program: registers starting as all-ones
instead of zeros give the bits it really sets (the masks), and building
with `-ftrivial-auto-var-init=pattern` shows the fields it fills from
uninitialised stack, which the tables leave out.

**Check your driver** by running its bring-up code in the same harness
and comparing the window with the SDK's. Ours differs only in the ring
size, the IH source-port map and the four EMAC 0 UniMAC registers, all
on purpose.

The pools must be where the image expects them: **TM 20 MB at
`0x0ea00000`, MC 4 MB at `0x0e600000`**, 2 MB aligned, reserved
`no-map`.

### Receive

- **Ring entry** (16 bytes at Runner 0 common `0x7500`, big-endian):
  `u16 entries_counter` (11 bits; 0), `u16 sizes` (entry size, 16, in bits
  15–11, number of entries in bits 10–0), `u32 pointer` (physical address
  of the ring; write it last), `u16 interrupt_id` (bitmask; `0x0001`),
  `u16 drop_counter`.
- **Descriptor** (host RAM, 4 big-endian words): word 0 length bits 13–0,
  source port 18–14, "checksum verified" bit 19; word 1 reason bits 30–25;
  word 2 bit 31 owned by host, address bits 30–0.
- **Loop:** when word 2 bit 31 is set the frame is ours (read barrier,
  then word 0). Give the descriptor back by writing word 2 = the new
  buffer address with bit 31 clear, last, after a write barrier. There is
  no index register to write; the Runner goes round the ring by itself.
- The Runner doesn't know the buffer size: its own 2,560-byte packet
  buffers are the bound on a frame.
- Frames arrive **without FCS**.
- Our ring: 128 entries, each a `page_pool` page with `NET_SKB_PAD`
  headroom, buffer up to 2560 bytes, passed up without copying.
- **Interrupt:** Runner interrupt 0 (GIC SPI 46), sub-interrupt 0. Both
  Runners' status (`0x008`) and mask (`0x00c`) registers are programmed
  alike, as the SDK's `rdd_interrupt_*()`: bit 0 for ring 0. Level, high
  while unmasked status is set. Handler: mask, schedule polling. Poll:
  **clear the status first**, then drain the ring, then unmask.
- **Coalescing:** a 4-byte entry per ring at Runner 0 common `0x980`:
  `u16` state, then (at `+2`) the configuration, `u16` big-endian:
  timeout µs bits 15–6, max frames bits 5–0. 32 frames or 100 µs (the
  stock driver uses 500 µs). The Runner's coalescing thread scans every
  100 µs, so that's the granularity. `ethtool -C eth0 rx-usecs N
  rx-frames M` (0–1023 µs, 1–63 frames).
- **Checksum bit:** never set in this minimal mode (checked: no frame had
  it). The firmware presumably verifies checksums only in its full mode.

### Transmit

1. The next CPU TX descriptor's word 0 bit 31 must be clear, or the queue
   is full.
2. Take a DDR packet buffer from the BPM: write `REQ_PTR` (`0xc4000`) with
   the source port (`0xc`) in bits 20–16, then read it until `BSY` (bit 30)
   clears (a few reads). `NACK` (bit 15) or a clear bit 0 means none is
   free: drop the frame. The buffer number is bits 14–1, plus bit 21 as
   its bit 14.
3. Pad the frame to 60 bytes and copy it to TM + number × 2,560 + `0x12`
   (map the pool write-combining). Write barrier.
4. Write the descriptor: word 1 first (payload offset in 2-byte units in
   bits 22–16, so 9; buffer number in bits 13–0), then word 0: `VALID` bit
   31, command bits 30–28 (0), EMAC bits 26–22 (2), queue 21–19 (0), source
   port 18–14 (`0xc`), length 13–0 **including the 4-byte FCS** the MAC
   adds. Write barrier.
5. Wake the CPU TX thread: write `0x20` to `0x99004`.

No TX completion interrupt: after a full queue, look again from a 50 µs
timer. The Runner frees the buffer itself after sending.

The conduit's MTU must leave room for the 4-byte Broadcom tag and a VLAN
tag (1,508). Tagged frames pass the Runner unchanged in both directions.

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
A queue that holds frames and still has the head it had at the last check
has stalled: the driver wakes its thread (byte 6 of the MAC entry, above)
once per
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

## Device tree

- **Switch** (`0x80080000`): `reg` in the order core, reg, intrl2_0,
  intrl2_1, fcb, acb (addresses above); interrupts SPI 58 and 59; ports 0–4
  as `lan1`–`lan4`, `wan` with `phy-mode = "internal"` and a handle to
  PHYs 8–12 on the `brcm,unimac-mdio` node at `0x800c03c0` (`0x8`); port 8
  with `ethernet` pointing at the Runner node and a 1 Gb/s full-duplex
  `fixed-link`.
- **Runner** (`0x80200000`, 1 MB): interrupt SPI 46, the two pools as
  `memory-region`, a reference to the PMB master of bus 1, and the MAC
  address.

## Without DSA

A driver can also run the switch unmanaged by itself, as CFE does
(`bcm_ethsw_init()`, minus the PHY power-up, which CFE has done and which
would restart autonegotiation). The four LAN ports and the IMP then
forward to each other with no tag and `eth0` is the only interface.
Little-endian writes, offsets from `0x80080000`, in this order:

| Offset | Register | Value |
|---|---|---|
| `0x00`, `0x04`, `0x08`, `0x0c` | port 0–3 control | 0 (RX and TX enabled) |
| `0x2c` | switch mode | `0x06` (retry limit off, forwarding on) |
| `0x80c` | Broadcom header control | 0 (no tag) |
| `0x88` | switch control | `0x42` (MII dumb forwarding, MII2 voltage) |
| `0x38` | IMP port state | `0xbb` (use these contents, pause both ways, 1 Gb/s, full duplex, link up) |

`0x400` then reads the link map. The PHYs are powered if bits 4–0 of
`0x800c0024` (quad GPHY) and bits 1–0 of `0x800c002c` (GPHY4) are clear.

## MAC address

CFE NVRAM holds the base MAC (11 addresses). The Runner has no address of
its own; set `local-mac-address` in the device tree, or hosts keep stale ARP entries across
reboots when the driver picks a random one.

## Not done

- The Runner's own WAN MAC (EMAC 0, SerDes) and the full accelerated
  mode (`rdpa`, closed source in the stock firmware).
- WAN receive through the Runner would need Runner 0's main core, which
  the minimal mode doesn't load.
- Multiple RX rings, TX completion interrupts, zero-copy TX.
- Reading the MAC from the NVRAM block instead of the device tree.

## Sources

- SDK 4.16L05: `shared/opensource/drv/dpi/bcm63138_data_path_init.c`,
  `shared/broadcom/rdp/impl2/rdd/` (+ `generated/dsl_63138`),
  `rdpa_gpl` headers, `shared/opensource/drv/` UniMAC/BBH/BPM drivers.
- Stock CFE's `bcm_ethsw_init()` for the unmanaged switch set-up.
- Mainline `drivers/net/dsa/bcm_sf2*.c`, `b53`, `mdio-bcm-unimac`.
