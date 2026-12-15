# Hardware Development – Peer Review Repository

## Purpose

Welcome to the hardware peer review repository!

This repository serves as a central location for sharing the current PCB designs, system architecture diagrams, and prototyping hardware for review and feedback.

The primary goal is to facilitate collaborative hardware development by making the latest design files accessible to team members and reviewers. Feedback on schematic design, component selection, power architecture, signal integrity, PCB layout, and overall system integration is encouraged.

Please review the available designs and share any questions, suggestions, or potential improvements.

---

## Repository Overview

The repository is organized into three main sections:

### 1. Main PCBs

Contains the primary PCB designs for the system, including the main hardware architectures currently under development.

**What to review:**
- Overall schematic architecture and component selection
- Power management and regulator configurations
- Analog and digital power domain separation
- MCU and peripheral interfacing
- PCB layout, routing, and design considerations
- Potential improvements for manufacturability and reliability

### 2. Block Diagrams

Contains the system-level block diagrams illustrating the overall hardware architecture and subsystem interactions.

These diagrams provide a high-level overview of the system, including:
- Load-cell signal acquisition and analog front-end
- ADC and MCU interfacing
- Power management and battery architecture
- Digital peripherals and communication interfaces
- Sensor integration and user inputs

**What to review:**
- Overall system architecture
- Subsystem integration and connectivity
- Power distribution and sequencing
- Signal flow and communication interfaces
- Any missing components or potential design improvements

### 3. Protoboards

Contains the PCB designs developed for initial hardware prototyping and testing, including:

- **ESP32 Main Board:** ESP32-based circuit integrating HX711 load-cell amplifier modules for weight measurement and data acquisition.
- **ADS131M04 Breakout Board:** Custom breakout PCB for the ADS131M04 24-bit, 4-channel ADC, supporting precision analog signal acquisition and microcontroller interfacing.

These boards support early-stage hardware validation and testing before integration into the main PCB designs.

---

## Accessing the Designs

All PCB designs are maintained in their respective folders within this repository.

To access and review the files:

1. Clone the repository:

   ```bash
   git clone <repository-url>
   ```

2. Navigate to the folder corresponding to the design you would like to review.

3. Open the relevant KiCad project (`.kicad_pro`) in KiCad.

4. Review the schematic (`.kicad_sch`), PCB layout (`.kicad_pcb`), and any supporting documentation.

5. Refer to the Block Diagrams folder for additional system-level context.

---

## Feedback & Design Review

Feedback is welcome across all aspects of the hardware design. Thank you so much for your help!
