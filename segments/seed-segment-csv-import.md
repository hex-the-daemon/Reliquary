---
Name: seed-segment-csv-import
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

# seed-segment-csv-import

Reseeds the `csv-import` segment and its 8 real gap(s) — a
Spiral Thing extracted as a runnable artifact, same discipline as
`seed-genesis-crowns.md`: impress it, ignite it, the segment comes back
for real on any instance, not just as a data dump.

Source: hexlet, segment `93fc0861-ae49-4826-ab08-57fe02c3898d`.

```portal
▲ segment new csv-import csv-import
▲ segment gap add csv-import ci-001 specification 15 Extension dispatch: route .csv files in impress_single_file to impress_csv_file. Mirrors how .mp4 routes to impress_video_file. Single-line addition.
▲ segment gap add csv-import ci-002 implementation 20 CSV import via ▼ earth csv <path> [--ring <name>] [--map col:gem.path] — creates Things with dedup hash
▲ segment gap add csv-import ci-003 implementation 20 MD table import via ▼ earth md <path> — parse markdown tables into Things, same column→gem mapping
▲ segment gap add csv-import ci-004 implementation 20 CSV export via △ export csv <ring> [--gems onyx,sapphire,topaz.amount] — query ring, output columns from gem paths
▲ segment gap add csv-import ci-005 specification 15 Profane convention: gem-map directive as # gem-map: col1=slot1, col2=slot2 first-line comment in CSV. Sidecar .gemmap.toml alternative for permanent declarations. Validation that all declared slots are valid Gem variants.
▲ segment gap add csv-import ci-006 implementation 20 Inline with scroll sync: ▼ earth scroll sync recognizes embedded MD tables and imports them as Things
▲ segment gap add csv-import ci-007 integration 30 Round-trip + idempotency tests: load Legend, then Subu, re-load both - second run must produce zero new Things. Cross-format: Subu row referencing missing Legend value reports clear error.
▲ segment gap add csv-import ci-008 documentation 20 Example CSVs in Masks plus error message tour: unknown signature, missing Legend reference, malformed gem-map, idempotency reports. Help text in impress when given a .csv path.
```
