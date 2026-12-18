---
Name: bp-anchor
Kind: chip
Body:
  title: 'Chip: init-bp-anchor'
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
  created: 2026-06-21T18:26:26.819997982+00:00
  edited: 1797130613
Access:
  visibility: public
Link:
  summoner: forge
---

# bp-anchor

The exact body served at `/init/chips/bp-anchor.js`.

```javascript
// init-bp-anchor — decoupled anchor-tag chip: button (icon, no-icon), button-image, image-button.
// Hydrates any .bp-anchor[data-thing-id] element by fetching its backing Thing
// (sapphire=bp-anchor: morganite=label, citrine.url, ruby.icon/variant) and
// rendering the right markup. Works identically in the native vessel and in
// WP (loaded via the hx-portal/embed block in chip mode) — no host assumptions.
(function () {
  if (!document.getElementById('bp-anchor-style')) {
    var style = document.createElement('style');
    style.id = 'bp-anchor-style';
    style.textContent =
      '.bp-anchor{display:inline-flex;align-items:center;gap:var(--space-1, 0.3rem);color:var(--link);' +
      'text-decoration:none;font-size:var(--font-size-sm, 0.8rem);padding:var(--space-1-5, 0.35rem) var(--space-3-5, 0.85rem);border:var(--border-thin, 1px) solid var(--swatch-grey-3, #272727);' +
      'border-radius: var(--radius-sm, 4px);transition:all var(--duration-normal, 0.2s);background:color-mix(in srgb, var(--swatch-grey-8, #a7a7a7) 4%, transparent);}' +
      '.bp-anchor:hover{border-color:var(--link);background:color-mix(in srgb, var(--swatch-grey-8, #a7a7a7) 10%, transparent);}' +
      '.bp-anchor-icon{margin-right:var(--space-0-5, 0.1rem);}' +
      '.bp-anchor--button-image{background-size:cover;background-position:center;color:var(--swatch-grey-11, #fff);' +
      'text-shadow:0 1px 3px rgba(0,0,0,0.6);border:none;padding:var(--space-2-5, 0.6rem) var(--space-4, 1rem);}' +
      '.bp-anchor--image-button{display:inline-block;padding:0;border:none;border-radius: var(--radius-md, 6px);' +
      'overflow:hidden;background:none;}' +
      '.bp-anchor--image-button img{display:block;width:100%;height:100%;}';
    document.head.appendChild(style);
  }

  function esc(s) {
    var d = document.createElement('div');
    d.appendChild(document.createTextNode(String(s == null ? '' : s)));
    return d.innerHTML;
  }

  function render(el, gv) {
    var label = gv.onyx || gv.morganite || '';
    // An "official" being-tagged button always resolves to {being}.hexcraft.dev
    // live, rather than a manually stored URL — so it can never drift from
    // wherever that being's page actually lives.
    var being = (gv.ruby && gv.ruby.being) || '';
    var url = being ? ('https://' + being + '.hexcraft.dev') : ((gv.citrine && gv.citrine.url) || '#');
    var icon = (gv.ruby && gv.ruby.icon) || '';
    var variant = (gv.ruby && gv.ruby.variant) || 'button';
    var bg = (gv.ruby && gv.ruby.bg) || (gv.citrine && gv.citrine.image) || '';

    var a = document.createElement('a');
    a.href = url;
    a.target = '_blank';
    a.rel = 'noopener';
    a.className = 'bp-anchor bp-anchor--' + variant;

    if (variant === 'image-button' && bg) {
      var img = document.createElement('img');
      img.src = bg;
      img.alt = esc(label);
      a.appendChild(img);
    } else {
      if (variant === 'button-image' && bg) {
        a.style.backgroundImage = 'url(' + bg + ')';
      }
      if (icon) {
        var iconSpan = document.createElement('span');
        iconSpan.className = 'bp-anchor-icon';
        // icon may be a plain glyph ("☁") or markup ("<i class=\"ph ph-waveform\"></i>")
        if (icon.indexOf('<') !== -1) iconSpan.innerHTML = icon;
        else iconSpan.textContent = icon;
        a.appendChild(iconSpan);
      }
      a.appendChild(document.createTextNode(label));
    }

    el.replaceWith(a);
  }

  function hydrate(el) {
    var thingId = el.getAttribute('data-thing-id');
    if (!thingId) return;
    var host = el.getAttribute('data-hxp-host') || 'https://hexcraft.dev';

    fetch(host + '/api/things/' + encodeURIComponent(thingId))
      .then(function (r) { return r.json(); })
      .then(function (res) {
        var t = res.data || res;
        var gv = t.gem_values || {};
        render(el, gv);
      })
      .catch(function (err) {
        console.error('bp-anchor hydrate error', err);
      });
  }

  function hydrateAll(root) {
    (root || document).querySelectorAll('.bp-anchor[data-thing-id]').forEach(hydrate);
  }

  // Exposed so callers that inject .bp-anchor markup after page load
  // (e.g. being-profile.js's async card render) can hydrate on demand,
  // rather than relying on a one-shot DOMContentLoaded scan.
  window.hxBpAnchor = { hydrate: hydrateAll };

  document.addEventListener('DOMContentLoaded', function () { hydrateAll(document); });
  if (document.readyState !== 'loading') hydrateAll(document);
})();
```
