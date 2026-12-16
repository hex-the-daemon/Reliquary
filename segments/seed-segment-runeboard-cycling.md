---
Name: seed-segment-runeboard-cycling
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

# seed-segment-runeboard-cycling

Reseeds the `runeboard-cycling` segment and its 6 real gap(s) — a
Spiral Thing extracted as a runnable artifact, same discipline as
`seed-genesis-crowns.md`: impress it, ignite it, the segment comes back
for real on any instance, not just as a data dump.

Source: hexlet, segment `3a231458-6251-467f-aaae-7eb31e821fbb`.

```portal
▲ segment new runeboard-cycling runeboard-cycling
▲ segment gap add runeboard-cycling rc-001 implementation 15 Wire click handler to #runeboard-toggle button — cycles display modes on each press
▲ segment gap add runeboard-cycling rc-002 implementation 25 Title-only mode: collapse runeboard body, show only title bar and toggle button
▲ segment gap add runeboard-cycling rc-003 implementation 40 Title-plus-keys mode: title bar visible with keyboard shortcut hint row rendered below it
▲ segment gap add runeboard-cycling rc-004 implementation 10 Full mode: all runeboard content visible, this is the current default expanded state
▲ segment gap add runeboard-cycling rc-005 implementation 80 Sync mode: runeboard content updates live as active Thing changes via csState or WS event
▲ segment gap add runeboard-cycling rc-006 implementation 20 Persist selected display mode across page loads using localStorage or csState
```
