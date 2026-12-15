# ADS131M04 Breakout Board

Small breakout for the ADS131M04 (24-bit, 4-channel simultaneous-sampling ADC) so it can be used on a breadboard for bench testing. Silkscreen: "ADS131M04 BREAKOUT rev B".

KiCad 10 project, 2-layer, about 19 × 28 mm. The two 10-pin headers are 0.6 in apart.

## Files

| File | Purpose |
|---|---|
| `Protoboard.kicad_pro` | KiCad project, open this one |
| `Protoboard.kicad_sch` | Schematic |
| `Protoboard.kicad_pcb` | PCB layout |
| `Protoboard.kicad_prl` | Local KiCad view settings |
| `Protoboard-F_Cu.gbr`, `-F_Paste.gbr`, `-Edge_Cuts.gbr` | Gerber plots |
| `Protoboard-job.gbrjob` | Gerber job file |
| `report.txt` | Plot log from KiCad |

Schematic PDF: [`../Schematic_pdfs/Protoboard.pdf`](../Schematic_pdfs/Protoboard.pdf). Full documentation: [`../../Documentation/Protoboard_Documentation_Full.pdf`](../../Documentation/Protoboard_Documentation_Full.pdf).

## Circuit

- U1 ADS131M04xPW (TSSOP-20)
- C1 1 µF on AVDD, C2 1 µF on DVDD, C3 220 nF on CAP
- AGND and DGND are joined as a single GND

## Header pinout

Each header's pin 1 is the square pad. Full signal names are on the bottom silkscreen.

| Pin | J2 (analog) | J1 (digital) |
|---|---|---|
| 1 | AVDD | DVDD |
| 2 | GND | GND |
| 3 | AIN0P | CAP |
| 4 | AIN0N | CLKIN |
| 5 | AIN1N | DIN |
| 6 | AIN1P | DOUT |
| 7 | AIN2P | SCLK |
| 8 | AIN2N | DRDY |
| 9 | AIN3N | CS |
| 10 | AIN3P | SYNC_RESET |

The P/N order alternates between channels (0: P,N; 1: N,P; 2: P,N; 3: N,P). Check this when wiring.

`CAP` is the ADC's internal regulator output. Its 220 nF capacitor is already on the board, so leave the pin unconnected.

## Notes

- The Gerber folder contains only `F.Cu`, `F.Paste` and `Edge.Cuts`. There is no `B.Cu`, solder mask, silkscreen or drill file, so re-plot a complete set before sending the board for fabrication.
- `report.txt` records absolute paths from the original author's computer and can be ignored.
