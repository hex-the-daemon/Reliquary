---
Name: seed-segment-gem-triad-rename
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

# seed-segment-gem-triad-rename

Reseeds the `gem-triad-rename` segment and its 7 real gap(s) — a
Spiral Thing extracted as a runnable artifact, same discipline as
`seed-genesis-crowns.md`: impress it, ignite it, the segment comes back
for real on any instance, not just as a data dump.

Source: hexlet, segment `19cfc2b9-26cb-48bf-9b3f-f5e8ac330271`.

```portal
▲ segment new gem-triad-rename gem-triad-rename
▲ segment gap add gem-triad-rename gtr-001 specification 20 "Gem key mapping table. Define canonical rename map: onyx→morganite, pearl→turquoise, obsidian→diamond. Mnemonic single-letter keys: M S Q C E D R Z A. Triad names: Identity (M/S/Q), Spatial-Temporal (C/E/D), System (R/Z/A). Frozen before any code touches. No partial renames — the map is the contract."
▲ segment gap add gem-triad-rename gtr-002 implementation 400 "DB migration: rename JSONB keys in all 216K Things. Three UPDATE statements in a single transaction: gem_values - 'onyx' || jsonb_build_object('morganite', gem_values->'onyx') WHERE gem_values ? 'onyx'. Same for pearl→turquoise (217K Things), obsidian→diamond (228K Things). Update DB triggers: trg_set_content_cid exclusion list (currently excludes 'diamond' — now excludes new gem names where appropriate), moon_witness_update diff array (currently watches all 10 gem keys by name). Update any SQL indexes on onyx/pearl/obsidian keys."
▲ segment gap add gem-triad-rename gtr-003 implementation 600 "Rust string literal rename across 47 files. Mechanical sed-pass: 'onyx' → 'morganite', 'pearl' → 'turquoise', 'obsidian' → 'diamond' in all SQL query strings, serde_json::json! macros, gem key extractors. Hotspots: db/mod.rs (66+95 refs), forge/at_protocol.rs (141+41+48), server/at_routes.rs (118+40+38), commands/stem.rs (61+33+31). Careful with 'obsidian' → 'diamond' — the old diamond literals in comments/docs describing the provenance gem must be updated to distinguish from the new Diamond relationship gem. cargo check after each file to catch misses."
▲ segment gap add gem-triad-rename gtr-004 implementation 100 "Chip/frontend rename. All init-*.js chips in DB reference gem keys as strings. Export each chip, replace all 'onyx'/'pearl'/'obsidian' string references with 'morganite'/'turquoise'/'diamond'. Chips: init-world, init-terminal, init-runeboard, init-state, init-shell, init-lmnl. Must deploy in same release window as DB migration — no period where DB has new keys and chips expect old keys. Forge both chip copies per chip (dual-ID pattern)."
▲ segment gap add gem-triad-rename gtr-005 integration 80 "AT Protocol and CID compatibility. forge/at_protocol.rs compute_cid() excludes gems by name — update exclusion list from old names to new names. populate_diamond_gid() currently writes into 'diamond' gem (3 bsky Things) — this name now conflicts with the renamed obsidian. Before gtr-002 lands: decide if bsky AT Protocol fields move to a sub-key of the new diamond gem (diamond._gid?) or if gca-013 resolves this first. thing_to_record_value() strips private gems before federation — update strip list. CID_EXCLUDED_GEMS const: update string values."
▲ segment gap add gem-triad-rename gtr-006 documentation 30 "Update gem canon documentation. MEMORY.md gem canon spec (top of file), CLAUDE.md if present, any in-code doc comments referencing old gem names. Update △ fid strata views that display gem names. Update ▼ xo read display which shows gem names as section headers. Update hx read --verbose output labels. The triad names (Identity/Spatial-Temporal/System) should appear in help text alongside individual gem names."
▲ segment gap add gem-triad-rename gtr-closed documentation 5 "Closed as superseded by gem-rename FID. Live ▲ gem rename <slot> <new-key> command (atomic SQL UPDATE + ArcSwap cache swap, no restart) replaces the originally-planned 1100+ LOC sed pass through 47 files plus chip rewrites. Renames now happen via Gem::X.key() — no string literals to update."
```
