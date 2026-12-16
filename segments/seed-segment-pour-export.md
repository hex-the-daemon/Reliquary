---
Name: seed-segment-pour-export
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

# seed-segment-pour-export

Reseeds the `pour-export` segment and its 1 real gap(s) — a
Spiral Thing extracted as a runnable artifact, same discipline as
`seed-genesis-crowns.md`: impress it, ignite it, the segment comes back
for real on any instance, not just as a data dump.

Source: hexlet, segment `be23562b-e6c6-476b-8147-971932e055f8`.

```portal
▲ segment new pour-export pour-export
▲ segment gap add pour-export pour-export specification 400 # pour-export — planning gap ## Surface ▼ pour <query> --resolution fine|boundary|summary --from <ts> --to <ts> Part of the earth command family (▼). Reads Things, writes a stream. ## Resolution modes - **fine** — every Thing in window, including pulses dropped by pulse_is_trivial. Reconstructs from run_length markers when possible; falls back to compressed boundary when fine pulses were truly discarded. - **boundary** — only Things at run_length boundaries (transitions). Fine-grained where things changed, sparse where things were steady. - **summary** — single rolled-up record per interval (default 1m / 5m / 1h depending on window length). Aggregates across run_length runs. ## Inputs - `<query>` — sapphire filter, ruby/topaz selectors, ring scope, being scope. Same grammar as ▼ scroll. - `--from`, `--to` — RFC3339 timestamps. Defaults: --from = oldest run_length boundary in scope; --to = now. - `--resolution` — fine | boundary | summary. Default boundary. - `--format` — jsonl (default) | csv | md. Mirrors csv-import column-to-gem mapping in reverse. ## Reads - pulses table (compressed) with run_length column. - things table for non-pulse types. - pulse_is_trivial / compress_pulses helpers from migration 006. ## Writes - Streams to stdout for ▼ pour invocation. - Optionally writes a Thing of sapphire=pour-export-snapshot capturing the export manifest (query + resolution + window + content_cid of the stream) so the export itself is addressable. ## Out of scope this gap - Pour replay / re-import (lives in csv-import sibling). - Live tail / streaming pour (would be sapphire=pour-stream). ## Open questions - Boundary semantics when run_length is `1` everywhere — does boundary degenerate to fine? Probably yes. - Summary aggregation strategy per gem (count? min/max? last?) — needs a per-gem rollup table. - Format-csv with nested gems — flatten via csv-import column-to-gem map applied in reverse.
```
