# Roborigo Hardware

[**English**](README.md) | [Chinese](README.zh-CN.md)

**Mechanical design source files for Roborigo — a fully open-source, 3D-printed humanoid robot.**

[![License](https://img.shields.io/badge/license-Apache--2.0-blue.svg)](LICENSE)
[![Hardware](https://img.shields.io/badge/hardware-3D%20printable-blueviolet.svg)](https://github.com/ZerothRobot/roborigo-hardware)
[![CAD](https://img.shields.io/badge/CAD-SolidWorks-red.svg)](https://www.solidworks.com/)
[![Project](https://img.shields.io/badge/project-open--source-brightgreen.svg)](https://github.com/ZerothRobot/roborigo)

## About

This repository is the hardware component of **[Roborigo](https://github.com/ZerothRobot/roborigo)**, containing the mechanical design source files (SolidWorks parts and assemblies) for the robot body.

Roborigo is a fully open-source, 3D-printed humanoid robot with **21 degrees of freedom** and modular actuators:

- **21 DOF** — 12 in the legs, 1 in the torso, 8 in the arms.
- **Modular joint modules** — 6 × 25 N·m and 15 × 10 N·m peak torque.
- **3D printable** — Structural components can be made with a standard FDM 3D printer.
- **Power** — 48 V / 5 Ah battery.
- **Weight** — About 9.5 kg assembled.

## Repository Contents

```
roborigo-hardware/
└── Roborigo_V0.2/           # V0.2 mechanical design (SolidWorks)
    ├── Roborigo.SLDASM      # Full robot assembly
    ├── edu6.SLDASM          # EDU variant assembly
    ├── *.SLDPRT             # Individual part files
    └── *.STEP               # Joint module STEP references
```

The part files include:

- **Joint modules** — 10 Nm / 25 Nm joint modules (production version V3.11-0929), including mirrored variants.
- **Body structure** — Chest, waist, hip, shoulders, upper/fore arms, thighs, knees, shanks, feet, and connecting brackets.
- **Mounting parts** — Battery fixing plates, communication board supports, development board carriers, and IMU mount.
- **Zero-position calibration fixtures** — Calibration jigs for hip, waist, shoulder, elbow, knee, thigh-hip, and shank-flange joints.
- **Mirrored parts** — Left/right mirrored variants (file names prefixed with `镜向`).

> Note: Part files currently use Chinese file names. `镜向` means "mirrored", and `零位校准件` means "zero-position calibration fixture".

## Getting Started

1. Clone this repository as a sibling directory of the other Roborigo component repositories (see the [workspace layout](https://github.com/ZerothRobot/roborigo#quick-start)).
2. Open `Roborigo_V0.2/Roborigo.SLDASM` with a recent version of **SolidWorks** to inspect the full assembly.
3. Structural parts can be exported to STL for FDM 3D printing. Print settings and per-part material recommendations will be provided with the assembly guide.

The authoritative robot description (URDF / MJCF / meshes / joint definitions / actuator parameters) lives in **[roborigo-description](https://github.com/ZerothRobot/roborigo-description)**, not in this repository.

## Roadmap

- Bill of materials (BOM)
- Assembly guide and calibration procedure
- Electronics and PCB design files

## Related Repositories

| Repository | Responsibility |
|---|---|
| **[roborigo](https://github.com/ZerothRobot/roborigo)** | Documentation and repository index |
| **[roborigo-description](https://github.com/ZerothRobot/roborigo-description)** | Authoritative robot description (URDF / MJCF / meshes) |
| **[roborigo-appearance](https://github.com/ZerothRobot/roborigo-appearance)** | Enclosures and DIY tools (depends on this repository) |

## License

This project is licensed under the [Apache License 2.0](LICENSE), consistent with the main Roborigo repository.
