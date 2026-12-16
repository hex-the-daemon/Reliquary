---
Kind: torch
Name: bring-up
Mark:
  rerun: halts
  rerun_note: "Fresh-node rite. Its impress steps are idempotent, but re-ignite halts at seed-gem-definitions (▲ thing new: already exists)."
---

# Bring-up — empty DB → running Portal, one ignite

Genesis: Day 00542 (2026-12-02). The README's "Bring-up order" as a torch:
a floppy that imprints every other floppy. Paths are relative to the
daemon's cwd (HexOS/Portal, set by ecosystem.config.js).

Bootstrap (the only manual steps — the torch can't ignite before the torch
Ring exists and it is a member of it), after bin/portal-spinup.sh <name>:
  ▲ xo impress floppies/scrolls/torch-ring.md
  ▲ xo impress floppies/torches/bring-up.md --ring torch
  ▲ torch bring-up -i

Re-imprinting updates in place (same id), so re-igniting is safe.
Adding a chip floppy = add its line here too.

gem slots → content rings (chip Ring) → chips

```portal
▲ xo impress floppies/torches/seed-gem-definitions.md --ring torch
▲ torch seed-gem-definitions -i
▲ xo impress floppies/torches/seed-content-rings.md --ring torch
▲ torch seed-content-rings -i
▲ xo impress floppies/torches/circle-of-salt.md --ring torch
▲ xo impress floppies/chips/being-profile.md --ring chip
▲ xo impress floppies/chips/being-themes.md --ring chip
▲ xo impress floppies/chips/bp-anchor.md --ring chip
▲ xo impress floppies/chips/bp-glyph.md --ring chip
▲ xo impress floppies/chips/calibration-runeboard-body.md --ring chip
▲ xo impress floppies/chips/capture.md --ring chip
▲ xo impress floppies/chips/card-3d.md --ring chip
▲ xo impress floppies/chips/cosmoscale.md --ring chip
▲ xo impress floppies/chips/cycle-daw.md --ring chip
▲ xo impress floppies/chips/dev-overlay.md --ring chip
▲ xo impress floppies/chips/feed-chrome.md --ring chip
▲ xo impress floppies/chips/gateway-shell.md --ring chip
▲ xo impress floppies/chips/gtm-config.md --ring chip
▲ xo impress floppies/chips/gtm.md --ring chip
▲ xo impress floppies/chips/hx-bridge.md --ring chip
▲ xo impress floppies/chips/nav-menu.md --ring chip
▲ xo impress floppies/chips/oauth.md --ring chip
▲ xo impress floppies/chips/page-meta.md --ring chip
▲ xo impress floppies/chips/rb-rebirth-00357.md --ring chip
▲ xo impress floppies/chips/runeboard_II.md --ring chip
▲ xo impress floppies/chips/runeboard-path-web.md --ring chip
▲ xo impress floppies/chips/runeboard-scaffold.md --ring chip
▲ xo impress floppies/chips/runeboard.md --ring chip
▲ xo impress floppies/chips/scroll.md --ring chip
▲ xo impress floppies/chips/state.md --ring chip
▲ xo impress floppies/chips/styles.md --ring chip
▲ xo impress floppies/chips/terminal.md --ring chip
▲ xo impress floppies/chips/thing-detail.md --ring chip
▲ xo impress floppies/chips/thing-feed-shared.md --ring chip
▲ xo impress floppies/chips/things-gateway.md --ring chip
▲ xo impress floppies/chips/travelers.md --ring chip
▲ xo impress floppies/chips/world-feed.md --ring chip
# Commands (MCP's tool list) and help topics — they link each other with [[Name]]
▲ xo impress floppies/scrolls/commands-ring.md
▲ xo impress floppies/scrolls/help-ring.md
▲ xo impress floppies/scrolls/api-key-ring.md
# Relics: every help topic with its commands in one page (```thing blocks)
▲ xo impress --dir floppies/relics --glob *.md --ring help
```
