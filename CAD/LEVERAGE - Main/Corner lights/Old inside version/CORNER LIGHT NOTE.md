# Corner lights, 29-12-2026

One light on each of the 4 angled cover faces. All 4 are identical.

## Final sizes (mm)
- Window in the cover: 110 x 12, round ends, with two 3.0 holes 122 apart.
- Window centre: 51.7 below the top edge of the face, 8.3 above the middle of the face.
- Diffuser: 2 thick, 1.5 proud of the sheet, 1 mm rounded edge.
- Light depth inside the robot: 17.2. Holder: 134 x 25.
- Gap from LEDs to diffuser: 10. Works from 8 to 15.
- LEDs: 16 in line, 6.6 apart on a bar, 6.8 across the joint.

## Changing sizes
Open the part, Equations, change the value. BAR_L, BAR_W and PCB_T must match in the Frame, LED Tray and LED Bar.
GAP only needs changing in the Frame.

## Parts for all 4 lights
| Item | Qty |
|---|---|
| WS2812 bar, 8 LEDs | 8 |
| Frame, LED tray, diffuser (printed) | 4 of each |
| Flush self-clinching stud M3 x 8 (PEM FHS-M3-8 or same) | 8 |
| M3 nut | 8 |
| M3 x 8 socket head screw | 16 |
| M3 heat-set insert, 5 long, for a 4.0 hole | 16 |
| Small zip tie, 2.5 wide | 8 |

## Printing
STL files are already turned the right way up. No supports.
- Diffuser: white or natural PETG, solid.
- Frame: white PETG, at least 4 walls, so no light gets through.
- LED tray: black PETG or ASA.
Print ONE set first and test it with real bars before printing the rest.

## Order of assembly
1. The shop cuts the cover, presses in the 8 studs, then bends it.
2. Put the diffuser in the window, frame over it, tighten the 2 nuts.
3. Solder the bars: 3 wires in, short link in the middle, 3 wires out. Lay them in the tray, wires out of the back, zip tie.
4. Screw the tray on with 4 screws from inside.
Fit the frames before the lidar mounts and the lock brackets: the nuts are hard to reach after that.

## Guessed, must be measured on the real bar
Length 53, width 10, board 1.6, LED height 1.6, LED spacing 6.6, LEDs 1.15 off the board centre line, holes 3.0 at 26.
53 x 10 x 3.2 is what shops list for this type of bar. The LED spacing and offset are read from the shop photo.
The tray holds a bar up to 53.3 long. Some copies are 54 to 56: then change BAR_L.
Holes are not used. The bars are clamped by their edges.

## Checked in the model
- No errors in 177 files. No clash. At least 2 mm free around every light.
- Lidar beam is about 52 mm above the light.
- Lights stay inside the robot's widest points.
- Lift: closest link is about 50 mm behind the lights now. Even with the arms fully flat, about 25 mm stays free (hand estimate, the lift was not moved in the model).

## Watch out
- The cover flat pattern is one piece, 2686 x 182 mm. Ask the shop if they have sheet that long.
- 16 LEDs on full white can draw about 1 A, 5 W per corner. Limit the brightness in code or size the 5 V supply for it.
- In the DXF, bend lines are on the layer BEND. Only the layer CUT is to be cut.
