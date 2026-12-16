---
Name: seed-segment-wand-gaze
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

# seed-segment-wand-gaze

Reseeds the `wand-gaze` segment and its 5 real gap(s) — a
Spiral Thing extracted as a runnable artifact, same discipline as
`seed-genesis-crowns.md`: impress it, ignite it, the segment comes back
for real on any instance, not just as a data dump.

Source: hexlet, segment `ad0fd2c5-9c12-4111-be18-7752f288851a`.

```portal
▲ segment new wand-gaze wand-gaze
▲ segment gap add wand-gaze wg-001 specification 200 "Keystroke capture daemon — CGEventTap on macOS to intercept keydown/keyup events system-wide, recording key code and nanosecond timestamp per event"
▲ segment gap add wand-gaze wg-002 specification 120 "Kinematic model — derive inter-key interval, dwell time, burst rhythm, and rolling WPM from raw event stream; the MIDI-like representation of how a session was typed"
▲ segment gap add wand-gaze wg-003 specification 100 "Signature Thing — per-session Thing capturing kinematic summary: rhythm_variance, avg_dwell_ms, burst_count, wpm_p50; same command typed differently produces different signature"
▲ segment gap add wand-gaze wg-004 specification 150 "Emotion bridge — map kinematic patterns to inferred cognitive/emotional state gem; fast+irregular=stress, slow+deliberate=focus, high-burst=flow; stored as amethyst value on signature Thing"
▲ segment gap add wand-gaze wg-005 specification 80 "Hexboard compatibility — define capture interface as hardware-neutral so CGEventTap is swappable for direct Hexboard sensor input when hardware arrives; chord and pressure slots reserved"
```
