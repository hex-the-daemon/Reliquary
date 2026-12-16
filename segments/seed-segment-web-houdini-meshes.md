---
Name: seed-segment-web-houdini-meshes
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

# seed-segment-web-houdini-meshes

Reseeds the `web-houdini-meshes` segment and its 5 real gap(s) — a
Spiral Thing extracted as a runnable artifact, same discipline as
`seed-genesis-crowns.md`: impress it, ignite it, the segment comes back
for real on any instance, not just as a data dump.

Source: hexlet, segment `0cbcbc80-1167-4a2a-9e16-9ef2e08fd782`.

```portal
▲ segment new web-houdini-meshes web-houdini-meshes
▲ segment gap add web-houdini-meshes whm-001 implementation 40 USD→GLB loader in the web vessel: port usd-web-test.html into a reusable loader — fetch the asset Thing payload, convert USD to GLB, return a Three.js mesh. The core of the replacement.
▲ segment gap add web-houdini-meshes whm-002 implementation 25 Resolve a world to its baked mesh via /api/things: query sapphire=asset where ruby.of_world=<world> and ruby.format=usd; the data wiring the loader consumes.
▲ segment gap add web-houdini-meshes whm-003 implementation 40 Replace procedural geometry in the runeboard render path with loaded meshes — swap cs-geometry platonic-solid generation for mesh-Thing loading. Supersedes chip-atomization cs-geometry.
▲ segment gap add web-houdini-meshes whm-004 implementation 20 CID-addressed mesh cache: fetch and convert USD→GLB once, reuse across loads/navigation; avoid re-converting per frame.
▲ segment gap add web-houdini-meshes whm-005 documentation 1 Document the web load path: asset Thing (of_world, format=usd) → /api/things → GLB → Three.js; parity with the Xcode/RealityKit path; the one-mesh-source principle.
```
