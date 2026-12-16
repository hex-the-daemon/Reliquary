---
Name: "bp-glyph"
Kind: "chip"
Mark:
  type: "vanilla_js"
  category: "general"
  is_active: true
  content_type: "application/javascript"
Data:
  load_order: 200
Access:
  visibility: "public"
Link:
  crown: "a15e2131-cea3-41d4-abc2-113f9c7ab885"
  amulet:
    - "0b67eea6-7b9d-4cfa-8dda-7e80a4332b30"
  summoner: "forge"
Loc:
  world:
    - "all"
---

# bp-glyph

Floppy extracted from hexlet's live chip (30dab3b4-c388-4452-93ad-501cd9348783) on 2026-12-02 -- the exact body
hexlet serves at `/init/chips/bp-glyph.js`. Source title: Chip: init-bp-glyph

```javascript
// init-bp-glyph — decoupled glyph/avatar-icon chip.
// Hydrates any .bp-glyph[data-icon] element with a Phosphor icon (ph-fill ph-<icon>).
// Decoupled from being-profile.js — same pattern as bp-anchor: own styles,
// own hydration, callable on demand for elements injected after page load.
(function () {
  if (!document.getElementById('bp-glyph-style')) {
    var style = document.createElement('style');
    style.id = 'bp-glyph-style';
    style.textContent = ':is(#being-profile, .bp-scope) .bp-glyph{font-size:3rem;margin-bottom:0.5rem;}';
    document.head.appendChild(style);
  }

  function render(el) {
    var icon = el.getAttribute('data-icon') || 'user-circle';
    el.innerHTML = '<i class="ph-fill ph-' + icon + '"></i>';
  }

  function hydrateAll(root) {
    (root || document).querySelectorAll('.bp-glyph[data-icon]').forEach(render);
  }

  window.hxBpGlyph = { hydrate: hydrateAll };

  document.addEventListener('DOMContentLoaded', function () { hydrateAll(document); });
  if (document.readyState !== 'loading') hydrateAll(document);
})();
```
