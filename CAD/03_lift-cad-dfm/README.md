# Task 3: Lifting mechanism CAD edits (Design for Manufacturing)

**Phase:** Phase A · Design  
**Deliverable:** DFM-updated lift assembly + list of changes  
**Deadline, assignees and head-count:** see the [task portal](https://salehnassar.github.io/agv-task-portal/) (set by the team leader).

## What to do
Rework the four-scissor lift CAD so local workshops can make it: standard plate/bar thicknesses, laser-cuttable arm profiles, reamed pivot holes with defined tolerances, standard pins/bearings/bushings, bolted instead of welded joints where possible, and fewer unique parts. Keep the proven geometry (arm length, pivot spacing).

## Upload in this folder
- [ ] Updated SolidWorks files + STEP
- [ ] List of DFM changes (before → after)
- [ ] README: tolerances, standard parts used

When the task is finished, write **`Closes Task 3`** in your commit message. The task board moves it to Done automatically.

---
_Fill in below the SAME DAY you work on this task (edit with the pencil icon)._

## Log
| Date | Who | What was done |
|---|---|---|
| 2026-12-28 | Ahmed Loay | Lift V2 in the main robot: wide yoke plates, thrust blocks, grooved rods, solid coupler |
| 2026-12-29 | Ahmed Loay | Rods changed to 1.25 mm grooves (Rev D), full lathe drawing made |

## Key results / numbers / decisions
![Lift drive](../../Images/lift-drive.jpg)

The final lift is in [[A] LEVERAGE](../LEVERAGE%20-%20Main/%5BA%5D%20LEVERAGE.SLDASM). The models in this folder are the first version.

| Before | After | Why |
|---|---|---|
| Rod holders 24.5 mm from the middle | Yoke plate 174 mm wide, holders 80 mm from the middle | Less bending in the rods |
| Screw pushes on the motor shaft | Thrust block, one per motor | The motor no longer takes the push |
| One 270 mm centre rod | Two 62 mm rods per yoke | Shorter, stiffer, easier to turn |
| Plain rods | Circlip grooves, 1.25 mm wide | Can be cut with the workshop's 1.25 mm tool |

- Travel: about 48 mm.
- Screw force at the lowest position: about 1360 N per motor for 110 kg. Hand calculation, no friction, load shared equally.
- Standard parts: T8 lead screws, 6901ZZ bearings, SK12 holders, SBR12 rails, 12 mm rods and circlips.

## Files in this folder
- `[L-01] ...`, `[L-02] ...`: first lift assembly and parts
- `BOM.xlsx`: parts list with prices
- `Scissor SubAssembly.mp4`: the scissor moving
- For the workshop: [yoke plate cut file](../LEVERAGE%20-%20Main/Centre%20Yoke%20Plate%20-%20cut%20file.dxf), [yoke plate drawing](../LEVERAGE%20-%20Main/Centre%20Yoke%20Plate%20-%20drawing%20and%201-1%20template.pdf), [rod drawing Rev D](../LEVERAGE%20-%20Main/Rod%20lathe%20drawings/Grooved%20Rods%20-%20Lathe%20Drawing%20Rev%20D.pdf)

## Open issues & next steps
- Thrust block has no workshop drawing yet.
- Limit switches, motor torque and the lead of the real screw are to be confirmed.
- Clearance over the full travel is not checked.
- The solid coupler is modelled 14 x 25 mm. Measure the real one.
- `BOM.xlsx` is for the first version. It does not have the thrust blocks or the new yoke plates.
