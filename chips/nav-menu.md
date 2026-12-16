---
Name: "nav-menu"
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

# nav-menu

Floppy extracted from hexlet's live chip (1cc1d67b-8d26-4aca-a6de-9d806cdc32ba) on 2026-12-02 -- the exact body
hexlet serves at `/init/chips/nav-menu.js`. Source title: Chip: init-nav-menu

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
      '.hx-nav-group{margin-bottom:1.5rem;}' +
      '.hx-nav-group-label{display:flex;align-items:center;gap:0.5rem;color:#888;' +
      'font-size:0.7rem;text-transform:uppercase;letter-spacing:0.1em;margin-bottom:0.6rem;' +
      'padding-bottom:0.35rem;border-bottom:1px solid rgba(255,255,255,0.1);}' +
      '.hx-nav-group-label i{font-size:1rem;color:var(--accent);}' +
      '.hx-nav-domains{list-style:none;margin:0;padding:0;display:flex;flex-direction:column;gap:0.5rem;}' +
      '.hx-nav-domains li{margin:0;padding:0;}' +
      '.hx-nav-link{display:flex;align-items:center;gap:0.65rem;color:#ccc;' +
      'text-decoration:none;font-size:0.85rem;padding:0.7rem 0.9rem;min-height:2.6rem;' +
      'border:1px solid rgba(255,255,255,0.08);border-radius: var(--radius-md, 6px);transition:all 0.2s;' +
      'background:rgba(255,255,255,0.02);}' +
      '.hx-nav-link i{font-size:1.1rem;color:var(--accent);flex-shrink:0;}' +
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
