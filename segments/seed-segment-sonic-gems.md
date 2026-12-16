---
Name: seed-segment-sonic-gems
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

# seed-segment-sonic-gems

Reseeds the `sonic-gems` segment and its 8 real gap(s) — a
Spiral Thing extracted as a runnable artifact, same discipline as
`seed-genesis-crowns.md`: impress it, ignite it, the segment comes back
for real on any instance, not just as a data dump.

Source: hexlet, segment `f7f8432c-9516-49b4-8b73-c6a7ab81b547`.

```portal
▲ segment new sonic-gems sonic-gems
▲ segment gap add sonic-gems sg-001 specification 1 Gem frequency mapping. Define the canonical mapping of each gem to a sonic role. Obsidian=sub-bass drone (30-80Hz), Citrine=low grounding (80-200Hz), Emerald=rhythmic pulse (200-400Hz), Onyx=voice range (400-800Hz), Sapphire=bell character (800-1600Hz), Pearl=high shimmer (1600-3200Hz), Ruby=filter, Topaz=amplitude, Amethyst=spatial.
▲ segment gap add sonic-gems sg-002 specification 1 Thing tonal signature. Each Thing gets a deterministic sound from its data. Content hash seeds a PeriodicWave for unique timbre. Topaz numeric values map to harmonic intervals. Ruby classification shapes the envelope. Same Thing always sounds the same. Change a gem value, the sound changes.
▲ segment gap add sonic-gems sg-003 implementation 150 Web Audio synthesis engine chip. Raw Web Audio API, no dependencies. OscillatorNode per gem, GainNode envelopes, BiquadFilterNode for Ruby color. AudioWorklet for custom timbres from content hash. User interaction gate on world entry. Roughly 100-300 lines as init-sonics chip.
▲ segment gap add sonic-gems sg-004 implementation 100 Thing hover and select tones. On Thing hover or die face select, generate a tone from that Things gem values. Sapphire determines waveform type, topaz sets harmonics, ruby classifies envelope shape. Short tonal pips for UI feedback. Spatial audio via Three.js PositionalAudio for 3D placement.
▲ segment gap add sonic-gems sg-005 implementation 80 Ambient world drone. The current worlds Thing composition generates a slowly evolving ambient texture. Different worlds sound different because they contain different Things. Detuned oscillator stacks, filtered noise, slow LFO modulation from aggregate gem statistics.
▲ segment gap add sonic-gems sg-006 implementation 50 Elemental command feedback. Forge commands sound different from query commands because the elemental classification drives synthesis parameters. Fire element gets brighter harmonics, Earth gets deep resonance, Air gets shimmer. The command itself has a voice derived from its element.
▲ segment gap add sonic-gems sg-007 documentation 1 MetaSounds parity spec. Document how the Web Audio synthesis recipes map to Unreal Engine MetaSounds node graphs. Same data drives both renderers. OscillatorNode maps to MetaSounds Oscillator. GainNode maps to Envelope. BiquadFilter maps to One-Pole Filter. The recipe is vessel-neutral, the renderer is swappable.
▲ segment gap add sonic-gems sg-008 integration 60 SpectraGlyph sonic integration. Bridge sonic-gems to SpectraGlyph. Each gem wisp plays its frequency band tone. AudioReactor energy modulates amplitude. The 3x3 gem array becomes an audible chord. Musical chairs shuffles create melodic movement as gems swap seats and their tones shift spatially.
```
