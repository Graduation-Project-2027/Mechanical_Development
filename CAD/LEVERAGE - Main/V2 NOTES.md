# Lift V2 - drive unit upgrade (28-12-2026)
Open: [A] LEVERAGE.SLDASM in this folder. V2 is built into it on both sides and moves with the original mates.

## Changed here compared with LEVERAGE - Main
- [L-02] custom t8 12mm holder: now the 174 mm wide yoke plate, SK12 at +/-80 mm (was +/-24.5)
- [L-02] 12mm Linear Shaft Rod: circlip grooves on every length in use; config "270mm" is now 2 separate 62 mm rods;
  new config "32mm R" for the Right scissors
- [L-12] Screw Thrust Block added, one per motor
- [L-12] Solid Coupler 8x8 Blue added, flexible one hidden. Size 14 x 25 mm is a GUESS: measure the real one
- Circlips 3 and 71 put back on their shafts (mate Concentric145 switched on in Left)
- 1 mm height offset fixed: mates Lock4 and Coincident260 switched off, new mate Coincident269 added

## For the workshop
- Centre Yoke Plate - cut file.dxf, and the drawing with 1:1 template: 2 pcs
- Rod drawing: ../Rod grooves/Grooved Rods - Lathe Drawing.pdf (R62 = centre rods)

## Estimated load per motor at lowest position, 110 kg total
Screw force about 1360 N. Centre rod stress about 160 MPa. Moment on each centre SK12 about 27 N.m.
Hand calculation: no friction, equal sharing, rod ends free to rotate.

## Open
Thrust block has no workshop drawing yet. Stroke still about 48 mm. Limit switches. Motor torque and screw lead to confirm
(the model's screw mate is set to 4).

## 28-12-2026, Rev B grooves, covers and lidar mounts
- Rod grooves moved to Rev B positions (R20, R38, R116).
- Outer scissor links moved 1 mm outward; 8 loose middle circlips added (2 per scissor, no groove).
- Covers shown: both hatches, side cover, first plates.
- [L-13] Lidar Mount A1M8 x2 added, lidars seated on them (old lidar mates suppressed, not deleted).
- Adapter board model is a placeholder, 42 x 22 mm: measure the real one.
- Not modelled yet: mount screws, and the holes in the two hatches (positions on page 2 of the mount PDF).
- Not checked: clearance over the full lift travel.

## 28-12-2026 late, lidars moved inside the robot
- New [L-13] Lidar Mount inside robot x2 (2 mm sheet). Replaces the mount on top of the covers.
- Front lidar at X -383, Y -160; rear lidar at X 383, Y 160. Only the head sticks out, about 17 mm.
- Bolted to the inner face of the 3030-12 / 3030-19 rails (2x M6) and the corner posts (1x M6).
- Cover openings D76 cut as an assembly feature in [A-00] ("Lidar head openings D76").
- Zip tie slots for the adapter board, the micro USB plug and its cable.
- Adapter board size is still a guess: measure the real one.
- Backup before this change: _backup_branch_before_lidar_inside_2026-12-28

## 29-12-2026, this version is now the main design
- Folder renamed to "LEVERAGE - Main". All assembly errors and warnings fixed.
- 6901ZZ bearing: outer ring fixed, 10 redundant tangent mates suppressed (the balls were already fixed).
- Caster: two sketches put back on proper planes (same shape), unused broken plane PLANO1 suppressed.
- 2 Scissors + Motor: unused broken Sketch2 suppressed. Right wheel axis reattached to the axle.
- Lock "Chiusura 3B" (was suppressed) removed from [A-00]: its file is from SOLIDWORKS 2026 and cannot open in 2025. The file is still in this folder.
  Old position in [A-00]: 0 0 -1 / 1 0 0 / 0 -1 0, origin -0.18045 0.64598 -0.31954 m.
- Rods are now modelled with the Rev D grooves (1.25 mm), all sizes. Full Rev D lathe drawing is in "Rod lathe drawings".
- Duplicate chassis ([C-01] Chassis-2, exact copy on top of Chassis-1) removed from [A-00], with old suppressed lidar mates Distance6 and Distance8. Model weight of [A-00] was too high by 7.36 kg because of it.
- Four cover parts and the wooden plank had sketch relations tied to the duplicate. Those dead relations were removed; shapes unchanged.
- Old original design and all earlier backups permanently deleted at Ahmed's request.

## 29-12-2026, front wooden plate matched to the Pi carrier board
- [C-02] Wooden Plank, front piece only: two D5 holes on the board's mounting holes, X 384.95 Y 211.76 and X 451.65 Y 174.16. Old D4 hole at X 391.31 Y 208.13 removed.
- Openings cut through the plate under the board's pins and the 4 Pi screws (the board lies flat on the wood).
- The M4 screw at the old hole was replaced by two M4 x 12 screws with washers on top of the board. For the real robot use longer ones (M4 x 16): M4 x 12 only reaches about 3.4 mm into the extrusion.
- Second hole sits on the corner joint of two 3030 profiles: check that a T-nut can grip there.
- Capacitor legs in the model stick out 12 to 15 mm below the board. Trim them.
- Front and rear plates are no longer the same: use "plank_6mm_FRONT_with_PCB_holes_q1.dxf" for the front. The older DXFs are still right for the rear and middle.
- "Orgin point" coordinate system had lost an axis reference. Now set by numbers (180 deg about X), same position and directions as before.

## 29-12-2026, corner lights
- New folder "Corner lights": [E-01] Corner Light (sub-assembly) and its [E-02] parts, STEP, STL, DXF, pictures and CORNER LIGHT NOTE.md.
- 4 identical lights placed in [A-00], one on each angled cover face, 8.3 mm above the middle of the face.
- Side cover Part9: 4 windows 110 x 12 and 8 stud holes D3.0 added ("Corner light 1" to "4"). Cover sheet is 1 mm (confirmed by Ahmed), not the 3 mm in the old README.
- Side cover switched back to visible in [A] LEVERAGE. The hatches are still hidden.
- LED bar size is not measured yet (53 x 10 x 3.2 used). Measure before printing all 4.
- Backup before this change: _backup_before_corner_lights_2026-12-29

## 29-12-2026, corner lights moved to the outside
- At Ahmed's request the lights now bolt onto the outside of the cover and wrap round the bend, one 8-LED bar on each face. Files: "Corner lights\Outside version" ([E-11] assembly, [E-12] parts).
- Replaces the inside lights ([E-01], [E-02]), now in "Corner lights\Old inside version" and no longer used by the robot.
- Side cover Part9: the 4 windows and 8 stud holes are gone. New features "Light 1 to 4 holes": 16 holes D3.4 and 8 holes D7.8. Cut from "Cover flat pattern with light holes.dxf" only.
- Robot length with lights is 968 mm (was 936). Update the navigation footprint.
- Backup before this change: _backup_before_outside_lights_2026-12-29

## 29-12-2026, centre box fixture
- New folder "Centre box fixture": [E-21] assembly, [E-22] parts, cut files, note. A 2 mm bridge holds a 50 mm box at X 0, Y 0, 30 mm clear above the control board.
- [C-02] Wooden Plank, middle piece: 4 holes D4.5 at X +/-15, Y +/-97 ("Centre box bridge holes 4x D4.5"). New DXF "plank_6mm_middle_with_box_bridge_holes_q1.dxf" is in that folder.
- "ALL PLATES - cut file.dxf" there has the lidar holders, yoke plates and bridge together.
- Backup of the changed files: _backup_before_centre_box_2026-12-29
- Changed the same day: tabs, strap and rubber pad removed. Plain bridge 50 wide, box screwed from below with 2 M3 x 8 at 30 spacing. Older DXFs with tabs are out of date. Backup: _backup_before_box_screws_2026-12-29

## 29-12-2026, two DC-DC converters under the robot
- New folder "Voltage converters": [E-30] pair, [E-31] one mount, [E-32] parts, note, pictures. In [A-00] at X 160, on the inner slots of rails 3030-20 and 3030-47. No holes in the frame.
- Converter size 70 x 38 x 31 is from the shop. Measure before cutting.
- "ALL PLATES - cut file.dxf" now also has 2 converter brackets and 2 bands. "2mm sheet - all bent parts.dxf" replaces "2mm sheet - lidar holders and box bridge.dxf".
- Backup: _backup_before_converters_2026-12-29

## 30-12-2026, wiring, battery holders, charging port, white paint
- New folder "Wiring and battery holders": [E-40] to [E-70] assemblies, parts, STLs, decals, cable lengths in "WIRING NOTE.md".
- Batteries and the GX12 charging port are now inside [E-40] and [E-50]. The old loose ones in [A] LEVERAGE were removed.
- Charging port moved from the middle of the battery end to the long side at the Pi side, X -104, 178 mm above the floor. Part9: "Charging port hole D12.2" added, old hole suppressed ("Old charging port hole (not used)").
- [C-02] Wooden Plank: "Battery holder holes 8x D4.5" and "Converter wire hole D16" added. New DXFs in "Wooden plank DXF".
- Side cover, both hatches and the lift table are now white.
- Backup before this change: _backup_before_wiring_2026-12-30

## 30-12-2026, decals and colours in the model
- New display state "Finished robot" in [A] LEVERAGE: white cover, hatches on, solid table, all decals. "Display State-1" is the old working view, unchanged.
- [C-20] Decals added to [A] LEVERAGE at the origin (15 decals). The 3 table decals are in [L-01] Table so they move with the lift. Parts are in "Wiring and battery holders\Decals\parts".
