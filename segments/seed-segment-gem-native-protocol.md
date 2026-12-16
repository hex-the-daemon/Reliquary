---
Name: seed-segment-gem-native-protocol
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

# seed-segment-gem-native-protocol

Reseeds the `gem-native-protocol` segment and its 10 real gap(s) — a
Spiral Thing extracted as a runnable artifact, same discipline as
`seed-genesis-crowns.md`: impress it, ignite it, the segment comes back
for real on any instance, not just as a data dump.

Source: hexlet, segment `d8362d1c-968b-4ec7-8109-f16b1c7a1994`.

```portal
▲ segment new gem-native-protocol gem-native-protocol
▲ segment gap add gem-native-protocol grv-001 implementation 30 Create GemDef struct and parsing from Gem Things
▲ segment gap add gem-native-protocol grv-002 implementation 30 Implement constraint validators (max_length, valid_uuid, etc.)
▲ segment gap add gem-native-protocol grv-003 implementation 30 Load Gem Things into OnceLock at startup
▲ segment gap add gem-native-protocol grv-004 implementation 30 Hook validation into gem_values write paths
▲ segment gap add gem-native-protocol grv-005 implementation 30 Integration tests for all 10 gem types
▲ segment gap add gem-native-protocol gse-001 specification 40 "Define rule set: gem._field underscore-prefix = immutable (system-only writes). ruby._fingerprint must match being's auth fingerprint at write time. ruby._cid must equal compute_cid(gem_values) recomputed server-side. ruby._gid.uuid must equal document_id. ruby._token_hash system-only. Define GuardError variants per rule for actionable error messages."
▲ segment gap add gem-native-protocol gse-002 implementation 100 "Create forge/gem_guard.rs. Public verify_thing_write(gem_values, old, being_id, is_system) -> Result<(), GuardError>. Walk gem_values map: for each top-level gem, scan sub-keys for _-prefix, compare against old to detect mutation. Apply ruby-specific rules (fingerprint, cid, gid.uuid, token_hash). Return first failure with descriptive error."
▲ segment gap add gem-native-protocol gse-003 implementation 80 "Wire into write paths: db/mesh.rs::insert_thing_with_gems (the central insert), db/mod.rs gem-set paths, db/rings.rs ring writes, forge/gems.rs validation entry points. Each call site fetches old gem_values for diff, calls verify_thing_write, propagates Err. No silent bypass anywhere."
▲ segment gap add gem-native-protocol gse-004 integration 80 "Tests: each rule positive + negative (valid passes, mutation fails). Property test: pick random Thing, mutate any _-prefix field as non-system, expect rejection. CID check: tampered gem_values rejected. Fingerprint mismatch on cross-being write rejected. System-only fields (ruby._token_hash) reject non-system writes."
▲ segment gap add gem-native-protocol gse-005 documentation 30 "Document the guard contract in forge/gem_guard.rs module-level doc: which fields are guarded, why, how to add a new rule. Note dependency on gca-013 (populate_ruby_gid) and gca-014 (CID exclusion) — guard cannot ship until those land."
```
