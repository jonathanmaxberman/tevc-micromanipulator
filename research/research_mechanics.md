# Manual mechanical micromanipulators: mechanics, rigidity and drift

Research notes for designing a manual 3-axis micromanipulator for Xenopus oocyte TEVC. The plan is a 3D-printed plastic prototype first, then a CNC-machined aluminum part. These notes start from the shortcomings of Thingiverse thing:6242578: a lead screw with captive nuts drives a printed slider in a printed guide, and the result is not rigid enough.

Compiled 2026-11-30. Each spec below names the page it came from. Labels used throughout:
- **[read]**: taken from a manufacturer or primary page I opened.
- **[secondary]**: taken from a reseller page or a search snippet only.
- **[calc]**: my own arithmetic.
- **[unverified]**: could not be confirmed.

Note: Thingiverse returned 403 / Cloudflare to automated fetches, so I could not read the 6242578 page itself.

---

## 0. Key takeaways for the design

1. **The commercial benchmarks use rolling-element guides, not printed sliding guides.**
   - Märzhäuser's MM33 page says its manual manipulators "are equipped with precise and stable cross roller bearings" [read].
   - The Sutter MM-33 is the same 37/20/2x mm kinematics, possibly the same OEM [unverified]. Its sheet says "Stainless steel cross-loaded roller bearings … pre-loaded rollers are set at 90 degrees to the hardened steel guides" [read].
   - WPI's M3301 page: "The rack-and-pinion drive, V-shaped guideways and cross roller bearings ensure smooth movement … without drift, side play, backlash or sticking" [read].
2. **Split coarse and fine motion.** Classic TEVC manipulators (MM33/M3301, Narishige MM-3, M-3333, MN-153) all do this:
   - Coarse: rack and pinion, read to 0.1 mm on a vernier scale.
   - Fine: a separate micrometer-screw slide on the electrode (X / approach) axis only. It has about 7–10 mm of travel at 250 µm per knob turn, with 5–10 µm graduations.
   - Y and Z are coarse only.
3. **Drift in these units is a gravity and friction problem, not a screw problem.** Remedies:
   - Friction-tension rings on the coarse knobs (WPI drift procedure, Narishige MM-3 "tension adjustment").
   - A mechanical Z-axis stop (Märzhäuser "Z-axis stop avoids lowering of the micromanipulator (drift) when working with weighty loads").
   - A spring-loaded lead screw against a solid stop (Siskiyou MX110/MX160/MX1641 "ensures drift-free operation").
4. **Drive the carriage through a ball tip pressed against a hardened flat, preloaded by springs.** Newport: "Springs press the carriage against the screw tip to make good contact and to preload the screw to eliminate backlash", and fine screws "have a ball tip to reduce wear and minimize undesirable lateral motion" [read]. This decouples screw wobble from the carriage. A captive nut rigidly built into the slider does not.
5. **Numbers to design to.**
   - Coarse travel: X 25–40 mm, Y 12–30 mm, Z 20–35 mm.
   - Fine: about 7–10 mm on the approach axis at 250 µm per turn. That is the M-3333/MM-3/MN-153 figure, and M3×0.25 or M6×0.25 pitch screws give exactly this.
   - Graduations: 5–10 µm.
   - Approach angle: settable, typically around 45° for TEVC (UCSD lab manual). Tilting devices on commercial units cover 0–70° (Sutter) and 80° (ASI/Märzhäuser).

---

## 1. Survey of classic manual manipulators

### 1.1 Märzhäuser MM 33 (the TEVC workhorse) and its rebrands

**Märzhäuser MM 33** [read]
- Datasheet, issue July 2026: https://products.marzhauser.com/Datenblaetter/EN/00-42-10X-0000_00-0042-01X8-0000_MM_33_EN.pdf. The older Feb 2015 issue is at https://www.alascience.com/products/pdf/MM33_eng.pdf.
- Travel: X 37 mm, Y 20 mm, Z 25 mm. Fine adjustment: 10 mm.
- Coarse adjustment reads to 0.1 mm. Fine adjustment is "by micrometer screw with 0.01 mm reading accuracy".
- Body: aluminium, "anodic coating, black lacquered". Weight about 650 g.
- "control knobs mounted in line on the rear … several micromanipulators can be set up side by side".
- Optional Z-axis stop (00-45-201-6000) "avoids lowering of the micromanipulator (drift) when working with weighty loads".
- **Handedness:** sold as separate right-sided and left-sided part numbers:
  - clamp ½″: 00-42-101 (R) / -102 (L)
  - clamp Ø10 mm: 00-0042-0108 (R) / -0118 (L)
  - clamp Ø12 mm: 00-0042-0128 (R) / -0138 (L)
  - tilting device: 00-42-103 (R) / -104 (L)
- **Mounting:** clamp onto a rod, Magnetic stand M1 ("turn-, tilt- and shiftable"), Magnetic stand M2 ("turn- and tiltable"), or tilting device 00-49-903-6000.
- Category page: "Manual micromanipulators from Märzhäuser … are equipped with precise and stable cross roller bearings which still work without any noticeable wear after many years of intensive use." https://products.marzhauser.com/en/data/micromanipulators-c45

**ASI (Märzhäuser distributor)** [read]
- Sources: https://www.asiimaging.com/downloads/datasheets/Micromanipulators-Datasheet-Web.pdf and https://www.asiimaging.com/?p=4266
- Same 37/20/25 mm travel and 10 mm fine travel.
- "supplied with either a 10 mm or a 12 mm clamp … An 80° tilting base is offered as an option."
- "commonly used … for injecting … oocytes, zebrafish, and other embryos."

**Sutter MM-33 / MM-33A** [read]
- Sources: archived 2009 sheet at https://alascience.com/products/pdf/MM-33.pdf, current page at https://www.sutter.com/MICROMANIPULATION/mm33.html
- Guides: "Stainless steel cross-loaded roller bearings … low friction and smooth linear motion with a minimum of side play. The pre-loaded rollers are set at 90 degrees to the hardened steel guides ensuring constant contact and accuracy."
- Drive: "This precise rack and pinion drive gives stable, drift free movement with minimal backlash."
- "The controls are placed one above the other which makes for less hand movement."
- Scales: "calibrated in 0.10mm increments and the fine micrometer adjustment for the X-axis thrust is calibrated at 0.01mm with estimates to 5µm."
- Optional rotating base: about 120° horizontal rotation with a positive stop and quick release for pipette changes, plus 0–70° vertical tilt.
- Optional "tiltable X-axis allows the fine axis to be tilted up to 45 degrees". Optional vertical lock.
- Travel: X coarse 37 mm, X fine 10 mm, Y 20 mm, Z 20 mm. That is 20 mm on the Sutter sheet vs 25 mm for Märzhäuser.

**WPI M3301R / M3301L** [read]
- Product page: https://wpiinc.com/var-3093-manual-micromanipulator
- Mechanism: "The rack-and-pinion drive, V-shaped guideways and cross roller bearings ensure smooth movement … without drift, side play, backlash or sticking."
- Travel and resolution: X fine 10 mm @ 0.01 mm; X 37 mm @ 0.1 mm; Y 20 mm @ 0.1 mm; Z 25 mm @ 0.1 mm.
- Variants: M3301R, M3301L, M3301-M3-R and M3301-M3-L (M-3 tilting base). These are separate right- and left-hand builds.
- Supplied with a 12 mm clamp (M2). The M3 base needs an optional 5 lb weight (WPI #5464), per the manual excerpt on ManualsLib (https://www.manualslib.com/manual/1926544/Wpi-M3301.html).
- The identical specs strongly suggest this is a Märzhäuser MM33 OEM [inference, not stated by WPI].
- **Drift procedure** (https://wpiinc.com/blogs/all/how-to-adjust-for-mechanical-drift-in-a-m3301) [read]:
  - Drift = "slow movement of an axis under its own weight".
  - Each coarse knob has an outer adjustment ring that compresses "spring steel and nylon friction components".
  - To adjust: loosen the locking set screw, turn the ring to increase drag, then re-lock.
  - Z is the most drift-prone because it carries the whole body.
  - Manual text: "Adjustment is somewhat arbitrary"; over-tightening wears the friction parts.
  - **Design implication:** rack-and-pinion coarse axes are not self-locking. Anti-drift comes from added friction drag plus (Märzhäuser) a hard Z stop.

**ALA Scientific "Xenoplace" TEVC workstation** [read]
- Manual: https://alascience.com/wp-content/uploads/2020/07/Oocyte-Workstation-Manual.pdf
- "The typical Xenoplace set-up consists of the TEC amplifier from npi and two MM33 manipulators mounted on a base plate." A right MM-33 and a left MM-33 are used, one per electrode.
- Each MM-33 slides onto a shaft with a pin-in-slot tilt stop. "Loosen the black clamp at the base of the manipulator, tip it to the desired angle then tighten", then set a stop ring. That gives repeatable "tilt-in"/"tilt-out" positions for electrode changes.
- The post base has a swivel stop, with the "out position" about 90° toward the user.
- **Good model for the user's mount:** a post with a tilt clamp and stop rings, so the electrode can be tilted out and returned to the same place.

**Image URLs (Märzhäuser family)**
- MM 33 right, ½″ clamp + Z stop (Märzhäuser): https://products.marzhauser.com/Produkt%20Bilder/473/image-thumb__473__galleryLightbox/00-42-101-0000_web.bc04caa0.jpg
- MM 33 with tilting device: https://products.marzhauser.com/Produkt%20Bilder/474/image-thumb__474__grid/00-42-103-0000_web.7be1b782.jpg
- MM 33 left, 10 mm clamp: https://products.marzhauser.com/Produkt%20Bilder/817/image-thumb__817__grid/00-0042-0118-0000_web.435226c6.jpg
- Tilting device alone: https://products.marzhauser.com/Produkt%20Bilder/484/image-thumb__484__grid/00-49-903-6000_web.ba3e159b.jpg
- Magnetic stand M1: https://products.marzhauser.com/Produkt%20Bilder/481/image-thumb__481__grid/00-49-901-6000_web.79a6bfe5.jpg
- Z-axis stop: https://products.marzhauser.com/Produkt%20Bilder/827/image-thumb__827__grid/00-45-201-6000_web.ea72a3ac.jpg
- Sutter MM-33: https://www.sutter.com/hs-fs/hubfs/WEB%20-%20Product%20Images/MM-33.png
- WPI M3301 gallery, including the side views that best show slide stacking:
  - https://wpiinc.com/cdn/shop/files/m3301l_d6bc161c-ec4e-4a1b-b28b-5895d634e098.jpg
  - https://wpiinc.com/cdn/shop/files/m3301l-side_95dfbf3b-732c-4f18-bed5-bfe1d9b89ee9.jpg
  - https://wpiinc.com/cdn/shop/files/m3301l-side2_1_a4b909f0-9d4a-4456-89f3-42ed813f04f2.jpg
  - https://wpiinc.com/cdn/shop/files/m3301-tilt-base_1_1_56b0dbd0-d316-4879-afd3-99e5fcaa4c6c.jpg
  - https://wpiinc.com/cdn/shop/files/m3301-m3_r_0f8b13ba-3e84-4d0f-bf9a-0f2ebe471db5.jpg
  - https://wpiinc.com/cdn/shop/files/m3301_1_d6af8890-5d4a-4c0f-8809-24fa55de5a13.jpg
- ASI photo, MM33 at left: https://www.asiimaging.com/wp-content/uploads/2015/09/manipulator-photo-01-1000x430.jpg

### 1.2 Narishige (official catalogue pages, read)

Image base URL: `https://products.narishige-group.com/individual/<MODEL>/<file>`. The page uses `<base href>`, so the relative paths resolve there; I verified them.

| Model | Axes | Coarse travel (mm) | Fine | Per knob turn / graduation | Mount | Weight | Notes |
|---|---|---|---|---|---|---|---|
| **MM-3** (electro) | XYZ coarse + 1-axis fine along electrode | X30 Y20 Z35 | X 7 mm | 250 µm/rev, 10 µm min grad. | GJ-8 magnetic stand (Ø12 bar) | 790 g, 105×70×145 | "Coarse movement uses a rack and pinion mechanism"; handles on both sides of X and Z suit L or R users; "tension adjustment" stops handle dropping under own weight |
| **M-3333** (electro) | XYZ coarse + X fine | X40 Y12 Z30 | X 7 mm | 250 µm/rev, 10 µm | X-4 X-block + GJ-8 | 340 g, 126×43×145 | thin profile |
| **M-152** (injection) | XYZ coarse only | X25 Y20 Z25 | none | – | bar mount; B-8B ball joint sets angle | 320 g | ball joint can be replaced by hydraulic MMO-220A/C |
| **MN-153** | XYZ coarse + X fine | X25 Y20 Z25 | X 8 mm | 250 µm/rev, **5 µm** grad. | bar mount, B-8B ball joint | 330 g | "M-152 + fine X" |
| **MN-151** | XYZ coarse + Z fine + XY joystick | X25 Y20 Z25 | Z 8 mm | 250 µm/rev, 5 µm; joystick 1:150–1:15 | bar mount, ball joint | 470 g | |
| **MMN-1** | XYZ coarse | X30 Y30 Z30 | – | – | pillar adaptor | 530 g | carrier for MHW-103 hydraulic |
| **GJ-8** magnetic stand | – | – | – | – | pillar Ø14×175, bar Ø12×165, magnet 50×80×55 | 1.6 kg | for Ø12 bar manipulators |
| **GJ-1** magnetic stand | – | – | – | – | pillar Ø12×175, bar Ø10×165 | 1.5 kg | for Ø10 bar manipulators |

Pages: https://products.narishige-group.com/group1/MM-3/electro/english.html, …/M-3333/electro/…, …/M-152/injection/…, …/MN-153/injection/…, …/MN-151/injection/…, …/MMN-1/electro/…, …/GJ-8/electro/…, …/GJ-1/injection/…

Third-party listing discrepancy: Tritech lists MM-3 coarse X as 40 mm, while Narishige's own page says 30 mm.

**Not found:** I could not find a current Narishige page for M-44 or MMN-3. Their specs are unverified, and these models may be discontinued. An old Narishige/Olympus brochure (alanwood.net PDF) only confirmed M-152 coarse working distances of 25/20/25 mm.

**Narishige images**
- MM-3: https://products.narishige-group.com/individual/MM-3/MM-3.jpg
- MM-3 mounting example: https://products.narishige-group.com/individual/MM-3/MM-3_sample.jpg
- MM-3 system diagram: https://products.narishige-group.com/individual/MM-3/system.en.gif
- M-3333: https://products.narishige-group.com/individual/M-3333/M-3333.jpg and https://products.narishige-group.com/individual/M-3333/M-3333_sample.jpg
- M-152: https://products.narishige-group.com/individual/M-152/M-152.jpg
- MN-153: https://products.narishige-group.com/individual/MN-153/MN-153.jpg
- MN-151: https://products.narishige-group.com/individual/MN-151/MN-151.jpg and the annotated https://products.narishige-group.com/individual/MN-151/MN-151_en.jpg
- MMN-1: https://products.narishige-group.com/individual/MMN-1/MMN-1.jpg
- GJ-8: https://products.narishige-group.com/individual/GJ-8/GJ-8.jpg
- GJ-1: https://products.narishige-group.com/individual/GJ-1/GJ-1.jpg

### 1.3 Siskiyou (official pages, read)

Siskiyou defines "Minimum controllable motion" as "BASED ON 1° OF ADJUSTMENT SCREW ROTATION". **Caution:** their numbers do not follow arithmetically from the stated pitches [calc]:
- 80 TPI = 317.5 µm/rev = 0.88 µm per degree, yet MX10 is quoted at 5 µm.
- 40 TPI = 635 µm/rev = 1.76 µm per degree, yet MX1641 is quoted at 5 µm.

Treat their figures as practical, not geometric.

| Model | Guide | Drive | Travel | Res. claim | Handedness / angle |
|---|---|---|---|---|---|
| **MX10** | "miniature dovetail slide uses an adjustable spring-loaded gib design. This feature ensures stability and straightness of travel" | "precision 80TPI lead screw" (DT100 stages) | 10 mm all 4 axes | 5 µm | R/L options; 4th (probe) axis "set at any angle through 360°"; dovetail mounting rail with stop for repeatable placement; max load 0.5 lb |
| **MX130** | "Ball-slide" | coarse: "Two-and-a-half turns of the coarse adjustment knob will fully retract the device" (42 mm, about 17 mm/rev [calc]); fine 3 mm | X 42 coarse / 3 fine | X fine 5 µm | R/L models; angle set by locking screw; RTC-0.5 rotary base |
| **MX160** | ball bearing | "spring-loaded lead screw design against a solid stop, which ensures drift-free operation"; "fast-pitch" screw | 22 mm/axis | 10 µm | R/L; top stage tilts 360°; max load 2 lb |
| **MX110** | ball bearing | same spring-loaded screw vs solid stop | 22 mm | 10 µm | tilt 0–90° |
| **MX1641** | crossed roller | "40TPI screw drive"; "lead screws are spring-loaded against a solid stop to ensure drift-free operation" | 20 mm | 5 µm manual; **backlash <5 µm**; ±2 µm p-p accuracy | probe axis 0–180° |
| **MX310** | Huxley flexure fine + MX110 coarse | 100 TPI fine, 20 TPI coarse | 22 coarse / 2 fine | 10 µm / 0.1 µm | probe angle 0–90° |

- Pages: https://www.siskiyou.com/mx10-series-manipulator/ , /mx130-series-manipulator/ , /mx160-series-manipulator/ , /mx110-series-manipulator/ , /mx1641-series-manipulator/ , /mx310-series-manipulator/
- **MX100 series:** I found no page for it. It is unverified and may be a misremembered name for MX110/MX130/MX160.
- **Images:**
  - MX10R photo: https://cdn11.bigcommerce.com/s-p4r27vn1d8/content/product_image_library/15320000E.jpg. I viewed it: three stacked black-anodized dovetail stages with colour-coded knobs, a rotary 4th axis and a dovetail mounting rail. Also https://cdn11.bigcommerce.com/s-p4r27vn1d8/images/stencil/1280w/products/237/1835/327e4a7e-747e-443d-b65c-b309b9b64ba7_MX10__86289.1739848221.jpg
  - MX130: https://cdn11.bigcommerce.com/s-p4r27vn1d8/content/product_image_library/15370000E.jpg
  - MX160: https://cdn11.bigcommerce.com/s-p4r27vn1d8/content/product_image_library/14590000E.jpg
  - MX1641: https://cdn11.bigcommerce.com/s-p4r27vn1d8/images/stencil/1280x1280/products/241/1697/b99481e1-e8d3-4bdb-9c14-21c8215a8b90_MX1641__53564.1739848224.jpg
  - MX110: https://cdn11.bigcommerce.com/s-p4r27vn1d8/images/stencil/1280x1280/products/238/1796/b4a1b142-4cfa-430b-acb8-8d8f4820f852_MX110__56627.1739848222.jpg
  - MX310: https://cdn11.bigcommerce.com/s-p4r27vn1d8/images/stencil/1280x1280/products/242/1731/c9d197de-c516-4eb1-9c8f-3e4d950fe20e_MX310%2520SERIES__57374.1739848225.jpg
  - Each Siskiyou page also links a "Drawing" and a "3D Model" download (e.g., 15320000E for MX10). These are good for proportions.

### 1.4 Other makers

- **Kopf stereotaxic manipulators** [secondary, Bilaney reseller listing, Models 1760/1760-61]:
  - "calibrated dial – 10 micron increments, 1.0 mm of travel per revolution" on X and Z.
  - 0.1 mm vernier on Y.
  - https://bilaneyquote.ecwid.com/Micro-Manipulators-Models-1760-1760-61-Manipulator-10-micron-resolution-p129386728
- **Singer Instruments MK1** [secondary]: a counterbalanced 3D pantograph that moves the tool in the same directions as the hand. It is not a screw/slide design.
  - https://singerinstruments.zendesk.com/hc/en-gb/articles/360018795977
  - Science Museum records of 1950s Singer units: https://collection.sciencemuseumgroup.org.uk/objects/co116979
- **Leitz / Brinkmann:** not found. The only lead was historical (Chambers/Leitz c.1926 at https://utsic.utoronto.ca/?p=191). Brinkmann was largely a US distributor of Leitz instruments [unverified]. No usable specs were found.
- **Prior:** no Prior micromanipulator documentation was found [unverified].
- **Line Tool Co.:** nothing was found under that name [unverified].
- **Kanetec magnetic bases** (MB series, ON/OFF lever) [secondary]:
  - Holding power is rated on SS400 steel, 10 mm thick, ground surface. I did not find an MB-B force number.
  - Comparable stands: OptoSigma MB-S40 198 N, MB-PH 490 N.
  - https://www.directindustry.com/prod/kanetec/product-14832-1331889.html , https://sea.optosigma.com/en_sg/bases/optical-bases/magnet-base/mb-s40.html
  - Narishige GJ-1/GJ-8 (above) use a 50×80×55 mm magnet block.

### 1.5 Patterns across the commercial units
- **Handedness:**
  - Märzhäuser, WPI, Siskiyou: separate mirror-image R and L builds. The fine (approach) axis and knob bank sit on the side away from the microscope, and both electrodes approach the oocyte from opposite sides.
  - Narishige MM-3 instead puts coarse handles on both sides of X and Z.
  - For a CNC design, make the body symmetric so the same parts assemble mirrored. In practice that means swapping which face the fine slide and knobs mount to.
- **Angle setting:** none of the TEVC units has an angle adjustment in the slide stack itself. Instead:
  - a ball joint (Narishige B-8B),
  - a tilting device or base on the rod (Märzhäuser 80°, Sutter 0–70°, ALA tilt clamp with stop ring), or
  - a rotary 4th axis (Siskiyou).
  - With a tilted mount, the fine X axis moves the electrode along its own axis ("linear approach").
- **Mount:** Ø10 / Ø12 mm / ½″ rod clamp onto a magnetic stand (GJ-1/GJ-8, Märzhäuser M1/M2) or onto a base-plate post (ALA).

---

## 2. Precision mechanics principles

### 2.1 Guide types (Newport tech guide; Burge/Univ. Arizona lecture notes) [read]

Sources: https://www.newport.com/n/linear-translation-stage-technology-guide , https://wp.optics.arizona.edu/optomech/wp-content/uploads/sites/53/2016/08/23-stages-1.pdf

Burge's table:

| | Dovetail | Ball bearing | Crossed roller | Flexure |
|---|---|---|---|---|
| Cost | Low | Moderate | High | Mod–High |
| Friction | High (0.25–0.35) | Low (0.002) | Low (0.003) | None |
| Stiffness | High | Low | High | High |
| Range | Large | Moderate (<400 mm) | Moderate | Small (1–2 mm) |
| Contamination immunity | High | Moderate | Low | Very high |

- **Dovetail:** "relatively high stiction, and their friction varies with translation speed", which makes precise control difficult. Fine for coarse positioning. Siskiyou still uses it with a "spring-loaded gib" on the MX10.
- **Ball on hardened rods / V-grooves:** "The guide ways are externally loaded against the balls to eliminate unwanted runout." Very smooth, small controllable steps. Point contact means lower load and stiffness. Gothic-arch races improve this.
- **Crossed roller:** "all of the advantages of ball bearings with higher load capacity and higher stiffness … replacing the point contact of a ball with the line contact of a roller". It requires careful assembly.
- **Flexure:** zero friction and stiction, but travel of only a few mm with arcuate parasitic motion. It suits a fine stage stacked on a coarse stage (the Siskiyou MX310 "Huxley flexure" pattern).
- Newport also notes that most ball slides make 4-point contact at 45°, which causes differential slip (https://www.newport.com/stage-components-considerations).

### 2.2 Commercial off-the-shelf guide options for the build

**HIWIN MGN9** (MG Series 2025 catalogue: https://s3.amazonaws.com/www.motionusa.com/hiwin/2025/MG%20Series-2025.pdf) [secondary, via search extraction of the catalogue]
- Preload classes:
  - ZF: slight clearance, 4–10 µm
  - Z0: 0–3 µm, reduced play / very light preload
  - Z1: light preload, 0–0.02 C
- Radial rigidity: MGN09C 37 (Z0) / 48 (Z1) N/µm; MGN09H 56 / 73 N/µm.
- **Specify Z0 or Z1, not ZF.** The ZF clearance alone is about the whole TEVC resolution budget.

**IKO miniature crossed-roller ways (CRWG, anti-creep cage)** [secondary]
- Preload is set with side adjusting screws, working from the middle of the way outward. "Zero-clearance or slight-preload" is preferred, since excess preload damages the raceways.
- CRWG has a rack-and-pinion cage to stop cage creep.
- https://www.coolenbearings.com/iko/crossed-roller-guide/how-mount-iko-crossed-roller-way-guides
- **Cage creep matters on a manual stage that is often driven over short strokes.** An anti-creep cage stops the roller cage walking to one end.

### 2.3 Drive, preload and backlash
- **Newport:**
  - "Springs press the carriage against the screw tip to make good contact and to preload the screw to eliminate backlash."
  - Fine adjustment screws use rolled threads at 80–127 TPI, allow "sub-micron adjustments" and "have a ball tip to reduce wear and minimize undesirable lateral motion".
  - Standard metric micrometer heads use 50 threads per 25 mm (0.5 mm/rev) with a 10 µm scale, 1 µm with a vernier.
  - Differential micrometers: 1/P_eff = 1/P1 − 1/P2.
  - Nut preload options: "an external spring" or "a double nut with a spring in between".
  - Lead screws are self-locking; ball screws are not, which matters for vertical axes.
- **Siskiyou:** the lead screw is "spring-loaded against a solid stop", i.e. axially preloaded so the screw's own end float cannot let the carriage creep. MX1641 is quoted at backlash <5 µm.
- **Push vs pull:** in the ball-tip design the screw only pushes. Return springs (or gravity on Z) keep the carriage on the tip, which gives zero backlash as long as the spring force exceeds friction plus load. This is my synthesis of the Newport/Siskiyou statements. Design the springs to exceed the slide friction plus electrode cable drag with margin.
- **Decoupling screw wobble:**
  - Mitutoyo micrometer-head guidance: "When a micrometer head is used as a feed device, a spherical face can minimize errors due to misalignment." Flat-face heads can also bear against a carbide ball. Non-rotating-spindle heads (Mitutoyo 153 series, 0–15 / 0–25 mm) "eliminate torque" at the contact.
  - Source: https://www.mitutoyo.com.br/download/02folhetos/08%20SmallTools/E12032.pdf
  - The user's captive-nut-in-printed-slider design couples nut wobble, screw bending and thread tilt straight into the carriage. **Recommendation:** let the screw push a ball tip against a hardened pad (steel or carbide insert) on the carriage, with springs holding contact.
- **Fine screw options** [calc unless stated]:

| Screw | Lead | µm per degree | Notes |
|---|---|---|---|
| 1/4″-80 | 317.5 µm/rev | 0.88 | |
| 1/4″-100 | 254 µm/rev | 0.71 | 100 TPI screws, nuts and taps: https://www.newport.com/f/fine-thread-adjustment-screw-components |
| M6×0.25 | 250 µm/rev | 0.69 | Eksma 870-0080 ultra-fine screws: https://www.eksmaoptics.com/p/ultra-fine-adjustment-screws-870-0080/478 |
| M3×0.25 | 250 µm/rev | | Thorlabs fine hex adjusters with F3SSN1 bushing [secondary] |
| M3×0.5 | 500 µm/rev | | |
| M3×0.35 (M3 fine) | 350 µm/rev | | |
| Micrometer head | 500 µm/rev | | 10 µm graduations |
| Thorlabs DAS110 differential | 25 µm/rev | | [secondary] |

  - The commercial TEVC fine axes (Narishige) run at 250 µm/rev with 5–10 µm graduations, i.e. 25–50 graduations per turn.
- **Coarse drive:** rack and pinion (Märzhäuser/WPI/Sutter, Narishige MM-3) or a fast-pitch screw (Siskiyou MX130, about 17 mm/rev [calc]). These give 37 mm in about 2–3 knob turns. A 0.25 mm/rev screw would need 148 turns [calc], hence the coarse/fine split.

### 2.4 Kinematic and semi-kinematic design
- Burge (Arizona) kinematic notes (https://wp.optics.arizona.edu/optomech/wp-content/uploads/sites/53/2016/08/16-Kinematic-constraint-1.pdf):
  - "Balls provide position. Springs, gravity provide preload. NO CONSTRAINT!"
  - Hertzian contact "Stiffness is zero if there is no preload force".
  - "Semi-Kinematic: Slight overconstraint is allowed."
- MIT 2.75 (Culpepper) constraint lecture: "Number of constraint points = DOF to be constrained". https://ocw.mit.edu/courses/2-75-precision-machine-design-fall-2001/962f560f763715a81e775af536b5e3f8_constraint_lecture_part_I.pdf
- Stage notes: "Most bearings exhibit very low stiffness for light loading. The system stiffness is greatly increased by pre-loading." Also: "Some stages have separate locking mechanisms. These need to be carefully designed or the act of locking causes a shift."
- **Application to the design:**
  - Slide = rolling elements on hardened rods or rails (exact- or semi-kinematic), preloaded by springs or gib screws.
  - Drive = one point contact (ball on flat) along the motion axis, which is the 6th constraint.
  - Avoid a printed slide fully enclosed in a printed guide, which is over-constrained and clearance-dependent.

### 2.5 Stiffness loop, cantilever length and Abbe error
- **Abbe error = wobble angle × offset** (Burge). A 100 µrad pitch error at a 50 mm electrode offset gives 5 µm [calc]. Keep the electrode tip close to the slide axes and keep the electrode-holder cantilever short.
- **Cantilever deflection** δ = F·L³/(3·E·I) [calc]. Example: 10×10 mm bar, L = 80 mm, F = 0.1 N.
  - Aluminium (E ≈ 70 GPa): about 0.3 µm.
  - PLA (E ≈ 3.5 GPa, typical value [unverified for any specific filament]): about 6 µm.
  - Doubling L multiplies deflection by 8.
- OpenFlexure paper: small plastic mechanisms "can be as stiff as, or stiffer than, large metal ones thanks to stiffness being inversely proportional to the cube of the length", and "Poor engineering tolerance and surface finish of 3D printed parts can result in poor performance if a design relies on sliding elements such as dovetails."
- Newport material table (E in Mpsi): steel 28, brass 14, aluminium 10.5. Specific stiffness E/ρ: Al 108 vs steel 101, i.e. nearly equal per unit mass.
- **Magnetic stand and rod:** Narishige uses a Ø12 mm × 165 mm bar on a Ø14 mm pillar. The rod is often the softest element in the loop. A short, fat post on a base plate (ALA Xenoplace) is stiffer than a tall magnetic stand.

### 2.6 Thermal drift and creep
- **Newport CTE** (µin/in/°F): steel 5.6, aluminium 12.4, brass 11.4. Relative thermal distortion α/k: steel 0.36, Al 0.12, because aluminium's high conductivity equalizes gradients.
- "The aluminum and steel will expand at different rates if the temperature changes, and the stage's bearings may lose preload or the stage may warp."
- **Order of magnitude** [calc]: Al CTE ≈ 23 µm/m/K, so a 100 mm loop moves about 2.3 µm/K. Hand warmth on knobs is the main heat source. Use plastic or insulated knobs and keep them far from the tip.
- **Creep:** Newport notes "Material Instability … may be on the order of months or years" for Al, brass and stainless steel, i.e. negligible over an experiment.
- **Printed plastics:**
  - Tokyo Tech study: "3D printed materials had large creep deformation, whereas A5052 and FELCARBO did not" at 25 °C under sustained load [secondary].
  - PLA vs PETG creep claims conflict in the hobby literature.
  - Printed PETG shows strongly orientation-dependent non-linear creep (MDPI Polymers 17/15/2075).
  - **For the plastic prototype:** keep plastic out of preloaded joints, or expect preload to relax. Use metal rails and springs and let the plastic only locate them.
- **OpenFlexure Block Stage** (PLA monolithic flexure): mean drift 0.34 µm/h and 1.6 µm over 16 h, with worst case under 7 µm/h after a sudden lab temperature change. This is good for plastic, because it is monolithic, has no sliding joints and is single-material, so thermal expansion largely cancels.

### 2.7 Materials and galling (aluminium slides)
- Practitioner consensus (finishing.com and model-engineer forums) [secondary, anecdotal]:
  - Al on Al galls.
  - Hard anodize helps but is thin (≤50 µm) and brittle, with poor lubricity.
  - PTFE-impregnated anodize or electroless nickel is better.
  - Mate with a dissimilar material (bronze gib, UHMW liner, steel).
  - A dovetail needs an adjustable gib.
  - https://finishing.com/348/54.shtml , https://www.model-engineer.co.uk/?p=9509
- **Commercial practice:**
  - Märzhäuser: anodized and lacquered aluminium bodies with steel rollers.
  - Sutter: "hardened steel guides".
  - Newport 460A: "hardened ball bearings running along opposing pairs of polished and hardened stainless steel rods" in an aluminium body.
  - **Pattern:** aluminium structure with inserted hardened steel ways.

### 2.8 Vibration
- WPI recommends models with vibration damping. The UCSD oocyte manual actually uses tapping the manipulator base to drive the electrode through the membrane. TEVC tolerates some vibration, but the electrode should not resonate visibly.
- Thermoplastics have higher damping than metals (OpenFlexure), which partly offsets their low modulus.

---

## 3. Open-source and DIY manipulators: what they reported

| Project | Mechanics | Reported performance |
|---|---|---|
| **OpenFlexure Block Stage** (Meng, Harrington, Stirling, Bowman, Opt. Express 28:4763, 2020; arXiv 1911.09986) | monolithic PLA flexure; steel M3 screw + captive brass nut per axis, 5:1 lever reduction to 100 µm/rev; Viton O-rings tension screw and nut "to reduce backlash" | 2×2×2 mm travel; about 60 nm resolution; drift 0.34 µm/h, 1.6 µm/16 h; parasitic motion about 50 µm edge-to-centre; tilt stiffness about 18 N·m/rad [read] |
| **Kolb et al., Georgia Tech/MIT "Linear micro-actuation system for patch-clamp"** (https://synthneuro.org/wp-content/uploads/2021/08/14-06-kolb.pdf) | 6061-Al shuttle on miniature linear ball-bearing carriage, 60 mm rail (McMaster 8381K27), NewScale M3-L motor | drift 0.61 µm/h (4.22 µm over 4 h), "a system with minimal drift (< 1 µm/hour) is required" for patch; off-axis accuracy poor (14 µm y, 93 µm z) without extra constraint [read] |
| **Hietanen, Heikkinen, Savin, Pearce, HardwareX 2018** (doi 10.1016/j.ohx.2018.e00042; OSF https://osf.io/r264u/) | (a) mostly printed, 0.8 mm/turn; (b) printed + OpenBeam kinematic constraints, 0.5 mm/turn; (c) stack of 3 cheap commercial single-axis micropositioners + printed parts, 0.5 mm/turn; L/R configurable, magnetic or mechanical mount | 10 µm positional control for (b) and (c); worst-case deflection: (a) >200 µm, (b) 40 µm, (c) 10 µm [read via RepRap wiki summary]. **Lesson: buying commercial slides beat printing them by 20×.** |
| **Ryan, Johnson, Deitcher, J Undergrad Neurosci Educ 2020** (PMC8040841) | two cheap X-Y microscope stages (<$20 each) bolted with an Al L-bracket + printed clamp; printed thumbscrew on M6 | stage "accuracy of 0.1mm"; crayfish intracellular recording "stable and of similar fidelity" to a Narishige M-3333 (the paper writes "M333"); no drift/stiffness data [read]. Figures: https://cdn.ncbi.nlm.nih.gov/pmc/blobs/ab0c/8040841/beea2abee0c8/june-19-134f1.jpg , https://cdn.ncbi.nlm.nih.gov/pmc/blobs/ab0c/8040841/ece228f1538f/june-19-134f2.jpg |
| **OPAM** (bioRxiv 10.1101/2021.08.09.455588) | printed motorized single-cell manipulator; stock stage too loose, redesigned with two coaxial threaded nuts 2 mm apart to fix it | <$150 [secondary, from search snippet; bioRxiv blocked full text] |
| **Campbell & Jones, HardwareX 2020** (PMC9041220) | 3D-printer parts gantry, 8 mm lead screws with anti-backlash nuts, belts | min step 100 µm in Marlin; motorized, not relevant for fine manual work [read, Europe PMC] |
| **BYU CMR printable micromanipulator** (https://www.printables.com/model/546693-micromanipulator) | printed body, common nuts and screws, 3 knobs | none reported; a commenter notes 56 TPI ≈ 454 µm/turn [secondary]. Image: https://hackaday.com/wp-content/uploads/2023/10/micromanipulator.png |
| **0x23 MicroManipulatorStepper v4** (https://github.com/0x23/MicroManipulatorStepper) | parallel-kinematic with printed parts, miniature ball joints and rubber-band preload, steppers | no figures [secondary, Hackaday 2026-10-19]. Image: https://hackaday.com/wp-content/uploads/2026/10/micro.png |
| **Baden et al., "Open Labware", PLOS Biol 2015** (PMC4368627) | mentions a shared manual printed micromanipulator that became a motorized version | no specs found [secondary] |
| **PriED micro-drive** (Patel et al., PLOS ONE 2014, PMC3988064) | printed + steel and brass parts | primate microdrive, not a manipulator; specs not checked |

**Takeaways**
- Successful DIY designs avoid printed sliding guides. They use flexures (OpenFlexure), commercial rails or ball carriages (Kolb), or commercial micropositioner stacks (Hietanen c).
- They preload the screw and nut (O-rings, spring) or add a second nut (OPAM).
- Drift below about 1 µm/h is achievable with metal rail designs.

---

## 4. Practical numbers for oocyte TEVC

- **Oocyte size:** stage V 1000–1200 µm, stage VI 1200–1300 µm (CSH Protocols and reviews; BioNumbers 1.2–1.3 mm). ALA: "a typical egg is about 1mm across".
- **Required precision:** Märzhäuser and Sutter position the MM33 class (0.1 mm coarse, 10 µm fine graduations, "estimates to 5µm") for oocyte work. Sutter: "applications not requiring submicron accuracy". A vendor note (findlight) says ultra-precise manipulation is usually not needed for oocytes [secondary].
  - **Design target:** about 5–10 µm controllable step on the approach axis, and ≤10 µm/30 min drift.
- **Electrode angle:**
  - UCSD oocyte lab manual: "The fine dial moves the micromanipulator back and forth at a set angle. The fine dial should be set at 45º." https://neurophysics.ucsd.edu/courses/physics_173_273/oocyte_manual.pdf
  - Commercial tilt ranges: Sutter 0–70°, Sutter tiltable X up to 45°, ASI/Märzhäuser 80° tilting base, Siskiyou 0–90° / 0–180°.
  - **Design:** a lockable tilt about 20–70°, with a detent or stop ring for repeatable re-entry (ALA Xenoplace).
- **Impalement technique** (UCSD): approach with the coarse controls, "then use the fine dials to poke the egg", tap the manipulator base to finish entry, and stop as soon as the resting potential appears (about −50 mV). Electrodes are about 0.5–2 MΩ in 3 M KCl (Utah lab notes).
- **Travel to provide** (benchmarks above): X coarse 25–40 mm plus fine 7–10 mm on the approach axis; Y 12–30 mm; Z 20–35 mm.
- **Knob resolution:**
  - Commercial fine axes are 250 µm/rev with 25–50 graduations, i.e. 5–10 µm per division.
  - At 250 µm/rev, 10 µm = 14.4° of knob rotation, which is 3.1 mm of rim travel on a 25 mm knob [calc].
  - At 0.5 mm/rev (micrometer head, M3×0.5), 10 µm = 7.2° [calc].
  - Either is comfortably controllable by hand. Anything coarser than about 0.5–0.8 mm/rev makes 10 µm steps fiddly (Hietanen design a was 0.8 mm/turn).
- **Weight and size benchmarks:** MM33 650 g; Narishige M-3333 340 g, 126×43×145 mm; MM-3 790 g.

---

## 5. Sources consulted (main ones)

1. Märzhäuser MM 33 datasheet, 2026: https://products.marzhauser.com/Datenblaetter/EN/00-42-10X-0000_00-0042-01X8-0000_MM_33_EN.pdf
2. Märzhäuser micromanipulator category page: https://products.marzhauser.com/en/data/micromanipulators-c45
3. Märzhäuser MM33 datasheet, 2015 (ALA mirror): https://www.alascience.com/products/pdf/MM33_eng.pdf
4. ASI Märzhäuser datasheet: https://www.asiimaging.com/downloads/datasheets/Micromanipulators-Datasheet-Web.pdf
5. Sutter MM-33 sheet (ALA mirror): https://alascience.com/products/pdf/MM-33.pdf
6. Sutter MM-33 page: https://www.sutter.com/MICROMANIPULATION/mm33.html
7. WPI M3301 product page: https://wpiinc.com/var-3093-manual-micromanipulator
8. WPI M3301 drift adjustment: https://wpiinc.com/blogs/all/how-to-adjust-for-mechanical-drift-in-a-m3301
9. WPI M3301 manual (ManualsLib): https://www.manualslib.com/manual/1926544/Wpi-M3301.html
10. ALA Xenoplace oocyte workstation manual: https://alascience.com/wp-content/uploads/2020/07/Oocyte-Workstation-Manual.pdf
11. Narishige MM-3: https://products.narishige-group.com/group1/MM-3/electro/english.html
12. Narishige M-3333: https://products.narishige-group.com/group1/M-3333/electro/english.html
13. Narishige M-152, MN-151, MN-153, MMN-1, GJ-1, GJ-8 pages (URL pattern above)
14. Siskiyou MX10, MX110, MX130, MX160, MX1641, MX310 pages (URLs above)
15. Newport Linear Translation Stage Technology Guide: https://www.newport.com/n/linear-translation-stage-technology-guide
16. Newport Stage Components Considerations: https://www.newport.com/stage-components-considerations
17. Burge, Univ. Arizona, "Motion control: stages": https://wp.optics.arizona.edu/optomech/wp-content/uploads/sites/53/2016/08/23-stages-1.pdf
18. Burge, Univ. Arizona, kinematic constraint notes: https://wp.optics.arizona.edu/optomech/wp-content/uploads/sites/53/2016/08/16-Kinematic-constraint-1.pdf
19. MIT 2.75 constraint lecture (Culpepper), OCW
20. Mitutoyo micrometer head guide E12032: https://www.mitutoyo.com.br/download/02folhetos/08%20SmallTools/E12032.pdf
21. HIWIN MG series catalogue (MGN9 preload and rigidity): https://s3.amazonaws.com/www.motionusa.com/hiwin/2025/MG%20Series-2025.pdf
22. IKO CRWG mounting guidance (Coolen): https://www.coolenbearings.com/iko/crossed-roller-guide/how-mount-iko-crossed-roller-way-guides
23. OpenFlexure Block Stage: https://arxiv.org/pdf/1911.09986
24. Kolb et al., patch-clamp linear micro-actuator: https://synthneuro.org/wp-content/uploads/2021/08/14-06-kolb.pdf
25. Hietanen et al., HardwareX 2018 (RepRap wiki summary): https://www.reprap.org/wiki/Approaches_to_Open_Source_3-D_Printable_Probe_Positioners_and_Micromanipulators_for_Probe_Stations
26. Ryan et al., J Undergrad Neurosci Educ 2020: https://pmc.ncbi.nlm.nih.gov/articles/PMC8040841
27. Campbell & Jones, HardwareX 2020 (PMC9041220, via Europe PMC)
28. OPAM preprint: https://www.biorxiv.org/content/10.1101/2021.08.09.455588
29. UCSD oocyte biophysics lab manual: https://neurophysics.ucsd.edu/courses/physics_173_273/oocyte_manual.pdf
30. Shogren et al., 3D-printed TEVC chamber, J Undergrad Neurosci Educ 2023: https://www.funjournal.org/wp-content/uploads/2023/08/june-21-91.pdf
31. Xenopus oocyte sizes: CSH Protocols and BioNumbers (https://bionumbers.hms.harvard.edu/bionumber.aspx?id=101663)
32. Galling forum threads (finishing.com, model-engineer.co.uk)
33. Hackaday articles on the BYU printable manipulator and 0x23 MicroManipulatorStepper
34. Newport and Eksma fine-thread screw pages

## 6. Gaps and uncertainties
- **Not found or unverified:**
  - Narishige M-44 and MMN-3
  - Siskiyou "MX100"
  - Prior, Leitz/Brinkmann and Line Tool specs
  - Kanetec MB-B holding force
  - the Thingiverse 6242578 page (403)
  - the OPAM full text
- **Märzhäuser:** whether the fine axis also uses crossed rollers, and the coarse drive type. Sutter and WPI say rack and pinion for the near-identical units. Märzhäuser does not state it.
- **Siskiyou:** the "minimum controllable motion" values are inconsistent with the stated pitches (see 1.3).
- **Material data:** PLA modulus and CTE values used in the calculations are typical handbook values, not measured for any specific filament.
