---
Name: seed-segment-thing-analytics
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

# seed-segment-thing-analytics

Reseeds the `thing-analytics` segment and its 6 real gap(s) — a
Spiral Thing extracted as a runnable artifact, same discipline as
`seed-genesis-crowns.md`: impress it, ignite it, the segment comes back
for real on any instance, not just as a data dump.

Source: hexlet, segment `516d080e-b58a-47b6-a817-24e104573809`.

```portal
▲ segment new thing-analytics thing-analytics
▲ segment gap add thing-analytics client-event-pipe implementation 120 client-event-pipe
▲ segment gap add thing-analytics event-thing-shape specification 1 event-thing-shape
▲ segment gap add thing-analytics segment-tracking implementation 60 segment-tracking
▲ segment gap add thing-analytics server-event-ingest implementation 80 server-event-ingest
▲ segment gap add thing-analytics temporal-query implementation 150 temporal-query
▲ segment gap add thing-analytics volume-strategy specification 1 volume-strategy
```
