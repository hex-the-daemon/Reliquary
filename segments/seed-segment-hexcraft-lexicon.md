---
Name: seed-segment-hexcraft-lexicon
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

# seed-segment-hexcraft-lexicon

Reseeds the `hexcraft-lexicon` segment and its 5 real gap(s) — a
Spiral Thing extracted as a runnable artifact, same discipline as
`seed-genesis-crowns.md`: impress it, ignite it, the segment comes back
for real on any instance, not just as a data dump.

Source: hexlet, segment `1c71efff-d4a3-4e5e-8879-e096b9eada07`.

```portal
▲ segment new hexcraft-lexicon hexcraft-lexicon
▲ segment gap add hexcraft-lexicon lex-001 specification 60 "Define the wire vocab: top-level fields (Kind, Ring, Crown, Amulets, Staff), gems sub-object with 9 slots (Name, Kind-redundant?, Body, Mark, Data, Loc, Time, Access, Link), value shape per slot. Document as stable contract — implementations may map any internal vocab onto/from it. Decision: do top-level Kind and gems.Kind coexist or does jewelry promotion eat the canonical Link gem?"
▲ segment gap add hexcraft-lexicon lex-002 specification 30 "Versioning + evolution policy. How new top-level fields get added. Reader fallback strategy for old label-keyed records (try variant key first, fall back to default label, fall back to error). Note language-decoupling rationale: the lexicon is ritualistic vocabulary, not Portal-specific."
▲ segment gap add hexcraft-lexicon lex-003 implementation 120 "Rust translation layer at the AT boundary. to_wire(thing) projects gem_values + jewelry into wire shape. from_wire(record) reverses. Single boundary point — no other code does AT projection. Ties into gem-sweep phases 3+4 (at_protocol.rs, at_routes.rs)."
▲ segment gap add hexcraft-lexicon lex-004 integration 50 "Round-trip tests. Sample old-shape records (label-keyed) → reader-fallback test. Sample current Portal Things → to_wire → from_wire → identity. Concurrent gem rename during projection — verify no torn writes."
▲ segment gap add hexcraft-lexicon lex-005 documentation 40 "Portal/rust/LEXICON.md — language-neutral spec. List every wire field, its meaning, expected value shape, version history. Document the three naming layers explicitly."
```
