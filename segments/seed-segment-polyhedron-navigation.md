---
Name: seed-segment-polyhedron-navigation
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

# seed-segment-polyhedron-navigation

Reseeds the `polyhedron-navigation` segment and its 5 real gap(s) — a
Spiral Thing extracted as a runnable artifact, same discipline as
`seed-genesis-crowns.md`: impress it, ignite it, the segment comes back
for real on any instance, not just as a data dump.

Source: hexlet, segment `710f27c9-ae9c-483a-8b44-359c04fa3480`.

```portal
▲ segment new polyhedron-navigation polyhedron-navigation
▲ segment gap add polyhedron-navigation pn-001 specification 15 Each Ring tab is a die/deck. Polyhedron shape determined by number of child Rings: 2=coin, 4=tetrahedron, 6=cube, 8=octahedron, 12=dodecahedron, 20=icosahedron. Shape tells the being how dense that path is before they enter.
▲ segment gap add polyhedron-navigation pn-002 specification 15 Hover or click a tab-die to see its faces (child Rings). Each face = one option. Face count = density of that navigation branch.
▲ segment gap add polyhedron-navigation pn-003 implementation 200 Web UI polyhedron renderer — flat representation of die faces (cube net, hex grid, or CSS 3D transform). Shows face count + child Ring names on hover.
▲ segment gap add polyhedron-navigation pn-004 implementation 150 Replace flat tab bar with polyhedron tabs. Each tab renders as its appropriate platonic solid shape (or simplified icon showing face count).
▲ segment gap add polyhedron-navigation pn-005 integration 80 Connect to existing Ring hierarchy API (api_being_ring_children). Face data comes from the Ring children query.
```
