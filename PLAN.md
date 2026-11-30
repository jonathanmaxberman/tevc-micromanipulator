# TEVC micromanipulator: print first, then machine in aluminum

Plan date: 2026-11-30. This folder holds the CAD (SolidCraft `.sc` + STEP), printable STLs, renders, and four research reports (`research/`).

## 1. Verdict on the Thingiverse design (6242578): start fresh

I imported all five STLs into SolidCraft, converted them to solids, and measured them.

**How it works:**
- Three "box-in-box" printed sliders move on printed guides: a 69.85 mm (2.75") square base, a 25.4 × 69.4 mm X carriage, and a 25.3 × 62.5 × 45 mm Y/Z slider.
- Each slider is driven by a #6-32 threaded rod. The holes measure Ø3.61 and Ø3.76 mm, which is #6 clearance. A hex nut sits captive in the slider, and printed knobs turn the rods.

**Why it is not rigid, and why that can't be fixed by changing materials:**
1. **The guide is the part itself.** Each axis is plastic sliding on plastic with whatever clearance the printer left. Machining the same shapes in aluminum would give aluminum-on-aluminum sliding, which galls.
2. **Nothing preloads anything.** The captive nut floats in its pocket and the slider floats in its channel. Backlash is the nut clearance plus the slide clearance, and the carriage rocks under any side load.
3. **The thread is coarse.** 32 TPI is 0.79 mm per turn with no reduction, too coarse for oocyte impalement. Here 10 µm control matters and the whole insertion stroke is about 0.1–0.5 mm.
4. **The axes are wrong for TEVC.** It is a plain X/Y/Z stack, with no tilt and no axis along the electrode.

Nothing in it is worth carrying forward except the general idea of a screw driving a carriage.

## 2. Requirements (numbers from the research reports)

| Requirement | Value | Source |
|---|---|---|
| Electrode approach | about 45° to horizontal; fine axis **along the electrode** | STAR Protocols 2025, Norimatsu lab, UCSD ("fine axis should be set at 45º") → `research_tevc.md` |
| Fine stroke for one impalement | 0.1–0.5 mm; graduations of 10 µm are plenty | oocyte 1.0–1.3 mm; about 100 µm penetration (Baumgartner 1999) |
| Reference travel | Märzhäuser MM33: X 37 / Y 20 / Z 25 mm, 10 mm fine on X only, about 650 g | Märzhäuser / Warner specs |
| Handedness | Every commercial line sells mirrored L/R units, knobs at the rear and outboard | MM33 L/R, WPI M3301R/L |
| Tilt | Continuous, with a clamp lock plus a settable stop; nobody uses detents alone | MM33 tilting base, ALA |
| Rod to clamp | 4.8 mm (Warner current holder handle), 6.3 mm (Warner holders), 8 mm (npi bar), 10–12.7 mm (Narishige, MM33, WPI) | `research_tevc.md` |
| Main complaint about commercial units | Drift, worst on Z. WPI adds friction rings | WPI M3301 docs |
| Electrical | One central ground. Don't rely on anodize as insulation or as a ground path: bond with straps or masked pads. Saline corrosion causes noise | Axon Guide, ALA, npi |

## 3. Architecture

![assembly](renders/assembly.png)

The stack runs from the table up: **Y (lateral) → Z (vertical) → TILT (lockable joint) → AXIAL (insert/retract along the electrode)**.

- **Axial axis.** The fine axis drives the electrode along its own length, which is the impalement motion and keeps the oocyte from sliding sideways. It sits last in the stack, closest to the electrode, so its stiffness loop is shortest.
- **X is redundant.** Axial travel at angle θ plus Z travel together span the whole vertical plane of the electrode, so a separate X stage would duplicate motion. For coarse X, the base plate has 25 mm slots for the bolts or magnetic base. An X module can still be added later, because every module uses the same 4-hole interface.
- **Every linear axis is the same module.** Each has a steel MGN9H miniature rail and block, and a micrometer head with a ball tip pushing a hardened ball in the carriage. A spring on a guide rod holds the carriage against the micrometer, so the screw never reverses load and has no backlash. This is the standard precision-stage principle, also used in Narishige's expired US4901446A and NTT's US4139948A.
- **Precision comes from bought steel parts, not from the plastic.** A printed module and a machined module therefore behave the same way, apart from frame stiffness. That is the point of printing first.

**Evidence behind this choice** (`research_mechanics.md`):
- **Printed guides are far too flexible.** Hietanen et al. (HardwareX 2018) measured more than 200 µm of deflection in a mostly printed manipulator, against about 10 µm for a stack of cheap commercial stages. Plastic guides are the weak link, which is why the guides here are bought steel.
- **Rails can be drift-free.** Kolb et al. measured 0.61 µm/h drift with an aluminium shuttle on a miniature ball rail; patch clamp needs under 1 µm/h, and TEVC is far more forgiving.
- **Commercial units use the same parts.** Märzhäuser MM33, Sutter MM-33 and WPI M3301 run on crossed-roller or steel ways set into anodized aluminium bodies.
- **Their drift comes from the drive.** It comes from rack-and-pinion coarse axes that only friction rings hold in place. A spring-preloaded screw or micrometer doesn't have that failure mode.
- **Use a point contact between drive and carriage.** Newport says springs pressing the carriage against the screw tip "eliminate backlash". Mitutoyo recommends a spherical face and a non-rotating spindle for feed use; here, a ball on the carriage meets the micrometer's flat face.
- **Abbe error.** 100 µrad of wobble at 50 mm offset is 5 µm at the tip. This is one more reason the fine axis sits last in the stack, next to the electrode.

### One design serves both hands

![left/right](renders/assembly_LR_demo.png)

The left and right units use **identical parts**:
- The tilt joint turns through about 180°. Set it to 45° and the electrode points down-left (right-hand unit); set it to 135° and it points down-right (left-hand unit).
- In both settings the axial micrometer ends up at the upper outboard end, the Y knob faces you, and the Z knob is on top.
- The interference check in SolidCraft found no collisions in either setting. The only overlaps were between the two overlaid copies of the axial module, which is expected.
- This avoids the separate-model problem that US4946329A describes for Huxley-layout manipulators.
- Because the parts are the same, you machine one part set twice instead of a mirrored set.

## 4. Part list and the geometry as modeled

Each unit needs three axis modules (Y, Z, axial) plus five single parts. Dimensions are in mm.

| Part | Qty/unit | Size | Notes |
|---|---|---|---|
| **AxisBase** | 3 | 116 × 58 × 36 | 10 mm floor with side flanges; 9.0 × 1.5 mm rail-locating groove; 4 M3 rail holes on a 20 mm pitch. The micrometer bracket has a Ø12 bore, a 1.5 mm split and an M3 pinch screw. The end wall carries a Ø3 spring-guide rod. Mounting: 4 × M4 counterbored **in the side flanges on a 28 × 46 pattern, outside the carriage's path**, so the axis can be unbolted fully assembled (changed 2026-11-30), plus 2 Ø3 dowels |
| **CarriagePlate** | 3 | 44 × 36 × 8 | Mounts to the MGN9H block (M3 on 16 × 15). Ø4 seat for the ball the micrometer pushes on, and a Ø3.4 × 30 bore for the spring rod. 4 × M4 tapped on the same 28 × 22 interface |
| **ZBracket** | 1 | 46 × 50 × 93.5 | L-bracket with two triangular ribs that flank the Z module |
| **PivotBlock** | 1 | 44 × 36 flange + Ø26 boss | Ø16 bore × 18 deep. Split clamp with an M4 pinch screw through a side ear; this is the tilt lock |
| **PivotHub** | 1 | 40 × 32 × 6 flange + Ø16 × 17.5 shaft | Bolts under the axial AxisBase. In metal, make it a turned steel shaft |
| **HolderClamp** + **Strap** | 1 + 1 | 44 × 36 base, 15 mm rib | 90° V-groove 10 wide × 5 deep: seats any rod from 4.8 to 12.7 mm. The rod axis sits 15.7 mm above the carriage and clears the micrometer bracket |
| **MicSleeve_9p5** | as needed | Ø12 / Ø9.6 × 16, split | Lets 9.5 mm-stem micrometer heads fit the Ø12 bore; MicSleeve_10 does the same for 10 mm stems (Mitutoyo 150-801) |
| **BasePlate** | 1 | 110 × 140 × 10 | Four 6.8 mm slots for 1/4-20 bolts, 4" (101.6 mm) apart across the plate. Each slot gives 1" of X adjustment, so the plate lands anywhere on a Thorlabs imperial breadboard (1/4-20 on a 1" grid). Use washers under the screw heads. M4 holes for the Y module (changed 2026-11-30 for your steel breadboard; the magnetic-base hole was removed) |

There are two standard interfaces:
- **Base underside:** 4 × M4 on 28 × 46 mm. It mates with the BasePlate, the ZBracket wall and the PivotHub, so any axis can be swapped onto the base plate for testing.
- **Carriage top:** 4 × M4 tapped on 28 × 22 mm. It mates with the ZBracket foot, the PivotBlock and the HolderClamp.

To accommodate the wider bases, the ZBracket is now 67 mm wide, with its ribs outside the Z module's flanges, and the PivotHub flange is now 40 × 54 mm.

**Geometry as modeled (right-hand unit, tilt 45°, every axis at micrometer zero):**
- The tilt axis sits 120 mm above the table and 44.5 mm in front of the Z column face.
- The electrode is about 93 mm in front of the Z bracket face.
- The pipette tip reaches 5–50 mm above the table, depending on where the holder sits in the V-groove.
- Z travel lowers everything by up to 25 mm.
- **Check these against your scope and chamber before printing.** If the tip is too low, lengthen the Z bracket wall or leave out the base plate.

## 5. Phase 1: printed prototype

**Build it one axis at a time, following [BUILD_STAGES.md](BUILD_STAGES.md):**
1. Base + Y.
2. Insert/retract, bench-tested flat on the base plate.
3. Z.
4. Tilt joint and full unit.

That file has the per-stage parts, screw lengths, assembly order, tests and go/no-go fixes. The rest of this section is background.

### Print (PETG preferred over PLA because it creeps less)
- 0.2 mm layers, 5–6 perimeters, 40–60 % gyroid infill. Print the AxisBase and CarriagePlate flat.
- The STLs in `stl/` are already laid on their print faces. Per unit: 3 AxisBase, 3 CarriagePlate, and 1 each of ZBracket, PivotBlock, PivotHub, HolderClamp, Strap and BasePlate. Print MicSleeves to suit your heads' stems (1e for the 150-801).
- **Holes are modeled at aluminum tap-drill sizes** (M3 Ø2.5, M4 Ø3.3). In plastic, cut threads with a hand tap or use thread-forming screws. The research recommends heat-set inserts. If you want them, I'll open the M4 interface holes to insert size, about Ø5.6, in a printed-only variant.
- **Rails on plastic:** for the first fit-and-ergonomics print, screw the MGN9 rail straight into the printed groove. For the stiffness tests in phase 2, bond a 3 mm steel or aluminum flat strip under the rail first. A rail on bare PLA is not flat enough and creeps under preload (`research_components.md`).

### Purchased parts per unit (prices seen 2026-11-30, in `research_components.md`)

| Item | Qty | Price, approx. |
|---|---|---|
| MGN9H block + standard **100 mm** MGN9 rail, no cutting. It exits through a notch under the end wall (changed 2026-11-30). Clones are fine for the prototype. **Ask for Z0 or Z1 preload.** Avoid ZF ("free"), which has 4–10 µm of built-in clearance; many clones ship as ZF. Genuine HIWIN MGN9 is about 37 N/µm at Z0 and 48 N/µm at Z1 | 3 | about $10 each, or $39 for 400 mm + 4 blocks |
| Micrometer head for Y and Z: **0–25 mm** (decided 2026-11-30, giving 25 mm travel on every axis). Mitutoyo 150-801, or a cheap 0–25 mm head with a 9.5, 10 or 12 mm plain stem. 0–13 mm heads (Mitutoyo 148-801) also fit, but limit the axis to 13 mm | 2 | about $89 each for the Mitutoyo |
| **Axial head (recommended): Mitutoyo 150-801.** 0–25 mm, **10 mm stem**, SR4 spherical face, ±2 µm, 10 µm graduations | 1 | about $89 (Penn Tool; confirm stock) |
| *Axial luxury option:* Mitutoyo 153-203, 0–25 mm, non-rotating spindle with a flat carbide face | 1 | $166. Check its stem diameter against the Ø12 bore |
| MicSleeve_9p5 / MicSleeve_10 (printed) | as needed | Adapts a 9.5 or 10 mm stem to the Ø12 bore. In metal, bore the bracket to the stem instead |
| Contact pad in the carriage's Ø4 seat. With a **spherical-face** head (148-801, 150-801), press in a Ø4 hardened dowel pin with a flat end. With a **flat-face** head (153 series, many cheap heads), use a Ø4 steel ball. Always pair one curved face with one flat face | 3 | pennies |
| Compression springs, about 6 OD × 50 long, on a Ø3 steel rod (54 mm) | 3 | about $1 each |
| M3/M4 socket screws, Ø3 dowel pins | — | about $10 |

The full plastic-prototype kit costs **about $80–100 per unit** with clone rails and cheap heads.

### Springs: watch out on Z
On the axial axis, a spring of about 0.3–0.5 N/mm with 10 mm of preload is enough.

On Z the micrometer pushes **down**, so the spring has to lift the whole payload. In aluminum that is about 0.5 kg:
- Parts above the Z carriage are about 116 cm³: about 313 g.
- Steel rail and block: about 75 g.
- Micrometer: about 80 g.
- Holder: 30–50 g.

So the Z spring needs **at least about 7–8 N at the top of travel**. If that feels stiff on the knob, turn the Z module over so the micrometer pushes **up** and gravity supplies the preload; the knob then ends up at the bottom.

### Tests and pass criteria
Use a dial indicator (1 µm or 2 µm) on a magnetic stand.

1. **Backlash.** Reverse each micrometer and measure lost motion. Target under 5 µm with the spring preload.
2. **Stiffness at the tip.** Hang 50 g from the holder at the clamp and read the deflection at the pipette position, with the tilt at 45°. Record it per axis, so the aluminum version has a baseline to beat.
3. **Drift.** Log the tip position every minute for 30 minutes after a move, and once with the room warming up. This is the main complaint about commercial units, so it is the main thing to beat.
4. **Tilt lock.** Lock at 45° and apply about 2 N at the tip; it must not slip. Then unlock, swing up 90° as for a pipette change, swing back, and check how well it returns to the same spot.
5. **Ergonomics with gloves under the scope.** Can you reach all knobs without bumping the scope or the other unit? Are the electrodes more than 90° apart seen from above, as the Axoclamp 900A manual prefers?
6. **Dummy impalement.** Push into a 1.2 mm agarose bead or an old oocyte and confirm the axial axis advances smoothly in about 10 µm steps without the tip moving sideways.

## 6. Phase 2: changes to make after the print, before cutting metal

Prior-art ideas worth adding are listed with their **expired** patents (full list in `research/research_patents.md`):

- **Axis locks** (all axes, especially Z). A symmetric brake (Märzhäuser US4700585A, expired) or a simple nylon-tipped setscrew against the side of the rail block, so locking doesn't move the tip. This directly addresses drift.
- **A settable return stop on the tilt joint.** A split collar on the Ø16 hub shaft with a stop pin lets you swing the electrode out for a pipette change and back to the same angle. Use a stop collar or a spring-ball detent (as in US3179260A, expired). **Do not copy the magnetic swing-out stop of US10071486B2, which is active until about 2035.**
- **Angle scale.** Engrave 5° marks on the PivotBlock boss face and a pointer on the hub flange.
- **Optional coarse/fine on the axial axis.** If 13 or 25 mm at 0.5 mm per turn feels slow, the expired Narishige US5771749A (screw in screw, one slider, stiffer than stacking) or a 10:1 lever (US4139948A) are both free to use. For TEVC the simple micrometer is probably enough, because the coarse approach can be done by sliding the holder in its V-clamp.
- **Fine thread.** If you would rather have 0.25 mm per turn than a micrometer: Thorlabs F6MSS50 (M6 × 0.25, $8.97) plus the F6MSSN1P bushing ($6.60). Slip-fit the bushing and epoxy it into the bracket; Thorlabs advises against pressing it in.

## 7. Phase 3: machining in aluminum

- **Material:**
  - 6061-T651 for everything by default.
  - MIC-6 cast plate for the AxisBase if you want flat rail seats without fly-cutting; its threads need inserts.
  - 7075 only for the PivotBlock clamp. It is stronger but **not stiffer**.
  - Rough the parts, let them relax, then finish.
- **Rail seats.** Fly-cut or lap the groove floor. HIWIN asks for about 12–18 µm flatness over 200 mm for Z1 preload, and corner radii of 0.2 mm or less, so add a relief cut in the groove corners. Hold the groove width to +0.02/−0 so it locates the rail.
- **Bores.** Hold the micrometer bore Ø12 and the pivot bore Ø16 at H7, reamed after anodizing or masked during it. The PivotHub shaft should be ground steel (Ø16 g6), not aluminum. **Never let aluminum slide on aluminum** (galling).
- **Dowels.** Two per joint at every module interface, one in a round hole and one in a slot; ream them, or drill both mating parts together. They give repeatable reassembly and stop the screws from shifting under load.
- **Threads.** M3/M4 into 6061 with at least 2×D engagement. Use helicoils where you will reassemble often, and stainless screws with anti-seize.
- **Finish.**
  - Type III (hard) anodize on the clamp faces and PivotBlock bore, so the tilt lock grips without galling.
  - Type II everywhere else.
  - Allow for growth: Type II grows about 1/3 of its thickness outward, Type III about 1/2.
  - Mask the rail seats and the dowel holes.
  - **Leave an unanodized ground pad and lug on every module**, and bond the modules together with braid.
- **Manufacturing route.**
  - SendCutSend does 6061 only, ±0.005", inside radii of at least 1.587 mm, and no fine-pitch taps. That is enough for the BasePlate and the ZBracket plates, but not for the rail seats or bores.
  - Send the AxisBase, CarriagePlate, PivotBlock and HolderClamp to Xometry or PCBWay with a drawing that calls out the rail seat and bores, or mill them yourself and fly-cut the seats.
  - **Make the axial module and tilt joint in metal first.** They matter most and are where the plastic will flex most.
- **Shortcut.** If Y and Z only need to be "good enough", buy a crossed-roller XY or XYZ stage (LY40/LX30 style, $49–120 on AliExpress, check the travel) and machine only the tilt joint and the axial module. The stack design allows this, because the axial and tilt parts only need the 28 × 22 interface on whatever they sit on.

**Rough cost of the metal version per unit:** genuine HIWIN rails and a Mitutoyo head on the axial axis, clones elsewhere, and service-machined parts. This is an estimate, not a quote: about $400–700, against $870–1050 for a Narishige M-3 or MM-3 (`research_components.md`).

## 8. Open questions

1. **Tip height and reach** against your actual scope, chamber and baseplate (section 4). This is the main thing the first print should settle.
2. **Dagan headstage rod:** you said it uses an Axopatch-style rod. I couldn't find a published diameter for Dagan's headstage rods. One adapter maker says Axon and HEKA headstages use a "standard 7 mm" bar, but that was for the CV-7B, so it's unconfirmed for this case. The V-groove takes anything from 4.8 to 12.7 mm, so the clamp should fit regardless. **Please measure the rod diameter, the headstage body diameter and length, and its weight.** Those numbers decide whether the headstage clears the end wall and how stiff the Z spring must be.
3. **Mounting:** settled. 1/4-20 bolts to a steel Thorlabs imperial breadboard.
4. **Axial travel:** 13 mm with cheap heads, or 25 mm with a better head?

## 9. Files

| Path | What |
|---|---|
| `cad/TEVC_MM_assembly_right45.sc` / `.step` | Full right-hand assembly at 45°, with placeholder solids for the purchased parts (BUY_*) and reference solids (REF_*) |
| `BUILD_STAGES.md` | Step-by-step print, assemble and test guide, one axis at a time |
| `stl/stage1_…` – `stl/stage4_…` | Printable parts, laid on their print faces and numbered in assembly order |
| `renders/` | Assembly and part views |
| `research/research_tevc.md` | TEVC rig requirements: about 25 sources |
| `research/research_patents.md` | About 30 expired patents plus 4 active ones to avoid |
| `research/research_components.md` | Components, prices and design-for-machining rules |
| `research/research_mechanics.md` | Specs of commercial manipulators (MM33, Narishige, Siskiyou, WPI, Sutter) with image URLs, precision-mechanics principles, open-source designs |

The patent notes are engineering prior art, not legal advice. Status comes from Google Patents' labels, cross-checked against the 20-year rule.
