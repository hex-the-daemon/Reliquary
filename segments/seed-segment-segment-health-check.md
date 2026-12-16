---
Name: seed-segment-segment-health-check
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

# seed-segment-segment-health-check

Reseeds the `segment-health-check` segment and its 4 real gap(s) — a
Spiral Thing extracted as a runnable artifact, same discipline as
`seed-genesis-crowns.md`: impress it, ignite it, the segment comes back
for real on any instance, not just as a data dump.

Source: hexlet, segment `cff6999d-390d-4ad0-9c8f-0c61ad962b86`.

```portal
▲ segment new segment-health-check segment-health-check
▲ segment gap add segment-health-check fhc-001 implementation 40 Fix orphan overcounting: health check builds fid_ids from ring-scoped can_see query but gap_summaries is unfiltered — use DB join instead of in-memory set membership check
▲ segment gap add segment-health-check fhc-002 implementation 25 Add fid health fix subcommand: ▲ fid health fix — recreates stub FID Things for orphaned groups using recovered gap name prefixes, restoring obsidian.fid links
▲ segment gap add segment-health-check fhc-003 implementation 20 Investigate root cause of FID disappearance — 7 FID Things gone with no deletion moon records, likely multi-node sync gap where gaps synced but parent FID Things did not
▲ segment gap add segment-health-check gap-mislink implementation 20 45 gaps have diamond.ring pointing at their parent SEGMENT's own ring (38) or an unrelated topic ring (7, database-mirror-architecture) instead of the shared gap ring 6c2b01ed-1db0-4691-9f9e-b8ab61eec962. Silent — the gap and its diamond.segment link are otherwise correct, but update_gap_status/gap priority/gap done all require ring.name='gap' to find the row, so these 45 gaps cannot be closed or reprioritized via the normal command path. Found via bos-004. Fix: bulk UPDATE diamond.ring to the shared gap ring for all affected rows, verify counts return to zero.
```
