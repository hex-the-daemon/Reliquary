---
Name: seed-segment-state-die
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

# seed-segment-state-die

Reseeds the `state-die` segment and its 6 real gap(s) — a
Spiral Thing extracted as a runnable artifact, same discipline as
`seed-genesis-crowns.md`: impress it, ignite it, the segment comes back
for real on any instance, not just as a data dump.

Source: hexlet, segment `755fe6db-75d0-4dd5-a1e1-ec24d561940a`.

```portal
▲ segment new state-die state-die
▲ segment gap add state-die sd-001 implementation 20 Create State Die Thing — sapphire=world-state, 8 faces (4 paired states), octahedron geometry. Lives in world ring.
▲ segment gap add state-die sd-002 implementation 20 Spawn State Die in cosmostack on boot — positioned near camera start, always visible. Not part of golden spiral — fixed anchor point.
▲ segment gap add state-die sd-003 implementation 20 S-cycle rotates the State Die — when State changes, the world die physically rotates to show the new face. Animate the rotation.
▲ segment gap add state-die sd-004 implementation 20 Rolling the State Die — Space on the State Die rolls it physically. Landed face determines new elemental state. Random state change.
▲ segment gap add state-die sd-005 implementation 20 Runeboard S cell mirrors State Die — both read/write _sElement. Runeboard shows the glyph. World shows the die. Click either to cycle.
▲ segment gap add state-die sd-006 implementation 20 Web Vessel state engine unification — threshold/primordial/sphere maps to fire/earth/air. Stateless = void. The runeboard state cycle IS the world state.
```
