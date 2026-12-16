---
Name: seed-segment-portal-scan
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

# seed-segment-portal-scan

Reseeds the `portal-scan` segment and its 2 real gap(s) — a
Spiral Thing extracted as a runnable artifact, same discipline as
`seed-genesis-crowns.md`: impress it, ignite it, the segment comes back
for real on any instance, not just as a data dump.

Source: hexlet, segment `aee9d913-be34-4fee-91e5-a903dd43fa39`.

```portal
▲ segment new portal-scan portal-scan
▲ segment gap add portal-scan ps-001 implementation 150 'portal scan <directory> -- walk dir, hash each file (SHA256 partial: filesize+first64KB+last64KB), match content_hash against Things DB, update stale citrine.path in-place, report unimported files. When files move after Portal import citrine.path goes stale; this resolves by content hash not path.'
▲ segment gap add portal-scan ps-002 implementation 80 'video locate <handle> -- look up Thing by handle, get content_hash, walk all mounted volumes (/Volumes/* and home), hash files, find CID match, update citrine.path and citrine.web_path if _web.mp4 sibling exists. Resolves ve4497456 IMG_4485.MOV after Spectraglyph move.'
```
