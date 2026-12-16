---
Name: seed-segment-thing-lineage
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

# seed-segment-thing-lineage

Reseeds the `thing-lineage` segment and its 6 real gap(s) — a
Spiral Thing extracted as a runnable artifact, same discipline as
`seed-genesis-crowns.md`: impress it, ignite it, the segment comes back
for real on any instance, not just as a data dump.

Source: hexlet, segment `18fef722-3394-4e89-967f-8aced191b21f`.

```portal
▲ segment new thing-lineage thing-lineage
▲ segment gap add thing-lineage tl-001 specification 20 Generalize chip_snapshots to a thing_snapshots table that works for any sapphire type
▲ segment gap add thing-lineage tl-002 implementation 30 Add snapshot-on-write trigger: before UPDATE on pearl.body, save previous version to thing_snapshots
▲ segment gap add thing-lineage tl-003 implementation 15 Add ruby.lineage_enabled flag: only snapshot Things that opt in (chips, scrolls, cards, config)
▲ segment gap add thing-lineage tl-004 implementation 20 Add restore command: recover previous version from snapshot by Thing name or UUID
▲ segment gap add thing-lineage tl-005 implementation 15 Add diff command: show what changed between current and snapshot version
▲ segment gap add thing-lineage tl-006 implementation 10 Retention policy: keep N snapshots per Thing, prune oldest
```
