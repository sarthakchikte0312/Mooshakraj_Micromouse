# Mooshakraj 🐭 — Micromouse PCB

A custom **Teensy 4.0-based Micromouse electronics platform** designed for maze-navigation robotics. The Mooshakraj PCB brings the controller, infrared sensing circuitry, dual-motor driver, encoder interfaces, power regulation and user indicators onto a single custom board.

> **Project focus:** electronics and PCB design for a compact autonomous maze-solving robot.


## Hardware at a glance

| Subsystem | Design |
|---|---|
| Main controller | Teensy 4.0 |
| Motor driver | SN754410NE dual H-bridge driver |
| Drive | Two DC motor connections |
| IR sensing | Four SFH4545 IR emitters and four NPN phototransistor receivers |
| Emitter switching | Four N-channel MOSFETs (T0–T3) |
| Encoder interface | Two 6-pin encoder headers (U4 and U5; BOM value: Encoder_3081) |
| Power | Battery connector and LM1085-5.0 regulator |
| User interface | Three indicator LEDs, buzzer, push button and slide switch |
| External connection | 2-pin I²C connector |
| Mechanical features | M3 mounting holes and board mounting features |

## Design overview

### 1. Infrared sensing

The sensor section contains four **SFH4545 infrared emitters** and four **NPN phototransistor receivers**. The schematic groups these as emitter/receiver pairs. Four N-channel MOSFETs (T0–T3) are included in the emitter circuitry.

This arrangement provides the optical sensing hardware intended for detecting nearby maze walls. Sensor readout, calibration and wall-detection logic depend on the firmware and are not documented in this repository yet.


### 2. Main controller

A **Teensy 4.0** is the central controller footprint (U1). It is connected to the sensing, motor-control and peripheral sections through the PCB headers and signal routing.

### 3. Motor control

The **SN754410NE** (U2) is the dual H-bridge motor-driver IC. The PCB provides connections for two DC motors (M1 and M2), allowing the controller hardware to drive the left and right sides of the Micromouse.

### 4. Encoder interfaces

Two 6-pin headers (U4 and U5) are provided for the encoder connections. The BOM identifies these as **Encoder_3081**.

### 5. Power and user interface

The power section includes a battery connector (BT1), an **LM1085-5.0** regulator (U3), and supporting capacitors. The board also includes a buzzer, a push button, a slide switch and three indicator LEDs for user interaction and status indication.

## PCB design

The board layout places the controller and motor-control interfaces centrally, with the optical sensing components and user indicators arranged around the board. The layout also includes mechanical mounting features for integration into the robot.

The schematic, top-side 3D render, angled 3D render and PCB-layout screenshots were used as design references while preparing this documentation. The image files themselves are not yet committed to this repository.

## Bill of materials

The following inventory is transcribed from the supplied BOM. Reference designators, quantities, values and footprints are retained.

| Reference | Qty. | Value / Part | Footprint |
|---|---:|---|---|
| BT1 | 1 | Battery_Cell | `Connector_PinSocket_2.54mm:PinSocket_1x02_P2.54mm_Vertical` |
| BZ1 | 1 | Buzzer | `misc:9x5.5mm Buzzer` |
| C1, C3 | 2 | 100 µF | `Capacitor_THT:CP_Radial_D5.0mm_P2.50mm` |
| C2 | 1 | 0.1 µF | `Capacitor_SMD:C_1206_3216Metric_Pad1.42x1.75mm_HandSolder` |
| C4 | 1 | 1 µF | `Capacitor_SMD:C_1210_3225Metric_Pad1.42x2.65mm_HandSolder` |
| C9 | 1 | 10 µF | `Capacitor_SMD:C_1206_3216Metric_Pad1.42x1.75mm_HandSolder` |
| C10 | 1 | 10 µF (tantalum) | `Capacitor_SMD:C_1206_3216Metric_Pad1.42x1.75mm_HandSolder` |
| D0–D3 | 4 | SFH4545 | `LED_THT:LED_D3.0mm_Horizontal_O3.81mm_Z2.0mm` |
| D4–D6 | 3 | LED | `LED_THT:LED_D5.0mm` |
| J4 | 1 | I2C_Conn | `Connector_PinSocket_2.54mm:PinSocket_1x02_P2.54mm_Vertical` |
| M1, M2 | 2 | Motor_DC | `misc:Motor_mouse` |
| MH1, MH2, SK1, SK2 | 4 | M3 | `MountingHole:MountingHole_3.2mm_M3` |
| Q0–Q3 | 4 | Q_Photo_NPN | `LED_THT:LED_D3.0mm_Horizontal_O3.81mm_Z2.0mm` |
| R1–R4 | 4 | 1.8 kΩ | `Resistor_THT:R_Axial_DIN0207_L6.3mm_D2.5mm_P10.16mm_Horizontal` |
| R5–R8 | 4 | 35 Ω | `Resistor_THT:R_Axial_DIN0207_L6.3mm_D2.5mm_P10.16mm_Horizontal` |
| R9–R12 | 4 | 1 kΩ | `Resistor_THT:R_Axial_DIN0207_L6.3mm_D2.5mm_P10.16mm_Horizontal` |
| R13–R16 | 4 | 47 kΩ | `Resistor_THT:R_Axial_DIN0207_L6.3mm_D2.5mm_P10.16mm_Horizontal` |
| R17 | 1 | R_PULL_UP | `Resistor_THT:R_Axial_DIN0207_L6.3mm_D2.5mm_P10.16mm_Horizontal` |
| R18–R21 | 4 | R (value unspecified in BOM) | `Resistor_THT:R_Axial_DIN0207_L6.3mm_D2.5mm_P10.16mm_Horizontal` |
| S1 | 1 | EG1218 | `misc:SWITCH_SLIDE_500SSP1S2M2QEA` |
| S2 | 1 | GPTS203211B | `Button_Switch_THT:SW_PUSH_6mm` |
| T0–T3 | 4 | Q_NMOS_DGS | `misc:TN0104(TO-92)v2` |
| U1 | 1 | Teensy 4.0 | `teensy:Teensy40(nopads)` |
| U2 | 1 | SN754410NE (Half-Bridge) | `SN754410NE.kicad_mod:DIP254P762X508-16` |
| U3 | 1 | LM1085-5.0 | `Package_TO_SOT_SMD:TO-263-3_TabPin2` |
| U4, U5 | 2 | Encoder_3081 | `Connector_PinSocket_2.00mm:PinSocket_1x06_P2.00mm_Vertical` |

### Datasheets listed in the supplied BOM

- [SFH4545](http://www.osram-os.com/Graphics/XPic0/00203825_0.pdf)
- [EG1218 slide switch](http://spec_sheets.e-switch.com/specs/P040040.pdf)
- [GPTS203211B push button](http://switches-connectors-custom.cwind.com/Asset/GPTS203211BR2.pdf)
- [LM1085 regulator](http://www.ti.com/lit/ds/symlink/lm1084.pdf)
- SN754410NE: BOM note identifies the PDIP-16 Texas Instruments part.

## Repository structure

The repository is organized to hold the **editable design sources**, firmware and test evidence as the project develops. The folders below are being prepared for those files; a folder being present does not mean its contents have been completed or tested.

```text
Mooshakraj_Micromouse/
├── hardware/
│   ├── kicad/                 # Native KiCad schematic, PCB and project files
│   └── fabrication/           # Gerbers, drill files, BOM and pick-and-place exports
├── firmware/                  # Teensy 4.0 firmware source and build configuration
├── mechanical/                # Mechanical CAD, STEP/STL exports and drawings
├── docs/
│   ├── images/                # PCB renders, schematic and build photographs
│   └── testing/               # Test plan, test logs and measured results
├── .gitignore
├── LICENSE
└── README.md
```

### Uploading files through GitHub

You can upload files directly in the GitHub website:

1. Open this repository and navigate to the destination folder (for example, `hardware/kicad/`).
2. Select **Add file → Upload files**.
3. Drag your files into the upload area, or choose them from your computer.
4. Add a commit message such as `Add initial KiCad schematic and PCB sources`.
5. Commit to `main` (or create a branch first if you want to review the changes before merging).

For a new folder, create it by uploading a file inside it. Git does not track empty folders, which is why the prepared folders contain a `.gitkeep` placeholder. You can leave that placeholder or remove it when real files are uploaded.

**Suggested first upload:** put the complete native KiCad project in `hardware/kicad/` together, including the project file, schematic, board, and any project-specific libraries. Then upload firmware source into `firmware/`. Keep generated Gerbers and drill files in `hardware/fabrication/`, not mixed with the editable design sources.

GitHub's browser uploader has file-size limits. For large design archives or many large files, use GitHub Desktop or Git from your computer instead of trying to upload everything through the browser at once.

### What belongs in each folder?

| Folder | Files to upload |
|---|---|
| `hardware/kicad/` | Native `.kicad_pro`, `.kicad_sch`, and `.kicad_pcb` files. Include project-specific symbol/footprint libraries or library tables if the design depends on them. |
| `hardware/fabrication/` | Gerber files, Excellon drill files, fabrication notes, BOM exports and pick-and-place/coordinate files when generated. |
| `firmware/` | Teensy 4.0 source code, headers, libraries/dependency information, and the relevant Arduino IDE or PlatformIO project configuration. Add build and upload instructions here. |
| `mechanical/` | Native mechanical CAD files, dimensioned drawings, and neutral exports such as STEP or STL if you have them. |
| `docs/images/` | Schematic screenshots, PCB top/3D renders, assembly photographs and wiring pictures. |
| `docs/testing/` | Test plan, test setup, test logs, measured values, bugs found and fixes. Include date and hardware/firmware revision with each test report. |

**Important:** Keep the native KiCad source files in the repository. Gerber plots and screenshots are useful for review and fabrication, but they are not substitutes for the editable schematic and PCB design.

### Project file status

- [ ] Upload native KiCad project, schematic and PCB files
- [ ] Upload custom symbols/footprints or library dependencies, if any
- [ ] Add firmware source and Teensy 4.0 build/upload instructions
- [ ] Add fabrication exports after design checks
- [ ] Add mechanical CAD files, if applicable
- [ ] Document bench tests and actual maze-run results

## Build and verification notes

Before assembling or powering the board, verify the battery voltage and polarity, regulator input/output requirements, component orientations, motor-driver pinout and the selected component footprints against their datasheets and the actual PCB.

The repository currently documents the hardware design. Firmware, sensor calibration, encoder handling, motor-control tuning, maze-solving logic, assembly photographs and physical test results can be added as those stages are completed. No maze-solving performance or hardware test result is claimed here.

## Author

**Sarthak Chikte**  
[GitHub: @sarthakchikte0312](https://github.com/sarthakchikte0312)

---

*Mooshakraj — custom electronics for a Micromouse robot.*
