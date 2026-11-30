# TEVC micromanipulator

An open-hardware manual micromanipulator for **two-electrode voltage clamp (TEVC)** recordings on *Xenopus* oocytes. It is designed to be **3D-printed first**, so the geometry and mechanism can be tested, and then **CNC-machined in aluminum** with the same bought parts.

> **Status: untested design (2026-11).** Nothing has been printed or measured yet. Expect changes after stage 1.

![right-hand unit, tilt 45°](renders/assembly.png)

## Design summary

- **Axes:** Y (lateral) → Z (vertical) → **lockable tilt** → **insert/retract along the electrode**. The fine axis drives the pipette along its own length, which is the impalement motion. TEVC protocols typically use about 45°.
- **One linear module, used three times.** Each axis is a steel MGN9H miniature linear rail driven by a micrometer head, with a spring holding the carriage against the micrometer so there is no backlash. The bought steel parts set the precision, so a printed prototype behaves like the machined one, except for frame stiffness.
- **Left and right hands use the same parts.** The tilt joint turns through about 180°: set it to 45° for a right-hand unit or 135° for a left-hand unit.

  ![left/right configurations](renders/assembly_LR_demo.png)

  *(This render is from an earlier iteration: the axis bases have since gained side flanges.)*

- **Electrode clamp:** a 90° V-groove with a strap, taking rods from 4.8 to 12.7 mm.
- **Mounting:** a base plate with slots for 1/4-20 bolts on a 1" grid, for a steel optical breadboard.

## Build it one axis at a time

| Stage | What | Parts |
|---|---|---|
| 1 | Base plate + Y axis. Proves the generic linear module | [`stl/stage1_Y_axis_and_base`](stl/stage1_Y_axis_and_base) · [BOM](BOM.md) |
| 2 | Insert/retract axis + electrode clamp, bench-tested flat on the base plate | [`stl/stage2_axial_axis`](stl/stage2_axial_axis) |
| 3 | Z axis | [`stl/stage3_Z_axis`](stl/stage3_Z_axis) |
| 4 | Tilt joint → complete unit | [`stl/stage4_tilt_joint`](stl/stage4_tilt_joint) |

[BUILD_STAGES.md](BUILD_STAGES.md) covers each stage: what to print and buy, screw lengths, assembly order, dial-indicator tests with pass marks, and fixes if a test fails.

## Repository layout

| Path | Contents |
|---|---|
| `PLAN.md` | Full design plan: requirements, architecture, the printed then machined path, aluminum machining notes, open questions |
| `BUILD_STAGES.md` | Staged build and test guide |
| `IDEAS.md` | Improvements not yet adopted (tilt index pin, steel shaft, CF filament, …) |
| `BOM.md` | Bill of materials: cheap parts for both units now, expensive parts staged |
| `stl/` | Print-ready STLs, laid on their print faces, numbered by stage and assembly order |
| `cad/TEVC_MM_assembly_right45.step` | Full right-hand assembly as STEP, readable by any CAD program. `BUY_*` and `REF_*` bodies are stand-ins for bought parts and the electrode |
| `cad/TEVC_MM_assembly_right45.sc` | The same design in SolidCraft's native format |
| `research/` | Background reports with sources: TEVC rig requirements, commercial manipulator mechanics, expired prior-art patents, components and machining rules |
| `renders/` | Images |

## Background

This project began by examining the printed manipulator in [Thingiverse 6242578](https://www.thingiverse.com/thing:6242578) by BYU_CMR. That design is a printed slide driven by a threaded rod through a captive nut, licensed CC BY-NC. It was too flexible for electrophysiology, so this is a **new design**. **No files or geometry from it are included here.**

The research notes list expired patents whose mechanisms are free to use, and a few active ones to avoid. Those notes are engineering background, **not legal advice**.

## Safety and use

This is a research tool and has not been validated. It is not a medical device.

If you machine it in metal, ground it properly for electrophysiology: one central ground point, with bare contact pads or ground lugs. Anodized surfaces neither insulate nor ground reliably. See PLAN.md §2 and §7.

## License

Hardware design files and documentation are released under the **[CERN Open Hardware Licence v2 – Permissive (CERN-OHL-P-2.0)](LICENSE)**, the hardware counterpart to MIT-style licences. You may use, modify, make and sell it; keep the licence notice.
