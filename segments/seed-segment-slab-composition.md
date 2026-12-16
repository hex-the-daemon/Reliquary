---
Name: seed-segment-slab-composition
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

# seed-segment-slab-composition

Reseeds the `slab-composition` segment and its 6 real gap(s) — a
Spiral Thing extracted as a runnable artifact, same discipline as
`seed-genesis-crowns.md`: impress it, ignite it, the segment comes back
for real on any instance, not just as a data dump.

Source: hexlet, segment `2f238158-6441-4c75-815f-021deb9d2b01`.

```portal
▲ segment new slab-composition slab-composition
▲ segment gap add slab-composition sc-001 specification 1 Slab content model. Define which dice are top-level slab dice vs nested inside Grimoire. The Grimoire die contains ALL content dice as children. Some dice are promoted to top-level for accessibility but also exist inside the Grimoire lattice. Promotion is a property, not duplication.
▲ segment gap add slab-composition sc-002 specification 1 Subu triptych elevation. Past, Today, Future dice float high above the top slab dice, not on the slab floor. They are temporal observers not content participants. Position them in the SubuGlass vertical space above the slab, not at z=-2 front row as currently hardcoded in enterHomePhase.
▲ segment gap add slab-composition sc-003 specification 1 State die to HUD Box. State die moves off the slab into the HUD space. It is always visible as an overlay rather than competing for slab real estate. The state-die FID is complete at 10.0 so the die exists. This gap repositions it to HUD context.
▲ segment gap add slab-composition sc-004 implementation 200 Data-driven enterHomePhase. Replace hardcoded dice layout in enterHomePhase with a data-driven model. Query which dice are promoted to top-level from their gem values or ring membership. The slab renders whatever the hierarchy says belongs at the current depth level, not a fixed set.
▲ segment gap add slab-composition sc-005 specification 1 Chronological-gap binding. The post-face belongs to its day-die: siblings are the moments of the same chronological gap, the emergent day=N view (kin chronicle-command ccmd-005). A single-moment day collapses to subu — the face replicates on the smallest die. Die size = moment count, floor = subu. One uniform slab render rule, no special cases.
▲ segment gap add slab-composition sc-006 specification 1 Today Subu gravity. Within a day, Things are not equally related: diamond edges and shared targets pull them into sub-globs. Today Subu renders internal structure — position = time, gravity = relation density. A post with its like-orbit is one gravitational cluster inside the day; unrelated moments drift apart. Influences sc-002 triptych: Today is a structured body, not a flat created-today list.
```
