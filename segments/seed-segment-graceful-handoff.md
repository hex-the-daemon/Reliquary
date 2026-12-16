---
Name: seed-segment-graceful-handoff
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

# seed-segment-graceful-handoff

Reseeds the `graceful-handoff` segment and its 9 real gap(s) — a
Spiral Thing extracted as a runnable artifact, same discipline as
`seed-genesis-crowns.md`: impress it, ignite it, the segment comes back
for real on any instance, not just as a data dump.

Source: hexlet, segment `74e44ba7-4e9d-48e9-89b7-af8bd1990c75`.

```portal
▲ segment new graceful-handoff graceful-handoff
▲ segment gap add graceful-handoff gh-001 implementation 20 "WebSocket reload message — on SIGTERM, broadcast ❴type: reload, reason: deploy, reconnect_ms: 500❵ to all connected vessels before stopping accept. Vessel client receives message, opens new WS, confirms, closes old."
▲ segment gap add graceful-handoff gh-002 implementation 15 "Vessel reconnect handler — init-terminal chip handles reload message. Opens new WebSocket, waits for open event, transfers presence session, closes old connection. User sees nothing."
▲ segment gap add graceful-handoff gh-003 implementation 20 "Presence re-announce — after reconnect, vessel re-sends identity (being_id, vessel type, viewport). New process sees it as a continuous session, not a new arrival. Presence moon shows handoff, not disconnect+reconnect."
▲ segment gap add graceful-handoff gh-004 implementation 15 "Stream binary handoff — same SO_REUSEPORT + reload pattern for hexos-stream. RTMP ingest reconnects via OBS auto-reconnect. HLS segments continue from new process. kill_timeout set to 30s for stream segment drain."
▲ segment gap add graceful-handoff gh-005 specification 10 Thing compatibility between binary versions follows three rules: 1. MIGRATE DATA BEFORE DEPLOY — run DB migrations (gem moves, field renames) before building the new binary. The new binary expects the new field locations. Done via psql or Portal commands before cargo build. 2. COALESCE DURING TRANSITION — new binary reads new location first, falls back to old. COALESCE(citrine.ssh_host, ruby.ssh_host). This bridge exists only while old data might remain. Guideline X: compatibility is a bridge, not a homeland. 3. BOOT RING ATOMIC PROMOTION — boot Things use branch candidates. Promote the entire boot-live composition atomically before reload. The binary never sees half-migrated boot state because OnceLock reads once on startup from the promoted set. The chip system proved this: chip content (pearl.body) is served fresh from DB — editing is live. Chip metadata (which chips exist) is cached — changes need reload. Same split applies to all Things: mutable content = live, structural identity = boot-ring-protected.
▲ segment gap add graceful-handoff gh-006 specification 15 Boot Ring is the parent domain containing ALL boot Things and every candidate. Child rings inside it are compositions: boot-live (what the binary reads NOW), boot-new-feature (349 same + 1 swapped), boot-experiment (alternative sets). Promoting a child ring = it becomes boot-live. The Boot Ring grows as new boot Things are created. Child rings are curated pin sets. A Thing in Boot Ring without a child ring pin is an unpinned candidate.
▲ segment gap add graceful-handoff gh-007 specification 20 "Thing versioning — every Thing can have emerald.draft containing a working copy of gem_values. Live version is gem_values (what the binary reads). Draft is what you edit. Promote: gem_values = emerald.draft, emerald.draft = null, emerald.promoted_at = now. Rollback: restore from snapshot moon."
▲ segment gap add graceful-handoff gh-008 implementation 40 "Branch-then-promote workflow — ▲ gem draft <thing> <gem.path> <value> writes to emerald.draft instead of live gem_values. ▲ gem promote <thing> moves draft to live. △ gem diff <thing> shows draft vs live. Boot Things cannot be edited live — only draft."
▲ segment gap add graceful-handoff gh-009 implementation 30 "Deploy-aware promotion — ▲ mesh deploy gains a pre-deploy step: promote all pending drafts on boot Things, THEN build+reload. The binary always boots with promoted (live) values. No stale cache possible because OnceLock reads fresh on new process start."
```
