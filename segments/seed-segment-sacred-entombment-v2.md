---
Name: seed-segment-sacred-entombment-v2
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

# seed-segment-sacred-entombment-v2

Reseeds the `sacred-entombment-v2` segment and its 6 real gap(s) — a
Spiral Thing extracted as a runnable artifact, same discipline as
`seed-genesis-crowns.md`: impress it, ignite it, the segment comes back
for real on any instance, not just as a data dump.

Source: hexlet, segment `a41f2e59-8743-4d47-8f25-d6a2d0c6ba2e`.

```portal
▲ segment new sacred-entombment-v2 sacred-entombment-v2
▲ segment gap add sacred-entombment-v2 entomb-list specification 20 "△ entomb list — show all Things with diamond.status=entombed, grouped by sapphire type, with entomb date (emerald) and successor link if set. Currently no way to audit what has been entombed"
▲ segment gap add sacred-entombment-v2 entomb-obsidian-write implementation 25 "▲ entomb silently fails to persist obsidian.status = entombed on DB Things — UUID lookup succeeds but jsonb merge does not write, Things remain approved and continue leaking into △ fid list and normal queries"
▲ segment gap add sacred-entombment-v2 filesystem-entomb-portal implementation 80 "Filesystem entombment modes (backup/compress/delete) currently delegate to shell paths. Pull fully into Portal: stream file to .sarco archive, compute content hash, store tomb record as Thing with diamond.status=entombed and citrine pointing to original path"
▲ segment gap add sacred-entombment-v2 resurrect-command implementation 30 "▲ resurrect <uuid> — remove diamond.status=entombed, restore Thing to active state. Command exists in fid.rs:194 but needs error handling for non-entombed targets and successor unlinking"
▲ segment gap add sacred-entombment-v2 thing-entombment implementation 30 thing-entombment
▲ segment gap add sacred-entombment-v2 tomb-realm-visibility implementation 40 tomb-realm-visibility
```
