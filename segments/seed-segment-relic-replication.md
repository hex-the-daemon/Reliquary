---
Name: seed-segment-relic-replication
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

# seed-segment-relic-replication

Reseeds the `relic-replication` segment and its 11 real gap(s) — a
Spiral Thing extracted as a runnable artifact, same discipline as
`seed-genesis-crowns.md`: impress it, ignite it, the segment comes back
for real on any instance, not just as a data dump.

Source: hexlet, segment `79d2c106-b90b-415b-be6e-fe001338e8dc`.

```portal
▲ segment new relic-replication relic-replication
▲ segment gap add relic-replication mod-002 implementation 30 Create moons database by dumping things schema and applying to new moons database.
▲ segment gap add relic-replication mod-003 implementation 30 Add moons database connection pool alongside things_pool() in Rust code.
▲ segment gap add relic-replication moon-001 integration 50 # Embed moon bodies for semantic relation search When a moon witnesses an event (Thing created, modified, related), it records: - What happened - Who/what was involved - The semantic meaning of the relationship This body gets embedded, making relations searchable: ## Implementation 1. Moon archetype gets Ring with body field 2. When moon created, body describes the witnessed event 3. Body gets chunked + embedded via Hexocampus 4. Search surfaces moons alongside Things
▲ segment gap add relic-replication moon-002 implementation 100 # Auto-generate moons on Thing mutations PostgreSQL triggers on things table: - ON INSERT: create moon "Thing ❴onyx❵ created as ❴archetype❵" - ON UPDATE: create moon "Thing ❴onyx❵ modified: ❴changed_gems❵" - ON DELETE: create moon "Thing ❴onyx❵ removed" Moon body includes: - What changed - Old vs new values (for updates) - Timestamp - Being who caused it (if known)
▲ segment gap add relic-replication moon-003 implementation 75 # Relation moons When a Thing links to another via obsidian (parent) or emerald (related): - Create a moon witnessing the relationship - Body describes: "❴source❵ relates to ❴target❵ as ❴relation_type❵" Example: - Gap hxk-009 sets sapphire to hexocampus-kernel - Moon created: "Gap hxk-009 belongs to pillar hexocampus-kernel, implementing chip-as-markdown unification" Now searchable: "what gaps relate to hexocampus"
▲ segment gap add relic-replication rr-001 implementation 20 Audit existing relic creation paths in Rust — where are awareness/sync/health/cleanup relics forged?
▲ segment gap add relic-replication rr-002 implementation 20 Define relic gem template — standard ruby keys, obsidian.ring=relic, sapphire qualifier pattern
▲ segment gap add relic-replication rr-003 implementation 20 Implement create_relic() in db/mod.rs — forge properly gemmed relic Things from operations
▲ segment gap add relic-replication rr-004 implementation 20 Wire awareness scan → create_relic(sapphire=awareness)
▲ segment gap add relic-replication rr-005 implementation 20 Wire obsidian sync → create_relic(sapphire=obsidian-sync)
▲ segment gap add relic-replication rr-006 implementation 20 Wire health analysis → create_relic(sapphire=obsidian-health-analysis)
```
