---
Name: seed-segment-hierarchy-rename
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

# seed-segment-hierarchy-rename

Reseeds the `hierarchy-rename` segment and its 5 real gap(s) — a
Spiral Thing extracted as a runnable artifact, same discipline as
`seed-genesis-crowns.md`: impress it, ignite it, the segment comes back
for real on any instance, not just as a data dump.

Source: hexlet, segment `a2ff758e-8fdc-4aba-8815-dddfb706b9e7`.

```portal
▲ segment new hierarchy-rename hierarchy-rename
▲ segment gap add hierarchy-rename hr-001 implementation 200 Code-only gateway -> threshold rename across HexOS/Portal/rust/src: ~13 files reference gateway. Rename module gateway_handlers.rs -> threshold_handlers.rs, function and identifier renames, no DB table rename (no gateway_chips table exists - chips live in things.things).
▲ segment gap add hierarchy-rename hr-002 implementation 80 JS state rename in static/init-state.js: rename the hexcube state object keys from array/hexcube/cube/cluster/set/node to ritual-hand/sphere/realm/deck/suit/value. Keep the address vector layout but update field names.
▲ segment gap add hierarchy-rename hr-003 implementation 80 3D geometry mapping update in static/init-world.js: replace the levelColors map and per-level geometry selection to reference the new canonical names. Confirm the Three.js scene still resolves geometry per level.
▲ segment gap add hierarchy-rename hr-004 implementation 80 Runeboard level references in static/init-runeboard.js: update every place the runeboard reads or writes a level name to use the canonical hierarchy.
▲ segment gap add hierarchy-rename hr-005 documentation 80 Update SPATIAL-ARCHITECTURE.md to canonicalize the new hierarchy. Replace the legacy table, add a one-line redirect note for the old names, ensure the diagram and examples match the renamed enum.
```
