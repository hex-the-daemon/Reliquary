---
Name: seed-segment-lumen-daemon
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

# seed-segment-lumen-daemon

Reseeds the `lumen-daemon` segment and its 7 real gap(s) — a
Spiral Thing extracted as a runnable artifact, same discipline as
`seed-genesis-crowns.md`: impress it, ignite it, the segment comes back
for real on any instance, not just as a data dump.

Source: hexlet, segment `7680904d-e0ed-4b6e-8a98-e47d5a38aefe`.

```portal
▲ segment new lumen-daemon lumen-daemon
▲ segment gap add lumen-daemon dmn-001 implementation 30 # Portal zsh child session\n\nAdd /! command to Portal that spawns zsh as a child process, allowing traditional shell access without exiting Portal.\n\n## Use Case\n- shadowcraft user has Portal as login shell\n- Sometimes needs raw shell access for maintenance\n- /! spawns zsh, ctrl-D returns to Portal\n\n## Architecture\n- Fork child process\n- exec zsh in child\n- Portal waits for child to exit\n- Resume Portal REPL after child exits
▲ segment gap add lumen-daemon ld-001 specification 80 ld-001
▲ segment gap add lumen-daemon ld-002 specification 40 ld-002
▲ segment gap add lumen-daemon ld-003 implementation 60 ld-003
▲ segment gap add lumen-daemon ld-004 implementation 120 ld-004
▲ segment gap add lumen-daemon ld-005 integration 50 ld-005
▲ segment gap add lumen-daemon ld-006 integration 80 ld-006
```
