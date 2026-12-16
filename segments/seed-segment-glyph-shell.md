---
Name: seed-segment-glyph-shell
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

# seed-segment-glyph-shell

Reseeds the `glyph-shell` segment and its 5 real gap(s) — a
Spiral Thing extracted as a runnable artifact, same discipline as
`seed-genesis-crowns.md`: impress it, ignite it, the segment comes back
for real on any instance, not just as a data dump.

Source: hexlet, segment `e6af0f89-09ad-4a5c-bf0d-b59e53d3d33d`.

```portal
▲ segment new glyph-shell glyph-shell
▲ segment gap add glyph-shell gs-001 implementation 20 "hex-init.sh emits glyph aliases from Portal via ▼ init. Shell eval of Portal output teaches zsh to route △/▲/▼ prefixed commands to hx. Ordinary commands pass through untouched."
▲ segment gap add glyph-shell gs-002 implementation 15 "▼ init command in Portal generates shell function definitions: triangle() routes to hx △, forge() routes to hx ▲, ground() routes to hx ▼. Shell sources these on boot."
▲ segment gap add glyph-shell gs-003 implementation 10 "Tab completion for glyph commands — zsh compdef that queries Portal for available subcommands. △ mesh <tab> shows repo/boxes/fed. ▲ fid <tab> shows new/set/complete/gap."
▲ segment gap add glyph-shell gs-004 implementation 15 'Glyph supersedes the verb: △ xo <uuid> routes straight to read — the air glyph already declares intent and a UUID is never a search phrase. Today it falls through to semantic search and hangs embedding the UUID (Day 398). Also accept △ xo -r as alias.'
▲ segment gap add glyph-shell gs-005 implementation 10 'Search fail-fast: xo search must timeout the embedder call (~5s) with a clear error instead of hanging until ^C — same stall hits MCP xo_search.'
```
