# Main PCB

Main board for the weighing system. It holds the load-cell connectors and input filters, the ADS131M04 ADC, the MCU module, the power rails and the peripherals (LCD, RTC, flash, thermistor).

KiCad 10 project, 4-layer, about 82 × 61 mm.

## What the file should open

<img width="971" height="734" alt="image" src="https://github.com/user-attachments/assets/b493cb95-f12d-4b40-aedc-0f9eb3ab3fed" />

## Files

| File / folder | Purpose |
|---|---|
| `Initial_LoadCell_Circuit.kicad_pro` | KiCad project, **open this one** |
| `Initial_LoadCell_Circuit.kicad_sch` | Top-level schematic (hierarchical sheets only, no parts) |
| `Power.kicad_sch` | Power sheet |
| `Load Cells.kicad_sch` | Load Cells & Input Filters sheet (includes the ADC) |
| `Display, RTC, thermistor.kicad_sch` | Peripherals sheet |
| `untitled.kicad_sch` | MCU sheet (shown in the top level as "nRF Module") |
| `nRF_Module.kicad_sch` | Not used by the top-level sheet. Earlier MCU sheet based on the NORA-B206-00B |
| `Initial_LoadCell_Circuit.kicad_pcb` | PCB layout |
| `Initial_LoadCell_Circuit.kicad_dru` | Custom design rules (analog and clock track spacing) |
| `Initial_LoadCell_Circuit.kicad_prl` | Local KiCad view settings |
| `Initial_LoadCell_Circuit.csv` | BOM export (see open items) |
| `logo.kicad_mod` | Team logo footprint |
| `fp-lib-table`, `sym-lib-table` | Project library tables |
| [`libs/`](libs/) | Local symbol, footprint and 3D model libraries |
| `_restore_backup_*/` | KiCad auto-restore snapshots, not part of the design |

Schematic PDF: [`../Schematic_pdfs/Initial_LoadCell_Circuit.pdf`](../Schematic_pdfs/Initial_LoadCell_Circuit.pdf). Full documentation: [`../../Documentation/Main_PCB_Documentation_Full.pdf`](../../Documentation/Main_PCB_Documentation_Full.pdf).

## Schematic hierarchy

| Sheet | File | Contents |
|---|---|---|
| Top level | `Initial_LoadCell_Circuit.kicad_sch` | Connects the four sheets below |
| Power | `Power.kicad_sch` | Battery input connector, 3.3 V digital LDO, 3.0 V analog LDO, 2.048 V reference |
| Load Cells & Input Filters | `Load Cells.kicad_sch` | Four load-cell connectors with RC filters, ADS131M04, clock, pull-ups |
| Peripherals | `Display, RTC, thermistor.kicad_sch` | LCD header, RV-3028-C7 RTC, MX25R3235F flash, NTC thermistor, I2C pull-ups |
| nRF Module | `untitled.kicad_sch` | MCU module, SWD header, mode switch, reset, status LED, piezo wake |

## Design summary

**Power** (from the 4×AA battery board)

- TPS70933 LDO: `VBAT_SW` to 3.3 V digital rail (`3V3_D`). A ferrite bead feeds a filtered copy to the ADC DVDD.
- TPS7A2030 LDO: `3V3_D` to 3.0 V analog rail (`3V0_A`). Enabled by the MCU through `LDOA_EN`, with a pull-down so it is off at boot and in sleep.
- REF3020: 2.048 V load-cell excitation, fed from `3V0_A` so the bridges draw nothing when the analog rail is off. The ADC measures against its own internal reference, so excitation drift appears directly as weight error.

**Measurement chain**

- Four load-cell connectors, each with a 470 Ω + 10 nF differential and 1 nF common-mode filter and local excitation decoupling.
- ADS131M04, AVDD from `3V0_A`, SPI to the MCU, DRDY interrupt.
- ADC clock: 8 MHz from the MCU PWM through a 33 Ω series resistor. A SiT1602 8.192 MHz oscillator footprint is provided as a backup and is not populated; remove the series resistor if it is fitted.

**Peripherals**

- 2" SPI LCD (ST7789), no MISO, shares the SPI bus with the flash.
- RV-3028-C7 RTC on I2C (address 0x52) with interrupt to the MCU.
- MX25R3235F 4 MB SPI flash for weight history and calibration.
- NTC thermistor (TH1) on a divider from `3V0_A` for temperature compensation.
- Piezo wake input, external mode switch, status LED, reset button, SWD header.

## Connectors

| Ref | Type | Function / pinout |
|---|---|---|
| J1 | JST EH 3-pin, 2.50 mm | Power from battery board: 1 GND, 2 `BAT_LEVEL`, 3 `VBAT_SW` |
| J2 to J5 | JST EH 4-pin, 2.50 mm | Load cells A to D. Pin 1 `2V0_EXC`; J2 verified: 2 `LC1_P`, 3 GND, 4 `LC1_N` |
| J6 | 1×8 header | LCD: 3V3, GND, MOSI, SCK, CS, DC, RST, BL |
| J7 | 1×5 header | SWD: 3V3 (VTref), SWDIO, SWDCLK, nRESET, GND |
| J11 | 2 solder pads | Piezo wake input (PZ, GND) |
| J12 | 1×3 header | Mode switch: GND, `MODE_SW`, 3V3 |
| TH1 | 2-pin | NTC thermistor |

## PCB

- Layers: F.Cu (signal), In1.Cu (GND plane), In2.Cu (power plane with routed power traces), B.Cu (signal).
- Custom rules in the `.kicad_dru` file enforce extra clearance around analog tracks and on the clock net.
- The silkscreen carries the JLCPCB order-number placeholder, so the board is intended for JLCPCB fabrication.

## Opening in KiCad

The library tables (`fp-lib-table`) contain absolute paths to folders on the original author's computer. Footprints are embedded in the PCB, so the board opens, but KiCad may warn about missing libraries. To fix, either remove the stale entries or point them at [`libs/`](libs/) under *Preferences → Manage Footprint Libraries*.

## Open items for reviewers

These were noticed while documenting the folder and have not been resolved here.

- **MCU naming.** The MCU sheet title and PCB silkscreen say nRF54L15, but the part on the sheet is the Ebyte E73-2G4M08S1C module, and the schematic notes on that sheet describe it as nRF52840-based. Confirm which is intended and make the labels match.
- **BOM is out of date.** `Initial_LoadCell_Circuit.csv` is byte-identical to the one in the V6.0 ESP32 folder and lists parts that are not in this schematic (NORA-B206-00B, TPS63900). Regenerate it from the current schematic before ordering.
- **Load-cell resistance.** Earlier docs quoted 530 Ω cells; the Power sheet notes size the excitation current for about 730 Ω. Confirm the actual cell resistance.
- **Thermistor count.** Earlier docs mentioned four NTCs; the schematic has one (TH1).
- **Silkscreen revision.** The board logo reads "Rev A" while the folder is V6.1.
- **Unused files.** `nRF_Module.kicad_sch` and `libs/NORA-B206-00B*` belong to the earlier NORA-B206 design and are not referenced by the top-level sheet.
- **Backups in the repo.** The two `_restore_backup_*` folders are KiCad snapshots and can be removed, ideally with a `.gitignore` entry.
