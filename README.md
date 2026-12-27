# Mini Vapor Brushless

A tiny indoor RC plane with a 3D printed and carbon rod frame, covered with thin film.

![Finished Mini Vapor held in a hand](docs/images/photo-plane.webp)

**[Build instructions](docs/BUILD.md)**

## Quick start

1. Print [Mini Vapor Brushless Print Plate.3mf](print-plate/Mini%20Vapor%20Brushless%20Print%20Plate.3mf). It holds every part and jig in print orientation (36 pieces, 137 × 81 mm).
2. Cut the carbon rods with the printed rod cutter.
3. Follow the [build instructions](docs/BUILD.md).

![Print plate with all parts and jigs](docs/images/print-plate.png)

## Printing

- **Nozzle:** 0.2 or 0.25 mm. This is required, the parts are too fine for a 0.4 mm nozzle.
- **Material:** the original was printed in ABS-GF. Other filaments are untested.
- **Aft landing gear:** it has very little bed contact, so a brim may help.
- The combined plate in this repo has not been test printed yet.

If you print single STL files, note the quantity in the file name, such as `(print 2)`.

## Parts used

- 0702 23000 kV motor
- HQ 2 inch Ultralight prop
- 70 to 200 mAh battery
- 2 Spektrum servos, 1.5 g each
- 3-channel receiver and ESC
- Carbon rods: see the [cutting list](docs/BUILD.md#carbon-rods)
- Thin covering film, glue and small screws

## Folders

| Folder | Contents |
|---|---|
| `print-plate` | 3MF with all parts and jigs, ready to slice |
| `stl/plane-parts` | One STL for each plane part |
| `stl/build-jigs` | Rod cutter, spacers and elevator jigs |
| `step` | STEP files of the assembly and of all parts, for any CAD program |
| `cad` | Parametric SolidCraft files. Keep the `parts` folder next to the two main files. |
| `docs` | Build instructions and pictures |

The size of the plane can be changed with different carbon rod lengths.
