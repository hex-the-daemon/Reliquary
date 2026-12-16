---
Name: seed-segment-sacred-refactor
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

# seed-segment-sacred-refactor

Reseeds the `sacred-refactor` segment and its 26 real gap(s) — a
Spiral Thing extracted as a runnable artifact, same discipline as
`seed-genesis-crowns.md`: impress it, ignite it, the segment comes back
for real on any instance, not just as a data dump.

Source: hexlet, segment `aa7c259a-df3f-43f5-a50c-f4c94e531581`.

```portal
▲ segment new sacred-refactor sacred-refactor
▲ segment gap add sacred-refactor sr-001 implementation 20 Extract db/beings.rs — being CRUD, authentication, fingerprint, traveler creation from db/mod.rs
▲ segment gap add sacred-refactor sr-002 implementation 20 Extract db/sessions.rs — session token validation, creation, refresh from db/mod.rs
▲ segment gap add sacred-refactor sr-003 implementation 20 Extract db/things.rs — thing CRUD, ring queries, visibility from db/mod.rs
▲ segment gap add sacred-refactor sr-004 implementation 20 Extract db/gems.rs — gem value operations, update_sacred_document_gems from db/mod.rs
▲ segment gap add sacred-refactor sr-005 implementation 20 Extract db/runes.rs — rune queries by mode/arcana/surface from db/mod.rs
▲ segment gap add sacred-refactor sr-006 implementation 20 Extract db/worlds.rs — world state, preferences, positions from db/mod.rs
▲ segment gap add sacred-refactor sr-007 implementation 20 Extract db/search.rs — full-text search, gaze queries from db/mod.rs
▲ segment gap add sacred-refactor sr-008 implementation 20 Extract server/auth.rs — aware, session, login endpoints from server/mod.rs
▲ segment gap add sacred-refactor sr-009 implementation 20 Extract server/things.rs — thing CRUD + ring + visibility endpoints from server/mod.rs
▲ segment gap add sacred-refactor sr-010 implementation 20 Extract server/worlds.rs — world state, preferences, events SSE from server/mod.rs
▲ segment gap add sacred-refactor sr-011 implementation 20 Extract server/websocket.rs — pty + hx + presence WebSocket handlers from server/mod.rs
▲ segment gap add sacred-refactor sr-012 implementation 20 Extract server/xrpc.rs — AT Protocol endpoints from server/mod.rs
▲ segment gap add sacred-refactor sr-013 implementation 20 Split commands/forge.rs → commands/forge/ directory (dispatch, artifacts, editor, validation)
▲ segment gap add sacred-refactor sr-014 implementation 20 Split forge/at_protocol.rs → forge/at_protocol/ directory (auth, records, sync)
▲ segment gap add sacred-refactor sr-015 implementation 20 Extract server/extractors.rs — extract_token, extract_being_id, extract_vessel shared helpers
▲ segment gap add sacred-refactor sr-016 implementation 20 Verify: cargo test passes after each extraction. No public API changes.
▲ segment gap add sacred-refactor sr-async-cmd implementation 80 "Make command dispatch async. parse_and_execute becomes async fn. Commands return Future<CommandResult> instead of blocking via run_async. Eliminates the sync-async bridge pattern. The socket server and HTTP handlers already run in tokio — commands should too."
▲ segment gap add sacred-refactor sr-cmd-split implementation 30 commands/mod.rs split requires converting impl Command methods to free functions or trait dispatch. Current impl block methods cant be split into child modules because Rust sibling modules cant see each others impl methods. This gap depends on sr-async-cmd: once commands are free async fns, they split like db and server did. Blocked until async conversion.
▲ segment gap add sacred-refactor sr-db-split implementation 30 "Split db/mod.rs (8009 lines) into domain modules: db/things.rs (CRUD), db/gaps.rs (gap queries), db/mesh.rs (node/constellation queries), db/moons.rs (witnessing), db/forest.rs (already exists). mod.rs becomes re-exports + pool init only."
▲ segment gap add sacred-refactor sr-err implementation 40 "Define PortalError enum replacing all Result<T, String>. Variants: Db(sqlx::Error), NotFound(String), Auth(String), Mesh(String), Parse(String). Implement From<sqlx::Error>, Display, std::error::Error. One file: src/error.rs. Every map_err(|e| e.to_string()) becomes a typed error."
▲ segment gap add sacred-refactor sr-gem-access implementation 60 "Type-safe gem accessor trait. GemAccess trait with methods: onyx(), sapphire(), pearl_title(), pearl_body(), ruby_status(), topaz_priority(), citrine_host(), obsidian_ring(). Implement on GemValues. Replaces all .get(\"ruby\").and_then(|r| r.get(\"status\")).and_then(|s| s.as_str()) chains. One file: src/gems/access.rs."
▲ segment gap add sacred-refactor sr-output implementation 50 "Structured CommandResult. Instead of Vec<String>, commands return typed output that can render to terminal, JSON API, or WebSocket. CommandOutput trait with to_terminal(), to_json(), to_ws(). Current string rendering becomes the terminal impl."
▲ segment gap add sacred-refactor sr-queries implementation 60 "Typed query helpers for common patterns. ThingQuery builder: by_sapphire(), by_onyx(), in_ring(), with_visibility(), with_gem(). Replaces raw format\! SQL strings. Compile-time type safety for query results. Eliminates the COALESCE chains and repeated JOIN patterns."
▲ segment gap add sacred-refactor sr-server-split implementation 30 "Split server/mod.rs (8419 lines) into: server/routes.rs (HTTP routing), server/ws.rs (WebSocket handlers), server/sse.rs (SSE/world events), server/middleware.rs (auth extraction, CORS). mod.rs becomes server init + App builder."
▲ segment gap add sacred-refactor sr-tests implementation 40 "Test foundation. Integration test harness with test DB. Unit tests for gem accessors, error types, query builders. At least one test per module. cargo test must pass. Currently zero tests — this creates the floor."
▲ segment gap add sacred-refactor sr-trinity implementation 30 ▼ trinity — Sacred Trinity Protocol as a single Portal command. Runs the daily ceremony: WITNESS (pulse) → CHRONICLE (check/create 10k Days entry, mesh repo commit) → PRESERVE (mesh repo push, verify all nodes, boxes diff) → WITNESS (moon trinity-protocol-complete). The circle closes when the final witness confirms preservation.
```
