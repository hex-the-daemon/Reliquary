---
Name: seed-segment-wisp-cards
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

# seed-segment-wisp-cards

Reseeds the `wisp-cards` segment and its 5 real gap(s) — a
Spiral Thing extracted as a runnable artifact, same discipline as
`seed-genesis-crowns.md`: impress it, ignite it, the segment comes back
for real on any instance, not just as a data dump.

Source: hexlet, segment `445928d9-a1b0-410e-95c9-541cb923b099`.

```portal
▲ segment new wisp-cards wisp-cards
▲ segment gap add wisp-cards card-collapse implementation 1 Collapse reversal: card fades toward wisp corner anchor, geometry shrinks toward wisp. Once dissolved wisp lifts off and flies back to face along reverse flight path. On arrival wisp fades to dormant. Triggered by clicking elsewhere, Escape, or same face toggle.
▲ segment gap add wisp-cards card-conjure implementation 1 Wisp reaches target position along face normal offset, conjures holographic card. Card is PlaneGeometry with transparent glowing material, fades in from wisp outward. Wisp settles to top-left corner as handle anchor. Content via CanvasTexture from Thing pearl data. Card soft-billboards toward camera.
▲ segment gap add wisp-cards child-die-form specification 1 When face links to child die via obsidian.cube, wisp conjures a mini polyhedron instead of flat card. Same emerge flight, destination expands into interactive child die whose faces can recursively spawn their own wisps. Wisp anchors at a vertex of the child die.
▲ segment gap add wisp-cards dormant-wisp specification 1 Each die face spawns a dormant wisp stored in piece.faceWisps[faceIdx]. Dormant state is invisible, position locked to face center at z-offset just above surface. Wisp object reuses existing core+shell+light structure from createFaceWisp. Pool limit: one wisp per face, created on piece load, disposed on piece unload.
▲ segment gap add wisp-cards wisp-emerge implementation 1 On face click the dormant wisp transitions to emerging state. Wisp becomes visible, rises from face surface along face normal vector. Uses existing flight path system with normal as departure direction. Duration 400ms ease-out. Twinkle intensifies during emergence.
```
