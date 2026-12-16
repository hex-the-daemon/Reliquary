---
Name: seed-segment-hardcoded-to-things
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

# seed-segment-hardcoded-to-things

Reseeds the `hardcoded-to-things` segment and its 16 real gap(s) — a
Spiral Thing extracted as a runnable artifact, same discipline as
`seed-genesis-crowns.md`: impress it, ignite it, the segment comes back
for real on any instance, not just as a data dump.

Source: hexlet, segment `1ac9a04d-ad2d-4e89-b6d1-b2d0c870095b`.

```portal
▲ segment new hardcoded-to-things hardcoded-to-things
▲ segment gap add hardcoded-to-things h2t-001 specification 40 Role-resolution model: resolve witness/architect/amulet anchors by ruby.role query at startup (cached), instead of hardcoded UUID consts carved into the binary
▲ segment gap add hardcoded-to-things h2t-002 implementation 60 Replace WITNESS_AMULET, WITNESS_CROWN, ARCHITECT_CROWN consts (db/mod.rs, forge/gems.rs) with role-resolved lookups; pin the two true security anchors in config, not source literals
▲ segment gap add hardcoded-to-things h2t-003 implementation 30 Chip forge resolves amulet by role at creation instead of baking the 0b67eea6 literal into every new chip gem_values
▲ segment gap add hardcoded-to-things h2t-004 integration 40 Graceful and loud lookups: empty role/node result warns instead of silently proceeding; add reference-sweep (rebirth-00357) blast-radius check before entombing any old shape
▲ segment gap add hardcoded-to-things ht-001 implementation 1 Secrets ring — sapphire=secret, amethyst.visibility=private. DB password, Cloudflare API token, signing keys. Queried at runtime via things_pool, never in source.
▲ segment gap add hardcoded-to-things ht-002 implementation 1 Remove DB password from source — db/mod.rs:86 has torfyp-jabxu8-sanjyN hardcoded. Read from secret Thing or env var at connect time.
▲ segment gap add hardcoded-to-things ht-003 implementation 1 Port config Things — topaz.port on service config Things. Portal=3333, Ollama=11434, RTMP=1935, WebVessel=8080, PostgreSQL=5432. One query replaces 80+ hardcoded refs.
▲ segment gap add hardcoded-to-things ht-004 implementation 1 API base URL → mesh node URL — shell scripts hardcode shared.hexperiment.dev/api. Replace with hx CLI call or query mesh-node Thing ruby.url.
▲ segment gap add hardcoded-to-things ht-005 implementation 1 Platform paths → citrine per node — /path/to/vault/HEXCRAFT (macOS) vs /path/to/home/HEXCRAFT (Linux). Each mesh-node Thing gets citrine.hexcraft_root. Runtime resolves from current node.
▲ segment gap add hardcoded-to-things ht-006 implementation 1 Color palette → swatch Things — 5 hardcoded CSS colors. Already have 57 swatch Things in swatch ring. Wire CSS vars from swatch gems at chip load.
▲ segment gap add hardcoded-to-things ht-007 implementation 1 Session token path → config Thing — /tmp/sacred_session hardcoded in 2+ shell scripts. Should be ruby.session_path on a config Thing or citrine.path on the session ring.
▲ segment gap add hardcoded-to-things ht-008 implementation 1 SSH key paths → ssh-host Things — ~/.ssh/reverse-tunnel and tunnel configs hardcoded. Already have ssh-host ring. Wire paths from citrine.
▲ segment gap add hardcoded-to-things ht-009 implementation 1 HXPU daemon ports → config Things — calld:4321, scrollr:4333, sigild:4444, glyphd:5151, veild:5222. Five daemon ports, each gets a config Thing with topaz.port.
▲ segment gap add hardcoded-to-things ht-010 implementation 1 Shell script retirement audit — which scripts in HexOS/Portal/ still hardcode values that Portal Things now own? List, mark deprecated, replace with hx calls.
▲ segment gap add hardcoded-to-things ht-011 implementation 1 Magic number config Things — session TTL 24h, DB pool size 5, Muse cost 0.05, dollar-to-coin 10.0, command timeout 30s, Sacred Genesis 2025-06-08. All into config Things with topaz values.
▲ segment gap add hardcoded-to-things ht-012 implementation 1 .env consolidation — CLOUDFLARE_API_KEY, ANTHROPIC_API_KEY, CLOUDFLARE_API_KEY_NEW scattered across .env files. Single .env at Sacred-Lab root, loaded by Portal, queried by everything else.
```
