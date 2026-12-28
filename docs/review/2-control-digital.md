# Control board: MCU, PSRAM, SD, hinge and encoder connector

Generated from the KiCad 10 netlist of the Rev F schematics. The `.kicad_sch` files are the source of truth.

## Design intent

- U1 RP2354B (QFN-80, internal 2 MB flash) with 8 MB PSRAM U2 on the shared QSPI bus, chip select on GPIO0.
- L201 (`AOTA-B201610S3R3-101-T`): Pin 1 (polarity dot) is on `+1V1` and Pin 2 on `VREG_LX` (`U1.63`), as in Figure 4 of *Hardware design with RP2350*.
- SPI0 (GPIO16-23) serves both e-paper panels and the memory LCD. SPI1/PIO (GPIO8-15) is 4-bit SD.
- Analog inputs are GPIO40-47: MOD1_ID, MOD2_ID, SENSE_CC (current offered by the USB-C source) and HP_MIC.
- MOD1_IO1/IO2 (GPIO42/43) double as UART1 TX/RX (RP2350 function F11).
- SD power is switched by U208 (TPS22917, active high; the `L` version is inverted and must not be fitted). SD pull-ups go to SD_3V3. Card detect is pulled up to the always-on +3V3.
- SD card-detect and write-protect are in series: both switches close for an inserted, writable card. A locked card reads as "no card" by design so the device never runs without bookmark/checkpoint persistence. R249 (DNP) bypasses write-protect if ever needed.
- J204 is the 40-pin hinge connector (`F.Cu`, left edge facing `-X`). Power is mirror-symmetric (pin k and pin 41-k), and J301 on the peripheral board is wired 41-k so an untwisted flat FPC across two `F.Cu` boards mates every signal straight across.
- Series damping resistors R257-R262 and R264 (33R on clocks/MOSI/DIN, 100R on DAC_XSMT/EN_AUDIO) sit at the driving end of hinge outputs for signal integrity.
- J206 is the main encoder module slot with mirror-symmetric power (`1 & 10 = GND`, `2 & 9 = +3V3`) and `SRV05-4` ESD protection (`D210`/`D211`). MOD1_ID is a resistor divider: 100k 1% pull-up here, resistor to ground on the module.

## Known open items

- Final CS1 part choice (8 MB PSRAM vs 150-mil flash on U2) before fab.

## Parts

Each pin is listed as `pin (function): net`.

### D207: SRV05-4

Footprint: `Package_TO_SOT_SMD:SOT-23-6`

- 1 (I/O1_1): `SD_D0`
- 2 (VN_2): `GND`
- 3 (I/O2_3): `SD_D1`
- 4 (I/O3_4): `SD_D2`
- 5 (VP_5): `SD_3V3`
- 6 (I/O4_6): `SD_D3`

### D208: SRV05-4

Footprint: `Package_TO_SOT_SMD:SOT-23-6`

- 1 (I/O1_1): `SD_CMD`
- 2 (VN_2): `GND`
- 3 (I/O2_3): `CARD_CLK`
- 4 (I/O3_4): `GND`
- 5 (VP_5): `SD_3V3`
- 6 (I/O4_6): `GND`

### D210: SRV05-4

Footprint: `Package_TO_SOT_SMD:SOT-23-6`

- 1 (I/O1_1): `ENC1_A`
- 2 (VN_2): `GND`
- 3 (I/O2_3): `ENC1_B`
- 4 (I/O3_4): `ENC1_SW`
- 5 (VP_5): `+3V3`
- 6 (I/O4_6): `MOD1_ID`

### D211: SRV05-4

Footprint: `Package_TO_SOT_SMD:SOT-23-6`

- 1 (I/O1_1): `MOD1_IO1`
- 2 (VN_2): `GND`
- 3 (I/O2_3): `MOD1_IO2`
- 4 (I/O3_4): `GND`
- 5 (VP_5): `+3V3`
- 6 (I/O4_6): `GND`

### J202: DM1AA-SF-PEJ(82)

Footprint: `Tome:SD_Hirose_DM1AA_SF_PEJ82`

- 1 (CD/DAT3_1): `SD_D3`
- 2 (CMD_2): `SD_CMD`
- 3 (VSS1_3): `GND`
- 4 (VDD_4): `SD_3V3`
- 5 (CLK_5): `CARD_CLK`
- 6 (VSS2_6): `GND`
- 7 (DAT0_7): `SD_D0`
- 8 (DAT1_8): `SD_D1`
- 9 (DAT2_9): `SD_D2`
- CP (CARD_DETECT_CP): `SD_CD`
- SH (SHIELD_SH): `GND`
- SW (COMMON_SW_SW): `Net-(J202-COMMON_SW)`
- WP (WRITE_PROTECT_WP): `GND`

### J204: FH34SRJ-40S-0.5SH

Footprint: `Tome:Hirose_FH34SRJ-40S-0.5SH_1x40-1MP_P0.50mm_Horizontal`

- 1 (Pin_1_1): `GND`
- 2 (Pin_2_2): `SYS`
- 3 (Pin_3_3): `GND`
- 4 (Pin_4_4): `H_I2S_BCK`
- 5 (Pin_5_5): `GND`
- 6 (Pin_6_6): `H_I2S_LRCK`
- 7 (Pin_7_7): `H_I2S_DIN`
- 8 (Pin_8_8): `H_DAC_XSMT`
- 9 (Pin_9_9): `EN_AMP`
- 10 (Pin_10_10): `H_EN_AUDIO`
- 11 (Pin_11_11): `DET_HP`
- 12 (Pin_12_12): `GND`
- 13 (Pin_13_13): `+3V3`
- 14 (Pin_14_14): `ENC2_A`
- 15 (Pin_15_15): `ENC2_B`
- 16 (Pin_16_16): `ENC2_SW`
- 17 (Pin_17_17): `MOD2_ID`
- 18 (Pin_18_18): `MOD2_IO1`
- 19 (Pin_19_19): `MOD2_IO2`
- 20 (Pin_20_20): `5V_MIP`
- 21 (Pin_21_21): `5V_MIP`
- 22 (Pin_22_22): `MIP_CS`
- 23 (Pin_23_23): `MIP_DISP`
- 24 (Pin_24_24): `H_MIP_EXTCOMIN`
- 25 (Pin_25_25): `DISP_BUSY_L`
- 26 (Pin_26_26): `DISP_RST_L`
- 27 (Pin_27_27): `DISP_CS_L`
- 28 (Pin_28_28): `+3V3`
- 29 (Pin_29_29): `GND`
- 30 (Pin_30_30): `DISP_DC`
- 31 (Pin_31_31): `GND`
- 32 (Pin_32_32): `H_DISP_MOSI`
- 33 (Pin_33_33): `GND`
- 34 (Pin_34_34): `H_DISP_SCK`
- 35 (Pin_35_35): `GND`
- 36 (Pin_36_36): `GND`
- 37 (Pin_37_37): `HP_MIC`
- 38 (Pin_38_38): `GND`
- 39 (Pin_39_39): `SYS`
- 40 (Pin_40_40): `GND`
- MP (MountPin_MP): `GND`

### J205: SM03B-SRSS-TB

Footprint: `Connector_JST:JST_SH_SM03B-SRSS-TB_1x03-1MP_P1.00mm_Horizontal`

- 1 (Pin_1_1): `Net-(J205-Pin_1)`
- 2 (Pin_2_2): `GND`
- 3 (Pin_3_3): `Net-(J205-Pin_3)`
- MP (MountPin_MP): `GND`

### J206: SM10B-SRSS-TB

Footprint: `Connector_JST:JST_SH_SM10B-SRSS-TB_1x10-1MP_P1.00mm_Horizontal`

- 1 (Pin_1_1): `GND`
- 2 (Pin_2_2): `+3V3`
- 3 (Pin_3_3): `ENC1_A`
- 4 (Pin_4_4): `ENC1_B`
- 5 (Pin_5_5): `ENC1_SW`
- 6 (Pin_6_6): `MOD1_ID`
- 7 (Pin_7_7): `MOD1_IO1`
- 8 (Pin_8_8): `MOD1_IO2`
- 9 (Pin_9_9): `+3V3`
- 10 (Pin_10_10): `GND`
- MP (MountPin_MP): `GND`

### U1: RP2354B

Footprint: `Package_DFN_QFN:QFN-80-1EP_10x10mm_P0.4mm_EP3.4x3.4mm`

- 1 (GPIO4_1): `DET_VBUS`
- 2 (GPIO5_2): `INT_N`
- 3 (GPIO6_3): `I2C1_SDA`
- 4 (GPIO7_4): `I2C1_SCL`
- 5 (IOVDD_5): `+3V3`
- 6 (GPIO8_6): `SD_D0`
- 7 (GPIO9_7): `SD_D1`
- 8 (GPIO10_8): `SD_D2`
- 9 (GPIO11_9): `SD_D3`
- 10 (DVDD_10): `+1V1`
- 11 (GPIO12_11): `SD_CD`
- 12 (GPIO13_12): `EN_SD_PWR`
- 13 (GPIO14_13): `SD_CLK`
- 14 (GPIO15_14): `SD_CMD`
- 15 (IOVDD_15): `+3V3`
- 16 (GPIO16_16): `DISP_DC`
- 17 (GPIO17_17): `DISP_RST_L`
- 18 (GPIO18_18): `DISP_SCK`
- 19 (GPIO19_19): `DISP_MOSI`
- 20 (GPIO20_20): `DISP_CS_L`
- 21 (GPIO21_21): `DISP_CS_R`
- 22 (GPIO22_22): `DISP_BUSY_L`
- 23 (GPIO23_23): `DISP_BUSY_R`
- 24 (IOVDD_24): `+3V3`
- 25 (GPIO24_25): `MIP_CS`
- 26 (GPIO25_26): `EN_MIP`
- 27 (GPIO26_27): `MIP_DISP`
- 28 (GPIO27_28): `I2S_DIN`
- 29 (IOVDD_29): `+3V3`
- 30 (XIN_30): `Net-(U1-XIN)`
- 31 (XOUT_31): `Net-(U1-XOUT)`
- 32 (DVDD_32): `+1V1`
- 33 (SWCLK_33): `Net-(J205-Pin_1)`
- 34 (SWDIO_34): `Net-(J205-Pin_3)`
- 35 (RUN_35): `Net-(U1-RUN)`
- 36 (GPIO28_36): `I2S_BCK`
- 37 (GPIO29_37): `I2S_LRCK`
- 38 (GPIO30_38): `DAC_XSMT`
- 39 (GPIO31_39): `EN_AMP`
- 40 (GPIO32_40): `DET_HP`
- 41 (IOVDD_41): `+3V3`
- 42 (GPIO33_42): `ENC1_A`
- 43 (GPIO34_43): `ENC1_B`
- 44 (GPIO35_44): `ENC1_SW`
- 45 (GPIO36_45): `ENC2_A`
- 46 (GPIO37_46): `ENC2_B`
- 47 (GPIO38_47): `ENC2_SW`
- 48 (GPIO39_48): `DISP_RST_R`
- 49 (GPIO40/ADC0_49): `MOD1_ID`
- 50 (IOVDD_50): `+3V3`
- 51 (DVDD_51): `+1V1`
- 52 (GPIO41/ADC1_52): `MOD2_ID`
- 53 (GPIO42/ADC2_53): `MOD1_IO1`
- 54 (GPIO43/ADC3_54): `MOD1_IO2`
- 55 (GPIO44/ADC4_55): `MOD2_IO1`
- 56 (GPIO45/ADC5_56): `MOD2_IO2`
- 57 (GPIO46/ADC6_57): `SENSE_CC`
- 58 (GPIO47/ADC7_58): `HP_MIC`
- 59 (ADC_AVDD_59): `+3V3`
- 60 (IOVDD_60): `+3V3`
- 61 (VREG_AVDD_61): `Net-(U1-VREG_AVDD)`
- 62 (VREG_PGND_62): `GND`
- 63 (VREG_LX_63): `Net-(U1-VREG_LX)`
- 64 (VREG_VIN_64): `+3V3`
- 65 (VREG_FB_65): `+1V1`
- 66 (USB_DM_66): `Net-(U1-USB_DM)`
- 67 (USB_DP_67): `Net-(U1-USB_DP)`
- 68 (USB_OTP_VDD_68): `+3V3`
- 69 (QSPI_IOVDD_69): `+3V3`
- 70 (QSPI_SD3_70): `Net-(U1-QSPI_SD3)`
- 71 (QSPI_SCLK_71): `Net-(U1-QSPI_SCLK)`
- 72 (QSPI_SD0_72): `Net-(U1-QSPI_SD0)`
- 73 (QSPI_SD2_73): `Net-(U1-QSPI_SD2)`
- 74 (QSPI_SD1_74): `Net-(U1-QSPI_SD1)`
- 75 (~{QSPI_SS}_75): `BOOT`
- 76 (IOVDD_76): `+3V3`
- 77 (GPIO0_77): `PSRAM_CS`
- 78 (GPIO1_78): `KEEP_PWR`
- 79 (GPIO2_79): `EN_AUDIO`
- 80 (GPIO3_80): `HOLD_SENSE`
- 81 (GND_81): `GND`

### U2: APS6404L-3SQRx-SN

Footprint: `Package_SO:SOIC-8_3.9x4.9mm_P1.27mm`

- 1 (~{CE}_1): `PSRAM_CS`
- 2 (SO/SIO1_2): `Net-(U1-QSPI_SD1)`
- 3 (SIO2_3): `Net-(U1-QSPI_SD2)`
- 4 (VSS_4): `GND`
- 5 (SI/SIO0_5): `Net-(U1-QSPI_SD0)`
- 6 (SCLK_6): `Net-(U1-QSPI_SCLK)`
- 7 (SIO3_7): `Net-(U1-QSPI_SD3)`
- 8 (VDD_8): `+3V3`

### U208: TPS22917DBVR

Footprint: `Package_TO_SOT_SMD:SOT-23-6`

- 1 (VIN_1): `+3V3`
- 2 (GND_2): `GND`
- 3 (ON_3): `EN_SD_PWR`
- 4 (CT_4): `(no connect)`
- 5 (QOD_5): `SD_3V3`
- 6 (VOUT_6): `SD_3V3`

### Y201: ABM8-272-T3

Footprint: `Crystal:Crystal_SMD_3225-4Pin_3.2x2.5mm`

- 1 (1_1): `Net-(U1-XIN)`
- 2 (G_2): `GND`
- 3 (3_3): `Net-(C212-Pad1)`
- 4 (G_4): `GND`

### Two-pin parts

| Ref | Value | Pin 1 | Pin 2 | Footprint | Fitted |
|---|---|---|---|---|---|
| C1 | 1uF 25V | `+3V3` | `GND` | C_0603_1608Metric | yes |
| C2 | 100n | `+3V3` | `GND` | C_0402_1005Metric | yes |
| C204 | 4.7u | `+3V3` | `GND` | C_0402_1005Metric | yes |
| C205 | 100n | `+3V3` | `GND` | C_0402_1005Metric | yes |
| C208 | 100n | `+3V3` | `GND` | C_0402_1005Metric | yes |
| C209 | 100n | `+3V3` | `GND` | C_0402_1005Metric | yes |
| C210 | 100n | `+3V3` | `GND` | C_0402_1005Metric | yes |
| C211 | 15p | `Net-(U1-XIN)` | `GND` | C_0402_1005Metric | yes |
| C212 | 15p | `Net-(C212-Pad1)` | `GND` | C_0402_1005Metric | yes |
| C213 | 100n | `+3V3` | `GND` | C_0402_1005Metric | yes |
| C214 | 4.7u | `Net-(U1-VREG_AVDD)` | `GND` | C_0402_1005Metric | yes |
| C215 | 100n | `+3V3` | `GND` | C_0402_1005Metric | yes |
| C216 | 100n | `+3V3` | `GND` | C_0402_1005Metric | yes |
| C217 | 4.7u | `+1V1` | `GND` | C_0402_1005Metric | yes |
| C218 | 100n | `+1V1` | `GND` | C_0402_1005Metric | yes |
| C219 | 4.7u | `+1V1` | `GND` | C_0402_1005Metric | yes |
| C220 | 100n | `+1V1` | `GND` | C_0402_1005Metric | yes |
| C221 | 100n | `+1V1` | `GND` | C_0402_1005Metric | yes |
| C241 | 1uF 25V | `+3V3` | `GND` | C_0603_1608Metric | yes |
| C242 | 10u | `SD_3V3` | `GND` | C_0805_2012Metric | yes |
| C243 | 100n | `SD_3V3` | `GND` | C_0402_1005Metric | yes |
| C244 | 100n | `SD_CD` | `GND` | C_0402_1005Metric | yes |
| C245 | 100n | `MOD1_ID` | `GND` | C_0402_1005Metric | yes |
| C246 | 100n | `+3V3` | `GND` | C_0402_1005Metric | yes |
| C247 | 100n | `+3V3` | `GND` | C_0402_1005Metric | yes |
| C248 | 100n | `+3V3` | `GND` | C_0402_1005Metric | yes |
| D209 | PESD5V0S1BL | `SD_CD` | `GND` | D_SOD-882 | yes |
| L201 | 3.3u | `+1V1` | `Net-(U1-VREG_LX)` | L_Abracon_AOTA-B201610S | yes |
| R1 | 1k | `GND` | `Net-(R1-Pad2)` | R_0402_1005Metric | yes |
| R210 | 1k | `Net-(R210-Pad1)` | `BOOT` | R_0402_1005Metric | yes |
| R213 | 1k | `Net-(U1-XOUT)` | `Net-(C212-Pad1)` | R_0402_1005Metric | yes |
| R214 | 27.4 | `USB_D-` | `Net-(U1-USB_DM)` | R_0402_1005Metric | yes |
| R215 | 27.4 | `USB_D+` | `Net-(U1-USB_DP)` | R_0402_1005Metric | yes |
| R216 | 33R | `Net-(U1-VREG_AVDD)` | `+3V3` | R_0402_1005Metric | yes |
| R220 | 10k | `+3V3` | `PSRAM_CS` | R_0402_1005Metric | yes |
| R247 | 100k 1% | `EN_SD_PWR` | `GND` | R_0402_1005Metric | yes |
| R248 | 33R | `SD_CLK` | `CARD_CLK` | R_0402_1005Metric | yes |
| R249 | 0R (DNP) | `Net-(J202-COMMON_SW)` | `GND` | R_0402_1005Metric | no |
| R250 | 47k | `SD_3V3` | `SD_D0` | R_0402_1005Metric | yes |
| R251 | 47k | `SD_3V3` | `SD_D1` | R_0402_1005Metric | yes |
| R252 | 47k | `SD_3V3` | `SD_D2` | R_0402_1005Metric | yes |
| R253 | 47k | `SD_3V3` | `SD_D3` | R_0402_1005Metric | yes |
| R254 | 47k | `SD_3V3` | `SD_CMD` | R_0402_1005Metric | yes |
| R255 | 470k | `+3V3` | `SD_CD` | R_0402_1005Metric | yes |
| R256 | 100k 1% | `+3V3` | `MOD1_ID` | R_0402_1005Metric | yes |
| R257 | 33R | `I2S_BCK` | `H_I2S_BCK` | R_0402_1005Metric | yes |
| R258 | 33R | `I2S_LRCK` | `H_I2S_LRCK` | R_0402_1005Metric | yes |
| R259 | 100R | `DAC_XSMT` | `H_DAC_XSMT` | R_0402_1005Metric | yes |
| R260 | 100R | `EN_AUDIO` | `H_EN_AUDIO` | R_0402_1005Metric | yes |
| R261 | 33R | `DISP_MOSI` | `H_DISP_MOSI` | R_0402_1005Metric | yes |
| R262 | 33R | `DISP_SCK` | `H_DISP_SCK` | R_0402_1005Metric | yes |
| R264 | 33R | `I2S_DIN` | `H_I2S_DIN` | R_0402_1005Metric | yes |
| SW201 | [bootstrap button] | `GND` | `Net-(R210-Pad1)` | Panasonic_EVQPUK_EVQPUB | yes |
| SW202 | [reset button] | `Net-(R1-Pad2)` | `Net-(U1-RUN)` | Panasonic_EVQPUK_EVQPUB | yes |

## Nets

Every connection in the whole design for each net this section touches. GND is omitted.

- `+1V1`: C217.1, C218.1, C219.1, C220.1, C221.1, L201.1, U1.10, U1.32, U1.51, U1.65
- `+3V3`: C1.1, C2.1, C204.1, C205.1, C208.1, C209.1, C210.1, C213.1, C215.1, C216.1, C233.1, C234.1, C235.1, C236.1, C238.1, C241.1, C246.1, C247.1, C248.1, C253.1, C302.1, C401.2, C407.2, C501.2, C507.2, D203.5, D210.5, D211.5, D305.5, D306.5, J204.13, J204.28, J206.2, J206.9, J301.13, J301.28, J304.2, J304.9, J401.15, J401.16, J501.15, J501.16, J601.2, J601.9, L203.1, L401.1, L501.1, R216.2, R220.1, R231.1, R236.1, R238.1, R239.1, R240.1, R241.1, R255.1, R256.1, R312.1, R315.1, R601.1, R602.1, R603.1, U1.5, U1.15, U1.24, U1.29, U1.41, U1.50, U1.59, U1.60, U1.64, U1.68, U1.69, U1.76, U2.8, U205.6, U206.7, U207.6, U208.1
- `5V_MIP`: C239.1, C240.1, C303.1, C331.1, C332.1, J204.20, J204.21, J301.20, J301.21, J303.6, J303.7, J303.8, R245.1, U207.2
- `BOOT`: R210.2, U1.75
- `DAC_XSMT`: R259.1, U1.38
- `DET_HP`: C330.1, J204.11, J301.30, R312.2, R318.2, U1.40
- `DET_VBUS`: C222.1, R223.2, R224.1, U1.1
- `DISP_BUSY_L`: J204.25, J301.16, J501.9, U1.22
- `DISP_BUSY_R`: J401.9, U1.23
- `DISP_CS_L`: J204.27, J301.14, J501.12, U1.20
- `DISP_CS_R`: J401.12, U1.21
- `DISP_DC`: J204.30, J301.11, J401.11, J501.11, U1.16
- `DISP_MOSI`: J401.14, R261.1, U1.19
- `DISP_RST_L`: J204.26, J301.15, J501.10, U1.17
- `DISP_RST_R`: J401.10, U1.48
- `DISP_SCK`: J401.13, R262.1, U1.18
- `ENC1_A`: D210.1, J206.3, U1.42
- `ENC1_B`: D210.3, J206.4, U1.43
- `ENC1_SW`: D210.4, J206.5, U1.44
- `ENC2_A`: D305.1, J204.14, J301.27, J304.3, U1.45
- `ENC2_B`: D305.3, J204.15, J301.26, J304.4, U1.46
- `ENC2_SW`: D305.4, J204.16, J301.25, J304.5, U1.47
- `EN_AMP`: J204.9, J301.32, R305.1, U1.39, U303.13
- `EN_AUDIO`: R260.1, U1.79
- `EN_MIP`: R243.1, U1.26, U207.4
- `CARD_CLK`: D208.3, J202.5, R248.2
- `EN_SD_PWR`: R247.1, U1.12, U208.3
- `HOLD_SENSE`: C230.1, Q205.3, R231.2, U1.80
- `HP_MIC`: C329.1, D303.1, J204.37, J301.4, J302.S, R311.2, U1.58
- `H_DAC_XSMT`: J204.8, J301.33, R259.2, R302.1, U302.17
- `H_DISP_MOSI`: J204.32, J301.9, J303.2, J501.14, R261.2
- `H_DISP_SCK`: J204.34, J301.7, J303.1, J501.13, R262.2
- `H_EN_AUDIO`: J204.10, J301.31, R260.2, R301.1, U301.3
- `H_I2S_BCK`: J204.4, J301.37, R257.2, U302.13
- `H_I2S_DIN`: J204.7, J301.34, R264.2, U302.14
- `H_I2S_LRCK`: J204.6, J301.35, R258.2, U302.15
- `H_MIP_EXTCOMIN`: J204.24, J301.17, J303.4, R242.2
- `I2C1_SCL`: R240.2, U1.4, U204.13, U206.3
- `I2C1_SDA`: R239.2, U1.3, U204.12, U206.4
- `I2S_BCK`: R257.1, U1.36
- `I2S_DIN`: R264.1, U1.28
- `I2S_LRCK`: R258.1, U1.37
- `INT_N`: R241.2, U1.2, U204.11, U206.2
- `KEEP_PWR`: D205.2, R232.1, U1.78
- `MIP_CS`: J204.22, J301.19, J303.3, R313.1, U1.25
- `MIP_DISP`: J204.23, J301.18, J303.5, R314.1, U1.27
- `MOD1_ID`: C245.1, D210.6, J206.6, R256.2, U1.49
- `MOD1_IO1`: D211.1, J206.7, U1.53
- `MOD1_IO2`: D211.3, J206.8, U1.54
- `MOD2_ID`: C333.1, D305.6, J204.17, J301.24, J304.6, R315.2, U1.52
- `MOD2_IO1`: D306.1, J204.18, J301.23, J304.7, U1.55
- `MOD2_IO2`: D306.3, J204.19, J301.22, J304.8, U1.56
- `Net-(C212-Pad1)`: C212.1, R213.2, Y201.3
- `Net-(J202-COMMON_SW)`: J202.SW, R249.1
- `Net-(J205-Pin_1)`: J205.1, U1.33
- `Net-(J205-Pin_3)`: J205.3, U1.34
- `Net-(R1-Pad2)`: R1.2, SW202.1
- `Net-(R210-Pad1)`: R210.1, SW201.2
- `Net-(U1-QSPI_SCLK)`: U1.71, U2.6
- `Net-(U1-QSPI_SD0)`: U1.72, U2.5
- `Net-(U1-QSPI_SD1)`: U1.74, U2.2
- `Net-(U1-QSPI_SD2)`: U1.73, U2.3
- `Net-(U1-QSPI_SD3)`: U1.70, U2.7
- `Net-(U1-RUN)`: SW202.2, U1.35
- `Net-(U1-USB_DM)`: R214.2, U1.66
- `Net-(U1-USB_DP)`: R215.2, U1.67
- `Net-(U1-VREG_AVDD)`: C214.1, R216.1, U1.61
- `Net-(U1-VREG_LX)`: L201.2, U1.63
- `Net-(U1-XIN)`: C211.1, U1.30, Y201.1
- `Net-(U1-XOUT)`: R213.1, U1.31
- `PSRAM_CS`: R220.2, U1.77, U2.1
- `SD_3V3`: C242.1, C243.1, D207.5, D208.5, J202.4, R250.1, R251.1, R252.1, R253.1, R254.1, U208.5, U208.6
- `SD_CD`: C244.1, D209.1, J202.CP, R255.2, U1.11
- `SD_CLK`: R248.1, U1.13
- `SD_CMD`: D208.1, J202.2, R254.2, U1.14
- `SD_D0`: D207.1, J202.7, R250.2, U1.6
- `SD_D1`: D207.3, J202.8, R251.2, U1.7
- `SD_D2`: D207.4, J202.9, R252.2, U1.8
- `SD_D3`: D207.6, J202.1, R253.2, U1.9
- `SENSE_CC`: C229.1, R227.2, R228.2, U1.57
- `SYS`: C227.1, C228.1, C231.1, C232.1, C301.1, C304.1, C305.1, J204.2, J204.39, J301.2, J301.39, L204.2, R268.1, SW203.2, U204.9, U205.10, U301.1
- `USB_D+`: D203.4, R215.1
- `USB_D-`: D203.6, R214.1

## Custom footprint pads

Positions and sizes in mm, top view, Y pointing down.

### Hirose_FH34SRJ-40S-0.5SH_1x40-1MP_P0.50mm_Horizontal

- 1: at (-9.750, -1.25), size 0.30 x 0.80
- 2: at (-9.250, -1.25), size 0.30 x 0.80
- 3: at (-8.750, -1.25), size 0.30 x 0.80
- 4: at (-8.250, -1.25), size 0.30 x 0.80
- 5: at (-7.750, -1.25), size 0.30 x 0.80
- 6: at (-7.250, -1.25), size 0.30 x 0.80
- 7: at (-6.750, -1.25), size 0.30 x 0.80
- 8: at (-6.250, -1.25), size 0.30 x 0.80
- 9: at (-5.750, -1.25), size 0.30 x 0.80
- 10: at (-5.250, -1.25), size 0.30 x 0.80
- 11: at (-4.750, -1.25), size 0.30 x 0.80
- 12: at (-4.250, -1.25), size 0.30 x 0.80
- 13: at (-3.750, -1.25), size 0.30 x 0.80
- 14: at (-3.250, -1.25), size 0.30 x 0.80
- 15: at (-2.750, -1.25), size 0.30 x 0.80
- 16: at (-2.250, -1.25), size 0.30 x 0.80
- 17: at (-1.750, -1.25), size 0.30 x 0.80
- 18: at (-1.250, -1.25), size 0.30 x 0.80
- 19: at (-0.750, -1.25), size 0.30 x 0.80
- 20: at (-0.250, -1.25), size 0.30 x 0.80
- 21: at (0.250, -1.25), size 0.30 x 0.80
- 22: at (0.750, -1.25), size 0.30 x 0.80
- 23: at (1.250, -1.25), size 0.30 x 0.80
- 24: at (1.750, -1.25), size 0.30 x 0.80
- 25: at (2.250, -1.25), size 0.30 x 0.80
- 26: at (2.750, -1.25), size 0.30 x 0.80
- 27: at (3.250, -1.25), size 0.30 x 0.80
- 28: at (3.750, -1.25), size 0.30 x 0.80
- 29: at (4.250, -1.25), size 0.30 x 0.80
- 30: at (4.750, -1.25), size 0.30 x 0.80
- 31: at (5.250, -1.25), size 0.30 x 0.80
- 32: at (5.750, -1.25), size 0.30 x 0.80
- 33: at (6.250, -1.25), size 0.30 x 0.80
- 34: at (6.750, -1.25), size 0.30 x 0.80
- 35: at (7.250, -1.25), size 0.30 x 0.80
- 36: at (7.750, -1.25), size 0.30 x 0.80
- 37: at (8.250, -1.25), size 0.30 x 0.80
- 38: at (8.750, -1.25), size 0.30 x 0.80
- 39: at (9.250, -1.25), size 0.30 x 0.80
- 40: at (9.750, -1.25), size 0.30 x 0.80
- MP: at (-10.75, 1.25), size 0.40 x 0.80
- MP: at (10.75, 1.25), size 0.40 x 0.80

## Bring-up test points, mounting holes and fiducials (control board)

- **Test points (`TestPoint_Pad_D1.0mm`, `in_bom no`):** `TP201` (`VBAT_RAW`), `TP202` (`VBAT`), `TP203` (`SYS`), `TP204` (`+3V3`), `TP205` (`+1V1`), `TP206` (`5V_MIP`), `TP207` (`SD_3V3`), `TP208` (`I2C1_SDA`), `TP209` (`I2C1_SCL`), `TP210` (`INT_N`), `TP211`–`TP214` (`GND`), plus `TP401` (`PREVGH`) and `TP402` (`PREVGL`) on `screen_right`.
- **Mounting holes (`MountingHole_2.2mm_M2`, `in_bom no`):** `H201`–`H204` (corners, `4.0 mm` copper keepout via `Tome.kicad_dru`).
- **Fiducials (`Fiducial_0.5mm_Mask1mm`, `in_bom no`):** `FID201`–`FID203`.
