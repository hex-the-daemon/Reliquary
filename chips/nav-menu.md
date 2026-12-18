---
Name: nav-menu
Kind: chip
Body:
  title: 'Chip: init-nav-menu'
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
  created: 2026-06-21T21:53:45.254084737+00:00
  edited: 1797126173
Access:
  visibility: public
Link:
  summoner: forge
---

# nav-menu

The exact body served at `/init/chips/nav-menu.js`.

```javascript
// init-nav-menu — decoupled nav/threshold menu chip (footer/header/menu use).
// Decomposed out of the gateway-shell page: same groups+icons rendering,
// but as a drop-in component usable in the native vessel OR WordPress
// (via the hx-portal/embed block in chip mode), wherever a host's nav
// config (groups/domains, /api/domains/:host) should render as a menu.
//
// Markup it hydrates: <div class="hx-nav-menu" data-host="hexcraft.dev"></div>
// Being-tagged domains (dom.being set) pull their icon live from that
// being's own ruby.icon — never a static string — so the menu always
// reflects whatever that being currently is, not a snapshot of it.
(function () {
  if (!document.getElementById('hx-nav-menu-style')) {
    var style = document.createElement('style');
    style.id = 'hx-nav-menu-style';
    style.textContent =
      '.hx-nav-menu{width:100%;text-align:left;}' +
      '.hx-nav-group{margin-bottom:var(--space-6, 1.5rem);}' +
      '.hx-nav-group-label{display:flex;align-items:center;gap:var(--space-2, 0.5rem);color:var(--swatch-grey-7, #888);' +
      'font-size:var(--font-size-caption, 0.7rem);text-transform:uppercase;letter-spacing:var(--tracking-wider, 0.1em);margin-bottom:var(--space-2-5, 0.6rem);' +
      'padding-bottom:var(--space-1-5, 0.35rem);border-bottom:var(--border-thin, 1px) solid color-mix(in srgb, var(--swatch-grey-11, #ffffff) 10%, transparent);}' +
      '.hx-nav-group-label i{font-size:var(--font-size-md, 1rem);color:var(--accent);}' +
      '.hx-nav-domains{list-style:none;margin:0;padding:0;display:flex;flex-direction:column;gap:var(--space-2, 0.5rem);}' +
      '.hx-nav-domains li{margin:0;padding:0;}' +
      '.hx-nav-link{display:flex;align-items:center;gap:var(--space-2-5, 0.65rem);color:var(--swatch-grey-9, #ccc);' +
      'text-decoration:none;font-size:var(--font-size-label, 0.85rem);padding:var(--space-3, 0.7rem) var(--space-3-5, 0.9rem);min-height:2.6rem;' +
      'border:var(--border-thin, 1px) solid color-mix(in srgb, var(--swatch-grey-11, #ffffff) 8%, transparent);border-radius: var(--radius-md, 6px);transition:all var(--duration-normal, 0.2s);' +
      'background:color-mix(in srgb, var(--swatch-grey-11, #ffffff) 2%, transparent);}' +
      '.hx-nav-link i{font-size:var(--font-size-md, 1.1rem);color:var(--accent);flex-shrink:0;}' +
      '.hx-nav-link:hover{color:var(--accent);border-color:var(--accent);}';
    document.head.appendChild(style);
  }

  function esc(s) {
    var d = document.createElement('div');
    d.appendChild(document.createTextNode(String(s == null ? '' : s)));
    return d.innerHTML;
  }

  // Icon value can be "outline:<name>" for the unfilled Phosphor style
  // (needs the regular stylesheet loaded alongside fill), or plain "<name>"
  // for filled — the usual default.
  function iconHtml(icon) {
    if (!icon) return '';
    if (icon.indexOf('outline:') === 0) {
      return '<i class="ph ph-' + esc(icon.slice(8)) + '"></i>';
    }
    return '<i class="ph-fill ph-' + esc(icon) + '"></i>';
  }

  function fetchBeingIcon(host, beingName) {
    // being=<name> resolves case-insensitively (unlike /things/name/:name),
    // and gives us the being_id — then one more fetch for its full gem_values.
    return fetch(host + '/api/things?being=' + encodeURIComponent(beingName) + '&exclude=&limit=1')
      .then(function (r) { return r.ok ? r.json() : null; })
      .catch(function () { return null; })
      .then(function (res) {
        var beingId = res && res.being && res.being.id;
        if (!beingId) return '';
        return fetch(host + '/api/things/' + encodeURIComponent(beingId))
          .then(function (r) { return r.ok ? r.json() : null; })
          .catch(function () { return null; })
          .then(function (full) {
            var gv = (full && full.data && full.data.gem_values) || {};
            return (gv.ruby && gv.ruby.icon) || '';
          });
      });
  }

  function renderMenu(el, data, iconByBeing) {
    var groups = data.groups || [];
    var html = '';
    groups.forEach(function (group) {
      var domains = group.domains || [];
      var itemsHtml = '';
      domains.forEach(function (dom) {
        var settings = dom.settings || {};
        var target = settings.REDIRECT_TARGET;
        var isAlias = settings.IS_REDIRECT && typeof target === 'string' && /^https?:\/\//.test(target);
        if (isAlias) return;
        var icon = dom.being ? (iconByBeing[dom.being] || '') : (dom.icon || '');
        itemsHtml += '<li><a class="hx-nav-link" href="' + esc(dom.url) + '">' + iconHtml(icon) + '<span>' + esc(dom.label) + '</span></a></li>';
      });
      if (!itemsHtml) return;
      var groupIcon = iconHtml(group.icon);
      html += '<div class="hx-nav-group">'
            + '<div class="hx-nav-group-label">' + groupIcon + '<span>' + esc(group.label) + '</span></div>'
            + '<ul class="hx-nav-domains">' + itemsHtml + '</ul>'
            + '</div>';
    });
    el.innerHTML = html
      ? '<nav aria-label="' + esc(data.page_title || 'Menu') + '">' + html + '</nav>'
      : '<em>No menu configured.</em>';
  }

  function hydrate(el) {
    // ?as=hexperiment.dev lets you load on localhost and render as if you
    // were on a real domain — useful for testing domain-specific nav/menu
    // content without a tunnel/DNS in the loop.
    var navHost = el.getAttribute('data-host')
      || new URLSearchParams(location.search).get('as')
      || location.hostname;
    // Same-origin by default — see page-meta.js for why a hardcoded other
    // domain here silently breaks every domain except hexcraft.dev (CORS
    // drops the cross-origin fetch). data-hxp-host stays as an explicit
    // override for local dev/testing only.
    var apiHost = el.getAttribute('data-hxp-host') || window.location.origin;

    fetch(apiHost + '/api/domains/' + encodeURIComponent(navHost))
      .then(function (r) { return r.json(); })
      .then(function (res) {
        if (!res.sacred || !res.data) { el.innerHTML = ''; return; }
        var data = res.data;
        var beings = [];
        (data.groups || []).forEach(function (g) {
          (g.domains || []).forEach(function (d) { if (d.being) beings.push(d.being); });
        });
        if (beings.length === 0) { renderMenu(el, data, {}); return; }
        Promise.all(beings.map(function (b) { return fetchBeingIcon(apiHost, b); }))
          .then(function (icons) {
            var iconByBeing = {};
            beings.forEach(function (b, i) { iconByBeing[b] = icons[i]; });
            renderMenu(el, data, iconByBeing);
          });
      })
      .catch(function (err) {
        el.innerHTML = '<em>Menu failed to load.</em>';
        console.error('nav-menu error', err);
      });
  }

  function hydrateAll(root) {
    (root || document).querySelectorAll('.hx-nav-menu[data-host]').forEach(hydrate);
  }

  // Embed mode (hx-portal/embed, target=init-nav-menu) only ever loads this
  // script — it never doubles as a render target itself. The actual render
  // target is always a separate .hx-nav-menu[data-host] marker placed
  // wherever the menu should appear (same convention as bp-anchor/bp-glyph).
  // Self-rendering into the embed container too would duplicate the menu
  // whenever a page also has its own proper marker, which is the normal case.
  window.hxNavMenu = { hydrate: hydrateAll };

  document.addEventListener('DOMContentLoaded', function () { hydrateAll(document); });
  if (document.readyState !== 'loading') hydrateAll(document);
})();
```
