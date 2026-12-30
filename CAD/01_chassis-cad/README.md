# Task 1: Chassis CAD

**Phase:** Phase A · Design  
**Deliverable:** Chassis assembly (.SLDASM) + STEP + profile cut list  
**Deadline, assignees and head-count:** see the [task portal](https://salehnassar.github.io/agv-task-portal/) (set by the team leader).

## What to do
Full SolidWorks model of the new chassis: aluminum-extrusion frame (standard profiles, brackets, T-nuts), mounting points for the drive wheels/hoverboard motors, caster, lift base plate, battery and electronics bay, and front/rear LiDAR mounts. Size members for the 100 kg payload case.

## Upload in this folder
- [ ] SolidWorks parts/assembly + STEP export
- [ ] Screenshots (isometric + key views)
- [ ] Cut list (profile, length, qty)
- [ ] README: dimensions, profile sizes, key decisions

When the task is finished, write **`Closes Task 1`** in your commit message. The task board moves it to Done automatically.

---
_Fill in below the SAME DAY you work on this task (edit with the pencil icon)._

## Log
| Date | Who | What was done |
|---|---|---|
| 2026-12-26 | Ahmed Ismail | Wooden plate split into 3 pieces with motor slots, DXFs added |

## Key results / numbers / decisions
![Chassis in the finished robot](../../Images/inside-labelled.jpg)

- The frame now lives in the full robot: [[C-01] Chassis](../LEVERAGE%20-%20Main/%5BC-01%5D%20Chassis.SLDASM) inside [[A] LEVERAGE](../LEVERAGE%20-%20Main/%5BA%5D%20LEVERAGE.SLDASM). The models in this folder are the first version.
- Frame: 3030 extrusion with 3-way corner brackets and T brackets, M6 bolts and T-nuts.
- Plates: 6 mm wood in 3 pieces (front, middle, rear), so each piece can come out alone. [DXFs](../LEVERAGE%20-%20Main/Wooden%20plank%20DXF/).
- Outside size of the robot: 968 × 527 mm with the corner lights.
- Drive: two 6.5 inch hub motors in the middle, four 2 inch casters.

## Files in this folder
- `CAD/`: first chassis assembly and parts
- `Screenshots/`: isometric, front, side and top
- `List of components.xlsx`: profile lengths, brackets and bolts of the first chassis
- `SolidWorks_Indexing_System.md`: how files are named

## Open issues & next steps
- `List of components.xlsx` does not match the final frame. Example: it lists four 596 mm profiles, the final model has six. Make a new cut list before ordering more profiles.
- No STEP export of the chassis yet.
- Read the result of [Task 2](../02_wheel-diameter-calcs/) on wheel height and suspension.
