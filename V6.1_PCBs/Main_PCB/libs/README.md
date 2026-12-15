# libs

Local KiCad libraries for parts that are not in the standard KiCad libraries.

| Item | Type | Description |
|---|---|---|
| [`NORA-B206-00B.kicad_sym`](NORA-B206-00B.kicad_sym) | Symbol | NORA-B206-00B module symbol |
| [`NORA-B206-00B.pretty/`](NORA-B206-00B.pretty/) | Footprint library | NORA-B206-00B footprint |
| [`SLW16781056AND.pretty/`](SLW16781056AND.pretty/) | Symbol, footprint, 3D model | SLW-1678105-6A-N-D slide switch, used for SW2 on the battery board |

To use these in KiCad, add them under *Preferences → Manage Symbol Libraries* and *Manage Footprint Libraries*, using paths relative to the project (for example `${KIPRJMOD}/libs/...`) so they work on any machine.
