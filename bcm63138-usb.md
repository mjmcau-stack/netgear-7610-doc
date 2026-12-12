# BCM63138 USB host

**Status:** the back socket works (USB 2.0 high speed, verified with a USB
stick and an RT3070 Wi-Fi dongle). The side socket doesn't. Mainline
drivers (`phy-brcm-usb`, `ehci-platform`, `ohci-platform`, `xhci-plat`)
with a BCM63138 family added to the PHY driver and the USB power domain
added to `bcm-pmb`. Mainline has neither; everything the additions do is
below. Register and bit names are the mainline PHY driver's
(`phy-brcm-usb-init.c`).

## Layout

The block is laid out like the BCM4908's, at the same offsets and with
the same interrupts (SDK `63138_map_part.h`):

| Block | Address | IRQ (GIC SPI) |
|---|---|---|
| USB control ("PHY") | `0x8000c200`, `0x100` | – |
| EHCI | `0x8000c300` | 73 |
| OHCI | `0x8000c400` | 72 |
| xHCI | `0x8000d000`, `0x1000` | 74 |

Power: PMB bus 1, device 17 (`BCM_PMB_HOST_USB`).

Two root ports: **port 1 = back socket** (next to the LAN ports), **port 2
= side socket**.

## What the BCM63138 needs beyond the BCM4908 code

Copy the driver's BCM4908 family and change the following. Two hooks
matter: the polarity hook (`init_ipp`) runs when the PHY driver probes,
the EHCI/OHCI hook when those controllers start.

**At probe, in this order:** the common polarity set-up, the over-current
overrides (below), step 1, step 2. **When EHCI/OHCI start:** the common
set-up, then step 3.

1. **USB 2.0 PLL LDO start** (the vendor `bcm63138B0_manual_usb_ldo_start()`),
   before the common init:
   - clear `PLL_CTL.PLL_RESETB`; `UTMI_CTL_1` = 0;
   - `PLL_LDO_CTL` (control `+0x40`, not in mainline) = `CORE_RDY` (bit 2);
   - set `PLL_CTL.PLL_IDDQ_PWRDN`, 10 ms, clear it;
   - set `PLL_LDO_CTL` bits 0 (`AFE_LDO_PWRDWNB`) and 1
     (`AFE_BG_PWRDWNB`), 1 ms;
   - `UTMI_CTL_1` = `0x00020002` (UTMI of both ports out of reset);
   - set `PLL_CTL.PLL_RESETB`, 10 ms.
2. **xHCI soft reset is `USB_PM` bit 30**, not the BCM4908's bit 22, and
   there's no `USB_PWRDN` bit. While the xHCI is in soft reset, its
   registers abort, and the xHCI driver reads them before initialising
   its PHY. So the PHY driver takes the xHCI out of reset at probe, as
   the vendor kernel does at boot.
3. **EHCI/OHCI byte order:** clear `EBRIDGE` (`+0x0c`) bits 3 (EHCI endian swap) and
   1 (OHCI endian swap) so descriptors are in CPU (little-endian) order.
4. **Port power polarity is active high on the V7610:** `brcm,ipp = <0>`.
   With the default (1) neither socket gets VBUS. Found by flipping
   `USB_CTRL_SETUP` bit 5 with `devmem`. `brcm,ioc = <1>`.

## The side socket (port 2)

- It reported **over-current permanently** (EHCI `PORTSC2` bit 4), so the
  hub kept it off. The stock board table assigns only `bp_usUsbPwrOn0` =
  GPIO 133, port 1's power enable. Port 2's power and fault pins (135 and
  134) are never muxed, so its fault input reads a fault.
  `brcm,oc-disable-ports = <0x2>` (our property) sets `USB_CTRL_SETUP`
  bits 29 and 31 to ignore port 2's over-current input; the fault bit
  then clears.
- Even so, `PORTSC2` **never shows a connection**. Driving GPIO 135 high
  and muxing pin 135 to `USB_PWRON1`, both with `devmem`, changed
  nothing. So the socket has no 5 V or its data lines don't reach port 2.
  The stock firmware does nothing USB-specific beyond the standard
  modules. Open: measure 5 V on the socket, and whether it ever worked
  under the stock firmware.

## Not done

The stock kernel's xHCI ERDY bypass (register `0xa20c` through the xHCI
indirect window at `+0xf90`), a USB 3 workaround. No USB 3 device has been
tried.

## Device tree

```dts
usb_phy: usb-phy@c200 {
	compatible = "brcm,bcm63138-usb-phy";
	reg = <0x0c200 0x100>;
	power-domains = <&pmb0 BCM_PMB_HOST_USB>;
	dr_mode = "host";
	brcm,has-xhci;
	brcm,has-eohci;
	brcm,ipp = <0>;
	brcm,ioc = <1>;
	brcm,oc-disable-ports = <0x2>;
	#phy-cells = <1>;
};
```
plus `generic-ehci` at `0xc300`, `generic-ohci` at `0xc400` and
`generic-xhci` at `0xd000`, each with its interrupt and the PHY.

## Sources

- Mainline `drivers/phy/broadcom/phy-brcm-usb*.c` (BCM4908 family).
- Vendor kernel (Netgear GPL / SDK): `bcm63138B0_manual_usb_ldo_start()`
  and the rest of its USB start-up, `boardparms.c` (`bp_usUsbPwrOn0`).
