---
Name: seed-segment-box-cylinders
Kind: torch
Loc:
  world:
  - all
Access:
  visibility: public
Link:
  amulet:
  - 0b67eea6-7b9d-4cfa-8dda-7e80a4332b30
Mark:
  rerun: duplicates
  rerun_note: "▲ segment new / gap add do not check for existing — a second run creates a duplicate segment and every gap again (verified on vacuum Day 00543). Ignite once per instance."
---

# seed-segment-box-cylinders

Reseeds the `box-cylinders` segment and its 6 real gap(s) — a
Spiral Thing extracted as a runnable artifact, same discipline as
`seed-genesis-crowns.md`: impress it, ignite it, the segment comes back
for real on any instance, not just as a data dump.

Source: hexlet, segment `06710e64-ed6b-443f-9ee9-f90b50e9a7b3`.

```portal
▲ segment new box-cylinders box-cylinders
▲ segment gap add box-cylinders bc-001 implementation 40 Cylinder geometry: render each Box Thing as a 3D cylinder in the world
▲ segment gap add box-cylinders bc-002 implementation 30 Dice assignment: dice float inside their assigned cylinder based on obsidian.box
▲ segment gap add box-cylinders bc-003 implementation 25 Cylinder navigation: camera moves between cylinders, each is a knowledge domain
▲ segment gap add box-cylinders bc-004 implementation 20 Cylinder labels: Box name rendered on cylinder exterior, count of contained dice
▲ segment gap add box-cylinders bc-005 implementation 35 AcheCloud view: zoom into a cylinder to see vector point cloud of its Things
▲ segment gap add box-cylinders bc-006 implementation 15 Cylinder sizing: radius and height scale based on number of Things in the Box
```
