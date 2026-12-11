# DECT base

**Status:** not identified.

The V7610 has DECT for cordless handsets, with a DECT button on GPIO 35
(active low, works under Linux as `BTN_0`) and DECT status LEDs (Netgear
LED IDs in the stock board table). The DECT chip itself, and how it
connects (SPI, PCM, UART), hasn't been identified. Start with the stock
board table (`boardparms.c` / `boardparms_voice.c`, board `V7610`), the
stock kernel modules, and the board itself.
