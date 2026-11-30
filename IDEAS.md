# Ideas list

These are not adopted yet. Test the current design first, then pull an item in when a stage test shows it is needed.

| # | Idea | Problem it addresses | Notes | Added |
|---|---|---|---|---|
| 1 | **Tilt index pin.** Ø3 holes through the PivotBlock and PivotHub at fixed angles, e.g. 30/45/60° (right hand) and 120/135/150° (left hand), plus a Ø3 dowel | The printed tilt clamp can slowly creep and sag under the off-centre load of the insert/retract assembly, which by rough numbers is a decent fraction of what a plastic clamp holds. Pipette changes also lose the angle | The pin carries the load and the clamp only takes out play. The angle returns exactly after a swing-out. Uses the same Ø3 dowels as the spring rods. You lose angles between the holes | 2026-11-30 |
| 2 | **Steel tilt shaft.** A short Ø16 steel shaft held in a socket in the PivotHub, replacing the printed shaft | A printed shaft in a printed bore clamps weakly and creeps | The metal version needs this anyway (PLAN §7). Combine with idea 1 | 2026-11-30 |
| 3 | **PETG-CF or PC-CF filament**, instead of PETG | PETG is flexible and creeps under constant spring load | Needs a hardened nozzle. Avoid PA6-CF: it absorbs water and changes size, which shows up as drift. CF is more brittle (go easy on the split clamps) and slightly conductive | 2026-11-30 |
| 4 | **Heat-set inserts.** A print-only variant with insert-size holes, about Ø5.6 for M4 | Tapped plastic threads wear out after repeated assembly | Mainly for the 4-screw mounting holes that get unbolted between stages | 2026-11-30 |
| 5 | **Metal strip under the rail.** Bond a 3 mm steel or aluminium flat strip under each rail | The printed groove may not be flat or stiff enough | Try it if stage 1's straightness or stiffness test fails and the indicator shows the base bending | 2026-11-30 |
| 6 | **Axis locks.** A nylon-tipped set screw against the side of the rail block, or a symmetric clamping brake (from Märzhäuser's expired patent US4700585A) | Drift, especially on Z | PLAN §6 | 2026-11-30 |
| 7 | **Swing-out stop collar** on the tilt shaft | Swinging out for a pipette change and back to the same angle | Idea 1 may make this unnecessary. Don't copy the magnetic stop in active patent US10071486B2 | 2026-11-30 |
| 8 | **Angle scale.** 5° marks on the PivotBlock boss with a pointer on the hub | Reading the angle when it's set by eye | PLAN §6 | 2026-11-30 |
| 9 | **Coarse/fine on the insert/retract axis.** A screw within a screw (Narishige's expired US5771749A) or a 10:1 lever (expired US4139948A) | 25 mm at 0.5 mm per turn may feel slow | Probably unnecessary, because the holder slides in its clamp for coarse positioning | 2026-11-30 |
