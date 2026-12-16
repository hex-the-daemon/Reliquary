---
Name: seed-segment-world-thing-box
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

# seed-segment-world-thing-box

Reseeds the `world-thing-box` segment and its 8 real gap(s) — a
Spiral Thing extracted as a runnable artifact, same discipline as
`seed-genesis-crowns.md`: impress it, ignite it, the segment comes back
for real on any instance, not just as a data dump.

Source: hexlet, segment `58336525-6ea0-499d-9fd9-fa60172e07b6`.

```portal
▲ segment new world-thing-box world-thing-box
▲ segment gap add world-thing-box dual-path-faces specification 1 Each die face maps two paths — vessel (domain, session, page) and data (siphon, box, Things). Same Thing at the bottom. The face is the Mylar between experience and plumbing.
▲ segment gap add world-thing-box hearth-node specification 1 Hearth is the node — the root of both paths. Going to The Well through the Mesh is the data path. Going to portal.hex-os.dev is the vessel path. Same Things, different door.
▲ segment gap add world-thing-box mesh-die specification 1 Mesh Die — box whose faces are Hearth nodes. Edge state colors the wireframe. Smash a face to enter that node as a sub-die. Recursive — dice all the way down.
▲ segment gap add world-thing-box wtb-001 implementation 1 Promote HUD wireframe to interactive world Mylar — 6 faces with per-face content (floor=grid, ceiling=pulse, back=scroll, sides=ring hierarchy, front=camera)
▲ segment gap add world-thing-box wtb-002 implementation 1 World box handles — 6 draggable face wisps at world scale. Drag wall = resize diorama. Uses same aura handle system as piece boxes.
▲ segment gap add world-thing-box wtb-003 implementation 1 Camera-as-wisp — camera position/rotation tracked as a wisp Thing. Your POV is a wisp flying inside the world box.
▲ segment gap add world-thing-box wtb-004 implementation 1 World bounds from content — auraBox computed from convex hull of all placed pieces. Box auto-sizes to fit the layout.
▲ segment gap add world-thing-box wtb-005 implementation 1 Cosmostack config Thing (7849c298) becomes sapphire=world with auraBox bounds and citrine.cosmostack for world-level state
```
