---
Name: seed-segment-subu-tank-physics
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

# seed-segment-subu-tank-physics

Reseeds the `subu-tank-physics` segment and its 6 real gap(s) — a
Spiral Thing extracted as a runnable artifact, same discipline as
`seed-genesis-crowns.md`: impress it, ignite it, the segment comes back
for real on any instance, not just as a data dump.

Source: hexlet, segment `d03dfe2a-707e-48c8-8f31-46e14dd426a8`.

```portal
▲ segment new subu-tank-physics subu-tank-physics
▲ segment gap add subu-tank-physics st-001 specification 30 Tank geometry extraction — derive cylinder radius, height, floor/ceiling Y from subu glass mesh for physics bounds
▲ segment gap add subu-tank-physics st-002 implementation 60 Cylindrical wall collision — bounce gems off tank inner radius with velocity reflection and angular transfer
▲ segment gap add subu-tank-physics st-003 implementation 50 Floor/ceiling bounce — gravity, ground settle with face alignment torque, ceiling bounce on upward launch
▲ segment gap add subu-tank-physics st-004 implementation 40 Gem-to-gem collision — sphere overlap detection + elastic impulse between dice within same tank
▲ segment gap add subu-tank-physics st-005 implementation 30 Pop-launch integration — space bar and click launch gems inside tank with bounded velocity
▲ segment gap add subu-tank-physics st-006 integration 20 Per-tank physics tick — subuPhysicsTick in render loop, scoped per tank group, shared SLAB_PHYSICS constants
```
