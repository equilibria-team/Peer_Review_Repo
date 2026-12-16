# Peer Review Repository

Central place for Team Equilibria's hardware designs and supporting documentation, shared so reviewers can give feedback while it is still in progress.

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

Thank you for your help! :)
