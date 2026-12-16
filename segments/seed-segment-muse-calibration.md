---
Name: seed-segment-muse-calibration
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

# seed-segment-muse-calibration

Reseeds the `muse-calibration` segment and its 5 real gap(s) — a
Spiral Thing extracted as a runnable artifact, same discipline as
`seed-genesis-crowns.md`: impress it, ignite it, the segment comes back
for real on any instance, not just as a data dump.

Source: hexlet, segment `c325a36b-6398-4591-8adb-efb25bc0f052`.

```portal
▲ segment new muse-calibration muse-calibration
▲ segment gap add muse-calibration mc-001 specification 1 "Define standard test battery with 5+ canonical questions and expected answer criteria for grading"
▲ segment gap add muse-calibration mc-002 implementation 1 "Automated scoring — run test battery via hx, compare responses to expected answers, output A-F grades"
▲ segment gap add muse-calibration mc-003 implementation 1 "Store calibration results as Things with sapphire=calibration, timestamped scores and round metadata"
▲ segment gap add muse-calibration mc-004 implementation 1 "Track score trends over time — detect regressions automatically by comparing latest vs previous calibration Things"
▲ segment gap add muse-calibration mc-005 integration 1 "Integrate with deploy pipeline — run calibration after any RAG or Muse change and surface grade deltas"
```
