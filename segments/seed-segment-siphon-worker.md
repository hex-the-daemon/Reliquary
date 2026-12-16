---
Name: seed-segment-siphon-worker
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

# seed-segment-siphon-worker

Reseeds the `siphon-worker` segment and its 4 real gap(s) — a
Spiral Thing extracted as a runnable artifact, same discipline as
`seed-genesis-crowns.md`: impress it, ignite it, the segment comes back
for real on any instance, not just as a data dump.

Source: hexlet, segment `8195f9ca-3917-41bd-9a4a-79f5e319f57b`.

```portal
▲ segment new siphon-worker siphon-worker
▲ segment gap add siphon-worker rule-reload impl 20 Decide reload strategy for siphon rules — static at startup vs periodic refresh vs re-init signal — so new rules take effect without restart
▲ segment gap add siphon-worker skip-already-boxed impl 10 Implemented in siphon::handle_created at server/siphon.rs. Before running any rule, checks gv.diamond.box is_some() — if a Thing already has a box assignment, the worker returns Ok(()) without consulting rules. This means: (1) re-emitting created events is safe, (2) the worker never overwrites operator-assigned boxes, (3) idempotent on duplicate broadcast deliveries. Bootstrap retro pass mirrors this in SQL: WHERE (gem_values->'diamond'->>'box') IS NULL.
▲ segment gap add siphon-worker spawn-in-server integ 5 Wired in server/mod.rs after the existing background-task block (before Bluesky Jetstream subscriber). Gated on PORTAL_SIPHON_WORKER env var so the worker is opt-in. tokio::spawn(siphon::run()) follows the same pattern as embedding_worker, node_heartbeat_task, daily_tick_task, bsky_inbound, bsky_notifications. Module declared as pub mod siphon; at top of server/mod.rs alongside extractors.
▲ segment gap add siphon-worker subscriber-loop impl 60 Implemented in src/server/siphon.rs run(). Subscribes to world_event_sender().subscribe(), loops on recv(), dispatches ThingMutated❴mutation:"created"❵ events to handle_created(). Logs lagged-channel warnings, exits on channel close. handle_created queries the Thing back, runs siphon_rules::match_rule(gv), applies diamond.box via jsonb_set if matched.
```
