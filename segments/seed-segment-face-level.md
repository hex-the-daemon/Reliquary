---
Name: seed-segment-face-level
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

# seed-segment-face-level

Reseeds the `face-level` segment and its 5 real gap(s) — a
Spiral Thing extracted as a runnable artifact, same discipline as
`seed-genesis-crowns.md`: impress it, ignite it, the segment comes back
for real on any instance, not just as a data dump.

Source: hexlet, segment `759876bc-b868-4986-aa38-3c8f9605a2d1`.

```portal
▲ segment new face-level face-level
▲ segment gap add face-level fl-001 implementation 80 Rust: add Face as the 7th variant of NavigationLevel (index 6). Update child() to return None from Face (terminal) and parent() to return Some(Value). All exhaustive matches across the crate must add a Face arm.
▲ segment gap add face-level fl-002 implementation 80 JS state in static/init-state.js: add face to the hexcube state object. Extend hexcubeZoom.levels to length 7. Address vector accepts a 7th pair of glyphs.
▲ segment gap add face-level fl-003 implementation 80 3D geometry + color in static/init-world.js: add a Face geometry (flat hex tile / quad, sized to fit one Value) and pick a distinct color in levelColors. Confirm depth transitions render correctly.
▲ segment gap add face-level fl-004 specification 80 Address system: extend the 6-pair address scheme to support 7 pairs. The 7th pair selects which Face within the Value cell. Update the address-encoder/decoder helpers and any persistence layer that bounds the depth.
▲ segment gap add face-level fl-005 implementation 80 Runeboard at face depth: when the path is parked at Face, the runeboard grid renders the Faces of the parent Value. Selecting a Face primes the rune-generation FID to begin streaming runes inside that Face.
```
