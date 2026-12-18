---
Name: thing-detail
Kind: chip
Body:
  title: Thing detail card for being-profile pages
Mark:
  content_type: application/javascript
Time:
  edited: 1797130620
Access:
  visibility: public
---

# thing-detail

The exact body served at `/init/chips/thing-detail.js`.

```javascript
/* init-thing-detail — Thing deep-dive card for being-profile pages
 * Reads window.THING_SLUG + window.THING_ID, fetches /api/things/:id,
 * and injects a detail card between the profile header and the feed.
 */
(function () {
  var swatch = window.swatch || function (n) { return getComputedStyle(document.documentElement).getPropertyValue((/^\d{3}_\d{2}-/.test(n) ? '--color-' : '--swatch-') + n).trim(); };
  'use strict';

  var CHIP_ID = 'thing-detail';

  // Active on Thing URL pages only — pulse day pages don't need this card.
  var isThingPage = !!(window.THING_ID && window.THING_SLUG);
  if (!isThingPage) return;
  if (window.__tdBooted) return;
  window.__tdBooted = true;

  var thingId   = window.THING_ID;
  var thingSlug = window.THING_SLUG;

  // ── styles ────────────────────────────────────────────────────────────────

  var style = document.createElement('style');
  style.textContent = [
    '.td-card {',
    '  background: var(--surface);',
    '  border: var(--border-thin, 1px) solid var(--border);',
    '  border-radius: var(--radius-xl, 12px);',
    '  padding: var(--space-8, 2rem) var(--space-10, 2.5rem);',
    '  margin: var(--space-6, 1.5rem) 0;',
    '  box-shadow: 0 0 24px rgba(112,112,112,0.18) /* token: art */;',
    '}',
    '.td-kind {',
    '  font-size: var(--font-size-caption, 0.7rem);',
    '  text-transform: uppercase;',
    '  letter-spacing: var(--tracking-wider, 0.12em);',
    '  color: var(--muted, #888);',
    '  margin-bottom: var(--space-2-5, 0.6rem);',
    '}',
    '.td-title {',
    '  font-family: var(--font-family-display, "dazzle-unicase", sans-serif);',
    '  font-size: var(--font-size-lg, 1.35rem);',
    '  color: var(--accent);',
    '  margin-bottom: var(--space-4, 1rem);',
    '  line-height: 1.3;',
    '}',
    '.td-body {',
    '  color: var(--text);',
    '  font-size: var(--font-size-label, 0.92rem);',
    '  line-height: 1.65;',
    '  white-space: pre-wrap;',
    '  margin-bottom: var(--space-5, 1.2rem);',
    '}',
    '.td-meta {',
    '  display: flex;',
    '  flex-wrap: wrap;',
    '  gap: var(--space-2, 0.5rem) var(--space-4, 1rem);',
    '  margin-top: var(--space-4, 1rem);',
    '  padding-top: var(--space-3, 0.75rem);',
    '  border-top: var(--border-thin, 1px) solid color-mix(in srgb, var(--swatch-grey-6, #707070) 25%, transparent);',
    '}',
    '.td-meta-item {',
    '  font-size: var(--font-size-caption, 0.75rem);',
    '  color: var(--muted, #888);',
    '}',
    '.td-meta-item span { color: var(--link); }',
    '.td-cycles { margin-top: var(--space-4, 1rem); }',
    '.td-cycles-title {',
    '  font-size: var(--font-size-caption, 0.7rem);',
    '  text-transform: uppercase;',
    '  letter-spacing: var(--tracking-wider, 0.1em);',
    '  color: var(--muted, #888);',
    '  margin-bottom: var(--space-2, 0.5rem);',
    '}',
    '.td-cycle-row {',
    '  display: flex;',
    '  align-items: center;',
    '  gap: var(--space-2, 0.5rem);',
    '  margin-bottom: var(--space-1, 0.3rem);',
    '  font-size: var(--font-size-sm, 0.8rem);',
    '}',
    '.td-cycle-sym { width: 1.4rem; text-align: center; font-size: var(--font-size-md, 1rem); }',
    '.td-cycle-name { width: 5.5rem; color: var(--muted, #888); }',
    '.td-cycle-arc { width: 3.5rem; color: var(--text); }',
    '.td-cycle-bar-wrap {',
    '  flex: 1;',
    '  height: 6px;',
    '  background: var(--swatch-grey-3, #272727);',
    '  border-radius: var(--radius-sm, 3px);',
    '  overflow: hidden;',
    '}',
    '.td-cycle-bar {',
    '  height: 100%;',
    '  border-radius: var(--radius-sm, 3px);',
    '  transition: width var(--duration-slow, 0.4s) ease;',
    '}',
    '.td-cycle-days { width: 5rem; text-align: right; color: var(--muted, #888); font-size: var(--font-size-caption, 0.72rem); }',
    '.td-error {',
    '  color: var(--muted, #888);',
    '  font-size: var(--font-size-label, 0.85rem);',
    '  font-style: italic;',
    '  padding: var(--space-4, 1rem) 0;',
    '}',
    '.td-back-link {',
    '  display: inline-block;',
    '  font-size: var(--font-size-sm, 0.78rem);',
    '  color: var(--link);',
    '  text-decoration: none;',
    '  margin-bottom: var(--space-2, 0.5rem);',
    '}',
    '.td-back-link:hover { text-decoration: underline; }',
  ].join('\n');
  document.head.appendChild(style);

  // ── rendering ─────────────────────────────────────────────────────────────

  function esc(s) {
    return String(s || '')
      .replace(/&/g, '&amp;')
      .replace(/</g, '&lt;')
      .replace(/>/g, '&gt;')
      .replace(/"/g, '&quot;');
  }

  function renderBody(pearl) {
    if (!pearl) return '';
    if (typeof pearl === 'string') return '<div class="td-body">' + esc(pearl) + '</div>';

    var fields = Object.keys(pearl).filter(function(k) {
      return k !== 'title' && k !== 'sacred_day' && k !== 'journey_progress'
          && k !== 'days_remaining' && k !== 'cycles';
    });

    var parts = [];
    fields.forEach(function(k) {
      var v = pearl[k];
      if (typeof v === 'object') v = JSON.stringify(v, null, 2);
      parts.push('<div class="td-body">' + esc(v) + '</div>');
    });
    return parts.join('');
  }

  var PLANET_COLORS = {
    Saturn:  swatch('grey-6'),
    Moon:    swatch('cycle-moon'),
    Mercury: swatch('terminal-cyan'),
    Venus:   swatch('cycle-venus'),
    Mars:    swatch('cycle-mars'),
    Jupiter: swatch('cycle-jupiter'),
  };

  function renderCycles(cycles) {
    if (!Array.isArray(cycles) || !cycles.length) return '';
    var rows = cycles.map(function(c) {
      var pct = Math.round((c.progress || 0) * 100);
      var color = PLANET_COLORS[c.planet] || '#888';
      return [
        '<div class="td-cycle-row">',
        '<span class="td-cycle-sym">' + esc(c.symbol) + '</span>',
        '<span class="td-cycle-name">' + esc(c.planet) + '</span>',
        '<span class="td-cycle-arc">arc ' + esc(c.arc) + '</span>',
        '<div class="td-cycle-bar-wrap">',
        '  <div class="td-cycle-bar" style="width:' + pct + '%;background:' + color + '"></div>',
        '</div>',
        '<span class="td-cycle-days">' + esc(c.days_into) + 'd / ' + esc(c.days_to_next) + 'd</span>',
        '</div>',
      ].join('');
    });
    return [
      '<div class="td-cycles">',
      '<div class="td-cycles-title">Planetary Cycles</div>',
      rows.join(''),
      '</div>',
    ].join('');
  }

  function renderCard(thing) {
    var gv = thing.gem_values || {};
    var pearl  = gv.turquoise || gv.pearl || null;
    var onyx   = gv.morganite || gv.onyx || thingSlug;
    var sap    = gv.sapphire || '';
    var em     = gv.emerald || {};
    var sacredDay = em['sacred-day'] != null ? em['sacred-day'] : null;

    var title = (pearl && pearl.title) ? pearl.title
              : (pearl && typeof pearl === 'string') ? pearl.slice(0, 80)
              : onyx;

    var beingBase = location.protocol + '//' + location.host;

    var html = [
      '<a class="td-back-link" href="' + esc(beingBase) + '">&#8592; ' + esc(location.hostname) + '</a>',
      '<div class="td-kind">' + esc(sap) + '</div>',
      '<div class="td-title">' + esc(title) + '</div>',
      renderBody(pearl),
    ];

    if (pearl && Array.isArray(pearl.cycles)) {
      html.push(renderCycles(pearl.cycles));
    }

    var metaItems = [];
    if (sacredDay != null) metaItems.push('sacred day <span>' + esc(sacredDay) + '</span>');
    if (pearl && pearl.journey_progress != null) {
      metaItems.push('journey <span>' + Math.round(pearl.journey_progress * 100) + '%</span>');
    }
    if (pearl && pearl.days_remaining != null) {
      metaItems.push('remaining <span>' + esc(pearl.days_remaining) + 'd</span>');
    }
    if (thing.created_at) {
      var d = new Date(thing.created_at);
      metaItems.push('recorded <span>' + d.toLocaleDateString() + '</span>');
    }

    if (metaItems.length) {
      html.push(
        '<div class="td-meta">',
        metaItems.map(function(m) { return '<div class="td-meta-item">' + m + '</div>'; }).join(''),
        '</div>'
      );
    }

    return '<div class="td-card">' + html.join('') + '</div>';
  }

  function renderError(msg) {
    return '<div class="td-card"><div class="td-error">' + esc(msg) + '</div></div>';
  }

  // ── injection ─────────────────────────────────────────────────────────────

  function inject(html) {
    var bpCard = document.querySelector('#being-profile .bp-card');
    if (!bpCard) return false;

    var existing = document.getElementById('thing-detail-card');
    if (existing) existing.remove();

    var wrapper = document.createElement('div');
    wrapper.id = 'thing-detail-card';
    wrapper.innerHTML = html;

    bpCard.parentNode.insertBefore(wrapper, bpCard.nextSibling);
    return true;
  }

  // ── fetch + boot ──────────────────────────────────────────────────────────

  function renderPulseDayCard() {
    var state = window.PULSE_STATE;
    var day = window.PULSE_DAY;
    var beingBase = location.protocol + '//' + location.host;
    var html = [
      '<a class="td-back-link" href="' + esc(beingBase) + '">&#8592; ' + esc(location.hostname) + '</a>',
      '<div class="td-title">Day ' + esc(String(day).padStart(5, '0')) + '</div>',
    ];
    // Cycles are shown in SubuGlass when PULSE_DAY is set — skip duplicate here.
    var metaItems = [];
    if (day != null) metaItems.push('sacred day <span>' + esc(String(day)) + '</span>');
    if (state && state.journey_progress != null)
      metaItems.push('journey <span>' + Math.round(state.journey_progress * 100) + '%</span>');
    if (state && state.days_remaining != null)
      metaItems.push('remaining <span>' + esc(String(state.days_remaining)) + 'd</span>');
    var dayThings = Array.isArray(window.PULSE_THINGS) ? window.PULSE_THINGS : [];
    if (dayThings.length) {
      html.push('<div class="td-cycles" style="margin-top:var(--space-6, 1.5rem)">');
      html.push('<div class="td-cycles-title">Day ' + esc(String(day)) + ' Things</div>');
      dayThings.forEach(function(t) {
        var gv = t.gem_values || {};
        var onyx = gv.morganite || gv.onyx || '';
        var sap = gv.sapphire || '';
        var _b = gv.turquoise || gv.pearl;
        var title = (_b && _b.title) ? _b.title : onyx;
        html.push('<div class="td-cycle-row" style="margin-bottom:var(--space-2, 0.5rem);flex-wrap:wrap">',
          '<span class="td-cycle-sym">·</span>',
          '<span class="td-cycle-name">' + esc(sap) + '</span>',
          '<span style="flex:1;color:var(--text);font-size:var(--font-size-sm, 0.8rem)">' + esc(title) + '</span>',
          '</div>');
      });
      html.push('</div>');
    }
    inject('<div class="td-card">' + html.join('') + '</div>');
    if (metaItems.length) {
      var metaHtml = '<div class="td-meta" style="margin-top:var(--space-1, 0.3rem);padding-top:0;border-top:none;justify-content:center;text-align:center">'
        + '<i class="ph ph-dna" style="opacity:0.7"></i>'
        + '<span style="margin:0 0.3em /* token: art */;opacity:0.4">&rarr;</span>'
        + '<i class="ph ph-database" style="opacity:0.7"></i>'
        + '<span style="margin:0 0.5em /* token: art */;opacity:0.25">&middot;</span>'
        + metaItems.map(function(m) { return '<div class="td-meta-item">' + m + '</div>'; }).join('')
        + '</div>';
      injectMetaIntoDayHeader(metaHtml);
    }
  }

  function injectMetaIntoDayHeader(metaHtml) {
    function doInject() {
      var header = document.querySelector('#being-profile .bp-day-header');
      if (!header) return false;
      if (header.querySelector('.td-meta')) return true;
      var el = document.createElement('div');
      el.innerHTML = metaHtml;
      while (el.firstChild) header.appendChild(el.firstChild);
      return true;
    }
    if (doInject()) return;
    var obs = new MutationObserver(function(_, o) {
      if (doInject()) o.disconnect();
    });
    obs.observe(document.body, { childList: true, subtree: true });
    setTimeout(function() { obs.disconnect(); }, 5000);
  }

  function fetchAndRender() {
    fetch('/api/things/' + encodeURIComponent(thingId))
      .then(function(r) { return r.json(); })
      .then(function(resp) {
        if (!resp.sacred || !resp.data) {
          inject(renderError('Thing not found.'));
          return;
        }
        var thing = resp.data;
        var vis = (thing.gem_values && thing.gem_values.amethyst && thing.gem_values.amethyst.visibility) || '';
        if (vis && vis !== 'public') {
          inject(renderError('This Thing is not public.'));
          return;
        }
        inject(renderCard(thing));
      })
      .catch(function() {
        inject(renderError('Could not load Thing.'));
      });
  }

  function waitForCard(cb) {
    var bpCard = document.querySelector('#being-profile .bp-card');
    if (bpCard) { cb(); return; }

    var obs = new MutationObserver(function(_, o) {
      if (document.querySelector('#being-profile .bp-card')) {
        o.disconnect();
        cb();
      }
    });
    obs.observe(document.body, { childList: true, subtree: true });

    setTimeout(function() {
      obs.disconnect();
      var world = document.getElementById('world');
      if (world && !document.getElementById('thing-detail-card')) {
        var wrapper = document.createElement('div');
        wrapper.id = 'thing-detail-card';
        wrapper.innerHTML = renderError('Profile did not load.');
        world.prepend(wrapper);
      }
    }, 3000);
  }

  waitForCard(fetchAndRender);
})();
```
