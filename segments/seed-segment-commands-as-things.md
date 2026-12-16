---
Name: seed-segment-commands-as-things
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

# seed-segment-commands-as-things

Reseeds the `commands-as-things` segment and its 7 real gap(s) — a
Spiral Thing extracted as a runnable artifact, same discipline as
`seed-genesis-crowns.md`: impress it, ignite it, the segment comes back
for real on any instance, not just as a data dump.

Source: hexlet, segment `f5a75f6a-cf42-4ab9-ad1f-cfdf4e0e0015`.

```portal
▲ segment new commands-as-things commands-as-things
▲ segment gap add commands-as-things daemon-inline-set implementation 30 daemon-inline-set
▲ segment gap add commands-as-things dot-path-nested implementation 25 dot-path-nested
▲ segment gap add commands-as-things help-as-thing integration 10 help-as-thing
▲ segment gap add commands-as-things mutability-check implementation 20 mutability-check
▲ segment gap add commands-as-things syntax-from-gem specification 2 syntax-from-gem
▲ segment gap add commands-as-things unified-dispatch specification 1 unified-dispatch
▲ segment gap add commands-as-things vim-editor-integration implementation 50 vim-editor-integration
```
