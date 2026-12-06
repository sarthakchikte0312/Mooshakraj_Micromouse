<div align="center">

# 🐭 Mooshakraj

### A Custom Micromouse Robotics Platform

**From custom electronics and PCB design to mechanical parts and autonomous maze navigation.**

<p>
  <img src="docs/d6ba2132-319e-48e2-9b1f-a0b30e756343.jpg" alt="Mooshakraj custom PCB 3D view" width="82%">
</p>

<p>
  <img src="https://img.shields.io/badge/MCU-Teensy%204.0-295E9A?style=for-the-badge" alt="Teensy 4.0">
  <img src="https://img.shields.io/badge/PCB-KiCad-314CB0?style=for-the-badge&logo=kicad&logoColor=white" alt="KiCad">
  <img src="https://img.shields.io/badge/Mechanical-SolidWorks-E2231A?style=for-the-badge" alt="SolidWorks">
  <img src="https://img.shields.io/badge/Status-In%20Development-orange?style=for-the-badge" alt="In development">
</p>

[**Explore the repository**](https://github.com/sarthakchikte0312/Mooshakraj_Micromouse) ·
[**View KiCad design**](hardware/kicad/) ·
[**Open BOM (Excel)**](hardware/bom/Mooshakraj_BOM.xlsx)

</div>

---

## 🧭 Contents

- [About the project](#-about-the-project)
- [Hardware at a glance](#-hardware-at-a-glance)
- [PCB and schematic gallery](#-pcb-and-schematic-gallery)
- [Mechanical design](#-mechanical-design)
- [Project files](#-project-files)
- [Development roadmap](#-development-roadmap)

## 🎯 About the project

**Mooshakraj** is a custom Micromouse robot platform built around a **Teensy 4.0** microcontroller. The project brings the core robot electronics onto a purpose-designed PCB and includes custom mechanical components for the drive and chassis interface.

The hardware design combines infrared sensing, dual-motor driving, encoder connections, power regulation, and user indicators. The repository is intended to document the complete engineering workflow as it develops: schematic capture, PCB layout, mechanical CAD, firmware integration, assembly, debugging, and maze-run testing.

> **Current scope:** The repository contains the KiCad electronics design, mechanical CAD assets, preview images, and a separate BOM workbook. Firmware integration and physical validation are still to be documented.

## ⚙️ Hardware at a glance

| Subsystem | Design / components |
|---|---|
| Main controller | Teensy 4.0 |
| Motor driver | SN754410NE dual H-bridge |
| Drive interface | Two DC motor connections |
| Infrared sensing | Four SFH4545 emitters and four NPN phototransistor receivers |
| Emitter switching | Four N-channel MOSFETs |
| Encoder interface | Two 6-pin encoder headers |
| Power | Battery input and LM1085-5.0 regulator |
| User interface | Indicator LEDs, buzzer, push button, slide switch |
| External interface | 2-pin I²C connector |

### Functional blocks

- **Sensing:** Four IR emitter/receiver channels provide the optical hardware intended for maze-wall detection.
- **Control:** The Teensy 4.0 is the central controller footprint.
- **Motor drive:** The SN754410NE interfaces the controller with the two DC motor connections.
- **Feedback:** Two encoder headers are provided for motor feedback connections.
- **Power and interaction:** The PCB includes a battery connector, regulator section, status LEDs, buzzer, and switches.

Sensor calibration, control algorithms, encoder processing, and maze-solving behaviour depend on firmware and are not claimed as validated in this repository yet.

## 🖥️ PCB and schematic gallery

### 3D PCB views

<div align="center">
  <p><strong>Perspective view</strong></p>
  <img src="docs/d6ba2132-319e-48e2-9b1f-a0b30e756343.jpg" alt="Mooshakraj PCB perspective 3D render" width="88%">
  <p><strong>Alternate 3D angle</strong></p>
  <img src="docs/a432fef4-cf50-4a9a-b203-ebea4a8091a6.jpg" alt="Mooshakraj PCB alternate 3D render" width="88%">
  <p><strong>Top-side component view</strong></p>
  <img src="docs/58b14c70-de57-4887-bbb8-1b3a1dca7495.jpg" alt="Mooshakraj PCB top side 3D render" width="78%">
</div>

### PCB layout

<div align="center">
  <img src="docs/b9b715b1-1038-4de5-b4bb-14e5b1fe21d6.jpg" alt="Mooshakraj KiCad PCB layout" width="88%">
  <em>PCB placement and routing view from the KiCad design.</em>
</div>

### Circuit schematic

<div align="center">
  <img src="docs/721b38b9-4ef5-4861-b7e4-82f826537e26.jpg" alt="Mooshakraj circuit schematic" width="100%">
  <em>Controller, emitter/receiver pairs, mount designators, power supply, encoder and motor-control sections.</em>
</div>

## 🛠️ Mechanical design

The repository includes SolidWorks part files and STL exports for selected mechanical components.

<div align="center">
  <table>
    <tr>
      <td align="center">
        <strong>Rubber-band wheel</strong><br>
        <img src="docs/27%20Rubber%20Band%20Wheel.png" alt="Rubber-band wheel CAD render" width="100%">
        <sub><a href="mechanical/27%20Rubber%20Band%20Wheel.SLDPRT">SLDPRT</a> · <a href="mechanical/27%20Rubber%20Band%20Wheel.STL">STL</a></sub>
      </td>
      <td align="center">
        <strong>Mouse skates</strong><br>
        <img src="docs/Mouse%20Skates.png" alt="Mouse skates CAD render" width="100%">
        <sub><a href="mechanical/Mouse%20Skates.SLDPRT">SLDPRT</a> · <a href="mechanical/Mouse%20Skates.STL">STL</a></sub>
      </td>
      <td align="center">
        <strong>Flat skates</strong><br>
        <img src="docs/flat%20skates%20(1).png" alt="Flat skates CAD render" width="100%">
        <sub><a href="mechanical/flat%20skates.SLDPRT">SLDPRT</a> · <a href="mechanical/flat%20skates.STL">STL</a></sub>
      </td>
    </tr>
  </table>
</div>

The mechanical directory also contains the motor-offset part and wheel-analysis output files.

## 📂 Project files

| Area | Location | Contents |
|---|---|---|
| KiCad project | [hardware/kicad](hardware/kicad/) | Project, schematic, PCB layout, library tables, plot archive |
| BOM | [hardware/bom](hardware/bom/) | Separate Excel bill of materials |
| Fabrication | [hardware/fabrication](hardware/fabrication/) | Reserved for Gerber and drill outputs |
| Firmware | [firmware](firmware/) | Reserved for Teensy firmware and build instructions |
| Mechanical CAD | [mechanical](mechanical/) | SolidWorks parts, STL exports, analysis files |
| Images | [docs](docs/) | PCB, schematic, and mechanical previews |
| Testing | [docs/testing](docs/testing/) | Reserved for test reports and validation evidence |

### Quick access

- [Open KiCad project file](hardware/kicad/mouse_v2.kicad_pro)
- [Open editable schematic](hardware/kicad/mouse_v2.kicad_sch)
- [Open editable PCB layout](hardware/kicad/mouse_v2.kicad_pcb)
- [Download BOM workbook](hardware/bom/Mooshakraj_BOM.xlsx)
- [Browse mechanical CAD files](mechanical/)

**KiCad library note:** The current library tables reference project-relative `resources/Footprints/` and `resources/Symbols/` paths that are not present in the uploaded repository snapshot. The symbol table also contains absolute paths from other computers. Add the required custom libraries and update the library tables to project-relative paths for a portable project.

## 🚧 Development roadmap

- [x] Custom schematic and PCB layout created
- [x] KiCad project files uploaded
- [x] PCB 3D renders and schematic preview added
- [x] Mechanical SolidWorks parts and STL exports uploaded
- [x] BOM maintained as a separate Excel workbook
- [ ] Add and verify custom KiCad symbol and footprint libraries
- [ ] Generate and add fabrication-ready Gerber and drill files
- [ ] Develop and upload Teensy 4.0 firmware
- [ ] Assemble and bring up the PCB
- [ ] Test IR sensing, encoders, motor driver, and power rails
- [ ] Tune motion control and document maze-navigation trials

## ✅ Design and testing notes

Before fabrication or powering the board, verify battery voltage and polarity, regulator requirements, component orientation, motor-driver pinout, footprints, clearances, and schematic-to-PCB connections. Run KiCad electrical-rule and design-rule checks and resolve issues before ordering a PCB.

Physical bring-up, maze-solving performance, and test results should be added only after they have been measured. Record the test setup, board revision, firmware revision, observations, and any fixes in `docs/testing/`.

## 👨‍💻 Author

**Sarthak Chikte**  
[GitHub Profile](https://github.com/sarthakchikte0312)

---

<div align="center">

**Mooshakraj 🐭**  
*Design · Build · Test · Navigate*

</div>
