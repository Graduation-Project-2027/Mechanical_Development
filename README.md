# Graduation Project 2027: Mechanical Development

Mechanical design of **LEVERAGE**, the E-JUST graduation project AMR (Autonomous Mobile Robot).
It drives under a warehouse rack, lifts it on a scissor lift and carries it away. This repository
holds the SOLIDWORKS model of the whole robot, the cut files, the 3D prints and the decals.

![LEVERAGE, finished robot seen from the battery end](Images/leverage-finished.jpg)

## The robot at a glance

| | |
|---|---|
| Size | 968 × 527 mm with the corner lights, about 285 mm high with the lift down (as modelled) |
| Frame | 3030 aluminium extrusion, 6 mm wooden plates |
| Drive | Two 6.5 inch hoverboard hub motors in the middle, four 2 inch casters |
| Lift | Four scissors, two motors, T8 lead screws, about 48 mm of travel |
| Design load | 100 kg |
| Power | Two 10S2P hoverboard batteries in parallel, 36 V (42 V full), charging port on the side |
| Computer | Raspberry Pi on its own carrier board |
| Sensors | Two RPLidar A1M8, one at each end, inside the cover with only the heads out |
| Cover | White 1 mm sheet with two hatches, four wrap-round corner lights |

## Taken apart

![The robot lifting apart into table, hatches, cover, lift, electronics, plates and frame](Images/leverage-exploded.gif)

From top to bottom: lift table, hatches, lidars, cover with the lights, scissor lift, batteries and
wiring, wooden plates, converters, frame with the wheels. There is also a
[still picture](Images/leverage-exploded.jpg).

## What is inside

![Top view without the cover and the table, with numbered parts](Images/inside-labelled.jpg)

| No. | Part | Files |
|---|---|---|
| 1 | Batteries in printed holders | [Wiring and battery holders](CAD/LEVERAGE%20-%20Main/Wiring%20and%20battery%20holders/) |
| 2 | XT60 Y cable that joins the two batteries | [WIRING NOTE.md](CAD/LEVERAGE%20-%20Main/Wiring%20and%20battery%20holders/WIRING%20NOTE.md) |
| 3 | Hoverboard board, drives the two wheels | [[D-01] Control Board](CAD/LEVERAGE%20-%20Main/%5BD-01%5D%20Control%20Board.SLDASM) |
| 4 | 50 mm box on a bridge, exact middle of the robot | [Centre box fixture](CAD/LEVERAGE%20-%20Main/Centre%20box%20fixture/) |
| 5 | Lift motors | [[L-02] Motor](CAD/LEVERAGE%20-%20Main/%5BL-02%5D%20Motor.SLDPRT) |
| 6 | Yoke plates, pushed by the lead screws | [cut file](CAD/LEVERAGE%20-%20Main/Centre%20Yoke%20Plate%20-%20cut%20file.dxf), [drawing](CAD/LEVERAGE%20-%20Main/Centre%20Yoke%20Plate%20-%20drawing%20and%201-1%20template.pdf) |
| 7 | Scissors | [[L-01] Scissor SubAssembly](CAD/LEVERAGE%20-%20Main/%5BL-01%5D%20Scissor%20SubAssembly.SLDASM) |
| 8 | Drive wheels | [[D-01] 6.5inch Hoverboard Wheel](CAD/LEVERAGE%20-%20Main/%5BD-01%5D%206.5inch%20Hoverboard%20Wheel.SLDASM) |
| 9 | Raspberry Pi carrier board | [Pi_Carrier.step](CAD/LEVERAGE%20-%20Main/Pi_Carrier.step) |
| 10 | Cat6 (blue) and lidar USB (black) | [[E-60] Data Wiring](CAD/LEVERAGE%20-%20Main/Wiring%20and%20battery%20holders/%5BE-60%5D%20Data%20Wiring.SLDASM) |
| 11 | Wires down to the two converters under the robot | [Voltage converters](CAD/LEVERAGE%20-%20Main/Voltage%20converters/) |
| 12 | Charging port, GX12 | [[E-50] Power Wiring](CAD/LEVERAGE%20-%20Main/Wiring%20and%20battery%20holders/%5BE-50%5D%20Power%20Wiring.SLDASM) |
| 13 | Corner lights, one data line for all four | [Corner lights](CAD/LEVERAGE%20-%20Main/Corner%20lights/Outside%20version/) |

The notes use these directions: **battery end** is on the left of this picture, **Pi end** is on the
right, **Pi side** is the bottom.

## The parts up close

### Lift

![The four scissors, two motors and two yoke plates](Images/lift-drive.jpg)

Each motor turns one T8 screw. The screw pushes a yoke plate, and the plate opens two scissors at
once. The yoke plates are 174 mm wide so the rods are held close to the scissors, and a thrust block
takes the push of the screw instead of the motor. The rods have grooves for circlips, see the
[lathe drawing](CAD/LEVERAGE%20-%20Main/Rod%20lathe%20drawings/Grooved%20Rods%20-%20Lathe%20Drawing%20Rev%20D.pdf).

### Cover, charging port and decals

![LEVERAGE seen from the Pi end](Images/leverage-pi-end.jpg)

The cover is one 1 mm sheet, white, with its [flat pattern](CAD/LEVERAGE%20-%20Main/Wiring%20and%20battery%20holders/Cover%20flat%20pattern%20-%20lights%20and%20charging%20port.dxf)
ready to cut. The charging port is on the long Pi side, 178 mm above the floor. All decals are on one
[print and cut PDF](CAD/LEVERAGE%20-%20Main/Wiring%20and%20battery%20holders/Decals/LEVERAGE%20decals%20-%20print%20and%20cut.pdf), see the
[whole sheet](Images/decal-sheet.png).

### Batteries, wiring and small mounts

| | |
|---|---|
| ![Two batteries strapped into orange holders](Images/battery-holders.jpg) | ![Red and black power wires held by printed clips](Images/power-wiring.jpg) |
| **Battery holders.** 3D printed PETG, two straps each. | **Power wiring.** Every wire is modelled and held by printed clips. Cable lengths are in the [wiring note](CAD/LEVERAGE%20-%20Main/Wiring%20and%20battery%20holders/WIRING%20NOTE.md). |
| ![Corner light taken apart](Images/corner-light-exploded.jpg) | ![Converter taken apart from its bracket and band](Images/converter-mount-exploded.jpg) |
| **Corner light.** Two 8-LED bars behind one white strip. [Note](CAD/LEVERAGE%20-%20Main/Corner%20lights/Outside%20version/OUTSIDE%20CORNER%20LIGHT%20NOTE.md). | **DC-DC converter.** One bracket, one band, no holes in the frame. [Note](CAD/LEVERAGE%20-%20Main/Voltage%20converters/CONVERTERS%20NOTE.md). |
| ![Bridge that holds the 50 mm box](Images/centre-box-bridge.jpg) | ![Lidars on their mounts inside the cover](Images/lidar-mount.jpg) |
| **Centre box.** One bent plate over the hoverboard board. [Note](CAD/LEVERAGE%20-%20Main/Centre%20box%20fixture/CENTRE%20BOX%20NOTE.md). | **Lidar mounts.** 2 mm sheet on the 3030 frame, with room for the USB board. [Drawing](CAD/LEVERAGE%20-%20Main/Lidar%20Mount%20inside%20robot%20-%20drawing%20and%201-1%20template.pdf). |

## Open the model

1. Clone the whole repository. The assembly needs its part files next to it.
2. Open [`[A] LEVERAGE.SLDASM`](CAD/LEVERAGE%20-%20Main/%5BA%5D%20LEVERAGE.SLDASM) in SOLIDWORKS 2025 or newer.
3. Pick a view: ConfigurationManager tab, Display States at the bottom, double-click one.

| Display state | What you see |
|---|---|
| **Finished robot** | White cover, hatches, solid table and all decals |
| **Display State-1** | Working view: hatches off, see-through table, small parts hidden |

No SOLIDWORKS? The wiring, lights, converters, lidar mount and centre box also have STEP files in
their folders.

## Files for the workshop

| To make | File |
|---|---|
| All sheet and plate parts in one file | [ALL PLATES - cut file.dxf](CAD/LEVERAGE%20-%20Main/Centre%20box%20fixture/ALL%20PLATES%20-%20cut%20file.dxf) |
| 2 mm bent parts only | [2mm sheet - all bent parts.dxf](CAD/LEVERAGE%20-%20Main/Centre%20box%20fixture/2mm%20sheet%20-%20all%20bent%20parts.dxf) |
| 6 mm yoke plates only | [6mm plate - yoke plates.dxf](CAD/LEVERAGE%20-%20Main/Centre%20box%20fixture/6mm%20plate%20-%20yoke%20plates.dxf) |
| Cover, flat | [Cover flat pattern - lights and charging port.dxf](CAD/LEVERAGE%20-%20Main/Wiring%20and%20battery%20holders/Cover%20flat%20pattern%20-%20lights%20and%20charging%20port.dxf) |
| Wooden plates, 6 mm | [front](CAD/LEVERAGE%20-%20Main/Wooden%20plank%20DXF/plank_6mm_FRONT_with_PCB_holes_q1.dxf), [middle](CAD/LEVERAGE%20-%20Main/Wooden%20plank%20DXF/plank_6mm_middle_with_box_bridge_and_wire_hole_q1.dxf), [rear](CAD/LEVERAGE%20-%20Main/Wooden%20plank%20DXF/plank_6mm_REAR_with_battery_holder_holes_q1.dxf) |
| Grooved rods, lathe | [Grooved Rods - Lathe Drawing Rev D.pdf](CAD/LEVERAGE%20-%20Main/Rod%20lathe%20drawings/Grooved%20Rods%20-%20Lathe%20Drawing%20Rev%20D.pdf) |
| 3D prints: battery holders, clips, stands | [STL for printing](CAD/LEVERAGE%20-%20Main/Wiring%20and%20battery%20holders/STL%20for%20printing/) (the number after x is how many to print) |
| 3D prints: corner lights | [Outside version](CAD/LEVERAGE%20-%20Main/Corner%20lights/Outside%20version/) (print 4 of each) |
| Decals | [print and cut PDF](CAD/LEVERAGE%20-%20Main/Wiring%20and%20battery%20holders/Decals/LEVERAGE%20decals%20-%20print%20and%20cut.pdf), [outlines DXF](CAD/LEVERAGE%20-%20Main/Wiring%20and%20battery%20holders/Decals/LEVERAGE%20decals%20-%20outlines.dxf) |

In the cut files, cut only the layer CUT. The bend lines are on their own layers.

## Before you build

**Measure these first.** Their sizes in the model are from shops or guesses:

- battery and the length of its XT60 lead
- WS2812 LED bar
- DC-DC converter
- lidar USB adapter board
- solid 8 mm coupler on the lift motor

**Before the first power-up:**

- Join the two batteries only when both are at the same voltage, within about 0.2 V. If not, a large
  current flows from one to the other.
- The main fuse, the loop key and the converter fuses are not in the model. Fit them as in the
  [wiring reference](https://github.com/Graduation-Project-2027/Electrical_Development/blob/main/docs/wiring.md).
- The Cat6 cable carries 12 V and CAN. Never plug it into a laptop or a router.

**Still open:**

- The lift thrust block has no workshop drawing yet.
- Lift limit switches are not in the model.
- Clearance over the full lift travel is not checked.
- The navigation footprint must be 968 mm long now that the lights are outside.

## What is in this repository

| Path | Contents |
|---|---|
| [CAD/LEVERAGE - Main](CAD/LEVERAGE%20-%20Main/) | **The robot.** Main assembly, all parts, cut files, prints. [V2 NOTES.md](CAD/LEVERAGE%20-%20Main/V2%20NOTES.md) lists every change by date |
| [CAD/01_chassis-cad](CAD/01_chassis-cad/) | First chassis model, component list and the [naming system](CAD/01_chassis-cad/SolidWorks_Indexing_System.md) |
| [CAD/02_wheel-diameter-calcs](CAD/02_wheel-diameter-calcs/) | Wheel size, loads and layout: report, drawing and calculator |
| [CAD/03_lift-cad-dfm](CAD/03_lift-cad-dfm/) | First scissor lift model, parts list and a video of it moving |
| [CAD/04_sheet-metal-cover](CAD/04_sheet-metal-cover/) | First cover models |
| [Images](Images/) | Pictures, and [main.tex](Images/main.tex), the draft design chapter. It still has old numbers and placeholders |

File names start with a code: a letter for the area (**A** robot, **C** chassis, **D** drive,
**L** lift, **E** electronics, **F** fasteners) and a number for the type (00 main assembly,
01 sub-assembly, 02 part). Later additions use higher numbers, such as [E-40].

## Related repositories

| Repository | What it holds |
|---|---|
| [Electrical_Development](https://github.com/Graduation-Project-2027/Electrical_Development) | Power, CAN bus, e-stop, and the pinout of every controller |
| [Software_Development](https://github.com/Graduation-Project-2027/Software_Development) | Motor controller firmware and the ROS 2 robot software |

Task board: <https://salehnassar.github.io/agv-task-portal/>
