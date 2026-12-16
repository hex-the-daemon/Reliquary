---
Name: seed-segment-scroll-distill-cli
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

# seed-segment-scroll-distill-cli

Reseeds the `scroll-distill-cli` segment and its 5 real gap(s) — a
Spiral Thing extracted as a runnable artifact, same discipline as
`seed-genesis-crowns.md`: impress it, ignite it, the segment comes back
for real on any instance, not just as a data dump.

Source: hexlet, segment `7aa947ef-70aa-4dcb-9697-4ecb0292fc3d`.

```portal
▲ segment new scroll-distill-cli scroll-distill-cli
▲ segment gap add scroll-distill-cli sd-001 specification 80 Command surface and arg parsing: △ distill <scroll-name> [--depth=N] [--dry-run] [--verify-only]. Register in commands/forge.rs alongside the other △ commands. Define the exit codes and structured output shape (lines + JSON event stream).
▲ segment gap add scroll-distill-cli sd-002 implementation 80 READ + RESEARCH stages: READ loads the scroll body and frontmatter from things; RESEARCH resolves diamond.kin, runs embedding-neighbor lookup against hexocampus, and assembles a context bundle the next stages consume.
▲ segment gap add scroll-distill-cli sd-003 implementation 80 EXPAND + DISTILL stages: EXPAND uses the AI muse to annotate latent structure (sections, claims, definitions). DISTILL splits the expanded text into face-grain (300–800 chars) and rune-grain (50–100 chars) fragments, preserving sentence boundaries.
▲ segment gap add scroll-distill-cli sd-004 implementation 80 FORGE + VERIFY stages: FORGE mints face-Things and rune-Things via the same path the rune-generation FID will use, wiring diamond.face / diamond.kin. VERIFY round-trips the distilled tree against the source body and reports fidelity loss; if above threshold, leaves the tree in a draft state.
▲ segment gap add scroll-distill-cli sd-005 implementation 80 Kin bidirectional linking: every minted face/rune carries diamond.kin pointing at the source scroll, AND the source scroll's diamond.kin gains entries pointing at its children. Update via a single SQL transaction so the link set never goes half-written.
```
