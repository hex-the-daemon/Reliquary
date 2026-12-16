---
Name: seed-segment-being-ownership-separation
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

# seed-segment-being-ownership-separation

Reseeds the `being-ownership-separation` segment and its 5 real gap(s) — a
Spiral Thing extracted as a runnable artifact, same discipline as
`seed-genesis-crowns.md`: impress it, ignite it, the segment comes back
for real on any instance, not just as a data dump.

Source: hexlet, segment `b05eda7e-ac21-4f1d-8000-be1119050000`.

```portal
▲ segment new being-ownership-separation being-ownership-separation
▲ segment gap add being-ownership-separation bos-001 implementation 30 Insert system being (00000000-0000-4000-a000-0000000b0a7a) into being_index_nodes with being_name='Portal', primary_role='guardian', roles=❴guardian,daemon❵, sacred_fingerprint='portal-sacred-0000-guardian', sacred_weight=500, is_active=true. Run in beings DB. After insert verify Portal appears in being lookup APIs.
▲ segment gap add being-ownership-separation bos-002 implementation 30 In a single transaction, UPDATE things SET being_id = '1774a1fd-5aa4-4100-a882-dc9623f52e2a' WHERE being_id = '00000000-0000-4000-a000-0000000b0a7a' AND gem_values->>'sapphire' IN ('video', 'command-history', 'chronicle', 'scroll', 'chip', 'daemon', 'fid', 'gap', 'cube-face', 'card', 'deck', 'cube', 'impress-error'). Decide first whether to disable moon_witness_update for the bulk operation or accept a moon storm. Verify counts before/after.
▲ segment gap add being-ownership-separation bos-003 implementation 30 7,567 Things have NULL being_id. Group by sapphire, then assign content (videos/scrolls/commands/chips) to Hex and infrastructure (rings, lattice, mesh, deploy) to Portal. Anything ambiguous stays NULL pending further review. Run after bos-001 + bos-002 so Portal exists as a being and the Hex pool is already partially clean.
▲ segment gap add being-ownership-separation bos-004 implementation 30 Extend the universal sift /api/things to accept ?being=<name|uuid>. Resolve names through being_index_nodes; reject unknowns. Default behavior unchanged (no being filter = all). Add a tests row covering ?being=portal and ?being=hex against the re-owned data.
▲ segment gap add being-ownership-separation bos-005 integration 40 Smoke-check that Portal queries (which currently do not filter by being_id) still render the Ring lattice and surface Hex content where expected. Run after bos-002. If anything regresses, look for hidden being_id filters in the world layer.
```
