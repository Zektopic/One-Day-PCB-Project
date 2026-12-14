# One-Day-PCB-Project

A collection of KiCad 8.0 printed circuit board (PCB) design projects created as part of a daily PCB design challenge.

[![Repository](https://img.shields.io/badge/GitHub-Zektopic%2FOne--Day--PCB--Project-181717?logo=github)](https://github.com/Zektopic/One-Day-PCB-Project)
[![KiCad](https://img.shields.io/badge/KiCad-8.0-314CB0?logo=kicad&logoColor=white)](https://www.kicad.org/)

## Table of Contents

- [Overview](#overview)
- [Projects Inventory](#projects-inventory)
  - [1. Buck Converter (`buck-converter/`)](#1-buck-converter-buck-converter)
  - [2. Boost Converter (`boost-converter/`)](#2-boost-converter-boost-converter)
- [Repository Structure](#repository-structure)
- [Prerequisites & Opening Projects](#prerequisites--opening-projects)
- [Hardware Safety & Pre-Fabrication Checklist](#hardware-safety--pre-fabrication-checklist)
- [Security](#security)
- [Contributing](#contributing)
- [License](#license)

## Overview

This repository stores KiCad 8.0 schematics, PCB layouts, custom component libraries, and reference diagrams for compact power-electronics PCB projects.

| Project | Directory | KiCad Version | Schematic | PCB Layout | Status |
| :--- | :--- | :--- | :--- | :--- | :--- |
| Buck Converter | [`buck-converter/`](buck-converter/) | 8.0 | Complete (11 parts) | Routed 2-layer (`25.75 × 18.00 mm`) | Layout complete |
| Boost Converter | [`boost-converter/`](boost-converter/) | 8.0 | In progress (9 parts) | Empty stub | Work in progress |

## Projects Inventory

### 1. Buck Converter (`buck-converter/`)

A compact 2-layer switching buck converter PCB designed in KiCad 8.0 with screw terminals, a 2-pin header socket, and a trimmer potentiometer for output adjustment.

- **Board Specifications (`buck-converter.kicad_pcb`)**:
  - **Layers**: 2-layer copper (`F.Cu`, `B.Cu`)
  - **Dimensions (`Edge.Cuts`)**: `25.75 mm × 18.00 mm`
  - **Routing**: 75 trace segments, 16 vias, 2 copper zones
  - **Footprints**: 12 total (11 circuit components + 1 silkscreen badge)
  - **Nets**: `VIN`, `VOUT`, `GND`, `Net-(U1-SW)`, `Net-(U1-FB)`, `Net-(J1-Pin_1)`, `Net-(J1-Pin_2)`
- **Custom Footprint Library**: [`buck-converter/buck-converter-lib/`](buck-converter/buck-converter-lib/) (registered in [`buck-converter/fp-lib-table`](buck-converter/fp-lib-table)) providing `CDRH74NP120MCB` for the Sumida `CDRH74NP-120MC-B` 12 µH shielded inductor (1.71 A, 58 mΩ max, Mouser `851-CDRH74NP-120MC`).
- **Reference Image**: [`buck-converter/buck-converter.png`](buck-converter/buck-converter.png)

#### Bill of Materials (`buck-converter.kicad_sch`)

| Ref | Value | Symbol / Library | Footprint |
| :--- | :--- | :--- | :--- |
| `U1` | `MT3410B` | `Regulator_Switching:MT3608` | `Package_TO_SOT_SMD:SOT-23-6` |
| `L1` | `L` (12 µH, `CDRH74NP-120MC-B`) | `Device:L` | `buck-converter-lib:CDRH74NP120MCB` |
| `C1`, `C3` | `22uF` | `Device:C` | `Capacitor_SMD:C_0805_2012Metric` |
| `C2` | `22pF` | `Device:C` | `Capacitor_SMD:C_0805_2012Metric` |
| `R1` | `10K` | `Device:R` | `Resistor_SMD:R_0805_2012Metric_Pad1.20x1.40mm_HandSolder` |
| `R2` | `200K` | `Device:R` | `Resistor_SMD:R_0805_2012Metric_Pad1.20x1.40mm_HandSolder` |
| `R3` | `120K` | `Device:R` | `Resistor_SMD:R_0805_2012Metric_Pad1.20x1.40mm_HandSolder` |
| `RV1` | `R_Potentiometer` | `Device:R_Potentiometer` | `Potentiometer_THT:Potentiometer_Bourns_3386C_Horizontal` |
| `J1` | `Conn_01x02_Socket` | `Connector:Conn_01x02_Socket` | `Connector_PinSocket_2.54mm:PinSocket_1x02_P2.54mm_Vertical` |
| `J2` | `Screw_Terminal_01x04` | `Connector:Screw_Terminal_01x04` | `TerminalBlock_4Ucon:TerminalBlock_4Ucon_1x04_P3.50mm_Horizontal` |

> [!NOTE]
> `U1` is labeled `MT3410B` in the schematic but uses the `Regulator_Switching:MT3608` library symbol (`SOT-23-6`). Verify the pinout of your target regulator IC against its datasheet before fabrication.

### 2. Boost Converter (`boost-converter/`)

A work-in-progress 555-timer-driven switching boost converter schematic in KiCad 8.0.

- **Status**: Schematic partially populated; PCB layout (`boost-converter.kicad_pcb`) has not been started yet (0 footprints, 0 traces) and passive component values/footprints are not yet assigned.
- **Custom Symbol Library**: [`boost-converter/boost-converter libs/`](boost-converter/boost-converter%20libs/) (registered in [`boost-converter/sym-lib-table`](boost-converter/sym-lib-table)) containing `CDRH74NP-120MC-B`.
- **Reference Diagram**: [`boost-converter/555-Timer-Boost-Converter-Circuit-Diagram.png`](boost-converter/555-Timer-Boost-Converter-Circuit-Diagram.png)

#### Placed Schematic Components (`boost-converter.kicad_sch`)

| Ref | Value | Symbol / Library | Footprint |
| :--- | :--- | :--- | :--- |
| `U1` | `NE555P` | `Timer:NE555P` | `Package_DIP:DIP-8_W7.62mm` |
| `Q2` | `IRF540N` | `Transistor_FET:IRF540N` | `Package_TO_SOT_THT:TO-220-3_Vertical` |
| `D1`, `D2`, `D3` | `D` | `Device:D` | *(unassigned)* |
| `C1`, `C2` | `C` | `Device:C` | *(unassigned)* |
| `R1` | `R` | `Device:R` | *(unassigned)* |
| `RV1` | `R_Potentiometer` | `Device:R_Potentiometer` | *(unassigned)* |

## Repository Structure

```text
One-Day-PCB-Project/
├── .gitattributes
├── .gitignore
├── README.md
├── SECURITY.md
├── buck-converter/
│   ├── buck-converter.kicad_pro      # KiCad 8.0 project file
│   ├── buck-converter.kicad_sch      # Schematic
│   ├── buck-converter.kicad_pcb      # Routed 2-layer PCB (25.75 × 18.00 mm)
│   ├── buck-converter.png            # Reference / preview image
│   ├── fp-lib-table                  # Project-local footprint library table
│   └── buck-converter-lib/           # Local Sumida CDRH74NP-120MC-B library
└── boost-converter/
    ├── boost-converter.kicad_pro     # KiCad 8.0 project file
    ├── boost-converter.kicad_sch     # Work-in-progress schematic
    ├── boost-converter.kicad_pcb     # Empty PCB stub
    ├── 555-Timer-Boost-Converter-Circuit-Diagram.png
    ├── sym-lib-table                 # Project-local symbol library table
    └── boost-converter libs/         # Local Sumida CDRH74NP-120MC-B library
```

## Prerequisites & Opening Projects

1. Install **KiCad 8.0** (or newer) from [kicad.org](https://www.kicad.org/).
2. Clone the repository:
   ```bash
   git clone https://github.com/Zektopic/One-Day-PCB-Project.git
   cd One-Day-PCB-Project
   ```
3. Open a project in KiCad by double-clicking or opening its `.kicad_pro` file:
   - `buck-converter/buck-converter.kicad_pro`
   - `boost-converter/boost-converter.kicad_pro`
4. Both projects resolve their custom libraries relative to `${KIPRJMOD}` via their project-local `fp-lib-table` / `sym-lib-table` files.

## Hardware Safety & Pre-Fabrication Checklist

Before ordering PCBs or powering up an assembled board:

- Run **Electrical Rules Check (ERC)** in the Schematic Editor and **Design Rules Check (DRC)** in the PCB Editor using your PCB manufacturer's design rules (minimum track width, clearance, and via drill sizes).
- Confirm IC pinouts, polarity of diodes/capacitors, and voltage/current ratings against official manufacturer datasheets (especially for `U1` in `buck-converter/`).
- Power up newly assembled switching converters for the first time with a **current-limited bench power supply** and verify `VOUT` under no-load and light-load conditions before connecting downstream hardware.
- Unregulated or open-loop boost converters (such as a 555-timer boost stage) can generate high output voltages under light or no load—ensure appropriate voltage ratings on output capacitors and switching FETs.

## Security

See [`SECURITY.md`](SECURITY.md) for responsible disclosure instructions and repository safety notes. Do not commit KiCad local workspace files (`*.kicad_prl`) or secrets.

## Contributing

Issues and pull requests are welcome. When contributing KiCad changes:

- Keep project-local library tables (`sym-lib-table`, `fp-lib-table`) using `${KIPRJMOD}` relative paths.
- Avoid committing KiCad backups (`*-backups/`), caches (`fp-info-cache`), lock files (`*.lck`), or local preferences (`*.kicad_prl`).
- Note ERC/DRC results in your pull request description.

## License

No license has been specified yet. Until the repository owner adds a `LICENSE` file, all rights are reserved — please open an issue before reusing these designs.
