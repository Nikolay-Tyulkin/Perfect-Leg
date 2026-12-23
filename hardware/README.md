# Perfect Leg hardware

[Project](../README.md) · [Assembly](ASSEMBLY.md) · [Bill of materials](BOM.md) · [Print guide](3d-print/README.md)

## Leg models

| [Left leg · STEP](../STEP%20Files/ICR-000-AS%20-%20Fully%20assembly%20L.step) | [Right leg · STEP](../STEP%20Files/ICR-000-AS%20-%20Fully%20assembly%20R.step) |
| :---: | :---: |
| ![Left leg](3d-print/images/left.png) | ![Right leg](3d-print/images/right.png) |

**Servo zero.** Both leg STEP assemblies show all three axes at zero.
Set all three SCS0009 servos to **511 ticks** before
fitting their respective horns. Keep position hold enabled if possible
until the center screws are secure. Align the pulley and hip triangles
and keep each joint disc’s two reference bars horizontal in its zero view.

Each leg has three servos and 12 printed parts.
[View both legs side by side](3d-print/images/parallel.png).

The hip, hip cover, upper joint bracket and upper servo housing differ
between sides. Use housing ICR-015 on the left and ICR-014 on the right.
The [STL index](BOM.md#printed-leg-parts) links to each variant.

### Joint travel

One assembled leg weighs **154 g**. All three [SCS0009 servos](https://www.feetechrc.com/Data/feetechrc/upload/file/20201231/6374501159851026569964966.pdf#page=5)
have 300° of nominal shaft travel, about 150° either side of the STEP pose.
Hip roll and hip pitch are direct drives. At the knee, the shin cover
(ICR-010) touches the hip cover (ICR-011) before the full sweep.

| Knee travel from straight | Clockwise | Counterclockwise | Total |
| --- | ---: | ---: | ---: |
| Left leg | 129.0° | 130.9° | 259.9° |
| Right leg | 129.9° | 129.9° | 259.9° |

View each leg from the slotted end of the ratchet. The angles describe
the **shin relative to the hip**. Each value is rounded independently.
To find first contact, we rotated the shin assembly about the knee pin
in each STEP model and checked where the two covers first intersect.
The left shin cover sits about 0.29 mm off the centerline in the model,
which accounts for the small difference between directions.

Keep commanded motion inside these contact angles. Check the actual
clearance on your build, including the servo leads and any robot frame.

### Colors in the STEP files

| CAD color | Parts |
| --- | --- |
| Beige | Hip, shin, pulley, hip joints and indicator body |
| Brown | Covers, upper joints, upper housings, indicator mark and stand |
| Gold | Ratchet wheel |
| Blue | Ratchet pawl and holding fixture |
| White | Round servo horns |
| Dark brown | ICR-103 tension key |

These colors come from Fusion. For the Bambu Lab PLA Matte colors used on
the original build, see [Filament and colors](3d-print/README.md#filament-and-colors).

## Test stand

[Open the test stand STEP](../STEP%20Files/ICR-000-AS%20-%20Test%20stand%20assembly.step)

The stand model includes the left and right legs, their common holder,
the base and an MGN12 guide. For the stand alone, use the
[additional hardware list](BOM.md#test-stand-and-tools).

<p align="center">
  <img src="3d-print/images/stand.png" width="520" alt="Both legs on the vertical linear guide and base">
</p>

## Tooling

[Open the tool view STEP](../STEP%20Files/ICR-000-AS%20-%20Assembly%20tool%20view.step)

![Blue holding fixture and brown tension tool with the shin exposed](3d-print/images/tool.png)

This model shows a partial left leg with the blue ICR-102 fixture and brown
ICR-103 tension tool. Both tools share [plate 3](3d-print/README.md#plate-3)
with the base and holder.

## CAD import notes

- For mass calculations, use the measured **154 g** per assembled leg.
  The STEP exports assign steel to printed parts, so a CAD mass estimate
  using the imported densities will be incorrect.
- Some STEP readers show the source bodies for the mirrored left-side
  parts. If a spare right-hand housing or bracket appears away from the
  leg, check the children of ICR-013 L and ICR-015 L. The renders show
  the mirrored parts only.
- Each leg has 20 heat-set inserts. The tool view also contains the
  fixture’s four inserts.
- The tool view omits part of the leg. Its render hides loose hardware
  from the missing housing. The [assembly guide](ASSEMBLY.md) adds the
  Ø0.35 mm Dyneema runs and the Ø5.5 × 17 mm pawl spring to the rigid CAD parts.
