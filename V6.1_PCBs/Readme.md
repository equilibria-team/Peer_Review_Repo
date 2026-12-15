# V6.1 PCBs

Current revision of the weighing-system hardware: a main board with the load-cell front end, MCU and peripherals, and a separate battery board. All projects are KiCad 10.

| Folder | Contents |
|---|---|
| [`Main_PCB/`](Main_PCB/) | Main board: load cells, ADC, MCU module, power rails, display, RTC, flash |
| [`Battery_Board_PCB/`](Battery_Board_PCB/) | 4×AA input board: reverse-polarity protection, power switch, battery-level divider |
| [`Schematic_pdfs/`](Schematic_pdfs/) | PDF exports of both schematics |
| [`docs/`](docs/) | Images used by this README |

For printable documentation of each board see [`../Documentation/`](../Documentation/).

## Project overview

A portable, battery-powered, wireless weighing system using four load cells and a Nordic MCU module. It combines precision analog acquisition, digital processing, temperature monitoring and power management. The goal is accurate weight measurement with low-power operation and wireless communication.

### Main components

| Function | Part / description |
|---|---|
| MCU | Nordic MCU on an Ebyte E73-2G4M08S1C module (BLE, onboard antenna) |
| ADC | ADS131M04: 24-bit, 4-channel, simultaneous sampling |
| Load cells | Four, one at each corner, each with its own RC anti-aliasing filter |
| ADC clock | 8 MHz from the MCU PWM output; footprint for an optional 8.192 MHz oscillator (not populated) |
| Power | 3.3 V digital rail, 3.0 V analog rail, 2.048 V load-cell excitation reference |
| Temperature | NTC thermistor (TH1) for drift compensation |
| Display | 2" SPI LCD (ST7789) on an 8-pin header |
| RTC | RV-3028-C7 on I2C |
| Storage | MX25R3235F 32 Mbit SPI NOR flash |
| Battery monitoring | Divider on the battery board (V_BAT / 3) read by the MCU |
| User interface | Reset button, external mode switch, status LED, piezo wake input |

## System architecture

### 1. Analog front end and data acquisition

- Each load cell gives a differential output.
- A differential and common-mode RC filter conditions each channel before the ADC.
- The ADS131M04 digitises all four channels simultaneously and talks to the MCU over SPI.
- The ADC and bridge excitation run from dedicated, switchable analog supplies for low noise.

### 2. MCU and digital interfaces

The MCU manages acquisition, processing, communication and system operation.

- **SPI:** ADC, LCD and flash
- **I2C:** RTC
- **GPIO:** user inputs, status LED, ADC control, regulator enable, wake
- **ADC input:** battery voltage and board temperature
- **BLE:** wireless communication

### 3. Power management and battery

- **3.3 V digital rail:** MCU and digital peripherals
- **3.0 V analog rail:** low-noise supply for the ADC analog section and thermistor, switched by the MCU (`LDOA_EN`)
- **2.048 V excitation:** precision reference supplying the load-cell bridges, switched with the analog rail
- **Battery monitoring:** divider on the battery board feeding `BAT_LEVEL`
- **Low power:** the analog domain is off by default and only enabled while measuring

Separate analog and digital domains reduce noise coupling and improve measurement quality.

## Hardware block diagrams

### Overall system architecture

![System Power and Architecture Block Diagram](docs/images/power_block.jpg)

### Updated electrical architecture

![Updated Electrical Schematic Block Diagram](docs/images/Updated_Elec_schematic.drawio.png)

## Repository structure

```text
V6.1_PCBs/
├── Readme.md
├── Main_PCB/            KiCad project, libs/, KiCad restore backups
├── Battery_Board_PCB/   KiCad project
├── Schematic_pdfs/      Schematic PDF exports
└── docs/images/         Block diagram images
```

## Opening the designs

1. Clone the repository.
2. Open `Main_PCB/Initial_LoadCell_Circuit.kicad_pro` or `Battery_Board_PCB/Battery_Board.kicad_pro` in KiCad 10.
3. Review the schematic, PCB layout, footprints and design rules.

## Contributing

Commit schematic, PCB and project files together so revisions stay consistent. For questions or suggested changes, use GitHub Issues or Pull Requests, or add notes to [`../Review_Notes/`](../Review_Notes/).
