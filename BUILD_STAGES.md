# Staged build: print and test one axis at a time

What to order, and when, is in [BOM.md](BOM.md).

Each stage adds one axis. Every stage ends with a go/no-go test, so a problem is found and fixed before the next parts are printed. Stage 1 matters most: Y, Z and the axial axis all use the same linear module, so **stage 1 checks the design of all three.**

STLs are in `stl/stageN_*`, already laid flat for printing. Files in each folder are numbered in assembly order.

![stage 1 parts](renders/stage1_parts.png)

## Rules for every stage

- **Material and settings.** PETG (it creeps less than PLA). Use 0.2 mm layers, 5–6 perimeters, 40–60 % gyroid infill, and top/bottom of at least 1.2 mm.
- **Hole sizes.** Holes are drawn at tap-drill size for metal: M3 = Ø2.5, M4 = Ø3.3. Run an M3 or M4 hand tap through them, or use thread-forming screws. Don't overtighten into plastic.
- **The design rule changed on 2026-11-30.** The four M4 screws that hold an axis down now sit in **side flanges, outside the carriage's path**, on a 28 × 46 mm pattern. You can unbolt any finished axis without taking it apart.
- **Linear-block warning.** An MGN9H block is full of loose balls. Never slide it off the rail unless the plastic retainer strip it shipped on is inserted.
- **Your indicator.** A dial or digital indicator reading to 1–2 µm, on a magnetic base on the steel breadboard. That is your measuring tool for every test below.
- **Record every number.** The aluminum build has to beat them.

---

## Stage 1: base plate + Y axis (the generic module)

### Print (`stl/stage1_Y_axis_and_base/`)

| File | Qty | Notes |
|---|---|---|
| 1a_BasePlate | 1 | 110 × 140 × 10 mm. The biggest print. 4 slots for 1/4-20, 4" apart |
| 1b_AxisBase | 1 | 116 × 58 × 36 mm |
| 1c_CarriagePlate | 1 | 44 × 36 × 8 mm |
| 1d or 1e MicSleeve | 1 | 1e for a 10 mm stem (Mitutoyo 150-801), 1d for a 9.5 mm stem. Not needed with a 12 mm stem |

### Buy

| Item | Notes |
|---|---|
| MGN9H block + **standard 100 mm MGN9 rail** | No cutting. The rail sits against the inside face of the micrometer bracket and runs out through a notch under the end wall, ending flush with the end of the base. The base needs the usual 100 mm hole layout: **holes 10 mm from each end on a 20 mm pitch** (10, 30, 50, 70, 90). Check this on arrival. The base screws into the first four holes; the fifth is under the end wall and stays empty. Ask for Z0 or Z1 preload, not ZF |
| Micrometer head | **0–25 mm on every axis.** Mitutoyo 150-801 (10 mm stem, spherical tip), or a cheap 0–25 mm head with a 9.5, 10 or 12 mm plain stem |
| Ø3 × 50 mm hardened dowel pin | Spring guide rod |
| Compression spring | Bore at least 3.3 mm, outside diameter at most 6.5 mm, free length about 50 mm, **solid length ≤ 10 mm** (squeezed to about 13 mm at 25 mm travel), 0.2–0.5 N/mm. A hardware-store assortment is fine |
| Contact pad for the carriage | Ø4 hardened dowel pin with a flat end for a **spherical-tip** head. A Ø4 steel ball for a **flat-tip** head. One curved surface, one flat |
| Screws | 4 × M3×10 (rail); 4 × M3×8 (carriage to block); 1 × M3×25 (micrometer pinch); 4 × M4×14 (axis to plate); 4 × 1/4-20 × 3/4" with washers (plate to breadboard) |

### Assembly order

1. Tap the holes:
   - The 4 rail holes in the groove: M3.
   - The micrometer pinch hole: M3. Tap only the far half; the near half is clearance.
   - The 4 holes in the base plate: M4.
2. **Bolt the AxisBase to the base plate** with 4 × M4×14 through the side flanges.
3. Slide the rail in through the end-wall notch until it touches the micrometer bracket. It should be a snug fit in the 9 mm groove; sand lightly if it's tight. Push it against one side of the groove while you tighten 4 × M3×10 in the four holes nearest the bracket, working from the middle outward.
4. Slide the block onto the rail **from its retainer strip**.
5. Press the contact pad into the Ø4 hole in the end of the carriage plate. Bolt the plate onto the block with 4 × M3×8.
   - Check the screws don't bottom out in the block. If they do, use M3×6.
6. Press the Ø3 rod into the hole in the end wall, then slide the spring over it.
7. Push the carriage toward the end wall until the rod enters the Ø3.4 bore in the carriage plate.
8. Fit the sleeve (if your head needs one) and the micrometer into the bracket.
   - Set the micrometer to about 1 mm.
   - Push the micrometer in until its tip compresses the spring by a few mm.
   - Tighten the M3×25 pinch screw.
9. Bolt the plate to the breadboard: 4 × 1/4-20 × 3/4" with washers.

### Tests (indicator on the carriage plate; pass marks in brackets)

1. **Feel.** Turn the knob through the full stroke. Motion should be smooth, with no tight spots and no knocking [pass/fail].
2. **Reversal (backlash).** Go 0.5 mm forward, read; 0.5 mm back, read; repeat 5 times [< 5 µm lost motion].
3. **Small steps.** 10 steps of one division (10 µm) each, in both directions [each step 10 ± 3 µm, no jumps].
4. **Scale.** 0 → 25 mm in 1 mm steps, indicator against micrometer [total error < 20 µm].
5. **Straightness.** Indicator against the side of the carriage while you travel the full stroke [< 20 µm sideways]. This mostly checks the printed rail groove.
6. **Stiffness.** Hang 100 g (about 1 N) on a string over the side edge of the carriage, then over its end [< 10 µm sideways, < 5 µm vertically]. If it fails, move the indicator onto the AxisBase and the base plate to find which part is bending.
7. **Return to contact.** Pull the carriage off the micrometer by hand and let it snap back, 5 times [returns within 2 µm].
8. **Drift.** Set to mid-travel and log every 5 min for 1 h, then leave it overnight [< 2 µm/h after the first 10 min].

### Go/no-go: likely fixes if it fails

| Symptom | Likely cause | Fix |
|---|---|---|
| Fails straightness or stiffness, and the indicator on the base shows the base bending | Printed rail groove is not flat or not stiff enough | Bond a 3 mm steel or aluminum flat strip under the rail (the components report recommends this), or print the base solid in the rail area |
| Lost motion, or slow creep back after a move | Plastic creeping under the spring preload at the micrometer bracket or contact pad | Use a lighter spring, check the pad is pressed in fully, add more perimeters around the bracket |
| Steps uneven or jumpy | Clone block too tight (ZF or overpacked) or dirty | Clean and lightly oil; try a different block |
| Micrometer turns in its clamp | Pinch too weak in plastic | Thicker sleeve, or epoxy the sleeve in |

**If stage 1 passes, the module design is proven.** Stages 2 and 3 reuse it unchanged.

---

## Stage 2: insert/retract axis + electrode clamp (bench test, horizontal)

This is your highest-priority motion, so it comes before Z. It is tested lying flat on the base plate, in place of the Y module.

### Print (`stl/stage2_axial_axis/`)
- 2a_AxisBase and 2b_CarriagePlate: the same parts as stage 1.
- 2c_HolderClamp: 90° V-groove, takes rods from 4.8 to 12.7 mm.
- 2d_Strap.

### Buy
- A second rail + block, contact pad, rod and spring.
- **Axial micrometer: Mitutoyo 150-801** (0–25 mm, 10 mm stem, spherical tip; use sleeve 1e) or another 0–25 mm head.
- Screws:
  - 4 × M4×10 (clamp to carriage).
  - 4 × M4×25 (strap). The length depends on the rod. Screw length = 6 mm strap + the gap to the clamp + no more than 6 mm of thread. **It must not reach the carriage plate.**

### Assembly
1. Build the module exactly as in stage 1.
2. Bolt the HolderClamp to the carriage (4 × M4×10).
3. Lay the Dagan headstage's rod in the V-groove and tighten the strap evenly.
4. Unbolt the Y module from the base plate (4 screws, all reachable now) and bolt this module in its place.

### Tests
1. Repeat stage-1 tests 2, 3 and 7. With the 0–25 mm head, also do test 4 over 25 mm.
2. **Clamp grip.** Push the rod along its axis with about 2 N (200 g), and twist it lightly [no slip].
3. **Clearance.** At both ends of travel, the headstage body must clear the end wall and the micrometer bracket [pass/fail]. Report the headstage size and weight then, so the Z spring can be chosen.
4. **Stiffness at the tip.** With a pipette or a dummy pin in the holder, push the tip sideways with 10 g (0.1 N) and read the indicator at the tip [record; target < 10 µm].
5. **Dummy impalement.** Lying flat, advance into a 1–1.5 % agarose bead or an old oocyte in a dish in 10 µm steps [the tip moves straight in, without sideways skating].

---

## Stage 3: Z axis

### Print (`stl/stage3_Z_axis/`)
- 3a_ZBracket. It prints on its side so the L-bend is strong.
- 3b_AxisBase and 3c_CarriagePlate: same module again.

### Buy
- A third rail + block, rod and pad.
- Micrometer: 0–25 mm (150-801 or a cheap head).
- **A stiffer spring.** It has to lift everything above the Z carriage.
- Screws: 4 × M4×10 (bracket foot to Y carriage); 4 × M4×14 (Z base to bracket wall).

### Assembly
1. Put the Y module back on the base plate.
2. **Bolt the ZBracket foot to the Y carriage first.** Those screws end up underneath the Z module.
3. Bolt the Z AxisBase to the wall through its side flanges (4 × M4×14).
4. Then fit the rail, block, carriage, spring and micrometer, with the micrometer on top.

### Tests
1. **Payload.** Weigh the stage 2 assembly plus the headstage. Hang that weight from the Z carriage and drive the micrometer up and down [the carriage follows in both directions; it never lifts off the micrometer tip]. If it lifts off, the spring is too weak:
   - fit a stiffer spring, or
   - turn the Z module over so the micrometer pushes up and gravity provides the preload.
2. **Z drift under that load.** 1 h log [< 2 µm/h]. This is the worst axis on commercial manipulators.
3. **Stiffness at the Z carriage**, now with Y underneath. Use the 100 g test from stage 1 [record].

---

## Stage 4: tilt joint and full right-hand unit

### Print (`stl/stage4_tilt_joint/`)
- **4a_PivotBlock.** It bolts to the Z carriage. The Ø16 bore has a split clamp with an M4 pinch screw.
- **4b_PivotHub.** It bolts under the axial AxisBase through the side-flange holes. The Ø16 shaft goes into the PivotBlock. The printed shaft is for geometry tests only; the metal version should use a steel shaft.

### Buy
Screws:
- 4 × M4×10 (PivotBlock to Z carriage).
- 4 × M4×10 (axial base to hub).
- 1 × M4×12 (tilt pinch).

### Assembly
1. Move the axial module (stage 2) off the base plate and bolt the hub underneath it.
2. Push the hub shaft into the PivotBlock.
3. Set the angle to 45° and tighten the pinch screw.

### Tests
If the tilt lock slips or the angle sags, see the index pin and steel shaft in [IDEAS.md](IDEAS.md) (ideas 1 and 2).

1. **Tilt lock.** 2 N sideways at the tip [no slip].
2. **Swing out and back.** Loosen, swing up 90° as for a pipette change, swing back to a pencil mark, lock. Record the tip position error. This sets how much a stop collar is needed (plan, section 6).
3. **Whole-unit stiffness and drift at the pipette tip**, 45° [record; this is the baseline the aluminum unit must beat].
4. **Reach.** Under your scope, with your chamber on the breadboard: the tip reaches the chamber, the knobs are reachable with gloves on, and nothing hits the scope [pass/fail]. If the tip sits too low, the Z bracket wall can be lengthened.
5. **Real impalement.** Five oocytes at 45° [smooth, no sideways tear].

**Left-hand unit:** print the same four stage folders again and set the tilt to 135° instead of 45°. No mirrored parts are needed.

---

## After all four stages pass
Go to PLAN.md section 6 (locks, stop collar, angle scale), then section 7 (aluminum).
