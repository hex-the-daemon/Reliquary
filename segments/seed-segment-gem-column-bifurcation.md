---
Name: seed-segment-gem-column-bifurcation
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

# seed-segment-gem-column-bifurcation

Reseeds the `gem-column-bifurcation` segment and its 11 real gap(s) — a
Spiral Thing extracted as a runnable artifact, same discipline as
`seed-genesis-crowns.md`: impress it, ignite it, the segment comes back
for real on any instance, not just as a data dump.

Source: hexlet, segment `1e697776-7431-445e-8149-6e32316c0151`.

```portal
▲ segment new gem-column-bifurcation gem-column-bifurcation
▲ segment gap add gem-column-bifurcation gcb-001 implementation 30 DB schema: add gem_immutable column (i_gems). ALTER TABLE things ADD COLUMN gem_immutable JSONB NOT NULL DEFAULT '❴❵'::jsonb. gem_values is UNTOUCHED — zero query impact on all existing reads. gem_immutable starts empty on all rows; populated row-by-row as immutable fields migrate from gem_values. Add GIN index on gem_immutable. Update trg_set_content_cid to write topaz.cid into gem_immutable.topaz.cid instead of gem_values.topaz.content_cid (the trigger is already the only writer of that field). Update compute_content_cid: hash gem_values only — gem_immutable excluded by definition. auto_crown_on_insert: no change needed (only writes obsidian.crown in gem_values). moon_witness_update: skip diff on gem_immutable — immutable fields do not need change moons.
▲ segment gap add gem-column-bifurcation gcb-002 implementation 30 Rust struct layer: add gem_immutable field to SacredDocument and all Thing-bearing structs. pub gem_immutable: serde_json::Value (defaults to empty object). Existing gem_values fields untouched — all current code continues to compile and run correctly. Only new code that needs immutable fields references gem_immutable. Struct change is additive: sqlx FromRow will error on missing column until gcb-001 lands first. Files: db/mod.rs (240 refs) is the struct definition; the cascade is compiler-driven once the field is added. server/at_routes.rs (257) constructs Thing responses — gem_immutable added to serialization here.
▲ segment gap add gem-column-bifurcation gcb-003 specification 15 Migrate server/at_routes.rs (~60 hardcoded gem strings) — the AT-protocol HTTP routes (sift, gaze, identity, ring/being endpoints). Verify by curling each migrated endpoint pre/post-migration, then renaming a slot live and re-curling to confirm the cache rebuild propagates to HTTP response payloads on the next request.
▲ segment gap add gem-column-bifurcation gcb-004 specification 15 Migrate forge/bsky_mappers.rs (~42 hardcoded gem strings) — the Bluesky record ↔ Thing translators. Verify with inbound bsky_inbound replay of a known record and an outbound publish of a freshly-sealed Thing.
▲ segment gap add gem-column-bifurcation gcb-005 implementation 30 API responses and CID computation. API: gem_values is the default Thing representation for consumers — unchanged. gem_immutable is opt-in via ?verbose=true or explicit gem_immutable field in response. AT Protocol federation (at_routes.rs 257, at_protocol.rs 160): thing_to_record_value() strips private gems before federation; gem_immutable fields excluded from federated records entirely. CID computation: compute_cid() in Rust and compute_content_cid() in SQL hash gem_values only — gem_immutable excluded by column separation (no filter logic needed). forge/encryption.rs encrypt/decrypt operates on gem_values only. forge/gems.rs gem operation helpers: add gem_immutable-aware variants alongside existing gem_values ones.
▲ segment gap add gem-column-bifurcation gcb-006 specification 15 Migrate deck/mod.rs (~22 hardcoded gem strings) — the card/deck rendering layer. Verify by rendering a deck via the API and diffing the JSON output against a captured baseline.
▲ segment gap add gem-column-bifurcation gcb-007 implementation 30 Hexocampus and search. hexocampus/mod.rs (77) generates embeddings from Thing content: embed from gem_values only — semantic content lives there. gem_immutable holds identity fields that should not influence embedding similarity. db/gaze.rs (89) xo sift: search gem_values by default; gem_immutable excluded from --gem flag searches (identity fields are not content). xo display: gem_values shown normally; gem_immutable shown only with --verbose, replacing the _prefix filter from gca-018. Structured output (JSON responses, chip renders): gem_values is the clean representation; gem_immutable is metadata layer.
▲ segment gap add gem-column-bifurcation gcb-008 specification 15 Migrate commands/fid.rs + commands/hexocampus.rs + commands/earth.rs (~40 hardcoded gem strings combined). Verify by running each command's representative invocation and diffing output.
▲ segment gap add gem-column-bifurcation gcb-009 specification 15 Migrate server/mod.rs (~12) plus the long tail of files with 4–5 gem-name literals each (~30 total). Sweep grep for the canonical names and replace with `Gem::*.key()`. Verify with full `cargo check` and a top-to-bottom smoke run.
▲ segment gap add gem-column-bifurcation gcb-010 specification 15 Final rename — flip slot labels from the canon defaults (onyx/sapphire/pearl/ruby/topaz/citrine/emerald/amethyst/diamond) to their renamed values via `▲ gem rename`. Pre-flight gate: every gap above must be done AND `grep -rE '"(onyx|pearl|sapphire|ruby|topaz|amethyst|diamond|emerald|citrine)"' rust/src/` returns zero non-default-key, non-doc-comment, non-test occurrences. The ArcSwap rebuild is hot-swap safe — no restart needed — but a partially-migrated codebase will desync the moment a label flips. Run only after gcb-001 through gcb-009 land.
▲ segment gap add gem-column-bifurcation gcb-closed documentation 5 "Closed as obsolete. Approach abandoned in favor of gca-018 underscore-immutable convention (single column, prefix-marked immutable fields). gcb gaps document the abandoned column-split design — kept for archival reference."
```
