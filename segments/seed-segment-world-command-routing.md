---
Name: seed-segment-world-command-routing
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

# seed-segment-world-command-routing

Reseeds the `world-command-routing` segment and its 5 real gap(s) — a
Spiral Thing extracted as a runnable artifact, same discipline as
`seed-genesis-crowns.md`: impress it, ignite it, the segment comes back
for real on any instance, not just as a data dump.

Source: hexlet, segment `cb73aa9b-e05d-4b66-b8f7-23f046887c58`.

```portal
▲ segment new world-command-routing world-command-routing
▲ segment gap add world-command-routing wcr-001 implementation 30 wcr-001
▲ segment gap add world-command-routing wcr-002 implementation 40 wcr-002
▲ segment gap add world-command-routing wcr-003 implementation 25 wcr-003
▲ segment gap add world-command-routing wcr-004 implementation 5 wcr-004
▲ segment gap add world-command-routing wcr-005 specification 10 wcr-005
```
