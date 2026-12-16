---
Name: seed-segment-hexcube-die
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

# seed-segment-hexcube-die

Reseeds the `hexcube-die` segment and its 11 real gap(s) — a
Spiral Thing extracted as a runnable artifact, same discipline as
`seed-genesis-crowns.md`: impress it, ignite it, the segment comes back
for real on any instance, not just as a data dump.

Source: hexlet, segment `861b731d-1c33-4f4f-93c0-2ef1ced826d1`.

```portal
▲ segment new hexcube-die hexcube-die
▲ segment gap add hexcube-die hc-001 specification 1 HexCube as recursive Die. The HexCube die on the slab is a cube. Enter or Smash reveals a 3x3 grid of child cubes at the next NavigationLevel. The state dimension selects which z-plane of the 3x3x3 you see. No database query needed. The recursive equation generates the children from position math alone.
▲ segment gap add hexcube-die hc-002 specification 1 Level color and identity. Each recursion level has a fixed color and name from NavigationLevel: Array=white, HexCube=purple, Cube=green, Cluster=orange, Set=red, Node=blue. When you enter a cube the 9 children render in the next levels color. Visual descent through the spectrum. Path glyphs in 3D world match TUI.
▲ segment gap add hexcube-die hc-003 implementation 150 Slab cube generation. On enter, clear slab and spawn 9 cube dice in a 3x3 grid layout matching TernaryPosition coordinates. Each cube knows its position and level. Physics applies. State selector (sealed/active/potential) switches which 3x3 z-plane is visible. Bridge existing NavigationState from TUI to web vessel.
▲ segment gap add hexcube-die hc-004 implementation 100 Recursive descent and ascent. Enter a child cube to descend one level. Slab clears, 9 new cubes appear at the child level with child colors. Back navigation ascends one level, restoring parent 3x3. Path breadcrumb renders in 3D space as glyph trail. At Node level the cube is terminal and contains its rune value.
▲ segment gap add hexcube-die hc-005 implementation 80 State plane selector. The state dimension is the z-axis of the 3x3x3. Sealed, Active, Potential are the three planes. A control or gesture switches which plane is visible on the slab. The 9 cubes rearrange or swap to show the selected planes 3x3. State glyph updates in path breadcrumb.
▲ segment gap add hexcube-die hc-006 integration 50 Sync TUI and Web Vessel navigation. When you navigate the HexCube in the TUI via go/up/nav commands, the web vessel reflects the same position. When you enter a cube on the slab, the TUI NavigationState updates. Bidirectional sync via WebSocket or WorldEvent SSE broadcast.
▲ segment gap add hexcube-die hd-001 implementation 20 Define 7-face depth mapping — face 0=array, 1=hc, 2=cube, 3=cluster, 4=set, 5=node, 6=element. Pentagonal prism geometry (5 rect + 2 pentagon faces) or custom heptahedron.
▲ segment gap add hexcube-die hd-002 implementation 20 Build 7-face die geometry in THREE.js — pentagonal prism, each face labeled with its depth tier name and color-coded by HC level color
▲ segment gap add hexcube-die hd-003 implementation 20 Roll mechanics — Space or swipe rolls die; physics-settle to landed face; landed face index = target depth level; visual bounce + settle animation
▲ segment gap add hexcube-die hd-004 implementation 20 Navigation integration — settled face depth triggers HexCube depth change, filters visible Things, updates HexCube world state
▲ segment gap add hexcube-die hd-005 implementation 20 Command — ▲ hexcube die [roll|depth <0-6>|reset]. Die lives in HexCube world HUD, compact display matching HC color scheme
```
