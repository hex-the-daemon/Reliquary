---
Name: seed-segment-runeboard-path-unification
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

# seed-segment-runeboard-path-unification

Reseeds the `runeboard-path-unification` segment and its 5 real gap(s) — a
Spiral Thing extracted as a runnable artifact, same discipline as
`seed-genesis-crowns.md`: impress it, ignite it, the segment comes back
for real on any instance, not just as a data dump.

Source: hexlet, segment `7bf0f234-f218-429d-bd58-44465a2bacd2`.

```portal
▲ segment new runeboard-path-unification runeboard-path-unification
▲ segment gap add runeboard-path-unification rpu-001 specification 80 Shared path state model: define the path as ❴ glyphs: [g0..g6], depth: N ❵, with mutators step_down(glyph), step_up(), seek(address). Both renderers subscribe via the same observable. Specify where the model lives (JS module + Rust mirror for daemon-side resolution). --- **Day 00351 closing note:** Superseded by the existing `NavigationState` primitive in `src/ui/mod.rs` (Rust-side, 3×3 balanced-ternary recursive). Plus the in-flight extension at `src/ui/hexcube-path-segments.fid.md` (per-segment state, run-length-encoded glyph serialization). rpu-002/003/004/005 remain valid — they bind the *vessel* sides (3D world + web feed/tab) to that already-canonical Rust primitive.
▲ segment gap add runeboard-path-unification rpu-002 implementation 80 3D renderer binding: the ThreeJS world subscribes to path changes and drives camera + visible geometry from the current address. Walking down a level animates the camera into the new container; walking up zooms back out.
▲ segment gap add runeboard-path-unification rpu-003 implementation 80 Web feed/tab binding: the web being page subscribes to the same path observable and re-resolves which Things to render in the feed/tabs accordingly. The tab strip mirrors the path level.
▲ segment gap add runeboard-path-unification rpu-004 implementation 80 Ring → depth mapping: derive the canonical depth of any Thing from its citrine.level field or by walking diamond.ring up to the root. Cache the resolved depth on the Thing once resolved so repeat lookups are cheap.
▲ segment gap add runeboard-path-unification rpu-005 integration 80 Bidirectional sync: clicking in the 3D world publishes a path mutation that the web view observes (and vice versa). Test with two clients side-by-side — interaction in one moves the other's view.
```
