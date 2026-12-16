---
Name: seed-segment-thing-created-event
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

# seed-segment-thing-created-event

Reseeds the `thing-created-event` segment and its 3 real gap(s) — a
Spiral Thing extracted as a runnable artifact, same discipline as
`seed-genesis-crowns.md`: impress it, ignite it, the segment comes back
for real on any instance, not just as a data dump.

Source: hexlet, segment `d5e8dd57-4df0-479c-ab13-5c7c7d619d09`.

```portal
▲ segment new thing-created-event thing-created-event
▲ segment gap add thing-created-event channel-init-guard impl 15 Already in place at server/mod.rs:240-248. WORLD_EVENT_TX uses OnceLock<broadcast::Sender<WorldEvent>>; world_event_sender() calls get_or_init() so the channel materializes lazily on first emit OR first subscribe — no initialization-order bugs possible. Capacity 256. No work needed.
▲ segment gap add thing-created-event emit-on-create impl 5 Already in place at db/rings.rs:166 in create_sacred_document. Emits ThingMutated❴mutation:"created", sapphire, onyx❵ after INSERT. Skips moon + command-history (matches our anti-recursion convention). No work needed.
▲ segment gap add thing-created-event emit-on-ingest impl 10 Implemented at db/mod.rs:3143 inside create_thing_minimal — the convergence point for all 7 ingest paths (api_things_ingest, bsky_inbound, bsky_mappers, bsky_notifications, auto_things ×3). Emits ThingMutated❴mutation:"created", sapphire, onyx❵ after INSERT. Skips moon + command-history. Single emit covers every ingest call site, replacing the per-callsite patch in the original gap design.
```
