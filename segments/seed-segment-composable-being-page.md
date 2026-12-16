---
Name: seed-segment-composable-being-page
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

# seed-segment-composable-being-page

Reseeds the `composable-being-page` segment and its 3 real gap(s) — a
Spiral Thing extracted as a runnable artifact, same discipline as
`seed-genesis-crowns.md`: impress it, ignite it, the segment comes back
for real on any instance, not just as a data dump.

Source: hexlet, segment `1ef648ea-9453-41ea-862d-8b808cd8c4fb`.

```portal
▲ segment new composable-being-page composable-being-page
▲ segment gap add composable-being-page bp-domain-derive implementation 40 "Some web-vessel API/link calls hardcode the hexcraft.dev TLD instead of deriving from the request host — so on hexperiment.dev (or any other domain) they mis-point. Confirmed Day 383: bp-anchor.js:36 builds 'https://'+being+'.hexcraft.dev', bp-anchor.js:73 defaults host to 'https://hexcraft.dev', page-meta.js:36 special-cases hexcraft.dev for cross-origin fetch. Derive the base domain from location.host (strip the being subdomain) or a server-injected window var instead of the literal. DEFERRED until after the LMNL Phase 2 (3D x-ray) per Hex."
▲ segment gap add composable-being-page composable-being-page specification 600 # composable-being-page — planning gap ## Premise The Being page is a composition of Things. Not a template that fetches data — Things that fetch each other. Hero, feed title, tab bar, layout — every visible element has a document_id and a sapphire shape. ## Slot taxonomy (initial draft) - `sapphire=being-page-hero` — top section. Renders avatar, handle, bio. One per page. - `sapphire=being-page-feed-title` — heading above the Things feed ("Things", "Posts", whatever owner picks). One per page. - `sapphire=being-page-tab-bar` — Ring-tab strip. Already half-Thing via window.BEING_RINGS; lift fully into a Thing. - `sapphire=being-page-layout` — declares which slots exist + their order. The host reads this to lay out. - `sapphire=theme` — token map (colors, fonts, spacing). Optional; layered on top of any layout. Each slot Thing carries its own gem_values shape (e.g. hero gets pearl.bio, citrine.avatar_path; feed-title gets pearl.title + ruby.icon). ## Three modes - **free space** — owner has zero slot-Things. Page renders an empty canvas + drop-target affordance. Authoring lives elsewhere; the page just hosts. - **tailored** — owner inherits a stock layout (preset Thing) and overrides individual slots by creating their own Thing for that slot (matched by ring + sapphire). - **themed** — owner picks a theme Thing; layout stays, tokens swap. Themes are just Things, so they federate. ## Rendering contract The Rust serve_being_page handler becomes a slot resolver: 1. Load layout Thing for being (fall back to global default). 2. For each declared slot, resolve the Thing for that slot: - owner override (matching ring + sapphire), then - layout-bundled default, then - global default. 3. Inject resolved Thing IDs into the page as `window.BEING_PAGE_SLOTS`. 4. Emit one client-side wisp/renderer per sapphire shape; chips render their slot Things. No per-slot HTML in Rust. The handler stops growing as we add slots — chips do the visual work. ## Migration path - Today: hero+feed+tab-bar are inline strings inside being-profile chip. - Next: extract each into a chip-per-slot, fed by a slot Thing. - Then: the layout Thing lists them; serve_being_page just resolves and emits. ## Open questions - Do slot Things live under the Being's being_id, or are layout/theme Things owned by the system with overrides per-Being? (Probably: defaults are system-owned; overrides are Being-owned with diamond.overrides pointing at the default.) - Where do layout edits happen — runeboard? A wisp? A new ▲ command? - Visibility: should owner be able to make a slot private (visible to authenticated viewers only)? Re-uses amethyst.visibility on the slot Thing. ## Out of scope this gap - Implementing the chips per slot. - Theming token grammar (separate gap). - Drag-and-drop authoring UX.
▲ segment gap add composable-being-page vendor-assets-config implementation 50 "Decouple external CDN/vendor URLs from code. three.js r128, xterm 5.3.0 (+fit/web-links addons), @phosphor-icons 2.1.1, animejs 3.2.2, @floating-ui dom/core, typekit emk4feu — pinned versions copy-pasted across all 5 served page templates (at_routes.rs being/world-feed/pulse-day/thing/sg + oauth). Move to a single vendor-assets config Thing (or config chip) so a version bump / self-host is one edit, not 5+. Same 'edit in one place' win as the color sweep. Day 384 survey: ~9 distinct vendor URLs × 5 templates."
```
