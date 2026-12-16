---
Name: seed-segment-ios-widgets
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

# seed-segment-ios-widgets

Reseeds the `ios-widgets` segment and its 10 real gap(s) — a
Spiral Thing extracted as a runnable artifact, same discipline as
`seed-genesis-crowns.md`: impress it, ignite it, the segment comes back
for real on any instance, not just as a data dump.

Source: hexlet, segment `bae1f22b-c316-4ec6-802e-5d2fbb3625b7`.

```portal
▲ segment new ios-widgets ios-widgets
▲ segment gap add ios-widgets iw-001 specification 40 Define widget data model: what each widget type surfaces, update frequencies, and Portal API response schema
▲ segment gap add ios-widgets iw-002 specification 20 Design Portal widget API endpoints for day-counter, coin-balance, FID-progress, dice-roll, and pulse status
▲ segment gap add ios-widgets iw-003 implementation 80 Xcode WidgetKit extension target setup: add widget extension to project at ~/HEXCRAFT/Xcode, configure entitlements and bundle
▲ segment gap add ios-widgets iw-004 implementation 120 Sacred Day counter widget: lock screen and home screen variants displaying current sacred day number with genesis date
▲ segment gap add ios-widgets iw-005 implementation 100 Coin balance widget: display current .coin balance with provider badge and last-fetched timestamp on home screen
▲ segment gap add ios-widgets iw-006 implementation 150 FID progress widget: active FID count, composite SARS average, next priority gap label from Portal API
▲ segment gap add ios-widgets iw-007 implementation 100 Pulse and dice widget: show today die face result or pulse cosmic timepiece status on home or lock screen
▲ segment gap add ios-widgets iw-008 implementation 80 Portal Rust handler: lightweight JSON endpoints for each widget type, unauthenticated public access with safe defaults
▲ segment gap add ios-widgets iw-009 implementation 60 Shellfish integration: widget data refresh triggered via Shellfish SSH shortcut or portal daemon polling on device
▲ segment gap add ios-widgets iw-010 integration 20 End-to-end widget refresh test: background fetch timeline, stale data handling, display accuracy across widget sizes
```
