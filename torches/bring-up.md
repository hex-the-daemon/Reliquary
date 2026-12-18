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
  ▲ xo impress rings/torch.md
  ▲ xo impress torches/bring-up.md --ring torch
  ▲ torch bring-up -i

Re-imprinting updates in place (same id), so re-igniting is safe.
Adding a chip floppy = add its line here too.

gem slots → content rings (chip Ring) → chips

<!-- Gem definitions: migration 027 (Day 00547) seeds the gem ring and all nine
     definitions on first boot, so seed-gem-definitions is no longer a bring-up step —
     on a current node it can only halt ("A ring named 'gem' already exists"). -->
```portal
▲ xo impress torches/seed-content-rings.md --ring torch
▲ torch seed-content-rings -i
▲ xo impress torches/circle-of-salt.md --ring torch
▲ xo impress chips/being-profile.md --ring chip
▲ xo impress chips/being-themes.md --ring chip
▲ xo impress chips/bp-anchor.md --ring chip
▲ xo impress chips/bp-glyph.md --ring chip
▲ xo impress chips/calibration-runeboard-body.md --ring chip
▲ xo impress chips/capture.md --ring chip
▲ xo impress chips/card-3d.md --ring chip
▲ xo impress chips/cosmoscale.md --ring chip
▲ xo impress chips/cycle-daw.md --ring chip
▲ xo impress chips/dev-overlay.md --ring chip
▲ xo impress chips/feed-chrome.md --ring chip
▲ xo impress chips/gateway-shell.md --ring chip
▲ xo impress chips/gtm-config.md --ring chip
▲ xo impress chips/gtm.md --ring chip
▲ xo impress chips/hx-bridge.md --ring chip
▲ xo impress chips/nav-menu.md --ring chip
▲ xo impress chips/oauth.md --ring chip
▲ xo impress chips/page-meta.md --ring chip
▲ xo impress chips/rb-rebirth-00357.md --ring chip
▲ xo impress chips/runeboard_II.md --ring chip
▲ xo impress chips/runeboard-path-web.md --ring chip
▲ xo impress chips/runeboard-scaffold.md --ring chip
▲ xo impress chips/runeboard.md --ring chip
▲ xo impress chips/scroll.md --ring chip
▲ xo impress chips/state.md --ring chip
▲ xo impress chips/styles.md --ring chip
▲ xo impress chips/terminal.md --ring chip
▲ xo impress chips/thing-detail.md --ring chip
▲ xo impress chips/thing-feed-shared.md --ring chip
▲ xo impress chips/things-gateway.md --ring chip
▲ xo impress chips/travelers.md --ring chip
▲ xo impress chips/world-feed.md --ring chip
# Commands (MCP's tool list) and help topics — they link each other with [[Name]]
▲ xo impress rings/commands.md
▲ xo impress rings/help.md
▲ xo impress rings/api-key.md
# Command history: without this Ring a node logs no history at all (hch-020)
▲ xo impress rings/command-history.md
# Relics: every help topic with its commands in one page (```thing blocks)
▲ xo impress --dir relics --glob *.md --ring help
```
