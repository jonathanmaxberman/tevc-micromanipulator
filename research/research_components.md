# Micromanipulator: components and design-for-machining research

Prices were gathered on **2026-11-30** in USD unless stated otherwise. Each item has a verification tag:

- **[R]** I read it on the vendor or manufacturer page (Thorlabs and AliExpress pages were rendered in a browser).
- **[S]** It comes from a search-engine summary or snippet and I could not open the page (blocked or JavaScript-only). Treat these as indicative.
- **[J]** Engineering judgment, not taken from a source.

AliExpress prices change daily and include Cyber Monday discounts (the sale ended Dec 3, 2026).

---

## 1. Linear guidance (7–15 mm width)

### 1a. Miniature ball rails: MGN7 / MGN9 (HIWIN MG catalog, G99TE24-2410) [R]
Source: HIWIN MG Series 2025 PDF, https://s3.amazonaws.com/www.motionusa.com/hiwin/2025/MG%20Series-2025.pdf

| Model | H (assy height) | Rail W × H | Block W × L | Rail hole pitch P / bolt | C dyn (kN) | C0 (kN) | Block mass |
|---|---|---|---|---|---|---|---|
| MGN7C | 8 | 7 × 4.8 | 17 × 22.5 | 15 / M2×6 | 0.98 | 1.24 | 10 g |
| MGN7H | 8 | 7 × 4.8 | 17 × 30.8 | 15 / M2×6 | 1.37 | 1.96 | 15 g |
| MGN9C | 10 | 9 × 6.5 | 20 × 28.9 | 20 / M3×8 | 1.86 | 2.55 | 16 g |
| MGN9H | 10 | 9 × 6.5 | 20 × 39.9 | 20 / M3×8 | 2.55 | 4.02 | 26 g |

- **Block mounting holes:** MGN7 blocks are M2 at 12 mm (B) by 8 or 13 mm (C). MGN9 blocks are M3 at 15 mm (B) by 10 or 16 mm (C).
- **Preload classes:**
  - ZF: 4–10 µm clearance.
  - Z0: 0–3 µm clearance.
  - Z1: light preload, 0.02C. Use Z1 for a manipulator.
- **Stiffness (N/µm), Z0 → Z1:**
  - MGN7C: 40 → 80
  - MGN7H: 63 → 134
  - MGN9C: 59 → 110
  - MGN9H: 86 → 165
- **Accuracy classes C / H / P:**
  - Height tolerance: ±40 / ±20 / ±10 µm.
  - Running parallelism for rails under ~150 mm: 12 / 6 / 2 µm.
- **Mounting-surface requirements:**
  - Flatness: MG7 0.025 mm per 200 mm; MG9 0.035 mm per 200 mm. Use 50% of these values for Z1.
  - Max parallelism between two rails with Z1: MG7 3 µm; MG9 3 µm.
  - Max fillet in a shoulder corner: r1 = 0.2 mm (rail side), r2 = 0.2–0.3 mm (block side).
  - Shoulder height beside the rail: E1 = 1.2 mm (MGN7) or 1.7 mm (MGN9).
  - Shoulder height beside the block: E2 = 3 mm.
- **Bolt torque into aluminum:** M2 = 29.4 N·cm; M3 = 98 N·cm.
- **Design consequence [J]:** the rail datum shoulder needs a corner of ≤0.2 mm, which a 1/16" end mill (SendCutSend's minimum radius is 1.587 mm) cannot make. Add a relief undercut or groove in that corner, or skip the shoulder and use dowel pins or a straightedge to locate the rail.
- **Genuine HIWIN price:** no US price shown online, quote only [S]. Lily Bearing (not HIWIN) sells MGN9C Z0 parts at about $110 [S].
- **Clone prices:**
  - A 100 mm MGN9H rail with carriage is listed at $9.95 plus $13.99 shipping (3dprintingcanada) [S].
  - AliExpress: MGN9 400 mm rail plus 4 MGN9H blocks for $39.44 [R].
  - LDO (better-quality clone) sells MGN9H in 300–400 mm lengths, rated Z1 and "Precision H" [S].
  - Clones are not interchangeable with HIWIN parts: the ball diameter and rail profile differ (Duet3D forum, about MGN12) [S].
- **Clone quality [J]:** clones vary from unit to unit. Clean and re-grease the blocks, check for gritty spots, and buy 2–3 blocks per position you need.

### 1b. Crossed-roller guides
- **THK VR1 / VR2 / VR3 and the VRU table [S]:**
  - VR1 rails use M1.4 screws. VR1-30 is THK's ordering example.
  - THK prices are quote-only ("Please contact us").
  - Catalog: https://tech.thk.com/en/products/pdf/en_a07_008.pdf
- **AliExpress clone sets [R]**, from https://www.aliexpress.us/w/wholesale-crossed-roller-guide-miniature.html:
  - VR2-75×13Z set (4 rails + 2 cages, GCr15 bearing steel, 44 mm stroke): $25.39.
  - VR3-50/75/100 sets: from $12.05.
  - VR2–VR6 sets with 18–216 mm stroke: from $20.29.
  - These are the cheapest route to a stiff, preloadable insertion axis. A VR2-75 already covers 25 mm of travel or more.
- **IKO CRWU (an assembled unit):** a CRWU60155 is $1,036.99 at Zoro [S]. That is far beyond this budget, and I found no miniature IKO price.
- **Misumi cross-roller manual stages [S]:**
  - XPG60 high-precision: $264. XCRS60 standard: $189.
  - The E-XPG economy series is made in China.
  - Misumi warns that crossed-roller stages tolerate impact poorly.
  - The Misumi site returned 403, so I could not verify these.
- **Design note [J]:** crossed rollers need one adjustable rail, pushed by side setscrews into a slightly oversized pocket, to set the preload. Their stroke is limited to about half of (rail length − cage length), and the cage creeps over time, so leave margin.

### 1c. Dovetail slides
- **Thorlabs DT12 [R]:** 1/2" (12.7 mm) dovetail stage, 1" square, 8-32 taps, $98.83 (https://www.thorlabs.com/item/DT12).
  - A reseller (Fosco) lists the DT12/M at $155.00, with an M3×0.35 adjuster, a side setscrew lock, and a 1.2 kg horizontal load [R].
- **Velmex A15 UniSlide [S]:** dovetail slide with a 1/4" lead screw at 40 TPI (0.025"/rev) or 20 TPI. Prices are quote-only.
- **AliExpress [R]:** LWX4090 40×90 mm dovetail X slide with micrometer and rack, $17.39 (quality unknown).

### 1d. Ready-made manual stages (as used by DIY builders)

| Item | Price | Travel | Guide | Notes |
|---|---|---|---|---|
| VEVOR LD60-LM XYZ, 60×60 mm [R] | $96.99 | XY ±6.5 mm, Z 10 mm | cross roller | 0.01 mm micrometers; load listed as both 2 and 3 kgf (inconsistent); parallelism 0.03 mm |
| AliExpress XY40 / LY40 40×40 mm XY [R] | $53.99 | not listed (typically ±6.5) | cross rail | Cyber Monday price |
| AliExpress LY40/50/60 XY [R] | $104–120 | n/l | cross roller | |
| AliExpress LX25 / LX30 X-axis [R] | $48.82 | n/l | cross roller | small single axis |
| AliExpress LD25-LM XYZ 25×25 [R] | $116.89 | n/l | | |
| AliExpress LV40/60/80 Z lift [R] | $66.15 | n/l | cross guide | |
| mpositioning T60X-13L [S] | £161.53 | 13 mm | — | left-hand micrometer version |
| Thorlabs T12X miniature [R] | $344.45 (X), $687.65 (XY), $1,035.93 (XYZ) | 12.7 mm | recirculating ball | 0.25 mm leadscrew; 22 N load; 4 µm straightness |
| Thorlabs MS1S [S] | $408 (reseller) | 6 mm | — | |

**Conclusion [J]:** 40 mm Chinese LY/LX stages are the fastest way to get the coarse X/Y axes. Their stock travel (about 13 mm) falls short of the 15–25 mm target, though. Custom X/Y axes built on MGN9H Z1 rails or VR2 crossed rollers give the full travel at similar cost.

### 1e. Commercial manipulators for reference [R]
Narishige prices from Tritech (https://www.tritechresearch.com/narishigemechmanip.shtml):
- MM-3: $1,050.
  - Coarse travel X 40, Y 20, Z 40 mm; fine X 7 mm.
  - 250 µm per knob turn, 10 µm graduations.
  - Knobs on both sides, for left- or right-hand use.
- M-3: $870 (X 50, Y 20, Z 30 mm).
- M-44 (X slide, pivot, tilt): $470.
- M-10 single axis: $260. M-10F fine: $290, at 200 µm/turn.

These set the price-and-performance bar.

---

## 2. Drive screws, micrometers, springs

### Thorlabs fine adjusters [R] (https://www.thorlabs.com/quarter-inch--80-fine-hex-adjusters)
- **1/4"-80 thread (317.5 µm/rev).** Screws are 303 stainless with a 440C ball tip; max axial load 6.8 kg.
  - F25SS series: F25SS050 $5.02, F25SS100 $6.14, F25SS150 $6.79, F25SS200 $8.14, F25SS300 $10.77.
  - Same screw with a fixed knob: FAS100 $7.53, FAS150 $8.20, FAS200 $8.78.
- **Phosphor-bronze bushings:**
  - F25SSN1P (0.63" long) and F25SSN2P: $6.60 each. Bore 0.3395" +0.0005/−0.
  - Thorlabs discourages press fits. Use a slip fit plus epoxy or a nut.
  - N80L5P/6P/7P locking bushings with nut and 2-56 lock setscrew: $11.26 / $12.26 / $13.73. They fit a 0.375" clearance bore.
- **Tapping directly:** drill 0.238" ±0.002" (#B drill), then tap with Thorlabs TAP1480. Thorlabs stresses that the pilot bore must be held tight.
- **Accessories:** F25SSK1 knob $3.14; F25SSK1L large knob $9.94; LN2580 lock nut $10.46; F25SC1 locking collars (5-pack) $37.82.
- **Differential adjuster DAS110: $49.57.**
  - 25 µm/rev over ≥400 µm. Outer thread is 400 µm pitch, inner is 375 µm.
  - Load 5.1 kg; recommended preload 0.5–1 kg.
- **M6×0.25 thread [R]** (https://www.thorlabs.com/hex-adjusters-m6-x-0.25-fine):
  - F6MSS10 $4.61, F6MSS20 $5.91, F6MSS25 $6.25, F6MSS30 $7.05, F6MSS50 $8.97.
  - F6MSSN1P bronze bushing $6.60; F6MSSK1 / K1L knobs $9.97 / $9.85; LN6M25 lock nut $10.46.
  - F6MSSA1 adapter to a 3/8" barrel: $16.32.
  - DAS6M differential adjuster: $57.30.
  - Pilot bore 5.575 mm (tolerance cut off on the page).
- **Other sources:**
  - Thorlabs' price for the F25SS100 ($6.14) is lower than older catalog figures.
  - Thorlabs also sells 1/4"-100 matched adjuster/bushing pairs and 1/4"-170 pairs. I did not price them.
  - Newport AJS100-0.5 [R]: 1/4"-100, 12.7 mm travel, 0.71 µm sensitivity, 9.5 mm shank, side lock, $40.
  - OptoSigma FPSAN [S]: M6×0.25 with a 9.5 mm bush, about $22–24.
  - Eksma 870-0080 [S]: M6×0.25, $24–46.
  - Misumi XBMF stage feed screws [S]: 0.25 mm pitch, about €61–67.

### Micrometer heads
- **Mitutoyo 148-801 [R]:** 0–13 mm, ±2 µm, 9.5 mm plain stem, spindle face SR4. Transcat lists it at $85.91 (also seen at $79.03 and $67.44 on sale). One listing calls it obsolete [S].
- **Mitutoyo 148-308 [S]:** 0–13 mm, 6.35 mm spindle, 3/8" hub, about $60.45 (Zoro).
- **Mitutoyo 153 series, non-rotating spindle [R]** (Penn Tool, https://www.penntoolco.com/mitutoyo-micrometer-heads-series-153-non-rotating-spindle-type):
  - All have a 0.5 mm pitch and a carbide flat face.
  - 153-101 (0–15 mm): $161.95.
  - 153-203 (0–25 mm): $165.95.
  - 153-201 (0–25 mm, ratchet): $168.95.
  - A non-rotating spindle avoids tip scrubbing on the slide pad.
- **Starrett [S]:**
  - V263MRL (0–25 mm): $109 at Transcat.
  - 263MXL: $135.99 at Zoro.
  - 262RL (0–1", non-rotating): $95 on eBay up to about $325 new.
- **AliExpress 0–13 mm heads [R]:**
  - $8.81–$14.82.
  - "MT13-1" 13 mm automation head: $13.55.
  - Listings advertising $1.09 or $1.20 are new-shopper bait.
  - Stem diameter and accuracy are not stated reliably, so measure on arrival.
- **Resolution math [J]:**
  - 0.5 mm/rev micrometer: 25 mm = 50 turns.
  - M6×0.25: 25 mm = 100 turns. Too slow for coarse insertion. Pair it with a release clamp (coarse push and lock), or use a 0.5 mm micrometer for insertion and keep the differential screw for final µm steps.
- **T8 Acme or trapezoidal screws [J]:** 2 mm/rev or more (the common 3D-printer lead is 8 mm). Too coarse for the fine axis. They are acceptable only for coarse X/Y, and only with a lock.

### Return springs [J]
- Follow the DAS110 guidance: 0.5–1 kg (5–10 N) of preload against the screw tip.
- Use two small stainless extension springs mounted symmetrically about the axis, so they create no moment.
- Keep total spring force well below the screw's 6.8 kg rating and the rail's moment ratings.
- Push the screw tip onto a hardened flat (a steel pad or a carbide insert), never directly onto aluminum.

---

## 3. Angle (tilt) axis
- **Off-the-shelf:**
  - Thorlabs RP01 Ø2" manual rotation stage, 360°: $119.18 [R].
  - Thorlabs GN05 goniometer: $179.20 [R]. Its range is only ±15°, so it cannot cover 0–90°.
  - OptoSigma KSP 40 mm rotation stage (360° coarse, ±5° fine micrometer): $275 [S].
  - Edmund 40 mm metric rotary stage: £287 [S]. Misumi RS series: about €361 [S].
- **Recommended DIY pivot [J]:**
  - Use a large-diameter friction disc of 40–60 mm. Lock torque scales with radius, and the disc carries the engraved scale.
  - Clamp it with a split collar or a wedge clamp pulled by an M5 thumbscrew, or with a curved slot plus a clamp screw at a large radius.
  - Run the shaft in two flanged bronze or PTFE-lined bushings spaced at least 2× diameter apart, or in a preloaded back-to-back pair of small angular-contact or deep-groove bearings (e.g. 6700/688 size).
  - For a manual axis that is always locked during use, plain bushings plus a strong friction lock are simpler and drift-free. Bearings only help for smooth adjustment under load.
  - Add hard stops, or dowel holes at 0°, 30°, 45°, 60°, and 90°, for repeatable angles.
  - Engrave the scale, with the laser engraving or marking service from the vendor, or engrave text at least 5 mm high (Hubs guidance).
- **Not researched:** I did not collect bearing prices, so none are given here.

---

## 4. Design-for-machining (aluminum)

### Vendor rules
- **SendCutSend CNC [R]** (https://sendcutsend.com/guidelines/cnc-machining/):
  - 6061-T6 only. Part size 0.5"³ minimum to 7×7×12" maximum.
  - Tolerance ±0.005" (cut and positional). Combined feature variation can reach 0.010".
  - Default edge break 0.010".
  - Minimum internal radius 0.0625" (1.587 mm); minimum cutout 0.125".
  - Internal wall-to-wall fillet ≥ max(cutter radius, wall height ÷ 5).
  - Holes ≤0.5": up to 8×D deep. Larger holes: up to 4×D.
  - Wall thickness ≥ height ÷ 8.
  - Taps available: M2–M12 and #4-40 to 1/2-20. Model holes at the nominal diameter and do not model the threads.
  - Finishes: Type II anodize, media blast.
  - Anodize racking needs a through hole ≥0.125", or a tapped hole of at least 4-40/M3 that is ≥1.5×D deep.
  - No fine-pitch taps (1/4-80, M6×0.25), so install bushings or tap those yourself.
- **Xometry [S]:**
  - Default tolerance ±0.005" for metal.
  - Make internal corner radii about 130% of the cutter radius.
  - Use undercuts (dogbones) where a sharp internal corner is needed.
- **Hubs [R]:**
  - Cavity depth up to 4× width.
  - Vertical corner radius ≥ 1/3 of cavity depth.
  - Minimum wall in metal 0.8 mm (0.5 mm feasible).
  - Hole depth 4× (10× typical).
  - Thread engagement 3×D recommended, 1.5×D minimum.
  - Typical tolerance ±0.1 mm, ±0.02 mm feasible. Default ISO 2768-m/f.
- **Precision features:** any feature that must be held to ±0.02 mm (rail seats, bushing bores) should be called out on a drawing for Xometry or PCBWay. Expect to pay more.

### Threads in aluminum [S]
- Nord-Lock gives a rule of thumb of about 1×D engagement in steel and about 2×D in aluminum.
- An Eng-Tips thread suggests 2.5×D for steel screws in aluminum.
- Use helicoils or Keenserts for frequent disassembly. Clamp screws and the micrometer bushing are reassembled often.
- Watch for galling and galvanic corrosion with steel screws. Use stainless screws plus anti-seize, or anodize the part.

### Anodizing [R]/[S]
- **Thickness (anodizing.org, per MIL-A-8625) [R]:**
  - Type II: 1.8–25.4 µm.
  - Type III: 12.7–115 µm. The coating penetrates the base metal about as much as it builds up.
- **Growth per side [S]:** Type II grows about 33% of its thickness outward (67% penetrates). Type III grows about 50% outward.
  - Example: a 50 µm Type III coat adds about 25 µm per surface, so a bore shrinks by about 50 µm.
- **Practical rules [J]:**
  - Mask, or plug after anodizing, the precision bores (bushing bores, dowel holes) and fine threads.
  - Ream or tap after anodizing, or size the features for the growth.
  - Type III is the choice for surfaces that rub, such as clamp faces and the tilt friction disc.
  - Hard anodize is not a substitute for a steel rail under rolling elements.

### Galling and sliding [S]/[J]
- **Galling** is adhesion followed by tearing. Soft metals gall more readily, and like-on-like metal pairs are among the worst [S] (Wikipedia; McMaster's aluminum-bronze gibs are sold as galling-resistant).
- **Rule [J]:** never run bare aluminum on aluminum as a sliding way. Use one of:
  - steel rails (MGN or VR),
  - a dovetail with a brass, bronze, or PTFE/UHMW gib against hard-anodized aluminum,
  - or steel or carbide wear pads under screw tips.

### Material [S]
- **6061-T651** is the default: stretched for stress relief and the best value. Sandia reports even T651 distorts when heavily machined.
- **7075-T651** is about 80% stronger, but costs more and is harder on tools. Stiffness is the same (E ≈ 69–72 GPa for both), so 7075 adds no stiffness. Use it only for thin flexure or clamp parts that see high stress.
- **MIC-6 cast plate** is fully stress-relieved and stays flat when machined.
  - McMaster lists thickness tolerance ±0.005" and flatness 0.005–0.015".
  - It is weaker than 6061 and its threads strip more easily, so use inserts.
  - Good for the base plate and rail-mounting plates.
- **Machining practice [J]:** rough the part, let it relax, then finish it, especially the rail seats.

### Dowels and repeatable assembly [J]
- Use two Ø2–3 mm hardened dowels per joint: one in a round reamed hole, one in a slot or diamond-relieved hole. Bolts clamp; dowels locate.
- At the hobby or SendCutSend tolerance of ±0.127 mm, drill dowel holes under size and ream them yourself, or match-drill the mating parts together.
- On a hobby CNC, expect ±0.05 mm or worse and flatness of about 0.02–0.05 mm over 100 mm without fly-cutting.
- Fly-cut or lap the rail-mounting faces to meet HIWIN's Z1 flatness: about 0.012 mm over 200 mm for MG7, about 0.018 mm for MG9.

---

## 5. 3D-printed prototype that carries over to the machined part
- **Heat-set inserts:** CNC Kitchen publishes the hole diameter D2 and minimum wall W for M2–M10 inserts on a poster image I could not read [S]. Make blind holes about 1 mm deeper than the insert. Install at print temperature +10 °C (Prusa) [S].
- **Pull-out data conflicts:**
  - One M3 test found a plain screw, an insert, and a helicoil all failed near 120 kg.
  - Another reported PLA inserts at 205 kg versus 163 kg for tapped holes.
  - Cheap inserts did worse than screws threaded directly into undersized holes (Hackaday) [S].
  - Use inserts only where the joint is reassembled.
- **Carry-over rules [J]:**
  - Use metric M2/M3 screws everywhere (MGN7 rail bolts are M2, MGN9 bolts are M3), so one fastener set fits both versions.
  - Use the same bronze bushings (F25SSN1P / F6MSSN1P) in both versions. In PLA, epoxy them into a reamed or drilled 0.3395" bore. Do not print fine threads.
  - In print, mount rails onto a bonded steel or aluminum strip, or onto an insert pattern. PLA is not flat enough for Z1 rails and will creep under preload. PETG creeps less at room temperature than PLA does under sustained load.
  - Print crossed-roller pockets oversized and set preload with setscrews into heat-set inserts. The same geometry machines directly.
  - Print dovetails at 45° to 60°, with a separate gib strip and setscrews. Keep the dovetail axis in the XY print plane for accuracy.
  - Design the left-hand and right-hand versions as mirror pairs of only a few parts:
    - keep the insertion and tilt modules symmetric,
    - put tapped holes on both faces of the X/Y carriage,
    - mount the knobs on whichever side faces outward.

---

## 6. Mounting standards
- **Thorlabs 1/2" post system [R]:**
  - TR2 Ø1/2" post, 2" long, 8-32 setscrew top / 1/4"-20 tap bottom: $6.31.
  - PH2 post holder: $9.58.
  - Metric equivalents are TR50/M and PH50/M (not priced).
- **Breadboards:** M6 on a 25 mm grid, or 1/4"-20 on a 1" grid. These are industry standards [J]. Add both patterns, or slots, to the base.
- **Magnetic bases:**
  - Kanetec MB-B [S], from a Monotaro snippet only: 800 N (80 kgf), base 50×58×55 mm, 1.4 kg, ¥2,638 in Japan. Kanetec rates holding force on 10 mm ground SS400 steel.
  - Noga DG61003 [S]: 176 lb; takes 6 mm, 8 mm, or 3/8" stems; $131.99–$139.95.
  - Noga NF61003 [S]: 70 lb, M5 thread; $73.90 at Shars.
  - Mount the manipulator through an adapter plate with M6/M8 tapped holes, and check the base's real thread before ordering.
- **Electrode-holder clamps:**
  - WPI electrode handles [R]: 2505 is 6.3 mm (0.25") for WPI and Märzhäuser manipulators; 5444 is 4.8 mm (0.1875") for Narishige and Zeiss; both 8-32 thread.
  - Narishige [R]: MM-3 mounts on a 12 mm rod; the MMN-1 kit uses a 10 mm OD rod; P-1(b) is 12 mm. The Narishige M-3 accepts 7–14 mm holders [S].
  - Molecular Devices (Axon) HL-U holder diameter: not found.
  - **Recommendation [J]:** a split V-clamp or a collet bore that covers about 4.8–12 mm, with swappable bushings for 4.8, 6.3, 8, 10, and 12 mm.

---

## Sources (opened or rendered)
HIWIN MG catalog PDF; Thorlabs 1/4"-80 and M6×0.25 adjuster pages, DT12, miniature stages, TR2, PH2, GN05, RP01 (thorlabs.com, browser-rendered); Newport AJS100-0.5; Transcat Mitutoyo 148-801; Penn Tool Mitutoyo 153 series; VEVOR LD60-LM; Fosco DT12-M; Tritech Narishige price list; WPI electrode-holder catalog; SendCutSend CNC guidelines; Hubs CNC design guide; anodizing.org reference guide; AliExpress searches (crossed roller, micrometer head, LY40 stages).

Search-snippet only, not opened: Misumi (403), THK, IKO/Zoro, Velmex, Kanetec/Monotaro (403/refused), Noga/Penn Tool, Starrett, OptoSigma, Eksma, Edmund (403), Xometry, Nord-Lock/Eng-Tips threads, finishing.com/NASA anodize split, MIC-6/McMaster, Sandia 6061/7075, Hackaday/CNC Kitchen inserts.
