---
Name: seed-segment-material-flower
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

# seed-segment-material-flower

Reseeds the `material-flower` segment and its 7 real gap(s) — a
Spiral Thing extracted as a runnable artifact, same discipline as
`seed-genesis-crowns.md`: impress it, ignite it, the segment comes back
for real on any instance, not just as a data dump.

Source: hexlet, segment `41fc1337-d097-4a82-be3b-334a0ac6d9ed`.

```portal
▲ segment new material-flower material-flower
▲ segment gap add material-flower mf-api implementation 30 "Material API endpoint — /api/material/:id returns PBR properties in vessel-neutral format. Any vessel (Web, Unreal, Blender) can request a Material Thing and get texture URLs, numeric PBR params, classification. The stem that feeds all petals."
▲ segment gap add material-flower mf-blender integration 40 "Blender as Forge Vessel. Export pipeline from Blender to Portal: glTF export with HEXCRAFT metadata (gem values as custom properties, obsidian links as node hierarchy). Blender addon or convention that maps Portal gem structure to Blender material/object properties."
▲ segment gap add material-flower mf-center specification 15 "Define sapphire=material as a Thing type. Gem structure: pearl.body holds PBR description, topaz holds numeric properties (roughness, metallic, ior), ruby holds classification (organic, mineral, fabric, metal). The shared center of the flower — surface law that all vessels can read."
▲ segment gap add material-flower mf-gltf implementation 30 "glTF as Thing Vessel package. Import .glb/.gltf via impress, decompose into Things: meshes become sapphire=object, materials become sapphire=material, scene graph maps to obsidian chains. glTF is the 3D transport — how a body travels between vessels."
▲ segment gap add material-flower mf-sbsar implementation 30 "SBSAR as Material Thing body. Import .sbsar files via impress, store as sapphire=material with citrine.format=sbsar. Parameter map stored in topaz (roughness_range, color_space, etc). SBSAR is the procedural material body — the law of a surface in portable form."
▲ segment gap add material-flower mf-unreal integration 40 "Unreal as World Vessel. Material Things manifest as Unreal material instances. Object Things manifest as actors with material assignments. Portal API serves material data, Unreal Vessel consumes it. Same Things, heavyweight renderer. The incarnation chamber."
▲ segment gap add material-flower mf-web implementation 30 "Web Vessel material rendering. Material Things drive Three.js MeshStandardMaterial properties. topaz.roughness, topaz.metallic, ruby.color map to PBR params. Cosmostack dice faces already render materials — bridge to Material Thing gem values instead of hardcoded colors."
```
