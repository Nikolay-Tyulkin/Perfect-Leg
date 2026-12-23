# Bill of materials

[Project](../README.md) · [Assembly](ASSEMBLY.md) · [CAD views](README.md) · [Printing](3d-print/README.md) · [Download CSV](BOM.csv)

A pair uses **six servos, 24 printed parts and 40 heat-set inserts**.
The stand and tools add four printed parts and their own hardware.
The two pawl springs and Dyneema are additional to the STEP components.
Quantities exclude spares. See [cost per leg](#cost-per-leg) for prices
and supplier links for US builders, including [stand hardware](#stand-hardware-prices).

## Purchased parts

The last two columns are additions to the pair. Bearing dimensions are
bore × outside diameter × width.

| Item | Specification | Per leg | Pair | Stand | Tools |
| --- | --- | ---: | ---: | ---: | ---: |
| Pawl compression spring | Ø5.5 × 17 mm, one per ICR-009 | 1 | 2 | – | – |
| Dyneema cord | Ø0.35 mm × 200 mm per strand | 2 | 4 | – | – |
| Servo | [FEETECH SCS0009 at Seeed Studio](https://www.seeedstudio.com/Feetech-SCS0009-Servo-p-6535.html) | 3 | 6 | – | – |
| Round servo horn | Ø18 × 4.1 mm, cycle in CAD | 3 | 6 | – | – |
| Ball bearing | 4668K256, 20 × 27 × 4 mm | 3 | 6 | – | – |
| Shielded bearing | 623ZZ, 3 × 10 × 4 mm | 2 | 4 | – | – |
| M3 washer | Ø6.9 × 0.6 mm | 2 | 4 | – | – |
| Heat-set insert | M3, Ø4.1 × 4.1 mm | 20 | 40 | – | 4 |
| Low-head Phillips screw | M3 × 4 mm, Ø6 × 0.6 mm head | 15 | 30 | – | 4 |
| Low-head Phillips screw | M3 × 8 mm, Ø6 × 0.6 mm head | 1 | 2 | – | – |
| Pan-head screw | M3 × 5 mm, DIN 7985 H | 1 | 2 | – | – |
| Thin hex nut | M3, ISO 4035 | 1 | 2 | 1 | – |
| Servo center screw | M2 × 5 mm | 3 | 6 | – | – |
| Machine screw | M2 × 8 mm | 6 | 12 | – | – |
| Self-tapping screw | Approx. Ø2 × 8 mm | 6 | 12 | – | – |
| Linear guide rail | MGN12, 200 mm | – | – | 1 | – |
| Carriage | MGN12HM | – | – | 1 | – |
| Pan-head screw | M3 × 6 mm, DIN 7985 H | – | – | 8 | – |
| Pan-head screw | M3 × 20 mm, DIN 7985 H | – | – | 1 | – |

Use a compatible controller to command 511 ticks before seating each horn. Keeping position hold enabled during installation is recommended.

### Before ordering

- Check the servo kits for round horns, center screws and mounting screws.
  The table counts these even if they ship with the servos.
- **M2 × 8 machine screws and self-tappers are separate items.** The
  machine screws have a metric thread and flat tip. The pointed screws
  use estimated dimensions in the CAD. Measure one from the kit before
  ordering replacements.
- The M3 × 4 and M3 × 8 Phillips screws have a thin head with a flat
  underside. The head dimensions are the modeled envelope.
- Each leg uses 20 inserts. Add four more for the reusable holding fixture.
- Allow **400 mm of Ø0.35 mm Dyneema per leg** (800 mm per pair).
  Each leg uses two 200 mm strands. Check the [cord routing](ASSEMBLY.md#cord-routing)
  and leave enough for both knots before trimming.

## Cost per leg

**About US$42 per assembled leg** at December 2026 prices. The three
[FEETECH SCS0009 servos from Seeed Studio](https://www.seeedstudio.com/Feetech-SCS0009-Servo-p-6535.html)
cost **$9 each** ($27 per leg). Check the selected warehouse before
ordering. US stock and international shipping charges can vary.

| Part | Used | Supplier | Price | Per leg |
| --- | ---: | --- | ---: | ---: |
| FEETECH SCS0009 | 3 | [Seeed Studio 100067882](https://www.seeedstudio.com/Feetech-SCS0009-Servo-p-6535.html) | $9.00 each | $27.00 |
| Round horn Ø18 × 4.1 mm | 3 | [Seeed Studio](https://www.seeedstudio.com/Feetech-SCS0009-Servo-p-6535.html) | Servo kit | $0.00 |
| Ø2 × 8 self-tapper | 6 | [Seeed Studio](https://www.seeedstudio.com/Feetech-SCS0009-Servo-p-6535.html) | Servo kit | $0.00 |
| M2 × 5 center screw | 3 | [Bolt Depot](https://boltdepot.com/Product-Details?product=17847) | $0.08 each | $0.24 |
| M2 × 8 machine screw | 6 | [Bolt Depot](https://boltdepot.com/Product-Details?product=17849) | $0.08 each | $0.48 |
| 6704ZZ bearing | 3 | [Avid RC](https://www.avidrc.com/product/p/753/20x27x4-Metal) | $2.00 each | $6.00 |
| 623ZZ bearing | 2 | [Avid RC](https://www.avidrc.com/product/p/358/3x10x4-Metal) | $1.00 each | $2.00 |
| Pawl spring | 1 | [Kaidomain](https://kaidomain.com/Flashlight-DIY-and-Tools/S031220-5_5mm-D-x-17mm-H-Phosphor-Bronze-Spring-5pcs?limit=100&order=ASC&sort=rating) | $1.99 / 5 | $0.40 |
| Dyneema Ø0.35 mm | 0.40 m | [SpiderWire](https://www.spiderwire.com/products/stealth-translucent-filler-spool) | $15.99 / 114 m | $0.06 |
| M3 heat-set insert† | 20 | [DigiKey](https://www.digikey.com/en/products/detail/adafruit-industries-llc/4255/10244656) | $5.95 / 50 | $2.38 |
| M3 × 4 low head† | 15 | [Electronic Goldmine](https://theelectronicgoldmine.com/collections/all/products/g23802) | $4.95 / 50 | $1.49 |
| M3 × 8 low head† | 1 | [TechSpare Warehouse](https://techsparewarehouse.com/pages/screw-sizes/m3x8mm) | $5.00 / 50 | $0.10 |
| M3 × 5 pan head | 1 | [Bolt Depot](https://boltdepot.com/Product-Details?product=17865) | $0.08 each | $0.08 |
| M3 washer† | 2 | [Bolt Depot](https://boltdepot.com/Product-Details?product=4524) | $0.05 each | $0.10 |
| M3 thin hex nut | 1 | [Bolt Depot](https://boltdepot.com/Product-Details?product=18060) | $0.07 each | $0.07 |
| Bambu Lab PLA Matte | 88.34 g | [3D Universe](https://shop3duniverse.com/products/bambu-lab-pla-matte-1-75mm-1kg) | $22.99 / kg | $2.03 |
| **Total** | | | | **$42.43** |

The total adds the rounded line items. Buying whole packs costs about
**$93 with one spool** or **$116 with two** before shipping, duties, tax
and store minimums. Electronic Goldmine has a $15 minimum order.

**† Check fit before ordering.** These prices cover similar hardware.
Use the [specified dimensions](#purchased-parts) to check alternatives.

- Bolt Depot #4524 is Ø7 mm and 0.45–0.55 mm thick. Check the washer
  clearance at the knee pivot and under the cord clamp.
- [Adafruit 4255](https://www.adafruit.com/product/4255) inserts measure
  Ø4.2 × 4.0 mm. Test the fit on a spare print before installing a set.
- G23802 has a Ø5.15 × 0.5 mm head. Verify seating and clearance for
  both lengths. For M3 × 8, select the wafer head with a flat underside.

### What the estimate includes

- **Servo kits.** Seeed lists three horns and three screws per servo.
  The estimate assumes one round 20T horn and two pointed screws fit.
  Check the kit before ordering. The M2 × 5 center screws are priced separately.
- **Cord and spring.** Select SpiderWire Stealth Translucent 50 lb / 125 yd.
  The budget uses the upper end of the listed price range. Check spring
  S031220 for pawl return force and compressed height.
- **Filament.** Creality Print 7.3.2 estimated 85.57 g for plate 1 and
  91.11 g for plate 2, including supports and the wipe tower. Half the
  pair uses 88.34 g at the saved PLA density. The cost uses the PLA
  Matte spool price. Changing the profile or colors can change the total.
- **Scope.** The estimate excludes plate 3, tools, the stand, controller,
  power supply, labor and electricity. Some items ship from abroad.
  Check delivery to your ZIP code with [Kaidomain](https://kaidomain.com/delivery)
  and [Harfington](https://www.harfington.com/pages/shipping-delivery).

### Stand hardware prices

The rail kit includes two carriages. Use one and check its mounting
pattern against the stand STEP. Add one M3 thin nut from the table
above ($0.07) for a total of **$17.75** before printing the stand.

| Part | Used | Supplier | Price | Per stand |
| --- | ---: | --- | ---: | ---: |
| MGN12 rail, 200 mm | 1 | [Harfington](https://www.harfington.com/products/p-1738159) | $16.95 / kit | $16.95 |
| MGN12HM carriage | 1 | [Harfington](https://www.harfington.com/products/p-1738159) | Rail kit | $0.00 |
| M3 × 6 pan head | 8 | [Bolt Depot](https://boltdepot.com/Product-Details?product=17866) | $0.08 each | $0.64 |
| M3 × 20 pan head | 1 | [Bolt Depot](https://boltdepot.com/Product-Details?product=17872) | $0.09 each | $0.09 |

## Printed leg parts

![All 15 leg meshes in the CAD colors, labeled with quantities for a pair](3d-print/images/leg-parts.png)

The pictures identify parts at different scales. Select an ID below to open
its STL. Plate numbers refer to the [3MF projects](3d-print/README.md).

| STL | Part | Left | Right | Pair | Plate |
| --- | --- | ---: | ---: | ---: | ---: |
| [ICR-001 L](../STL%20Files/ICR-001-3D%20-%20Hip%20L.stl) | Hip | 1 | – | 1 | 1 |
| [ICR-001 R](../STL%20Files/ICR-001-3D%20-%20Hip%20R.stl) | Hip | – | 1 | 1 | 1 |
| [ICR-003](../STL%20Files/ICR-003-3D%20-%20Shin.stl) | Shin | 1 | 1 | 2 | 1 |
| [ICR-004](../STL%20Files/ICR-004-3D%20-%20Motor%20tandon%20cycle.stl) | Motor pulley | 1 | 1 | 2 | 1 |
| [ICR-007](../STL%20Files/ICR-007-3D%20-%20Hip%20joint.stl) | Hip joint | 2 | 2 | 4 | 2 |
| [ICR-008](../STL%20Files/ICR-008-3D%20-%20Ratchet%20circle.stl) | Ratchet wheel | 1 | 1 | 2 | 1 |
| [ICR-009](../STL%20Files/ICR-009-3D%20-%20Ratchet%20dog.stl) | Ratchet pawl | 1 | 1 | 2 | 1 |
| [ICR-010](../STL%20Files/ICR-010-3D%20Shin%20case.stl) | Shin cover | 1 | 1 | 2 | 2 |
| [ICR-011 L](../STL%20Files/ICR-011-3D%20-%20Hip%20case%20L.stl) | Hip cover | 1 | – | 1 | 2 |
| [ICR-011 R](../STL%20Files/ICR-011-3D%20-%20Hip%20case%20R.stl) | Hip cover | – | 1 | 1 | 2 |
| [ICR-012](../STL%20Files/ICR-012-3D%20-%20Hip%20rotate%20indicator.stl) | Hip rotation indicator | 1 | 1 | 2 | 1 |
| [ICR-013 L](../STL%20Files/ICR-013-3D%20-%20Thurl%20joint%20L.stl) | Upper joint (Thurl joint) | 1 | – | 1 | 2 |
| [ICR-013 R](../STL%20Files/ICR-013-3D%20-%20Thurl%20joint%20R.stl) | Upper joint (Thurl joint) | – | 1 | 1 | 2 |
| [ICR-014 R](../STL%20Files/ICR-014-3D%20-%20Thurl%20R.stl) | Upper housing (Thurl) | – | 1 | 1 | 2 |
| [ICR-015 L](../STL%20Files/ICR-015-3D%20-%20Thurl%20L.stl) | Upper housing (Thurl) | 1 | – | 1 | 2 |

Plates 1 and 2 contain 12 pieces each, including all four ICR-007 discs
on [plate 2](3d-print/README.md#plate-2).

## Test stand and tools

![Stand and tool parts ICR-100 through ICR-103 at individual scales](3d-print/images/fixtures.png)

[Plate 3](3d-print/README.md#plate-3) contains all four parts.
The stand STEP includes both legs and the tool view includes part of one
leg. Count the legs only once.

| STL | Part | Set | Quantity |
| --- | --- | --- | ---: |
| [ICR-100](../STL%20Files/ICR-100-3D%20-%20Tets%20stand%20base.stl) | Test stand base | Stand | 1 |
| [ICR-101](../STL%20Files/ICR-101-3D%20-%20Leg%20holder.stl) | Leg holder | Stand | 1 |
| [ICR-102](../STL%20Files/ICR-102-3D%20-%20Assembling%20tool.stl) | Holding fixture | Tools | 1 |
| [ICR-103](../STL%20Files/ICR-103-3D%20-%20Tension%20tool.stl) | Tension tool | Tools | 1 |
