---
Name: seed-segment-ui-gaze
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

# seed-segment-ui-gaze

Reseeds the `ui-gaze` segment and its 3 real gap(s) — a
Spiral Thing extracted as a runnable artifact, same discipline as
`seed-genesis-crowns.md`: impress it, ignite it, the segment comes back
for real on any instance, not just as a data dump.

Source: hexlet, segment `a1a2f724-a72d-435c-9024-41655e492390`.

```portal
▲ segment new ui-gaze ui-gaze
▲ segment gap add ui-gaze uig-001 specification 150 "macOS daemon using NSWorkspace notifications to observe app switches — capture frontmost app, bundle ID, open window list, and timestamp on every activation event"
▲ segment gap add ui-gaze uig-002 specification 80 "Event model — ephemeral schema: frontmost_app, bundle_id, open_apps[], timestamp, dwell_ms (time spent in previous app)"
▲ segment gap add ui-gaze uig-003 specification 60 "Muse feed — pipe live app context into Muse ambient awareness so Lumen knows what Hex is working in without persisting events"
```
