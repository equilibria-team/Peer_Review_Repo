# System Block Diagrams

System-level diagrams of the hardware architecture, signal flow and power distribution. They support PCB development and design reviews.

| File | Diagram |
|---|---|
| [`power_block.jpg`](power_block.jpg) | System architecture and power management |
| [`Updated_Elec_schematic.drawio.png`](Updated_Elec_schematic.drawio.png) | Updated electrical architecture (draw.io export) |

## System architecture and power management

High-level overview of the system:

- Four load cells and analog front-end filtering
- ADS131M04 ADC and Nordic MCU interfacing
- Digital and analog power domains
- Battery management and voltage monitoring
- User inputs, display and peripheral interfaces

## Updated electrical architecture

More detailed view of connections and component interfaces:

- ADS131M04 differential inputs and SPI communication
- Nordic MCU interfaces
- Load-cell connections and temperature sensing
- Power regulation and distribution
- External peripherals, including the LCD and RTC

## Note

Identical copies of both images are in [`../../V6.1_PCBs/docs/images/`](../../V6.1_PCBs/docs/images/), where the V6.1 README embeds them. If you edit a diagram, update both copies.
