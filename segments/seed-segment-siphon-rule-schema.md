---
Name: seed-segment-siphon-rule-schema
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

# seed-segment-siphon-rule-schema

Reseeds the `siphon-rule-schema` segment and its 3 real gap(s) — a
Spiral Thing extracted as a runnable artifact, same discipline as
`seed-genesis-crowns.md`: impress it, ignite it, the segment comes back
for real on any instance, not just as a data dump.

Source: hexlet, segment `4cd45415-afa9-4977-b357-7f193222e312`.

```portal
▲ segment new siphon-rule-schema siphon-rule-schema
▲ segment gap add siphon-rule-schema ring-placement spec 10 siphon-rule Things live in a dedicated `siphon-rule` ring (sapphire=ring, name=siphon-rule), auto-bootstrapped by find_or_create_siphon_rule_ring() mirroring the existing find_or_create_box_ring() pattern at compress.rs:280. Rings overlap (Venn-diagram model) — a Thing's primary ring is set via diamond.ring, with additional ring memberships expressible by extending diamond as needed. Archetype-to-ring resolution flows through the existing forge::gems::get_ring_id(archetype) cache.
▲ segment gap add siphon-rule-schema ruby-fields spec 30 Siphon-rule schema distributed by gem canon (gap title kept for continuity, but fields span multiple gems): sapphire="siphon-rule" (archetype). onyx=<rule-name> (identity). topaz.priority=<int> (eval order; lower runs first). ruby.active=<bool> (on/off flag). ruby.filter_sapphire=<sapphire-value> (which archetype to match — primary filter). diamond.target_box=<box-uuid> (REQUIRED — destination Box). Optional filters: diamond.filter_ring=<ring-uuid>, ruby.filter_onyx_contains=<substring>, ruby.filter_ruby_key=<key>:<value>. Rule validity: must have target_box AND at least one filter_*. Evaluator combines all filter_* with AND.
▲ segment gap add siphon-rule-schema seed-rules impl 40 Operator-owned seeding. Guidance scroll impressed into Portal at Thing f48a01cc-6386-41e2-9629-e60d170f89e7 ("Siphon Rules — Seeding Guidance", Day 350). File: Masks/being/day350-siphon-rules-seeding.scroll.md. Covers: schema reference, lifecycle (create box → mint rule → restart daemon with PORTAL_SIPHON_WORKER → verify), retro pass procedure, safety nets (opt-in env vars, skip-already-boxed, box/ring exclusion), and implementation pointers. Hex will mint the first set of siphon-rule Things himself per the scroll's lifecycle steps.
```
