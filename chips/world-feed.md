---
Name: world-feed
Kind: chip
Body:
  title: 'Chip: init-world-feed'
Mark:
  category: general
  content_type: application/javascript
  injection_target: head
  is_active: true
  type: vanilla_js
Data:
  load_order: 200
Loc:
  world:
  - all
Time:
  created: 2026-06-21T20:50:20.307809538+00:00
  edited: 1797126169
Access:
  tags:
  - portal
  - init
  - world
  - feed
  visibility: public
Link:
  summoner: forge
---

# world-feed

The exact body served at `/init/chips/world-feed.js`.

```javascript
// init-world-feed — real implementation for World Feed pages (closes wf-003).
// Renders a global (not being-scoped) feed of Things by sapphire type, via
// the same generic /api/things endpoint every other feed uses (being pages,
// the sift API) — no bespoke per-world endpoints. ruby.type isn't a server
// -side filter on /api/things (see project_things_api_filtering memory), so
// worlds that classify by ruby.type (gnosis) filter client-side after fetch,
// same established pattern used elsewhere.
(function () {
  if (!window.WORLD_FEED) return;

  // Card chrome (.bp-item/.bp-feed grid, glass lid, stamp, scroll typography)
  // now comes entirely from thing-feed-shared.js's injectFeedChromeStyles() —
  // the exact same stylesheet being-profile.js uses, not a hand-matched .wf-
  // card copy. World Feed pages opt in by adding the "bp-scope" class (see
  // boot() below) so the shared :is(#being-profile, .bp-scope) selectors
  // apply here too. Only page-specific bits (ring tabs) stay local.
  (function injectScopedStyles() {
    var css = ''
      + '#wf-rings { display: flex; flex-wrap: wrap; gap: var(--space-1-5, 0.4rem); margin-bottom: var(--space-5, 1.25rem); }'
      + '.wf-ring-tab { border: var(--border-thin, 1px) solid var(--border); border-radius: var(--radius-pill, 999px); padding: var(--space-1, 0.3rem) var(--space-3, 0.8rem); font-size: var(--font-size-caption, 0.72rem); cursor: pointer; background: transparent; color: var(--text); }'
      + '.wf-ring-tab.wf-ring-tab--active { background: var(--accent); color: var(--swatch-grey-0, #000); border-color: var(--accent); }';
    var style = document.createElement('style');
    style.textContent = css;
    document.head.appendChild(style);
  })();

  // Per-world content config. sapphire = server-side /api/things filter.
  // rubyTypeFilter (optional) = client-side post-filter on gv.ruby.type, for
  // worlds whose content is classified that way instead of by sapphire kind.
  // ringTabs (optional) = render ring browse tabs via /api/things/rings.
  var WORLD_CONFIG = {
    spectraglyph: {
      sapphire: ['video', 'atproto-blob'],
      render: 'gemValues',
      ringTabs: true
    },
    grimoire: {
      // Scrolls + chronicles, plus the mystical card decks (tarot, suits,
      // entities — citrine.realm=grimoire). If it's not a fact, a real
      // thing, or a real person, it's probably grimoire.
      sapphire: ['scroll', 'chronicle', 'card', 'deck'],
      realmFilter: ['grimoire'],
      render: 'text',
      ringTabs: true
    },
    gnosis: {
      // Facts, real things, real people: science decks (periodic table,
      // scales, planets, anatomy…), shrines, souls. realmFilter keeps the
      // inventory/system decks out; ring tabs are the in-world filter.
      sapphire: ['card', 'deck', 'trope', 'trope.scroll', 'archetype'],
      realmFilter: ['gnosis', 'souls'],
      render: 'text',
      ringTabs: true
    }
  };

  var world = window.WORLD_NAME || '';
  var config = WORLD_CONFIG[world];
  if (!config) return;

  // ── Thing Lens (window.THING_LENS = { facet, uuid }) ──────────────────────
  // A facet narrows the feed to one kind of content; uuid deep-links one Thing
  // open in-place (via runeboard_II's window.rb2FocusThing). The facet maps to
  // the sapphire kinds that carry it and the RB2 lens view it should lead with.
  // See Thing-Lens.00382 scroll. Emphasis-order-from-world-gem is a later cut;
  // this first cut is the explicit facet→kind map.
  var FACET_MAP = {
    video:  { sapphire: ['video'],          view: 'text' },
    pixels: { sapphire: ['atproto-blob'],   view: '2d' },
    '2d':   { sapphire: ['atproto-blob'],   view: '2d' },
    '3d':   { sapphire: ['asset'],          view: '3d' },
    text:   { sapphire: ['scroll', 'chronicle', 'card'], view: 'text' },
    audio:  { sapphire: ['audio'],          view: 'text' }
  };
  var lens = window.THING_LENS || {};
  var lensFacet = lens.facet ? FACET_MAP[lens.facet] : null;
  // A facet narrows the world's sapphire filter to the facet's kinds that the
  // world actually serves (intersection); if the world serves none of them we
  // fall back to the facet kinds directly so /thing/<facet> still resolves.
  if (lensFacet) {
    var inter = lensFacet.sapphire.filter(function (s) { return config.sapphire.indexOf(s) !== -1; });
    config = Object.assign({}, config, { sapphire: inter.length ? inter : lensFacet.sapphire });
  }

  var activeRingId = null; // null = show all, matching being-profile.js's convention

  function isAuthed() {
    var m = /(?:^|;\s*)hex_session=([^;]+)/.exec(document.cookie || '');
    if (!m) return false;
    var token = decodeURIComponent(m[1]);
    return !!(token && token.indexOf('scrd_trav_') !== 0);
  }

  function escapeHtml(s) {
    var d = document.createElement('div');
    d.appendChild(document.createTextNode(String(s == null ? '' : s)));
    return d.innerHTML;
  }

  function blobImageUrl(did, cid) {
    return 'https://cdn.bsky.app/img/feed_fullsize/plain/' + encodeURIComponent(did) + '/' + encodeURIComponent(cid) + '@jpeg';
  }

  function videoWatchUrl(did, cid) {
    return 'https://video.bsky.app/watch/' + encodeURIComponent(did) + '/' + encodeURIComponent(cid) + '/playlist.m3u8';
  }

  // Render for sapphire kinds that are themselves the content (spectraglyph:
  // video/atproto-blob) — operates on the raw gem_values Thing. Uses the same
  // .bp-item shell as being-profile.js so video/image cards get the shared
  // chrome (background, shadow, grid span) instead of a parallel .wf-card
  // skin — only the inner content markup is world-feed-specific.
  function renderGemValuesCard(t) {
    var gv = t.gem_values || {};
    var sapphire = gv.sapphire;
    var did = (gv.diamond && gv.diamond.atproto_did) || '';
    var cid = gv.morganite || gv.onyx || '';   // Name slot is 'morganite' live (onyx = legacy label)
    var alt = (gv.ruby && gv.ruby.alt) || ((gv.turquoise || gv.pearl || {}).body) || '';
    var docAttr = t.document_id ? ' data-doc="' + escapeHtml(t.document_id) + '"' : '';
    var altBadge = alt ? '<span class="bp-item-icon" title="' + escapeHtml(alt) + '"><i class="ph-fill ph-text-aa"></i></span>' : '';
    var stamp = '<span class="bp-item-stamp"><span class="bp-stamp-icon">'
      + (sapphire === 'video' ? '<i class="ph-fill ph-play-circle"></i>' : '<i class="ph-fill ph-image"></i>')
      + '</span></span>';

    if (sapphire === 'atproto-blob' && did && cid) {
      // Reserve space via aspect-ratio when ingest captured dimensions
      // (topaz.width/height, ph-003 CLS fix) — falls back to no reservation
      // for Things ingested before this existed, same as always.
      var dims = gv.topaz || {};
      var arStyle = (dims.width && dims.height) ? ('aspect-ratio:' + dims.width + '/' + dims.height + ';') : '';
      return '<div class="bp-item" data-scale="stb-m" data-type="atproto-blob"' + docAttr + '>'
           + '<div class="bp-item-content">'
           + '<img src="' + blobImageUrl(did, cid) + '" alt="' + escapeHtml(alt) + '" loading="lazy" style="max-width:100%;' + arStyle + 'border-radius: var(--radius-sm, 4px);">'
           + altBadge
           + '</div>' + stamp + '</div>';
    }

    if (sapphire === 'video' && did && cid) {
      return '<div class="bp-item" data-scale="stb-l" data-type="video"' + docAttr + '>'
           + '<div class="bp-item-content">'
           + '<a href="' + videoWatchUrl(did, cid) + '" target="_blank" rel="noopener" class="bp-video-link">'
           + '<i class="ph-fill ph-play-circle"></i><span>Watch</span>'
           + '</a>'
           + altBadge
           + '</div>' + stamp + '</div>';
    }

    return '';
  }

  // Same canonical STB tiering as being-profile.js's calcScale() — mirrors
  // its 'scroll' branch (text content sized by body length). Kept as its own
  // copy rather than a shared import since being-profile.js's calcScale is
  // closure-scoped, not exposed on window, and World Feed pages never load
  // that chip at all (only world-feed.js + the runeboard scaffold).
  function calcTextScale(bodyLen) {
    if (bodyLen > 2000) return 'stb-xl';
    if (bodyLen > 1000) return 'stb-l';
    if (bodyLen > 500)  return 'stb-m';
    return 'stb-s';
  }

  // Render for text-classified worlds (grimoire/gnosis) — operates on the raw
  // gem_values Thing, deriving a {name,type,body} preview from it. Emits the
  // exact same .bp-item/data-type="scroll" markup being-profile.js's scroll
  // branch does (item-row/item-title header, .bp-scroll-html body, top-right
  // stamp) — see being-profile.js lines ~1850-1884 — so the shared CSS in
  // thing-feed-shared.js applies identically, not just similarly.
  function renderTextCard(t) {
    // ONE renderer — the shared minimal box card (Title · Subtitle · CID ·
    // Size). Click opens the Thing in the Runeboard Mylar for the content.
    return window.ThingFeedShared.renderBoxCard(t);
  }

  function renderCard(t) {
    return config.render === 'text' ? renderTextCard(t) : renderGemValuesCard(t);
  }

  // Thing Box + ring-tab descendant expansion now live in the shared module
  // (thing-feed-shared.js), loaded before this chip — same code being-profile.js
  // uses, not a parallel copy. These are thin config wrappers, not reimplementations.
  function decorateWfLids() {
    window.ThingFeedShared.decorateThingBoxLids({
      sectionSelector: '#wf-feed',
      itemSelector: '.bp-item',
      glassClass: 'bp-item-glass',
      stampSelector: '.bp-item-stamp'
    });
  }

  function wireWfPickup() {
    window.ThingFeedShared.wireThingBoxPickup({
      sectionSelector: '#wf-feed',
      itemSelector: '.bp-item',
      contentSelector: '.bp-item-content',
      liftedClass: 'bp-item--lifted',
      excludeSelector: 'a, button, .wf-ring-tab'
    });
  }


  // realmFilter applies to card/deck kinds only — scrolls/chronicles carry
  // no citrine.realm and always pass.
  function passesRealmFilter(t) {
    if (!config.realmFilter) return true;
    var gv = t.gem_values || {};
    var sap = gv.sapphire;
    if (sap !== 'card' && sap !== 'deck') return true;
    var realm = (gv.citrine && gv.citrine.realm) || '';
    return config.realmFilter.indexOf(realm) !== -1;
  }

  function passesRubyTypeFilter(t) {
    if (!config.rubyTypeFilter) return true;
    var gv = t.gem_values || {};
    var rt = gv.ruby && gv.ruby.type;
    return config.rubyTypeFilter.indexOf(rt) !== -1;
  }

  // Flat ring list for this world, fetched once from the SAME tree+counts
  // endpoint being-profile.js's reloadRings() uses (/api/things/rings),
  // just scoped by sapphire/ruby_type instead of being=<name>. Each entry
  // already only exists if it (or something in its subtree) has content —
  // the server's content_ring_ids walk filters that, not the client.
  var worldRings = [];

  function contentUrl(ringId, limit) {
    var url = '/api/things?sapphire=' + encodeURIComponent(config.sapphire.join(','))
      + '&limit=' + limit;
    if (!isAuthed()) url += '&visibility=public';
    if (ringId) {
      var descendants = window.ThingFeedShared.getAllDescendantRingIds(worldRings, ringId);
      var ringParam = [ringId].concat(descendants).join(',');
      url += '&ring=' + encodeURIComponent(ringParam);
    }
    return url;
  }

  function loadFeed() {
    var feedEl = document.getElementById('wf-feed');
    if (!feedEl) return;

    // rubyTypeFilter worlds (gnosis): /api/things can't filter ruby.*
    // server-side, and one page of recent cards may hold ZERO matches —
    // walk the cursor until enough matches accumulate (or 8 pages).
    function passesFilters(t) { return passesRubyTypeFilter(t) && passesRealmFilter(t); }
    function fetchFiltered() {
      if (!config.rubyTypeFilter && !config.realmFilter) {
        return fetch(contentUrl(activeRingId, 60)).then(function (r) { return r.json(); })
          .then(function (res) { return ((res && res.things) || []); });
      }
      var acc = [];
      function page(cursor, depth) {
        var u = contentUrl(activeRingId, 100) + (cursor ? '&cursor=' + encodeURIComponent(cursor) : '');
        return fetch(u).then(function (r) { return r.json(); }).then(function (res) {
          var ts = (res && res.things) || [];
          acc = acc.concat(ts.filter(passesFilters));
          if (acc.length < 40 && res && res.next_cursor && ts.length && depth < 8) {
            return page(res.next_cursor, depth + 1);
          }
          return acc;
        });
      }
      return page(null, 0);
    }

    fetchFiltered()
      .then(function (things) {
        if (!things.length) {
          feedEl.innerHTML = '<div class="bp-empty">Nothing here yet.</div>';
          return;
        }
        var html = things.map(renderCard).filter(Boolean).join('');
        feedEl.innerHTML = html || '<div class="bp-empty">Nothing renderable yet.</div>';
        decorateWfLids();
        maybeDeepLink();
      })
      .catch(function (err) {
        feedEl.innerHTML = '<div class="bp-empty">Feed failed to load.</div>';
        console.error('world-feed error', err);
      });
  }

  // Deep-link: /thing/<facet>/<uuid> → open that Thing in-place on the Slab.
  // Reuses runeboard_II's window.rb2FocusThing (same path as a card click), so
  // there's no page takeover. RB2 may still be booting when the feed renders,
  // so retry briefly until the primitive is defined. Fires once.
  var deepLinked = false;
  function maybeDeepLink() {
    if (deepLinked || !lens.uuid) return;
    deepLinked = true;
    var view = lensFacet ? lensFacet.view : undefined;
    var tries = 0;
    (function attempt() {
      if (typeof window.rb2FocusThing === 'function') {
        window.rb2FocusThing(lens.uuid, view);
      } else if (tries++ < 40) {
        setTimeout(attempt, 100);
      }
    })();
  }

  // Ring browse tabs — same mechanism as being-profile.js's tab/activeRingId
  // model and the same backend endpoint (/api/things/rings), not a parallel
  // reimplementation. Renders root-level rings only (no tree/folder view —
  // that's a real being-profile.js feature not ported here).
  function loadRingTabs() {
    if (!config.ringTabs) return;
    var headerEl = document.getElementById('wf-header');
    if (!headerEl) return;

    var url = '/api/things/rings?sapphire=' + encodeURIComponent(config.sapphire.join(',')) + '&tree=1';
    if (config.rubyTypeFilter) url += '&ruby_type=' + encodeURIComponent(config.rubyTypeFilter.join(','));
    if (!isAuthed()) url += '&visibility=public';

    fetch(url)
      .then(function (r) { return r.json(); })
      .then(function (res) {
        worldRings = (res && res.rings) || [];
        function ringName(r) { return r.morganite || r.onyx || r.title || '?'; }
        // Anchor the tab row at the WORLD'S OWN ring (ring named like the
        // world, e.g. 'gnosis' d1ce0021…): its children are the tabs
        // (shrines/tropes/extracts/scales). Falls back to root rings when
        // no world ring exists in the scoped set.
        var worldRoot = null;
        worldRings.forEach(function (r) {
          if (ringName(r) === world && (!worldRoot ||
              window.ThingFeedShared.getRingChildren(worldRings, r.id).length >
              window.ThingFeedShared.getRingChildren(worldRings, worldRoot.id).length)) {
            worldRoot = r;
          }
        });
        var rootRings = worldRoot
          ? window.ThingFeedShared.getRingChildren(worldRings, worldRoot.id)
          : worldRings.filter(function (r) { return r.is_root; });
        if (rootRings.length === 1) {
          var onlyRootChildren = window.ThingFeedShared.getRingChildren(worldRings, rootRings[0].id);
          if (onlyRootChildren.length) rootRings = onlyRootChildren;
        }
        if (!rootRings.length) return;

        var tabsEl = document.createElement('div');
        tabsEl.id = 'wf-rings';

        function tabBtn(r, active) {
          return '<button type="button" class="wf-ring-tab' + (active ? ' wf-ring-tab--active' : '') +
            '" data-ring="' + escapeHtml(r.id) + '">' + escapeHtml(ringName(r)) + '</button>';
        }
        function renderTabs() {
          var html = '<button type="button" class="wf-ring-tab' + (activeRingId === null ? ' wf-ring-tab--active' : '') + '" data-ring="">All</button>';
          rootRings.forEach(function (r) { html += tabBtn(r, activeRingId === r.id || isAncestorOf(r.id, activeRingId)); });
          // Nested drill — the active tab's child rings get a second row
          // (same concept as the being page's nested ring tabs).
          if (activeRingId) {
            var lvl = window.ThingFeedShared.getRingChildren(worldRings, activeRingId);
            if (!lvl.length) {
              // active is a leaf — show its siblings' row parent's children? keep row of active's children only
            } else {
              html += '<span class="wf-ring-sep" style="flex-basis:100%"></span>';
              lvl.forEach(function (r) { html += tabBtn(r, false); });
            }
          }
          tabsEl.innerHTML = html;
        }
        function isAncestorOf(ancestorId, id) {
          if (!id) return false;
          var byId = {};
          worldRings.forEach(function (r) { byId[r.id] = r; });
          var cur = byId[id];
          while (cur && cur.parent_id) {
            if (cur.parent_id === ancestorId) return true;
            cur = byId[cur.parent_id];
          }
          return false;
        }

        tabsEl.addEventListener('click', function (ev) {
          var btn = ev.target.closest('.wf-ring-tab');
          if (!btn) return;
          activeRingId = btn.getAttribute('data-ring') || null;
          renderTabs();
          loadFeed();
        });

        renderTabs();
        headerEl.insertAdjacentElement('afterend', tabsEl);
      })
      .catch(function (err) { console.error('world-feed ring tabs error', err); });
  }

  function boot() {
    // Opt into being-profile.js's shared feed chrome (grid, card chrome,
    // glass lid, scroll typography) — same stylesheet, not an approximation.
    window.ThingFeedShared.injectFeedChromeStyles();
    var feedEl = document.getElementById('wf-feed');
    if (feedEl) {
      // The shared rules are ':is(#being-profile, .bp-scope) .bp-feed' — a
      // DESCENDANT combinator. bp-scope must live on an ANCESTOR, not on
      // the feed element itself, or none of the card/grid CSS ever matches
      // and the template's #wf-feed multicol fallback takes over (the
      // uniform-columns look). Scope the parent, grid the feed.
      if (feedEl.parentNode && feedEl.parentNode.classList) feedEl.parentNode.classList.add('bp-scope');
      feedEl.classList.add('bp-feed');
      feedEl.classList.remove('bp-scope');
      feedEl.style.columnWidth = 'auto';
      feedEl.innerHTML = '<div class="bp-loading">Loading…</div>';
    }
    loadRingTabs();
    loadFeed();
    wireWfPickup();
  }

  if (document.readyState === 'loading') {
    document.addEventListener('DOMContentLoaded', boot);
  } else {
    boot();
  }
})();

// CID: 129ba40c8068361ba832252680202c17

// CID: 097ed515cfa80a7556eb79b637d05afe
```
