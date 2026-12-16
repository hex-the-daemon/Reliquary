---
Name: seed-segment-world-loading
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

# seed-segment-world-loading

Reseeds the `world-loading` segment and its 10 real gap(s) — a
Spiral Thing extracted as a runnable artifact, same discipline as
`seed-genesis-crowns.md`: impress it, ignite it, the segment comes back
for real on any instance, not just as a data dump.

Source: hexlet, segment `5845b573-53c6-468e-9dbd-d0265f900d46`.

```portal
▲ segment new world-loading world-loading
▲ segment gap add world-loading cbp-001 implementation 50 hex.hexperiment.dev/pulse-NNNNN renders with window.PULSE_THINGS = [] always empty. Things exist with counts shown elsewhere but server-side template is not populating Things into the pulse-day handler. Find serve_pulse_page or equivalent and wire Thing query.
▲ segment gap add world-loading wl-001 specification 1 Define world as a Thing — sapphire=world, what gems a world has (chip manifest, entry scene, layout config)
▲ segment gap add world-loading wl-002 specification 1 Map Cosmostack + Decks as first two world-Things — capture what makes each unique
▲ segment gap add world-loading wl-003 implementation 80 World registry — /api/worlds endpoint returns available worlds from DB
▲ segment gap add world-loading wl-004 implementation 60 World switching — /init/?world=<name> loads world-specific chip manifest
▲ segment gap add world-loading wl-005 implementation 100 ## Decks World — Spatial Card Browser Implemented Day 295 (wl-005). Decks world is a full standalone 3D scene. ### What was built **Chip**: `init-decks` (IDs: a0dec500-...-01 and ...-02) - citrine.world: ["decks"] · topaz.load_order: 150 - Fetches `/api/worlds/decks/state` (returns same data as dice state but world=decks) - Renders all 56 decks as floating platonic solids on a 5-col grid - Schlafli ❴p,q❵ assignment from deck pack algorithm (same as cosmostack dice) **Navigation** - Arrow keys / hjkl to move between decks - Click to select, double-click or Enter to open card browser overlay - Esc to deselect, Home to reset camera - WorldCommand: hexworld events for home/next/prev/select **Card browser**: fullscreen overlay showing all face cards in a grid when Enter is pressed **Rust changes** - resource_handlers.rs: removed redirect of ?world=decks → cosmostack - at_routes.rs: added "decks" to the "dice" match arm; world field now dynamic **Route**: /init/?world=decks **Chip manifest**: /api/worlds/decks/chips (7 chips) **World state**: /api/worlds/decks/state (56 visible decks)
▲ segment gap add world-loading wl-006 implementation 80 World state persistence — remember which world user was in, restore on reconnect
▲ segment gap add world-loading wl-007 integration 40 Cross-world navigation — command or gesture to switch between Cosmostack and Decks
▲ segment gap add world-loading wl-008 integration 60 Validate Cosmostack still works as world-1 under new architecture
▲ segment gap add world-loading wl-101 specification 60 Apex domain as Being-owned world: cocotrix.stream Trix, trix.hexcraft.dev Trix-in-lattice, hexcraft.dev Hex are all worlds with distinct nerve-domain chip rendering. APEX_BEINGS routing landed Day 342. Extend with per-domain theme, font, filter scope so each world projects the same Being differently. nerve-cocotrix as first concrete vessel beyond hexcraft/hexperiment.
```
