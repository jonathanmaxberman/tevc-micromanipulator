# Bill of materials

**Plan:** build a right-hand and a left-hand unit. Their parts are identical; only the tilt setting differs.

**Ordering approach:**
- **Order 1 (now):** every cheap part for **both units through all four stages**, plus spares, to pay shipping once.
- **Order 1 also includes** the expensive parts for **stage 1 only**: one rail and one micrometer head.
- **Order 2 (after stage 1 passes):** the remaining rails and micrometer heads, bought once the module design and your chosen supplier have proved out.

Prices were seen online on 2026-11-30 and will drift. Links marked *search* go to a search page, not a vetted listing: check the seller, reviews and specs.

---

## Order 1: buy now

### Hardware for 2 complete units, with spares

"Per unit" counts every screw in stages 1–4, from [BUILD_STAGES.md](BUILD_STAGES.md). "Buy at least" is 2 units plus about 25 %, rounded up to a common pack size. Socket-head cap screws in steel or stainless are fine.

| Item | Where it's used | Per unit | 2 units | **Buy at least** |
|---|---|---|---|---|
| M3 × 10 socket cap screw | Rail to axis base: 4 per axis × 3 axes | 12 | 24 | **30** |
| M3 × 8 socket cap screw | Carriage plate to rail block: 4 × 3 | 12 | 24 | **30** |
| M3 × 6 socket cap screw | Backup, in case M3 × 8 bottoms out in the clone block | (12) | (24) | **25** |
| M3 × 25 socket cap screw | Micrometer pinch clamp: 1 × 3 | 3 | 6 | **10** |
| M4 × 10 socket cap screw | Holder clamp 4, Z-bracket foot 4, pivot block 4, axial base to pivot hub 4 | 16 | 32 | **40** |
| M4 × 14 socket cap screw | Y base to base plate 4, Z base to Z-bracket wall 4 | 8 | 16 | **20** |
| M4 × 25 socket cap screw | Electrode-clamp strap. The length depends on your Dagan rod, so also get a few M4 × 20 and M4 × 30 | 4 | 8 | **10** (+ 5 each of × 20 and × 30) |
| M4 × 12 socket cap screw | Tilt-joint pinch | 1 | 2 | **5** |
| 1/4-20 × 3/4" socket cap screw | Base plate to breadboard | 4 | 8 | **10**. [Thorlabs/Newport SH25S075](https://www.newport.com/p/SH25S075) is a 25-pack at about $10.90 |
| 1/4" flat washer | Under those screws | 4 | 8 | **10** |
| Ø3 × 50 mm hardened dowel pin | Spring guide rods | 3 | 6 | **10** |
| Ø4 × 6 mm hardened dowel pin | Contact pad on the carriage for **spherical-tip** heads (Mitutoyo 150-801) | 3 | 6 | **10** |
| Ø4 mm chrome-steel ball | Contact pad for **flat-tip** heads (many cheap ones). Cheap, so get some anyway | 3 | 6 | **a pack (~25–100)** |

**Springs:** compression springs, bore ≥ 3.3 mm, outside diameter ≤ 6.5 mm, free length about 50 mm, solid (fully compressed) length ≤ 10 mm.

| Spring | Where it's used | 2 units | **Buy at least** |
|---|---|---|---|
| Soft, about 0.2–0.3 N/mm | Y and insert/retract axes | 4 | **6** |
| Medium, about 0.4–0.5 N/mm | Spare rate to try | — | **4** |
| Stiff, about 0.6–0.8 N/mm | **Z axis**, which has to lift the whole payload (≥ 7–8 N at the top of travel) | 2 | **4** |

[McMaster-Carr compression springs](https://www.mcmaster.com/products/compression-springs/) can be filtered by these numbers and sell in packs. A hardware-store assortment is cheaper but less certain. Springs are cheap, so err on the side of extras.

**Where to buy the rest:**
- Screws, dowel pins and balls: [McMaster-Carr](https://www.mcmaster.com/products/dowel-pins/) ([balls](https://www.mcmaster.com/products/balls/)), [Bolt Depot](https://www.boltdepot.com/), Misumi, or Amazon assortment boxes.
- **A metric M3/M4 socket-cap assortment** (lengths 6–30 mm) is often cheaper than separate packs and covers the odd lengths. If you go that way, check it holds at least the quantities above.

### Tools and consumables

| Item | Qty | Notes |
|---|---|---|
| M3 × 0.5 and M4 × 0.7 hand taps with a tap wrench | 1 set | For threading the printed holes. Hardware store or McMaster-Carr, about $15 |
| PETG filament | **2 × 1 kg** | One unit is about 450 g at the recommended settings (5–6 perimeters, 40–60 % infill). 2 kg covers both units plus reprints after the stage tests. Buy 1 kg now if you'd rather wait |
| Dial or digital indicator (1–2 µm) on a magnetic base | 1 | Only if you don't already have one; it is needed for every stage test |

### Expensive parts: stage 1 only

| Item | Qty now | Spec | Sources | Cost |
|---|---|---|---|---|
| **MGN9 rail, 100 mm, with one MGN9H block** | **1** (or 2 if you want to compare two sellers) | Z0 or Z1 preload, not "ZF". Holes should be 10 mm from each end on a 20 mm pitch; check on arrival | [RobotShop (3D Printing Canada)](https://ca.robotshop.com/products/3d-printing-canada-usa-mgn9h-linear-guide-block); eBay or AliExpress *search* "MGN9H 100mm"; [Fruugo listing](https://www.fruugo.us/mgn9-100mm-linear-rail-with-mgn9h-block-precision-smooth-motion-cnc-3d-printer-guide/p-458471763). Better-quality clone: [LDO via Printed Solid](https://www.printedsolid.com/products/ldo-linear-rail-mgn9h-linear-rail-with-carriage-400mm-350mm-300mm-lengths), but only in 300–400 mm lengths, so it needs cutting | $10–25 each (clones) |
| **Micrometer head, 0–25 mm** | **1** | 0.5 mm per turn, 10 µm divisions, plain stem of 9.5, 10 or 12 mm | **Recommended:** Mitutoyo **150-801**: 10 mm stem (print sleeve 1e), spherical tip, ±2 µm ([Penn Tool](https://www.penntoolco.com/mitutoyo-micrometer-head-medium-sized-standard-0-25mm-150-801); confirm stock). **Cheap:** AliExpress *search* "micrometer head 0-25mm". Only buy one with a plain stem of 9.5, 10 or 12 mm | about $89 Mitutoyo |

**Rough total for Order 1:**

| Part of the order | Cost |
|---|---|
| Hardware, springs and taps | about $60–100, depending on supplier and packs |
| PETG | about $40–50 |
| One rail and one Mitutoyo head | about $100–115 |
| **Total** | **about $200–265** |

---

## Order 2: after stage 1 passes

Buy these from the **same supplier** that passed stage 1, so quality is consistent. If stage 1 shows a problem with the rail or the head, change supplier here before spending more.

| Item | Already have | Still need for 2 units | Cost |
|---|---|---|---|
| MGN9 100 mm rail + MGN9H block | 1 | **5** | about $50–125 (clones) |
| Micrometer head, 0–25 mm | 1 | **5** | about $445 (Mitutoyo 150-801), much less if a cheap head passed stage 1 |

You can split this order further. For example, 2 rails and 2 heads for the rest of unit 1 (stages 2–3), then 3 + 3 once that unit works.

---

## Printed parts (for reference)

These are in `stl/`, laid flat for printing. **One unit** needs:

| Part | Qty | Folder |
|---|---|---|
| BasePlate | 1 | stage1 |
| AxisBase | 3 | stage1 / stage2 / stage3 (the same part) |
| CarriagePlate | 3 | same |
| MicSleeve 1e (10 mm stem) or 1d (9.5 mm stem) | 3 | stage1 |
| HolderClamp, Strap | 1 each | stage2 |
| ZBracket | 1 | stage3 |
| PivotBlock, PivotHub | 1 each | stage4 |

Double everything for the left-hand unit.
