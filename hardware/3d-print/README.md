# 3D printing

[Project](../../README.md) · [Assembly](../ASSEMBLY.md) · [CAD views](../README.md) · [STL list and quantities](../BOM.md#printed-leg-parts)

## Filament and colors

The original Perfect Leg was printed in **Bambu Lab PLA Matte**. You can
use a different material or print everything in one color.

| [STEP color](../README.md#colors-in-the-step-files) | Original Bambu Lab filament | Color ID | Examples |
| --- | --- | --- | --- |
| Brown | PLA Matte Dark Brown | 11801 | Hip and shin covers |
| Beige | PLA Matte Tan (light brown) | 11800 | Hip and shin |

## Saved print profile

Open each 3MF **as a project** in Creality Print to keep the part orientations
and print settings. All three projects use the same print profile.

| Setting | Saved value |
| --- | --- |
| Infill | **45% grid** |
| Supports | **Automatic tree**, 30° threshold |
| Brim | **Off** |
| Printer | Creality Hi, 260 × 260 × 300 mm |
| Nozzle | 0.4 mm |
| First layer / subsequent layers | 0.20 mm / 0.12 mm |
| Walls | 2 loops |
| Top / bottom | 5 layers each |

The 3MF files were saved in Creality Print 7.3.2.6412 with an orange
CR-PLA preset (220 °C nozzle, 60 °C bed). Before slicing, select your
printer, build plate and the profile for the filament you are using.
Check that the infill, supports and brim still match the table.

## Print projects

| Project | Saved pieces | Print target |
| --- | ---: | --- |
| [Plate 1](../../3D%20Printing/Perfect%20leg%20-%20part%201%20%28two%20legs%29.3mf) | 12 | One set for two legs |
| [Plate 2](../../3D%20Printing/Perfect%20leg%20-%20part%202%20%28two%20legs%29.3mf) | 12 | One set for two legs |
| [Plate 3](../../3D%20Printing/Perfect%20leg%20-%20part%203%20%28tools%29.3mf) | 4 | One stand and one tool set |

The diagrams show the saved object positions and orientations, viewed from
the front of the bed. The grid spacing is 10 mm. Supports and the wipe
tower appear in the slicer preview.

## Plate 1

[Open part 1 · 3MF](../../3D%20Printing/Perfect%20leg%20-%20part%201%20%28two%20legs%29.3mf)

![Plate 1 with the two hips on the left, two shins and the smaller ratchet parts](images/plate1.png)

One left and one right hip (001), plus two each of the shin (003),
pulley (004), ratchet wheel (008), pawl (009) and indicator (012).

The two indicators have painted faces. For a single-color print, assign
those faces to the main filament. If the mark is hard to see, add a
contrasting line after printing for the [knee motion check](../ASSEMBLY.md#20--check-the-finished-leg).
For multiple colors, the wipe tower sits behind the shins, to the right of
the left hip, at X = 200 mm and Y = 189 mm with 90° rotation. If you change
the printer or purge settings, check the tower footprint after slicing.

## Plate 2

[Open part 2 · 3MF](../../3D%20Printing/Perfect%20leg%20-%20part%202%20%28two%20legs%29.3mf) · [Hip joint · STL](../../STL%20Files/ICR-007-3D%20-%20Hip%20joint.stl)

![Plate 2 with four round hip joints, upper housings, brackets and covers](images/plate2.png)

The four round discs are **ICR-007**. Each leg uses two. Plates 1 and 2
together supply all 24 printed pieces for a pair of legs.

The other eight pieces are two shin covers (010), two hip covers (011 L/R),
two upper joints (013 L/R) and two housings (014 R and 015 L).

## Plate 3

[Open part 3 · 3MF](../../3D%20Printing/Perfect%20leg%20-%20part%203%20%28tools%29.3mf)

![Plate 3 with the long holding fixture at the back, the leg holder at left, the stand base at right and a small tension tool](images/plate3.png)

Print the holding fixture (102) and tension key (103) for
[assembly](../ASSEMBLY.md). The base (100) and leg holder (101) are
only needed for the test stand.

## Printing individual parts

Use millimeters when importing the [STLs](../../STL%20Files/).
The STL files store the meshes without the plate transforms. For a reprint,
you can open the matching project and remove the other parts from a copy.
This keeps the orientation of the selected part, including the angled
ICR-013 joints and the side-lying ICR-009 pawl.
