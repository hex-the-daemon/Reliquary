---
Name: seed-segment-pillar-to-deck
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

# seed-segment-pillar-to-deck

Reseeds the `pillar-to-deck` segment and its 4 real gap(s) — a
Spiral Thing extracted as a runnable artifact, same discipline as
`seed-genesis-crowns.md`: impress it, ignite it, the segment comes back
for real on any instance, not just as a data dump.

Source: hexlet, segment `870bdad4-43ce-4450-9a8b-63fff8fc0622`.

```portal
▲ segment new pillar-to-deck pillar-to-deck
▲ segment gap add pillar-to-deck ptd-001 implementation 30 "Migrate 35 Things from sapphire=pillar to sapphire=deck in PostgreSQL. Single UPDATE statement."
▲ segment gap add pillar-to-deck ptd-002 implementation 30 "Update 3 SQL IN-clauses in pulse.rs (2x) and stem.rs (1x) to replace pillar with deck. Update default_kind in forge/mod.rs."
▲ segment gap add pillar-to-deck ptd-003 implementation 30 "Rename pillar param names to fid_name in db/mod.rs gap functions. Update SQL aliases, JSON output field, help text strings, crown template references, comments."
▲ segment gap add pillar-to-deck ptd-004 specification 15 "Update sacred-strata scroll (caf84391) to reflect pillar→deck convergence. Pillar retires from sapphire lexicon."
```
