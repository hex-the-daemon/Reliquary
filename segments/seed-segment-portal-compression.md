---
Name: seed-segment-portal-compression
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

# seed-segment-portal-compression

Reseeds the `portal-compression` segment and its 6 real gap(s) — a
Spiral Thing extracted as a runnable artifact, same discipline as
`seed-genesis-crowns.md`: impress it, ignite it, the segment comes back
for real on any instance, not just as a data dump.

Source: hexlet, segment `5bb40840-6d27-42bf-bada-2b41b817c3fc`.

```portal
▲ segment new portal-compression portal-compression
▲ segment gap add portal-compression pc-001 implementation 150 △ compress pulse — wraps the existing compress_pulses() SQL function in a CLI command with dry-run preview, reclaim estimate, and --apply flag with confirmation prompt above threshold
▲ segment gap add portal-compression pc-002 implementation 250 △ compress moons — identifies redundant moon events (the heartbeat/updated flood) and folds them by source+day, keeping the first event, last event, and a count; same dry-run/--apply flow as pulse
▲ segment gap add portal-compression pc-003 implementation 150 △ compress snapshots — dedupes chip snapshots on pearl.cid match, fixing the known bug where every chip has 2 identical rows; safe to run unconditionally since CID equality means content equality
▲ segment gap add portal-compression pc-004 implementation 200 Compression report — △ compress status shows DB size grouped by sapphire kind, moon count, snapshot dupes, pulse count, and estimated reclaimable space per mode; the diagnostic entry point operators read first
▲ segment gap add portal-compression pc-005 implementation 100 Scheduled compression — option to run compression on a daily/weekly schedule; thin shim over the scheduled-tasks Thing surface, fires the compression rune in --apply mode with a hard upper bound on reclaim per run
▲ segment gap add portal-compression pc-tween specification 80 "Reimplement compress as DATA-TWEENING (keyframe reduction), a general intake primitive — sensors, heartbeats, any time-series, NOT moon-specific and NOT time-windowed. Rule: drop a point only if identical to the prior beat (it's recreatable by holding the last keyframe, like tween interpolation); keep every change-point (keyframe). Noise is reconstructible on demand or siphon-restorable, so deletion is lossless-in-principle. Current impl is a crude placeholder: blanket age-delete (sapphire IN updated/created/deleted/snapshot AND created_at < NOW()-7d) which ALSO deletes keyframes = real loss; runs in the Circle-of-Salt torch every deploy. Keep meaningful data, access noise only if purpose requires."
```
