# Control board: power, charging, RTC and 5 V boost

Generated from the KiCad 10 netlist of the Rev F schematics. The `.kicad_sch` files are the source of truth.

## Design intent

- Single LiPo cell on J203 (surface mount so the back stays flat, pin 1 = +), fused by F201 (750 mA resettable PTC) and reverse-polarity protected by Q201/Q206 (R225 = 1M holds Q201 off across Gate-Source by default; Q206 BSS138 pulls Q201 Gate low only when VBAT_RAW > +1.5 V, so a reversed cell stays blocked even when USB biases VBAT to +4.2 V). USB-C sink only, 5.1k on CC1/CC2.
- U204 BQ25186 charges the cell (4.2 V default, 10 mA POR fast-charge default) and makes SYS (4.5 V regulated default; firmware must never switch SYS to VIN pass-through because downstream TPS63802/TPS7A20 have a 6.0 V abs max VIN). TS/MR has a fixed 10k instead of an NTC. I2C 0x6A.
- MAIN_EN is a diode-OR: SW203 in ON, or KEEP_PWR from the MCU, or USB present (R233 = 100k through D206 into R235 = 100k forms a 2:1 divider, giving ~2.0-2.7 V across valid VBUS). All three low must turn +3V3 fully off.
- In HOLD the MCU keeps itself alive with KEEP_PWR until an idle timeout. HOLD_SENSE is high in HOLD and low in ON.
- U205 TPS63802 makes +3V3. EN rising threshold is 1.20 V max and its absolute maximum is 6 V. Target output 3.3 V (FB = 0.5 V).
- No RP2350 pin may be driven while +3V3 is off. SENSE_VBAT is therefore gated by Q203/Q204, HOLD_SENSE by Q205.
- D204 is a silicon diode (1N4148W) on purpose: Schottky leakage into R230 could turn Q205 on when warm.
- U206 RV-3028-C7 runs from +3V3 with VBAT as backup (trickle charger TCE = 0 by factory default; first-boot firmware must program BSM = 11 [Level Switching Mode] and CLKOE = 0 into RTC EEPROM, and reserve its 43 B user EEPROM [10k-cycle endurance at 25 C] for infrequent settings only). CLKOUT (1 Hz when enabled) drives the LCD EXTCOMIN through R242 (330R, Sharp allows 50 ns max EXTCOMIN rise time).
- U207 TPS610997 makes 5V_MIP from +3V3 (stock KiCad `Package_SON:WSON-6-1EP_2x2mm_P0.65mm_EP1x1.6mm`) and disconnects its output when EN_MIP is low. Firmware rule: because Sharp LS032B7DD02 shares unbuffered SPI0 (`DISP_SCK`, `DISP_MOSI`) with the e-paper panels, `5V_MIP` (`EN_MIP` high) remains enabled whenever the MCU is awake (~12 uA static cost) and turns off only in soft sleep or power-off after SPI0, `MIP_CS`, `MIP_DISP`, and `CLKOUT` are driven low. R245/R246 are DNP for the adjustable variant.

## Known open items

- L203 has no specific MPN chosen yet (0805 2.2 uH).
- BQ25186 resets its registers (reverting charge current to 10 mA) after its 160 s watchdog timeout unless firmware disables the watchdog or refreshes I2C.

## Parts

Each pin is listed as `pin (function): net`.

### D203: USBLC6-2SC6

Footprint: `Package_TO_SOT_SMD:SOT-23-6`

- 1 (I/O1_1): `USB_D-`
- 2 (GND_2): `GND`
- 3 (I/O2_3): `USB_D+`
- 4 (I/O2_OUT_4): `USB_D+`
- 5 (VBUS_5): `VBUS`
- 6 (I/O1_OUT_6): `USB_D-`

### J201: USB4105-GF-A

Footprint: `Connector_USB:USB_C_Receptacle_GCT_USB4105-xx-A_16P_TopMnt_Horizontal`

- A1 (GND_A1): `GND`
- A4 (VBUS_A4): `VBUS`
- A5 (CC1_A5): `Net-(J201-CC1)`
- A6 (D+_A6): `USB_D+`
- A7 (D-_A7): `USB_D-`
- A8 (SBU1_A8): `(no connect)`
- A9 (VBUS_A9): `VBUS`
- A12 (GND_A12): `GND`
- B1 (GND_B1): `GND`
- B4 (VBUS_B4): `VBUS`
- B5 (CC2_B5): `Net-(J201-CC2)`
- B6 (D+_B6): `USB_D+`
- B7 (D-_B7): `USB_D-`
- B8 (SBU2_B8): `(no connect)`
- B9 (VBUS_B9): `VBUS`
- B12 (GND_B12): `GND`
- SH (SHIELD_SH): `GND`

### Q201: DMG3415

Footprint: `Package_TO_SOT_SMD:SOT-23`

- 1 (G_1): `/control_side/Q201_G`
- 2 (S_2): `VBAT`
- 3 (D_3): `/control_side/VBAT_RAW`

### Q203: DMG3415

Footprint: `Package_TO_SOT_SMD:SOT-23`

- 1 (G_1): `Net-(Q203-G)`
- 2 (S_2): `VBAT`
- 3 (D_3): `Net-(Q203-D)`

### Q204: BSS138

Footprint: `Package_TO_SOT_SMD:SOT-23`

- 1 (G_1): `+3V3`
- 2 (S_2): `GND`
- 3 (D_3): `Net-(Q203-G)`

### Q205: BSS138

Footprint: `Package_TO_SOT_SMD:SOT-23`

- 1 (G_1): `SW_ON_RAW`
- 2 (S_2): `GND`
- 3 (D_3): `HOLD_SENSE`

### Q206: BSS138

Footprint: `Package_TO_SOT_SMD:SOT-23`

- 1 (G_1): `Net-(Q206-G)`
- 2 (S_2): `GND`
- 3 (D_3): `/control_side/Q201_G`

### SW203: JS102011SAQN (ON/HOLD)

Footprint: `Button_Switch_SMD:SW_SPDT_CK_JS102011SAQN`

- 1 (ON_1): `SW_ON_RAW`
- 2 (COM_2): `SYS`
- 3 (HOLD_3): `(no connect)`

### U204: BQ25186DLHR

Footprint: `Package_DFN_QFN:Texas_DLH0010A_WSON-10-1EP_2.2x2mm_P0.4mm_EP0.9x1.5mm`

- 1 (SYS_1): `SYS`
- 2 (BAT_2): `VBAT`
- 3 (~{PG}/GPO_3): `(no connect)`
- 4 (~{CE}_4): `GND`
- 5 (GND_5): `GND`
- 6 (TS/MR_6): `Net-(U204-TS/MR)`
- 7 (SDA_7): `I2C1_SDA`
- 8 (SCL_8): `I2C1_SCL`
- 9 (~{INT}_9): `INT_N`
- 10 (IN_10): `VBUS`
- 11 (EP_11): `GND`

### U205: TPS63802DLAR

Footprint: `Tome:TI_VSON-HR-10_3x2mm_DLA`

- 1 (EN_1): `MAIN_EN`
- 2 (MODE_2): `GND`
- 3 (AGND_3): `GND`
- 4 (FB_4): `/control_side/BUCK_FB`
- 5 (PG_5): `(no connect)`
- 6 (VOUT_6): `+3V3`
- 7 (L2_7): `Net-(U205-L2)`
- 8 (GND_8): `GND`
- 9 (L1_9): `Net-(U205-L1)`
- 10 (VIN_10): `SYS`

### U206: RV-3028-C7

Footprint: `Package_SON:MicroCrystal_C7_SON-8_1.5x3.2mm_P0.9mm`

- 1 (CLKOUT_1): `Net-(U206-CLKOUT)`
- 2 (~{INT}_2): `INT_N`
- 3 (SCL_3): `I2C1_SCL`
- 4 (SDA_4): `I2C1_SDA`
- 5 (GND_5): `GND`
- 6 (VBACKUP_6): `VBAT`
- 7 (VDD_7): `+3V3`
- 8 (EVI_8): `GND`

### U207: TPS610997DRVR

Footprint: `Package_SON:WSON-6-1EP_2x2mm_P0.65mm_EP1x1.6mm`

- 1 (GND_1): `GND`
- 2 (VOUT_2): `5V_MIP`
- 3 (FB_3): `Net-(U207-FB)`
- 4 (EN_4): `EN_MIP`
- 5 (SW_5): `Net-(U207-SW)`
- 6 (VIN_6): `+3V3`
- 7 (EP_7): `GND`

### Two-pin parts

| Ref | Value | Pin 1 | Pin 2 | Footprint | Fitted |
|---|---|---|---|---|---|
| C222 | 100n | `DET_VBUS` | `GND` | C_0402_1005Metric | yes |
| C223 | 10u | `VBUS` | `GND` | C_0805_2012Metric | yes |
| C224 | 1u | `VBUS` | `GND` | C_0402_1005Metric | yes |
| C225 | 10u | `VBAT` | `GND` | C_0805_2012Metric | yes |
| C226 | 1u | `VBAT` | `GND` | C_0402_1005Metric | yes |
| C227 | 10u | `SYS` | `GND` | C_0805_2012Metric | yes |
| C228 | 10u | `SYS` | `GND` | C_0805_2012Metric | yes |
| C229 | 100n | `SENSE_VBAT` | `GND` | C_0402_1005Metric | yes |
| C230 | 100n | `HOLD_SENSE` | `GND` | C_0402_1005Metric | yes |
| C231 | 10u | `SYS` | `GND` | C_0805_2012Metric | yes |
| C232 | 100n | `SYS` | `GND` | C_0402_1005Metric | yes |
| C233 | 22u | `+3V3` | `GND` | C_0805_2012Metric | yes |
| C234 | 22u | `+3V3` | `GND` | C_0805_2012Metric | yes |
| C235 | 100n | `+3V3` | `GND` | C_0402_1005Metric | yes |
| C236 | 100n | `+3V3` | `GND` | C_0402_1005Metric | yes |
| C237 | 100n | `VBAT` | `GND` | C_0402_1005Metric | yes |
| C238 | 10u | `+3V3` | `GND` | C_0805_2012Metric | yes |
| C239 | 10u | `5V_MIP` | `GND` | C_0805_2012Metric | yes |
| C240 | 10u | `5V_MIP` | `GND` | C_0805_2012Metric | yes |
| D204 | 1N4148W | `MAIN_EN` | `SW_ON_RAW` | D_SOD-123 | yes |
| D205 | MBR0530 | `MAIN_EN` | `KEEP_PWR` | D_SOD-123 | yes |
| D206 | MBR0530 | `MAIN_EN` | `Net-(D206-A)` | D_SOD-123 | yes |
| F201 | 750mA | `Net-(J203-Pin_1)` | `/control_side/VBAT_RAW` | Fuse_0805_2012Metric | yes |
| J203 | S2B-PH-SM4-TB (LiPo) | `Net-(J203-Pin_1)` | `GND` (also MP) | JST_PH_S2B-PH-SM4-TB_1x02-1MP_P2.00mm_Horizontal | yes |
| L202 | 0.47uH DFE201612E-R47M | `Net-(U205-L1)` | `Net-(U205-L2)` | L_Murata_DFE201610P | yes |
| L203 | 2.2uH | `+3V3` | `Net-(U207-SW)` | L_0805_2012Metric | yes |
| R221 | 5.1k | `Net-(J201-CC1)` | `GND` | R_0402_1005Metric | yes |
| R222 | 5.1k | `Net-(J201-CC2)` | `GND` | R_0402_1005Metric | yes |
| R223 | 5.6k 1% | `VBUS` | `DET_VBUS` | R_0402_1005Metric | yes |
| R224 | 8.2k 1% | `DET_VBUS` | `GND` | R_0402_1005Metric | yes |
| R225 | 1M | `VBAT` | `/control_side/Q201_G` | R_0402_1005Metric | yes |
| R226 | 10k 1% | `GND` | `Net-(U204-TS/MR)` | R_0402_1005Metric | yes |
| R227 | 100k 1% | `Net-(Q203-D)` | `SENSE_VBAT` | R_0402_1005Metric | yes |
| R228 | 100k 1% | `SENSE_VBAT` | `GND` | R_0402_1005Metric | yes |
| R229 | 1M | `VBAT` | `Net-(Q203-G)` | R_0402_1005Metric | yes |
| R230 | 100k | `SW_ON_RAW` | `GND` | R_0402_1005Metric | yes |
| R231 | 100k | `+3V3` | `HOLD_SENSE` | R_0402_1005Metric | yes |
| R232 | 100k | `KEEP_PWR` | `GND` | R_0402_1005Metric | yes |
| R233 | 100k | `VBUS` | `Net-(D206-A)` | R_0402_1005Metric | yes |
| R235 | 100k | `MAIN_EN` | `GND` | R_0402_1005Metric | yes |
| R236 | 511k 1% | `+3V3` | `/control_side/BUCK_FB` | R_0402_1005Metric | yes |
| R237 | 91k 1% | `/control_side/BUCK_FB` | `GND` | R_0402_1005Metric | yes |
| R238 | 1k (DNP) | `+3V3` | `GND` | R_0402_1005Metric | no |
| R239 | 4.7k | `+3V3` | `I2C1_SDA` | R_0402_1005Metric | yes |
| R240 | 4.7k | `+3V3` | `I2C1_SCL` | R_0402_1005Metric | yes |
| R241 | 10k | `+3V3` | `INT_N` | R_0402_1005Metric | yes |
| R242 | 330R | `Net-(U206-CLKOUT)` | `H_MIP_EXTCOMIN` | R_0402_1005Metric | yes |
| R243 | 100k | `EN_MIP` | `GND` | R_0402_1005Metric | yes |
| R244 | 0R | `Net-(U207-FB)` | `GND` | R_0402_1005Metric | yes |
| R245 | 1M (DNP) | `5V_MIP` | `Net-(U207-FB)` | R_0402_1005Metric | no |
| R246 | 249k (DNP) | `Net-(U207-FB)` | `GND` | R_0402_1005Metric | no |
| R263 | 100k | `/control_side/VBAT_RAW` | `Net-(Q206-G)` | R_0402_1005Metric | yes |

## Nets

Every connection in the whole design for each net this section touches. GND is omitted.

- `+3V3`: C1.1, C2.1, C204.1, C205.1, C208.1, C209.1, C210.1, C213.1, C215.1, C216.1, C233.1, C234.1, C235.1, C236.1, C238.1, C241.1, C246.1, C247.1, C248.1, C302.1, C401.2, C407.2, C501.2, C507.2, D210.5, D211.5, D305.5, D306.5, J204.13, J204.28, J206.2, J206.9, J301.13, J301.28, J304.2, J304.9, J401.15, J401.16, J501.15, J501.16, J601.2, J601.9, L203.1, L401.1, L501.1, Q204.1, R216.2, R220.1, R231.1, R236.1, R238.1, R239.1, R240.1, R241.1, R255.1, R256.1, R312.1, R315.1, R601.1, R602.1, R603.1, U1.5, U1.15, U1.24, U1.29, U1.41, U1.50, U1.59, U1.60, U1.64, U1.68, U1.69, U1.76, U2.8, U205.6, U206.7, U207.6, U208.1
- `/control_side/BUCK_FB`: R236.2, R237.1, U205.4
- `/control_side/Q201_G`: Q201.1, Q206.3, R225.2
- `/control_side/VBAT_RAW`: F201.2, Q201.3, R263.1
- `5V_MIP`: C239.1, C240.1, C303.1, C331.1, C332.1, J204.20, J204.21, J301.20, J301.21, J303.6, J303.7, J303.8, R245.1, U207.2
- `DET_VBUS`: C222.1, R223.2, R224.1, U1.1
- `EN_MIP`: R243.1, U1.26, U207.4
- `HOLD_SENSE`: C230.1, Q205.3, R231.2, U1.80
- `H_MIP_EXTCOMIN`: J204.24, J301.17, J303.4, R242.2
- `I2C1_SCL`: R240.2, U1.4, U204.8, U206.3
- `I2C1_SDA`: R239.2, U1.3, U204.7, U206.4
- `INT_N`: R241.2, U1.2, U204.9, U206.2
- `KEEP_PWR`: D205.2, R232.1, U1.78
- `MAIN_EN`: D204.1, D205.1, D206.1, R235.1, U205.1
- `Net-(D206-A)`: D206.2, R233.2
- `Net-(J201-CC1)`: J201.A5, R221.1
- `Net-(J201-CC2)`: J201.B5, R222.1
- `Net-(J203-Pin_1)`: F201.1, J203.1
- `Net-(Q203-D)`: Q203.3, R227.1
- `Net-(Q203-G)`: Q203.1, Q204.3, R229.2
- `Net-(Q206-G)`: Q206.1, R263.2
- `Net-(U204-TS/MR)`: R226.2, U204.6
- `Net-(U205-L1)`: L202.1, U205.9
- `Net-(U205-L2)`: L202.2, U205.7
- `Net-(U206-CLKOUT)`: R242.1, U206.1
- `Net-(U207-FB)`: R244.1, R245.2, R246.1, U207.3
- `Net-(U207-SW)`: L203.2, U207.5
- `SENSE_VBAT`: C229.1, R227.2, R228.1, U1.57
- `SW_ON_RAW`: D204.2, Q205.1, R230.1, SW203.1
- `SYS`: C227.1, C228.1, C231.1, C232.1, C301.1, C304.1, C305.1, J204.2, J204.39, J301.2, J301.39, SW203.2, U204.1, U205.10, U301.1
- `USB_D+`: D203.3, D203.4, J201.A6, J201.B6, R215.1
- `USB_D-`: D203.1, D203.6, J201.A7, J201.B7, R214.1
- `VBAT`: C225.1, C226.1, C237.1, Q201.2, Q203.2, R225.1, R229.1, U204.2, U206.6
- `VBUS`: C223.1, C224.1, D203.5, J201.A4, J201.A9, J201.B4, J201.B9, R223.1, R233.1, U204.10

## Custom footprint pads

Positions and sizes in mm, top view, Y pointing down.

### TI_VSON-HR-10_3x2mm_DLA

- 1: at (-0.9, -1), size 0.6 x 0.25
- 2: at (-0.9, -0.5), size 0.6 x 0.25
- 3: at (-0.9, 0), size 0.6 x 0.25
- 4: at (-0.9, 0.5), size 0.6 x 0.25
- 5: at (-0.9, 1), size 0.6 x 0.25
- 6: at (0.75, 1), size 0.9 x 0.25
- 7: at (0.75, 0.5), size 0.9 x 0.25
- 8: at (0.55, 0), size 1.3 x 0.25
- 9: at (0.75, -0.5), size 0.9 x 0.25
- 10: at (0.75, -1), size 0.9 x 0.25
