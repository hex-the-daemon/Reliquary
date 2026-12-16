---
Name: seed-segment-mesh-federation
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

# seed-segment-mesh-federation

Reseeds the `mesh-federation` segment and its 4 real gap(s) — a
Spiral Thing extracted as a runnable artifact, same discipline as
`seed-genesis-crowns.md`: impress it, ignite it, the segment comes back
for real on any instance, not just as a data dump.

Source: hexlet, segment `99f40b10-41a8-4bf1-93f7-599110850a90`.

```portal
▲ segment new mesh-federation mesh-federation
▲ segment gap add mesh-federation mf-001 specification 80 Per-DID-per-Being federation routing: each apex domain owned by a Being gets its own did:web DID document and firehose. Being can selectively push Things to one or more of her DIDs. Same Thing public locally (amethyst.visibility=public) can federate to did:web:cocotrix.stream only, never to hexcraft DID. Realizes the Profane-here-Ritual-there siphoning at the AT wire level.
▲ segment gap add mesh-federation mf-002 implementation 1 amethyst.visibility=public is local intent. Build the gate that filters Things for AT sync. △ mesh federation shows what is actually federated vs what is marked public locally.
▲ segment gap add mesh-federation mf-003 implementation 1 ▲ mesh federation push — public Things projected via at_protocol.rs synced to PDS. Projection layer exists, need the transport. ▲ mesh federation retract — confirm removal from AT wire when visibility changes.
▲ segment gap add mesh-federation mf-004 specification 1 △ mesh federation verify — round-trip confirmation that AT wire matches local state. Audit gem encryption: private gems on AT wire must be encrypted (Cryptex/Chamber pattern). Verify retracted Things are actually gone.
```
