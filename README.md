# tome

seeing if i can make a clamshell ereader + music player from scratch(-ish)

inspired in part by The Open Book (https://github.com/joeycastillo/The-Open-Book)

Firmware: [tavernkeep](https://github.com/rien-et-la-reine/tavernkeep)

## License

Copyright Harsh Patel 2026.

The following notice applies to all hardware design files in this repository, except the KiCad library files listed under "Files from KiCad" below.

This source describes Open Hardware and is licensed under the CERN-OHL-S v2.
You may redistribute and modify this source and make products using it under the terms of the CERN-OHL-S v2 (https://ohwr.org/cern_ohl_s_v2.txt).

This source is distributed WITHOUT ANY EXPRESS OR IMPLIED WARRANTY, INCLUDING OF MERCHANTABILITY, SATISFACTORY QUALITY AND FITNESS FOR A PARTICULAR PURPOSE.
Please see the CERN-OHL-S v2 for applicable conditions.

Source location: https://github.com/rien-et-la-reine/tome

As per CERN-OHL-S v2 section 4, should you produce hardware based on this source, you must where practicable maintain the Source Location visible on the external case or other products you make using this source.

Commits up to and including `8ce5c31` were published under CC BY-SA 4.0 and remain available under that licence.

### Files from KiCad

These files come from the [KiCad libraries](https://gitlab.com/kicad/libraries) and are licensed under [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/legalcode) with [KiCad's library exception](https://gitlab.com/kicad/libraries/kicad-packages3D/-/blob/master/LICENSE.md), not CERN-OHL-S:

- `Tome.3dshapes`: 3D models made with KiCad's library generators. Changes: the headphone jack's height, size and colours are corrected, and models are added for two TI chips (`Texas_DLA0010A`, `Texas_RYK0018A`).
- `Tome.pretty/SD_Hirose_DM1AA_SF_PEJ82.kicad_mod`: based on KiCad's footprint. Changes: the three switch pads are moved, and all pads are rounded.
