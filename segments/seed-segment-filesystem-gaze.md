---
Name: seed-segment-filesystem-gaze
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

# seed-segment-filesystem-gaze

Reseeds the `filesystem-gaze` segment and its 8 real gap(s) — a
Spiral Thing extracted as a runnable artifact, same discipline as
`seed-genesis-crowns.md`: impress it, ignite it, the segment comes back
for real on any instance, not just as a data dump.

Source: hexlet, segment `e24d9fea-0ce9-4745-bf30-568ffc51cb7c`.

```portal
▲ segment new filesystem-gaze filesystem-gaze
▲ segment gap add filesystem-gaze fg-001 implementation 9 Gaze-core: file type detection and dispatcher — route rs/js/ts/tsx/css/scss to per-type analyzers; line count lives here, peek shows summary only
▲ segment gap add filesystem-gaze fg-002 implementation 8 Rust-gaze: parse mod declarations, use/extern statements, impl blocks, and pub surface area from .rs files
▲ segment gap add filesystem-gaze fg-003 implementation 7 JS-gaze: parse import/export statements, React component declarations, and hook usage from .js/.ts/.tsx files
▲ segment gap add filesystem-gaze fg-004 implementation 6 CSS-gaze: extract custom properties, selector list, at-import chains, and media query breakpoints from .css/.scss files
▲ segment gap add filesystem-gaze fg-005 implementation 5 Video-gaze: full ffprobe metadata in gaze (codec, res, fps, bitrate, audio, creation time, poster path); peek shows title plus duration only
▲ segment gap add filesystem-gaze fg-006 implementation 4 Dir-gaze: walk a directory, run per-file gaze on each, assemble cross-file dependency graph showing which files import which
▲ segment gap add filesystem-gaze fg-007 implementation 3 Token-scan: unique token frequency table, symbol extraction, and identifier vocabulary from any text-based source file
▲ segment gap add filesystem-gaze fg-008 implementation 2 Gaze-graph: text or dot-format dependency graph output from dir-gaze results — shows file-to-file and file-to-crate edges
```
