---
Name: dev-overlay
Kind: chip
Body:
  title: dev-overlay
Mark:
  content_type: application/javascript
Data:
  load_order: 5
Loc:
  world:
  - portal
  - cosmostack
  - being
  - vessel
  - decks
Time:
  edited: 1797953211
Access:
  tags:
  - init
  - dev
  - overlay
  visibility: public
Link:
  summoner: lumen
---

# dev-overlay

The exact body served at `/init/chips/dev-overlay.js`.

```javascript
// HexJourney — the node's PRIMARY journey (genesis, length), shared by every
// chip that counts sacred days (Day 00543; journeys are Things, migration
// 017). Defined identically in each such chip; the first to load creates it.
// Day = whole local days since genesis (local midnight, like the server's
// configured-timezone count). Until /api/pulse/journeys answers, the
// built-in calendar (2025-06-08, 10000) stands in — same as the server's.
window.HexJourney = window.HexJourney || (function () {
  var st = { name: 'saturn-return', genesis: '2025-06-08', length: 10000, loaded: false };
  st.genesisMs = function () {
    var a = String(st.genesis).split('-');
    return new Date(+a[0], +a[1] - 1, +a[2]).getTime();
  };
  st.dayOf = function (d) {
    var mid = new Date(d.getFullYear(), d.getMonth(), d.getDate()).getTime();
    return Math.round((mid - st.genesisMs()) / 86400000);     // round: DST-safe
  };
  st.day = function () { return Math.max(0, st.dayOf(new Date())); };
  st.ready = fetch('/api/pulse/journeys', { credentials: 'same-origin' })
    .then(function (r) { return r.ok ? r.json() : null; })
    .then(function (j) {
      var list = (j && j.journeys) || [];
      var p = list.filter(function (x) { return x.primary; })[0] || list[0];
      if (p && p.genesis) { st.name = p.name; st.genesis = p.genesis; st.length = p.length || null; st.loaded = true; }
      return st;
    })
    .catch(function () { return st; });
  return st;
})();

// init-dev-overlay.js — ?dev panel showing chips, API calls, gems, Sacred Day
// Activated by ?dev in URL. Renders fixed panel with:
//   • All chips loaded on the page (from /api/things/:world/chips manifest)
//   • Recent API endpoints (instruments window.fetch)
//   • gem_values exposed via window.__hexGems
//   • Sacred Day + system time (live)
//
// Also draws colored dashed outlines around the DOM regions each chip controls,
// with a small label above each region showing the chip name. The outlines
// track scroll/resize and refresh every second to follow late DOM mutations.

(function() {
  var swatch = window.swatch || function (n) { return getComputedStyle(document.documentElement).getPropertyValue((/^\d{3}_\d{2}-/.test(n) ? '--color-' : '--swatch-') + n).trim(); };
  var params = new URLSearchParams(location.search);
  // 2D x-ray = chips + their divs. Activates on bare ?lmnl, ?lmnl=2d, or legacy ?dev.
  // (?lmnl=3d is the 3D wireframe x-ray only — not this overlay.)
  var lmnlVal = params.has("lmnl") ? (params.get("lmnl") || "").toLowerCase()
              : (params.has("dev") ? "2d" : null);
  if (lmnlVal !== "" && lmnlVal !== "2d") return;

  // Sacred day from the primary journey (HexJourney, below the IIFE guard
  // it's defined at the top of this chip). Was a "calibrated" epoch
  // (1749400000 = 2025-06-08 16:26 UTC) that flipped days mid-afternoon.
  function sacredDay() { return window.HexJourney.day(); }

  var apiCalls = [];
  var MAX_CALLS = 30;
  var origFetch = window.fetch.bind(window);
  window.fetch = function(input, init) {
    var url = typeof input === "string" ? input : (input && input.url) || "";
    var method = (init && init.method) || (typeof input !== "string" && input && input.method) || "GET";
    var t0 = performance.now();
    return origFetch(input, init).then(function(res) {
      apiCalls.unshift({ method: method, url: url, status: res.status, ms: Math.round(performance.now() - t0), at: Date.now() });
      if (apiCalls.length > MAX_CALLS) apiCalls.length = MAX_CALLS;
      schedulePaint();
      return res;
    }, function(err) {
      apiCalls.unshift({ method: method, url: url, status: "ERR", ms: Math.round(performance.now() - t0), at: Date.now() });
      if (apiCalls.length > MAX_CALLS) apiCalls.length = MAX_CALLS;
      schedulePaint();
      throw err;
    });
  };

  var chips = [];
  var manifestCid = null;
  function loadManifest() {
    var world = window.WORLD_NAME || params.get("world") || "cosmostack";
    return origFetch("/api/things/" + encodeURIComponent(world) + "/chips")
      .then(function(r) { return r.ok ? r.json() : { chips: [] }; })
      .then(function(m) {
        chips = (m && m.chips) || [];
        manifestCid = (m && m.cid) || null;
        schedulePaint();
        paintOutlines();
      })
      .catch(function() { chips = []; });
  }

  function exposeGems() {
    if (!window.__hexGems) window.__hexGems = {};
    var g = window.__hexGems;
    g.WORLD_NAME = window.WORLD_NAME || null;
    g.BEING_RINGS = window.BEING_RINGS || null;
    g.BEING_NAME = window.BEING_NAME || null;
    g.PALETTE = window.PALETTE || null;
    g.hexcube = (typeof hexcube !== "undefined") ? hexcube : null;
    g.boardMode = (typeof boardMode !== "undefined") ? boardMode : null;
    return g;
  }

  function fmtBytes(n) {
    if (n == null) return "—";
    if (n < 1024) return n + "B";
    if (n < 1024 * 1024) return (n / 1024).toFixed(1) + "K";
    return (n / 1024 / 1024).toFixed(2) + "M";
  }

  function escapeHtml(s) {
    return String(s == null ? "" : s)
      .replace(/&/g, "&amp;").replace(/</g, "&lt;").replace(/>/g, "&gt;")
      .replace(/"/g, "&quot;").replace(/'/g, "&#39;");
  }

  // ─── DOM region outlines ──────────────────────────────────────────────────
  // Each chip's visible footprint, by chip name. Chips not listed (styles, icons,
  // state, palette, themes, audioreactor, gtm) have no DOM region — skipped.
  // A chip can also self-register a region by stamping `data-chip="<name>"`
  // on its root element; that selector is always tried as a fallback.
  var CHIP_REGIONS = {
    "init-runeboard":              ["#runeboard"],
    "init-runeboard-scaffold":     ["#runeboard"],
    "init-runeboard-path-web":     ["#surface-indicator", "#addr-grid"],
    "init-being-profile":          ["#world", ".being-profile"],
    "init-dev-overlay":            ["#dev-overlay"],
    "init-terminal":               ["#terminal-container", "#terminal"],
    "init-shell":                  ["#shell", "#world"],
    "init-keymap":                 ["#kb-panel"],
    "init-portal":                 ["#portal-canvas", "#world"],
    "init-cosmostack":             ["#cosmostack-canvas", "#world"],
  };

  var OUTLINE_COLORS = [
    swatch('grey-8'), swatch('grey-9'), swatch('grey-10'), swatch('grey-8'),
    swatch('page-accent'), swatch('page-link'), swatch('page-border'), swatch('chrome-success'),
    swatch('grey-7'), swatch('grey-8'), swatch('grey-9'), swatch('grey-8')
  ];
  function colorForChip(name) {
    var hash = 0;
    for (var i = 0; i < name.length; i++) hash = (hash * 31 + name.charCodeAt(i)) | 0;
    return OUTLINE_COLORS[Math.abs(hash) % OUTLINE_COLORS.length];
  }

  var outlineEls = [];
  function clearOutlines() {
    outlineEls.forEach(function(el) { try { el.remove(); } catch (e) {} });
    outlineEls = [];
  }

  function drawOutline(el, name, color) {
    if (!el) return;
    if (el.id === "dev-overlay") return; // never outline the panel itself
    var rect = el.getBoundingClientRect();
    if (rect.width === 0 && rect.height === 0) return;

    var ov = document.createElement("div");
    ov.className = "dev-chip-outline";
    ov.style.cssText = [
      "position:fixed",
      "left:" + rect.left + "px",
      "top:" + rect.top + "px",
      "width:" + rect.width + "px",
      "height:" + rect.height + "px",
      "border:var(--border-thick, 2px) dashed " + color,
      "pointer-events:none",
      // The runeboard floats above the feed; its outline rides above the other
      // chip outlines so the feed's dashed box never sits on top of it.
      "z-index:" + (name === "init-runeboard_II" ? "100001" : "99998"),
      "box-sizing:border-box"
    ].join(";");

    var lbl = document.createElement("span");
    lbl.textContent = name;
    lbl.style.cssText = [
      "position:absolute",
      "top:-14px", "left:-2px",
      "background:" + color, "color:var(--swatch-grey-0, #000)",
      "font:9px/1.2 'SF Mono',Menlo,monospace",
      "padding:var(--space-px, 1px) var(--space-1, 4px)", "border-radius: var(--radius-xs, 2px)",
      "white-space:nowrap"
    ].join(";");
    ov.appendChild(lbl);

    document.body.appendChild(ov);
    outlineEls.push(ov);
  }

  function paintOutlines() {
    clearOutlines();
    if (!chips || chips.length === 0) return;
    // Lift the runeboard above the feed's dashed x-ray outline (which spans #world
    // at z 99998). Its own outline (100001) still rides on top.
    var rb = document.getElementById("rb2");
    if (rb) rb.style.zIndex = "100000";
    chips.forEach(function(c) {
      var name = c.name || "";
      if (!name) return;
      var sels = (CHIP_REGIONS[name] || []).slice();
      sels.push('[data-chip="' + name + '"]');
      var color = colorForChip(name);
      sels.forEach(function(sel) {
        try {
          document.querySelectorAll(sel).forEach(function(el) {
            drawOutline(el, name, color);
          });
        } catch (e) {}
      });
    });
  }

  // The element a chip is actually mounted in: its declared regions first,
  // then any element stamped data-chip="<name>". Described as tag#id.class.
  function mountedInto(name) {
    var sels = (CHIP_REGIONS[name] || []).slice();
    sels.push('[data-chip="' + name + '"]');
    for (var i = 0; i < sels.length; i++) {
      var el = null;
      try { el = document.querySelector(sels[i]); } catch (e) {}
      if (el) {
        var cls = (el.className && typeof el.className === 'string') ? '.' + el.className.trim().split(/\s+/)[0] : '';
        return el.tagName.toLowerCase() + (el.id ? '#' + el.id : '') + (el.id ? '' : cls);
      }
    }
    return '';
  }

  var outlinesQueued = false;
  function scheduleOutlines() {
    if (outlinesQueued) return;
    outlinesQueued = true;
    requestAnimationFrame(function() { outlinesQueued = false; paintOutlines(); });
  }

  function ensurePanel() {
    var p = document.getElementById("dev-overlay");
    if (p) return p;
    p = document.createElement("div");
    p.id = "dev-overlay";
    p.style.cssText = [
      "position:fixed", "top:8px", "right:8px", "width:360px", "max-height:80vh",
      "overflow:auto", "background:color-mix(in srgb, var(--swatch-grey-2, #121212) 92%, transparent)", "color:var(--swatch-page-text)",
      "font:11px/1.4 'SF Mono',Menlo,monospace", "border:var(--border-thin, 1px) solid var(--swatch-page-border)",
      "border-radius: var(--radius-md, 6px)", "padding:var(--space-2, 8px) var(--space-2-5, 10px)", "z-index:var(--z-max, 99999)",
      "box-shadow:var(--shadow-1, 0 4px 16px rgba(0,0,0,0.5))"
    ].join(";");
    document.body.appendChild(p);
    return p;
  }

  var paintQueued = false;
  function schedulePaint() {
    if (paintQueued) return;
    paintQueued = true;
    requestAnimationFrame(function() { paintQueued = false; paint(); });
  }

  function paint() {
    var gems = exposeGems();
    var sd = sacredDay();
    var now = new Date().toISOString().replace("T", " ").substring(0, 19);
    var world = window.WORLD_NAME || "(unset)";

    var chipsHtml = chips.length === 0
      ? '<div style="opacity:0.5">no manifest (loading…)</div>'
      : chips.map(function(c, i) {
          var lo = (c.load_order != null) ? c.load_order : "—";
          var bw = fmtBytes(c.byte_weight);
          var name = c.name || c.url || ("chip#" + i);
          var color = colorForChip(name);
          var hasRegion = !!CHIP_REGIONS[name];
          // dev-chip-diagnostics (Day 00562): the chip's own build id (body md5,
          // from the manifest) and the element it ACTUALLY mounted into — the
          // first region selector that matches now, or — if none does.
          var mounted = mountedInto(name);
          return '<div style="display:flex;gap:var(--space-1-5, 6px);border-bottom:var(--border-thin, 1px) solid var(--swatch-grey-3, #222);align-items:center">'
               + '<span style="display:inline-block;width:8px;height:8px;background:' + (mounted ? color : 'transparent') + ';border:var(--border-thin, 1px) solid ' + color + ';border-radius:var(--radius-xs, 1px);flex:0 0 auto"></span>'
               + '<span style="color:var(--swatch-things-segment);width:28px">' + escapeHtml(lo) + '</span>'
               + '<span style="flex:1;color:var(--swatch-page-text)">' + escapeHtml(name)
               + ' <span style="color:var(--swatch-grey-7, #888)">' + escapeHtml(c.build || '') + '</span>'
               + ' <span style="color:var(--swatch-page-link)">' + escapeHtml(mounted || '—') + '</span></span>'
               + '<span style="color:var(--swatch-grey-7, #888);width:48px;text-align:right">' + escapeHtml(bw) + '</span>'
               + '</div>';
        }).join("");

    var apiHtml = apiCalls.length === 0
      ? '<div style="opacity:0.5">no API calls yet</div>'
      : apiCalls.map(function(c) {
          var color = (c.status >= 200 && c.status < 300) ? swatch('chrome-success')
                    : (c.status === "ERR") ? swatch('grey-7') : swatch('page-accent');
          return '<div style="display:flex;gap:var(--space-1-5, 6px);border-bottom:var(--border-thin, 1px) solid var(--swatch-grey-3, #222)">'
               + '<span style="color:' + color + ';width:36px">' + escapeHtml(c.status) + '</span>'
               + '<span style="color:var(--swatch-page-link);width:36px">' + escapeHtml(c.method) + '</span>'
               + '<span style="flex:1;color:var(--swatch-page-text);overflow:hidden;text-overflow:ellipsis;white-space:nowrap">' + escapeHtml(c.url) + '</span>'
               + '<span style="color:var(--swatch-grey-7, #888);width:40px;text-align:right">' + c.ms + 'ms</span>'
               + '</div>';
        }).join("");

    var gemKeys = Object.keys(gems);
    var gemsHtml = gemKeys.map(function(k) {
      var v = gems[k];
      var t = (v == null) ? "null" : (Array.isArray(v) ? "array(" + v.length + ")" : typeof v);
      return '<div><span style="color:var(--swatch-page-accent)">' + escapeHtml(k) + '</span> '
           + '<span style="color:var(--swatch-grey-7, #888)">' + escapeHtml(t) + '</span></div>';
    }).join("");

    var inner =
        '<div style="margin-bottom:var(--space-1-5, 6px);color:var(--swatch-grey-7, #888)">'
      +   'Sacred Day <span style="color:var(--swatch-things-segment)">' + sd + '</span> · ' + escapeHtml(now)
      + '</div>'
      + '<div style="margin-bottom:var(--space-1, 4px);color:var(--swatch-page-border)">CHIPS (' + chips.length + ')'
      + (manifestCid ? ' <span style="color:var(--swatch-grey-7, #888)">cid:</span><span style="color:var(--swatch-things-segment)" id="dev-cid">' + escapeHtml(manifestCid) + '</span>' : '')
      + '</div>'
      + chipsHtml
      + '<div style="margin:var(--space-2, 8px) 0 var(--space-1, 4px);color:var(--swatch-page-border)">API CALLS (' + apiCalls.length + ')</div>'
      + apiHtml
      + '<div style="margin:var(--space-2, 8px) 0 var(--space-1, 4px);color:var(--swatch-page-border)">GEMS · window.__hexGems</div>'
      + gemsHtml;

    // ?dev now lives ONLY in the runeboard's Portal text view (#rb2-dev-slot) —
    // the floating popup is retired (it stole clicks, e.g. selecting the cid).
    var fixed = document.getElementById("dev-overlay");
    if (fixed) fixed.remove();
    var slot = document.getElementById("rb2-dev-slot");
    if (!slot) return;  // no slot yet — the Portal text view will mount it
    slot.innerHTML = '<div style="color:var(--swatch-page-border);margin-bottom:var(--space-1, 4px)">◇ DEV ' + escapeHtml(world) + '</div>' + inner;
  }
  // Let the runeboard trigger a repaint once it has mounted the dev slot.
  window.__devRepaint = schedulePaint;

  function start() {
    ensurePanel();
    paint();
    loadManifest();
    setInterval(schedulePaint, 1000);
    setInterval(scheduleOutlines, 1000);
    window.addEventListener("scroll", scheduleOutlines, true);
    window.addEventListener("resize", scheduleOutlines);
  }

  if (document.readyState === "loading") {
    document.addEventListener("DOMContentLoaded", start);
  } else {
    start();
  }

  console.log("◇ Dev overlay active — Sacred Day", sacredDay());
})();
```
