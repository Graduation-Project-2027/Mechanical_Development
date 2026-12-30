# Wiring and battery holders, 30-12-2026

Directions used here: **battery end** = the end with the two batteries. **Pi end** = the end with the Pi board. **Pi side** = the long side the Pi board is on.

## Files
- `[E-40] Batteries and Holders`, `[E-50] Power Wiring`, `[E-60] Data Wiring`, `[E-70] Light Wiring`: SOLIDWORKS assemblies, all placed in [A] LEVERAGE at the origin. Parts are in `parts`.
- `STL for printing`: all printed parts, already turned the right way up. The number after x is how many to print.
- `Decals`: print and cut PDF, DXF outlines, pictures.
- `Cover flat pattern - lights and charging port.dxf`: cover with the new port hole. Replaces "Cover flat pattern with light holes.dxf".
- In `Wooden plank DXF`: rear plank with the 8 battery holder holes, middle plank with the 16 mm wire hole.

## Cables
Length on the robot is measured along the modelled wire. Cut length includes slack and connectors.

| Cable | On the robot | Cut or buy |
|---|---|---|
| Y cable legs to the batteries, 11 AWG, 2 red + 2 black | 54 to 128 mm | 4 x 15 cm |
| Y cable main run to the hoverboard board, 11 AWG, red + black | 293 and 325 mm | 2 x 40 cm |
| Hoverboard board's own XT60 lead | 70 mm | shorten to about 10 cm |
| Branch down to the converters, 11 AWG, red + black | 61 and 78 mm | 2 x 15 cm |
| Tails, converter on the Pi side, 14 AWG | 43 and 64 mm | 2 x 10 cm |
| Tails, other converter, 14 AWG | 122 and 148 mm | 2 x 20 cm |
| Charging port to hoverboard board, 16 AWG, red + black | 434 and 444 mm | 2 x 50 cm |
| Cat6, hoverboard board to Pi board | 622 mm + plugs | 75 cm |
| USB, far lidar (battery end) to Pi | 914 mm + plugs | 1.2 m |
| USB, near lidar (Pi end) to Pi | 208 mm + plugs | 50 cm |
| Lights A, controller to first light, 3-core | 95 mm | 25 cm |
| Lights B, long side opposite the Pi | 980 mm | 1.1 m |
| Lights C, across the battery end | 417 mm | 55 cm |
| Lights D, long side at the Pi | 992 mm | 1.1 m |

Lights total: about 3 m of 3-core cable. Use 18 AWG for 5 V and ground so the last light is not dim.

## Battery holders
- PETG, 3 mm base, ribs under the battery, 20 mm hook-and-loop strap at two places. 4 x M4x14 button screws each, heads hidden under the battery.
- The high holder is 10 mm taller so the two XT60 plugs pass over each other.
- Openings: the main wires and XT60, and the small second lead at the other end of the battery.
- Fits the modelled battery, 133.1 x 75.1 x 61.8 mm, with 0.8 mm gap all round. **Measure the real battery first.**
- Batteries were moved: in the old place one was 10 mm into the lift motor and both were 6 mm into the wood.

## Lights
- One data line. Order: controller, light at the Pi end opposite the Pi, light at the battery end on that same side, light at the battery end on the Pi side, light at the Pi end on the Pi side.
- Data goes in one end of each light and out the other. Check the arrow on each LED bar before soldering.
- This is not the order in wiring.md (FL, FR, RR, RL). Change either the firmware or the wiring so they match.
- The plug for the future light board is at X 392, Y -186.

## Before power
- Join the batteries only when both are at the same voltage (both fully charged, within about 0.2 V). If not, a large current flows from one to the other.
- Not modelled: the 40 A main fuse, the loop key and the two converter fuses from wiring.md. The main fuse goes on the red wire right after the Y joint, the converter fuses on the branch.
- wiring.md asks for 10 AWG on the main run. 11 AWG was used here at Ahmed's request.
- The converter inputs are drawn at the end that faces the middle of the robot. Check IN and OUT, + and -, on the real converter.
- The Cat6 cable carries 12 V and CAN. Never plug it into a laptop or router.

## Sizes that are guesses
Battery, XT60 lead length, RJ45 jack at the hoverboard board, lidar adapter board, LED bars. The Pi in the CAD is a Pi 4 model; on a Pi 5 the USB and Ethernet ports are swapped, so the USB plugs move by about 2 cm. The slack covers it.
