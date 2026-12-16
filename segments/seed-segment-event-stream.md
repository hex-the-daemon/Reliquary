---
Name: seed-segment-event-stream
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

# seed-segment-event-stream

Reseeds the `event-stream` segment and its 4 real gap(s) — a
Spiral Thing extracted as a runnable artifact, same discipline as
`seed-genesis-crowns.md`: impress it, ignite it, the segment comes back
for real on any instance, not just as a data dump.

Source: hexlet, segment `f408a479-6249-4cdb-b9d6-e7f55f5c6861`.

```portal
▲ segment new event-stream event-stream
▲ segment gap add event-stream es-001 specification 10 "Event taxonomy — define event types as Things (sapphire=event-type). Each type has ruby.capture_policy (always, sample, threshold, never). Moon creation checks the policy before persisting."
▲ segment gap add event-stream es-002 implementation 30 "Event stream bus — tokio broadcast channel that all Portal operations emit to. Current create_moon calls become stream.emit(event). Moons are created by a listener on the stream, not inline. Decouples emission from persistence."
▲ segment gap add event-stream es-003 implementation 20 "Thing Box as event sink — a Thing Box can subscribe to event types. Box accumulates moons matching its subscription. △ box events <box> shows the stream for that box. Selective capture: the box decides what it keeps."
▲ segment gap add event-stream es-004 implementation 40 "Live moon tail (the consumer side of es-002 bus). A terminal/CLI follow — portal moon --follow / △ moon -f — that subscribes to the event broadcast (the GET /api/worlds/events SSE already carries dice rolls, face selections, piece moves, Thing mutations off world_event_sender) and prints moons as they happen. Wire moon creation onto that channel so dice rolls, torch steps (te-001), and all witnessing events stream by in real time. Super-useful for watching interactivity (dice) and long rites live."
```
