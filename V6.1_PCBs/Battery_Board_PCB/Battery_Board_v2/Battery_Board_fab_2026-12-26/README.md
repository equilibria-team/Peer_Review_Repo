# Battery board: fabrication files (2026-12-26)

Order from `Battery_Board_gerbers_drill.zip`. The matching KiCad project is in `kicad/`. The uploaded files were not changed.

## Order settings
2 layers, 1.6 mm, 1 oz copper, 40.7 x 23.1 mm. Minimum track 0.2 mm, vias 0.6/0.3 mm.

## Changes from the uploaded files
| Item | Uploaded | Now |
|---|---|---|
| D1 on the PCB | Both pads on BAT_LEVEL (no protection) | Beside J2: pad 1 (cathode) on VBAT_SW, pad 2 (anode) on GND, with 3 ground vias |
| D1 part | PTVS5V0Z1USK (5 V) | PTVS7V5Z1USK (7.5 V), same as the main board |
| J2 labels | GND and PWR swapped | Each label lines up with its pin |
| J1 + and - | In the opposite order to the pins | + at pin 1, - at pin 2 |
| F1 | No rating | Littelfuse 0467.500NR, 500 mA |
| F1, J1, J2 | "Do not populate" on the PCB | Fitted |
| V_BATTERY traces | 0.25 mm | 0.75 mm, like the rest of the power path |
| J1 and J2 ground | 0.2 mm trace, one via each | 0.5 mm trace, two vias each |
| Schematic | Footprint names missing their library, old notes | Corrected |

## Current check (main board peak: 69 mA, from Engineering_Calculations)
| Part | Rating | Notes |
|---|---|---|
| J1, J2 (JST GH) | 1 A with AWG 26 wire | |
| F1 | 500 mA, 32 V, interrupts 50 A | 0.187 ohm, melting I2t 0.0087 A2s |
| Q1 AO3407A | 4.3 A, +/-20 V gate | 78 mohm max at 4.5 V. AO3401A also fits: 4.0 A, +/-12 V gate |
| SW2 SLW-1678105-6A-N-D | 1 A at 12 VDC (datasheet) | Non-shorting, break-before-make. The product web page says 500 mA at 50 V |
| 0.75 mm trace, 1 oz | about 2 A for 10 C rise (IPC-2221 estimate) | |

- Inrush (estimate): 11 uF on the main board's input at 7.2 V through about 0.4 ohm gives about 0.0007 A2s, 8 % of the fuse's melting I2t.
- Shorted output (estimate): roughly 7 A from alkaline cells, up to about 20 A from NiMH. Both are under F1's 50 A limit and far above its 500 mA rating.

## TVS check
- Standoff 7.5 V is above the highest pack voltage (4 x 1.8 V lithium = 7.2 V). Breakdown is 8.33 V minimum.
- Clamps at 13.5 V max (17 A, 10/1000 us) or 22 V max (100 A, 8/20 us). The TPS70933 input is rated to 30 V.
- Fallback with the same footprint: PTVS10VZ1USK (10 V standoff, 18.2 V clamp at 12.5 A).

## Results on the final files (KiCad 10.0.9)
- DRC: 0 unconnected, 0 shorts, 0 clearance errors, 0 schematic mismatches. One warning: the SW2 footprint library isn't installed on the checking machine.
- ERC: 0 errors. Warnings: SW2 library path, SW2's unused second half, a 1.27 mm wire stub at the GND flag.

## Not verified by software
- SW2's hole layout. The 4.5 mm pin pitch matches the product page; the 6.5 mm row spacing and 1.5 mm holes could not be checked against the drawing.
- The board has no mounting holes.
