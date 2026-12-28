# Control board: power, charging, RTC and 5 V boost

Generated from the KiCad 10 netlist of the Rev F schematics. The `.kicad_sch` files are the source of truth.

## Design intent

- Single LiPo cell on J203 (JST XH, surface mount so the back stays flat: 1 = +, 2 = -, 3 = the battery's own temperature sensor), fused by F201 (3 A hold resettable PTC, 1812; still holds about 2.4 A at 50 C) and reverse-polarity protected by Q201/Q206 (R225 = 1M holds Q201 off across Gate-Source by default; Q206 BSS138 pulls Q201 Gate low only when VBAT_RAW > +1.5 V, so a reversed cell stays blocked even when USB biases VBAT to +4.2 V). USB-C sink only, 5.1k on CC1/CC2.
- U204 BQ25628E is a 2 A switching charger with a power path (I2C 0x6A, the same address as the BQ25186 it replaces). It charges without firmware, at 4.2 V and 320 mA. R265 caps the input at about 1.34 A (1.19 to 1.49 A over tolerance) and firmware never changes that, so nothing has to be restored when USB is unplugged. An old 500 mA port may cut out once the charge current is raised. SYS follows the battery, stays above about 3.5 V on USB, and is never connected to VBUS.
- Charge at 1.8 A at most. J203 is rated 3 A, but only with AWG 22 leads, and the example battery has AWG 24. `/CE` is tied to GND, so charging also works without firmware. `STAT`, `/PG` and `/QON` are unused.
- The temperature sensor is in the battery (10k NTC, B 3435, from J203 pin 3 to its minus lead). With R226 and R266 it gives TI's 0 to 60 C charging window. R269 (1k) sits in front of U204's TS pin, so a battery whose wires come in a different order passes only a few mA through it.
- R227 and R228 average CC1 and CC2 into SENSE_CC (GPIO46), so firmware can see how much current the USB-C source offers: 0.12 to 0.31 V = 500 mA, 0.35 to 0.58 V = 1.5 A, 0.65 to 1.02 V = 3 A. This is for information only, because R265 sets the input limit. They shift the 5.1k pull-downs by 2.4%, inside the 10% USB-C allows.
- D203, the USB surge protector, has its supply pin (5) on +3V3, not VBUS. On VBUS, the diodes inside it would let the MCU's own D+ pull-up hold VBUS near 2.4 V after a cable is unplugged, and DET_VBUS near 1.4 V, which is neither a clear low nor a clear high. VBUS needs no clamp of its own: U204 takes up to 26 V there. C253 (100 nF) sits at pin 5 and takes up the static discharges that now go into +3V3.
- Battery voltage is read through U204's ADC, so the old gated divider (Q203, Q204, R229) is gone.
- MAIN_EN is a diode-OR: SW203 in ON, or KEEP_PWR from the MCU, or USB present (R233 = 100k through D206 into R235 = 100k forms a 2:1 divider, giving ~2.0-2.7 V across valid VBUS). All three low must turn +3V3 fully off.
- U209 (`TPS3840DL31`, open drain) is the low-battery cutoff. MAIN_EN reaches U205 through R267 (470k), and U209 pulls that pin low when SYS falls below 3.1 V, whatever the switch or the MCU is doing. It lets go above 3.3 V, which USB always provides (SYS is at least 3.52 V then). R268 and C252 filter SYS (10 ms) so that short load dips do not trip it.
- In HOLD the MCU keeps itself alive with KEEP_PWR until an idle timeout. HOLD_SENSE is high in HOLD and low in ON.
- U205 TPS63802 makes +3V3. EN rising threshold is 1.20 V max and its absolute maximum is 6 V. Target output 3.3 V (FB = 0.5 V).
- No RP2350 pin may be driven while +3V3 is off. HOLD_SENSE is therefore gated by Q205. SENSE_CC needs no gate: CC is only live with USB attached, which also turns +3V3 on, and R227/R228 keep the current under 25 uA in the moment before that.
- D204 is a silicon diode (1N4148W) on purpose: Schottky leakage into R230 could turn Q205 on when warm.
- U206 RV-3028-C7 runs from +3V3 with VBAT as backup (trickle charger TCE = 0 by factory default; first-boot firmware must program BSM = 11 [Level Switching Mode] and CLKOE = 0 into RTC EEPROM, and reserve its 43 B user EEPROM [10k-cycle endurance at 25 C] for infrequent settings only). CLKOUT (1 Hz when enabled) drives the LCD EXTCOMIN through R242 (330R, Sharp allows 50 ns max EXTCOMIN rise time). Firmware switches it in the chip's RAM copy: clear CLKOE at boot, because the RAM copy survives a power cut on battery, then set CLKOE = 1 and EERD = 1 (register 0x0F, bit 3) when the LCD is switched on. Without EERD the chip reloads its EEPROM values just before midnight and the 1 Hz stops.
- U207 TPS610997 makes 5V_MIP from +3V3 (stock KiCad `Package_SON:WSON-6-1EP_2x2mm_P0.65mm_EP1x1.6mm`) and disconnects its output when EN_MIP is low. Firmware rule: because Sharp LS032B7DD02 shares unbuffered SPI0 (`DISP_SCK`, `DISP_MOSI`) with the e-paper panels, `5V_MIP` (`EN_MIP` high) remains enabled whenever the MCU is awake (~12 uA static cost) and turns off only in soft sleep or power-off after SPI0, `MIP_CS`, `MIP_DISP`, and `CLKOUT` are driven low. R245/R246 are DNP for the adjustable variant.

## Known open items

- U204 firmware, once at every power-on: write `WATCHDOG = 00`, `TS_ISET_WARM = 00` (no charging above 45 C, the example battery's limit) and the charge current, 1.8 A at most. Leave `EN_EXTILIM = 1`. The charger keeps these settings while the MCU sleeps or hangs.
- U204 only cuts the battery off at 2.2 V, below the cell's own protection (about 2.5 V), so U209 is what protects the cell. After the cutoff about 66 uA still flows if SW203 is left ON (R230 and R235, mostly), which uses up the last 100 mAh in about two months. In HOLD it is a few uA.
- Connect or swap the cell only with USB unplugged. With USB in and no cell fitted, Q201 can be on, so a reversed cell would not be blocked at once.

## Parts

Each pin is listed as `pin (function): net`.

### D203: USBLC6-2SC6

Footprint: `Package_TO_SOT_SMD:SOT-23-6`

- 1 (I/O1_1): `USB_IN_D-`
- 2 (GND_2): `GND`
- 3 (I/O2_3): `USB_IN_D+`
- 4 (I/O2_4): `USB_D+`
- 5 (VBUS_5): `+3V3`
- 6 (I/O1_6): `USB_D-`

### J201: USB4105-GF-A

Footprint: `Connector_USB:USB_C_Receptacle_GCT_USB4105-xx-A_16P_TopMnt_Horizontal`

- A1 (GND_A1): `GND`
- A4 (VBUS_A4): `VBUS`
- A5 (CC1_A5): `CC1`
- A6 (D+_A6): `USB_IN_D+`
- A7 (D-_A7): `USB_IN_D-`
- A8 (SBU1_A8): `(no connect)`
- A9 (VBUS_A9): `VBUS`
- A12 (GND_A12): `GND`
- B1 (GND_B1): `GND`
- B4 (VBUS_B4): `VBUS`
- B5 (CC2_B5): `CC2`
- B6 (D+_B6): `USB_IN_D+`
- B7 (D-_B7): `USB_IN_D-`
- B8 (SBU2_B8): `(no connect)`
- B9 (VBUS_B9): `VBUS`
- B12 (GND_B12): `GND`
- SH (SHIELD_SH): `GND`

### J203: S3B-XH-SM4-TB

Footprint: `Connector_JST:JST_XH_S3B-XH-SM4-TB_1x03-1MP_P2.50mm_Horizontal`

- 1 (Pin_1_1): `Net-(J203-Pin_1)`
- 2 (Pin_2_2): `GND`
- 3 (Pin_3_3): `BAT_TS`
- MP (MountPin_MP): `GND`

### Q201: DMG3415

Footprint: `Package_TO_SOT_SMD:SOT-23`

- 1 (G_1): `/control_side/Q201_G`
- 2 (S_2): `VBAT`
- 3 (D_3): `VBAT_RAW`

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

- 1 (A_1): `SW_ON_RAW`
- 2 (B_2): `SYS`
- 3 (C_3): `(no connect)`

### U204: BQ25628ERYKR

Footprint: `Tome:Texas_RYK0018A_WQFN-HR-18_3x2.5mm_P0.4mm`

- 1 (BTST_1): `Net-(U204-BTST)`
- 2 (REGN_2): `Net-(U204-REGN)`
- 3 (~{PG}_3): `(no connect)`
- 4 (ILIM_4): `Net-(U204-ILIM)`
- 5 (TS_BIAS_5): `TS_BIAS`
- 6 (TS_6): `Net-(U204-TS)`
- 7 (~{QON}_7): `(no connect)`
- 8 (BAT_8): `VBAT`
- 9 (SYS_9): `SYS`
- 10 (STAT_10): `(no connect)`
- 11 (~{INT}_11): `INT_N`
- 12 (SDA_12): `I2C1_SDA`
- 13 (SCL_13): `I2C1_SCL`
- 14 (~{CE}_14): `GND`
- 15 (GND_15): `GND`
- 16 (SW_16): `Net-(U204-SW)`
- 17 (PMID_17): `Net-(U204-PMID)`
- 18 (VBUS_18): `VBUS`

### U205: TPS63802DLAR

Footprint: `Tome:Texas_DLA0010A_VSON-HR-10_2x3mm_P0.5mm`

- 1 (EN_1): `Net-(U205-EN)`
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
- 5 (VSS_5): `GND`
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
- 6 (VI_6): `+3V3`
- 7 (GND_7): `GND`

### U209: TPS3840DL31DBVR

Footprint: `Package_TO_SOT_SMD:SOT-23-5`

- 1 (~{RESET}_1): `Net-(U205-EN)`
- 2 (VDD_2): `Net-(U209-VDD)`
- 3 (GND_3): `GND`
- 4 (~{MR}_4): `(no connect)`
- 5 (CT_5): `(no connect)`

### Two-pin parts

| Ref | Value | Pin 1 | Pin 2 | Footprint | Fitted |
|---|---|---|---|---|---|
| C222 | 100n | `DET_VBUS` | `GND` | C_0402_1005Metric | yes |
| C223 | 10u | `Net-(U204-PMID)` | `GND` | C_0805_2012Metric | yes |
| C224 | 1uF 25V | `VBUS` | `GND` | C_0603_1608Metric | yes |
| C225 | 10u | `VBAT` | `GND` | C_0805_2012Metric | yes |
| C226 | 1uF 25V | `VBAT` | `GND` | C_0603_1608Metric | yes |
| C227 | 10u | `SYS` | `GND` | C_0805_2012Metric | yes |
| C228 | 10u | `SYS` | `GND` | C_0805_2012Metric | yes |
| C229 | 100n | `SENSE_CC` | `GND` | C_0402_1005Metric | yes |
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
| C249 | 47n | `Net-(U204-SW)` | `Net-(U204-BTST)` | C_0402_1005Metric | yes |
| C250 | 4.7uF 25V | `Net-(U204-REGN)` | `GND` | C_0805_2012Metric | yes |
| C251 | 100n | `Net-(U204-PMID)` | `GND` | C_0402_1005Metric | yes |
| C252 | 1uF 25V | `Net-(U209-VDD)` | `GND` | C_0603_1608Metric | yes |
| C253 | 100n | `+3V3` | `GND` | C_0402_1005Metric | yes |
| D204 | 1N4148W | `MAIN_EN` | `SW_ON_RAW` | D_SOD-123 | yes |
| D205 | MBR0530 | `MAIN_EN` | `KEEP_PWR` | D_SOD-123 | yes |
| D206 | MBR0530 | `MAIN_EN` | `Net-(D206-A)` | D_SOD-123 | yes |
| F201 | 3A | `Net-(J203-Pin_1)` | `VBAT_RAW` | Fuse_1812_4532Metric | yes |
| L202 | 0.47uH DFE201612E-R47M | `Net-(U205-L1)` | `Net-(U205-L2)` | L_Murata_DFE201610P | yes |
| L203 | 2.2uH DFE21CCN2R2MELL | `+3V3` | `Net-(U207-SW)` | L_0805_2012Metric | yes |
| L204 | 1uH DFE201612E-1R0M | `Net-(U204-SW)` | `SYS` | L_Murata_DFE201610P | yes |
| R221 | 5.1k | `CC1` | `GND` | R_0402_1005Metric | yes |
| R222 | 5.1k | `CC2` | `GND` | R_0402_1005Metric | yes |
| R223 | 5.6k 1% | `VBUS` | `DET_VBUS` | R_0402_1005Metric | yes |
| R224 | 8.2k 1% | `DET_VBUS` | `GND` | R_0402_1005Metric | yes |
| R225 | 1M | `VBAT` | `/control_side/Q201_G` | R_0402_1005Metric | yes |
| R226 | 5.23k 1% | `TS_BIAS` | `BAT_TS` | R_0402_1005Metric | yes |
| R227 | 100k 1% | `CC1` | `SENSE_CC` | R_0402_1005Metric | yes |
| R228 | 100k 1% | `CC2` | `SENSE_CC` | R_0402_1005Metric | yes |
| R230 | 100k 1% | `SW_ON_RAW` | `GND` | R_0402_1005Metric | yes |
| R231 | 100k 1% | `+3V3` | `HOLD_SENSE` | R_0402_1005Metric | yes |
| R232 | 100k 1% | `KEEP_PWR` | `GND` | R_0402_1005Metric | yes |
| R233 | 100k 1% | `VBUS` | `Net-(D206-A)` | R_0402_1005Metric | yes |
| R235 | 100k 1% | `MAIN_EN` | `GND` | R_0402_1005Metric | yes |
| R236 | 511k 1% | `+3V3` | `/control_side/BUCK_FB` | R_0402_1005Metric | yes |
| R237 | 91k 1% | `/control_side/BUCK_FB` | `GND` | R_0402_1005Metric | yes |
| R238 | 1k (DNP) | `+3V3` | `GND` | R_0402_1005Metric | no |
| R239 | 5.1k | `+3V3` | `I2C1_SDA` | R_0402_1005Metric | yes |
| R240 | 5.1k | `+3V3` | `I2C1_SCL` | R_0402_1005Metric | yes |
| R241 | 10k | `+3V3` | `INT_N` | R_0402_1005Metric | yes |
| R242 | 330R | `Net-(U206-CLKOUT)` | `H_MIP_EXTCOMIN` | R_0402_1005Metric | yes |
| R243 | 100k 1% | `EN_MIP` | `GND` | R_0402_1005Metric | yes |
| R244 | 0R | `Net-(U207-FB)` | `GND` | R_0402_1005Metric | yes |
| R245 | 1M (DNP) | `5V_MIP` | `Net-(U207-FB)` | R_0402_1005Metric | no |
| R246 | 249k (DNP) | `Net-(U207-FB)` | `GND` | R_0402_1005Metric | no |
| R263 | 100k 1% | `VBAT_RAW` | `Net-(Q206-G)` | R_0402_1005Metric | yes |
| R265 | 1.87k 1% | `GND` | `Net-(U204-ILIM)` | R_0402_1005Metric | yes |
| R266 | 30.1k 1% | `BAT_TS` | `GND` | R_0402_1005Metric | yes |
| R267 | 470k | `MAIN_EN` | `Net-(U205-EN)` | R_0402_1005Metric | yes |
| R268 | 10k | `SYS` | `Net-(U209-VDD)` | R_0402_1005Metric | yes |
| R269 | 1k | `Net-(U204-TS)` | `BAT_TS` | R_0402_1005Metric | yes |

## Nets

Every connection in the whole design for each net this section touches. GND is omitted.

- `+3V3`: C1.1, C2.1, C204.1, C205.1, C208.1, C209.1, C210.1, C213.1, C215.1, C216.1, C233.1, C234.1, C235.1, C236.1, C238.1, C241.1, C246.1, C247.1, C248.1, C253.1, C302.1, C401.2, C407.2, C501.2, C507.2, D203.5, D210.5, D211.5, D305.5, D306.5, J204.13, J204.28, J206.2, J206.9, J301.13, J301.28, J304.2, J304.9, J401.15, J401.16, J501.15, J501.16, J601.2, J601.9, L203.1, L401.1, L501.1, R216.2, R220.1, R231.1, R236.1, R238.1, R239.1, R240.1, R241.1, R255.1, R256.1, R312.1, R315.1, R601.1, R602.1, R603.1, U1.5, U1.15, U1.24, U1.29, U1.41, U1.50, U1.59, U1.60, U1.64, U1.68, U1.69, U1.76, U2.8, U205.6, U206.7, U207.6, U208.1
- `/control_side/BUCK_FB`: R236.2, R237.1, U205.4
- `/control_side/Q201_G`: Q201.1, Q206.3, R225.2
- `5V_MIP`: C239.1, C240.1, C303.1, C331.1, C332.1, J204.20, J204.21, J301.20, J301.21, J303.6, J303.7, J303.8, R245.1, U207.2
- `BAT_TS`: J203.3, R226.2, R266.1, R269.2
- `CC1`: J201.A5, R221.1, R227.1
- `CC2`: J201.B5, R222.1, R228.1
- `DET_VBUS`: C222.1, R223.2, R224.1, U1.1
- `EN_MIP`: R243.1, U1.26, U207.4
- `HOLD_SENSE`: C230.1, Q205.3, R231.2, U1.80
- `H_MIP_EXTCOMIN`: J204.24, J301.17, J303.4, R242.2
- `I2C1_SCL`: R240.2, U1.4, U204.13, U206.3
- `I2C1_SDA`: R239.2, U1.3, U204.12, U206.4
- `INT_N`: R241.2, U1.2, U204.11, U206.2
- `KEEP_PWR`: D205.2, R232.1, U1.78
- `MAIN_EN`: D204.1, D205.1, D206.1, R235.1, R267.1
- `Net-(D206-A)`: D206.2, R233.2
- `Net-(J203-Pin_1)`: F201.1, J203.1
- `Net-(Q206-G)`: Q206.1, R263.2
- `Net-(U204-BTST)`: C249.2, U204.1
- `Net-(U204-ILIM)`: R265.2, U204.4
- `Net-(U204-PMID)`: C223.1, C251.1, U204.17
- `Net-(U204-REGN)`: C250.1, U204.2
- `Net-(U204-SW)`: C249.1, L204.1, U204.16
- `Net-(U204-TS)`: R269.1, U204.6
- `Net-(U205-EN)`: R267.2, U205.1, U209.1
- `Net-(U205-L1)`: L202.1, U205.9
- `Net-(U205-L2)`: L202.2, U205.7
- `Net-(U206-CLKOUT)`: R242.1, U206.1
- `Net-(U207-FB)`: R244.1, R245.2, R246.1, U207.3
- `Net-(U207-SW)`: L203.2, U207.5
- `Net-(U209-VDD)`: C252.1, R268.2, U209.2
- `SENSE_CC`: C229.1, R227.2, R228.2, U1.57
- `SW_ON_RAW`: D204.2, Q205.1, R230.1, SW203.1
- `SYS`: C227.1, C228.1, C231.1, C232.1, C301.1, C304.1, C305.1, J204.2, J204.39, J301.2, J301.39, L204.2, R268.1, SW203.2, U204.9, U205.10, U301.1
- `TS_BIAS`: R226.1, U204.5
- `USB_D+`: D203.4, R215.1
- `USB_D-`: D203.6, R214.1
- `USB_IN_D+`: D203.3, J201.A6, J201.B6
- `USB_IN_D-`: D203.1, J201.A7, J201.B7
- `VBAT`: C225.1, C226.1, C237.1, Q201.2, R225.1, U204.8, U206.6
- `VBAT_RAW`: F201.2, Q201.3, R263.1
- `VBUS`: C224.1, J201.A4, J201.A9, J201.B4, J201.B9, R223.1, R233.1, U204.18

## Custom footprint pads

Positions and sizes in mm, top view, Y pointing down.

### Texas_DLA0010A_VSON-HR-10_2x3mm_P0.5mm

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

### Texas_RYK0018A_WQFN-HR-18_3x2.5mm_P0.4mm

From TI drawing 4226526/A. There is no thermal pad. Pads 1, 5, 10 and 14 are L-shaped, given as their two bars.

- 1: at (-1.313, -0.85), size 0.775 x 0.2, and at (-1.025, -1.1), size 0.2 x 0.7
- 2: at (-1.388, -0.393), size 0.625 x 0.2
- 3: at (-1.388, 0.007), size 0.625 x 0.2
- 4: at (-1.388, 0.407), size 0.625 x 0.2
- 5: at (-1.313, 0.85), size 0.775 x 0.2, and at (-1.025, 1.1), size 0.2 x 0.7
- 6: at (-0.625, 1.15), size 0.2 x 0.6
- 7: at (-0.225, 1.15), size 0.2 x 0.6
- 8: at (0.175, 0.95), size 0.2 x 1
- 9: at (0.575, 0.95), size 0.2 x 1
- 10: at (1.288, 0.85), size 0.825 x 0.2, and at (0.975, 1.1), size 0.2 x 0.7
- 11: at (1.4, 0.407), size 0.6 x 0.2
- 12: at (1.4, 0.007), size 0.6 x 0.2
- 13: at (1.4, -0.393), size 0.6 x 0.2
- 14: at (1.288, -0.85), size 0.825 x 0.2, and at (0.975, -1.1), size 0.2 x 0.7
- 15: at (0.575, -0.95), size 0.2 x 1
- 16: at (0.175, -0.95), size 0.2 x 1
- 17: at (-0.225, -0.95), size 0.2 x 1
- 18: at (-0.625, -1.141), size 0.2 x 0.619
