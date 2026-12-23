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
Adding a chip floppy = add its line here too, and to rings/portal-chips-00562.md if every
Portal should ship it (then it's --also portal-chips-00562, like the rest).

gem slots → content rings (chip Ring) → chips

<!-- Gem definitions: migration 027 (Day 00547) seeds the gem ring and all nine
     definitions on first boot, so seed-gem-definitions is no longer a bring-up step —
     on a current node it can only halt ("A ring named 'gem' already exists"). -->
```portal
▲ xo impress torches/seed-content-rings.md --ring torch
▲ torch seed-content-rings -i
▲ xo impress torches/circle-of-salt.md --ring torch
# The chips every Portal ships with (Day 00562): the engine that draws any Being's data,
# also-in portal-chips-00562 so the rite and spawn-node carry the same set.
▲ xo impress rings/portal-chips-00562.md
▲ xo impress chips/audioreactor.md --ring chip --also portal-chips-00562
▲ xo impress chips/being-profile.md --ring chip --also portal-chips-00562
▲ xo impress chips/being-themes.md --ring chip --also portal-chips-00562
▲ xo impress chips/bp-anchor.md --ring chip --also portal-chips-00562
▲ xo impress chips/bp-glyph.md --ring chip --also portal-chips-00562
▲ xo impress chips/capture.md --ring chip --also portal-chips-00562
▲ xo impress chips/card-3d.md --ring chip --also portal-chips-00562
▲ xo impress chips/card-3d.html.md --ring chip --also portal-chips-00562
▲ xo impress chips/cosmoscale.md --ring chip --also portal-chips-00562
▲ xo impress chips/cycle-daw.md --ring chip --also portal-chips-00562
▲ xo impress chips/dc-cards.md --ring chip --also portal-chips-00562
▲ xo impress chips/dc-physics.md --ring chip --also portal-chips-00562
▲ xo impress chips/dc-scene.md --ring chip --also portal-chips-00562
▲ xo impress chips/dc-state.md --ring chip --also portal-chips-00562
▲ xo impress chips/decks.md --ring chip --also portal-chips-00562
▲ xo impress chips/dev-overlay.md --ring chip --also portal-chips-00562
▲ xo impress chips/dice.md --ring chip --also portal-chips-00562
▲ xo impress chips/feed-chrome.md --ring chip --also portal-chips-00562
▲ xo impress chips/gateway-shell.md --ring chip --also portal-chips-00562
▲ xo impress chips/gtm.md --ring chip --also portal-chips-00562
▲ xo impress chips/hx-bridge.md --ring chip --also portal-chips-00562
▲ xo impress chips/icons.md --ring chip --also portal-chips-00562
▲ xo impress chips/lattice.md --ring chip --also portal-chips-00562
▲ xo impress chips/loader.md --ring chip --also portal-chips-00562
▲ xo impress chips/nav-menu.md --ring chip --also portal-chips-00562
▲ xo impress chips/oauth.md --ring chip --also portal-chips-00562
▲ xo impress chips/page-meta.md --ring chip --also portal-chips-00562
▲ xo impress chips/palette.md --ring chip --also portal-chips-00562
▲ xo impress chips/runeboard-path-web.md --ring chip --also portal-chips-00562
▲ xo impress chips/runeboard-scaffold.md --ring chip --also portal-chips-00562
▲ xo impress chips/runeboard_II.md --ring chip --also portal-chips-00562
▲ xo impress chips/scroll.md --ring chip --also portal-chips-00562
▲ xo impress chips/shell.md --ring chip --also portal-chips-00562
▲ xo impress chips/spectraglyph.md --ring chip --also portal-chips-00562
▲ xo impress chips/state.md --ring chip --also portal-chips-00562
▲ xo impress chips/styles.md --ring chip --also portal-chips-00562
▲ xo impress chips/terminal.md --ring chip --also portal-chips-00562
▲ xo impress chips/thing-detail.md --ring chip --also portal-chips-00562
▲ xo impress chips/thing-feed-shared.md --ring chip --also portal-chips-00562
▲ xo impress chips/things-gateway.md --ring chip --also portal-chips-00562
▲ xo impress chips/travelers.md --ring chip --also portal-chips-00562
▲ xo impress chips/wisp-flight-path.md --ring chip --also portal-chips-00562
▲ xo impress chips/wisp-wisp.md --ring chip --also portal-chips-00562
▲ xo impress chips/wisp-wisp-bindings.md --ring chip --also portal-chips-00562
▲ xo impress chips/wisp-wisp-manager.md --ring chip --also portal-chips-00562
▲ xo impress chips/world-feed.md --ring chip --also portal-chips-00562
▲ xo impress chips/ws-bridge.md --ring chip --also portal-chips-00562
# Config seed, not drawing code: the GTM container id (each Portal sets its own).
▲ xo impress chips/gtm-config.md --ring chip
# Commands (MCP's tool list) and help topics — they link each other with [[Name]]
▲ xo impress rings/commands.md
▲ xo impress rings/help.md
▲ xo impress rings/api-key.md
# Command history: without this Ring a node logs no history at all (hch-020)
▲ xo impress rings/command-history.md
# Relics: every help topic with its commands in one page (```thing blocks)
▲ xo impress --dir relics --glob *.md --ring help
```
