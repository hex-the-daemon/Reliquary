---
Name: seed-segment-siphon-rule-registry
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

# seed-segment-siphon-rule-registry

Reseeds the `siphon-rule-registry` segment and its 3 real gap(s) — a
Spiral Thing extracted as a runnable artifact, same discipline as
`seed-genesis-crowns.md`: impress it, ignite it, the segment comes back
for real on any instance, not just as a data dump.

Source: hexlet, segment `0b77d9c6-4104-4d8e-919d-077a7a625af8`.

```portal
▲ segment new siphon-rule-registry siphon-rule-registry
▲ segment gap add siphon-rule-registry match-accessor impl 30 Implemented SiphonRule::matches(gv) + module fn match_rule(gv) in src/things/siphon_rules.rs. matches() AND-combines all declared filter_*: filter_sapphire == sapphire, filter_ring == diamond.ring (UUID parse), filter_onyx_contains substring in onyx, filter_ruby_key (k,v) == ruby.k. Box/ring sapphires never match (infra exclusion mirrors compress.rs:480). match_rule() iterates the priority-sorted registry and returns the first hit, or None if no match / registry empty.
▲ segment gap add siphon-rule-registry struct-and-lock impl 50 Implemented in src/things/siphon_rules.rs. SiphonRule struct mirrors gem schema (name, priority, active, target_box, filter_sapphire, filter_ring, filter_onyx_contains, filter_ruby_key as parsed (key,value) tuple). SIPHON_RULES: OnceLock<Vec<SiphonRule>> cache. init() queries sapphire=siphon-rule via super::query_sapphire(), parses gem_values, skips rules missing target_box or with no filter_*, filters out inactive, sorts by priority ascending. Public accessors: all() returns &[SiphonRule], is_loaded() returns bool. Mirrors the databases.rs registry pattern.
▲ segment gap add siphon-rule-registry wire-init integ 5 Done. Added `pub mod siphon_rules;` to src/things/mod.rs after theme. Added `siphon_rules::init().await?;` to init_registries() after theme::init() — loads last because rules depend on Things being addressable. Build verified clean (cargo build --release).
```
