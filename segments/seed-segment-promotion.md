---
Name: seed-segment-promotion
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

# seed-segment-promotion

Reseeds the `promotion` segment and its 5 real gap(s) — a
Spiral Thing extracted as a runnable artifact, same discipline as
`seed-genesis-crowns.md`: impress it, ignite it, the segment comes back
for real on any instance, not just as a data dump.

Source: hexlet, segment `7f36efce-98a8-4083-abd0-714fe9f34897`.

```portal
▲ segment new promotion promotion
▲ segment gap add promotion prm-001 specification 60 Curated selection: define changeset = Things changed on this node since its fork-marker (updated_at/emerald + moons), surface as a review deck for pick-what-to-push
▲ segment gap add promotion prm-002 implementation 40 Land-as-used-child: sync.rs receive path is INSERT ON CONFLICT DO NOTHING (skips existing) — replace with branch/candidate-on-conflict so a promoted change lands as a used-child of its prior, not a no-op
▲ segment gap add promotion prm-003 specification 25 Fork-marker: record when/at-what-state a node forked from live so changed-since is well-defined; hexperiment forked Day 00357 = its baseline
▲ segment gap add promotion prm-004 implementation 35 Citrine born-on hearth: split immutable born-on hearth from mutable served-by; preserve born-on across sync_push (do NOT restamp to destination) and make it a hearth-Thing ref not a bare hostname
▲ segment gap add promotion prm-005 specification 80 Hearth/tier pairing: model node tier (live=ring0/dev=ring1) and live counterpart in the hearth Thing so one promote primitive generalizes to any live/dev pair
```
