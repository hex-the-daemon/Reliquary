---
Name: seed-segment-things-alignment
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

# seed-segment-things-alignment

Reseeds the `things-alignment` segment and its 25 real gap(s) — a
Spiral Thing extracted as a runnable artifact, same discipline as
`seed-genesis-crowns.md`: impress it, ignite it, the segment comes back
for real on any instance, not just as a data dump.

Source: hexlet, segment `41b7634e-6f5f-4ce7-b505-6ad6c23d8600`.

```portal
▲ segment new things-alignment things-alignment
▲ segment gap add things-alignment beings-as-things--design-gems-for-identi implementation 30 "Beings as Things: design gems for identity layer (fingerprints, roles, daemons, world preferences)"
▲ segment gap add things-alignment coins-as-things--design-gems-for-economy implementation 30 "Coins as Things: design gems for economy layer (balance, ledger, transformations)"
▲ segment gap add things-alignment chip-categories-from-things implementation 20 chip-categories-from-things
▲ segment gap add things-alignment cut-beings-fallback implementation 85 cut-beings-fallback
▲ segment gap add things-alignment delete-hex-gem-tables implementation 15 delete-hex-gem-tables
▲ segment gap add things-alignment hotkey-bindings-in-tui implementation 80 # Hotkey Bindings in TUI ## Status: PARTIAL Portal TUI supports some hotkeys, needs expansion. ## Current - Ctrl+C - Exit - Up/Down - History navigation - Tab - Completion (limited) ## Needed - Ctrl+R - Reverse search - Ctrl+L - Clear screen - Alt+Enter - Multi-line input - F1-F12 - Custom rune bindings
▲ segment gap add things-alignment inventory-management integration 120 # Inventory Management ## Concept Track physical and digital assets as Things. ## Asset Types - Hardware: Mac, drives, cables - Accounts: services, subscriptions - Domains: hexcraft.dev, hex-os.dev - Keys: SSH, API tokens ## Gem Schema - onyx: asset name - sapphire: asset type - pearl: description - diamond: ❴ serial, purchase_date, location ❵ - emerald: relationships (belongs_to, connects_to) ## Commands - /inventory list - /inventory add <type> <name> - /inventory search <query>
▲ segment gap add things-alignment mesh-nodes-from-static implementation 40 mesh-nodes-from-static
▲ segment gap add things-alignment mesh-services-from-things implementation 30 mesh-services-from-things
▲ segment gap add things-alignment mod-001 specification 15 Modular Database Architecture - Each domain gets its own PostgreSQL database with IDENTICAL schema. Same code, different pool. Domain isolation with shared Ring system.
▲ segment gap add things-alignment quarry--history-promotion implementation 150 # Quarry: History Promotion ## Concept Frequently used commands get promoted from history to runes automatically. ## Pattern 1. Track command frequency in history 2. Identify patterns (same command, similar args) 3. Suggest rune creation for repeated patterns 4. User confirms -> command becomes permanent rune ## Implementation - things/quarry.rs exists with HistoryEntry - Needs frequency analysis - Needs promotion threshold
▲ segment gap add things-alignment rat-001 implementation 30 # Migrate hex_jewelry to Things\n\n## Current: 48 rows in hex_jewelry\n## Target: 48 Things with emerald=ring, self-referential ring_id\n\n## Steps\n1. Create Ring Things for each jewelry type\n2. Update things.ring_id FK to reference Things\n3. Migrate hex_jewelry data to Thing gems\n4. Create backwards-compat view if needed\n5. Drop hex_jewelry table
▲ segment gap add things-alignment realms-as-things implementation 50 realms-as-things
▲ segment gap add things-alignment ring-001 implementation 20 Ring IS the archetype. Migrate all Things to use ring_id explicitly, then deprecate archetype column.
▲ segment gap add things-alignment ring-002 implementation 30 Update Rust code to query by ring_id JOIN instead of archetype string.
▲ segment gap add things-alignment ring-003 implementation 30 Final ring_id migration step: 1. ALTER TABLE things ALTER COLUMN archetype DROP NOT NULL 2. Update all INSERT statements to omit archetype 3. Create trigger to auto-populate archetype from ring_id (backward compat) 4. Eventually DROP COLUMN archetype
▲ segment gap add things-alignment rune-pattern-expansion implementation 100 # Rune Pattern Expansion ## Concept Runes with glob/regex patterns for flexible command matching. ## Current - Exact glyph matching - Static patterns ## Needed - Wildcard: /deploy-* matches /deploy-staging - Parameter capture: /ssh-❴host❵ extracts host - Regex patterns - Priority ordering for multiple matches
▲ segment gap add things-alignment ta-001 implementation 70 ta-001
▲ segment gap add things-alignment ta-002 implementation 100 ta-002
▲ segment gap add things-alignment ta-003 implementation 80 ta-003
▲ segment gap add things-alignment ta-004 integration 40 ta-004
▲ segment gap add things-alignment ta-005 implementation 40 Migrate legacy topaz.gaps arrays to gap ring Things, clean up FID topaz
▲ segment gap add things-alignment thg-001 implementation 15 # Body vs Gems Architecture\n\n## Current Antipattern\nSome Things store JSON config in body field:\n- nerve-portal: ❴"IS_REDIRECT": true, "REDIRECT_TARGET": "/init"❵\n\n## Correct Pattern\n- body: Markdown documentation/content\n- gem_values.diamond: Route/structural config\n- gem_values.pearl: Short description\n- gem_values.ruby: Metadata\n\n## Migration\n1. Identify Things with JSON body\n2. Parse JSON, migrate to appropriate gems\n3. Convert body to markdown documentation
▲ segment gap add things-alignment thg-002 implementation 30 # Remove Legacy Fallback Code ## Current State - Chips ARE Things (22 in chip ring) - Code has "Things-first, fallback to legacy hex_blocks" pattern - hex_blocks table has only 1 row (orphan data) ## Action Required - Remove fallback code paths in db/mod.rs - Drop hex_blocks table after verifying no dependencies - Simplify chip functions to Things-only ## Files to Update - db/mod.rs: list_blocks, get_block_by_*, create_block, update_block, deactivate_block
▲ segment gap add things-alignment thing-crud-commands implementation 100 # Thing CRUD Commands ## Status: PARTIAL Basic Thing operations via Portal commands. ## Existing - /ring <name> - List Things on ring - /gaze <archetype> - View Things by type - /xo read <id> - Read Thing content ## Needed - /thing create <ring> <onyx> - Create new Thing - /thing update <id> <gem>=<value> - Update gems - /thing delete <id> - Remove Thing - /thing move <id> <new-ring> - Change ring
```
