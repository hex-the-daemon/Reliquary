---
Name: seed-segment-gem-ontology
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

# seed-segment-gem-ontology

Reseeds the `gem-ontology` segment and its 8 real gap(s) — a
Spiral Thing extracted as a runnable artifact, same discipline as
`seed-genesis-crowns.md`: impress it, ignite it, the segment comes back
for real on any instance, not just as a data dump.

Source: hexlet, segment `c3dcebef-95e3-4c59-9c82-9d64665e44a5`.

```portal
▲ segment new gem-ontology gem-ontology
▲ segment gap add gem-ontology code-reads-update implementation 120 Update all Rust code that reads ruby metrics to read from topaz instead
▲ segment gap add gem-ontology emerald-timestamp-sweep implementation 60 Sweep timestamps from ruby+topaz into emerald — created_at, completed_at, last_activity, expires_at, created
▲ segment gap add gem-ontology gem-thing-rewrite implementation 40 Rewrite all 10 gem definition Things to match canonical ontology, format, and color
▲ segment gap add gem-ontology go-001 implementation 20 Retire diamond — find canonical home for GravitationalID (uuid, cid, fingerprint) and remove diamond from gem canon
▲ segment gap add gem-ontology go-002 implementation 20 Gem chord 3x3 rendering — visualize any Thing's gem presence as a lit/dark 3x3 grid face
▲ segment gap add gem-ontology go-003 implementation 20 Add 3x3 grid position to each gem Thing — topaz.row, topaz.col, ruby.axis (identity/data/expression)
▲ segment gap add gem-ontology ruby-topaz-audit specification 30 Bidirectional audit — ruby numerics→topaz, topaz qualitative squatters→ruby
▲ segment gap add gem-ontology ruby-topaz-migration implementation 80 Migrate: ruby numerics to topaz + topaz tags/statuses to ruby, both directions
```
