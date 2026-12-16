---
Name: "page-meta"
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

# page-meta

Floppy extracted from hexlet's live chip (beeac65e-8d52-4300-99d5-43ac12868a73) on 2026-12-02 -- the exact body
hexlet serves at `/init/chips/page-meta.js`. Source title: Chip: init-page-meta

```javascript
// init-page-meta — decoupled page glyph/title chip.
// Decomposed out of gateway-shell: fetches /api/domains/:host once and fills
// in any .hx-page-glyph[data-host] (icon) and .hx-page-title[data-host]
// (text) markers on the page. Same data nav-menu.js already consumes, so a
// page can mix-and-match: glyph+title here, menu via nav-menu.js, both
// reading the same /api/domains/:host response shape.
//
// Markup: <div class="hx-page-glyph" data-host="hexcraft.dev"></div>
//         <span class="hx-page-title" data-host="hexcraft.dev"></span>
(function () {
  function esc(s) {
    var d = document.createElement('div');
    d.appendChild(document.createTextNode(String(s == null ? '' : s)));
    return d.innerHTML;
  }

  // Cache one /api/domains/:host fetch per (apiHost, navHost) pair — a page
  // commonly has both a glyph and a title marker for the same host, and
  // shouldn't fetch the same data twice.
  var pending = {};
  function fetchDomain(apiHost, navHost) {
    var key = apiHost + '|' + navHost;
    if (!pending[key]) {
      pending[key] = fetch(apiHost + '/api/domains/' + encodeURIComponent(navHost))
        .then(function (r) { return r.json(); })
        .catch(function () { return null; });
    }
    return pending[key];
  }

  function hydrateGlyphs(root) {
    (root || document).querySelectorAll('.hx-page-glyph[data-host]').forEach(function (el) {
      var navHost = el.getAttribute('data-host');
      // Same-origin by default — this chip queries WHATEVER Portal served
      // the page, not a hardcoded other domain (that hardcode broke every
      // domain except hexcraft.dev: a cross-origin fetch that CORS silently
      // drops, leaving every glyph/menu unrendered). data-hxp-host stays as
      // an explicit override for local dev/testing only.
      var apiHost = el.getAttribute('data-hxp-host') || window.location.origin;
      fetchDomain(apiHost, navHost).then(function (res) {
        var icon = res && res.sacred && res.data && res.data.icon;
        if (!icon) return;
        if (icon.indexOf('outline:') === 0) {
          el.innerHTML = '<i class="ph ph-' + esc(icon.slice(8)) + '"></i>';
        } else {
          el.innerHTML = '<i class="ph-fill ph-' + esc(icon) + '"></i>';
        }
      });
    });
  }

  function hydrateTitles(root) {
    (root || document).querySelectorAll('.hx-page-title[data-host]').forEach(function (el) {
      var navHost = el.getAttribute('data-host');
      var apiHost = el.getAttribute('data-hxp-host') || window.location.origin;
      var setDocTitle = el.hasAttribute('data-set-document-title');
      fetchDomain(apiHost, navHost).then(function (res) {
        var title = res && res.sacred && res.data && res.data.page_title;
        if (!title) return;
        el.textContent = title;
        if (setDocTitle) document.title = title;
      });
    });
  }

  function hydrateAll(root) {
    hydrateGlyphs(root);
    hydrateTitles(root);
  }

  window.hxPageMeta = { hydrate: hydrateAll };

  document.addEventListener('DOMContentLoaded', function () { hydrateAll(document); });
  if (document.readyState !== 'loading') hydrateAll(document);
})();
```
