# Mooshakraj 🐭 — Micromouse Robot

A custom **Teensy 4.0-based Micromouse electronics and mechanical design** for an autonomous maze-navigation robot. This repository brings together the KiCad PCB design, schematic, mechanical CAD parts, project images, and the bill of materials.

> **Project focus:** designing the robot hardware from circuit and PCB layout through mechanical parts, firmware integration, and physical testing.

![Mooshakraj PCB — 3D perspective render](docs/d6ba2132-319e-48e2-9b1f-a0b30e756343.jpg)

## Project highlights

- Custom PCB built around a **Teensy 4.0** controller.
- **SN754410NE** dual H-bridge motor-driver section for two DC motors.
- Four infrared emitter / phototransistor sensing channels.
- MOSFET-switched IR emitter circuitry.
- Two encoder connection headers.
- Battery input and **LM1085-5.0** regulator section.
- User interface with indicator LEDs, buzzer, push button, and slide switch.
- Custom mechanical parts, including wheel and skate designs.

## Hardware architecture

| Subsystem | Components in the current design |
|---|---|
| Main controller | Teensy 4.0 (U1) |
| Motor driver | SN754410NE (U2) |
| Drive connections | Two DC motor connections (M1, M2) |
| IR emitters | Four SFH4545 devices (D0–D3 in the supplied BOM) |
| IR receivers | Four NPN phototransistors (Q0–Q3) |
| Emitter switching | Four N-channel MOSFETs (T0–T3) |
| Encoder interface | Two 6-pin headers (U4, U5; BOM value Encoder_3081) |
| Power | Battery connector (BT1), LM1085-5.0 regulator (U3), capacitors |
| User interface | LEDs, buzzer, push button, slide switch |
| External interface | 2-pin I²C connector |

The optical sensing hardware is intended for detecting nearby maze walls. Sensor calibration, motor-control logic, encoder processing, and maze-solving behaviour depend on the firmware and are not claimed as validated here.

## PCB and schematic gallery

### 3D PCB views

**Angled 3D perspective**

![Mooshakraj PCB — angled 3D render](docs/d6ba2132-319e-48e2-9b1f-a0b30e756343.jpg)

**3D render from another angle**

![Mooshakraj PCB — alternate 3D render](docs/a432fef4-cf50-4a9a-b203-ebea4a8091a6.jpg)

**Top-side component view**

![Mooshakraj PCB — top-side component view](docs/58b14c70-de57-4887-bbb8-1b3a1dca7495.jpg)

### PCB layout

![Mooshakraj PCB — KiCad layout](docs/b9b715b1-1038-4de5-b4bb-14e5b1fe21d6.jpg)

### Circuit schematic

![Mooshakraj Micromouse — circuit schematic](docs/721b38b9-4ef5-4861-b7e4-82f826537e26.jpg)

## Mechanical CAD previews

The repository also contains mechanical part files and mesh exports for the wheel and skate designs.

### Rubber-band wheel

![Rubber-band wheel CAD render](docs/27%20Rubber%20Band%20Wheel.png)

### Mouse skates

![Mouse skates CAD render](docs/Mouse%20Skates.png)

### Flat skates

![Flat skates CAD render](docs/flat%20skates%20(1).png)

## Repository structure

```text
Mooshakraj_Micromouse/
├── hardware/
│   ├── kicad/                 # KiCad project, schematic, PCB and plot archive
│   ├── bom/                   # BOM workbook (Excel)
│   └── fabrication/           # Fabrication exports (Gerber / drill files)
├── firmware/                  # Teensy 4.0 firmware (to be added)
├── mechanical/                # SolidWorks parts, STL exports and analysis files
├── docs/                      # PCB, schematic and mechanical design images
│   └── testing/               # Test reports and validation evidence (to be added)
├── .gitignore
├── LICENSE
└── README.md
```

## Design files

### KiCad electronics

The main KiCad project files are in `hardware/kicad/`:

- `mouse_v2.kicad_pro` — KiCad project settings.
- `mouse_v2.kicad_sch` — editable circuit schematic.
- `mouse_v2.kicad_pcb` — editable PCB layout.
- `fp-lib-table` and `sym-lib-table` — project library table definitions.
- `plots.rar` — uploaded plot archive; inspect its contents before using it for fabrication.

Open `mouse_v2.kicad_pro` in KiCad to work with the project. Keep the schematic, PCB, project file, and any project-specific libraries together.

**Library portability note:** the current library tables refer to project-relative `resources/Footprints/` and `resources/Symbols/` paths, but those resource folders are not present in the uploaded repository snapshot. The symbol table also contains absolute paths from other computers. KiCad may therefore report missing symbol or footprint libraries on a different machine. Add the required custom libraries under the project and update the library tables to use project-relative paths before expecting a portable, warning-free open.

### Mechanical CAD

The `mechanical/` folder currently contains these editable SolidWorks parts and mesh exports:

| Part / design | Files present |
|---|---|
| Rubber-band wheel | `27 Rubber Band Wheel.SLDPRT`, `27 Rubber Band Wheel.STL` |
| Motor offset | `Motor Offset.SLDPRT` |
| Mouse skates | `Mouse Skates.SLDPRT`, `Mouse Skates.STL` |
| Flat skates | `flat skates.SLDPRT`, `flat skates.STL` |

Additional analysis/output files are also present in the mechanical folder.

### Bill of materials

The BOM is maintained separately from this README as an Excel workbook:

**[Open the Mooshakraj BOM workbook](hardware/bom/Mooshakraj_BOM.xlsx)**

The workbook preserves the reference designators, quantities, values, DNP / exclusion fields, footprints, and datasheet notes from the supplied BOM.

## Development status

- [x] KiCad project, schematic, and PCB source uploaded.
- [x] Mechanical CAD part files and STL exports uploaded.
- [x] PCB, schematic, and mechanical preview images uploaded.
- [x] BOM separated into an Excel workbook.
- [ ] Add missing custom KiCad symbol and footprint library resources.
- [ ] Add PCB fabrication outputs and fabrication notes.
- [ ] Add Teensy 4.0 firmware source and build/upload instructions.
- [ ] Add assembly photographs and wiring documentation.
- [ ] Record bench tests, sensor calibration, encoder checks, and motor tests.
- [ ] Document maze-navigation trials and measured results.

## Build and verification notes

Before powering or fabricating the board, verify battery voltage and polarity, regulator requirements, component orientation, motor-driver pinout, footprints, clearances, and the schematic-to-PCB connections. Run KiCad electrical-rule and design-rule checks and resolve any issues before ordering a PCB.

The repository documents the current design files; it does **not** yet claim a completed hardware bring-up or a successful maze run. Add actual measured results, test setup, firmware revision, and known issues to `docs/testing/` as validation progresses.

## Author

**Sarthak Chikte**  
[GitHub: @sarthakchikte0312](https://github.com/sarthakchikte0312)

---

*Mooshakraj — custom electronics and mechanical design for a Micromouse robot.*
