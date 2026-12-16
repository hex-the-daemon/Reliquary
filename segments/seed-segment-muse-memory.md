---
Name: seed-segment-muse-memory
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

# seed-segment-muse-memory

Reseeds the `muse-memory` segment and its 7 real gap(s) — a
Spiral Thing extracted as a runnable artifact, same discipline as
`seed-genesis-crowns.md`: impress it, ignite it, the segment comes back
for real on any instance, not just as a data dump.

Source: hexlet, segment `bc442a0a-75ca-4956-ae11-ed7efd050230`.

```portal
▲ segment new muse-memory muse-memory
▲ segment gap add muse-memory mem-001 implementation 1 POST /api/membrane/queue - Web queues command for terminal GET /api/membrane/poll - Terminal polls for queued commands POST /api/membrane/state - Push state (either direction) GET /api/membrane/state - Pull latest state
▲ segment gap add muse-memory mem-002 implementation 1 Web Vessel queues commands in PostgreSQL. Portal polls and executes. Results returned via state sync.
▲ segment gap add muse-memory mem-003 implementation 1 WebSocket for live sync (future). Polling works for MVP.
▲ segment gap add muse-memory mm-001 implementation 50 Save each Muse prompt+response pair as a Thing with sapphire:communion, onyx as truncated query, pearl.body with full exchange
▲ segment gap add muse-memory mm-002 implementation 30 Chain conversation Things into a Ring per session so each session has a linked history of communion Things
▲ segment gap add muse-memory mm-003 implementation 40 Pass conversation history (last 5-10 turns fetched from session Ring) to Ollama chat_with_economics instead of empty slice
▲ segment gap add muse-memory mm-004 implementation 20 Embed communion Things via Hexocampus so Muse can semantically recall past conversations through RAG context
```
