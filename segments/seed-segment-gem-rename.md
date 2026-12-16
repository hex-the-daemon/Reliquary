---
Name: seed-segment-gem-rename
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

# seed-segment-gem-rename

Reseeds the `gem-rename` segment and its 5 real gap(s) — a
Spiral Thing extracted as a runnable artifact, same discipline as
`seed-genesis-crowns.md`: impress it, ignite it, the segment comes back
for real on any instance, not just as a data dump.

Source: hexlet, segment `11136f59-fba8-4ba8-8581-c8994c000537`.

```portal
▲ segment new gem-rename gem-rename
▲ segment gap add gem-rename gr-001 specification 30 "Decide locking + conflict policy. ACCESS EXCLUSIVE LOCK during rewrite. Pre-flight conflict check: abort if target key already present in any row. Cache: ArcSwap<HashMap> for atomic swap, no restart needed."
▲ segment gap add gem-rename gr-002 implementation 80 "Switch GEM_KEY_CACHE: OnceLock → ArcSwap<HashMap<Gem, &'static str>>. Update Gem::key() to read via .load(). Initial population becomes a swap from defaults."
▲ segment gap add gem-rename gr-003 implementation 120 "Add ▲ gem rename <slot> <new-key> command in commands/forge.rs. UPDATE things SET gem_values = (gem_values - ) || jsonb_build_object(, gem_values->) WHERE gem_values ? . Update gem-slot Thing pearl.title in same txn. Trigger cache rebuild + ArcSwap."
▲ segment gap add gem-rename gr-004 integration 60 "Tests: rename round-trip (onyx→name→onyx), conflict detection when target key exists, transaction rollback on forced mid-write error. Dry-run flag (--dry-run) reports row count + conflicts without writing."
▲ segment gap add gem-rename gr-005 documentation 20 "Remove 'rename not yet wired' caveat from forge/gems.rs doc comments. Mark gem-key-cow as ready to start."
```
