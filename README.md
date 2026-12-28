# Mini Vapor Brushless

A tiny indoor RC plane with a 3D printed and carbon rod frame, covered with thin film.

![Finished Mini Vapor held in a hand](docs/images/photo-plane.webp)

**[Build instructions](docs/BUILD.md)** · **[Assembly video](docs/mini-vapor-assembly.mp4)** (4 minutes, no sound)

[![Assembly video](docs/images/assembly-video.png)](docs/mini-vapor-assembly.mp4)

## Quick start

1. Print [Mini Vapor Brushless Print Plate.3mf](print-plate/Mini%20Vapor%20Brushless%20Print%20Plate.3mf). It holds the parts and jigs in print orientation (36 pieces, 137 × 81 mm). It has only one ESC holder, so also print [ESC Holder.stl](stl/plane-parts/ESC%20Holder.stl) once more for the receiver.
2. Cut the carbon rods with a cutter knife in the printed rod cutter.
3. Follow the [build instructions](docs/BUILD.md).

![Print plate with all parts and jigs](docs/images/print-plate.png)

## Printing

- **Nozzle:** 0.2 or 0.25 mm. This is required, the parts are too fine for a 0.4 mm nozzle.
- **Material:** the original was printed in ABS-GF. Other filaments are untested.
- **Aft landing gear:** it has very little bed contact, so a brim may help.
- The combined plate in this repo has not been test printed yet.

If you print single STL files, note the quantity in the file name, such as `(print 2)`.

## Landing gear options

- **With M1.4 heat-set inserts:** the standard front wing mount on the print plate
- **Without inserts:** print the front wing mount from `stl/options` instead, the screws go straight into the plastic
- **No landing gear:** print the rear wing mount twice and use one at the front

See [Choose the front wing mount](docs/BUILD.md#choose-the-front-wing-mount) for details.

## Parts used

- 0702 23000 kV motor
- HQ 2 inch Ultralight prop
- 70 to 200 mAh battery, held on with 1 small, thin elastic hair tie
- 2 Spektrum servos, 1.5 g each
- 3-channel receiver and ESC
- Carbon rods: see the [cutting list](docs/BUILD.md#carbon-rods)
- 2 M1.4 heat-set inserts and 2 M1.4 screws for the landing gear, or one of the [options without inserts](docs/BUILD.md#choose-the-front-wing-mount)
- Thin cling film or another thin, flexible plastic film for the covering
- Spray glue for the covering (3M Super 77 or similar), glue for the frame, and small screws

## Folders

| Folder | Contents |
|---|---|
| `print-plate` | 3MF with all parts and jigs, ready to slice |
| `stl/plane-parts` | One STL for each plane part |
| `stl/options` | Front wing mount without heat-set inserts |
| `stl/build-jigs` | Rod cutter, spacers and elevator jigs |
| `step` | STEP files of the assembly and of all parts, for any CAD program |
| `cad` | Parametric SolidCraft files. Keep the `parts` folder next to the two main files. |
| `docs` | Build instructions and pictures |

The size of the plane can be changed with different carbon rod lengths.

## License

Mini Vapor Brushless by [Faebuuuu](https://github.com/Faebuuuu) is licensed under [CC BY-NC-SA 4.0](https://creativecommons.org/licenses/by-nc-sa/4.0/). You may share and adapt the files if you give credit, don't use them commercially, and share your changes under the same license. The full text is in [LICENSE](LICENSE).
