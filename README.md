# QBi_cad

Mechanical design of **QBi**, a small 12-DOF quadruped robot that walks
around, looks for people with its camera, follows them and barks.

![QBi](renders/QBi_render.jpeg)

QBi is one of four repositories:

| Repository | What it holds |
|---|---|
| **QBi_cad** (this one) | Mechanical design: CAD, printable parts, BOM |
| [QBi_ecad](https://github.com/qdaurat/QBi_ecad) | The QBi_PHAT power HAT for the Raspberry Pi 5 (KiCad) |
| [QBi_Core](https://github.com/qdaurat/QBi_Core) | The robot's software (Python, runs on the Pi) |
| [QBi_app](https://github.com/qdaurat/QBi_app) | The iPhone / Mac app that drives it |

## What's here

| Folder | Contents |
|---|---|
| [`CAD_files_STEP&SW25`](CAD_files_STEP&SW25) | STEP files for every part, sub-assembly and the full robot, plus STL files of the 3D-printed parts |
| [`BOM`](BOM) | Bill of materials (`.xlsx` and `.csv`) |
| [`renders`](renders) | Renders of the robot |
| [`Build_Instructions`](Build_Instructions) | Assembly instructions (coming January 2027) |
| [`Custom_Harness_Drawings`](Custom_Harness_Drawings) | Cable drawings (coming January 2027) |

## CAD

QBi was designed in **SolidWorks 2025**.

- **STEP files** for everything, parts and assemblies, open in any CAD tool.
- **STL files** of the 3D-printed parts, ready to slice. Everything prints in
  PLA, and about one 1 kg roll covers the whole robot.
- **SolidWorks Pack and Go**, with the feature tree intact, for anyone who
  wants to change the design. It is too large for GitHub, so it lives in the
  [QBi Google Drive folder](https://drive.google.com/drive/folders/1cRaUvhFcz9JPDIa0vom-MsgyJPUMM_sr?usp=sharing).

## Bill of materials

[`BOM/`](BOM) lists everything needed for one robot, with suppliers, links and
prices (December 2026). The most up-to-date version is kept in the
[Google Drive folder](https://drive.google.com/drive/folders/1cRaUvhFcz9JPDIa0vom-MsgyJPUMM_sr?usp=sharing).

- The BOM assumes you already have a crimp tool and the usual crimps and
  connectors for making cables, a soldering iron and a 3D printer.
- The custom PCB is a single line at its assembled, soldered price. Its own
  component list is in [QBi_ecad](https://github.com/qdaurat/QBi_ecad).

## Not done yet

- Step-by-step build instructions and the custom cable drawings (January 2027).
- A URDF model of the robot for simulation.

## License

MIT, see [LICENSE](LICENSE).
