# Stage 1 bill of materials: base plate + Y axis

This covers one generic linear axis, bolted to its base plate, on an imperial steel breadboard (1/4-20 holes on a 1" grid). Assembly and tests are in [BUILD_STAGES.md](BUILD_STAGES.md#stage-1-base-plate--y-axis-the-generic-module).

Prices were seen online on 2026-11-30 and will drift. Links marked *search* go to a search page, not a vetted listing: check the seller, the reviews and the specs before buying.

## Printed parts (`stl/stage1_Y_axis_and_base/`)

| # | Part | Qty | Approx. size (mm) | Notes |
|---|---|---|---|---|
| 1a | BasePlate | 1 | 110 × 140 × 10 | Prints flat. The largest part |
| 1b | AxisBase | 1 | 116 × 58 × 36 | Prints on its bottom face |
| 1c | CarriagePlate | 1 | 44 × 36 × 8 | Prints flat |
| 1d / 1e | MicSleeve | 1 | Ø12 × 16 | 1e for a 10 mm stem (Mitutoyo 150-801), 1d for a 9.5 mm stem. None for a 12 mm stem. Print two; they're tiny |

- **Filament:** PETG, about 200–250 g for stage 1 at the recommended settings: 5–6 perimeters, 40–60 % gyroid infill, 0.2 mm layers.
- **Holes:** they are drawn at tap-drill size (M3 Ø2.5, M4 Ø3.3), so tap them or use thread-forming screws.

## Bought parts

| Item | Qty | Spec | Example sources | Approx. cost |
|---|---|---|---|---|
| **Linear rail + carriage** | 1 | MGN9 rail **100 mm** with one **MGN9H** (long) block. Ask for Z0 or Z1 preload and avoid "ZF". Check on arrival that the holes are 10 mm from each end on a 20 mm pitch | Clone kits: [RobotShop (3D Printing Canada) MGN9H](https://ca.robotshop.com/products/3d-printing-canada-usa-mgn9h-linear-guide-block); eBay or AliExpress (*search* "MGN9H 100mm"); [Fruugo listing](https://www.fruugo.us/mgn9-100mm-linear-rail-with-mgn9h-block-precision-smooth-motion-cnc-3d-printer-guide/p-458471763). Better-quality clone: [LDO MGN9H via Printed Solid](https://www.printedsolid.com/products/ldo-linear-rail-mgn9h-linear-rail-with-carriage-400mm-350mm-300mm-lengths), but only in 300–400 mm lengths, which would need cutting | $10–25 for clones |
| **Micrometer head** | 1 | **0–25 mm travel** (the axis travel is set by the head), 0.5 mm per turn, 10 µm divisions, plain stem of 9.5, 10 or 12 mm | **Recommended:** Mitutoyo **150-801**: 10 mm stem (use sleeve 1e), spherical tip, ±2 µm ([Penn Tool](https://www.penntoolco.com/mitutoyo-micrometer-head-medium-sized-standard-0-25mm-150-801); confirm stock). **Cheap:** AliExpress *search* "micrometer head 0-25mm". Buy only one with a plain stem of 9.5, 10 or 12 mm, and measure it on arrival | about $89 Mitutoyo; cheap ones vary |
| **Contact pad** | 1 | For a **spherical-tip** head (150-801): a Ø4 mm hardened dowel pin with a flat end, cut short. For a **flat-tip** head (many cheap ones): a Ø4 mm chrome-steel ball | [McMaster-Carr dowel pins](https://www.mcmaster.com/products/dowel-pins/), [McMaster-Carr balls](https://www.mcmaster.com/products/balls/); or *search* "4mm bearing balls" | < $10 a pack |
| **Spring guide rod** | 1 | Ø3 × 50 mm hardened dowel pin | [McMaster-Carr dowel pins](https://www.mcmaster.com/products/dowel-pins/), Misumi | < $10 a pack |
| **Return spring** | 1–2 | Compression spring, bore ≥ 3.3 mm, outside diameter ≤ 6.5 mm, free length about 50 mm, **solid (fully compressed) length ≤ 10 mm**, because it is squeezed to about 13 mm at full 25 mm travel. Rate about 0.2–0.5 N/mm. It's worth having a couple of rates to try | [McMaster-Carr compression springs](https://www.mcmaster.com/products/compression-springs/) (filter by these numbers), or a hardware-store assortment | $5–15 |
| **M3 × 10 socket cap screw** | 4 | Rail to base | Any hardware supplier, e.g. [Bolt Depot](https://www.boltdepot.com/), McMaster-Carr | — |
| **M3 × 8 socket cap screw** | 4 (+4 × M3×6 spare) | Carriage plate to block. Use M3×6 if the M3×8 bottoms out in the block | same | — |
| **M3 × 25 socket cap screw** | 1 | Micrometer pinch clamp | same | — |
| **M4 × 14 socket cap screw** | 4 | Axis base to base plate | same | — |
| **1/4-20 × 3/4" socket cap screw + flat washers** | 4 + 4 | Base plate to breadboard | [Thorlabs/Newport SH25S075](https://www.newport.com/p/SH25S075) (25 pack, about $10.90), [Edmund 1/4-20 × 3/4" SHCS](https://www.edmundoptics.com/p/frac14-20-x-frac34quot-shcs-50pack/11951/), or a hardware store | about $11 |
| **Taps** | 1 each | M3×0.5 and M4×0.7 hand taps with a holder | Hardware store, McMaster-Carr | about $15 |

**Bought parts total for stage 1: about $125–155** with the Mitutoyo 150-801 and a clone rail. A cheap 0–25 mm head brings it to roughly $60–80. That excludes tools you already own.

## Tools for testing (if you don't have them)

- **Dial or digital indicator** reading to 1–2 µm, on a magnetic base. Your steel breadboard holds the base.
- **Weights** of about 10 g and 100 g, and some thread, for the stiffness tests.
- **For later stages:** a 1–1.5 % agarose bead for the dummy-impalement test.

## For stages 2–4 (for planning, not needed yet)

- **Stage 2** (insert/retract): a second rail kit, pad, rod and spring. **Mitutoyo 150-801** (0–25 mm, 10 mm stem, spherical tip, about $89 at [Penn Tool](https://www.penntoolco.com/mitutoyo-micrometer-head-medium-sized-standard-0-25mm-150-801)). M4 × 10 and M4 × 25 screws.
- **Stage 3** (Z): a third rail kit, pad and rod, a stiffer spring, and a 0–25 mm micrometer head (150-801). M4 × 10 and M4 × 14 screws.
- **Stage 4** (tilt): 8 × M4 × 10 and 1 × M4 × 12 screws.
