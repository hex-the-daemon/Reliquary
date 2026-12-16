---
Name: seed-segment-die-wisp-convergence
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

# seed-segment-die-wisp-convergence

Reseeds the `die-wisp-convergence` segment and its 9 real gap(s) — a
Spiral Thing extracted as a runnable artifact, same discipline as
`seed-genesis-crowns.md`: impress it, ignite it, the segment comes back
for real on any instance, not just as a data dump.

Source: hexlet, segment `05ded9d6-e577-4412-bcb7-574f8f5959d8`.

```portal
▲ segment new die-wisp-convergence die-wisp-convergence
▲ segment gap add die-wisp-convergence dwc-001 specification 1 Wisp-Die unified model. Define that a Wisp IS a Die at a different visual register. Core+shell wisp architecture maps to Platonic solid die. Wisp particles become face indicators. The Wisp class and die piece share a common interface for enter, smash, roll, and face selection.
▲ segment gap add die-wisp-convergence dwc-002 specification 1 Head Wisp as Die. Head Wisp currently shows a contextual menu. Replace with a Die whose faces ARE the menu options. Each face is an action or navigation target. Clicking a face triggers what the menu item would have done. The contextual menu becomes unnecessary geometry.
▲ segment gap add die-wisp-convergence dwc-003 specification 1 Gem Wisps as Die. SpectraGlyph gem wisps already have Platonic shell geometry and enter/smash stubs. Bridge to full Die behavior: each gem wisp is a Die whose faces are contextual views into that gem domain across all Things. Entering a gem wisp means entering that gems world.
▲ segment gap add die-wisp-convergence dwc-004 implementation 200 Unified Wisp-Die class. Refactor Wisp class and die piece creation to share a base. Both support face content, enter/smash, roll, physics, particles, dormant/active states. Visual register differs but interaction grammar is identical. Wisp is ambient glow with gimbal. Die is solid with slab physics.
▲ segment gap add die-wisp-convergence dwc-005 specification 40 "Nav/drill state: retire the bespoke in-memory /api/nav/state HashMap (server/mod.rs nav_state_registry, HexCube-only, lost on every restart). Back with a per-being sapphire=nav-state Thing, gem_values=❴subject: path❵, updated via the existing lineage-preserving PATCH /api/things/:id/gems. Generalizes HexCube nav.path so Grimoire/Pulse/Spiral share the same durable, queryable drill-state instead of each inventing their own."
▲ segment gap add die-wisp-convergence dwc-006 integration 100 Head Wisp migration. Replace current showWispMenu contextual menu with face-based Head Wisp Die. Map existing menu options to die faces. Test that all current navigation paths still work through the new face-based interface. Remove contextual menu code once face-based version is validated.
▲ segment gap add die-wisp-convergence dwc-007 specification 60 "Saturn/10k-days ring: subdivide the single 10000-day cycle-1/1 arc into 100 segments of 100-day pulses. Each segment fills past(solid)/current(growing lit edge)/future(dim glass) — same fill grammar as Spiral hydrateSpiralDice. First concrete Pulse chamber build; renders directly as arcs, no Slab/dice needed (100 segments legible at rest)."
▲ segment gap add die-wisp-convergence dwc-008 specification 45 "Moon ring: 339 total moon-cycle instances across the 10000-day journey — too dense for direct arc segments at the innermost (smallest-circumference) radius (~0.94 deg/segment). First real consumer of smash-to-Slab drilldown (kin dwc-006) once enter/smash is wired (kin dwc-004): render aggregated/coarse at rest, full 339 individual segments via enter. Radius encodes scale (outer=coarser per HexCube convention), not segment density — do not reorder rings to solve this."
▲ segment gap add die-wisp-convergence dwc-009 specification 8 "Grimoire overlayGrimoireRings BANDS=4 is a hardcoded recursion depth cap (arc() returns at depth>=BANDS) with no warning. Live ring tree under grimoire currently maxes at depth 3 (membrane subtree), so nothing is truncated today, but a 4th nested level anywhere would silently stop rendering with zero signal. Either raise the cap when the lazy dive-deeper mechanism (dwc-005/dwc-006) lands, or add a visible truncation indicator."
```
