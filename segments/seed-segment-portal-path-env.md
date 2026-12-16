---
Name: seed-segment-portal-path-env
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

# seed-segment-portal-path-env

Reseeds the `portal-path-env` segment and its 2 real gap(s) — a
Spiral Thing extracted as a runnable artifact, same discipline as
`seed-genesis-crowns.md`: impress it, ignite it, the segment comes back
for real on any instance, not just as a data dump.

Source: hexlet, segment `fc94b8b5-f201-41af-b61a-945258c38148`.

```portal
▲ segment new portal-path-env portal-path-env
▲ segment gap add portal-path-env hexos-path-migration implementation 1 "Replace hardcoded $HOME/.hexos paths (forest.rs:33, forge.rs:787/841, hexocampus.rs:1093, at_routes.rs:8533, stream/hls/mod.rs:49, things/databases.rs:192) with a configurable PORTAL_ARTIFACTS_DIR env var pointing at /path/to/drive/Sacred-Artifacts. Currently bridged by a ~/.hexos symlink to that dir."
▲ segment gap add portal-path-env ppe-001 implementation 15 Add homebrew bin to pm2 ecosystem PATH env so all subprocesses inherit it
```
