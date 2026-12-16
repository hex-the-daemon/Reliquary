---
Name: calibration-runeboard-body
Kind: chip
Mark:
  category: init
  content_type: text/html
  injection_target: body
  is_active: true
  type: raw_html
Data:
  load_order: 500
Access:
  tags:
  - calibration
  - runeboard
  - test-page
  visibility: public
Link:
  amulet:
  - 0b67eea6-7b9d-4cfa-8dda-7e80a4332b30
---

# calibration-runeboard-body

The static wrapper body for `/init/runeboard` — the description text and
the chip `<script>` load sequence. Split out of `serve_runeboard_step`
(Rust) so this order/list is editable without a rebuild, the same
discipline as every other chip this session.

Deliberately NOT included here: `platform_style_defaults()`,
`platform_terminal_head_deps()`, `platform_terminal_body_deps()` — those
stay Rust-computed, since they're genuinely dynamic (live palette CSS
from real Swatch Things, versioned CDN URLs from `vendor_assets`), not
static content a chip should freeze.

```html
<h2>runeboard</h2>
<p>Direct chip chain — no gateway-shell, no /api/domains lookup. If this renders, the runeboard chain itself is sound and any failure elsewhere is domain-config, not the chips.</p>
<script src="/init/chips/state.js"></script>
<script src="/init/chips/runeboard-scaffold.js"></script>
<script src="/init/chips/runeboard-path-web.js"></script>
<script>
// Stubs for init-terminal.js -- init-runeboard.js not loaded (RB2 is sovereign).
window.renderHeaderSegments = window.renderHeaderSegments || function() {};
window.renderBothGrids = window.renderBothGrids || function() {};
</script>
<script src="/init/chips/terminal.js"></script>
<script src="https://cdnjs.cloudflare.com/ajax/libs/animejs/3.2.2/anime.min.js"></script>
<script src="https://cdnjs.cloudflare.com/ajax/libs/three.js/r128/three.min.js"></script>
<script src="/init/chips/runeboard_II.js"></script>
<script src="/init/chips/cosmoscale.js"></script>
```
