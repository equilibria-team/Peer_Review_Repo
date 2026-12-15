# PCB Design Repository

This repository contains the PCB designs and associated hardware files for the project. It serves as a central location for PCB development, design reviews, collaboration, and version control.

To access the designs, clone this repository and open the corresponding KiCad project (`.kicad_pro`) in KiCad.

## Project Overview

The project involves developing a portable, battery-powered, wireless weighing system using four load cells and a Nordic microcontroller.

The system integrates precision analog signal acquisition, digital processing, temperature monitoring, and power management into a compact PCB architecture. The primary objective is to accurately collect and process weight measurements while supporting low-power operation and wireless communication.

### Main Components

| Component | Description |
|---|---|
| **MCU** | Nordic nRF54L15 – BLE-enabled microcontroller |
| **ADC** | ADS131M04 – 24-bit, 4-channel simultaneous sampling ADC |
| **Load Cells** | Four 530 Ω load cells, positioned at each corner |
| **Analog Front-End** | Four RC anti-aliasing filters for load-cell signal conditioning |
| **Power Management** | 3.3 V digital rail, 3.0 V analog rail, and 2.0 V load-cell excitation rail |
| **Temperature Sensors** | Four NTC thermistors for temperature monitoring and compensation |
| **Display** | LCD interface using SPI |
| **RTC** | Optional external real-time clock using I2C |
| **Battery Monitoring** | Voltage divider circuit for battery-level measurement |
| **User Interface** | Reset/pairing button, external mode switch, and piezoelectric wake input |

## System Architecture

The hardware architecture is divided into three main subsystems:

### 1. Analog Front-End & Data Acquisition

The system uses four load cells, positioned at each corner, to collect weight measurements.

- Each load cell provides a differential analog output.
- Four RC anti-aliasing filters condition the signals before they reach the ADC.
- The ADS131M04 provides 24-bit, four-channel analog-to-digital conversion.
- The ADC communicates with the nRF54L15 through SPI.
- An external oscillator provides the ADC clock.

The analog front-end is powered by a dedicated 3.0 V analog supply to support low-noise signal acquisition.

### 2. Microcontroller & Digital Interfaces

The Nordic nRF54L15 acts as the central processing unit of the system.

It interfaces with the various hardware peripherals and manages data acquisition, processing, communication, and system operation.

Key interfaces include:

- **SPI:** Communication with the ADS131M04 ADC and LCD.
- **I2C:** Communication with the optional external RTC.
- **GPIO:** User inputs, status LED, ADC control, and wake functionality.
- **SAADC:** Battery voltage and temperature monitoring.
- **BLE:** Wireless communication.

### 3. Power Management & Battery

The system is powered by a battery input and incorporates separate digital and analog power domains.

The power architecture includes:

- **3.3 V Digital Rail:** Powers the microcontroller and digital peripherals.
- **3.0 V Analog Rail:** Provides a dedicated low-noise supply for the ADC's analog section.
- **2.0 V Excitation Rail:** Supplies the load cells.
- **Battery Monitoring:** A voltage divider and switching circuit allow the MCU to monitor battery voltage.
- **Low-Power Operation:** GPIO-controlled regulator enable signals allow selected power domains to be shut down during sleep.

The separation of analog and digital power domains is intended to reduce noise coupling and improve measurement performance.

## Hardware Block Diagrams

### Overall System Architecture

![System Power and Architecture Block Diagram](docs/images/system-block-diagram.png)

### Updated Electrical Architecture

![Updated Electrical Schematic Block Diagram](docs/images/electrical-architecture.png)

## Repository Structure

```text
PCB-Repository/
│
├── README.md
│
├── Main_PCB/
│   ├── Main_PCB.kicad_pro
│   ├── Main_PCB.kicad_sch
│   ├── Main_PCB.kicad_pcb
│   └── ...
│
├── docs/
│   └── images/
│       ├── system-block-diagram.png
│       └── electrical-architecture.png
│
└── ...
```

*The repository structure may be adjusted as additional PCB designs and supporting files are added.*

## Accessing the PCB Designs

1. Clone this repository:

   ```bash
   git clone <repository-url>
   ```

2. Navigate to the desired PCB project folder.

3. Open the `.kicad_pro` file using KiCad.

4. Review the schematic, PCB layout, footprints, and associated design files.

## Design Reviews & Contributions

This repository is intended to support collaborative hardware development and design reviews.

Please ensure that schematic, PCB layout, and associated project files are committed together when submitting updates to maintain consistency between revisions.

For questions, suggested changes, or design feedback, please use the repository's GitHub Issues or Pull Requests.
