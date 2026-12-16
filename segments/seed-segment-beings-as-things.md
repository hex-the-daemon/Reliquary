---
Name: seed-segment-beings-as-things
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

# seed-segment-beings-as-things

Reseeds the `beings-as-things` segment and its 28 real gap(s) — a
Spiral Thing extracted as a runnable artifact, same discipline as
`seed-genesis-crowns.md`: impress it, ignite it, the segment comes back
for real on any instance, not just as a data dump.

Source: hexlet, segment `a52b65da-e251-4792-abc2-316c5e9f191b`.

```portal
▲ segment new beings-as-things beings-as-things
▲ segment gap add beings-as-things auth-from-things implementation 150 auth-from-things
▲ segment gap add beings-as-things auth-functions-reroute implementation 100 auth-functions-reroute
▲ segment gap add beings-as-things being-ring-schema specification 50 being-ring-schema
▲ segment gap add beings-as-things being-thing-schema specification 30 being-thing-schema
▲ segment gap add beings-as-things beings-db-deprecate implementation 30 beings-db-deprecate
▲ segment gap add beings-as-things bp-at-identity implementation 40 AT Protocol identity on Being registration. When a Being is created, populate obsidian.atproto_did and citrine.atproto_pds. Generate per-being ed25519 signing key (obsidian.signing_key → key Thing). Handle derived from onyx: ❴onyx.lower()❵.❴citrine.atproto_pds❵. Support both Portal-born DIDs and imported external DIDs (did:plc from other PDSes).
▲ segment gap add beings-as-things bp-daemon-oauth integration 30 Daemon OAuth hookup. Existing daemons authenticate via OAuth — daemon fingerprint IS the client credential. No separate client registration needed for known daemons. OAuth token endpoint can re-issue or rotate existing daemon tokens instead of always spawning new ones.
▲ segment gap add beings-as-things bp-device-flow specification 80 OAuth Device Authorization Grant (RFC 8628). Portal issues device code + verification URL. User enters code in browser, client polls until approved. No localhost redirect needed. For Portal CLI, daemons, and any client without a colocated browser. Separate from MCP OAuth which is locked to Authorization Code + PKCE by spec.
▲ segment gap add beings-as-things bp-grant-lineage implementation 25 Grant-as-Thing. Authorization creates sapphire=oauth-grant with obsidian chain: client daemon → authorizing Being → issued daemon token. Records scope, timestamp, approval. The grant is the provenance record — why this daemon exists.
▲ segment gap add beings-as-things bp-grant-moons integration 15 Grant moons. OAuth authorization events emit moons for audit trail. Moon records: who authorized, which client, what scope, when. Revocation also emits a moon. The Being's moon trail shows its full authorization history.
▲ segment gap add beings-as-things bp-host-resolve implementation 25 Host-aware handle resolution. atproto-did endpoint and resolveHandle read Host header, extract subdomain, look up Being by onyx, return that Being's DID. hexcraft.dev returns node DID. hex.hexcraft.dev returns Hex's DID. Wildcard DNS and tunnel already wired — just needs Portal to route per-subdomain.
▲ segment gap add beings-as-things bp-oauth-client implementation 35 OAuth client-as-Being. Client registration creates a daemon identity under a parent Being, not a standalone oauth-client Thing. The client_id IS the fingerprint. obsidian.staff links client to its owner Being. Existing daemons can present as OAuth clients via their fingerprint.
▲ segment gap add beings-as-things bp-pulse-torches specification 40 Personal torches on pulse. Torches with ruby.trigger=pulse auto-execute when a Being runs △ pulse. Each Being has their own awakening ritual. Torch results append to pulse output. Example: a torch that summarizes your gaps, checks your coin balance, or greets you by name.
▲ segment gap add beings-as-things daemon-as-thing implementation 60 daemon-as-thing
▲ segment gap add beings-as-things fingerprint-as-thing implementation 40 fingerprint-as-thing
▲ segment gap add beings-as-things forest-being-auth integration 80 forest-being-auth
▲ segment gap add beings-as-things fst-001 implementation 30 Portal startup: detect network connectivity via hexlet API health check
▲ segment gap add beings-as-things fst-002 implementation 40 If connected: use hexlet PostgreSQL via API proxy
▲ segment gap add beings-as-things fst-003 implementation 80 If disconnected: use local SQLite database (forest.db)
▲ segment gap add beings-as-things fst-004 implementation 60 Queue offline changes for sync when connection restored
▲ segment gap add beings-as-things fst-005 integration 50 Auto-reconnect and push queued changes on network restore
▲ segment gap add beings-as-things migrate-being-nodes implementation 200 migrate-being-nodes
▲ segment gap add beings-as-things obsidian-summoner implementation 1 "Moons need obsidian.summoner field tracking which being caused the mutation - Lumen daemon vs Hex vs Muse"
▲ segment gap add beings-as-things preferences-as-thing implementation 40 preferences-as-thing
▲ segment gap add beings-as-things session-as-thing implementation 50 session-as-thing
▲ segment gap add beings-as-things session-functions implementation 150 session-functions
▲ segment gap add beings-as-things session-ring implementation 100 session-ring
▲ segment gap add beings-as-things warm-cache-sync implementation 100 warm-cache-sync
```
