# Peripheral board: audio supply, DAC, headphone amp and jack

Generated from the KiCad 10 netlist of the Rev F schematics. The `.kicad_sch` files are the source of truth.

## Design intent

- U301 (`TPS7A2033PDBVR`) makes +3.3VA from SYS and is off by default (H_EN_AUDIO pull-down).
- U302 PCM5102A runs from its internal PLL, so SCK is grounded. It outputs 2.1 Vrms full scale, centred on ground, into TI's standard `470R + 2.2 nF` (`R303`/`C318`, `R304`/`C319`, `154 kHz`) out-of-band reconstruction filter.
- U303 PAM8908 is strapped for its native `-6 dB` (`0.5x`, `R_IN = 26.4k`) gain (`G0` low via `R306 = 10k`, `G1` low via `R308 = 10k`; `R307` and `R309` DNP), scaling full-scale output to `1.05 Vrms` so it does not clip on +3.3VA while lightly loading the DAC and minimizing internal amplifier noise gain.
- J302 is a CTIA jack: tip = left, ring 1 = right, ring 2 = ground, sleeve = mic. Pin TN is a tip switch that touches the tip when nothing is plugged in. The part is HOOYA PJ-31060 (LCSC C2939583); by its drawing, Same Sky SJ2-35954D-SMT-TR fits the same pads.
- DET_HP (GPIO32) reads low when unplugged, even with full-scale audio playing (`R318 = 47k` + `C330 = 1 uF` low-pass), and high when plugged in (`~47 ms` unplug fall, `~470 ms` plug-in rise via `R312 = 470k`; firmware waits ~0.5 s after insertion before sampling `HP_MIC` to classify 3-pole vs 4-pole plugs).
- HP_MIC (GPIO47, ADC7) reads resistive headset buttons through the 2.2k bias R311 from +3.3VA.

## Known open items

- Verify PCM5102A + PAM8908 idle current during the paused remote-listening window on the bench.

## Parts

Each pin is listed as `pin (function): net`.

### J302: PJ-31060

Footprint: `Connector_Audio:Jack_3.5mm_PJ31060-I_Horizontal`

- S (sleeve): `HP_MIC`
- T (tip): `HP_L`
- R1 (ring 1): `HP_R`
- R2 (ring 2): `GND`
- TN (tip switch): `HP_TSW`
- R1N (ring 1 switch): `(no connect)`

### U301: TPS7A2033PDBVR

Footprint: `Package_TO_SOT_SMD:SOT-23-5`

- 1 (IN_1): `SYS`
- 2 (GND_2): `GND`
- 3 (EN_3): `H_EN_AUDIO`
- 4 (NC_4): `(no connect)`
- 5 (OUT_5): `+3.3VA`

### U302: PCM5102A

Footprint: `Package_SO:TSSOP-20_4.4x6.5mm_P0.65mm`

- 1 (CPVDD_1): `+3.3VA`
- 2 (CAPP_2): `Net-(U302-CAPP)`
- 3 (CPGND_3): `GND`
- 4 (CAPM_4): `Net-(U302-CAPM)`
- 5 (VNEG_5): `Net-(U302-VNEG)`
- 6 (OUTL_6): `Net-(U302-OUTL)`
- 7 (OUTR_7): `Net-(U302-OUTR)`
- 8 (AVDD_8): `+3.3VA`
- 9 (AGND_9): `GND`
- 10 (DEMP_10): `GND`
- 11 (FLT_11): `GND`
- 12 (SCK_12): `GND`
- 13 (BCK_13): `H_I2S_BCK`
- 14 (DIN_14): `H_I2S_DIN`
- 15 (LRCK_15): `H_I2S_LRCK`
- 16 (FMT_16): `GND`
- 17 (XSMT_17): `H_DAC_XSMT`
- 18 (LDOO_18): `Net-(U302-LDOO)`
- 19 (DGND_19): `GND`
- 20 (DVDD_20): `+3.3VA`

### U303: PAM8908

Footprint: `Package_DFN_QFN:QFN-16-1EP_3x3mm_P0.5mm_EP1.7x1.7mm`

- 1 (INL-_1): `Net-(U303-INL-)`
- 2 (INL+_2): `Net-(U303-INL+)`
- 3 (INR+_3): `Net-(U303-INR+)`
- 4 (INR-_4): `Net-(U303-INR-)`
- 5 (OUTR_5): `HP_R`
- 6 (G0_6): `/peripheral_side/AMP_G0`
- 7 (G1_7): `/peripheral_side/AMP_G1`
- 8 (HPVSS_8): `Net-(U303-HPVSS)`
- 9 (CAP-_9): `Net-(U303-CAP-)`
- 10 (PGND_10): `GND`
- 11 (CAP+_11): `Net-(U303-CAP+)`
- 12 (HPVDD_12): `Net-(U303-HPVDD)`
- 13 (EN_13): `EN_AMP`
- 14 (PVDD_14): `+3.3VA`
- 15 (SGND_15): `GND`
- 16 (OUTL_16): `HP_L`
- 17 (EPAD_17): `GND`

### Two-pin parts

| Ref | Value | Pin 1 | Pin 2 | Footprint | Fitted |
|---|---|---|---|---|---|
| C304 | 10u | `SYS` | `GND` | C_0805_2012Metric | yes |
| C305 | 1uF 25V | `SYS` | `GND` | C_0603_1608Metric | yes |
| C306 | 10u | `+3.3VA` | `GND` | C_0805_2012Metric | yes |
| C307 | 1uF 25V | `+3.3VA` | `GND` | C_0603_1608Metric | yes |
| C308 | 10u | `+3.3VA` | `GND` | C_0805_2012Metric | yes |
| C309 | 100n | `+3.3VA` | `GND` | C_0402_1005Metric | yes |
| C310 | 10u | `+3.3VA` | `GND` | C_0805_2012Metric | yes |
| C311 | 100n | `+3.3VA` | `GND` | C_0402_1005Metric | yes |
| C312 | 10u | `+3.3VA` | `GND` | C_0805_2012Metric | yes |
| C313 | 100n | `+3.3VA` | `GND` | C_0402_1005Metric | yes |
| C314 | 10u | `Net-(U302-LDOO)` | `GND` | C_0805_2012Metric | yes |
| C315 | 100n | `Net-(U302-LDOO)` | `GND` | C_0402_1005Metric | yes |
| C316 | 2.2u | `Net-(U302-CAPP)` | `Net-(U302-CAPM)` | C_0402_1005Metric | yes |
| C317 | 2.2u | `Net-(U302-VNEG)` | `GND` | C_0402_1005Metric | yes |
| C318 | 2.2nF | `Net-(C318-Pad1)` | `GND` | C_0402_1005Metric | yes |
| C319 | 2.2nF | `Net-(C319-Pad1)` | `GND` | C_0402_1005Metric | yes |
| C320 | 1uF 25V | `Net-(C318-Pad1)` | `Net-(U303-INL+)` | C_0603_1608Metric | yes |
| C321 | 1uF 25V | `Net-(C319-Pad1)` | `Net-(U303-INR+)` | C_0603_1608Metric | yes |
| C322 | 1uF 25V | `Net-(U303-INL-)` | `GND` | C_0603_1608Metric | yes |
| C323 | 1uF 25V | `Net-(U303-INR-)` | `GND` | C_0603_1608Metric | yes |
| C324 | 10u | `+3.3VA` | `GND` | C_0805_2012Metric | yes |
| C325 | 100n | `+3.3VA` | `GND` | C_0402_1005Metric | yes |
| C326 | 1uF 25V | `Net-(U303-CAP+)` | `Net-(U303-CAP-)` | C_0603_1608Metric | yes |
| C327 | 1uF 25V | `Net-(U303-HPVDD)` | `GND` | C_0603_1608Metric | yes |
| C328 | 1uF 25V | `Net-(U303-HPVSS)` | `GND` | C_0603_1608Metric | yes |
| C329 | 100n | `HP_MIC` | `GND` | C_0402_1005Metric | yes |
| C330 | 1uF 25V | `DET_HP` | `GND` | C_0603_1608Metric | yes |
| D301 | PESD5V0S1BL | `HP_L` | `GND` | D_SOD-882 | yes |
| D302 | PESD5V0S1BL | `HP_R` | `GND` | D_SOD-882 | yes |
| D303 | PESD5V0S1BL | `HP_MIC` | `GND` | D_SOD-882 | yes |
| D304 | PESD5V0S1BL | `HP_TSW` | `GND` | D_SOD-882 | yes |
| R301 | 100k 1% | `H_EN_AUDIO` | `GND` | R_0402_1005Metric | yes |
| R302 | 10k | `H_DAC_XSMT` | `GND` | R_0402_1005Metric | yes |
| R303 | 470R | `Net-(U302-OUTL)` | `Net-(C318-Pad1)` | R_0603_1608Metric | yes |
| R304 | 470R | `Net-(U302-OUTR)` | `Net-(C319-Pad1)` | R_0603_1608Metric | yes |
| R305 | 10k | `EN_AMP` | `GND` | R_0402_1005Metric | yes |
| R306 | 10k | `/peripheral_side/AMP_G0` | `GND` | R_0402_1005Metric | yes |
| R307 | 0R (DNP) | `+3.3VA` | `/peripheral_side/AMP_G0` | R_0402_1005Metric | no |
| R308 | 10k | `/peripheral_side/AMP_G1` | `GND` | R_0402_1005Metric | yes |
| R309 | 0R (DNP) | `+3.3VA` | `/peripheral_side/AMP_G1` | R_0402_1005Metric | no |
| R310 | 10k | `HP_L` | `GND` | R_0402_1005Metric | yes |
| R311 | 2.2k | `+3.3VA` | `HP_MIC` | R_0402_1005Metric | yes |
| R312 | 470k | `+3V3` | `DET_HP` | R_0402_1005Metric | yes |
| R318 | 47k | `HP_TSW` | `DET_HP` | R_0402_1005Metric | yes |

## Nets

Every connection in the whole design for each net this section touches. GND is omitted.

- `+3.3VA`: C306.1, C307.1, C308.1, C309.1, C310.1, C311.1, C312.1, C313.1, C324.1, C325.1, R307.1, R309.1, R311.1, U301.5, U302.1, U302.8, U302.20, U303.14
- `+3V3`: C1.1, C2.1, C204.1, C205.1, C208.1, C209.1, C210.1, C213.1, C215.1, C216.1, C233.1, C234.1, C235.1, C236.1, C238.1, C241.1, C246.1, C247.1, C248.1, C253.1, C302.1, C401.2, C407.2, C501.2, C507.2, D203.5, D210.5, D211.5, D305.5, D306.5, J204.13, J204.28, J206.2, J206.9, J301.13, J301.28, J304.2, J304.9, J401.15, J401.16, J501.15, J501.16, J601.2, J601.9, L203.1, L401.1, L501.1, R216.2, R220.1, R231.1, R236.1, R238.1, R239.1, R240.1, R241.1, R255.1, R256.1, R312.1, R315.1, R601.1, R602.1, R603.1, U1.5, U1.15, U1.24, U1.29, U1.41, U1.50, U1.59, U1.60, U1.64, U1.68, U1.69, U1.76, U2.8, U205.6, U206.7, U207.6, U208.1
- `/peripheral_side/AMP_G0`: R306.1, R307.2, U303.6
- `/peripheral_side/AMP_G1`: R308.1, R309.2, U303.7
- `DET_HP`: C330.1, J204.11, J301.30, R312.2, R318.2, U1.40
- `EN_AMP`: J204.9, J301.32, R305.1, U1.39, U303.13
- `HP_L`: D301.1, J302.T, R310.1, U303.16
- `HP_MIC`: C329.1, D303.1, J204.37, J301.4, J302.S, R311.2, U1.58
- `HP_R`: D302.1, J302.R1, U303.5
- `HP_TSW`: D304.1, J302.TN, R318.1
- `H_DAC_XSMT`: J204.8, J301.33, R259.2, R302.1, U302.17
- `H_EN_AUDIO`: J204.10, J301.31, R260.2, R301.1, U301.3
- `H_I2S_BCK`: J204.4, J301.37, R257.2, U302.13
- `H_I2S_DIN`: J204.7, J301.34, R264.2, U302.14
- `H_I2S_LRCK`: J204.6, J301.35, R258.2, U302.15
- `Net-(C318-Pad1)`: C318.1, C320.1, R303.2
- `Net-(C319-Pad1)`: C319.1, C321.1, R304.2
- `Net-(U302-CAPM)`: C316.2, U302.4
- `Net-(U302-CAPP)`: C316.1, U302.2
- `Net-(U302-LDOO)`: C314.1, C315.1, U302.18
- `Net-(U302-OUTL)`: R303.1, U302.6
- `Net-(U302-OUTR)`: R304.1, U302.7
- `Net-(U302-VNEG)`: C317.1, U302.5
- `Net-(U303-CAP+)`: C326.1, U303.11
- `Net-(U303-CAP-)`: C326.2, U303.9
- `Net-(U303-HPVDD)`: C327.1, U303.12
- `Net-(U303-HPVSS)`: C328.1, U303.8
- `Net-(U303-INL+)`: C320.2, U303.2
- `Net-(U303-INL-)`: C322.1, U303.1
- `Net-(U303-INR+)`: C321.2, U303.3
- `Net-(U303-INR-)`: C323.1, U303.4
- `SYS`: C227.1, C228.1, C231.1, C232.1, C301.1, C304.1, C305.1, J204.2, J204.39, J301.2, J301.39, L204.2, R268.1, SW203.2, U204.9, U205.10, U301.1

## Bring-up test points, mounting holes and fiducials (peripheral board)

- **Test points (`TestPoint_Pad_D1.0mm`, `in_bom no`):** `TP301` (`SYS`), `TP302` (`+3V3`), `TP303` (`+3.3VA`), `TP304` (`5V_MIP`), `TP305` (`HP_MIC`), `TP306` (`DET_HP`), `TP307` (`H_MIP_EXTCOMIN`), `TP308`–`TP310` (`GND`), plus `TP501` (`PREVGH`) and `TP502` (`PREVGL`) on `screen_left`.
- **Mounting holes (`MountingHole_2.2mm_M2`, `in_bom no`):** `H301`–`H304` (corners, `4.0 mm` copper keepout via `Tome.kicad_dru`).
- **Fiducials (`Fiducial_0.5mm_Mask1mm`, `in_bom no`):** `FID301`–`FID303`.
