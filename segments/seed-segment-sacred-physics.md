---
Name: seed-segment-sacred-physics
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

# seed-segment-sacred-physics

Reseeds the `sacred-physics` segment and its 8 real gap(s) — a
Spiral Thing extracted as a runnable artifact, same discipline as
`seed-genesis-crowns.md`: impress it, ignite it, the segment comes back
for real on any instance, not just as a data dump.

Source: hexlet, segment `feda284a-0542-468a-bd45-74508ebffa22`.

```portal
▲ segment new sacred-physics sacred-physics
▲ segment gap add sacred-physics aura-box-colliders implementation 50 Static box colliders from aura box bounds — walls floor ceiling for Thing Box roll containment
▲ segment gap add sacred-physics byte-weight-to-inertia impl 60 Bridge digital-mass FID byte_weight into physics inertia. A Thing with 50KB of content should feel heavier to roll than a 2KB stub. Compute moment of inertia from byte_weight scaled by a tuning constant. The Slab surface friction interacts with mass so heavy dice skid further.
▲ segment gap add sacred-physics constants-as-things spec 80 Physical simulation constants (gravity, friction, restitution, bounce, angular damping, linear damping) stored as Things with gem values. Each constant has onyx name, ruby with numeric value and unit, topaz with range bounds. Worlds query these at boot. A gravity Thing means every die in every world falls the same way. Override per-world via emerald.
▲ segment gap add sacred-physics material-surfaces spec 50 Define surface materials as Things: The Slab (wood, felt, glass, stone) each with friction coefficient, restitution, and sound profile. Thing Box interior walls get a material. Free space has no surface friction. Material Things are queryable so any world can use them.
▲ segment gap add sacred-physics rapier-wasm-init implementation 100 Integrate Rapier3D WASM — async init, convex hull bodies for all 5 Platonic solids
▲ segment gap add sacred-physics rapier3d-integration impl 200 Integrate rapier3d crate into Portal Rust build. Expose physics stepping via API endpoint so Three.js worlds can delegate rigid body simulation to the server, or compile rapier3d to WASM and run client-side. Convex hull collision for Platonic solids, contact points for face-landing, friction cones for surface materials.
▲ segment gap add sacred-physics sp-001 implementation 30 Land anime.js as the Portal motion foundation. Load via CDN script tag in init-shell (same pattern as floating-ui / three.js / xterm). Use for input-modal drain/refill physics (runeboard-leads, modal-trails by 80-120ms), cycle notches (world-render-recipes), die rolls (die-wisp-convergence), subuglass time-bar scrub, spectraglyph motion. Stop reaching for setTimeout / raw CSS transitions for choreographed motion.
▲ segment gap add sacred-physics terminal-hinge-ontology spec 40 Map the terminal-hinge-face-lore scroll into computable structure. Terminals as connection points on face edges that seek other terminals. Hinges as transformation membranes with dihedral angle and fold resistance. Edges as boundary regions, not lines. Faces as outward relational surfaces. Each element type becomes a queryable Thing property.
```
