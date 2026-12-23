**[Assembly&nbsp;guide](hardware/ASSEMBLY.md)** · **[STL&nbsp;parts](hardware/BOM.md#printed-leg-parts)** · [3MF&nbsp;print&nbsp;guide](hardware/3d-print/README.md) · [Bill&nbsp;of&nbsp;materials](hardware/BOM.md) · [CAD](hardware/README.md) · [Build&nbsp;files](#build-files) · [Build&nbsp;history](#build-history)

# Perfect Leg

**Nikolay Tyulkin** &nbsp;·&nbsp; [Instagram](https://www.instagram.com/nikolay_tyulkin/) &nbsp;·&nbsp; [Reddit](https://www.reddit.com/user/Ok_Stress3654/) &nbsp;·&nbsp; [LinkedIn](https://www.linkedin.com/in/nick-tyulkin-a6b486315/)

Perfect Leg is a 3D-printable leg module for robots with any number of legs.
Both the left and right versions have **three degrees of freedom**.
One assembled leg weighs **154 g** and costs about **[US$42 in parts and filament](hardware/BOM.md#cost-per-leg)**.

![Perfect Leg on the test stand, walking in place, squatting and raising one leg to the side](hardware/images/stand-motion.gif)

## A compact cable drive

All three servos sit at the hip. Two Dyneema cords transfer motion from
the hip to the knee, keeping the assembled knee just **16 mm thick**.
You can adjust the tension with both covers in place.

![Assembled Perfect Leg prototype beside CAD views. The hip pitch axis is 83.8 mm from the knee, and the knee is 125 mm from the tip. Thickness is 16 mm at the knee, 14 mm at the ratchet and 10.75 mm along the covered shin.](hardware/images/dimensions.png)

The photo shows the assembled prototype. The dimensions come from the CAD
model with the leg straight. It measures **208.8 mm from the hip pitch axis
to the tip**. The shin is **10.75 mm thick** with its cover on and **14 mm**
at the tensioning ratchet.

## Three degrees of freedom per leg

A separate [FEETECH SCS0009](https://www.seeedstudio.com/Feetech-SCS0009-Servo-p-6535.html)
drives each axis. The dots mark the pivots.

- **Hip roll** moves the whole leg toward or away from the robot’s centerline.
- **Hip pitch** swings the leg forward and back.
- **Knee pitch** bends and straightens the shin. The drive pulley takes up
  one cord as it pays out the other.

![Three views of the same leg, each moving about one marked axis. The first shows hip roll from the front. The other two show hip pitch and knee pitch from the side.](hardware/images/degrees-of-freedom.gif)

The STEP models show all three servos at **zero (511 ticks)**. Each servo
has 300° of nominal travel (±150°). The two hip axes are direct drives.
The knee has about **260° of travel** (roughly ±130° from straight)
before the shin cover meets the hip cover. See the
[calculated limits for each leg](hardware/README.md#joint-travel).

## Adjust cable tension without opening the knee

The [ratchet in the shin](hardware/3d-print/images/drive.png) lets you take
up slack with both covers in place. To check for slack, gently bend and
straighten the knee. Watch the indicator through the hip cover as you
reverse direction. **The indicator and knee should move in sync.** If one
starts moving before the other, the cords are loose.

![Loosening the clamp, turning the tension key and securing the clamp with both covers in place](hardware/assembly/21-service.gif)

With the leg straight, loosen the clamp just enough for the cords to slide.
Turn the ICR-103 key clockwise in small increments, looking from the key
end. The pawl holds the tension while you remove the key and retighten
the clamp. Check the motion again.

[See the full tensioning procedure](hardware/ASSEMBLY.md#maintenance)

## Build files

Plates 1 and 2 make one left leg and one right leg. The optional test stand
holds the pair on a 200 mm MGN12 rail.

All three plates use **45% grid infill**, **tree supports** and **no brim**.
The [print guide](hardware/3d-print/README.md#filament-and-colors) lists
the original Bambu Lab PLA Matte colors and how to use other filaments.

| Format | Files |
| --- | --- |
| 3MF · Legs | [Plate 1](3D%20Printing/Perfect%20leg%20-%20part%201%20%28two%20legs%29.3mf) · [Plate 2](3D%20Printing/Perfect%20leg%20-%20part%202%20%28two%20legs%29.3mf) |
| 3MF · Tools and stand | [Plate 3](3D%20Printing/Perfect%20leg%20-%20part%203%20%28tools%29.3mf) |
| STEP · Legs | [Left leg](STEP%20Files/ICR-000-AS%20-%20Fully%20assembly%20L.step) · [Right leg](STEP%20Files/ICR-000-AS%20-%20Fully%20assembly%20R.step) |
| STEP · Stand and tools | [Test stand](STEP%20Files/ICR-000-AS%20-%20Test%20stand%20assembly.step) · [Assembly tools](STEP%20Files/ICR-000-AS%20-%20Assembly%20tool%20view.step) |
| CSV | [Parts and quantities](hardware/BOM.csv) |

For your first build, print the holding fixture (ICR-102) and tension key
(ICR-103) from plate 3. The base and leg holder are only needed for the stand.

Each leg uses **400 mm of Ø0.35 mm Dyneema** (two 200 mm strands) and one Ø5.5 × 17 mm
compression spring. **Set each SCS0009 to 511 ticks before fitting its horn.**
Keep position hold enabled during fitting if possible.

## Build history

Perfect Leg started with a hand-operated knee. On the test stand, the two
legs can step in place, squat and kick a ball.

![December 2026 build log. Dec 5, manual knee test. Dec 6, servo-driven knee. Dec 7, ratchet tested against a spring. Dec 8, cable tension adjusted on the leg. Dec 11, new housing. Dec 16, two legs on one stand. Dec 17, steps, sideways leg lifts and squats. Dec 23, one leg kicks a ball during final preparations for release.](hardware/images/build-history.gif)

## Licenses

© 2026 Nikolay Tyulkin

| Material | License |
| --- | --- |
| Leg, stand and tool designs (STEP, STL and 3MF) | [CERN-OHL-W-2.0](LICENSES/CERN-OHL-W-2.0.txt) |
| Guides, bills of materials, diagrams, photos, renders and GIFs | [CC BY-SA 4.0](LICENSES/CC-BY-SA-4.0.txt) |

See [LICENSE](LICENSE) for file coverage and third-party materials, and
[NOTICE](NOTICE) for a sample credit.
