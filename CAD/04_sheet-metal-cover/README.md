# Task 4: Sheet metal cover CAD

**Phase:** Phase A · Design  
**Deliverable:** Sheet-metal parts + flat-pattern DXFs  
**Deadline, assignees and head-count:** see the [task portal](https://salehnassar.github.io/agv-task-portal/) (set by the team leader).

## What to do
Design the aluminum sheet-metal cover for all four sides using SolidWorks Sheet Metal: fixing to the extrusion slots, removable access panel(s) for battery/electronics, LiDAR windows, cable pass-throughs and ventilation. Export flat patterns (DXF) with bend lines.

## Upload in this folder
- [ ] Sheet-metal parts + DXF flat patterns
- [ ] Screenshots
- [ ] README: sheet thickness/grade, bend radii

When the task is finished, write **`Closes Task 4`** in your commit message. The task board moves it to Done automatically.

---
_Fill in below the SAME DAY you work on this task (edit with the pencil icon)._

## Log
| Date | Who | What was done |
|---|---|---|
| 2026-10-10 | Ahmed Ismail | Modeled the side panel and box cover in SolidWorks; made the drawing for the side panel |
| 2026-12-29 | Ahmed Loay | Holes for the four outside corner lights |
| 2026-12-30 | Ahmed Loay | Charging port moved to the Pi side, cover and hatches painted white, decals made |

## Key results / numbers / decisions
![Finished cover](../../Images/leverage-finished.jpg)

- Sheet thickness: 1 mm (the first version here was 3 mm).
- The final cover and its two hatches are inside [[A-00] Main AMR Assembly](../LEVERAGE%20-%20Main/%5BA-00%5D%20Main%20AMR%20Assembly.SLDASM). The models in this folder are the first version.
- Flat pattern to cut: [Cover flat pattern - lights and charging port.dxf](../LEVERAGE%20-%20Main/Wiring%20and%20battery%20holders/Cover%20flat%20pattern%20-%20lights%20and%20charging%20port.dxf). Older flat patterns are out of date.
- Colour: white, with [decals](../LEVERAGE%20-%20Main/Wiring%20and%20battery%20holders/Decals/) to print and cut.
- Charging port: 12.2 mm hole on the long Pi side, 178 mm above the floor.
- Lidars look over the top: only the heads come out, through a 76 mm hole in each hatch.

## Files in this folder
- `SidePanel.SLDPRT`, `SidePanel.SLDDRW`
- `box_part1.SLDPRT` (randomly measured, no PCB dimensions yet)
- `battery.SLDPRT` (reference part)

## Open issues & next steps
- Verify the dimensions; final design
- From Task 2 v2: wheel wells for the Ø172 drive tyres, which stick out up to 13.65 mm above the frame top, + ±5 mm suspension travel
