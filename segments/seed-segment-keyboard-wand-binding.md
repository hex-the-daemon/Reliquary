---
Name: seed-segment-keyboard-wand-binding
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

# seed-segment-keyboard-wand-binding

Reseeds the `keyboard-wand-binding` segment and its 4 real gap(s) — a
Spiral Thing extracted as a runnable artifact, same discipline as
`seed-genesis-crowns.md`: impress it, ignite it, the segment comes back
for real on any instance, not just as a data dump.

Source: hexlet, segment `43a92234-59d1-40f0-9678-687f27feab64`.

```portal
▲ segment new keyboard-wand-binding keyboard-wand-binding
▲ segment gap add keyboard-wand-binding forge-keydown-dispatch implementation 1 "Add an NSEvent local keyDown monitor to Forge (RuneboardII.swift/Wands.swift) resolving the same shared layout Thing to (wandIdx,row,col), looking up the currently-visible wandOrder slot content, and calling insertGlyph — matching web keydown-dispatch behavior. Forge currently has zero keyboard-event handling at all (tap/click only)."
▲ segment gap add keyboard-wand-binding forge-multikey-focus-fix implementation 1 "Fixed: insertGlyph forced cmdFocused=true on every call, so only the FIRST physical keypress ever dispatched per session before falling through to plain typing. Added focusAfter param + a keyboard mode toggle (wand slots show literal chars). Verified live for the multi-key fix; the toggle button itself was never click-tested this session (persistent tiny-target issue) - worth a manual pass."
▲ segment gap add keyboard-wand-binding shared-layout-thing specification 1 "Author one Portal Thing (sapphire=layout or similar) carrying the 5-wand physical keyboard skeleton: wands 0-2 = existing 27 QWERTY/ASDF/ZXCV letters (3x3 each, non-overlapping), wand 3 = number row 1-9 (already a natural 3x3), wand 4 = numpad digit block 7-8-9/4-5-6/1-2-3 (also a natural 3x3). Both web (runeboard_II.js KEY_ROWS) and Forge read this instead of web hardcoding it alone."
▲ segment gap add keyboard-wand-binding web-keydown-dispatch implementation 1 "Add a real physical keydown listener to runeboard_II.js (separate from the Escape/Enter composer listener) that resolves e.key against the shared layout Thing to (wandIdx,row,col), looks up whichever wand-content currently occupies that slot via existing wandFaceName/wandLayers state, and fires the SAME action a click on that key would (factor a shared fireKey fn out of the existing click handler, do not duplicate dispatch logic)."
```
