# ESP32 + HX711 Protoboard

First-generation main board used for prototyping the weighing system. It pairs an ESP32-S3 module with HX711 load-cell amplifier circuits. The later V6.1 board replaces the HX711 with an ADS131M04 and the ESP32 with a Nordic module.

KiCad 10 project, 4-layer, about 88 × 66 mm.

## Files

| File | Purpose |
|---|---|
| `Initial_LoadCell_Circuit.kicad_pro` | KiCad project, **open this one** |
| `Initial_LoadCell_Circuit.kicad_sch` | Top-level schematic (hierarchical sheets only, no parts) |
| `Power.kicad_sch` | Power sheet |
| `Load Cells.kicad_sch` | Load Cells & Input Filters sheet |
| `adc.sch.kicad_sch` | `adc` sheet: HX711 circuits |
| `Display, RTC, thermistor.kicad_sch` | Peripherals sheet |
| `untitled.kicad_sch` | MCU sheet (shown in the top level as "nRF Module"; contains the ESP32-S3-WROOM-1) |
| `nRF_Module.kicad_sch` | Not used by the top-level sheet. NORA-B206-00B MCU sheet from an earlier iteration |
| `Initial_LoadCell_Circuit.kicad_pcb` | PCB layout |
| `Initial_LoadCell_Circuit.kicad_dru` | Custom design rules |
| `Initial_LoadCell_Circuit.kicad_prl` | Local KiCad view settings |
| `Initial_LoadCell_Circuit.csv` | BOM export (see notes) |
| `logo.kicad_mod` | Team logo footprint |
| `fp-lib-table`, `sym-lib-table` | Project library tables |

## Schematic hierarchy

| Sheet | Contents |
|---|---|
| Power | 4×AA battery input (fuse, AO3401A reverse protection, DPDT switch, status LED), MIC5219-3.3 regulator, battery-level divider |
| Load Cells & Input Filters | Load-cell connectors with RC filtering |
| adc | HX711 circuits with MMBT3906 transistors |
| Peripherals | LCD header, RV-3028-C7 RTC, MX25R3235F flash |
| nRF Module | ESP32-S3-WROOM-1, programming header, switch, reset, LED, piezo wake clamp |

## Notes

- The sheet named "nRF Module" holds the ESP32-S3. The name is left over from an earlier design.
- `Initial_LoadCell_Circuit.csv` is out of date. It is identical to the V6.1 BOM and lists parts such as NORA-B206-00B that are not in this schematic. Regenerate it before using it.
- The `~*.lck` files in this folder are KiCad lock files created while the project was open. They are not part of the design and can be deleted.
- Library tables use absolute paths from the original author's computer, so KiCad may warn about missing libraries.
