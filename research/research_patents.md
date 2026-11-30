# Expired patents on manual micromanipulators and precision linear-stage mechanisms

Research date: 2026-11-30. Purpose: prior art for a CNC-machined aluminium **manual** TEVC micromanipulator (Xenopus oocytes), built in left- and right-handed versions. The motions that matter most are electrode tilt and insert/retract along the electrode; X/Y matter less.

**Verification.** Every patent number below was opened on its Google Patents page during this research. Bibliographic data and mechanism descriptions come from those pages. Status is Google's "Expired – Lifetime / Fee related" label, which Google itself says is an assumption, cross-checked against the term rule:
- US patents filed before 8 June 1995 got the longer of 17 years from grant or 20 years from filing.
- Later filings get 20 years from filing, plus any term adjustment.
- So any US filing before about 2006 is now expired.
- Foreign (DE, CH, GB, JP) documents from these eras are also long dead.

This is engineering prior-art research, not a legal opinion.

---

## Quick index (most design-relevant first)

| # | Patent | Year filed | Assignee / inventor | Why it matters | Status |
|---|---|---|---|---|---|
| 1 | US4901446A | 1988 | Narishige | All-mechanical: rack and pinion with gear-reduced coarse/fine Z; 5:1 lever fine X/Y with return springs that also take up backlash; V-groove roller slides | Expired |
| 2 | US5771749A | 1996 | Narishige (Yoneyama) | Coaxial coarse/fine knob on **one** slider (screw-in-screw); fewer parts, higher rigidity | Expired (2016) |
| 3 | US4139948A | 1977 | NTT / Opto Micron | Two micrometers plus differential lever = 10:1 coarse/fine; tension-spring preload; ball guides | Expired |
| 4 | US3402613A | 1966 | TRW | Compact nested differential screw (coarse thread outside, fine differential inside, pin-in-slot anti-rotation) | Expired |
| 5 | US4373404A | 1980 | Rockwell | Differential screw that switches between direct (coarse) and differential (fine) modes; flexure-preloaded balls remove backlash | Expired |
| 6 | US4919001A | 1988 | Olympus | Coaxial coarse/fine knob with planetary reduction gear and tuned friction clutches; slips at end stops | Expired |
| 7 | US2760405A | 1953 | Ernst Leitz Wetzlar | Rack-and-pinion coarse with worm-and-eccentric fine Z on ball tracks; spring-preloaded follower slides; eccentric-ball joystick with lockable ratio | Expired |
| 8 | US3438690A | 1966 | Univ. Queensland | Inclined slide aimed at the optical axis; tool holder moves **endwise along the tool axis** (insert/retract); support rotates about the objective | Expired |
| 9 | US3179260A | 1962 | Ferlien (indiv.) | Tool-axis sleeve drive through a bellcrank reduction; "angle of attack" set by swinging arms; dovetail with rack-and-pinion vertical | Expired |
| 10 | US4925284A | 1988 | Ward & Moody / Univ. Washington | Orbital ring plus radial dovetail plus rotatable mount, so the manipulator always points at the optical centre; clamp knobs | Expired (lapsed 2002) |
| 11 | US4946329A | 1988 | Krueger / Albert Einstein Coll. Med. | Huxley-type lever and flexure manipulator, hydraulic bellows version; explicitly notes that the Huxley micrometer layout forces separate **left/right** models | Expired |
| 12 | US4700584A | 1986 | Narishige | Screw-and-slider rough XYZ plus ball-in-ball lever fine X/Y with adjustable ratio | Expired |
| 13 | US4526169A / US4679976A | 1983 / 1985 | Narishige | Hydraulic remote drives on ball slides with long return springs; water fill to cut thermal drift | Expired |
| 14 | US5799537A / US5845541A / US6050153A | 1996–98 | Narishige (Yoneyama) | Joystick ratio adjustment; mouse-style controller; paired or compensating chambers cancel thermal drift | Expired (2016–2018) |
| 15 | US4365521A | 1980 | Carl Zeiss (Kohler) | Single-lever XYZ: a rolling ball foot gives horizontal motion that does not depend on load; twisting the handle drives a Z screw through gears | Expired |
| 16 | DE1230640B | 1963 | Karl Süss (Fießer) | Ball joint with an offset driver set by a spindle and lock nut, giving variable or reversible lever reduction | Ceased |
| 17 | US1828460A | 1930 | J. H. Emerson | Close-pivot lever reduction with screw-adjusted ratio and spring-held V-rib slides | Expired |
| 18 | US2680397A | 1949 | Saunders-Singer | Kinematic ball / V-groove / flat bearings that take up wear automatically; spring-loaded vertical plate; coarse rod with locking bolt | Expired |
| 19 | US2070037A | 1934 | Carl Zeiss (Bauersfeld) | Viscous-film (grease-coupled) push-to-position guides; V-groove for straight-line motion | Expired |
| 20 | US2800055A, US2988928A, US3004439A, US2857808A | 1950s | NRDC (May), de Fonbrune & Beaudouin, Ross, Hastings | Hydraulic bellows head; joystick with cam-set gain and friction pivot; elastic-disc reduction; thermal-wire drives | Expired |
| 21 | US4700585A | 1986 | Gebr. Märzhäuser Wetzlar (H. Märzhäuser) | Coaxial rack-and-pinion X/Y knobs on ball bearings with toggle-actuated plastic-ring brakes | Expired |
| 22 | US4189953A | 1977 | Semprex | Friction (wheel on tapered bar) drive, leaf-spring preload, slip at end of travel instead of jamming | Expired |
| 23 | US4270838A / US4749270A | 1979 / 1986 | Olympus (+ Narishige) | Conventional dovetail and rack-and-pinion stack with an angle-adjust screw (prior-art figure); Belleville-spring friction on the coarse pinion | Expired |
| 24 | US5677709A | 1995 | Shimadzu | Motorized, but teaches driving X and Z by cos θ and sin θ so the tip moves **along the pipette axis** | Expired (fee) |
| 25 | US6357719B1 | 2000 | Yakovenko | V-groove finger plus magnet clamp for the capillary; groove on the rotation axis | Expired (lapsed 2010) |

**Freedom-to-operate cautions (active):** US9662783B2 (Sensapex), US10071486B2 (Eppendorf → Calibre/Biozol), US9925660B2 (Narishige Lifemed), US11493116B2 (Biblios). See the last section.

---

## (a) Fine-axis drive and preload

### US4901446A: Apparatus for finely actuating a glass electrode or the like
- **Who and when:** Eiichi Narishige; Narishige Scientific Instrument Laboratory. Priority 20 Apr 1988 (JP), filed 13 Jul 1988, granted 20 Feb 1990.
- **Status:** Expired. Google gives 2008-07-13.
- **Mechanism:** This is a fully mechanical patch/electrode manipulator.
  - **Z stage:** an L-shaped carriage runs in a casing on V-groove roller bearings. It is driven by rack and pinion. The coarse knob gives about 2 mm per turn; the fine knob gives about 20 µm per turn through a reduction gear train on the same pinion.
  - **Fine X and Y:** each knob pushes a thrust rod with a steel-ball tip against a pivoted lever rod. The lever gives 5:1 reduction and pushes a slider on linear bearings.
  - **Return springs:** a tension spring stretched between the slider and its base returns the slider. The patent says the springs also remove backlash.
  - **Coarse X and Y:** a screw rod and sleeve, plus a rack and pinion, on separate "rough" sliders stacked on top.
  - **Electrode holder:** a probe holder on a bracket and ball joint.
- **Useful ideas:**
  - Ball-tipped push rod onto a lever with a tension-spring return gives backlash-free, spring-preloaded fine motion. It is easy to machine; a lever pivot can be a flexure or a pair of hardened pins.
  - Two-knob coarse/fine on one pinion through a small gear train.
  - Stacking the coarse stages *above* the fine stages keeps the fine stages small and stiff.
- **URL:** https://patents.google.com/patent/US4901446A/en

### US4139948A: Micromanipulator (differential lever)
- **Who and when:** Tsuchiya, Sato, Minorikawa; NTT and Opto Micron. Priority 5 Oct 1976, filed 5 Oct 1977, granted 20 Feb 1979.
- **Status:** Expired.
- **Mechanism:**
  - Two identical micrometer heads sit side by side. Their pivot-shaped spindle tips both bear on one differential lever.
  - The lever's output point is pinned under the moving lid plate. The geometry (10/11 : 1/11) makes one head move the output 10× less than the other, giving coarse and fine axes on one slide.
  - A **tension spring** pulls the slider rearward so the lever always bears on both spindle tips, so there is no backlash.
  - The slider runs on three steel balls per side between guide blocks.
  - Slotted mounting holes let the lever ratio be changed.
- **Useful ideas:**
  - Two standard off-the-shelf micrometer heads give coarse and fine travel with no custom threads.
  - Spring preload pulls the carriage against the drives.
  - Ball-guided slider.
  - The ratio stays constant when the lever tilts.
- **URL:** https://patents.google.com/patent/US4139948A/en

### US3402613A: Differential screw with variable adjustments
- **Who and when:** Neusel & Hunt; TRW. Filed 1 Aug 1966, granted 24 Sep 1968.
- **Status:** Expired.
- **Mechanism:**
  - An outer member with a coarse external thread screws into the housing (coarse knob, lock nut).
  - Inside it, a second member has two threads of different pitch.
  - A third member, kept from rotating by a pin in a slot, rides the finer thread. Turning the inner knob moves it by the *pitch difference* (fine).
  - The result is coarse and fine travel in one compact cartridge.
- **Useful ideas:**
  - A nested differential cartridge could replace a micrometer on the insert/retract axis. For example, M6×0.75 against M5×0.5 gives a net 0.25 mm per turn.
  - Pin-in-slot anti-rotation.
- **URL:** https://patents.google.com/patent/US3402613A/en

### US4373404A: Differential screw actuator
- **Who and when:** T. A. Heinz; Rockwell. Filed 30 Jun 1980, granted 15 Feb 1983.
- **Status:** Expired.
- **Mechanism:**
  - One shaft carries two threads of slightly different pitch.
  - The front nut is held against rotation. The rear nut is held only by preload friction and can be pinned to the shaft for a limited range.
  - **Coarse mode:** the rear nut turns with the shaft, so motion is direct pitch.
  - **Fine mode:** the rear nut is held, so motion is differential.
  - Ball elements in the nut tracks are **preloaded by flexures** between the plates, which removes backlash and averages out ball errors.
  - It is motor-driven in the patent, but the principle is purely mechanical.
- **Useful ideas:**
  - One screw that switches between direct and differential modes.
  - Flexure preload as the anti-backlash element.
- **URL:** https://patents.google.com/patent/US4373404A/en

### US4189953A: Drive system for mensuration stages
- **Who and when:** K. G. Volk; Semprex. Filed 15 Apr 1977, granted 26 Feb 1980.
- **Status:** Expired.
- **Mechanism:**
  - A V-grooved wheel on the knob shaft rolls on a drive bar with a tapered edge. This is a friction drive with no backlash and no meshing.
  - **Leaf springs** formed in the bar ends, deflected by set screws, set the contact preload.
  - The slides run on precision-ground ball-race assemblies.
  - At the end of travel, the bar end is relieved, so the wheel slips instead of jamming.
- **Useful ideas:**
  - A friction-roller fine drive is smooth, has no backlash, and is easy to make: a ground rod plus a knurled or V wheel.
  - Built-in overtravel slip protects the electrode and the mechanism.
- **URL:** https://patents.google.com/patent/US4189953A/en

### US1828460A: Micro-manipulator (Emerson)
- **Who and when:** J. H. Emerson. Filed 9 Sep 1930, granted 20 Oct 1931.
- **Status:** Expired.
- **Mechanism:**
  - Plates slide on V-rib-and-groove guides.
  - A hand lever with a hemispherical end seats in the moving plate. A threaded hemispherical nut on the same lever seats in a spring-loaded pivot plate.
  - Because the two pivot centres are very close, large hand motion gives tiny plate motion.
  - Turning the knurled handle changes the pivot spacing (the ratio), and a lock nut fixes it.
  - Springs hold everything in contact.
- **Useful ideas:** The earliest form of the adjustable-ratio "ball-in-ball" lever later used by Narishige and Leitz. The V-rib slides can be machined directly into aluminium.
- **URL:** https://patents.google.com/patent/US1828460A/en

---

## (b) Combining coarse and fine

### US5771749A: Slide mechanism combined rough and fine adjustment in micromanipulator
- **Who and when:** Shinji Yoneyama; Narishige Co. Priority 7 Sep 1995, filed 9 Sep 1996, granted 30 Jun 1998.
- **Status:** Expired (Google: 2016-09-09). Family: GB2304931B, DE19636568B4.
- **Mechanism:** One slider does both coarse and fine.
  - The inner slider (in linear way bearings) has a coarse female thread engaged by a coarse screw shaft.
  - The coarse screw's base is fixed to a non-rotating "fine inner slider". That slider sits in a carrier that turns with the annular **coarse handle**.
  - The fine inner slider has its own fine female thread, driven by a fine screw shaft from the cylindrical **fine handle** nested coaxially inside the coarse handle.
  - **Coarse:** turning the outer handle spins the coarse screw, so the slider moves fast.
  - **Fine:** turning the inner handle translates the fine slider and coarse screw axially, so the whole slider moves finely.
  - The patent claims fewer parts and higher rigidity than stacked coarse-on-fine stages.
- **Useful ideas:** This is the textbook "screw-in-screw" coaxial knob, and a strong candidate for the **insert/retract (axial) axis**: one slide, two concentric knobs, no stacked stage.
- **URL:** https://patents.google.com/patent/US5771749A/en

### US4919001A: Coarse/fine adjustment coaxial handle for feeding microscope stage
- **Who and when:** Ogiwara, Isono, Katagiri; Olympus. Priority 9 Oct 1987, filed 7 Oct 1988, granted 24 Apr 1990.
- **Status:** Expired.
- **Mechanism:**
  - The fine knob drives the feed screw through a planetary-style reduction: an intermediate gear pivoted on a disc plate.
  - The coarse handle, offset on the disc plate, rotates the whole carrier so the screw turns 1:1.
  - Two adjustable friction mechanisms (a resin washer, and spring-loaded balls against the knob wall) are tuned (T1 < T2 + T3, T2 > T3) so that the grip alone selects the mode.
  - At an end stop, the gears idle instead of stripping.
- **Useful ideas:** A gear-reduced coaxial knob with no mode switch, and built-in overload slip.
- **URL:** https://patents.google.com/patent/US4919001A/en

### US2760405A: Micromanipulator (Ernst Leitz)
- **Who and when:** Karl Frischmann; Ernst Leitz GmbH, Wetzlar. Priority 5 May 1952 (DE), filed 5 May 1953, granted 28 Aug 1956.
- **Status:** Expired.
- **Mechanism:**
  - **Vertical:** two vertical slides on ball tracks. The *fine* slide is lifted by an eccentric on a worm wheel driven by a worm (fine knob). The *coarse* slide rides on it through a rack and pinion (knobs on both sides of the base, so it works for either hand).
  - **Horizontal:** a first carriage slides on the table, preloaded by two compression springs. An intermediate member pivots about a vertical pin (spring-biased). A third carriage carries the tool clamp, with its own rack-and-pinion coarse travel.
  - **Fine X/Y:** a joystick ball turns an eccentric spherical skirt. Its offset (the reduction ratio) is set by a screw and lock nut. Two spring-loaded feelers 90° apart follow the skirt.
- **Useful ideas:**
  - Worm plus eccentric fine Z is self-locking and very stiff.
  - Coarse knobs on both sides help ambidextrous use.
  - Every follower is spring-loaded against its cam, so there is no backlash.
- **URL:** https://patents.google.com/patent/US2760405A/en

### US4700585A: Drive for the compound stage of a microscope (Märzhäuser)
- **Who and when:** Heinz Märzhäuser; Gebr. Märzhäuser Wetzlar. Priority 9 Aug 1985, filed 1 Apr 1986, granted 20 Oct 1987.
- **Status:** Expired.
- **Mechanism:**
  - Coaxial hollow and solid shafts, each with its own knob and pinion, drive the two stage carriages by rack and pinion.
  - The shafts run in ball bearings.
  - A toggle lever pivots U-shaped clamps that squeeze plastic rings around each shaft, braking or locking them.
  - The clamps are balanced so braking does not push the shaft sideways and shift the image.
- **Useful ideas:**
  - Coaxial X/Y knobs.
  - A **lock that does not disturb position**: clamp symmetrically, so axis locks do not move the tip. This matters for TEVC stability after impalement.
- **URL:** https://patents.google.com/patent/US4700585A/en

### US4700584A: Manipulator usable for a glass electrode or the like
- **Who and when:** E. Narishige, S. Yoneyama; Narishige Corp. Priority 15 Feb 1986, filed 18 Apr 1986, granted 20 Oct 1987.
- **Status:** Expired.
- **Mechanism:**
  - Rough X, Y and Z: knob-driven screw-and-nut sliders, with one axis on a leaf-spring flexure pushed by a rod.
  - Fine X/Y: a large sphere fitted over a small fixed sphere, with an operating lever. A threaded sleeve sets the centre offset, and so the ratio.
  - Fine Z: hydraulic, with the cylinder inside the lever.
  - The GB counterpart is GB2186706B.
- **Useful ideas:**
  - Flexure-guided rough axis.
  - One-hand ball-in-ball fine control with an adjustable ratio.
- **URL:** https://patents.google.com/patent/US4700584A/en

---

## (c) Axial (along-pipette) drive at an adjustable angle

### US3438690A: Microscope micromanipulator support
- **Who and when:** V. B. D. Skerman; University of Queensland. Filed 8 Nov 1966, granted 15 Apr 1969.
- **Status:** Expired.
- **Mechanism:**
  - A collar on the objective carries steel slides inclined downward so their centreline meets the optical axis.
  - A magnet-held tool holder slides **endwise along the slide, i.e. along the tool's own axis**, to insert or retract the tip.
  - The second embodiment adds collars that rotate about the optical axis, and a slide rotatable about its own axis.
  - The patent notes that micrometer or vernier drives can be added.
- **Useful ideas:**
  - An inclined linear guide whose axis passes through the target point is the core of a "true axial" approach.
  - A magnetic, kinematic holder gives quick changes.
  - Retracting along the slide and returning keeps the tip near focus.
- **URL:** https://patents.google.com/patent/US3438690A/en

### US3179260A: Micromanipulator (Ferlien)
- **Who and when:** R. P. Ferlien (individual). Filed 18 May 1962, granted 20 Apr 1965.
- **Status:** Expired.
- **Mechanism:**
  - A sleeve slides axially in bearings in a housing. This axis is along the tool. It is driven through a **bellcrank reduction** from a plunger in the telescoping handle (via a Teflon-sheathed cable).
  - Angular motions are reduced by a ball-pivoted two-lever linkage.
  - Mount arms rotate about the base axis for **angle of attack**, with spring and screw angle adjustment.
  - A dovetail vertical slide with rack and pinion.
  - A detent-ball rotary table lets the manipulator swing away and return to the same place.
- **Useful ideas:**
  - A dedicated axial sleeve axis with lever reduction.
  - A swing-away detent for electrode changes. Mechanically similar to the active Eppendorf patent below, but with a spring detent rather than magnets.
- **URL:** https://patents.google.com/patent/US3179260A/en

### US4925284A: Orbital support structure for micromanipulators
- **Who and when:** F. Ward, W. J. Moody; University of Washington. Filed 2 Aug 1988, granted 15 May 1990.
- **Status:** Expired (lapsed for non-payment 2002).
- **Mechanism:**
  - An annular track around the microscope carries a positioner that orbits the optical axis and is clamped by a knob.
  - On it is a **wide dovetail radial slide** aimed always at the optical centreline, then a split-ring clamped rotating plate carrying the manipulator.
- **Useful ideas:**
  - Mounting geometry that keeps the electrode axis pointed at the oocyte at any azimuth.
  - Split-ring (slit-clamp) rotary lock, which is easy to machine in aluminium.
  - The same base can serve left-side and right-side manipulators.
- **URL:** https://patents.google.com/patent/US4925284A/en

### US5677709A: Micromanipulator system with multi-direction control joystick (Shimadzu)
- **Who and when:** Miura et al.; Shimadzu. Priority 15 Feb 1994, filed 7 Feb 1995, granted 14 Oct 1997.
- **Status:** Expired (fee related).
- **Mechanism:** Motorized. The user sets the instrument angle θ and the controller drives X by cos θ and Z by sin θ, so one input moves the pipette along its own axis (a virtual axial axis).
- **Useful ideas:**
  - Shows the virtual-axis approach is old and expired.
  - For a manual design, the mechanical equivalent, a real slide on a tilting plate, is better.
- **URL:** https://patents.google.com/patent/US5677709A/en

### US4270838A: Micromanipulator for a microscope (Olympus)
- **Who and when:** Furusawa, Yamamoto, Yoshinaga; Olympus. Priority 5 Jun 1978, filed 14 May 1979, granted 2 Jun 1981.
- **Status:** Expired.
- **Mechanism:**
  - Its prior-art FIG. 1 shows the classic manual layout:
    - a stanchion carrying an **angle-adjusting member set by a screw** (tool inclination);
    - above it, Z, Y and X stages on **dovetails driven by rack and pinion**, with gear reduction to micron motion.
  - The invention itself runs the tool up the condenser axis.
- **Useful ideas:** Documents the standard "angle plate under XYZ dovetail stack" layout as old art.
- **URL:** https://patents.google.com/patent/US4270838A/en

---

## (d) Stiffness, drift, kinematic and wear features

### US2680397A: Microscope manipulator (Saunders-Singer)
- **Who and when:** A. E. Saunders-Singer (individual; later Singer Instruments). Priority 27 Apr 1948 (GB), filed 19 Apr 1949, granted 8 Jun 1954.
- **Status:** Expired.
- **Mechanism:**
  - Moving plates are supported **only on kinematic contacts**: two spheres, a cone, a V-groove and a flat. The faces never otherwise touch.
  - A spring pressure device holds the vertical plate against two V-grooves and a flat.
  - A ball-jointed lever with a pivot near the plate gives backlash-free reduction. A sliding contact on three rods sets the ratio.
  - Coarse positioning: the base slides over an under-base on balls and grooves, then a **locking bolt** clamps it.
- **Useful ideas:**
  - Kinematic, spring-preloaded supports have no play, compensate wear automatically, and are cheap to machine: hardened balls pressed into aluminium plus a V-groove insert.
  - Separate the coarse travel and lock it down before fine work.
- **URL:** https://patents.google.com/patent/US2680397A/en

### US4946329A: Micromanipulator using hydraulic bellows (Huxley-type)
- **Who and when:** J. W. Krueger; Albert Einstein College of Medicine. Filed 1 Apr 1988, granted 7 Aug 1990.
- **Status:** Expired.
- **Mechanism:**
  - Reworks the Huxley-type manipulator: bars "strapped together" with spring metal acting as hinges.
  - Three vertical lever arms are each driven by a micrometer through a ball point-contact. Control bars hang on leaf springs and move a top platform.
  - The patent replaces the connecting rods with liquid-filled, laterally stiff nickel bellows driven by volume (not pressure) from a remote micrometer bellows.
  - It adds a **thermal-compensation bellows pair** and backlash extension springs.
  - It explicitly says of the original Huxley design that **"the layout of the micrometers dictates the provision of separate right- and left-handed models,"** that its footprint is large, and that it "bear[s] large weights in a stable fashion."
- **Useful ideas:**
  - Flexure (spring-strip) hinges with ball point-contact drives give very low drift, which is how Huxley-type units stay stable.
  - Backlash springs.
  - The explicit warning that micrometer placement drives handedness, so design the drives to be re-mountable.
- **URL:** https://patents.google.com/patent/US4946329A/en

### US4526169A and US4679976A: Narishige hydraulic systems
- **US4526169A:** E. Narishige, S. Yoneyama. Priority 21 Feb 1983, filed 5 Jul 1983, granted 2 Jul 1985. Expired.
  - Slave slides run on steel balls in grooved rails and are biased by tension springs. A rubber diaphragm and oil push the rod.
  - Coarse handles (500 µm per turn) sit in the hoses. One-hand fine control uses a micrometer head mounted in a swivel ball, with an adjustable ball-centre offset for the ratio.
  - URL: https://patents.google.com/patent/US4526169A/en
- **US4679976A:** priority 17 May 1985, filed 2 Aug 1985, granted 14 Jul 1987. Expired.
  - The slider rides on steel balls between rails. A **long return spring** sits inside an elongated hole in the slider with a guide rod, so the spring force varies little over the stroke.
  - The system is **water-filled because water expands less than oil**, which reduces thermal drift.
  - URL: https://patents.google.com/patent/US4679976A/en
- **Useful ideas (even for a fully mechanical design):**
  - A long, low-rate preload spring gives near-constant preload across the stroke.
  - Balls-in-grooved-rails slides.

### US6050153A: Hydraulically-operated micromanipulator apparatus (Narishige)
- **Who and when:** S. Yoneyama. Filed 3 Sep 1998, granted 18 Apr 2000.
- **Status:** Expired (Google: 2018-09-03).
- **Mechanism:** Paired opposing chambers, or a dummy compensating chamber with the same hose length, cancel the thermal expansion of the fluid, so the tool does not drift.
- **Useful ideas:** For a mechanical design, the same principle is symmetric or balanced thermal paths: put the drive screw and the structure in the same material, or mirror them.
- **URL:** https://patents.google.com/patent/US6050153A/en

### US2070037A: Micro-manipulator (Zeiss)
- **Who and when:** W. Bauersfeld; Carl Zeiss Jena. Priority 2 Mar 1933, filed 2 Mar 1934, granted 9 Feb 1937.
- **Status:** Expired.
- **Mechanism:** Large-area guide surfaces coupled by a thin viscous film (grease or oil) give damped, stay-put hand positioning. A V-groove gives straight-line motion, and a spring balances weight.
- **Useful ideas:** Viscous damping on a coarse slide stops it drifting or bouncing after release.
- **URL:** https://patents.google.com/patent/US2070037A/en

### US4749270A: Micromanipulator for inverted-design microscope (Olympus / Narishige)
- **Who and when:** Endo, Hayasaka, Motomura, Inoue, Narishige, Yoneyama. Priority 25 Feb 1985, filed 2 Jun 1986, granted 7 Jun 1988.
- **Status:** Expired.
- **Mechanism:**
  - The coarse vertical axis is a **dovetail slide with rack and pinion**. A **Belleville spring on the pinion shaft** adds friction so the coarse knob cannot back-drive or loosen.
  - The fine axis is a rolling-diaphragm hydraulic cylinder on roller guides.
  - A centring frame is pushed by two knob screws against spring-loaded abutments on a V-groove.
- **Useful ideas:**
  - Belleville-spring drag on rack-and-pinion shafts stops creep under the weight of the head.
  - Screw-against-spring centring.
- **URL:** https://patents.google.com/patent/US4749270A/en

### US4365521A: Fine adjustment in all three directions (Zeiss)
- **Who and when:** K. Kohler; Carl Zeiss. Priority 23 Feb 1979, filed 10 Jan 1980, granted 28 Dec 1982.
- **Status:** Expired.
- **Mechanism:**
  - A swinging lever's ball foot **rolls** on a base plate. The ball radius equals the pivot height, so horizontal force does not depend on load and is insensitive to dirt and wear.
  - Twisting the outer handle drives a Z screw through a universal joint and gear train.
- **Useful ideas:** Single-handle XYZ, and rolling rather than sliding contact for smooth fine motion.
- **URL:** https://patents.google.com/patent/US4365521A/en

---

## (e) Left/right handedness and convertibility

No patent was found whose main subject is left/right convertibility. Relevant points:
- **US4946329A** says outright that Huxley-type micrometer placement forces separate right- and left-hand models. That supports the user's plan, and suggests mirror-symmetric parts or drives that can be moved from one side to the other.
- **US2760405A (Leitz)** puts the coarse vertical knobs on **both sides** of the base, a simple way to be ambidextrous.
- **US4925284A** orbital base serves manipulators on either side of the scope.
- Commercial (not patents): Siskiyou MX130 is sold in left- and right-handed versions; Thorlabs uses stop rings to return to a set approach angle. No patents were found for either.

---

## Other expired joystick and remote-drive patents (background)

- **US2988928A:** Micromanipulator controller. P. de Fonbrune & P. A. Beaudouin. Priority 18 May 1957 (FR), filed 12 May 1958, granted 20 Jun 1961. Expired.
  - Joystick in a Teflon spherical socket, with a fork to stop it spinning and a knob-tensioned leaf spring for pivot friction.
  - A helical cam sleeve raises or lowers the pickup swivel to set the gain.
  - The twist knob is the third axis.
  - https://patents.google.com/patent/US2988928A/en
- **US1987733A:** de Fonbrune pneumatic remote micromanipulator, filed 24 Apr 1933, granted 15 Jan 1935. Seen in search and citation lists only; page not opened in detail.
  - https://patents.google.com/patent/US1987733A/en
- **US2800055A:** Micromanipulating devices. K. R. May; National Research Development Corporation (UK). Filed 9 Apr 1954, granted 23 Jul 1957. Expired.
  - Three hydraulic bellows meet at a block, forming a stiff incompressible head.
  - Lever reduction is set by a sliding collar, up to about 150:1 in practice.
  - A separate coarse lever gives about 10:1.
  - https://patents.google.com/patent/US2800055A/en
- **US3004439A:** Micromanipulator. T. N. Ross. Filed 23 Nov 1959, granted 17 Oct 1961. Expired.
  - Elastic disc or bellows reduction with no backlash.
  - https://patents.google.com/patent/US3004439A/en
- **US2857808A:** Micromanipulator. J. A. Hastings. Filed 5 Feb 1954, granted 28 Oct 1958. Expired.
  - Coarse axes use screw-cam-flexed spring plates and a bellows.
  - Fine axes use heated thermal-expansion wires.
  - https://patents.google.com/patent/US2857808A/en
- **DE1230640B:** Ball-joint lever with variable reduction. H. Fießer; Karl Süss KG. Filed 3 Oct 1963. Ceased.
  - A spindle sets the driver offset from the ball centre (lock nut), giving variable or reversible ratio.
  - A threaded ring sets ball-joint stiffness.
  - https://patents.google.com/patent/DE1230640B/en
- **US5799537A:** Adjusting mechanism for fine control ratio in a fine control joystick. Yoneyama; Narishige. Filed 15 Aug 1996, granted 1 Sep 1998. Expired (2016).
  - Turning the knob changes the ball-to-ball centre distance (ratio). Rotating the handle drives Z through a gear and screw. A set screw locks Z.
  - https://patents.google.com/patent/US5799537A/en
- **US5845541A:** Micromanipulator fine control apparatus. Yoneyama; Narishige. Filed 25 Jun 1997, granted 8 Dec 1998. Expired (2017).
  - Mouse-style horizontal controller.
  - https://patents.google.com/patent/US5845541A/en
- **US6357719B1:** Microtool mount. S. A. Yakovenko. Filed 19 Jun 2000, granted 19 Mar 2002. Expired (lapsed 2010).
  - Capillary in a V-groove finger, clamped by a removable magnet. The groove lies on the finger's rotation axis.
  - https://patents.google.com/patent/US6357719B1/en
- **US5229679A:** Microdrive apparatus. Higuchi et al.; Prima Meat Packers. Granted 20 Jul 1993. Expired.
  - Piezo inertial (stick-slip) axial drive. Not manual; listed for completeness.
  - https://patents.google.com/patent/US5229679A/en

## Generic linear-guide notes

No microscope-specific dovetail-gib patents were opened. A search found machine-tool gib patents:
- US6030125, wear-compensating cam-wedged gib, filed 1998, so expired by the 20-year rule;
- US4630944, gib for machine tool.

Neither page was opened in detail. Dovetail gibs, crossed-roller slides and spring-against-micrometer stages are decades-old standard practice; vendor pages (PI M-105, Del-Tron, Siskiyou 100cr) describe spring preload against the micrometer.

---

## Freedom-to-operate cautions (active patents seen)

1. **US9662783B2: Micromanipulator arrangement.** M. Vähäsöyrinki; **Sensapex Oy**. Priority 10 Nov 2011, filed 6 Nov 2012, granted 30 May 2017. Active; Google gives expiry 2033-02-04.
   - Piezo-driven parallel drive stems that double as linear guides, with a load or gravity compensation means.
   - The description mentions retracting the electrode holder along the third axis, and angle setting through arc-shaped slots.
   - The claims (as summarised) centre on the **motorized piezo drive-stem arrangement**. A manual screw-driven design should not infringe, but do not copy the drive-stem-as-guide concept.
   - https://patents.google.com/patent/US9662783B2/en
2. **US10071486B2: Articulated apparatus, micromanipulator arrangement.** C. Flucke; **Eppendorf** (now Calibre Scientific / Biozol). Priority 17 Sep 2012, granted 11 Sep 2018. Active; expiry about 2035-04-16.
   - Two serial joints, each with a stop held by **permanent magnets**; both engaged together define a repeatable target position for swinging the capillary holder out and back.
   - **Relevant if the user adds a magnetic swing-away or return-to-angle detent.** Safer options: a spring-ball detent (as in expired US3179260A) or a mechanical stop ring.
   - https://patents.google.com/patent/US10071486B2/en
3. **US9925660B2: Method for positioning micro-tool and micro-manipulator device.** T. Nomura; **Narishige Lifemed**. Priority 1 Oct 2014, granted 27 Mar 2018. Active; expiry about 2035-01-26.
   - Claims (per summary) a **method** using a positioning gauge with a mark, aligned with the optical axis, then swapped for the tool.
   - Describes a knob-and-screw angle mechanism (about 15–40°) that pivots about the tip, plus a hand-pulled, spring-return retract stage.
   - Avoid the gauge-swap method. The pivot-about-tip and spring-return retract features are worth a claim read before copying.
   - https://patents.google.com/patent/US9925660B2/en
4. **US11493116B2: Micro head and stage mechanism using the same.** **Biblios Co.** Priority 15 Mar 2019, granted 8 Nov 2022. Active; expiry about 2039.
   - Claims a micrometer head with a **resin backlash-absorbing sleeve** fixed in the sleeve, plus a collar and a metal cover, combined with a quadrangular stage.
   - Avoid that exact resin-insert micrometer combination. Spring preload of the carriage against an ordinary micrometer is long expired (e.g. US4139948A, US4901446A).
   - https://patents.google.com/patent/US11493116B2/en

**Not found:** no patents were found assigned to Sutter, Siskiyou, Scientifica, Thorlabs, Prior, Luigs & Neumann, WPI or Kopf on manual manipulator mechanics. The search was not exhaustive; Google Patents' assignee search pages could not be loaded by the fetch tool. Kopf's notes cite US6258103 and US6716220 for the Model 1900 stereotaxic alignment system; these were not opened, but both were filed around 1999–2001 and are now past 20 years.

---

## Design takeaways for a machined-aluminium TEVC manipulator

1. **Insert/retract axis:** one slide with coaxial screw-in-screw coarse/fine (US5771749A), or a nested differential cartridge (US3402613A). Spring-preload the carriage against the drive (US4139948A, US4901446A). Use a long, low-rate spring for near-constant preload (US4679976A).
2. **Tilt:** put the axial slide on a tilting plate whose pivot sits as near the tip as practical. Use a split-ring or slit clamp (US4925284A) or a symmetric clamp that does not move the axis (US4700585A). Add an engraved angle scale (plain practice). Optionally a spring-ball return detent (US3179260A), not magnets (see the active US10071486B2).
3. **Coarse X/Y/Z:** dovetail or kinematic slides with rack and pinion, plus Belleville-spring drag (US4749270A) or a positive lock (US2680397A). Use knobs on both sides, or mirror-image parts, for left- and right-handed versions (US2760405A, US4946329A).
4. **Drift:** kinematic, preloaded contacts (US2680397A); flexure hinges (Huxley via US4946329A); matched materials or symmetric thermal paths (US6050153A principle); overtravel slip (US4189953A, US4919001A).
