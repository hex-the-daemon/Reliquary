---
Name: seed-segment-tunnel-edge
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

# seed-segment-tunnel-edge

Reseeds the `tunnel-edge` segment and its 24 real gap(s) — a
Spiral Thing extracted as a runnable artifact, same discipline as
`seed-genesis-crowns.md`: impress it, ignite it, the segment comes back
for real on any instance, not just as a data dump.

Source: hexlet, segment `c188d08c-cd17-4c83-bfe1-596422494161`.

```portal
▲ segment new tunnel-edge tunnel-edge
▲ segment gap add tunnel-edge amethyst-is-state specification 1 Broaden amethyst from access-control to full state gem — visibility, status, float/sink, relevance, tags. Already mutable, already excluded from CID. The living breath of the Thing.
▲ segment gap add tunnel-edge announce-on-boot implementation 1 Portal startup opens reverse tunnels to known peers — I exist here are my services — non-blocking with backoff on failure
▲ segment gap add tunnel-edge box-scoped-sync implementation 1 Boxes define sync scope — this box syncs to hexlet, that box stays local. Box ruby gets sync_targets array.
▲ segment gap add tunnel-edge cid-diff-sync implementation 1 Replace synced_to bookkeeping with CID list comparison — same CID skip, different CID resolve, missing CID send
▲ segment gap add tunnel-edge citrine-locality specification 1 Move sync metadata from obsidian to citrine — origin_node, synced_nodes, federation_node are locality not structural links
▲ segment gap add tunnel-edge conflict-resolution specification 1 Two nodes modify same Thing offline — CID diverges. Resolution: newer emerald wins, or fork into branches. Chip snapshots become CID checkpoints.
▲ segment gap add tunnel-edge constellation-view implementation 1 Wire edge state into mesh command — show node to node, service, direction, state, uptime — distinguish announced vs connected vs degraded
▲ segment gap add tunnel-edge diamond-float-sink specification 1 Diamond gem already defines surface plus float plus sink format. Manifestation ring uses diamond — float elevates to canon, sink backgrounds. Not new architecture — diamond doing its job.
▲ segment gap add tunnel-edge edge-state-model specification 1 Define EdgeState enum: announced detected testing connected degraded dead — derived from tunnel liveness plus health checks
▲ segment gap add tunnel-edge filesystem-purge specification 1 62 orphan .md files across Sacred-Lab need to be impressed or entombed or deleted — tracked as scroll filesystem-purge
▲ segment gap add tunnel-edge float-sink-drift specification 1 Canon selection via float (active choice), sink (eliminate bad), drift (newest unsunken wins implicitly). Never delete — just background what you know is wrong.
▲ segment gap add tunnel-edge heartbeat-prober implementation 1 Periodic probe loop — iterate known peers, open tunnel, verify, close. Interval from mesh-heartbeat config Thing. Track last_verified timestamp per edge.
▲ segment gap add tunnel-edge hx-exit-code implementation 1 Fixed hx CLI returning exit code 1 on success — parse_response in pipe subshell was falling through to EOF exit code instead of explicit exit 0
▲ segment gap add tunnel-edge kill-hardcoded implementation 1 Delete TUNNEL_TARGETS and TUNNEL_SERVICES const arrays — Things is sole source of truth, completes hardcoded-to-things Phase 4
▲ segment gap add tunnel-edge manifestation-ring specification 1 CID is a manifestation. Ring is lineage — multiple CIDs descend from shared ancestor. Canon is the chosen walking path through the ring. Sync adds manifestations, never overwrites. The Well holds the ring.
▲ segment gap add tunnel-edge mesh-catalog implementation 1 Lightweight index synced between nodes — citrine plus onyx plus sapphire plus content_cid per Thing. 5MB for 55K Things. Search the whole mesh locally.
▲ segment gap add tunnel-edge multi-tunnel-state implementation 1 Replace Option TunnelState with HashMap String TunnelState — one tunnel per peer, multi-tunnel unblocks everything else
▲ segment gap add tunnel-edge on-demand-tunnel implementation 1 Open tunnel only when data transfer needed — sync, DB query, service access. Caller gets TunnelHandle that closes on drop. No persistent SSH processes.
▲ segment gap add tunnel-edge peer-handshake implementation 1 Peer detects inbound tunnel, health-checks through it, marks edge connected, opens reciprocal reverse tunnel back — both sides verify before edge is live
▲ segment gap add tunnel-edge ruby-status-to-amethyst implementation 1 Migrate ruby.status to amethyst.status across all Things. Ruby is classification and config. Status is state — belongs in amethyst.
▲ segment gap add tunnel-edge similarity-spectrum specification 1 Sync change detection via percent diff plus content length ratio plus embedding cosine. Not binary same-or-different but a confidence spectrum for auto-merge vs human review.
▲ segment gap add tunnel-edge status-rs-fix implementation 1 Fixed 4 compile errors in status.rs — run_async returns T directly not Result, removed spurious unwrap_or calls that blocked cargo build
▲ segment gap add tunnel-edge sync-queue specification 1 Per-node sync queue — tracks what needs pushing/pulling per peer. Heartbeat triggers CID exchange on fresh edges. Queue respects box sync scope. Persistent across restarts.
▲ segment gap add tunnel-edge the-well-box specification 1 Hexlet is The Well — the canonical source box. Things flow TO it. Pull FROM it gets latest. The Well does not resolve conflicts — it IS the resolution.
```
