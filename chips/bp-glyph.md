---
Name: bp-glyph
Kind: chip
Body:
  title: 'Chip: init-bp-glyph'
Mark:
  category: general
  content_type: application/javascript
  is_active: true
  type: vanilla_js
Data:
  load_order: 200
Loc:
  world:
  - all
Time:
  created: 2026-06-21T19:17:12.950039547+00:00
  edited: 1797086458
Access:
  visibility: public
Link:
  summoner: forge
---

# bp-glyph

The exact body served at `/init/chips/bp-glyph.js`.

```javascript
// init-bp-glyph — decoupled glyph/avatar-icon chip.
// Hydrates any .bp-glyph[data-icon] element with a Phosphor icon (ph-fill ph-<icon>).
// Decoupled from being-profile.js — same pattern as bp-anchor: own styles,
// own hydration, callable on demand for elements injected after page load.
(function () {
  if (!document.getElementById('bp-glyph-style')) {
    var style = document.createElement('style');
    style.id = 'bp-glyph-style';
    style.textContent = ':is(#being-profile, .bp-scope) .bp-glyph{font-size:var(--font-size-4xl, 3rem);margin-bottom:var(--space-2, 0.5rem);}';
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
