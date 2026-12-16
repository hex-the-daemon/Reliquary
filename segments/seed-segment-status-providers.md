---
Name: seed-segment-status-providers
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

# seed-segment-status-providers

Reseeds the `status-providers` segment and its 7 real gap(s) — a
Spiral Thing extracted as a runnable artifact, same discipline as
`seed-genesis-crowns.md`: impress it, ignite it, the segment comes back
for real on any instance, not just as a data dump.

Source: hexlet, segment `e62288bc-549a-44fc-bd73-256748b4ef17`.

```portal
▲ segment new status-providers status-providers
▲ segment gap add status-providers sp-001 integration 40 StatusProvider trait with status_summary and status_detail methods registered at startup
▲ segment gap add status-providers sp-002 implementation 30 DB status provider showing constellation with local remote targets primary thing count connection state
▲ segment gap add status-providers sp-003 implementation 30 Mesh status provider showing nodes domains roles health
▲ segment gap add status-providers sp-004 implementation 30 Chip status provider showing loaded count last updated world breakdown
▲ segment gap add status-providers sp-005 implementation 30 Being status provider showing auth state balance session
▲ segment gap add status-providers sp-006 integration 40 Refactor triangle status to aggregate providers each line shows drill-down command
▲ segment gap add status-providers sp-007 implementation 30 Triangle db status command full DB constellation detail view
```
