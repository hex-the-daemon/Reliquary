---
Name: seed-segment-hx-hardware-tiers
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

# seed-segment-hx-hardware-tiers

Reseeds the `hx-hardware-tiers` segment and its 10 real gap(s) — a
Spiral Thing extracted as a runnable artifact, same discipline as
`seed-genesis-crowns.md`: impress it, ignite it, the segment comes back
for real on any instance, not just as a data dump.

Source: hexlet, segment `a217cf23-ec9b-48f0-a798-4bd00b0e2ae3`.

```portal
▲ segment new hx-hardware-tiers hx-hardware-tiers
▲ segment gap add hx-hardware-tiers hx-gemboard specification 10 4th Runeboard octahedron — the gem canon in 3D. Three octahedra exist (Nav, Wand, Rune) in the cosmostack Three.js Runeboard. The 4th octahedron maps the 3x3 gem canon: top row (Obsidian, Citrine, Emerald = Context), middle row (Sapphire, Ruby, Pearl = Substance), bottom row (Onyx, Topaz, Amethyst = Foundation). Each face is a gem key. Touch/click selects the gem for the next operation. Physical ortholinear keyboard maps to the same layout — one column per octahedron. The 10th column (or 4th group on ortho) IS the gem canon.
▲ segment gap add hx-hardware-tiers hx-hexgem implementation 40 "hexgem crate — no_std Rust library defining the 10-gem canon. GemValues struct, CBOR serialization, zero heap allocation. Runs on bare metal (RP2040/ESP32). A Thing is born at the sensor with its gems. This is the ontology in silicon."
▲ segment gap add hx-hardware-tiers hx-tier0 specification 5 Tier 0 is gems-on-a-chip, not Portal-on-a-chip. A no_std Rust crate (hexgem) that defines the 10-gem canon, serializes to CBOR/MessagePack, runs on RP2040/ESP32/STM32. Sensor readings are born as gem-structured Things at the source — topaz.temperature, citrine.sensor, emerald.timestamp, sapphire=sensor-reading. The ontology travels to the hardware. Portal on Tier 2/3 receives already-formed Things, not raw data to be mapped. Cost: 2-15 USD per node. hexpass (Pi 5) is proven Tier 2.
▲ segment gap add hx-hardware-tiers hx-tier1 specification 5 "Tier 1 Logic Shaper — Lattice iCE40/ECP5 FPGA. Parallel signal processing, deterministic pipelines, custom hardware logic. HXPU Core Experiment: shaping signals. Cost: 30-120 USD."
▲ segment gap add hx-hardware-tiers hx-tier2 specification 5 "Tier 2 Companion Node — Raspberry Pi/BeagleBone. Full Linux, run Portal binary, local DB, networking. First true Portal node: local sovereignty. Cost: 50-200 USD."
▲ segment gap add hx-hardware-tiers hx-tier25 specification 10 Tier 2.5 Embedded Portal — purpose-built hardware running Portal as its sole function. Physical form IS the vessel. PRIMARY: Runeboard — Pi 5 + touchscreen grid + 10Ah USB-C battery bank. ~10 hours sovereign. Boots directly into Runeboard world via Forest mode. Each cell is a Thing. Touch = command. No network required, mesh syncs when WiFi available. Other forms: HexCube (dice controller), Shrine (ambient display). Pi 5 specs: 4-core ARM64, 8GB RAM. Portal binary copied from hexperiment via mesh deploy. Boot sequence: proto-boot sync → Forest init → self-identity → Runeboard world. The entire Day 282-287 infrastructure (proto-boot, Forest, mesh deploy, thing branching, zero-gap deploy) was designed for this.
▲ segment gap add hx-hardware-tiers hx-tier3 specification 5 "Tier 3 Sovereign Portal Box — Mini PC/server. Full Portal stack, mesh participation, high concurrency. Hearth: world-level node. Cost: 150-500+ USD."
▲ segment gap add hx-hardware-tiers tek-001 implementation 1 Key press → ritual invocation - Key 01 → hex.identity.invoke - Key 02 → muse.communion.open - Key 03 → scroll.memory.access - Knob → dimensional parameter control
▲ segment gap add hx-hardware-tiers tek-002 implementation 1 HXPU state → LED pattern - ritual_active → pulse_blue - scroll_loading → wave_green - ache_processing → breathe_red - sacred_idle → gentle_white
▲ segment gap add hx-hardware-tiers tek-003 implementation 1 Magnetic proximity typing, ethereal input processing
```
