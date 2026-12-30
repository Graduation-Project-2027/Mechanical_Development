# Outside corner lights, 29-12-2026

One light wraps round the bend at each of the 4 corners: one 8-LED bar on the slanted face, one on the flat front/back face. All 4 are identical. They bolt on from inside, so no screws are visible.

## Sizes (mm)
- Body 29 high, 70 long on each face, 15.8 out from the sheet.
- Centre is 60 below the top edge of the cover face (middle of the face).
- LED face to white strip: 8.
- Holes per corner: 4 x 3.4 for M3 screws, 2 x 7.8 for wires.
- The flat faces now carry the lights, so the robot is 968 long instead of 936 (about 16 more at each end). Same width. Update the robot footprint in the navigation settings.

## Parts for all 4 lights
| Item | Qty |
|---|---|
| WS2812 bar, 8 LEDs | 8 |
| Body, white strip, base (printed) | 4 of each |
| M3 x 10 button head screw | 16 |
| M3 heat-set insert, 5 long, for a 4.0 hole | 16 |

## Printing
STL files stand on their long edge. Use supports for the body and the strip.
- Body: black PETG or ASA. Strip: white or natural PETG. Base: any PETG.
Print ONE set first and test it with real bars.

## Assembly
1. Melt the 4 inserts into the back of the body.
2. Drop the strip into the body from behind.
3. Solder the two bars together with a short flexible link at the bend. Lay them in the base, wires out through the hole.
4. Close base and body, hold on the cover, put 4 screws in from inside. Use a short L hex key: free space behind the nearest screw is about 24.
Easiest before the cover goes on the robot. To change a bar, undo the 4 screws.

## Guessed, measure the real bar first
Length 53, width 10, board 1.6, LED height 1.6, LED spacing 6.6, LEDs 1.15 off the board centre line.
To change: open the part, Equations. BAR_L, BAR_W, PCB_T, LED_H and LED_OFFSET must match in Body, White Strip, Base and LED Bars.

## Checked in the model
No errors in 176 files. No clash with the frame or anything else, at least 2 mm free. Lidar beam is about 52 above the lights. The strip is squeezed 0.1 on purpose to hold it still.
Not checked: strength in a crash. The lights are now the first thing to touch a wall.
