---
Name: seed-segment-mesh-sapphire-collapse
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

# seed-segment-mesh-sapphire-collapse

Reseeds the `mesh-sapphire-collapse` segment and its 1 real gap(s) — a
Spiral Thing extracted as a runnable artifact, same discipline as
`seed-genesis-crowns.md`: impress it, ignite it, the segment comes back
for real on any instance, not just as a data dump.

**Merged from 2 duplicate segment Things on hexlet** (same real-duplication bug already seen on `init-runeboard`/`init-state`/`gateway-shell` this session) — gaps unioned by gap_id, not silently dropped.

Source: hexlet, segment `2a58faea-b8f2-4e37-87b5-bd0eab68e5da`, `8dd0de97-fb47-480c-aaa8-c14b19784518`.

```portal
▲ segment new mesh-sapphire-collapse mesh-sapphire-collapse
▲ segment gap add mesh-sapphire-collapse mesh-sapphire-collapse specification 1 # mesh-sapphire-collapse — planning gap ## Surface The mesh domain currently lives under five sapphire labels with overlapping concerns: | sapphire | rows | concern | |--------------|-----:|------------------------------------------------------| | nginx-route | 7 | nginx-side route definitions | | node-boot | 5 | node bring-up / startup ordering | | node-index | 4 | node registry / address-of lookup | | dev-router | 1 | dev-only routing override | | mesh | 1 | meta — already pearled as ABSORBED by tunnel-edge | The mesh row already declares absorption into tunnel-edge, but that absorption was never followed through: the four sibling labels were not re-sapphired, and downstream consumers still index against the scattered names. ## Premise A sapphire is a *contract shape* — a promise about what gem_values will be present and what they mean. Five labels for one concern means five contracts where there should be one (or, where genuinely distinct, a small set with crisp boundaries). The mesh layer needs the same treatment tunnel-edge got: a canonical sapphire (or two) and a documented absorption path for the rest. ## Decisions to make in this gap 1. **Canonical sapphire(s) for the mesh layer.** Candidates: tunnel-edge (already exists, already absorbing mesh), or a sibling like mesh-node. Decide whether route, boot, and index concerns collapse to one shape or remain three under a shared mesh-* prefix. 2. **Per-label disposition.** - nginx-route (7) — config artefact, may belong as tunnel-edge rows with citrine.role=nginx, or stay distinct as nginx-route. - node-boot (5) — lifecycle event vs. config; probably distinct from routing. - node-index (4) — registry lookup; could fold into tunnel-edge if probes already cover it. - dev-router (1) — single row, almost certainly a stale variant of nginx-route. - mesh (1) — the absorption marker stays, as canon for "this concept now lives at tunnel-edge". 3. **Migration mechanism.** In-place rewrite of gem_values.sapphire? Or new rows + absorption pearls on the old ones (the mesh row's pattern)? The latter preserves history; the former keeps queries clean. 4. **Index shape.** idx_things_realm is a btree on gem_values->>sapphire. Whatever canon emerges should be the value the index targets. ## Out of scope this gap - Implementing the rewrite/absorption (separate gap once the canon is decided). - Touching tunnel-edge itself — its shape is the reference, not the subject. - Any change to mesh behavior, probe protocol, or node lifecycle. ## Open questions - Does tunnel-edge already cover route + boot + index, or only edge/topology? If only edge, the canon is a small family (tunnel-edge, mesh-node, mesh-route) rather than a single label. - Are any of the five labels referenced by name in chip code or queries that would break on rewrite? Grep before deciding. - Should the absorption pearls (ABSORBED by X) become a structured field (e.g. diamond.absorbed_by) instead of free-text in pearl? Out of scope here, but worth a follow-up gap.
```
