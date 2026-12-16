---
Name: seed-segment-universal-sift-api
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

# seed-segment-universal-sift-api

Reseeds the `universal-sift-api` segment and its 8 real gap(s) — a
Spiral Thing extracted as a runnable artifact, same discipline as
`seed-genesis-crowns.md`: impress it, ignite it, the segment comes back
for real on any instance, not just as a data dump.

Source: hexlet, segment `837c603d-a30b-4a1a-8a61-ccdeb34a828b`.

```portal
▲ segment new universal-sift-api universal-sift-api
▲ segment gap add universal-sift-api usa-001 specification 200 Write the full query parameter schema and response envelope as a spec doc under HexOS/Portal/docs/api/. Cover: parameter list with types and defaults, the dotted-key sift grammar (`gem.<gem>.<key>` → JSON path), visibility ceiling rules (session-derived max visibility wins), cursor encoding (base64url(RFC3339 + document_id)), error envelope, and the deprecation/forwarding plan for the routes being subsumed. Include a full example of every legacy query rewritten as a `/api/things?...` call, side-by-side, so chip authors can do the migration mechanically.
▲ segment gap add universal-sift-api usa-002 implementation 200 Write `api_things_unified` in HexOS/Portal/rust/src/server/at_routes.rs. It replaces the bodies of `api_things_list`, `api_being_things`, `api_being_ring_children`, `api_things_by_name`, `api_things_by_type`, `api_ring_members`. Build the SQL via a query builder that walks the parsed parameter set, appends WHERE clauses, and binds parameters in order — no string interpolation of values. The session-derived visibility ceiling is applied unconditionally after parameter parsing. Existing route fns become 5-line shims that translate path params into a `Query<...>` and call the unified handler.
▲ segment gap add universal-sift-api usa-003 implementation 200 Implement the `?gem.<gem>.<key>=<value>` parser. Allowed gems are the canon set (onyx, sapphire, ruby, diamond, citrine, topaz, emerald, amethyst, pearl). Allowed depth is 2 (`gem.ruby.kind`) — deeper paths need an explicit allowlist to avoid arbitrary JSON probing. Each accepted dotted key compiles to a `gem_values->'<gem>'->>'<key>' = $n` predicate. Reject unknown gem names with 400. Add unit tests covering the happy path, depth limit, and gem allowlist.
▲ segment gap add universal-sift-api usa-004 implementation 200 Wire `?day=<n>` to a `WHERE gem_values->'emerald'->>'sacred-day' = $day` predicate using the existing `idx_things_day`. Also accept `?day_from=<n>&day_to=<n>` for ranges (subsumes `/api/things/range/:start_day/:end_day`). Verify the index is hit via EXPLAIN on a representative query before merging.
▲ segment gap add universal-sift-api usa-005 implementation 200 Update `init-being-profile` (the chip that drives the being-page feed and tabs) to call `/api/things?being=<name>&ring=<id>&exclude=gap,fid,snapshot,moon,session,fingerprint,ring,deck&cursor=...` instead of `/api/being/:name/things` and `/api/being/:name/rings/:ring_id/children`. Keep the URLs relative — the chip already runs from the Portal origin. Verify the being page renders identically before/after.
▲ segment gap add universal-sift-api usa-006 implementation 200 Update `init-dice` (Dice/SubuGlass day view) to call `/api/things?day=<n>` instead of `/api/worlds/dice/subu/:day`. Update `init-world` and any other world-level chips that hit `/api/things` variants to use the unified endpoint. Confirm the response envelope shape change (`things` field is unchanged; new `being:null` and `scope` fields are additive and tolerated by existing consumers).
▲ segment gap add universal-sift-api usa-007 implementation 200 Convert the legacy routes (`/api/being/:name/things`, `/api/things/name/:name`, `/api/things/type/:type`, `/api/things/rings/:name/members`, `/api/worlds/dice/subu/:day`, `/api/worlds/dice/grimoire/:sapphire`, `/api/worlds/dice/fid/:id`, `/api/things/range/:start_day/:end_day`) into thin forwarders that call the unified handler with translated parameters. Add `X-Deprecated: use /api/things?<example>` response headers. Log forwarded calls so we can see which chips still need migrating before deletion.
▲ segment gap add universal-sift-api usa-008 docs 200 Update HexOS/Portal/CLAUDE.md and HexOS/Portal/docs/ to describe `/api/things` as the canonical Thing-query endpoint. Move the legacy route table to a "Deprecated routes" appendix with the equivalent unified call for each. Add a short "writing chips that read Things" section pointing chip authors at the unified endpoint and the dotted-key sift.
```
