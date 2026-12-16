---
Name: seed-segment-code-analysis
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

# seed-segment-code-analysis

Reseeds the `code-analysis` segment and its 7 real gap(s) — a
Spiral Thing extracted as a runnable artifact, same discipline as
`seed-genesis-crowns.md`: impress it, ignite it, the segment comes back
for real on any instance, not just as a data dump.

Source: hexlet, segment `9690d498-fd20-441f-bf5f-9665125942d1`.

```portal
▲ segment new code-analysis code-analysis
▲ segment gap add code-analysis ca-001 implementation 20 Analysis Thing schema — sapphire=code-analysis, pearl.title=file path, pearl.body=summary, ruby.language, ruby.analyzed_at, topaz.line_count/fn_count/type_count, obsidian.source_file (UUID of the source Thing)
▲ segment gap add code-analysis ca-002 implementation 20 Source file registry — walk Portal's src/ tree, create/update Things (sapphire=source-file) per file: path, language, size, hash. Basis for all analysis passes.
▲ segment gap add code-analysis ca-003 implementation 20 Rust analyzer — use syn crate (or tree-sitter) to extract modules, pub fns, types, impls, and doc comments from src/**/*.rs. Produce analysis Things.
▲ segment gap add code-analysis ca-004 implementation 20 JS/chip analyzer — parse chip pearl.body, extract window.* exports, function names, constants, external deps (CDN URLs). Cross-reference with chip manifest.
▲ segment gap add code-analysis ca-005 implementation 20 Python + PHP analyzers — AST-based extraction of classes/functions/imports for .py and .php files in the mesh. Portal calls subprocess analyzers or tree-sitter bindings.
▲ segment gap add code-analysis ca-006 implementation 20 Markup analyzer — parse HTML/CSS/SVG: extract IDs, classes, custom properties, link targets. Map CSS variables to gem color palette.
▲ segment gap add code-analysis ca-007 implementation 20 Command — ▲ analyze [rust|js|py|php|markup|all] [--watch]. Runs analysis pass, upserts Things, reports counts. Watch mode re-analyzes on file change.
```
