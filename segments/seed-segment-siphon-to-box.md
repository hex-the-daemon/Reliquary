---
Name: seed-segment-siphon-to-box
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

# seed-segment-siphon-to-box

Reseeds the `siphon-to-box` segment and its 6 real gap(s) — a
Spiral Thing extracted as a runnable artifact, same discipline as
`seed-genesis-crowns.md`: impress it, ignite it, the segment comes back
for real on any instance, not just as a data dump.

Source: hexlet, segment `dfe32f41-0a9a-42ee-934f-05741c80951b`.

```portal
▲ segment new siphon-to-box siphon-to-box
▲ segment gap add siphon-to-box stb-001 specification 250 Box Thing schema and △ box create command — define the 'box' sapphire archetype, gem layout (onyx=name, pearl.title=description, diamond.ring=box-ring), and bootstrap a box ring; implement △ box create <name> as a thin scroll-style creator
▲ segment gap add siphon-to-box stb-002 implementation 350 △ siphon command with gem-path query filter and --to target — parses the gem-path predicate, resolves the target Box by name, runs an UPDATE that sets diamond.box on every matching Thing, emits one moon recording the operation
▲ segment gap add siphon-to-box stb-003 implementation 100 △ siphon --preview dry-run mode that shows what would be siphoned with counts grouped by sapphire — the operator must run preview before any siphon over the safety threshold
▲ segment gap add siphon-to-box stb-004 implementation 150 △ box list and △ box open <name> commands — list returns all Boxes with their Thing counts; open shows contents grouped by sapphire with quick per-kind counts and recent samples
▲ segment gap add siphon-to-box stb-005 implementation 200 Sift API box filter — extend the sift query builder so every list endpoint excludes Things where diamond.box IS NOT NULL by default; pass ?box=<name> to scope to a silo or ?box=* to include all
▲ segment gap add siphon-to-box stb-006 integration 50 Migration moon siphon — first real-world use case: create migration-moons-2026-04 box and siphon every sapphire=updated moon emitted by today's re-ownership batch into it; validates the whole flow under load
```
