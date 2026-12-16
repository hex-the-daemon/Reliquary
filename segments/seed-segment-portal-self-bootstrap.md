---
Name: seed-segment-portal-self-bootstrap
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

# seed-segment-portal-self-bootstrap

Reseeds the `portal-self-bootstrap` segment and its 14 real gap(s) — a
Spiral Thing extracted as a runnable artifact, same discipline as
`seed-genesis-crowns.md`: impress it, ignite it, the segment comes back
for real on any instance, not just as a data dump.

Source: hexlet, segment `031eab69-931a-4a32-9177-7f8f80a65b76`.

```portal
▲ segment new portal-self-bootstrap portal-self-bootstrap
▲ segment gap add portal-self-bootstrap build-time-things implementation 500 build-time-things
▲ segment gap add portal-self-bootstrap db-target-thing-forge implementation 80 db-target-thing-forge
▲ segment gap add portal-self-bootstrap forest-startup implementation 80 forest-startup
▲ segment gap add portal-self-bootstrap nginx-generator implementation 1 nginx-generator
▲ segment gap add portal-self-bootstrap postgres-wizard implementation 1 postgres-wizard
▲ segment gap add portal-self-bootstrap pulse-db-ground implementation 1 pulse-db-ground
▲ segment gap add portal-self-bootstrap pulse-db-observe implementation 1 pulse-db-observe
▲ segment gap add portal-self-bootstrap pulse-db-transform implementation 1 pulse-db-transform
▲ segment gap add portal-self-bootstrap pulse-unification specification 1 pulse-unification
▲ segment gap add portal-self-bootstrap self-daemon implementation 300 self-daemon
▲ segment gap add portal-self-bootstrap self-rebuild implementation 1 self-rebuild
▲ segment gap add portal-self-bootstrap self-restart implementation 1 self-restart
▲ segment gap add portal-self-bootstrap setup-command specification 1 setup-command
▲ segment gap add portal-self-bootstrap tui-migrations implementation 1 tui-migrations
```
