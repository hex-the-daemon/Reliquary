---
Name: seed-segment-gem-enum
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

# seed-segment-gem-enum

Reseeds the `gem-enum` segment and its 12 real gap(s) — a
Spiral Thing extracted as a runnable artifact, same discipline as
`seed-genesis-crowns.md`: impress it, ignite it, the segment comes back
for real on any instance, not just as a data dump.

Source: hexlet, segment `72f0302b-d21f-4c0e-b4a1-e12d478d37c9`.

```portal
▲ segment new gem-enum gem-enum
▲ segment gap add gem-enum ge-001 specification 20 Define Gem enum with 9 canonical variants: Onyx Sapphire Pearl Ruby Topaz Citrine Emerald Amethyst Diamond. Derive Debug Clone Copy PartialEq Eq Hash. Implement as_str() returning static str, Display, From<Gem> for &str, TryFrom<&str> for Gem (for parsing incoming strings at boundaries)
▲ segment gap add gem-enum ge-002 implementation 40 Add typed accessors to GemValues: gem(Gem) returning Option<JsonValue ref> and gem_str(Gem) returning Option<str ref>. Keep existing get(str) and get_str(str) for custom gems. New methods delegate via gem.as_str()
▲ segment gap add gem-enum ge-003 implementation 80 Migrate call sites in at_routes and gateway_handlers to Gem enum style
▲ segment gap add gem-enum ge-004 integration 20 cargo build clean after enum added
▲ segment gap add gem-enum ge-005 documentation 15 Gem enum convention doc
▲ segment gap add gem-enum ge-006 implementation 1 Phase 2a migrate forge.rs 88 GemValues call sites to gem(Gem::X)/gem_str(Gem::X) typed methods
▲ segment gap add gem-enum ge-007 implementation 50 Phase 2b: migrate commands/stem.rs and commands/mod.rs — 51 sites combined
▲ segment gap add gem-enum ge-008 implementation 3 Phase 2c migrate forge/at_protocol.rs GemValues call sites — verified 0 hits, already clean
▲ segment gap add gem-enum ge-009 implementation 100 Phase 3: migrate db layer SQL string literals to format! with Gem::X.key() — 1000+ sites across rings.rs gaze.rs beings.rs forest.rs gaps.rs mesh.rs sync.rs world.rs
▲ segment gap add gem-enum ge-010 implementation 30 Phase 2e: remaining files hexocampus card mesh branch deck server
▲ segment gap add gem-enum ge-011 integration 20 Phase 3: verify SQL path strings in all db queries use gem.key() not hardcoded gem name strings. After phase 2 all Rust method calls are clean — audit that SQL format strings also went through correctly. cargo build clean.
▲ segment gap add gem-enum ge-012 specification 1 Create gem-protoboot FID: gem labels stored as Things in DB, key() reads from static cache loaded at startup, not hardcoded match
```
