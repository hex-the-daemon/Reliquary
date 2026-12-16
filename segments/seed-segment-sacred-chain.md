---
Name: seed-segment-sacred-chain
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

# seed-segment-sacred-chain

Reseeds the `sacred-chain` segment and its 12 real gap(s) — a
Spiral Thing extracted as a runnable artifact, same discipline as
`seed-genesis-crowns.md`: impress it, ignite it, the segment comes back
for real on any instance, not just as a data dump.

Source: hexlet, segment `c07b876e-d299-45b9-b8ad-0919904353c5`.

```portal
▲ segment new sacred-chain sacred-chain
▲ segment gap add sacred-chain sc-001 implementation 20 Fix gem definition loading — load_gem_definitions() returns 0 rows. Gem Things exist in ring 2adeabc2 but the join query path is broken. Boot should load all 9 active gem constraints.
▲ segment gap add sacred-chain sc-002 implementation 20 Wire command Things to router — 93 command Things are inert documentation. Implement dynamic command registration so adding a command Thing auto-registers it in the glyph dispatch without a Rust match arm.
▲ segment gap add sacred-chain sc-003 implementation 20 Couple HEXPANSE sync with AT Protocol firehose — manual push/pull and local firehose are parallel systems. On firehose emit, trigger HEXPANSE push. On HEXPANSE pull, consume remote firehose.
▲ segment gap add sacred-chain sc-004 implementation 20 World state snapshot over SSE — /api/worlds/events exists but only pings. Emit dice_rolled, face_selected, piece_moved events. New viewers get catch-up snapshot on connect.
▲ segment gap add sacred-chain sc-005 implementation 20 Canvas-to-stream bridge — Three.js WebGL canvas to RTMP push (MediaRecorder + WebSocket relay) or WebRTC signaling. The RTMP ingest and HLS pipeline are ready server-side.
▲ segment gap add sacred-chain sc-006 implementation 20 MCP coin gate — tool calls that invoke Muse/Lumen should debit coins via spend_coins_with_economics. Add spend hook in mcp/mod.rs after parse_and_execute.
▲ segment gap add sacred-chain sc-007 implementation 20 Communal dice roll — add dice_event inbound message type to /ws/presence. Validate, create dice-roll Thing (sapphire=dice-roll, ruby.face_up, obsidian.die), broadcast to all vessels. Gate with coin spend.
▲ segment gap add sacred-chain sc-bsky-lexicons implementation 50 Support app.bsky.feed.post and app.bsky.actor.profile lexicons. Map Portal Things to Bluesky record format — text, facets (mentions, links, hashtags), embed, reply, createdAt. Collection mapping: bsky post records alongside dev.hexcraft records.
▲ segment gap add sacred-chain sc-bsky-profile integration 20 Create app.bsky.actor.profile record for Hex. Display name, bio, avatar blob. This is what shows up on Bluesky when someone views the account. First visible proof of federation.
▲ segment gap add sacred-chain sc-car-export implementation 60 Complete CAR export. get_repo_car() is stubbed — wire it to actually build the CAR file from Things via encode_car(). Relay sync depends on this. Already have MST, DAG-CBOR, CID, and encode_car() — just need to connect the data path.
▲ segment gap add sacred-chain sc-commit-sign implementation 40 Sign repo commits. Signing key infrastructure exists (ed25519, per-being keys). Wire signing into putRecord/applyWrites so every commit has a valid signature. Relays verify these.
▲ segment gap add sacred-chain sc-relay-connect integration 30 Connect to Bluesky relay (bsky.network BGS). Register Portal PDS so relay crawls the firehose. Verify DID resolution works end-to-end — did:web:hexcraft.dev must resolve to Portal PDS endpoint from the relay's perspective.
```
