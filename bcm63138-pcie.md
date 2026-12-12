# BCM63138 PCIe root complex

**Status:** working. Two Gen2 x1 root ports, both links at 5.0 GT/s, each
with a Wi-Fi radio. Mainline `pcie-brcmstb` with a `brcm,bcm63138-pcie`
variant we added (mainline has none): the BCM4908's configuration plus a
`post_setup` hook that does the three things below. Power comes from
`bcm-pmb` ([bcm63138.md](bcm63138.md#power-management-bus-pmb-and-bpcms)).

| Port | Registers | Memory window | IRQ (GIC SPI) | Domain | Device |
|---|---|---|---|---|---|
| RC 0 | `0x80060000`, `0xa000` | `0x90000000`, 256 MB | 60 | PCI domain 0 | BCM4366 `14e4:4365` ([bcm4366.md](bcm4366.md)) |
| RC 1 | `0x80070000`, `0xa000` | `0xa0000000`, 256 MB | 61 | PCI domain 1 | BCM43602 `14e4:aa52` ([bcm43602.md](bcm43602.md)) |

Both device IDs are raw chip IDs (the radios have no SROM-programmed PCI
ID). INTx only: all four INTx lines of a port go to its one GIC line, and
there is no MSI.

## Differences from the BCM4908 code

The register layout and PERST# scheme are the BCM4908's
(`brcm_pcie_perst_set_4908`, generic bridge soft reset, 3 inbound
windows). Plus, after set-up:

1. **Inbound DMA only through RC BAR1.** Mainline puts the inbound window
   in RC BAR2, but on the 63138 only BAR1, through the UBUS BAR1 remap,
   reaches DRAM (vendor `pcie-bcm63xx.c`). Move the BAR2 window to BAR1
   (DRAM starts at 0, so no remap), clear BAR2, and set
   `PCIE_MISC_UBUS_BAR1_CONFIG_REMAP` to `ACCESS_EN` (upper word 0). In
   the hook: read both words of `RC_BAR2_CONFIG` (core `+0x4034`,
   `+0x4038`), write 0 to them, write what they held to `RC_BAR1_CONFIG`
   (`+0x402c`, `+0x4030`), then 1 to `+0x40ac` and 0 to `+0x40b0`.
   **Symptom without it:** the BCM43602's firmware starts but every DMA
   it makes reads `0xdead`, and the host sees only empty ring entries.
2. **128-byte bursts only:** `PCIE_MISC_MISC_CTRL.MAX_BURST_SIZE`
   (core `+0x4008`, bits 21–20) = 1.
3. **Unmask INTA–D** in the core's CPU L1 interrupt block:
   `PCIE_CPU_INTR1_MASK_CLEAR` (core `+0x940c`) = bits 4–1 (INTx) | bit 5
   (PCIe interrupt). Without this, INTx never reaches the GIC.

## Reset and power

- **PERST#:** `MISC_PCIE_CTRL` at `0xfffe8180`, one active-low bit per
  port (bit 0 RC 0, bit 1 RC 1), mainline `reset-simple`
  (`brcm,bcm4908-misc-pcie-reset`).
- **Power:** PMB bus 0, device 15 (RC 0) and 16 (RC 1). Zone 0 on, **wait
  for its power-on state**, 10 ms, `sr_control` = 0, 10 ms
  (`pmc_pcie_power_up()`). Touching the core earlier aborts.

## Not done (and not needed)

The vendor's SerDes register tweaks (its own comments say they're fixed
on 63138 B0) and the PMC resistor calibration.

## Device tree

```dts
pcie1: pcie@80070000 {
	compatible = "brcm,bcm63138-pcie";
	reg = <0x80070000 0xa000>;
	device_type = "pci";
	#address-cells = <3>;
	#size-cells = <2>;
	#interrupt-cells = <1>;
	interrupts = <GIC_SPI 61 IRQ_TYPE_LEVEL_HIGH>;
	interrupt-names = "pcie";
	interrupt-map-mask = <0 0 0 7>;
	interrupt-map = <0 0 0 1 &gic GIC_SPI 61 IRQ_TYPE_LEVEL_HIGH>, /* ... INTB-D the same */;
	ranges = <0x02000000 0x0 0xa0000000 0xa0000000 0x0 0x10000000>;
	dma-ranges = <0x02000000 0x0 0x00000000 0x00000000 0x0 0x10000000>;
	bus-range = <0x00 0xff>;
	linux,pci-domain = <1>;
	resets = <&misc_pcie_reset 1>;
	reset-names = "perst";
	power-domains = <&pmb0 BCM_PMB_PCIE1>;
};
```
RC 0 is the same at `0x80060000`, window `0x90000000`, SPI 60, domain 0,
reset bit 0, `BCM_PMB_PCIE0`.

## Sources

- Mainline `drivers/pci/controller/pcie-brcmstb.c` (BCM4908 support).
- Vendor kernel: `pcie-bcm63xx.c` (UBUS BAR1, burst size, interrupt
  unmask), `pmc_pcie.c`.
