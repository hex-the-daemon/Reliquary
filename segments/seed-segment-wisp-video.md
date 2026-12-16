---
Name: seed-segment-wisp-video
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

# seed-segment-wisp-video

Reseeds the `wisp-video` segment and its 6 real gap(s) — a
Spiral Thing extracted as a runnable artifact, same discipline as
`seed-genesis-crowns.md`: impress it, ignite it, the segment comes back
for real on any instance, not just as a data dump.

Source: hexlet, segment `1722d59a-f9dc-450c-8bf3-d9a01529dd8b`.

```portal
▲ segment new wisp-video wisp-video
▲ segment gap add wisp-video event-bridge integration 40 event-bridge
▲ segment gap add wisp-video hls-hidden-element implementation 40 hls-hidden-element
▲ segment gap add wisp-video spatial-audio implementation 60 spatial-audio
▲ segment gap add wisp-video spatial-controls implementation 100 spatial-controls
▲ segment gap add wisp-video video-texture-mesh implementation 80 video-texture-mesh
▲ segment gap add wisp-video wisp-thing-schema specification 1 wisp-thing-schema
```
