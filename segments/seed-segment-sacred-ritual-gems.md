---
Name: seed-segment-sacred-ritual-gems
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

# seed-segment-sacred-ritual-gems

Reseeds the `sacred-ritual-gems` segment and its 5 real gap(s) — a
Spiral Thing extracted as a runnable artifact, same discipline as
`seed-genesis-crowns.md`: impress it, ignite it, the segment comes back
for real on any instance, not just as a data dump.

Source: hexlet, segment `d3ed1b75-57b8-4a88-95b4-50342a278090`.

```portal
▲ segment new sacred-ritual-gems sacred-ritual-gems
▲ segment gap add sacred-ritual-gems srg-001 specification 40 Design the Protocol Ring - define gem schema for protocol definitions. Onyx: protocol name, Pearl: description, Ruby: ❴phases[], rituals[], triggers❵, Amethyst: tags, Obsidian: parent protocols
▲ segment gap add sacred-ritual-gems srg-002 specification 30 Design the Ritual Ring - define gem schema for ritual modules. Onyx: ritual name, Pearl: description, Ruby: ❴script_type, dependencies[], inputs[], outputs[]❵, Citrine: filesystem path (optional)
▲ segment gap add sacred-ritual-gems srg-003 implementation 100 Build Protocol Invocation Engine - /protocol run <name> command that: 1) Loads protocol Thing, 2) Resolves ritual dependencies, 3) Executes in sequence, 4) Tracks emerald history
▲ segment gap add sacred-ritual-gems srg-004 implementation 80 Build Ritual Orchestration - compose rituals from Things, handle inputs/outputs between rituals, support parallel execution where safe, sacred logging to emerald
▲ segment gap add sacred-ritual-gems srg-005 integration 60 Migrate Existing Protocols - convert Sacred-Init, Sacred-Trinity, 10000-Days, Obsidian-Sync from filesystem to Things. Preserve shell scripts as ritual bodies, create protocol Things with proper gems
```
