---
Name: seed-segment-cinematic-camera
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

# seed-segment-cinematic-camera

Reseeds the `cinematic-camera` segment and its 7 real gap(s) — a
Spiral Thing extracted as a runnable artifact, same discipline as
`seed-genesis-crowns.md`: impress it, ignite it, the segment comes back
for real on any instance, not just as a data dump.

Source: hexlet, segment `b263a340-585e-43bd-ac76-03ee31c72828`.

```portal
▲ segment new cinematic-camera cinematic-camera
▲ segment gap add cinematic-camera cc-001 specification 50 BokehPass pipeline — wire EffectComposer + RenderPass + BokehPass into cosmostack render loop
▲ segment gap add cinematic-camera cc-002 implementation 80 Per-region focus distance — each WORLD_REGIONS entry gets focus param from camera-to-target distance
▲ segment gap add cinematic-camera cc-003 implementation 40 FOV animation — flyToRegion lerps camera.fov + updateProjectionMatrix per region
▲ segment gap add cinematic-camera cc-004 implementation 60 DOF transition — animate focus/aperture/maxblur during flyToRegion for cinematic rack-focus
▲ segment gap add cinematic-camera cc-005 implementation 50 Scroll-to-FOV zoom — replace OrbitControls dolly with FOV zoom, preserve DOF focus plane
▲ segment gap add cinematic-camera cc-006 integration 20 CDN deps — add EffectComposer, RenderPass, BokehPass, BokehShader to init-shell script tags
▲ segment gap add cinematic-camera cc-007 integration 30 Config Thing — DOF defaults in cosmostack config (aperture, maxblur, per-region focus/fov overrides)
```
