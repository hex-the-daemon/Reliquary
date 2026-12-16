---
Name: seed-segment-chip-atomization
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

# seed-segment-chip-atomization

Reseeds the `chip-atomization` segment and its 21 real gap(s) — a
Spiral Thing extracted as a runnable artifact, same discipline as
`seed-genesis-crowns.md`: impress it, ignite it, the segment comes back
for real on any instance, not just as a data dump.

Source: hexlet, segment `57e3480f-db68-4137-aec1-9ced66b3b70f`.

```portal
▲ segment new chip-atomization chip-atomization
▲ segment gap add chip-atomization ca-001 specification 15 Establish sub-chip namespace pattern — window.X shared namespace, load_order conventions (10–200), no init side-effects until deps ready, export contract spec
▲ segment gap add chip-atomization ca-002 specification 15 Create cosmostack and dice sub-chip ring Things in DB — citrine.world, load_order, amulet visibility. Verify /api/worlds/:world/chips returns ordered manifest
▲ segment gap add chip-atomization ca-003 implementation 30 Extract cs-geometry — platonic solid generation, face/vertex/index buffer math. Exports to window.CS.geometry. No Three.js scene deps
▲ segment gap add chip-atomization ca-004 implementation 30 Extract cs-materials — MeshPhysicalMaterial configs, gem color palettes, surface presets. Exports to window.CS.materials. Depends on cs-geometry load_order
▲ segment gap add chip-atomization ca-005 implementation 30 Extract cs-lighting — directional lights, ambient, environment map, bloom/post-processing pass config. Exports to window.CS.lighting
▲ segment gap add chip-atomization ca-006 implementation 30 Extract cs-physics — gravity, bounce, collision detection, face-alignment torque+dashpot, settle detection, slerp snap. Exports to window.CS.physics
▲ segment gap add chip-atomization ca-007 implementation 30 Extract cs-layers — Cosmostack layer config (disc Y positions, radius, compressed/expanded modes), layer manager, Cosmostack config Thing reader. Exports to window.CS.layers
▲ segment gap add chip-atomization ca-008 implementation 30 Extract cs-dice — die spawning, today-die hover/antigravity, grimoire-die slab physics, pop-spin via rotateOnWorldAxis, face-snap slerp. Needs _solidData. Exports to window.CS.dice
▲ segment gap add chip-atomization ca-009 implementation 30 Extract cs-ui — HUD overlays, layer panels, DOM management, counter display, pulse display. Exports to window.CS.ui. No physics/scene deps at init
▲ segment gap add chip-atomization ca-010 implementation 30 CS.state + CS.bus event bus — shared state mirror + lightweight pub/sub for cosmostack orchestrator
▲ segment gap add chip-atomization ca-011 implementation 30 Extract cs-scene — scene orchestrator: Three.js scene/camera/renderer init, animation loop with dt, wires CS.* modules together. This is the last to load (highest load_order)
▲ segment gap add chip-atomization ca-012 implementation 30 Extract dc-scene — decks world scene: concentric platonic solid rings, orbit controls, Three.js setup, animation loop. Exports to window.DC.scene
▲ segment gap add chip-atomization ca-013 implementation 30 Extract dc-physics — decks orbit mechanics, solid hover/spin, ring rotation, click-to-select collision. Exports to window.DC.physics
▲ segment gap add chip-atomization ca-014 implementation 30 Extract dc-cards — card list panel, face content render, card selection, DOM management for decks world. Exports to window.DC.cards
▲ segment gap add chip-atomization ca-015 implementation 30 Extract dc-state — deck/card API calls (/api/decks, /api/decks/:id/cards), state machine, WorldCommand handler, selection state. Exports to window.DC.state
▲ segment gap add chip-atomization ca-016 implementation 20 Verify both worlds post-decomposition — chips load in order, no console errors, physics work (dice settle, face-snap), state updates propagate, decks scene navigable
▲ segment gap add chip-atomization ca-017 implementation 30 Retire monolith chips — remove init-cosmostack and init-dice from manifests, mark ruby.status=retired, archive pearl.body to cold storage
▲ segment gap add chip-atomization ca-018 implementation 30 ca-018
▲ segment gap add chip-atomization dev-chip-diagnostics specification 15 Each chip row in the DEV panel should show: (1) build ID — a hash or timestamp of when the chip body was last updated in the DB, so you can tell if a stale version is running; (2) mount target — the parent element the chip appended/mounted into (e.g. body, #runeboard, #world-shell). This is high priority: when a chip loads but produces no visible output, DEV panel should surface immediately why. Without this, debugging requires network tab + DOM inspection.
▲ segment gap add chip-atomization feed-decompose specification 200 "Decompose the feed into sub-chips. Today the Thing Boxes (.bp-item cards) are rendered by being-profile.js / thing-feed-shared.js into #world/.being-profile (confirmed not separate chips); the box chrome+sizes live in the feed-chrome.css chip and the shared feed JS chip. Atomize: box-renderer, ring-tab/feed-shell, card-scale logic, each self-registering via data-chip so the 2D x-ray highlights them distinctly instead of one big #world region. Pairs with rb2-decompose."
▲ segment gap add chip-atomization rb2-decompose specification 220 "Decompose the runeboard_II.js monolith (~293KB, one chip = init-runeboard_II) into sub-chips: keyboard/glyph-keys, wand layer, mylar pane + per-subject views, the THREE world-totem/3D scenes, the head bar/pill. Today the keys, wands, and 3D scenes are all DOM rendered inside #rb2 by this one chip (confirmed not separate chips). Atomize so each is independently forgeable + x-ray-highlightable via data-chip self-registration (see init-runeboard_II data-chip stamp, Day 383)."
```
