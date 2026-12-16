---
Name: seed-segment-gem-numeric-slots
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

# seed-segment-gem-numeric-slots

Reseeds the `gem-numeric-slots` segment and its 9 real gap(s) — a
Spiral Thing extracted as a runnable artifact, same discipline as
`seed-genesis-crowns.md`: impress it, ignite it, the segment comes back
for real on any instance, not just as a data dump.

Source: hexlet, segment `b0000000-0000-4000-8000-000000000901`.

```portal
▲ segment new gem-numeric-slots gem-numeric-slots
▲ segment gap add gem-numeric-slots gns-001 implementation 30 Create gem(vals jsonb, name text) returns jsonb. Translates any gem name (old or new) to the slot number using a hardcoded mapping table, then returns vals -> slot. IMMUTABLE so it can be used in expression indexes. Mapping covers all current and historical gem names — onyx, pearl, ruby, topaz, sapphire, citrine, diamond, emerald, amethyst plus historical aliases (obsidian, etc.).
▲ segment gap add gem-numeric-slots gns-002 implementation 30 Drop existing name-keyed indexes (idx_things_onyx, idx_things_realm, idx_things_diamond_ring, idx_things_ruby_type, idx_things_tags, idx_things_day, idx_things_diamond_target_updated). Recreate them using gem(gem_values, 'onyx') etc. so they survive future renames. Verify EXPLAIN plans still use the indexes.
▲ segment gap add gem-numeric-slots gns-003 implementation 30 Single transaction: UPDATE things SET gem_values = (SELECT jsonb_object_agg(slot_for(key), value) FROM jsonb_each(gem_values)). slot_for() translates each name key to its slot number. Run AFTER backup (already done day 331). Verify row counts and spot-check a sample of FIDs/gaps/scrolls before COMMIT. Rollback path: restore from things_day331_pre_numeric_slots_*.sql.
▲ segment gap add gem-numeric-slots gns-004 implementation 30 In src/forge/gems.rs, change Gem::db_key() (or equivalent) to return numeric strings "0".."8" matching slot positions. Gem::key() (display name) stays as-is — that is the human-readable name. db_key() becomes the storage key. Audit all call sites to confirm they use db_key() for SQL/JSON access, not key().
▲ segment gap add gem-numeric-slots gns-005 implementation 30 Sweep src/ for hardcoded gem name strings in SQL (gem_values->>'onyx', gem_values->'diamond'->>'ring', etc.). Replace with either (a) gem(gem_values, 'onyx')->'ring' which is rename-safe, or (b) Gem::Onyx.db_key()-formatted strings. Prefer (a) for human-readable code. Build with cargo build --release and verify all queries still compile.
▲ segment gap add gem-numeric-slots gns-006 implementation 30 In server/mod.rs, when serializing gem_values for API responses (api_being_things, api_things_rings, /wisp/, /init/, etc.), translate numeric slot keys back to display names using the manifest. Clients continue to see ❴"onyx": ..., "pearl": ...❵ on the wire — internal storage is invisible to them. Add a helper jsonb_to_named(vals) that does the reverse mapping.
▲ segment gap add gem-numeric-slots gns-007 implementation 30 Inverse of gns-006. When clients POST/PATCH gem_values containing name keys, translate them to slots before storing. Accept both old and new names (matches the gem() function's tolerance) so clients running old manifest copies still work during the rollout window.
▲ segment gap add gem-numeric-slots gns-008 integration 40 Smoke test on portal.hexperiment.dev: load chips that read gem_values (gaze tooltip, runeboard, deck, etc.), verify HexCore renders correctly, verify AT Protocol publishing still emits the expected gem-named JSON. Anything that hard-coded a gem name should still see that name because of the response translation layer (gns-006).
▲ segment gap add gem-numeric-slots gns-009 integration 40 Once gns-001..008 are landed and verified on hexperiment, perform the actual gem rename that gcb-010 was building toward. With slot-based storage in place, the rename is a manifest-only change: update the slot→name mapping, restart Portal, clients pick up the new names from /api/gems/manifest. Zero DB writes. Validates the whole architecture.
```
