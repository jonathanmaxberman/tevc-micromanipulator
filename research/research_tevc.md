# What a Xenopus-oocyte TEVC rig needs from its micromanipulators

Research compiled 2026-11-30 for the design of a manual, CNC-aluminum micromanipulator (3D-printed prototype first; left- and right-handed versions).

Notation: **[R]** marks a spec I read in the cited source. **[I]** marks my own inference or derived geometry, not a published spec. Vendor PDFs were downloaded and their text extracted. Pages that blocked fetching are listed at the end.

---

## 0. Key numbers at a glance

| Item | Value | Source |
|---|---|---|
| Oocyte diameter (stage V–VI) | ~1–1.2 mm [R]; 1.0–1.3 mm [R] | Axon Guide ch.5; STAR Protocols 2025 |
| Electrode approach angle (to horizontal / chamber) | ~45° [R] (several labs) | STAR Protocols Kv1.2; Norimatsu lab; UCSD manual ("fine dial … set at 45º") |
| Angle *between* the two electrodes (plan view) | "wide angle, preferably greater than 90°" [R] | Axoclamp 900A manual, p.105 |
| Tip spacing on the oocyte | 50–150 µm [R] | STAR Protocols Kv1.2 |
| Electrode penetration depth | "limited to approximately 100 µm" [R] | Baumgartner, Islas & Sigworth 1999 Biophys J |
| Manipulator class | coarse, inexpensive manual is adequate [R] | Axon Guide ch.5 (Brinkmann MM-33); npi guide (Märzhäuser MM33 "proven workhorse") |
| MM33 travel | X 37 / Y 20 / Z 25 mm; fine 10 mm (on X); coarse scale 0.1 mm, micrometer 0.01 mm; ~650 g; anodized aluminum; L and R versions; ½" clamp or tilting device [R] | Märzhäuser datasheet 2015 |
| MM33 tilting base | "Optional 80° tilting base"; clamp 10 or 12 mm [R] | ASI Märzhäuser page |
| WPI M3301 (MM33-style clone) | X 37 (coarse) + 10 fine / Y 20 / Z 25 mm; 0.1 mm vernier, fine 10 µm; 550 g; 12 mm clamp (M2); L/R; optional M-3 tilting base [R] | WPI product page |
| Warner OC-725C voltage headstage | 12.5 mm dia × 5 cm long, 1.8 m cable; 2 mm pin input; holder plugs straight on [R] | Warner catalog 2019 p.202 |
| OC-725C current-electrode holder "mounting handle" | 4.8 mm dia × 6.3 cm long [R] (cable to amp; no headstage on the manipulator) | Warner catalog p.202 |
| Warner E-series holder body | acrylic, 6.3 mm dia; straight, 45°, 90° bodies [R] | Warner catalog p.305 |
| Warner MHH-25 holder handle | anodized Al, 6.3 mm dia × 6.3 cm, "will fit most positioners" [R] | Warner catalog |
| npi TEC-03X potential headstage | 65 × 25 × 25 mm, grounded case, holding bar 8 mm dia × 10 cm [R] | npi TEC-03X page |
| npi TEC-03X current headstage | 100 × 60 × 40 mm, grounded case [R] (ALA mounts it on a bracket on the base, not on the manipulator) | npi page; ALA Xenoplace manual |
| Axon HS-9A headstage | 19 × 18 × 57 mm; mount "directly to the head of the micromanipulator using the dovetailed mounting plate" [R] | Axoclamp 900A manual |
| RC-1Z bath | 25 × 3.5 × 2.5 mm slot; footprint 7.7 × 5.1 cm; dimples 0.8/1.0/1.2 mm [R] | Warner catalog p.12 |
| RC-3Z | footprint 13 × 7.7 cm; narrow bath 27 × 3.2 × 3.2 mm, wide bath 27 × 6.3 × 3.2 mm [R] | Warner catalog p.13 |
| Steel base plate (BPM-1) | 30.5 × 61.0 × 0.95 cm (12 × 24 × 3/8 in), 14.06 kg [R] | Warner catalog |
| Stereo scope working distance (example, Olympus SZ61) | 110 mm [R] | Olympus/distributor specs |

---

## 1. Rig layout and geometry

### 1.1 Basic arrangement
- **Two manipulators, one each side of the chamber, under a stereo microscope.** Warner sells the TEV700 workstation as an RC-3Z chamber plus an **MM-33L and an MM-33R** on **MB/B magnetic bases** on a **BPM-1 powder-coated steel plate** (30.5 × 61.0 × 0.95 cm, 14.06 kg) [R]. So the mirrored left/right pair is the commercial standard. Source: Warner catalog 2019, p.199.
- ALA/npi **Xenoplace** workstation: "two MM-33 manipulators mounted on a base plate … positioned so that electrodes can descend into a chamber to pierce an oocyte" [R]. Each MM-33 sits on a **tilt-and-swivel post**, with **"tilt-in" and "tilt-out" stops** and a **swivel stop**. The "out position" is "about 90° toward the user", for changing pipettes. Posts lock to the base plate with forks and ¼-20 screws, and "the ¼-20 mounting hole on the left and right are in slightly different locations." Source: ALA Xenoplace manual (2014).
- Which side holds which electrode is a lab convention.
  - UCSD course rig: left = voltage (Vm), right = current (Im) [R].
  - ALA manual: "Mount the Potential head stage on the left side, and the Current head stage on the right" [R]. An earlier ALA page says the opposite (current headstage in the left MM-33), so the manual is internally inconsistent.
  - **[I]** Either way, the design needs mirror-image units.
- npi: "A good stereomicroscope is necessary at the recording setup" [R]. Electrode tips may be invisible, but the dents they make in the oocyte surface can be seen. Source: npi TEVC guide.
- Montpellier (INRAE) SOP: "The tank, the micromanipulators and the binocular magnifier are inside a Faraday cage" [R]. It also flags "postural and visual stress because of micromanipulation under the binocular magnifier ⇒ pause every hour" [R], which bears on ergonomics.

### 1.2 Approach angle (actual numbers found)
- **45° to the chamber/horizontal.** Three sources give this:
  - STAR Protocols (Kv1.2, 2025): both electrodes "advanced slowly … at an angle of 45°" [R].
  - Norimatsu lab (ATSU): "Place the glass pipettes on the oocyte at about a 45° angle with respect to the chamber" [R].
  - UCSD Physics 173 manual: "The fine dial moves the micromanipulator back and forth at a set angle. The fine dial should be set at 45º" [R]. That means the MM-33's X (fine) axis is tilted to 45° on its tilting base, so the fine knob drives the electrode along its own axis (a diagonal approach).
- UCSD on injection: the manipulator should bring the electrode down "with a sufficiently steep angle so that the egg does not slide as you insert" [R]. Shallow angles push the oocyte sideways.
- **Plan-view angle between the two electrodes:** Axoclamp 900A manual: "Introduce the two microelectrodes into the preparation at a wide angle, preferably greater than 90°. Keep the tips … as far apart as possible" [R]. This reduces inter-electrode coupling capacitance, which it calls "the single most significant destabilizing influence on the voltage clamp" [R].
  - In practice the electrodes come from opposite sides (UCSD: "lined up facing each other" [R]). Plan-view separation is roughly 120–180°.
  - **[I]** Each unit should therefore allow some yaw (swivel about a vertical axis) so the pair can be set anywhere from ~90° to ~180° apart.
- Other angles seen:
  - Baumgartner et al. 1999 inserted the current electrode "at a small angle of ~15° to the membrane normal" (from the search snippet; full text was blocked).
  - A patent describes 3–10° electrode inclinations for an automated device.
  - Neither is typical of a manual rig.
- MM33 tilting base: "Optional 80° tilting base" [R] (ASI). Märzhäuser sells L/R units "with tilting device" (order nos. 00-42-103/104-0000) [R]. The ALA tilt post lets you set the tilt freely and lock it, and adds tilt-in/tilt-out stops [R].

### 1.3 How far the tip travels to impale
- Oocyte is ~1.0–1.3 mm across. The vitelline membrane "gives the oocyte some structural rigidity" (Axon Guide) [R].
- Procedure, consistent across sources:
  1. Coarse-position the tip near the oocyte.
  2. Advance on the fine/approach axis until a visible **dimple**.
  3. Then either keep advancing until it "visibly pops into the cell" (Axon Guide [R]), or **tap the manipulator** to break through:
     - UCSD: "When you see the dimple, stop dialing in! Just tap the base of the micromanipulator" [R].
     - npi: "tap the manipulator's approach-axis screw" [R].
     - Norimatsu: "softly tapping their upper or lower adjustment knob" [R].
     - Bio-protocol SLAC1: tap the recording table [R].
  4. npi then says: "carefully retract the recording electrode until the dent in the oocyte's surface almost disappears" [R]. So the approach axis must also back off smoothly by tens of µm.
- Penetration depth "limited to approximately 100 µm" (Baumgartner 1999, abstract) [R]. Tip spacing 50–150 µm (STAR) [R].
- **[I]** Per impalement the fine axial stroke is about 0.1–0.5 mm (dimple + entry + back-off), so ~10 µm graduations are ample. The MM33/M3301 fine axis gives 10 mm travel with 10 µm reading [R], which is far more than needed. A **retract stroke of ≥10–15 mm** is still useful to lift tips clear of the bath and chamber walls without disturbing coarse settings.
- OpusXpress (automated, 8 chambers): electrodes advanced in "1 mm steps, then fine advance in 0.3 mm steps" while watching potentials (PMC2886986, as summarized by the fetch tool). **Uncertain:** the units of these step sizes were not verified in the full text.

### 1.4 Chambers
- **Warner RC-1Z** [R]:
  - Polycarbonate; footprint 7.7 × 5.1 cm; slot bath 25 × 3.5 × 2.5 mm (L × W × H); 85 µl/mm.
  - Floor insert 25 × 75 × 3 mm, with three dimples (0.8, 1.0, 1.2 mm) to hold the oocyte.
  - Lists at $301 (FUN 2023).
- **Warner RC-3Z** [R]: footprint 13 × 7.7 cm; narrow bath 27 × 3.2 × 3.2 mm and wide bath 27 × 6.3 × 3.2 mm ("wider bath allowing good electrode access"); threaded holes for the OC-725C bath headstage.
- **Warner RC-26Z**: large open "diamond" bath with two agar-bridge wells for TEV work [R] (catalog p.~50; dimensions not extracted).
- **ALA Xenoplace chamber (Wollmuth design)**: channel with a dimple for the oocyte, two built-in Ag/AgCl pellet reference electrodes, perfusion canula aimed at the oocyte, adjustable suction port, spill-trough pedestal [R].
- **PhISio 3D-printed chamber** (Shogren et al., FUN 2023):
  - 45.74 × 34.74 × 16.4 mm; SLA print at 0.1 mm resolution; about $3 of resin [R].
  - Agar bridges "must be longer than 6 mm"; extraction tunnel angled at 25° [R].
  - Equivalent recordings to the RC-1Z [R].
- **[I]** The bath is a narrow slot (3.2–6.3 mm wide, 2.5–3.2 mm deep) and the oocyte sits in a dimple at the floor. The electrodes must therefore come down steeply (≈45°) into the slot. A shallow approach would hit the slot walls.

### 1.5 Working height / free space under the scope
- Example stereo working distance: Olympus SZ61, **110 mm** (Olympus/distributor specs) [R]. ALA: the dissecting microscope must have "a long enough reach to be positioned over the chamber" [R].
- **[I]** Rough envelope derived from the specs above, not published:
  - The focal plane is near the chamber floor, with the bath surface ~3 mm above it.
  - A 45° electrode whose tip is at the focal plane rises 1 mm per 1 mm of horizontal run. The holder + headstage stack (≈5 cm glass/holder + 5–6.5 cm headstage or handle, see §3) reaches ~70–80 mm up and out from the tip.
  - With ~110 mm of working distance, the objective is far enough up. The tight spots are the electrode stack passing under the objective's outer diameter, and the two stacks passing each other.
  - The manipulator body itself sits ~80–150 mm laterally from the chamber on each side. This is consistent with two magnetic-base stands on a 12 × 24 in plate (Warner TEV700 photo/spec).
  - Mock this geometry up in CAD with your actual scope before fixing the tilt-pivot height.

---

## 2. Manipulators TEVC labs actually use

### 2.1 Models and why
- **Märzhäuser MM33**, also sold as Brinkmann MM-33, Warner MM-33L/R, ALA, and via MCS:
  - Axon Guide: "Due to the large size of the oocyte, a coarse, inexpensive manipulator, such as the Brinkmann MM-33, provides adequate control of movement" [R].
  - npi: "good manual mechanical manipulators are fine. The Märzhäuser MM33 is a proven workhorse for this application" [R].
  - It is bundled in both Warner's TEV700 and ALA/npi's Xenoplace.
- **MM33 specs** (Märzhäuser datasheet Feb 2015) [R]:
  - Travel X 37, Y 20, Z 25 mm. Fine adjustment 10 mm by micrometer screw, 0.01 mm reading; coarse 0.1 mm reading.
  - Aluminium, "anodic coating, black lacquered"; ~650 g.
  - "Control knobs mounted in line on the rear of the micromanipulator"; "several micromanipulators can be set up side by side".
  - Optional **Z-axis stop** that "avoids lowering of the micromanipulator (drift) when working with weighty loads".
  - Right/left versions with ½" clamp or with tilting device. Accessories: magnetic stands M1 (turn-, tilt- and shiftable) and M2 (turn- and tiltable).
  - ASI says clamp 10 or 12 mm and an 80° tilting base [R].
- **WPI M3301** (L/R) [R]:
  - X 37 coarse + 10 mm fine, Y 20, Z 25; vernier 0.1 mm, fine 10 µm; 550 g.
  - "Contact parts … milled from hardened steel"; rack-and-pinion, V-shaped guideways, cross roller bearings.
  - 12 mm clamp (M2) and M3301EH holder; optional M-3 tilting base ($180); $1,700–1,900.
  - Used in TEVC in at least one Bio-protocol (e2224: "magnetic holding stand", WPI M3301, Olympus SZ61, GeneClamp 500B with HS-2A headstages and HL-U holders). That listing comes from a search snippet; the page itself was blocked (HTTP 468).
- **Narishige** (Tritech list) [R]:
  - MM-3: X 40, Y 20, Z 40 mm coarse, X 7 mm fine, 0.75 kg. "Brass knobs on both sides" so one unit serves right- or left-hand use.
  - M-152: X 25 / Y 20 / Z 25 mm, coarse only.
  - MMN-33: 90° rotation about X.
  - Bar mounts are typically 10 mm (MMN-1 "stainless bar (O.D.10mm)"; GJ-1 magnetic stand for 10 mm bar-mount manipulators).
  - No oocyte-specific endorsement was found. The UCSD teaching rig uses a Narishige puller, but its manipulator brand is not stated.
- **Magnetic bases on a steel plate** [R]:
  - Warner MB/B, with a 12 mm main pole.
  - Warner/Kanetec-style table: base 50 × 58 × 55 mm, main pole 12 mm × 176 mm, sub-pole 10 mm × 165 mm, 800 N hold.
  - Steel plate BPM-1 30.5 × 61 × 0.95 cm.
  - WPI M10 magnetic stand has a 12 mm sub-pole to fit the M3301; base plates of 10 lb and 32 lb.
  - I did not find a page explicitly naming Kanetec for TEVC. The Warner magnetic-base table looks like Kanetec MB-series hardware, but that is unverified.

### 2.2 What users like and dislike (evidence found)
- **Likes:**
  - Cheap and adequate for a 1 mm cell (Axon, npi).
  - Side-by-side mounting and rear in-line knobs (Märzhäuser).
  - Tilt and swivel "return the … electrode to the correct location for easy impalement" (ALA, via stops).
- **Drift:**
  - Märzhäuser offers a Z-axis stop for heavy loads [R].
  - WPI has a support article on M3301 "mechanical drift", where an axis "slowly move[s] under its own weight". Z is worst, since it carries the body plus load, and Y drifts when the body is tilted. The fix is spring-steel-on-nylon friction tension rings per axis; over-tightening wears them [R].
  - **[I]** For your design: provide adjustable preload or gibs on each slide, and a Z lock or stop. A tilted unit loads Y and Z off-axis.
- **Ergonomics:** postural strain from long sessions at a stereo scope (Montpellier SOP) [R].
- No forum-style user reviews were found. Treat "likes/dislikes" as limited to these vendor and protocol statements.

### 2.3 Ranges and resolution actually needed
- **[I]** Based on the numbers above:
  - Coarse range on each axis ~20–40 mm (the MM33-class standard).
  - One axial or approach axis with fine control (≤10–20 µm per graduation is plenty) and ≥10 mm stroke.
  - Lockable tilt, and lockable or stoppable yaw.
  - Sub-µm resolution and motorization are unnecessary for oocytes (Axon, npi, MCS distributor note).

### 2.4 Rig-building guides consulted
- Axon Guide ch.5 (oocytes). Axoclamp 900A user guide (TEVC tutorial, mounting, coupling capacitance). Warner OC-725C catalog pages and TEV700. ALA Xenoplace manual. npi TEVC guide. UCSD Physics 173 oocyte manual. STAR Protocols Kv1.2 TEVC (2025). Bio-protocol SLAC1 TEVC (PMC5432015). OpusXpress methods (PMC2886986). Montpellier INRAE TEVC SOP. Norimatsu lab setup page. FUN 2023 PhISio chamber.
- Guan, Chen & Zhang 2013 (Methods Mol Biol 998:79–89) and Stühmer 1992 (Methods Enzymol 207:319–339): only the citations were reachable, not the full text.

---

## 3. Electrode holders and headstages: what the manipulator must clamp

| System | What goes on the manipulator | Mount dimensions [R] |
|---|---|---|
| **Warner OC-725C, voltage side** | Voltage headstage (7250V) with the holder (ESW-F**V, straight, vented, 2 mm jack) plugged straight onto its 2 mm pin. Headstage has a "convenient mounting rod". | Headstage 12.5 mm dia × 5 cm long, 1.8 m cable. Rod dia not stated in the catalog. |
| **Warner OC-725C, current side** | **Only the electrode holder** (E45W-F**VH, 45° body, with handle); a 2 m shielded cable runs to the amp. **No headstage on the manipulator.** | "Mounting Handle 4.8 mm D × 6.3 cm L". |
| Warner E-series holders (generic) | Holder body | Acrylic, **6.3 mm dia**; straight, 45°, 90° bodies; 2 mm pin or jack; glass 1.0/1.2/1.5/1.7/2.0 mm. |
| Warner MHH-25 / MHH-38 holder adapters | Handle that grips a 6.3 or 9.5 mm device; head pivots ±90°, rotates 360° | Handle anodized Al **6.3 mm dia × 6.3 cm**, "will fit most positioners". |
| **npi TEC-03X** potential headstage | Headstage plus holder (TEC-EH, BNC) | Headstage 65 × 25 × 25 mm, grounded. **Holding bar 8 mm dia × 10 cm**. ALA: the rod "is not on the central axis of the electrode", so the user rotates the headstage about the rod in the clamp to aim the tip. |
| npi TEC-03X current headstage | Large box (100 × 60 × 40 mm) on a bracket on the base plate. The manipulator carries a "pipette holder extension" whose cable plugs into it. | Bracket with a thumb screw (ALA). |
| **Axon Axoclamp 900A / GeneClamp** | HS-9A (or HS-2A) headstage with HL-U holder on the headstage | HS-9A 19 × 18 × 57 mm; **dovetail mounting plate** directly on the manipulator head "for maximum mechanical rigidity". HL-U barrel 16 or 28 mm, glass 1.0–1.7 mm. |
| Dagan CA-1B | Not found | Spec sheet not located. |
| Manipulator clamps | — | MM33: ½" (12.7 mm) clamp per datasheet; ASI says 10 or 12 mm. M3301: 12 mm clamp (M2). Narishige bars: 10 mm. |

**[I] Design implication:** the clamp at the end of the approach axis should accept ~4.8 mm to ~12.7 mm round rods. In practice that means split-collet or V-block inserts for 4.8, 6.3 (¼"), 8, 10, 12 and 12.7 mm. Add a dovetail-plate option for Axon headstages. The heaviest on-manipulator load is a small headstage (~50–65 mm long) plus holder, plus cable drag. The 100 × 60 × 40 mm npi current headstage is normally base-mounted, not carried. Let the rod rotate in the clamp, since the npi rod is off-axis.

---

## 4. Grounding, shielding and corrosion for a metal manipulator

### 4.1 Shielding between electrodes (the main TEVC-specific issue)
- Axon Guide [R]: "the electrodes must be shielded in order to reduce capacitive coupling between them". Two ways:
  - "placing a grounded sheet of metal between the two electrodes (making sure that it doesn't make contact with the bath)".
  - A grounded wire wrapped on tubing over the voltage electrode, "as close to the bath as possible".
- Axoclamp 900A [R]:
  - "coupling capacitance as low as 0.01 pF can destabilize the response".
  - The shield "should block all line-of-sight pathways between the two microelectrodes and their holders".
  - Place it "nearer the current-passing microelectrode".
  - A driven shield on the voltage channel is not recommended.
- **[I]** A grounded aluminum manipulator body helps rather than hurts, provided it is actually grounded (see 4.2). An optional mount point for a grounded shield plate between the two electrodes is cheap to add.

### 4.2 Grounding the manipulator
- Scientifica: manipulators are among the few items that stay inside the Faraday cage. "Ground all electrical equipment at one point, not in series" (star ground) [R].
- Campagnola ephys troubleshooting [R]:
  - Possible noise sources "may include micromanipulators, parts (or all) of the microscope".
  - "Anything on the stage that is anodized (or is on an anodized stage) will not be well grounded" and may need its own connection.
  - Bond with "at least 1/4" wide stranded wire strapping".
- Emory crawdad guide: ground anything in the cage that could act as an antenna [R].
- Axoclamp 900A: "The bath should not contact any other ground (e.g., Signal Ground)" [R]. The bath ground goes to the headstage bath input. The npi and OC-725C headstage cases are themselves grounded [R].
- **Anodize is an insulator.** Sulfuric anodize dielectric strength is quoted at ">10 V/µm" to ~40 V/µm on average (finishing.com practitioner thread). A patent cites >200 V for a 25 µm film [R; informal]. Hard anodize, sealing and alloy all change this.
- **[I]** Design implications:
  - Anodizing will electrically isolate stacked parts from one another. Mask a contact pad on each part, or use star washers or a dedicated ground lug, so the whole body bonds to the steel base or plate and to the rig ground.
  - Do not count on anodize as electrical isolation either, since its breakdown is variable.
  - Keep the bath and saline electrically separate from the manipulator: no metal in the bath, and holders are acrylic/polycarbonate.
  - For the 3D-printed prototype, the plastic body is floating. Add a ground wire to any metal clamp or rod, or expect more hum and pickup.

### 4.3 Saline corrosion
- ALA Xenoplace manual [R]: "Since much of the device is made of metal, you will want to wipe up all spills for salt solution as quickly as possible. Once corrosion has had a chance to set it, it can even be a source of electrical noise!"
- npi [R]: salt bridges from spills "may lead to ground loops which can introduce noise or hum". Clean the setup at least weekly.
- Campagnola [R]: salt bridges between chamber and metal platform are a noise source. For frequent spills, use "a thin layer of grease or a rust preventative".
- Literature: anodized and **sealed** 6061 resists 3.5% NaCl much better than bare 6061, but is not immune. Sealing fills the oxide pores, and chloride still pits eventually (Materials 2020, PMC7662489; Int J Electrochem Sci 2023) [R, abstracts only].
- **[I]** ND96/Ringer's is ~100 mM NaCl (~0.6%), below the 3.5% test solution, but drying spills concentrate it.
  - Use a sealed hard-anodize (Type III) on 6061/7075, or a Type II sealed black.
  - Use stainless (303/316) or hardened steel for screws, leadscrews and ways.
  - Avoid bare aluminum-to-stainless joints that sit wet, because of galvanic risk.
  - Add drip edges and no upward-facing pockets near the chamber end.
  - Commercial bodies (MM33) use "anodic coating, black lacquered" [R]. Warner's base plate is powder-coated so it is "impervious to most common spills" [R].

---

## 5. Ergonomics: handedness, fine axis, retract, angle setting

- **Mirrored units are standard.** Every commercial line found is sold as left and right versions (MM-33L/R, M3301L/R, ALA left and right tilt posts with locking knobs on the outboard side) [R]. Narishige MM-3 instead puts knobs on both sides [R].
- **Knob placement:** MM33 puts the "control knobs mounted in line on the rear" [R], away from the chamber, so the hand works behind the unit rather than reaching over the scope stage. **[I]** On a mirrored pair, the fine knob should be on the outboard and rear side, so each hand stays outside the microscope footprint.
- **Which axis is fine:** on the MM33 and M3301 only **X** has fine control (10 mm micrometer) [R]. With the tilting base set to ~45°, X becomes the axial approach direction: UCSD's "fine dial moves … back and forth at a set angle … set at 45º" [R]. The impalement is then a **single-axis, along-the-pipette** motion, which avoids the sideways shear that makes the oocyte slide (UCSD) [R]. **[I]** This matches the user's view that angle plus insert/retract matter more than X/Y. Make the axial (insert/retract) axis the fine one, and leave X/Y/Z as coarse positioning.
- **Quick retract and change of electrode:** ALA adds a **tilt-out stop** and a **swivel-out stop (~90° toward the user)**. You can flip the manipulator out to change pipettes and flip it back to the same position [R]. ALA also notes the manipulators "will remain in the general position most of the time, requiring only small adjustments" [R].
  - **[I]** Consider a repeatable kinematic flip-out or retract (detent or hard stop) separate from the fine axial drive. Alternatively, give the axial axis a long coarse stroke (≥10–15 mm) to lift the tip out of the bath.
- **Tapping:** several protocols impale by tapping the manipulator or knob [R]. **[I]** The fine axis should be stiff enough to transmit a tap but not so springy that the electrode recoils. Backlash in the axial drive matters more than resolution.
- **Angle: continuous plus lock, or detents?**
  - Commercial practice is **continuous adjustment with a clamp lock**: MM33 tilting base up to 80° (ASI). On the ALA post you "tip it to the desired angle then tighten the black clamp", then set a stop ring [R].
  - No source used fixed angle detents.
  - Labs report ~45° but chamber walls, scope and holder style (straight vs 45° body) differ.
  - **[I]** Recommendation: continuous tilt with a positive lock and an angle scale, plus an optional settable stop, so a user can return to "their" angle after flipping out. Do not use fixed detents alone.
- **Rotation of the holder rod in the clamp** is a used degree of freedom (npi off-axis rod, ALA) [R]. **[I]** Let the clamp allow rotation and axial slide before locking.
- **Load and drift:** WPI drift note and the Märzhäuser Z-stop [R]. **[I]** A tilted axial axis has a gravity component along it, so it needs friction preload or a non-backdrivable screw.

---

## Sources (read)
1. Märzhäuser MM 33 datasheet (Feb 2015), via ALA: https://www.alascience.com/products/pdf/MM33_eng.pdf
2. ASI Märzhäuser manipulators page (MM33 80° tilt base, 10/12 mm clamps): https://www.asiimaging.com/?p=4266
3. MCS shop, MM 33 right with tilting device: https://shop.multichannelsystems.com/mm-33-right-with-tilting-device-with-z-axis-stop.html
4. Axon Guide ch.5, Recording from Xenopus Oocytes: https://www.ifsc.usp.br/~reynaldo/eletronica_instrumentacao/axon-guide/GuideCh05.pdf
5. Axoclamp 900A User Guide (mounting, HL-U, coupling capacitance, HS-9A dims): https://neurophysics.ucsd.edu/Manuals/Axon%20Instruments/Axoclamp_900A.pdf
6. Warner Instruments full catalog 2019 (RC-1Z, RC-3Z, TEV700, OC-725C, E-series holders, MHH-25, magnetic bases, BPM-1): https://www.multichannelsystems.com/sites/multichannelsystems.com/files/documents/brochures/Full_Warner_Catalog_e2019.pdf
7. ALA Scientific Xenoplace Workstation manual (2014): https://alascience.com/wp-content/uploads/2020/07/Oocyte-Workstation-Manual.pdf
8. npi TEC-03X product page (headstage sizes, 8 mm × 10 cm bar): https://www.npielectronic.com/product/tec-03x/
9. npi guide to TEVC in Xenopus oocytes: https://www.npielectronic.com/guide-two-electrode-voltage-clamp/
10. UCSD Physics 173/273 Lab Manual for Oocyte Biophysics: https://neurophysics.ucsd.edu/courses/physics_173_273/oocyte_manual.pdf
11. STAR Protocols 2025, Kv1.2 TEVC protocol (45°, 50–150 µm): https://pmc.ncbi.nlm.nih.gov/articles/PMC12661148/
12. Bio-protocol SLAC1 TEVC (PMC5432015): https://pmc.ncbi.nlm.nih.gov/articles/PMC5432015/
13. OpusXpress methods (PMC2886986): https://pmc.ncbi.nlm.nih.gov/articles/PMC2886986
14. Norimatsu lab setup page (45°): https://sites.google.com/atsu.edu/norimatsu-lab/protocols/electrophysiology/setting-up-an-experiment
15. Montpellier INRAE TEVC SOP: https://www1.montpellier.inra.fr/wp-inra/intranetbpmp/wp-content/uploads/sites/13/2020/08/MO_EHEV_TEVC_03_V3-2020.docx
16. Shogren et al. 2023 FUN, PhISio 3D-printed TEVC chamber: https://www.funjournal.org/wp-content/uploads/2023/08/june-21-91.pdf
17. Baumgartner, Islas & Sigworth 1999 Biophys J abstract (~100 µm penetration): https://research.jku.at/en/publications/two-microelectrode-voltage-clamp-of-xenopus-oocytes-voltage-error/
18. WPI M3301 product page: https://www.wpiinc.com/var-3093-manual-micromanipulator
19. WPI, adjusting mechanical drift in the M3301: https://wpiinc.com/blogs/all/how-to-adjust-for-mechanical-drift-in-a-m3301
20. Tritech Narishige mechanical manipulator specs: https://www.tritechresearch.com/narishigemechmanip.shtml
21. Campagnola electrophysiology troubleshooting (grounding, anodized parts): https://campagnola.github.io/electrophysiology/troubleshooting.html
22. Scientifica LabHacks noise reduction: https://scientifica.uk.com/neurowire/labhacks-how-to-denoise-your-rig
23. Olympus SZ61 specs (110 mm WD): https://evidentscientific.com/en/products/upright/sz61-sz51
24. Anodize dielectric strength (finishing.com thread, informal): https://www.finishing.com/34/72.shtml
25. Anodized/sealed 6061 in NaCl (Materials 2020): https://pmc.ncbi.nlm.nih.gov/articles/PMC7662489

### Not reachable or only citations seen
- Guan, Chen & Zhang 2013 MMB 998:79–89 (Springer, abstract only).
- Stühmer 1992 Methods Enzymol 207:319.
- Warner OC-725C manual on manualshive (bot wall).
- bio-protocol.org pages e2224 and e5212 (HTTP 468).
- Biophys J full text (403).
- Dagan CA-1B spec sheet (not found).
- Kanetec-specific TEVC usage (not found).
