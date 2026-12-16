---
Name: seed-segment-siphon-filter-expansion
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

# seed-segment-siphon-filter-expansion

Reseeds the `siphon-filter-expansion` segment and its 8 real gap(s) — a
Spiral Thing extracted as a runnable artifact, same discipline as
`seed-genesis-crowns.md`: impress it, ignite it, the segment comes back
for real on any instance, not just as a data dump.

Source: hexlet, segment `10da6c1d-9f66-4532-94ee-90a74a6d1c71`.

```portal
▲ segment new siphon-filter-expansion siphon-filter-expansion
▲ segment gap add siphon-filter-expansion forge-crud-unification integration 30 forge-crud-unification
▲ segment gap add siphon-filter-expansion gem-filter-syntax specification 20 gem-filter-syntax
▲ segment gap add siphon-filter-expansion gem-query implementation 50 gem-query
▲ segment gap add siphon-filter-expansion onyx-contains-filter impl 20 Add onyx_contains=<str> filter using ILIKE on gem_values->>'onyx' — enables routing by partial name match
▲ segment gap add siphon-filter-expansion ring-filter impl 25 Add ring=<ring-name> filter to siphon command parser and SiphonRule struct — resolves ring name to UUID then matches diamond.ring
▲ segment gap add siphon-filter-expansion ruby-key-filter impl 30 Add ruby_key=<key>:<value> filter checking gem_values->'ruby'->>'key' = value — allows routing on arbitrary ruby subfields
▲ segment gap add siphon-filter-expansion type-to-verb-refactor implementation 100 type-to-verb-refactor
▲ segment gap add siphon-filter-expansion worker-eval-parity integ 15 Ensure all new filter types work in both the siphon command SQL builder and the worker in-memory rule evaluator — no filter/worker divergence
```
