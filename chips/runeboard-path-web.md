---
Name: runeboard-path-web
Kind: chip
Body:
  title: Runeboard path-web filler — fills addr-grid with hostname/being/ring on web pages
Mark:
  category: init
  content_type: application/javascript
  injection_target: head
  is_active: true
  type: vanilla_js
Data:
  load_order: 115
Loc:
  world:
  - being
  - vessel
Time:
  edited: 1797130618
  epoch: 1777652804
  sacred-day: 327
  sacred-day-created: 327
Access:
  tags:
  - init
  - runeboard
  - web
  visibility: public
Link:
  summoner: lumen
---

# runeboard-path-web

The exact body served at `/init/chips/runeboard-path-web.js`.

```javascript
// Legacy terminal.js stubs — RB2 is sovereign, old init-runeboard.js render
// fns never load. terminal.js setState() calls renderRunes/renderHeaderSegments;
// no-op them here (loads before terminal.js) to prevent ReferenceError that
// otherwise crashes setState and kills click + terminal wiring.
window.renderRunes = window.renderRunes || function(){};
window.renderHeaderSegments = window.renderHeaderSegments || function(){};
window.renderBothGrids = window.renderBothGrids || function(){};

// init-runeboard-path-web.js — Dual-mode path navigation for web pages.
//
// The runeboard's #addr-grid is a 7-column glyph row in the 3D world (▼△▲ at
// each of the 0-6 depth levels: Organism / System / Organ / Tissue / Cell /
// Molecule / Atom). On a 2D page that grid is empty unless we fill it.
//
// This chip renders TWO rows inside the addr-grid:
//
//   1. Info row (3 cols): Host • Being • Ring — current web context.
//   2. Glyph row (7 cols): one cell per depth level. On a being page each
//      cell maps to a Ring tab from being-profile (cell 0 = "Things" / all
//      public, cells 1..n = the Being's public Rings in BEING_RINGS order).
//      Active tab cell shows ▲, available cells △, empty depth cells ·.
//
// Interactivity (being page only):
//   - Click a glyph cell  → forwards to the matching .bp-tab[data-ring=…]
//     in being-profile, which is the canonical owner of activeRingId.
//   - Tab click anywhere  → captured at document level, schedules a re-render
//     so the glyph highlight follows the feed without us reaching into
//     being-profile's closure.
//
// Two things that previously broke a bare grid still need handling:
//   (a) init-runeboard's _runeboardInit() calls updateAddressIndicator() and
//       starts a 3s typewriter that re-renders #addr-grid with hexcube
//       glyphs. We hijack those three globals so any later caller re-renders
//       OUR layout instead of overwriting it.
//   (b) init-styles' @media (max-width:500px) sets `#addr-grid { display:none; }`
//       on mobile. We force display:grid via inline style (id selector beats
//       inline only when both are used; the inline display wins because we
//       also override grid-template-columns).

(function() {
  var swatch = window.swatch || function (n) { return getComputedStyle(document.documentElement).getPropertyValue((/^\d{3}_\d{2}-/.test(n) ? '--color-' : '--swatch-') + n).trim(); };
  var WORLD = (typeof window !== "undefined" && window.WORLD_NAME) || "";
  var IS_3D_WORLD = (WORLD === "portal" || WORLD === "cosmostack" || WORLD === "decks");
  if (IS_3D_WORLD) return;
  var IS_BEING = (WORLD === "being");

  // 0-6 depth hierarchy labels & colors. Mirror init-runeboard's
  // LEVEL_LABELS/LEVEL_COLORS so the path section reads as the same
  // recursive ladder, just relabeled organism→atom for the Ring tree.
  var DEPTH_LABELS = ['Org', 'Sys', 'Orgn', 'Tiss', 'Cell', 'Mol', 'Atm'];
  var DEPTH_COLORS = [
    swatch('grey-9'), swatch('terminal-cursor'), swatch('grey-6'),
    swatch('grey-7'), swatch('ache-identity'), swatch('grey-7'), swatch('grey-7')
  ];
  var DEPTH_SLOTS = 7;

  function escAttr(s) {
    return String(s == null ? '' : s)
      .replace(/&/g, '&amp;').replace(/"/g, '&quot;')
      .replace(/</g, '&lt;').replace(/>/g, '&gt;');
  }

  function getBeingName() {
    if (typeof window === "undefined") return "";
    if (window.BEING_NAME) return String(window.BEING_NAME);
    var seg = (location.pathname || "/").split("/").filter(Boolean)[0] || "";
    return seg ? "@" + seg : "";
  }

  function getRings() {
    return Array.isArray(window.BEING_RINGS) ? window.BEING_RINGS : [];
  }

  // Read the canonical active-tab state from the rendered tab bar so we don't
  // duplicate being-profile's activeRingId closure variable. Returns ringId=null
  // for the "Things" (all-public) tab.
  function getActiveTab() {
    var active = document.querySelector('#being-profile .bp-tab.bp-tab-active[data-ring]');
    if (active) {
      var ringId = active.getAttribute('data-ring') || '';
      var label = (active.textContent || '').trim();
      return { ringId: ringId || null, title: label || (ringId ? ringId.slice(0, 8) : 'Things') };
    }
    // Fallback when being-profile hasn't rendered yet — assume default state.
    return { ringId: null, title: 'Things' };
  }

  // Build slot list: position 0 = Things (all), 1..N = Rings in BEING_RINGS
  // order, capped at DEPTH_SLOTS.
  function buildSlots() {
    var rings = getRings();
    var slots = [{ ringId: null, title: 'Things', isAll: true }];
    for (var i = 0; i < rings.length && slots.length < DEPTH_SLOTS; i++) {
      var r = rings[i] || {};
      slots.push({
        ringId: r.id || null,
        title: r.title || (r.id ? String(r.id).slice(0, 8) : '·'),
        isAll: false
      });
    }
    return slots;
  }

  function renderInfoRow() {
    var active = getActiveTab();
    var ringLabel = active.ringId ? active.title : (getRings().length ? 'Things' : '—');

    var cols = [
      { path: location.hostname || "—",   label: "Host",  color: swatch('terminal-cursor') },
      { path: getBeingName() || "—",      label: "Being", color: swatch('page-border') },
      { path: ringLabel,                  label: "Ring",  color: swatch('page-accent') }
    ];

    var html = '<div class="rbpath-info">';
    cols.forEach(function(col) {
      html += '<div class="addr-col rbpath-info-col">';
      html += '<span class="addr-path" style="color:' + col.color + '" title="' + escAttr(col.path) + '">' + escAttr(col.path) + '</span>';
      html += '<span class="addr-label" style="color:' + col.color + '">' + col.label + '</span>';
      html += '</div>';
    });
    html += '</div>';
    return html;
  }

  function renderGlyphRow() {
    var slots = buildSlots();
    var active = getActiveTab();

    var html = '<div class="rbpath-glyph">';
    for (var i = 0; i < DEPTH_SLOTS; i++) {
      var slot = slots[i];
      var color = DEPTH_COLORS[i];
      var depthLabel = DEPTH_LABELS[i];
      var glyph, classes = 'rbpath-cell', dataAttr = '';

      if (!slot) {
        glyph = '·';
        classes += ' rbpath-empty';
      } else {
        var isActive =
          (active.ringId === null && slot.ringId === null) ||
          (active.ringId !== null && active.ringId === slot.ringId);
        if (isActive) {
          glyph = '▲';
          classes += ' rbpath-active';
        } else {
          glyph = '△';
          classes += ' rbpath-avail';
        }
        // Empty string for the all-Things tab; being-profile uses data-ring="" too.
        dataAttr = ' data-ring="' + escAttr(slot.ringId == null ? '' : slot.ringId) + '"';
      }

      var titleAttr = slot ? slot.title : 'no Ring at depth ' + i;
      html += '<div class="' + classes + '"'
            + dataAttr
            + ' style="color:' + color + '"'
            + ' title="' + escAttr(titleAttr) + '"'
            + ' data-depth="' + i + '">';
      html += '<span class="rbpath-cell-glyph">' + glyph + '</span>';
      html += '<span class="rbpath-cell-label">' + depthLabel + '</span>';
      html += '</div>';
    }
    html += '</div>';
    return html;
  }

  function renderWebPath() {
    var grid = document.getElementById("addr-grid");
    if (!grid) return false;

    var html = renderInfoRow();
    if (IS_BEING) html += renderGlyphRow();

    grid.innerHTML = html;
    grid.className = 'addr-grid rbpath-web' + (IS_BEING ? ' rbpath-being' : '');
    // Override init-styles defaults: addr-grid is normally repeat(7,1fr); we
    // want a single column with two child rows. Inline beats the @media
    // display:none rule below 500px.
    grid.style.display = 'grid';
    grid.style.gridTemplateColumns = '1fr';
    grid.style.rowGap = '6px';
    return true;
  }

  function injectStyles() {
    if (document.getElementById('rbpath-styles')) return;
    var s = document.createElement('style');
    s.id = 'rbpath-styles';
    s.textContent = [
      /* Force the dual-row layout even when init-styles re-applies its
         repeat(7,1fr) default after a re-render. */
      '.surface-indicator .addr-grid.rbpath-web {',
      '  display: grid !important;',
      '  grid-template-columns: 1fr !important;',
      '  row-gap: var(--space-1-5, 6px);',
      '  align-items: stretch;',
      '}',
      '.rbpath-info {',
      '  display: grid;',
      '  grid-template-columns: repeat(3, 1fr);',
      '  gap: var(--space-1, 4px);',
      '  align-items: center;',
      '}',
      '.rbpath-info-col .addr-path {',
      '  overflow: hidden;',
      '  text-overflow: ellipsis;',
      '  max-width: 100%;',
      '}',
      '.rbpath-glyph {',
      '  display: grid;',
      '  grid-template-columns: repeat(7, 1fr);',
      '  gap: var(--space-0-5, 2px);',
      '  border-top: var(--border-thin, 1px) solid color-mix(in srgb, var(--swatch-grey-11, #ffffff) 8%, transparent);',
      '  padding-top: var(--space-1, 4px);',
      '}',
      '.rbpath-cell {',
      '  display: flex;',
      '  flex-direction: column;',
      '  align-items: center;',
      '  justify-content: center;',
      '  padding: var(--space-0-5, 2px) 0;',
      '  border-radius: var(--radius-sm, 3px);',
      '  cursor: pointer;',
      '  transition: background 0.1s, transform 0.08s /* token: art */;',
      '  user-select: none;',
      '}',
      '.rbpath-cell:hover { background: color-mix(in srgb, var(--swatch-grey-11, #ffffff) 8%, transparent); }',
      '.rbpath-cell:not(.rbpath-empty):active { transform: scale(0.92); }',
      '.rbpath-cell.rbpath-active {',
      '  background: color-mix(in srgb, var(--swatch-grey-8, #a7a7a7) 18%, transparent);',
      '  box-shadow: inset 0 0 0 1px rgba(167,167,167,0.4) /* token: art */;',
      '}',
      '.rbpath-cell.rbpath-empty { cursor: default; opacity: 0.3; }',
      '.rbpath-cell-glyph { font-size: var(--font-size-sm, 13px); line-height: 1; font-weight: var(--font-weight-semibold, 600); }',
      '.rbpath-cell-label {',
      '  font-size: var(--font-size-2xs, 7px);',
      '  opacity: 0.55;',
      '  text-transform: uppercase;',
      '  letter-spacing: var(--tracking-wide, 0.04em);',
      '  margin-top: var(--space-px, 1px);',
      '}',
      /* Mobile: keep the path visible (init-styles hides #addr-grid below 500px).
         The id+class is still beaten by the @media rule, so re-state it here. */
      '@media (max-width: 500px) {',
      '  #addr-grid.rbpath-web { display: grid !important; }',
      '  .rbpath-cell-label { display: none; }',
      '  .rbpath-cell-glyph { font-size: var(--font-size-caption, 11px); }',
      '  .rbpath-info-col .addr-path { font-size: var(--font-size-xs, 10px); }',
      '}'
    ].join('\n');
    document.head.appendChild(s);
  }

  function killTypewriter() {
    if (typeof addressTypewriter !== "undefined" && addressTypewriter && addressTypewriter.timer) {
      clearTimeout(addressTypewriter.timer);
      addressTypewriter.timer = null;
    }
  }

  // Replace the runeboard's address renderers so any subsequent call (typewriter,
  // renderBothGrids, navigation) re-renders OUR layout instead of overwriting
  // it with hexcube glyphs.
  function installHijack() {
    try {
      window.renderAddressGrid = function() { renderWebPath(); };
      window.updateAddressIndicator = function() { renderWebPath(); };
      window.startAddressTypewriter = function() {};
    } catch (e) {}
  }

  function cssEscape(s) {
    if (window.CSS && CSS.escape) return CSS.escape(s);
    return String(s).replace(/[^a-zA-Z0-9_-]/g, function(c) { return '\\' + c; });
  }

  // Forward glyph clicks to the canonical .bp-tab so being-profile owns
  // activeRingId and does the feed re-fetch. We don't try to read or set
  // its closure state directly.
  function wireGlyphClicks() {
    var grid = document.getElementById('addr-grid');
    if (!grid || grid.__rbpathClickWired) return;
    grid.__rbpathClickWired = true;
    grid.addEventListener('click', function(e) {
      var cell = e.target.closest && e.target.closest('.rbpath-cell:not(.rbpath-empty)');
      if (!cell) return;
      if (!IS_BEING) return;
      var ringId = cell.getAttribute('data-ring') || '';
      var selector = ringId
        ? '#being-profile .bp-tab[data-ring="' + cssEscape(ringId) + '"]'
        : '#being-profile .bp-tab[data-ring=""]';
      var tab = document.querySelector(selector);
      if (tab) {
        tab.click();
      } else {
        // Tabs not rendered yet; just re-render so the active state at least
        // reflects what we know. The next observer pass will sync once tabs appear.
        renderWebPath();
      }
    });
  }

  // Capture-phase listener so we hear the tab click before being-profile's
  // own handler swaps the bp-tab-active class. Schedule the re-render in a
  // microtask so the class change has landed by the time we read it back.
  function listenTabClicks() {
    if (!IS_BEING || document.__rbpathTabsListenWired) return;
    document.__rbpathTabsListenWired = true;
    document.addEventListener('click', function(e) {
      var btn = e.target.closest && e.target.closest('#being-profile .bp-tab[data-ring]');
      if (!btn) return;
      // Defer so being-profile's handler runs first and the class flip is visible.
      setTimeout(renderWebPath, 0);
    }, true);
  }

  // Belt-and-suspenders: watch the being-profile section for any class changes
  // (covers programmatic activeRingId changes that bypass user clicks).
  var profileObserver = null;
  function observeProfile() {
    if (!IS_BEING || profileObserver) return;
    var profile = document.getElementById('being-profile');
    if (!profile) return false;
    profileObserver = new MutationObserver(function(mutations) {
      // Only re-render when an active-tab class actually changed, not on every
      // innerHTML rewrite (which would fire continuously during feed loads).
      for (var i = 0; i < mutations.length; i++) {
        var m = mutations[i];
        if (m.type !== 'attributes' || m.attributeName !== 'class') continue;
        var t = m.target;
        if (t && t.classList && t.classList.contains('bp-tab')) {
          renderWebPath();
          return;
        }
      }
    });
    profileObserver.observe(profile, {
      attributes: true,
      subtree: true,
      attributeFilter: ['class']
    });
    return true;
  }

  function tryRender(retries) {
    killTypewriter();
    installHijack();
    injectStyles();
    var ok = renderWebPath();
    wireGlyphClicks();
    listenTabClicks();
    var observed = observeProfile();
    // Keep retrying until we've at least rendered AND (on a being page)
    // attached the profile observer. Without the observer we'd miss programmatic
    // tab changes; without renderWebPath the grid stays empty.
    var done = ok && (!IS_BEING || observed);
    if (done) return;
    if (retries > 0) setTimeout(function() { tryRender(retries - 1); }, 100);
  }

  installHijack();

  if (document.readyState === "loading") {
    document.addEventListener("DOMContentLoaded", function() { tryRender(40); });
  } else {
    tryRender(40);
  }

  window.addEventListener("hashchange", function() { tryRender(2); });

  console.log("◇ Runeboard path nav active (world=" + WORLD + ", rings=" + getRings().length + ", being=" + IS_BEING + ")");
})();
```
