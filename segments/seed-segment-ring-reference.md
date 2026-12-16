---
Name: seed-segment-ring-reference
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

# seed-segment-ring-reference

Reseeds the `ring-reference` segment and its 8 real gap(s) — a
Spiral Thing extracted as a runnable artifact, same discipline as
`seed-genesis-crowns.md`: impress it, ignite it, the segment comes back
for real on any instance, not just as a data dump.

Source: hexlet, segment `96187eeb-d1c6-40d5-8716-463b8984b115`.

```portal
▲ segment new ring-reference ring-reference
▲ segment gap add ring-reference rr-001 implementation 9 Slug-resolver: single fn resolving UUID exact → 8-char prefix → exact onyx → fuzzy name; returns (Thing, AmbiguityVec) so callers can surface a picker
▲ segment gap add ring-reference rr-002 implementation 8 Disambiguation picker: when slug-resolver returns multiple matches, emit a numbered selector and resolve on next input rather than erroring
▲ segment gap add ring-reference rr-003 implementation 7 Short-ID consistency: ensure all output that shows a UUID also shows the 8-char prefix alongside it so users can reference it immediately without copying the full UUID
▲ segment gap add ring-reference rr-004 implementation 6 Ring-forge commands: ▲ ring forge name, ▲ ring add name slug, ▲ ring remove name slug, ▲ ring members name — lifecycle primitives for assembling a ring before mutation or push
▲ segment gap add ring-reference rr-005 implementation 5 Ring-mutation: ▲ gem ring:name gem.path value applies the gem write to every Thing on that ring in a single transaction with a per-member success/fail report
▲ segment gap add ring-reference rr-006 implementation 4 Ring-push: ▲ ring push name live sets access.visibility=public on all members; ▲ ring push name private retracts — preset system so push targets are named not spelled out each time
▲ segment gap add ring-reference rr-007 implementation 3 Ring-seal: ▲ ring seal name locks membership (no add/remove), records sealed_day in emerald; sealed rings can still be mutated and pushed but their composition is frozen
▲ segment gap add ring-reference rr-008 specification 2 Ring-preset registry: named presets stored as Things (sapphire=ring-preset) so ▲ ring push name my-preset can be extended without code changes — push-live is just the first preset
```
