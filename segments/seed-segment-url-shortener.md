---
Name: seed-segment-url-shortener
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

# seed-segment-url-shortener

Reseeds the `url-shortener` segment and its 6 real gap(s) — a
Spiral Thing extracted as a runnable artifact, same discipline as
`seed-genesis-crowns.md`: impress it, ignite it, the segment comes back
for real on any instance, not just as a data dump.

Source: hexlet, segment `83710204-483b-4866-b2b0-d4982d79ff96`.

```portal
▲ segment new url-shortener url-shortener
▲ segment gap add url-shortener us-001 implementation 20 Path-based resolver: GET /:code on any domain pointed at Portal -> 302 redirect to target
▲ segment gap add url-shortener us-002 implementation 25 Forge shorten command: creates short code Thing with target URL, returns short link
▲ segment gap add url-shortener us-003 implementation 15 Analytics: track click count, referrer, timestamp per short link as Thing events
▲ segment gap add url-shortener us-004 implementation 10 Custom codes: allow user-specified code instead of random
▲ segment gap add url-shortener us-005 implementation 15 QR code generation for each short link
▲ segment gap add url-shortener us-006 specification 5 Domain agnostic: works on ANY domain pointed at Portal, no hardcoded domain
```
