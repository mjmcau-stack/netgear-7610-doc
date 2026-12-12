# BCM63138 Runner data path: register bring-up values

The register part of the bring-up described in
[bcm63138-ethernet.md](bcm63138-ethernet.md), in order. These are the
values the public Broadcom SDK 4.16L05 (GPL-2.0) ends up writing in its
minimal `_CFE_` + `RDD_BASIC` mode, measured by running its init code
against simulated registers (how: see "Generating the firmware image" in
that file). A Linux driver using exactly these works on the V7610.

- **Offsets** are in the 1 MB RDP window at `0x80200000`. Registers are
  **big-endian**: use big-endian 32-bit accesses.
- **Each row is a read-modify-write:** `new = (old & ~mask) | (value &
  mask)`. Mask `0xffffffff` is a plain write. The masks matter: bits
  outside them keep reset values the SDK keeps, or are bits the SDK fills
  from uninitialised stack, which are left alone here.
- Register names are the SDK's, shortened.
- A row with mask `0` writes the register back unchanged.

**Not in the tables** (they depend on addresses, or the SDK gets them
wrong), written by the driver itself:

| When | Offset | Register | Value |
|---|---|---|---|
| after loading the Runner memories | `0x9903c`, `0x9a03c` | RNR_DDR_CFG (0, 1) | `((TM & 0x07e00000) >> 21) << 10 \| 0x312` |
| after table 4 | `0xd0800` | IH_SP2IQ_MAP_CFG | `0x76543210` (identity; the SDK's value is stack garbage) |
| after table 7 | `0xe800c`, `0xea00c` | BBH_TX_HNBASE (0, 1) | MC pool address |
| after table 7 | `0xe805c`, `0xea05c` | BBH_TX_DDRTMBASE (0, 1) | TM pool address |
| after table 7 | `0xde008`, `0xde808` | BBH_RX_DDRCFG (0, 1) | bits 31–24 = TM address `>> 20`; of the rest, mask `0x00fffff7`, value `0x00000007` |

**Never touch** EMAC 0's UniMAC (`0xd4000`–`0xd4fff`) or its misc block
(`0xdb800`): it may be held in reset, and any access then aborts. The SDK
writes both.

### 1. UBUS masters

| Offset | Register | Mask | Value |
|---|---|---|---|
| `0xd2004` | UBUS_MST_REQ_CNTRL | `0xff030000` | `0x90010000` |
| `0xd200c` | UBUS_MST_HP | `0x000f0f01` | `0x00020101` |
| `0xd2000` | UBUS_MST_EN | `0x00000001` | `0x00000001` |
| `0xd2404` | UBUS_MST_REQ_CNTRL | `0xff030000` | `0x90010000` |
| `0xd240c` | UBUS_MST_HP | `0x000f0f01` | `0x000d0b01` |
| `0xd2400` | UBUS_MST_EN | `0x00000001` | `0x00000001` |
| `0xd2804` | UBUS_MST_REQ_CNTRL | `0xff030000` | `0x90010000` |
| `0xd280c` | UBUS_MST_HP | `0x000f0f05` | `0x00060105` |
| `0xd2800` | UBUS_MST_EN | `0x00000001` | `0x00000001` |

### 2. Runner 0 configuration (after its memories are loaded)

| Offset | Register | Mask | Value |
|---|---|---|---|
| `0x99050` | RNR_DDR_LKUP_MASK0 | `0x7fffffff` | `0x000001ff` |
| `0x99054` | RNR_DDR_LKUP_MASK1 | `0x7fffffff` | `0x00000000` |
| `0x99030` | RNR_PSRAM_CFG | `0xffffffff` | `0x00000312` |
| `0x99060` | RNR_PSRAM_LKUP_MASK0 | `0x7fffffff` | `0x0000ffff` |
| `0x990f8` | RNR_MAIN_SCH_CFG | `0xffffffff` | `0x0000004e` |
| `0x990fc` | RNR_PICO_SCH_CFG | `0xffffffff` | `0x00000053` |
| `0x99038` | RNR_CNTR_CFG | `0x00001fff` | `0x00000b00` |
| `0x99000` | RNR_GLOBAL_CTRL | `0x0003ff00` | `0x00031f00` |

### 3. Runner 1 configuration

| Offset | Register | Mask | Value |
|---|---|---|---|
| `0x9a050` | RNR_DDR_LKUP_MASK0 | `0x7fffffff` | `0x000001ff` |
| `0x9a054` | RNR_DDR_LKUP_MASK1 | `0x7fffffff` | `0x00000000` |
| `0x9a030` | RNR_PSRAM_CFG | `0xffffffff` | `0x00000312` |
| `0x9a060` | RNR_PSRAM_LKUP_MASK0 | `0x7fffffff` | `0x0000ffff` |
| `0x9a0f8` | RNR_MAIN_SCH_CFG | `0xffffffff` | `0x0000004e` |
| `0x9a0fc` | RNR_PICO_SCH_CFG | `0xffffffff` | `0x00000053` |
| `0x9a038` | RNR_CNTR_CFG | `0x00001fff` | `0x00000b00` |
| `0x9a000` | RNR_GLOBAL_CTRL | `0x0003ff00` | `0x00031f00` |

### 4. Ingress handler

| Offset | Register | Mask | Value |
|---|---|---|---|
| `0xd0838` | IH_RNRA_IHRSP_ADDR | `0x0000ffff` | `0x000016de` |
| `0xd083c` | IH_RNRB_IHRSP_ADDR | `0x0000ffff` | `0x000016de` |
| `0xd0840` | IH_RNRA_CNGS_RPT_ADDR | `0x0000ffff` | `0x00000000` |
| `0xd0844` | IH_RNRB_CNGS_RPT_ADDR | `0x0000ffff` | `0x00000000` |
| `0xd0848` | IH_RNR_CNGS_RPT_CFG | `0x00000003` | `0x00000000` |
| `0xd0874` | IH_IH_MISC_CFG | `0x00000fff` | `0x00000013` |
| `0xd0814` | IH_PHL_OFFSET_CFG | `0x3f3f3f3f` | `0x00001212` |
| `0xd0818` | IH_PHH_OFFSET_CFG | `0x3f3f3f3f` | `0x12121200` |
| `0xd0830` | IH_RNRA_RB_BASE | `0xffffffff` | `0x00000000` |
| `0xd0834` | IH_RNRB_RB_BASE | `0xffffffff` | `0x00000000` |
| `0xd0854` | IH_RBPM_BAT_CFG | `0x00000077` | `0x00000022` |
| `0xd0a38` | IH_RNRA_CNGS_TRSH_CFG | `0x7f7f7f7f` | `0x20202020` |
| `0xd0a3c` | IH_RNRB_CNGS_TRSH_CFG | `0x7f7f7f7f` | `0x20202020` |
| `0xd084c` | IH_RADDR0_CFG | `0x00007f7f` | `0x00000c1c` |
| `0xd0850` | IH_RADDR1_CFG | `0x7f7f7f00` | `0x02030000` |
| `0xd0a44` | IH_PARSE_LAYER_PER_PORT_CFG | `0x000fffff` | `0x000ffc0f` |
| `0xd0a48` | IH_PROP_SIZE_PER_PORT_CFG0 | `0xffffffff` | `0x00000000` |
| `0xd0a4c` | IH_PROP_SIZE_PER_PORT_CFG1 | `0x000000ff` | `0x00000000` |
| `0xd080c` | IH_IQL_PRIOR_CFG | `0x0000ffff` | `0x00000204` |
| `0xd0824` | IH_IQL_CNGS_THRS_CFG | `0x00007f7f` | `0x00001f41` |
| `0xd0804` | IH_IQ_BASE_CFG | `0x0ff000ff` | `0x0a600040` |
| `0xd0808` | IH_IQ_SIZE_CFG | `0x0ff000ff` | `0x01400024` |
| `0xd0820` | IH_IQ_WEIGHT_CFG | `0x0ff000ff` | `0x01100011` |
| `0xd0810` | IH_IQH_PRIOR_CFG | `0x00ffff00` | `0x00010400` |
| `0xd0828` | IH_IQH_CNGS_THRS_CFG | `0x007f7f00` | `0x00411f00` |
| `0xd0a40` | IH_WAN_PER_PORT_CFG | `0x000003ff` | `0x00000021` |
| `0xd0004` | IH_LKUP_TBL1_LUT_CFG | `0x07ff1fff` | `0x006d0000` |
| `0xd002c` | IH_LKUP_TBL1_CAM_CFG | `0x00011fff` | `0x00010640` |
| `0xd0054` | IH_LKUP_TBL1_LUT_CNXT_CFG | `0x00031fff` | `0x00010500` |
| `0xd0080` | IH_LKUP_TBL1_CAM_CNXT_CFG | `0x00001fff` | `0x00000758` |
| `0xd0118` | IH_LKUP_TBL1_KEY_CFG | `0x0003ffff` | `0x00000002` |
| `0xd011c` | IH_LKUP_TBL1_KEY_P0_MASKL | `0xffffffff` | `0xffffffff` |
| `0xd0120` | IH_LKUP_TBL1_KEY_P0_MASKH | `0x0fffffff` | `0x0000ffff` |
| `0xd0124` | IH_LKUP_TBL1_KEY_P1_MASKL | `0xffffffff` | `0x00000000` |
| `0xd0128` | IH_LKUP_TBL1_KEY_P1_MASKH | `0x0fffffff` | `0x00000000` |
| `0xd0230` | IH_LKUP_TBL1_GL_MASK | `0x00007fff` | `0x00000fff` |
| `0xd000c` | IH_LKUP_TBL3_LUT_CFG | `0x07ff1fff` | `0x005b1400` |
| `0xd0034` | IH_LKUP_TBL3_CAM_CFG | `0x00011fff` | `0x00011260` |
| `0xd005c` | IH_LKUP_TBL3_LUT_CNXT_CFG | `0x00031fff` | `0x00030000` |
| `0xd0088` | IH_LKUP_TBL3_CAM_CNXT_CFG | `0x00001fff` | `0x00000000` |
| `0xd0140` | IH_LKUP_TBL3_KEY_CFG | `0x0003ffff` | `0x00000066` |
| `0xd0144` | IH_LKUP_TBL3_KEY_P0_MASKL | `0xffffffff` | `0x001fff00` |
| `0xd0148` | IH_LKUP_TBL3_KEY_P0_MASKH | `0x0fffffff` | `0x00000000` |
| `0xd014c` | IH_LKUP_TBL3_KEY_P1_MASKL | `0xffffffff` | `0x00000000` |
| `0xd0150` | IH_LKUP_TBL3_KEY_P1_MASKH | `0x0fffffff` | `0x00000000` |
| `0xd0238` | IH_LKUP_TBL3_GL_MASK | `0x00007fff` | `0x00001f3f` |
| `0xd0010` | IH_LKUP_TBL4_LUT_CFG | `0x07ff1fff` | `0x005b1500` |
| `0xd0038` | IH_LKUP_TBL4_CAM_CFG | `0x00011fff` | `0x00011380` |
| `0xd0060` | IH_LKUP_TBL4_LUT_CNXT_CFG | `0x00031fff` | `0x00030000` |
| `0xd008c` | IH_LKUP_TBL4_CAM_CNXT_CFG | `0x00001fff` | `0x00000000` |
| `0xd0154` | IH_LKUP_TBL4_KEY_CFG | `0x0003ffff` | `0x00010066` |
| `0xd0158` | IH_LKUP_TBL4_KEY_P0_MASKL | `0xffffffff` | `0x001fff00` |
| `0xd015c` | IH_LKUP_TBL4_KEY_P0_MASKH | `0x0fffffff` | `0x00000000` |
| `0xd0160` | IH_LKUP_TBL4_KEY_P1_MASKL | `0xffffffff` | `0x00000000` |
| `0xd0164` | IH_LKUP_TBL4_KEY_P1_MASKH | `0x0fffffff` | `0x00000000` |
| `0xd023c` | IH_LKUP_TBL4_GL_MASK | `0x00007fff` | `0x00001f3f` |
| `0xd0018` | IH_LKUP_TBL6_LUT_CFG | `0x07ff1fff` | `0x00580660` |
| `0xd0040` | IH_LKUP_TBL6_CAM_CFG | `0x00011fff` | `0x00000000` |
| `0xd0068` | IH_LKUP_TBL6_LUT_CNXT_CFG | `0x00031fff` | `0x00030000` |
| `0xd0094` | IH_LKUP_TBL6_CAM_CNXT_CFG | `0x00001fff` | `0x00000000` |
| `0xd017c` | IH_LKUP_TBL6_KEY_CFG | `0x0003ffff` | `0x0000008a` |
| `0xd0180` | IH_LKUP_TBL6_KEY_P0_MASKL | `0xffffffff` | `0xffffffff` |
| `0xd0184` | IH_LKUP_TBL6_KEY_P0_MASKH | `0x0fffffff` | `0x00000000` |
| `0xd0188` | IH_LKUP_TBL6_KEY_P1_MASKL | `0xffffffff` | `0x00000000` |
| `0xd018c` | IH_LKUP_TBL6_KEY_P1_MASKH | `0x0fffffff` | `0x00000000` |
| `0xd0244` | IH_LKUP_TBL6_GL_MASK | `0x00007fff` | `0x000001ff` |
| `0xd0024` | IH_LKUP_TBL9_LUT_CFG | `0x07ff1fff` | `0x036d0000` |
| `0xd004c` | IH_LKUP_TBL9_CAM_CFG | `0x00011fff` | `0x00010640` |
| `0xd0074` | IH_LKUP_TBL9_LUT_CNXT_CFG | `0x00031fff` | `0x00010500` |
| `0xd0100` | IH_LKUP_TBL9_CAM_CNXT_CFG | `0x00001fff` | `0x00000758` |
| `0xd0218` | IH_LKUP_TBL9_KEY_CFG | `0x0003ffff` | `0x00000004` |
| `0xd021c` | IH_LKUP_TBL9_KEY_P0_MASKL | `0xffffffff` | `0xffffffff` |
| `0xd0220` | IH_LKUP_TBL9_KEY_P0_MASKH | `0x0fffffff` | `0x0000ffff` |
| `0xd0224` | IH_LKUP_TBL9_KEY_P1_MASKL | `0xffffffff` | `0x00000000` |
| `0xd0228` | IH_LKUP_TBL9_KEY_P1_MASKH | `0x0fffffff` | `0x00000000` |
| `0xd0250` | IH_LKUP_TBL9_GL_MASK | `0x00007fff` | `0x00000fff` |
| `0xd0998` | IH_IH_CLASS0_SEARCH_CFG | `0x003fffff` | `0x0000ffff` |
| `0xd0958` | IH_IH_CLASS0_GENERAL_CFG | `0x00001fff` | `0x00000023` |
| `0xd0a1c` | IH_IH_CLASS9_SEARCH_CFG | `0x003fffff` | `0x00043f91` |
| `0xd097c` | IH_IH_CLASS9_GENERAL_CFG | `0x00001fff` | `0x00001840` |
| `0xd0a20` | IH_IH_CLASS10_SEARCH_CFG | `0x003fffff` | `0x00044f91` |
| `0xd0980` | IH_IH_CLASS10_GENERAL_CFG | `0x00001fff` | `0x00001090` |
| `0xd0a24` | IH_IH_CLASS11_SEARCH_CFG | `0x003fffff` | `0x00044f91` |
| `0xd0984` | IH_IH_CLASS11_GENERAL_CFG | `0x00001fff` | `0x00001090` |
| `0xd0a60` | IH_FW_EN_MTRX_ETH0_SP_CFG | `0x00001fff` | `0x000000de` |
| `0xd0a64` | IH_FW_EN_MTRX_ETH1_SP_CFG | `0x00001fff` | `0x000000fd` |
| `0xd0a68` | IH_FW_EN_MTRX_ETH2_SP_CFG | `0x00001fff` | `0x000000fb` |
| `0xd0a6c` | IH_FW_EN_MTRX_ETH3_SP_CFG | `0x00001fff` | `0x000000f7` |
| `0xd0a70` | IH_FW_EN_MTRX_ETH4_SP_CFG | `0x00001fff` | `0x000000ef` |
| `0xd0a74` | IH_FW_EN_MTRX_GPON_SP_CFG | `0x00001fff` | `0x000000df` |
| `0xd0a78` | IH_FW_EN_MTRX_PCIE0_SP_CFG | `0x00001fff` | `0x000000ff` |
| `0xd0a7c` | IH_FW_EN_MTRX_PCIE1_SP_CFG | `0x00001fff` | `0x000000ff` |
| `0xd040c` | IH_PARSER_PARSER_CFG | `0x0000ffff` | `0x0000c707` |
| `0xd055c` | IH_PARSER_IPV6_HDR_EXT_FLTR_MASK_CFG | `0x00000007` | `0x00000000` |
| `0xd0418` | IH_PARSER_SNAP_ORG_CODE | `0x03ffffff` | `0x00000000` |
| `0xd049c` | IH_PARSER_GRE_PROTOCOL_CFG | `0x0000ffff` | `0x0000880b` |
| `0xd0560` | IH_PARSER_ENG | `0xffffffff` | `0x00018000` |

### 5. SRAM buffer manager (SBPM)

| Offset | Register | Mask | Value |
|---|---|---|---|
| `0xc8048` | SBPM_SP_EN | `0x000000ff` | `0x00000000` |
| `0xc8000` | SBPM_INIT_FREE_LIST | `0xc01fffff` | `0x001ffc00` |
| – | *wait 10 µs* | | |
| `0xc804c` | SBPM_GL_TRSH | `0x03ff03ff` | `0x00000320` |
| `0xc8050` | SBPM_UG0_TRSH | `0xffc0ffc0` | `0xc8000000` |
| `0xc809c` | SBPM_UG0_EXCL_TRSH | `0xffc0ffc0` | `0xc8000000` |
| `0xc8054` | SBPM_UG1_TRSH | `0xffc0ffc0` | `0xc8000000` |
| `0xc8100` | SBPM_UG1_EXCL_TRSH | `0xffc0ffc0` | `0xc8000000` |
| `0xc8058` | SBPM_UG2_TRSH | `0xffc0ffc0` | `0xc8000000` |
| `0xc8104` | SBPM_UG2_EXCL_TRSH | `0xffc0ffc0` | `0xc8000000` |
| `0xc805c` | SBPM_UG3_TRSH | `0xffc0ffc0` | `0xc8000000` |
| `0xc8108` | SBPM_UG3_EXCL_TRSH | `0xffc0ffc0` | `0xc8000000` |
| `0xc8060` | SBPM_UG4_TRSH | `0xffc0ffc0` | `0xc8000000` |
| `0xc810c` | SBPM_UG4_EXCL_TRSH | `0xffc0ffc0` | `0xc8000000` |
| `0xc8064` | SBPM_UG5_TRSH | `0xffc0ffc0` | `0xc8000000` |
| `0xc8110` | SBPM_UG5_EXCL_TRSH | `0xffc0ffc0` | `0xc8000000` |
| `0xc8068` | SBPM_UG6_TRSH | `0xffc0ffc0` | `0xc8000000` |
| `0xc8114` | SBPM_UG6_EXCL_TRSH | `0xffc0ffc0` | `0xc8000000` |
| `0xc806c` | SBPM_UG7_TRSH | `0xffc0ffc0` | `0xc8000000` |
| `0xc8118` | SBPM_UG7_EXCL_TRSH | `0xffc0ffc0` | `0xc8000000` |
| `0xc8158` | SBPM_RADDR_0 | `0x7f7f7f7f` | `0x2f0f3f1f` |
| `0xc815c` | SBPM_RADDR_1 | `0x7f7f7f7f` | `0x29093717` |
| `0xc8160` | SBPM_RADDR_2 | `0x7f7f7f7f` | `0x31112101` |
| `0xc8164` | SBPM_RADDR_3 | `0x007f7f7f` | `0x00060002` |
| `0xc8070` | SBPM_UG_MAP_0 | `0xffffffff` | `0x32105667` |
| `0xc8168` | SBPM_UG_MAP_REG_1 | `0x00ffffff` | `0x00444474` |
| `0xc8138` | SBPM_ERROR_HANDLING_PARAMS | `0x000003ff` | `0x0000012b` |
| `0xc8120` | SBPM_RNR_STAT_MSG_CTRL | `0x00000000` | `0x00000000` |
| `0xc8124` | SBPM_RNR_RPLY_TA | `0x0000ffff` | `0x00001130` |

### 6. DDR buffer manager (BPM)

| Offset | Register | Mask | Value |
|---|---|---|---|
| `0xc400c` | BPM_RAM_INIT | `0xc0000000` | `0xc0000000` |
| – | *wait 10 µs* | | |
| `0xc402c` | BPM_GL_TRSH | `0x3fff000f` | `0x00400001` |
| `0xc4030` | BPM_UG0_TRSH | `0x3fff3fff` | `0x00401400` |
| `0xc410c` | BPM_UG0_EXCL_TRSH | `0x3fff3fff` | `0x00401400` |
| `0xc4034` | BPM_UG1_TRSH | `0x3fff3fff` | `0x00401400` |
| `0xc4110` | BPM_UG1_EXCL_TRSH | `0x3fff3fff` | `0x00401400` |
| `0xc4038` | BPM_UG2_TRSH | `0x3fff3fff` | `0x00401400` |
| `0xc4114` | BPM_UG2_EXCL_TRSH | `0x3fff3fff` | `0x00401400` |
| `0xc403c` | BPM_UG3_TRSH | `0x3fff3fff` | `0x00401400` |
| `0xc4118` | BPM_UG3_EXCL_TRSH | `0x3fff3fff` | `0x00401400` |
| `0xc4040` | BPM_UG4_TRSH | `0x3fff3fff` | `0x00401400` |
| `0xc411c` | BPM_UG4_EXCL_TRSH | `0x3fff3fff` | `0x00401400` |
| `0xc4044` | BPM_UG5_TRSH | `0x3fff3fff` | `0x00401400` |
| `0xc4120` | BPM_UG5_EXCL_TRSH | `0x3fff3fff` | `0x00401400` |
| `0xc4048` | BPM_UG6_TRSH | `0x3fff3fff` | `0x00401400` |
| `0xc4124` | BPM_UG6_EXCL_TRSH | `0x3fff3fff` | `0x00401400` |
| `0xc404c` | BPM_UG7_TRSH | `0x3fff3fff` | `0x00400600` |
| `0xc4128` | BPM_UG7_EXCL_TRSH | `0x3fff3fff` | `0x004005e0` |
| `0xc4084` | BPM_RADDR0 | `0x7f7f7f7f` | `0x1f010002` |
| `0xc4088` | BPM_RADDR1 | `0x7f7f7f7f` | `0x1109170f` |
| `0xc412c` | BPM_RADDR2 | `0x0000007f` | `0x00000006` |
| `0xc4050` | BPM_UG_MAP_R0 | `0xffffffff` | `0x32105667` |
| `0xc4108` | BPM_UG_MAP_R1 | `0x00ffffff` | `0x00444474` |
| `0xc4028` | BPM_SP_EN | `0x00000003` | `0x00000003` |
| `0xc413c` | BPM_SPARE | `0x00000100` | `0x00000100` |
| `0xc408c` | BPM_RNR_MSG_CTRL | `0x00000000` | `0x00000000` |
| `0xc4090` | BPM_RNR_RPLY_TA | `0xffffffff` | `0x38fa27e8` |

### 7. Broadbus bridges (BBH) of EMAC 0 and 1

| Offset | Register | Mask | Value |
|---|---|---|---|
| `0xe8000` | BBH_TX_BBCFG_TX | `0x7f7f7f00` | `0x14080c00` |
| `0xe8004` | BBH_TX_BBCFG1_TX | `0x00007f7f` | `0x0000341c` |
| `0xe8008` | BBH_TX_DDRCFG_TX | `0x007f0113` | `0x00200113` |
| `0xe8010` | BBH_TX_TASKLSB | `0x3f3f3f3f` | `0x00000006` |
| `0xe8014` | BBH_TX_TASKMSB | `0x3f3f3f3f` | `0x00000000` |
| `0xe8018` | BBH_TX_TASK8_39 | `0x0000003f` | `0x00000000` |
| `0xe801c` | BBH_TX_PDSIZE0_7 | `0xffffffff` | `0x00000007` |
| `0xe8020` | BBH_TX_PDSIZE8_39 | `0x0000ffff` | `0x00000000` |
| `0xe8024` | BBH_TX_PDBASE0_3 | `0xffffffff` | `0x00000000` |
| `0xe8028` | BBH_TX_PDBASE4_7 | `0xffffffff` | `0x00000000` |
| `0xe802c` | BBH_TX_PDBASE8_39 | `0xffffffff` | `0x00000000` |
| `0xe8030` | BBH_TX_PD_BYTE_TH_EN | `0x00000001` | `0x00000000` |
| `0xe8034` | BBH_TX_PD_BYTE_TH[0] | `0x0fff0fff` | `0x00000000` |
| `0xe8038` | BBH_TX_PD_BYTE_TH[1] | `0x0fff0fff` | `0x00000000` |
| `0xe803c` | BBH_TX_PD_BYTE_TH[2] | `0x0fff0fff` | `0x00000000` |
| `0xe8040` | BBH_TX_PD_BYTE_TH[3] | `0x0fff0fff` | `0x00000000` |
| `0xe8044` | BBH_TX_PD_BYTE_TH[4] | `0x0fff0000` | `0x00000000` |
| `0xe804c` | BBH_TX_DMACFG_TX | `0x010f003f` | `0x00080000` |
| `0xe8050` | BBH_TX_SDMACFG_TX | `0x000f003f` | `0x00040000` |
| `0xe8054` | BBH_TX_RUNNERCFG | `0xffffffff` | `0x15300000` |
| `0xe8058` | BBH_TX_MDUMODE | `0xffff0001` | `0x00000000` |
| `0xe8068` | BBH_TX_EMAC1588 | `0x00000001` | `0x00000000` |
| `0xde000` | BBH_RX_BBCFG | `0x7f7f7f7f` | `0x140c0800` |
| `0xde004` | BBH_RX_BBCFG1 | `0x7f7f7f00` | `0x341c1800` |
| `0xde00c` | BBH_RX_PDBASE | `0xffffffff` | `0x000013c0` |
| `0xde010` | BBH_RX_PDSIZE | `0x007f007f` | `0x00200020` |
| `0xde014` | BBH_RX_RUNNERTASK | `0x3f3f3f3f` | `0x07000708` |
| `0xde018` | BBH_RX_DMAADDR | `0x00003f3f` | `0x00000000` |
| `0xde01c` | BBH_RX_DMACFG | `0x00007f7f` | `0x00000b0b` |
| `0xde020` | BBH_RX_SDMAADDR | `0x00003f3f` | `0x00000000` |
| `0xde024` | BBH_RX_SDMACFG | `0x00007f7f` | `0x00000607` |
| `0xde028` | BBH_RX_MINPKT0 | `0xffffffff` | `0x40404040` |
| `0xde02c` | BBH_RX_MAXPKT0 | `0x3fff3fff` | `0x06000600` |
| `0xde030` | BBH_RX_MAXPKT1 | `0x3fff3fff` | `0x06000600` |
| `0xde034` | BBH_RX_IHCFG | `0x003fffff` | `0x0012000f` |
| `0xde038` | BBH_RX_FLOWCTRL | `0x00000307` | `0x00000300` |
| `0xde03c` | BBH_RX_PERFLOWTH | `0x000000ff` | `0x000000ff` |
| `0xde068` | BBH_RX_PLOAMCFG | `0x0000001f` | `0x00000000` |
| `0xde074` | BBH_RX_REASSEMBLYOFFSET | `0x0000003f` | `0x00000000` |
| `0xde058` | BBH_RX_MINPKTSEL0 | `0x00000003` | `0x00000000` |
| `0xde060` | BBH_RX_MAXPKTSEL0 | `0x00000003` | `0x00000000` |
| `0xde044` | BBH_RX_IHCLASS0 | `0x0000000f` | `0x00000009` |
| `0xde054` | BBH_RX_IHOVERRIDE | `0x00000001` | `0x00000001` |
| `0xea000` | BBH_TX_BBCFG_TX | `0x7f7f7f00` | `0x15010d00` |
| `0xea004` | BBH_TX_BBCFG1_TX | `0x00007f7f` | `0x0000351d` |
| `0xea008` | BBH_TX_DDRCFG_TX | `0x007f0113` | `0x00200113` |
| `0xea010` | BBH_TX_TASKLSB | `0x3f3f3f3f` | `0x0000002a` |
| `0xea014` | BBH_TX_TASKMSB | `0x3f3f3f3f` | `0x00000000` |
| `0xea018` | BBH_TX_TASK8_39 | `0x0000003f` | `0x00000000` |
| `0xea01c` | BBH_TX_PDSIZE0_7 | `0xffffffff` | `0x00000003` |
| `0xea020` | BBH_TX_PDSIZE8_39 | `0x0000ffff` | `0x00000000` |
| `0xea024` | BBH_TX_PDBASE0_3 | `0xffffffff` | `0x00000000` |
| `0xea028` | BBH_TX_PDBASE4_7 | `0xffffffff` | `0x00000000` |
| `0xea02c` | BBH_TX_PDBASE8_39 | `0xffffffff` | `0x00000000` |
| `0xea030` | BBH_TX_PD_BYTE_TH_EN | `0x00000001` | `0x00000000` |
| `0xea034` | BBH_TX_PD_BYTE_TH[0] | `0x0fff0fff` | `0x00000000` |
| `0xea038` | BBH_TX_PD_BYTE_TH[1] | `0x0fff0fff` | `0x00000000` |
| `0xea03c` | BBH_TX_PD_BYTE_TH[2] | `0x0fff0fff` | `0x00000000` |
| `0xea040` | BBH_TX_PD_BYTE_TH[3] | `0x0fff0fff` | `0x00000000` |
| `0xea044` | BBH_TX_PD_BYTE_TH[4] | `0x0fff0000` | `0x00000000` |
| `0xea04c` | BBH_TX_DMACFG_TX | `0x010f003f` | `0x00080008` |
| `0xea050` | BBH_TX_SDMACFG_TX | `0x000f003f` | `0x00040008` |
| `0xea054` | BBH_TX_RUNNERCFG | `0xffffffff` | `0x165a0000` |
| `0xea058` | BBH_TX_MDUMODE | `0xffff0001` | `0x15100001` |
| `0xea068` | BBH_TX_EMAC1588 | `0x00000001` | `0x00000000` |
| `0xde800` | BBH_RX_BBCFG | `0x7f7f7f7f` | `0x150d0901` |
| `0xde804` | BBH_RX_BBCFG1 | `0x7f7f7f00` | `0x351d1900` |
| `0xde80c` | BBH_RX_PDBASE | `0xffffffff` | `0x00001640` |
| `0xde810` | BBH_RX_PDSIZE | `0x007f007f` | `0x00200020` |
| `0xde814` | BBH_RX_RUNNERTASK | `0x3f3f3f3f` | `0x00290000` |
| `0xde818` | BBH_RX_DMAADDR | `0x00003f3f` | `0x00000b0b` |
| `0xde81c` | BBH_RX_DMACFG | `0x00007f7f` | `0x00000b0b` |
| `0xde820` | BBH_RX_SDMAADDR | `0x00003f3f` | `0x00000707` |
| `0xde824` | BBH_RX_SDMACFG | `0x00007f7f` | `0x00000405` |
| `0xde828` | BBH_RX_MINPKT0 | `0xffffffff` | `0x40404040` |
| `0xde82c` | BBH_RX_MAXPKT0 | `0x3fff3fff` | `0x06000600` |
| `0xde830` | BBH_RX_MAXPKT1 | `0x3fff3fff` | `0x06000600` |
| `0xde834` | BBH_RX_IHCFG | `0x003fffff` | `0x00120030` |
| `0xde838` | BBH_RX_FLOWCTRL | `0x00000307` | `0x00000300` |
| `0xde83c` | BBH_RX_PERFLOWTH | `0x000000ff` | `0x000000ff` |
| `0xde868` | BBH_RX_PLOAMCFG | `0x0000001f` | `0x00000000` |
| `0xde874` | BBH_RX_REASSEMBLYOFFSET | `0x0000003f` | `0x00000000` |
| `0xde858` | BBH_RX_MINPKTSEL0 | `0x00000003` | `0x00000000` |
| `0xde860` | BBH_RX_MAXPKTSEL0 | `0x00000003` | `0x00000000` |
| `0xde844` | BBH_RX_IHCLASS0 | `0x0000000f` | `0x0000000b` |
| `0xde854` | BBH_RX_IHOVERRIDE | `0x00000001` | `0x00000000` |

### 8. DMA (0) and SDMA (1) channels

| Offset | Register | Mask | Value |
|---|---|---|---|
| `0xd1004` | DMA_MALLOC[0] | `0x3f3f003f` | `0x000b0000` |
| `0xd1804` | DMA_MALLOC[0] | `0x3f3f003f` | `0x00070000` |
| `0xd1008` | DMA_MALLOC[1] | `0x3f3f003f` | `0x0b0b000b` |
| `0xd1808` | DMA_MALLOC[1] | `0x3f3f003f` | `0x07050007` |
| `0xd1018` | DMA_MALLOC[5] | `0x3f3f003f` | `0x1c13001c` |
| `0xd1818` | DMA_MALLOC[5] | `0x3f3f003f` | `0x0c07000c` |
| `0xd1034` | DMA_U_THRESH[0] | `0x00003f3f` | `0x00000105` |
| `0xd1038` | DMA_U_THRESH[1] | `0x00003f3f` | `0x00000105` |
| `0xd1048` | DMA_U_THRESH[5] | `0x00003f3f` | `0x00000105` |

### 9. Start Runner 0 (pico core only)

| Offset | Register | Mask | Value |
|---|---|---|---|
| `0x99000` | RNR_GLOBAL_CTRL | `0x0403ff02` | `0x04031f02` |

### 10. Start Runner 1 (both cores)

| Offset | Register | Mask | Value |
|---|---|---|---|
| `0x9a000` | RNR_GLOBAL_CTRL | `0x0403ff03` | `0x04031f03` |

### 11. BPM source ports on

| Offset | Register | Mask | Value |
|---|---|---|---|
| `0xc4028` | BPM_SP_EN | `0x0000001f` | `0x0000001b` |

### 12. SBPM source ports on

| Offset | Register | Mask | Value |
|---|---|---|---|
| `0xc8048` | SBPM_SP_EN | `0x000000ff` | `0x0000001b` |

### 13. UniMAC 1 (then set CMD bits 0 and 1: TX and RX on)

| Offset | Register | Mask | Value |
|---|---|---|---|
| `0xd5008` | UMAC_CMD | `0x1fc083ff` | `0x018000d8` |
| `0xd5014` | UMAC_FRM_LEN | `0xffffffff` | `0x0000ffff` |
| `0xdbc00` | UMAC_MISC_CFG | `0x00000001` | `0x00000001` |
| `0xdbc04` | UMAC_MISC_EXT_CFG1 | `0x00003fff` | `0x00000800` |
| `0xdbc08` | UMAC_MISC_EXT_CFG2 | `0x00020000` | `0x00020000` |
