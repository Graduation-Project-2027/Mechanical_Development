# Mechanical Development

Mechanical design files for the graduation project's autonomous mobile robot (AMR). This repository brings together the chassis, drive layout, lifting mechanism, enclosure, and integrated assembly.

![Isometric view of the robot assembly](Images/fullassembly%20for%20the%20chassis%20iso.png)

## Repository contents

| Folder | Contents |
| --- | --- |
| [CAD/LEVERAGE - Main](CAD/LEVERAGE%20-%20Main/) | Integrated robot assembly and its components. Start with [`[A] LEVERAGE.SLDASM`](CAD/LEVERAGE%20-%20Main/%5BA%5D%20LEVERAGE.SLDASM). |
| [CAD/01_chassis-cad](CAD/01_chassis-cad/) | Chassis models, screenshots, component list, and indexing guide. |
| [CAD/02_wheel-diameter-calcs](CAD/02_wheel-diameter-calcs/) | Wheel layout calculations, drawings, and calculator files. |
| [CAD/03_lift-cad-dfm](CAD/03_lift-cad-dfm/) | Scissor lift models, bill of materials, and design-for-manufacturing work. |
| [CAD/04_sheet-metal-cover](CAD/04_sheet-metal-cover/) | Enclosure and sheet-metal models and drawings. |
| [Images](Images/) | Assembly images and the mechanical design document source (`main.tex`). |

## Working with the files

Open the `.SLDASM`, `.SLDPRT`, and `.SLDDRW` files in SOLIDWORKS. Keep the assembly and its component files together so their references can be resolved. Other formats, including STEP and spreadsheets, are provided where applicable.

The [mechanical design document source](Images/main.tex) gives more detail about the architecture. It contains placeholders and items marked for verification, so those details should be checked before being treated as final specifications.

The [task portal](https://salehnassar.github.io/agv-task-portal/) contains the project task board. The `.github` folder contains existing portal automation.
