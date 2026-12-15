# Peer Review Repository

Central place for Team Equilibria's hardware designs and supporting documentation, shared so teammates and reviewers can look at current work and give feedback while it is still in progress.

The project is a portable, battery-powered, wireless weighing system: four load cells read by a 24-bit ADC (ADS131M04) and a Nordic-based MCU module, powered from 4×AA cells.

## Repository layout

| Folder | Contents |
|---|---|
| [`V6.1_PCBs/`](V6.1_PCBs/) | **Current design.** Main (load-cell) board and battery board, KiCad 10 projects, schematic PDFs and block diagrams |
| [`V6.0_ProtoboardPCBs/`](V6.0_ProtoboardPCBs/) | Earlier prototyping boards: ESP32 + HX711 board and the ADS131M04 breadboard breakout |
| [`Documentation/`](Documentation/) | Full schematic and PCB documentation PDFs for each board, plus system block diagrams |
| [`Review_Notes/`](Review_Notes/) | Peer review feedback |

```text
Peer_Review_Repo/
├── Documentation/
│   ├── Block_Diagrams/
│   └── *_Documentation_Full.pdf
├── Review_Notes/
├── V6.0_ProtoboardPCBs/
│   ├── ADC_BreakoutBoard/
│   ├── ESP32_PCB/
│   └── Schematic_pdfs/
└── V6.1_PCBs/
    ├── Battery_Board_PCB/
    ├── Main_PCB/
    ├── Schematic_pdfs/
    └── docs/
```

Software and firmware are not in this repository yet.

## Where to start

1. Read the [block diagrams](Documentation/Block_Diagrams/) for the system overview.
2. Skim the PDFs in [`Documentation/`](Documentation/) for schematics and layout without opening KiCad.
3. Open the KiCad projects in [`V6.1_PCBs/`](V6.1_PCBs/) for the full design.

## Opening the designs

```bash
git clone https://github.com/equilibria-team/Peer_Review_Repo.git
```

Open the `.kicad_pro` file inside the board folder with **KiCad 10**. Each board folder has its own README listing its files and anything to watch for.

## What to review

- Schematic architecture and component selection
- Power management and regulator configuration
- MCU and peripheral interfacing
- PCB layout, routing and signal integrity
- Manufacturability and reliability

## Feedback

Write up feedback in [`Review_Notes/`](Review_Notes/), or open a GitHub Issue or Pull Request. Thank you for your help!
