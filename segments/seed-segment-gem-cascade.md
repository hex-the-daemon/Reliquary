---
Name: seed-segment-gem-cascade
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

# seed-segment-gem-cascade

Reseeds the `gem-cascade` segment and its 14 real gap(s) — a
Spiral Thing extracted as a runnable artifact, same discipline as
`seed-genesis-crowns.md`: impress it, ignite it, the segment comes back
for real on any instance, not just as a data dump.

Source: hexlet, segment `baef9cd3-7cd2-4c0e-bf17-5ddb66b228c6`.

```portal
▲ segment new gem-cascade gem-cascade
▲ segment gap add gem-cascade gaps-as-things--each-gap-is-a-thing-with implementation 20 # Gaps as Things ## Status: COMPLETE Gaps are Things on the gap ring, with obsidian gem linking to parent FID. ## Pattern FID (parent) <- obsidian <- Gap (child Thing) ## Implementation - gap Ring Thing exists - Gaps stored in things table - FID-Gap relationship via obsidian gem - /fid gap add/done commands work
▲ segment gap add gem-cascade command-gem-alignment implementation 30 command-gem-alignment
▲ segment gap add gem-cascade gem-001 implementation 400 Migrate from gem_values JSONB to relational architecture: - hex_gem_values table (deduplicated gem values) - hex_gem_usages junction table (document ↔ gem links) - Backfill function to populate from existing JSONB Migration SQL: migrations/forge/004_gem_usages.sql
▲ segment gap add gem-cascade gem-002 integration 150 Add Portal commands for querying by gem values: - /xo facet <gem_type> - show all values with counts - /xo facet <gem_type>.<key> - facet nested gems (amethyst.topics) - /xo gem <gem_type>=<value> - query docs by gem value - /xo gem <gem_type>.<key>=<value> - query by nested gem
▲ segment gap add gem-cascade gem-003 implementation 100 Allow beings to create custom crown templates beyond built-in types
▲ segment gap add gem-cascade gem-004 implementation 80 Gem sack persistence - save partial gem collections, manifest into documents
▲ segment gap add gem-cascade gem-005 implementation 60 Open document's gem values for editing in structured form
▲ segment gap add gem-cascade gem-006 implementation 200 Unified hex_jewelry table for Rings and Crowns: - hex_jewelry (jewelry_type, jewelry_name, gem_schema, metal) - hex_document_jewelry junction table - Migrated hex_crowns artifact templates to rings - Added permission crowns (architect, witness, guardian) - Auto-assignment on scroll sync
▲ segment gap add gem-cascade gem-007 implementation 150 Multi-gem query in single command: - /xo gem onyx:portal sapphire:cloud - /xo gem ring:fid amethyst.domains:economy - Combines gem filters with AND logic - Works across all rings
▲ segment gap add gem-cascade gem-008 integration 80 - /△ day 200 → all documents from Day 200 across all rings - emerald gem as first-class navigation axis - Uses query_sacred_documents_by_day()
▲ segment gap add gem-cascade gem-009 implementation 50 Indexes in 004_gem_usages.sql: - idx_gem_values_type (gem_type) - idx_gem_values_text (value_text) - idx_gem_values_key (value_key) WHERE NOT NULL - idx_gem_values_type_key (gem_type, value_key) - idx_gem_values_type_text (gem_type, value_text) - idx_gem_usages_doc (document_id) - idx_gem_usages_value (value_id)
▲ segment gap add gem-cascade gem-010 integration 120 Query and interleave results from multiple rings: - /△ strand fid,scroll → all fids and scrolls - Added list_sacred_documents_by_ring() db function - Documents strung together by shared gem values
▲ segment gap add gem-cascade gem-011 integration 80 - /△ by sapphire → group all docs by realm - /△ by amethyst.domains → group by domain tags - Any gem becomes a grouping axis using get_gem_facets()
▲ segment gap add gem-cascade gem-021 implementation 30 # hex_gems → Things Migration ## Current State - 12 gem definitions in hex_gems table - Constraints stored as JSONB (pattern, max_length, enum, etc.) - Loaded at startup: "💎 Loaded 10 gem definitions" - NOT enforced at write time ## Target State - Each gem is a Thing (emerald=gem or ring=gem-definitions) - Constraints in diamond gem - gem-runtime-validation FID loads and enforces - /△ gaze gem shows actual Thing definitions ## Relates to - gem-runtime-validation FID (enforcement) - grv-003: Load Gem Things into OnceLock
```
