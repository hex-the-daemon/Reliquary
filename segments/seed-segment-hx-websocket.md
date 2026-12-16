---
Name: seed-segment-hx-websocket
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

# seed-segment-hx-websocket

Reseeds the `hx-websocket` segment and its 6 real gap(s) — a
Spiral Thing extracted as a runnable artifact, same discipline as
`seed-genesis-crowns.md`: impress it, ignite it, the segment comes back
for real on any instance, not just as a data dump.

Source: hexlet, segment `a3cf9def-c3b1-40fa-ab74-40ea39ae1ecb`.

```portal
▲ segment new hx-websocket hx-websocket
▲ segment gap add hx-websocket browser-hx-client implementation 80 browser-hx-client
▲ segment gap add hx-websocket fix-socket-serialization implementation 30 fix-socket-serialization
▲ segment gap add hx-websocket hxw-session-persist implementation 15 Session auth drops on Portal restart — each hx call is a separate process so being aware does not survive restarts. HX_TOKEN must be passed inline per call. CLAUDE.md awakening ritual assumes session persists but it does not during active development.
▲ segment gap add hx-websocket sacred-output-rendering implementation 60 sacred-output-rendering
▲ segment gap add hx-websocket unify-bang-commands implementation 40 unify-bang-commands
▲ segment gap add hx-websocket ws-hx-endpoint implementation 50 ws-hx-endpoint
```
