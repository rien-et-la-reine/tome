# Peripheral board: hinge, displays and encoder slot, plus both e-paper circuits and the encoder module

Generated from the KiCad 10 netlist of the Rev F schematics. The `.kicad_sch` files are the source of truth.

## Design intent

- Both mainboards place components on `F.Cu` (the face pointing away from the e-paper panels, which are taped to separate backing plates). Across the clamshell hinge, `J204` (`F.Cu`, left edge facing `-X`) mates via a flat untwisted 40-pin FPC/FFC with `J301` (`F.Cu`, right edge facing `+X`), so `J301` is wired **`41 - k`** relative to `J204` (see the hinge table below).
- `J303` is the outward-facing Sharp `LS032B7DD02` (`LD-29205C` Table 8-1 verified: `1:SCLK, 2:SI, 3:SCS, 4:EXTCOMIN, 5:DISP, 6:VDDA, 7:VDD, 8:EXTMODE, 9:VSS, 10:VSSA`). It sits above the LCD on `F.Cu` at `0 deg` (`Hirose_FH34SRJ-10S-0.5SH_1x10-1MP_P0.50mm_Horizontal`, opening at `+Y`, facing the LCD). The LCD is mounted with its cable pointing up, straight into `J303` without a fold.
- `J401`/`J501` are 24-pin dual-contact `Tome:Hirose_FH34SRJ-24S-0.5SH_1x24-1MP_P0.50mm_Horizontal` connectors (`1.0 mm` tall, top + bottom contacts, `MP` grounded) on `F.Cu` at `±90 deg` along the outer vertical edges for `GDEH0576T81` e-paper panels (`SSD2677` controller) in portrait orientation. The footprint is numbered from the right (as Hirose draws it), which matches the panel tail once it wraps behind the board. Both panels stay on `+3V3` (deep sleep ~1 uA).
- `J304` is the single encoder module port on the `ENC2`/`MOD2` bus, with `D305`/`D306` (`SRV05-4`) ESD protection. Each half of the device has one encoder module: `J206` serves the control half and `J304` the peripheral half.
- Encoder slots (`J206`, `J304`) and the encoder module (`J601`) use mirror-symmetric power (`1 & 10 = GND`, `2 & 9 = +3V3`) so neither cable style can short power, and `J601` wires its signals in **`11 - k`** (`10..1`) order so standard off-the-shelf flat untwisted same-side 10-pin JST-SH cables work directly (see the encoder cable table below).
- Encoder lines have 47k pull-ups and a `10k / 10 nF` RC filter on the module. `J602` (`SM03B-SRSS-TB`, fitted on the standard main module) takes the Raspberry Pi Debug Probe 3-pin UART cable: `1:MOD_IO2 [RX], 2:GND, 3:MOD_IO1 [TX]`, named from the MCU's side.

## Known open items

- `R402`/`R502` = `2.2R` is confirmed by the panel datasheet's reference circuit.
- `J401`/`J501` pins 6 and 7 (external temperature sensor, unused) are grounded, as the panel and SSD2677 datasheets ask.

## Parts

Each pin is listed as `pin (function): net`.

### D305: SRV05-4

Footprint: `Package_TO_SOT_SMD:SOT-23-6`

- 1 (I/O1_1): `ENC2_A`
- 2 (VN_2): `GND`
- 3 (I/O2_3): `ENC2_B`
- 4 (I/O3_4): `ENC2_SW`
- 5 (VP_5): `+3V3`
- 6 (I/O4_6): `MOD2_ID`

### D306: SRV05-4

Footprint: `Package_TO_SOT_SMD:SOT-23-6`

- 1 (I/O1_1): `MOD2_IO1`
- 2 (VN_2): `GND`
- 3 (I/O2_3): `MOD2_IO2`
- 4 (I/O3_4): `GND`
- 5 (VP_5): `+3V3`
- 6 (I/O4_6): `GND`

### J301: FH34SRJ-40S-0.5SH

Footprint: `Tome:Hirose_FH34SRJ-40S-0.5SH_1x40-1MP_P0.50mm_Horizontal`

- 1 (Pin_1_1): `GND`
- 2 (Pin_2_2): `SYS`
- 3 (Pin_3_3): `GND`
- 4 (Pin_4_4): `HP_MIC`
- 5 (Pin_5_5): `GND`
- 6 (Pin_6_6): `GND`
- 7 (Pin_7_7): `H_DISP_SCK`
- 8 (Pin_8_8): `GND`
- 9 (Pin_9_9): `H_DISP_MOSI`
- 10 (Pin_10_10): `GND`
- 11 (Pin_11_11): `DISP_DC`
- 12 (Pin_12_12): `GND`
- 13 (Pin_13_13): `+3V3`
- 14 (Pin_14_14): `DISP_CS_L`
- 15 (Pin_15_15): `DISP_RST_L`
- 16 (Pin_16_16): `DISP_BUSY_L`
- 17 (Pin_17_17): `H_MIP_EXTCOMIN`
- 18 (Pin_18_18): `MIP_DISP`
- 19 (Pin_19_19): `MIP_CS`
- 20 (Pin_20_20): `5V_MIP`
- 21 (Pin_21_21): `5V_MIP`
- 22 (Pin_22_22): `MOD2_IO2`
- 23 (Pin_23_23): `MOD2_IO1`
- 24 (Pin_24_24): `MOD2_ID`
- 25 (Pin_25_25): `ENC2_SW`
- 26 (Pin_26_26): `ENC2_B`
- 27 (Pin_27_27): `ENC2_A`
- 28 (Pin_28_28): `+3V3`
- 29 (Pin_29_29): `GND`
- 30 (Pin_30_30): `DET_HP`
- 31 (Pin_31_31): `H_EN_AUDIO`
- 32 (Pin_32_32): `EN_AMP`
- 33 (Pin_33_33): `H_DAC_XSMT`
- 34 (Pin_34_34): `H_I2S_DIN`
- 35 (Pin_35_35): `H_I2S_LRCK`
- 36 (Pin_36_36): `GND`
- 37 (Pin_37_37): `H_I2S_BCK`
- 38 (Pin_38_38): `GND`
- 39 (Pin_39_39): `SYS`
- 40 (Pin_40_40): `GND`
- MP (MountPin_MP): `GND`

### J303: FH34SRJ-10S-0.5SH

Footprint: `Tome:Hirose_FH34SRJ-10S-0.5SH_1x10-1MP_P0.50mm_Horizontal`

- 1 (Pin_1_1): `H_DISP_SCK`
- 2 (Pin_2_2): `H_DISP_MOSI`
- 3 (Pin_3_3): `MIP_CS`
- 4 (Pin_4_4): `H_MIP_EXTCOMIN`
- 5 (Pin_5_5): `MIP_DISP`
- 6 (Pin_6_6): `5V_MIP`
- 7 (Pin_7_7): `5V_MIP`
- 8 (Pin_8_8): `5V_MIP`
- 9 (Pin_9_9): `GND`
- 10 (Pin_10_10): `GND`
- MP (MountPin_MP): `GND`

### J304: SM10B-SRSS-TB

Footprint: `Connector_JST:JST_SH_SM10B-SRSS-TB_1x10-1MP_P1.00mm_Horizontal`

- 1 (Pin_1_1): `GND`
- 2 (Pin_2_2): `+3V3`
- 3 (Pin_3_3): `ENC2_A`
- 4 (Pin_4_4): `ENC2_B`
- 5 (Pin_5_5): `ENC2_SW`
- 6 (Pin_6_6): `MOD2_ID`
- 7 (Pin_7_7): `MOD2_IO1`
- 8 (Pin_8_8): `MOD2_IO2`
- 9 (Pin_9_9): `+3V3`
- 10 (Pin_10_10): `GND`
- MP (MountPin_MP): `GND`

### J401: FH34SRJ-24S-0.5SH

Footprint: `Tome:Hirose_FH34SRJ-24S-0.5SH_1x24-1MP_P0.50mm_Horizontal`

- 1 (Pin_1_1): `(no connect)`
- 2 (Pin_2_2): `/control_side/screen_right/GDR`
- 3 (Pin_3_3): `/control_side/screen_right/RESE`
- 4 (Pin_4_4): `(no connect)`
- 5 (Pin_5_5): `Net-(J401-Pin_5)`
- 6 (Pin_6_6): `GND`
- 7 (Pin_7_7): `GND`
- 8 (Pin_8_8): `GND`
- 9 (Pin_9_9): `DISP_BUSY_R`
- 10 (Pin_10_10): `DISP_RST_R`
- 11 (Pin_11_11): `DISP_DC`
- 12 (Pin_12_12): `DISP_CS_R`
- 13 (Pin_13_13): `DISP_SCK`
- 14 (Pin_14_14): `DISP_MOSI`
- 15 (Pin_15_15): `+3V3`
- 16 (Pin_16_16): `+3V3`
- 17 (Pin_17_17): `GND`
- 18 (Pin_18_18): `Net-(J401-Pin_18)`
- 19 (Pin_19_19): `(no connect)`
- 20 (Pin_20_20): `Net-(J401-Pin_20)`
- 21 (Pin_21_21): `/control_side/screen_right/PREVGH`
- 22 (Pin_22_22): `Net-(J401-Pin_22)`
- 23 (Pin_23_23): `/control_side/screen_right/PREVGL`
- 24 (Pin_24_24): `Net-(J401-Pin_24)`
- MP (MountPin_MP): `GND`

### J501: FH34SRJ-24S-0.5SH

Footprint: `Tome:Hirose_FH34SRJ-24S-0.5SH_1x24-1MP_P0.50mm_Horizontal`

- 1 (Pin_1_1): `(no connect)`
- 2 (Pin_2_2): `/peripheral_side/screen_left/GDR`
- 3 (Pin_3_3): `/peripheral_side/screen_left/RESE`
- 4 (Pin_4_4): `(no connect)`
- 5 (Pin_5_5): `Net-(J501-Pin_5)`
- 6 (Pin_6_6): `GND`
- 7 (Pin_7_7): `GND`
- 8 (Pin_8_8): `GND`
- 9 (Pin_9_9): `DISP_BUSY_L`
- 10 (Pin_10_10): `DISP_RST_L`
- 11 (Pin_11_11): `DISP_DC`
- 12 (Pin_12_12): `DISP_CS_L`
- 13 (Pin_13_13): `H_DISP_SCK`
- 14 (Pin_14_14): `H_DISP_MOSI`
- 15 (Pin_15_15): `+3V3`
- 16 (Pin_16_16): `+3V3`
- 17 (Pin_17_17): `GND`
- 18 (Pin_18_18): `Net-(J501-Pin_18)`
- 19 (Pin_19_19): `(no connect)`
- 20 (Pin_20_20): `Net-(J501-Pin_20)`
- 21 (Pin_21_21): `/peripheral_side/screen_left/PREVGH`
- 22 (Pin_22_22): `Net-(J501-Pin_22)`
- 23 (Pin_23_23): `/peripheral_side/screen_left/PREVGL`
- 24 (Pin_24_24): `Net-(J501-Pin_24)`
- MP (MountPin_MP): `GND`

### J601: BM10B-SRSS-TB

Footprint: `Connector_JST:JST_SH_BM10B-SRSS-TB_1x10-1MP_P1.00mm_Vertical`

- 1 (Pin_1_1): `GND`
- 2 (Pin_2_2): `+3V3`
- 3 (Pin_3_3): `MOD_IO2`
- 4 (Pin_4_4): `MOD_IO1`
- 5 (Pin_5_5): `MOD_ID`
- 6 (Pin_6_6): `ENC_SW`
- 7 (Pin_7_7): `ENC_B`
- 8 (Pin_8_8): `ENC_A`
- 9 (Pin_9_9): `+3V3`
- 10 (Pin_10_10): `GND`
- MP (MountPin_MP): `GND`

### J602: SM03B-SRSS-TB

Footprint: `Connector_JST:JST_SH_SM03B-SRSS-TB_1x03-1MP_P1.00mm_Horizontal`

- 1 (Pin_1_1): `MOD_IO2`
- 2 (Pin_2_2): `GND`
- 3 (Pin_3_3): `MOD_IO1`
- MP (MountPin_MP): `GND`

### Q401: Si1308EDL

Footprint: `Package_TO_SOT_SMD:SOT-323_SC-70`

- 1 (G_1): `/control_side/screen_right/GDR`
- 2 (S_2): `/control_side/screen_right/RESE`
- 3 (D_3): `Net-(D401-A)`

### Q501: Si1308EDL

Footprint: `Package_TO_SOT_SMD:SOT-323_SC-70`

- 1 (G_1): `/peripheral_side/screen_left/GDR`
- 2 (S_2): `/peripheral_side/screen_left/RESE`
- 3 (D_3): `Net-(D501-A)`

### SW601: PEC11L

Footprint: `Rotary_Encoder:RotaryEncoder_Alps_EC11E-Switch_Vertical_H20mm` (the Bourns PEC11L uses the same pin pattern)

- S1 (S1_S1): `/encoder_module/ENC_SW_RAW`
- S2 (S2_S2): `GND`
- A (A_A): `/encoder_module/ENC_A_RAW`
- B (B_B): `/encoder_module/ENC_B_RAW`
- C (C_C): `GND`

### Two-pin parts

| Ref | Value | Pin 1 | Pin 2 | Footprint | Fitted |
|---|---|---|---|---|---|
| C301 | 10u | `SYS` | `GND` | C_0805_2012Metric | yes |
| C302 | 10u | `+3V3` | `GND` | C_0805_2012Metric | yes |
| C303 | 10u | `5V_MIP` | `GND` | C_0805_2012Metric | yes |
| C331 | 1uF 25V | `5V_MIP` | `GND` | C_0603_1608Metric | yes |
| C332 | 100n | `5V_MIP` | `GND` | C_0402_1005Metric | yes |
| C333 | 100n | `MOD2_ID` | `GND` | C_0402_1005Metric | yes |
| C401 | 1uF 25V | `GND` | `+3V3` | C_0603_1608Metric | yes |
| C402 | 1uF 25V | `GND` | `Net-(J401-Pin_18)` | C_0603_1608Metric | yes |
| C403 | 4.7uF 25V | `GND` | `Net-(J401-Pin_22)` | C_0805_2012Metric | yes |
| C404 | 4.7uF 25V | `GND` | `Net-(J401-Pin_5)` | C_0805_2012Metric | yes |
| C405 | 4.7uF 25V | `GND` | `Net-(J401-Pin_20)` | C_0805_2012Metric | yes |
| C406 | 1uF 25V | `GND` | `Net-(J401-Pin_24)` | C_0603_1608Metric | yes |
| C407 | 4.7uF 25V | `GND` | `+3V3` | C_0805_2012Metric | yes |
| C408 | 4.7uF 25V | `GND` | `/control_side/screen_right/PREVGH` | C_0805_2012Metric | yes |
| C409 | 4.7uF 25V | `Net-(D402-A)` | `Net-(D401-A)` | C_0805_2012Metric | yes |
| C410 | 4.7uF 25V | `GND` | `/control_side/screen_right/PREVGL` | C_0805_2012Metric | yes |
| C501 | 1uF 25V | `GND` | `+3V3` | C_0603_1608Metric | yes |
| C502 | 1uF 25V | `GND` | `Net-(J501-Pin_18)` | C_0603_1608Metric | yes |
| C503 | 4.7uF 25V | `GND` | `Net-(J501-Pin_22)` | C_0805_2012Metric | yes |
| C504 | 4.7uF 25V | `GND` | `Net-(J501-Pin_5)` | C_0805_2012Metric | yes |
| C505 | 4.7uF 25V | `GND` | `Net-(J501-Pin_20)` | C_0805_2012Metric | yes |
| C506 | 1uF 25V | `GND` | `Net-(J501-Pin_24)` | C_0603_1608Metric | yes |
| C507 | 4.7uF 25V | `GND` | `+3V3` | C_0805_2012Metric | yes |
| C508 | 4.7uF 25V | `GND` | `/peripheral_side/screen_left/PREVGH` | C_0805_2012Metric | yes |
| C509 | 4.7uF 25V | `Net-(D502-A)` | `Net-(D501-A)` | C_0805_2012Metric | yes |
| C510 | 4.7uF 25V | `GND` | `/peripheral_side/screen_left/PREVGL` | C_0805_2012Metric | yes |
| C601 | 10nF | `ENC_A` | `GND` | C_0402_1005Metric | yes |
| C602 | 10nF | `ENC_B` | `GND` | C_0402_1005Metric | yes |
| C603 | 10nF | `ENC_SW` | `GND` | C_0402_1005Metric | yes |
| D401 | MBR0530 | `/control_side/screen_right/PREVGH` | `Net-(D401-A)` | D_SOD-123 | yes |
| D402 | MBR0530 | `GND` | `Net-(D402-A)` | D_SOD-123 | yes |
| D403 | MBR0530 | `Net-(D402-A)` | `/control_side/screen_right/PREVGL` | D_SOD-123 | yes |
| D501 | MBR0530 | `/peripheral_side/screen_left/PREVGH` | `Net-(D501-A)` | D_SOD-123 | yes |
| D502 | MBR0530 | `GND` | `Net-(D502-A)` | D_SOD-123 | yes |
| D503 | MBR0530 | `Net-(D502-A)` | `/peripheral_side/screen_left/PREVGL` | D_SOD-123 | yes |
| L401 | 47uH 500mA | `+3V3` | `Net-(D401-A)` | L_APV_ANR3015 | yes |
| L501 | 47uH 500mA | `+3V3` | `Net-(D501-A)` | L_APV_ANR3015 | yes |
| R313 | 100k 1% | `MIP_CS` | `GND` | R_0402_1005Metric | yes |
| R314 | 100k 1% | `MIP_DISP` | `GND` | R_0402_1005Metric | yes |
| R315 | 100k 1% | `+3V3` | `MOD2_ID` | R_0402_1005Metric | yes |
| R401 | 1M | `GND` | `/control_side/screen_right/GDR` | R_0402_1005Metric | yes |
| R402 | 2.2 1% | `/control_side/screen_right/RESE` | `GND` | R_0603_1608Metric | yes |
| R501 | 1M | `GND` | `/peripheral_side/screen_left/GDR` | R_0402_1005Metric | yes |
| R502 | 2.2 1% | `/peripheral_side/screen_left/RESE` | `GND` | R_0603_1608Metric | yes |
| R601 | 47k | `+3V3` | `/encoder_module/ENC_A_RAW` | R_0402_1005Metric | yes |
| R602 | 47k | `+3V3` | `/encoder_module/ENC_B_RAW` | R_0402_1005Metric | yes |
| R603 | 47k | `+3V3` | `/encoder_module/ENC_SW_RAW` | R_0402_1005Metric | yes |
| R604 | 10k | `/encoder_module/ENC_A_RAW` | `ENC_A` | R_0402_1005Metric | yes |
| R605 | 10k | `/encoder_module/ENC_B_RAW` | `ENC_B` | R_0402_1005Metric | yes |
| R606 | 10k | `/encoder_module/ENC_SW_RAW` | `ENC_SW` | R_0402_1005Metric | yes |
| R607 | 100k 1% | `MOD_ID` | `GND` | R_0402_1005Metric | yes |

## Nets

Every connection in the whole design for each net this section touches. GND is omitted.

- `+3V3`: C1.1, C2.1, C204.1, C205.1, C208.1, C209.1, C210.1, C213.1, C215.1, C216.1, C233.1, C234.1, C235.1, C236.1, C238.1, C241.1, C246.1, C247.1, C248.1, C253.1, C302.1, C401.2, C407.2, C501.2, C507.2, D203.5, D210.5, D211.5, D305.5, D306.5, J204.13, J204.28, J206.2, J206.9, J301.13, J301.28, J304.2, J304.9, J401.15, J401.16, J501.15, J501.16, J601.2, J601.9, L203.1, L401.1, L501.1, R216.2, R220.1, R231.1, R236.1, R238.1, R239.1, R240.1, R241.1, R255.1, R256.1, R312.1, R315.1, R601.1, R602.1, R603.1, U1.5, U1.15, U1.24, U1.29, U1.41, U1.50, U1.59, U1.60, U1.64, U1.68, U1.69, U1.76, U2.8, U205.6, U206.7, U207.6, U208.1
- `/control_side/screen_right/GDR`: J401.2, Q401.1, R401.2
- `/control_side/screen_right/PREVGH`: C408.2, D401.1, J401.21
- `/control_side/screen_right/PREVGL`: C410.2, D403.2, J401.23
- `/control_side/screen_right/RESE`: J401.3, Q401.2, R402.1
- `/encoder_module/ENC_A_RAW`: R601.2, R604.1, SW601.A
- `/encoder_module/ENC_B_RAW`: R602.2, R605.1, SW601.B
- `/encoder_module/ENC_SW_RAW`: R603.2, R606.1, SW601.S1
- `/peripheral_side/screen_left/GDR`: J501.2, Q501.1, R501.2
- `/peripheral_side/screen_left/PREVGH`: C508.2, D501.1, J501.21
- `/peripheral_side/screen_left/PREVGL`: C510.2, D503.2, J501.23
- `/peripheral_side/screen_left/RESE`: J501.3, Q501.2, R502.1
- `5V_MIP`: C239.1, C240.1, C303.1, C331.1, C332.1, J204.20, J204.21, J301.20, J301.21, J303.6, J303.7, J303.8, R245.1, U207.2
- `DET_HP`: C330.1, J204.11, J301.30, R312.2, R318.2, U1.40
- `DISP_BUSY_L`: J204.25, J301.16, J501.9, U1.22
- `DISP_BUSY_R`: J401.9, U1.23
- `DISP_CS_L`: J204.27, J301.14, J501.12, U1.20
- `DISP_CS_R`: J401.12, U1.21
- `DISP_DC`: J204.30, J301.11, J401.11, J501.11, U1.16
- `DISP_MOSI`: J401.14, R261.1, U1.19
- `DISP_RST_L`: J204.26, J301.15, J501.10, U1.17
- `DISP_RST_R`: J401.10, U1.48
- `DISP_SCK`: J401.13, R262.1, U1.18
- `ENC2_A`: D305.1, J204.14, J301.27, J304.3, U1.45
- `ENC2_B`: D305.3, J204.15, J301.26, J304.4, U1.46
- `ENC2_SW`: D305.4, J204.16, J301.25, J304.5, U1.47
- `ENC_A`: C601.1, J601.8, R604.2
- `ENC_B`: C602.1, J601.7, R605.2
- `ENC_SW`: C603.1, J601.6, R606.2
- `EN_AMP`: J204.9, J301.32, R305.1, U1.39, U303.13
- `HP_MIC`: C329.1, D303.1, J204.37, J301.4, J302.S, R311.2, U1.58
- `H_DAC_XSMT`: J204.8, J301.33, R259.2, R302.1, U302.17
- `H_DISP_MOSI`: J204.32, J301.9, J303.2, J501.14, R261.2
- `H_DISP_SCK`: J204.34, J301.7, J303.1, J501.13, R262.2
- `H_EN_AUDIO`: J204.10, J301.31, R260.2, R301.1, U301.3
- `H_I2S_BCK`: J204.4, J301.37, R257.2, U302.13
- `H_I2S_DIN`: J204.7, J301.34, R264.2, U302.14
- `H_I2S_LRCK`: J204.6, J301.35, R258.2, U302.15
- `H_MIP_EXTCOMIN`: J204.24, J301.17, J303.4, R242.2
- `MIP_CS`: J204.22, J301.19, J303.3, R313.1, U1.25
- `MIP_DISP`: J204.23, J301.18, J303.5, R314.1, U1.27
- `MOD2_ID`: C333.1, D305.6, J204.17, J301.24, J304.6, R315.2, U1.52
- `MOD2_IO1`: D306.1, J204.18, J301.23, J304.7, U1.55
- `MOD2_IO2`: D306.3, J204.19, J301.22, J304.8, U1.56
- `MOD_ID`: J601.5, R607.1
- `MOD_IO1`: J601.4, J602.3
- `MOD_IO2`: J601.3, J602.1
- `Net-(D401-A)`: C409.2, D401.2, L401.2, Q401.3
- `Net-(D402-A)`: C409.1, D402.2, D403.1
- `Net-(D501-A)`: C509.2, D501.2, L501.2, Q501.3
- `Net-(D502-A)`: C509.1, D502.2, D503.1
- `Net-(J401-Pin_18)`: C402.2, J401.18
- `Net-(J401-Pin_20)`: C405.2, J401.20
- `Net-(J401-Pin_22)`: C403.2, J401.22
- `Net-(J401-Pin_24)`: C406.2, J401.24
- `Net-(J401-Pin_5)`: C404.2, J401.5
- `Net-(J501-Pin_18)`: C502.2, J501.18
- `Net-(J501-Pin_20)`: C505.2, J501.20
- `Net-(J501-Pin_22)`: C503.2, J501.22
- `Net-(J501-Pin_24)`: C506.2, J501.24
- `Net-(J501-Pin_5)`: C504.2, J501.5
- `SYS`: C227.1, C228.1, C231.1, C232.1, C301.1, C304.1, C305.1, J204.2, J204.39, J301.2, J301.39, L204.2, R268.1, SW203.2, U204.9, U205.10, U301.1

## Hinge table

| J204 Pin (control `F.Cu`) | J301 Pin (peripheral `F.Cu`, `41-k`) | J204 net | J301 net |
|---|---|---|---|
| 1 | 40 | `GND` | `GND` |
| 2 | 39 | `SYS` | `SYS` |
| 3 | 38 | `GND` | `GND` |
| 4 | 37 | `H_I2S_BCK` | `H_I2S_BCK` |
| 5 | 36 | `GND` | `GND` |
| 6 | 35 | `H_I2S_LRCK` | `H_I2S_LRCK` |
| 7 | 34 | `H_I2S_DIN` | `H_I2S_DIN` |
| 8 | 33 | `H_DAC_XSMT` | `H_DAC_XSMT` |
| 9 | 32 | `EN_AMP` | `EN_AMP` |
| 10 | 31 | `H_EN_AUDIO` | `H_EN_AUDIO` |
| 11 | 30 | `DET_HP` | `DET_HP` |
| 12 | 29 | `GND` | `GND` |
| 13 | 28 | `+3V3` | `+3V3` |
| 14 | 27 | `ENC2_A` | `ENC2_A` |
| 15 | 26 | `ENC2_B` | `ENC2_B` |
| 16 | 25 | `ENC2_SW` | `ENC2_SW` |
| 17 | 24 | `MOD2_ID` | `MOD2_ID` |
| 18 | 23 | `MOD2_IO1` | `MOD2_IO1` |
| 19 | 22 | `MOD2_IO2` | `MOD2_IO2` |
| 20 | 21 | `5V_MIP` | `5V_MIP` |
| 21 | 20 | `5V_MIP` | `5V_MIP` |
| 22 | 19 | `MIP_CS` | `MIP_CS` |
| 23 | 18 | `MIP_DISP` | `MIP_DISP` |
| 24 | 17 | `H_MIP_EXTCOMIN` | `H_MIP_EXTCOMIN` |
| 25 | 16 | `DISP_BUSY_L` | `DISP_BUSY_L` |
| 26 | 15 | `DISP_RST_L` | `DISP_RST_L` |
| 27 | 14 | `DISP_CS_L` | `DISP_CS_L` |
| 28 | 13 | `+3V3` | `+3V3` |
| 29 | 12 | `GND` | `GND` |
| 30 | 11 | `DISP_DC` | `DISP_DC` |
| 31 | 10 | `GND` | `GND` |
| 32 | 9 | `H_DISP_MOSI` | `H_DISP_MOSI` |
| 33 | 8 | `GND` | `GND` |
| 34 | 7 | `H_DISP_SCK` | `H_DISP_SCK` |
| 35 | 6 | `GND` | `GND` |
| 36 | 5 | `GND` | `GND` |
| 37 | 4 | `HP_MIC` | `HP_MIC` |
| 38 | 3 | `GND` | `GND` |
| 39 | 2 | `SYS` | `SYS` |
| 40 | 1 | `GND` | `GND` |

## Encoder cable table

| Mainboard Pin (`J206` / `J304`) | Module Pin (`J601`, `11-k`) | Control (`J206`) | Peripheral (`J304`) | Module (`J601`) |
|---|---|---|---|---|
| 1 | 10 | `GND` | `GND` | `GND` |
| 2 | 9 | `+3V3` | `+3V3` | `+3V3` |
| 3 | 8 | `ENC1_A` | `ENC2_A` | `ENC_A` |
| 4 | 7 | `ENC1_B` | `ENC2_B` | `ENC_B` |
| 5 | 6 | `ENC1_SW` | `ENC2_SW` | `ENC_SW` |
| 6 | 5 | `MOD1_ID` | `MOD2_ID` | `MOD_ID` |
| 7 | 4 | `MOD1_IO1` | `MOD2_IO1` | `MOD_IO1` |
| 8 | 3 | `MOD1_IO2` | `MOD2_IO2` | `MOD_IO2` |
| 9 | 2 | `+3V3` | `+3V3` | `+3V3` |
| 10 | 1 | `GND` | `GND` | `GND` |

## Custom footprint pads

Positions and sizes in mm, top view, Y pointing down.

### Hirose_FH34SRJ-10S-0.5SH_1x10-1MP_P0.50mm_Horizontal

- 1: at (-2.250, -1.25), size 0.30 x 0.80
- 2: at (-1.750, -1.25), size 0.30 x 0.80
- 3: at (-1.250, -1.25), size 0.30 x 0.80
- 4: at (-0.750, -1.25), size 0.30 x 0.80
- 5: at (-0.250, -1.25), size 0.30 x 0.80
- 6: at (0.250, -1.25), size 0.30 x 0.80
- 7: at (0.750, -1.25), size 0.30 x 0.80
- 8: at (1.250, -1.25), size 0.30 x 0.80
- 9: at (1.750, -1.25), size 0.30 x 0.80
- 10: at (2.250, -1.25), size 0.30 x 0.80
- MP: at (-3.25, 1.25), size 0.40 x 0.80
- MP: at (3.25, 1.25), size 0.40 x 0.80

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

### Hirose_FH34SRJ-24S-0.5SH_1x24-1MP_P0.50mm_Horizontal

Numbered like Hirose's drawing: contact 1 on the right, seen from above with the cable entering at the bottom.

- 1: at (5.750, -1.25), size 0.30 x 0.80
- 2: at (5.250, -1.25), size 0.30 x 0.80
- 3: at (4.750, -1.25), size 0.30 x 0.80
- 4: at (4.250, -1.25), size 0.30 x 0.80
- 5: at (3.750, -1.25), size 0.30 x 0.80
- 6: at (3.250, -1.25), size 0.30 x 0.80
- 7: at (2.750, -1.25), size 0.30 x 0.80
- 8: at (2.250, -1.25), size 0.30 x 0.80
- 9: at (1.750, -1.25), size 0.30 x 0.80
- 10: at (1.250, -1.25), size 0.30 x 0.80
- 11: at (0.750, -1.25), size 0.30 x 0.80
- 12: at (0.250, -1.25), size 0.30 x 0.80
- 13: at (-0.250, -1.25), size 0.30 x 0.80
- 14: at (-0.750, -1.25), size 0.30 x 0.80
- 15: at (-1.250, -1.25), size 0.30 x 0.80
- 16: at (-1.750, -1.25), size 0.30 x 0.80
- 17: at (-2.250, -1.25), size 0.30 x 0.80
- 18: at (-2.750, -1.25), size 0.30 x 0.80
- 19: at (-3.250, -1.25), size 0.30 x 0.80
- 20: at (-3.750, -1.25), size 0.30 x 0.80
- 21: at (-4.250, -1.25), size 0.30 x 0.80
- 22: at (-4.750, -1.25), size 0.30 x 0.80
- 23: at (-5.250, -1.25), size 0.30 x 0.80
- 24: at (-5.750, -1.25), size 0.30 x 0.80
- MP: at (-6.75, 1.25), size 0.40 x 0.80
- MP: at (6.75, 1.25), size 0.40 x 0.80
