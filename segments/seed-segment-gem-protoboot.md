---
Name: seed-segment-gem-protoboot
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

# seed-segment-gem-protoboot

Reseeds the `gem-protoboot` segment and its 5 real gap(s) — a
Spiral Thing extracted as a runnable artifact, same discipline as
`seed-genesis-crowns.md`: impress it, ignite it, the segment comes back
for real on any instance, not just as a data dump.

Source: hexlet, segment `c54e2f13-ebb1-4cbf-92f9-c98fd5973c51`.

```portal
▲ segment new gem-protoboot gem-protoboot
▲ segment gap add gem-protoboot pb-001 specification 80 "Schema: gem-slot Thing kind. 9 instances (one per Gem variant). pearl.title=current default key, pearl.slot=variant name. Idempotent insert during schema bootstrap."
▲ segment gap add gem-protoboot pb-002 implementation 60 "Lazy OnceLock cache + Gem::key() rewrite. Read cached &'static str (Box::leak from owned String). Falls back to hardcoded default when cache uninitialized. Bootstrap-order safe."
▲ segment gap add gem-protoboot pb-003 implementation 30 "Bootstrap wiring: call gems::load_cache(&pool) after schema setup. Idempotent. Failure logs warning, keeps defaults — does not crash boot."
▲ segment gap add gem-protoboot pb-004 integration 50 "Tests: key() returns default when cache empty; key() returns cached after load_cache; load_cache with empty DB → all defaults; load_cache with one renamed slot → that slot returns new key, others default."
▲ segment gap add gem-protoboot pb-005 documentation 20 "Note in forge/gems.rs: rename not yet wired (cache loads once at boot). Link to gem-key-cow follow-up FID for return-type cleanup. Pointer to ge-013 placeholder for rename API."
```
