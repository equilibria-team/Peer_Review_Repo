# Battery Board

4×AA battery input board for the weighing system. It protects against reversed batteries, switches power to the main board, and provides a scaled battery-level signal for the MCU.

KiCad 10 project, 2-layer, about 41 × 23 mm.

## Files

| File | Purpose |
|---|---|
| `Battery_Board.kicad_pro` | KiCad project, open this one |
| `Battery_Board.kicad_sch` | Schematic (single sheet) |
| `Battery_Board.kicad_pcb` | PCB layout |
| `Battery_Board.kicad_prl` | Local KiCad view settings |
| `battery_image.kicad_mod` | Logo footprint used on the silkscreen |
| `fp-lib-table` | Project footprint library table |

Schematic PDF: [`../Schematic_pdfs/Battery_Board.pdf`](../Schematic_pdfs/Battery_Board.pdf). Full documentation: [`../../Documentation/Battery_Board_Documentation_Full.pdf`](../../Documentation/Battery_Board_Documentation_Full.pdf).

## What the file should open

<img width="975" height="583" alt="image" src="https://github.com/user-attachments/assets/1398695d-e5f4-4cc2-968d-7f2012b5b94f" />

## Circuit summary

| Block | Parts | Notes |
|---|---|---|
| Battery input | J1, F1 | 2-pin JST PH connector for the 4×AA pack, fuse in series |
| Reverse-battery protection | Q1 (AO3401A P-FET), R1 100 kΩ | Gate held at GND. FET conducts with correct polarity (about 45 mΩ) and blocks a reversed pack |
| Battery-level monitor | R3 2 MΩ, R2 1 MΩ, C1 100 nF | `BAT_LEVEL` = V_BAT / 3. About 2 µA drain; the divider sits before the switch, so it stays valid when the switch is off |
| Power switch | SW2 (DPDT slide, one pole used) | Connects V_BATTERY to `VBAT_SW`; only one half of the DPDT is used |
| Power LED | D1, R26 4.7 kΩ | About 0.85 mA when on |
| Output to main board | J2 | See below |

### Output connector J2

3-pin JST PH, 2.00 mm pitch.

| Pin | Signal |
|---|---|
| 1 | GND |
| 2 | `BAT_LEVEL` (silkscreen `BLVL`) |
| 3 | `VBAT_SW` (silkscreen `PWR`) |

The main board's power input (J1) has the same three signals in the same pin order, but it is a JST EH connector at 2.50 mm pitch. The cable needs a PH housing on this end and an EH housing on the other.

### Battery range

A fresh 4×AA pack is about 6.4 V and an empty one about 4.0 V, giving `BAT_LEVEL` of roughly 2.13 V to 1.33 V. Firmware reconstructs V_BAT as 3 × the reading. The 100 nF capacitor slows the node, so sample no faster than about once per second.
