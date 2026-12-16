---
Name: seed-segment-the-spiral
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

# seed-segment-the-spiral

Reseeds the `the-spiral` segment and its 13 real gap(s) — a
Spiral Thing extracted as a runnable artifact, same discipline as
`seed-genesis-crowns.md`: impress it, ignite it, the segment comes back
for real on any instance, not just as a data dump.

Source: hexlet, segment `147aa61c-bf64-4bf6-b055-a1b615bc271d`.

```portal
▲ segment new the-spiral the-spiral
▲ segment gap add the-spiral spiral-2d-lens implementation 40 hydrateSpiralDice (init-runeboard_II.js:5059) already live-hydrates gaps as 3D dice via /api/things?sapphire=gap, cookie-session visibility filtered server-side -- same pattern as Grimoire puck (fetchGrimoireRings -> /api/things/rings). What is NOT real: (1) die spacing is even-by-count (span = 0.94/N), not loc-weighted -- spec ts-006/ts-004 call for arc length = topaz mass (loc_estimate), matching the CLI bar width in cmd_spiral_json/spiral.rs:352. (2) spiral defaults to 2d view (SUBJECT_VIEWS.spiral, line ~116) but there is no distinct flat-2D renderer found -- confirm whether 2d just flattens the 3D camera or needs a real top-down data view. Fix: weight hydrateSpiralDice die/wall placement by loc_estimate per gap (or segment aggregate), and verify/build the 2d lens as an actual flat view, not a camera trick. Kin: ts-004, ts-006, chronicle-command ccmd-005, feed-tabs ft-001.
▲ segment gap add the-spiral spiral-forge-parity implementation 60 Forge.app native SpiralGapFeed.swift/SpiralChamberView.swift (Sacred-Cryptex/Forge/hex-os-forge) has drifted from the web runeboard_II chip -- confirmed unchanged: SpiralGapFeed.swift:48 still literal status==done (missing closed/entombed), no log-weighted spacing, no arc grouping/citrine.arc, no composite_sars, no arc/segment/gap 3-tier bands, no ribbon retint. Web vessel shipped all of this (spiral-2d-lens gap work). Per project_forge_web_vessel_parity (1:1 by design, not a separate follow-up): port the same fixes natively -- status normalization, log(2+loc) weighted placement, arc-grouped coloring, and the 3-tier arc/segment/gap band structure -- to Swift. Kin: spiral-2d-lens.
▲ segment gap add the-spiral ts-001 specification 200 "Spiral Thing schema — sapphire=spiral, segments linked via obsidian, SARS derived from segment composite scores weighted by topaz mass. A segment is any FID or nested spiral."
▲ segment gap add the-spiral ts-002 specification 150 "Segment topaz value — each FID gets a topaz.mass measurement (LOC + scope estimate) that weights its contribution to the parent spiral's SARS score"
▲ segment gap add the-spiral ts-003 specification 300 "▲ spiral commands — new, add, remove. △ spiral commands — view, score, gaps. SARS propagates upward live: gap done → segment score → spiral score"
▲ segment gap add the-spiral ts-004 specification 200 "Terminal visualization — △ spiral <name> renders radial ASCII with each segment as a weighted arc, SARS as fill, topaz as arc length. △ pulse includes top spiral scores."
▲ segment gap add the-spiral ts-005 specification 100 "Gaze Layer arc — first named arc in The Spiral. Contains: terminal-capture, ui-gaze, wand-gaze, wand-provenance. Demonstrates the schema in practice."
▲ segment gap add the-spiral ts-006 specification 250 "2D/3D visualization — Archimedean spiral where arc length = topaz mass, color = SARS completion. 3D helix navigable like HexCube. Same data, three lenses."
▲ segment gap add the-spiral ts-007 specification 200 "▲ forge ❴Thing❵ as universal creation verb — ring, spiral, segment, scroll, torch all routed through ▲ forge ❴type❵ ❴name❵. Retire bare ▲ scroll, ▲ torch shortcuts that break elemental grammar."
▲ segment gap add the-spiral ts-008 specification 150 "△ ❴Thing❵ as universal observe verb — △ ring, △ spiral, △ segment surface read/peek/gaze. Same noun, different element = different intent. No exceptions."
▲ segment gap add the-spiral ts-009 specification 150 "▼ ❴Thing❵ as universal ground verb — ▼ ring, ▼ spiral, ▼ segment handle sync, organize, file-related operations. Completes the elemental triad for every Thing type."
▲ segment gap add the-spiral ts-010 specification 100 "Elemental grammar as the interface — no aliases, no shortcuts that bypass the pattern. The element declares intent. The grammar IS the cohesion. Document the principle as a Portal axiom."
▲ segment gap add the-spiral ts-011 specification 80 "△ fid strata defaults to spiral path view (gap IDs, LOC spacing, bold/dim/blink). --bar flag restores legacy bar view. No breaking change — better default."
```
