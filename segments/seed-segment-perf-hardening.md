---
Name: seed-segment-perf-hardening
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

# seed-segment-perf-hardening

Reseeds the `perf-hardening` segment and its 6 real gap(s) — a
Spiral Thing extracted as a runnable artifact, same discipline as
`seed-genesis-crowns.md`: impress it, ignite it, the segment comes back
for real on any instance, not just as a data dump.

Source: hexlet, segment `ae34f7e5-4fc1-46cb-8b1a-9864ccc44c2c`.

```portal
▲ segment new perf-hardening perf-hardening
▲ segment gap add perf-hardening ph-001 implementation 1 Unblock render path on hex/gnosis/lumen: PageSpeed shows 1.5-5.4s render-blocking. Audit head script/link tags served via chip, defer/async non-critical.
▲ segment gap add perf-hardening ph-002 implementation 1 Trim ~396 KiB unused JS shipped identically on hex/lumen (shared chip bundle). Split per chip-atomization pattern; load only what a given world/feed page needs.
▲ segment gap add perf-hardening ph-003 implementation 1 Fix CLS: gnosis 0.511 worst, hex 0.252, lumen 0.171. Reserve space for late-loading images/fonts; investigate the layout shift culprits insight from PageSpeed.
▲ segment gap add perf-hardening ph-004 specification 1 PageSpeed-as-ritual: pull PageSpeed Insights API data into Portal as Things on a recurring cadence, replacing manual PDF export for perf tracking.
▲ segment gap add perf-hardening ph-005 implementation 1 Chip JS/CSS responses sent no-cache/no-store on every request (chips.rs). Changed to public max-age=60 must-revalidate across all 5 cache-header sites. Built clean, pending deploy.
▲ segment gap add perf-hardening ph-006 implementation 1 Minify JS/CSS chips at serve time on cache miss, keyed by content_cid (already stamped on chip output). First request after a chip forge pays the minify cost once and caches result; subsequent requests serve cached minified bytes until CID changes. No schema change, no forge-pipeline edit.
```
