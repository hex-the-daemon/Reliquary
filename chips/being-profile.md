---
Name: being-profile
Kind: chip
Body:
  title: being-profile
Mark:
  category: general
  content_type: application/javascript
  is_active: true
  type: vanilla_js
Data:
  load_order: 202
Loc:
  world:
  - all
Time:
  edited: 1797928926
Access:
  visibility: public
Link:
  summoner: forge
---

# being-profile

The exact body served at `/init/chips/being-profile.js`.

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

// being-profile.js — Reusable Being profile chip
// Being-aware: resolves subdomain → Being → profile + public Things
// Section 1: Links (from nerve config)
// Section 2: Things (public Things feed, with Ring tabs)
(function() {
  var swatch = window.swatch || function (n) { return getComputedStyle(document.documentElement).getPropertyValue((/^\d{3}_\d{2}-/.test(n) ? '--color-' : '--swatch-') + n).trim(); };
  'use strict';

  // Collapse step: being pages share the world-feed card chrome. One
  // stylesheet (init-feed-chrome) is the source of truth for card/stamp
  // rules; being-profile keeps only what's genuinely being-page-specific.
  if (!document.querySelector('link[href="/init/chips/feed-chrome.css"]')) {
    const fcLink = document.createElement('link');
    fcLink.rel = 'stylesheet';
    fcLink.href = '/init/chips/feed-chrome.css';
    document.head.appendChild(fcLink);
  }

  const host = location.hostname;
  const parts = host.split('.');
  let beingName = window.BEING_NAME || (parts.length > 2 ? parts[0] : null);
  let beingHost = host;

  // ── Thing Lens deep-link (window.THING_LENS = { facet, uuid }) ─────────────
  // Maps the URL facet to the RB2 lens view, then opens the Thing in-place via
  // runeboard_II's window.rb2FocusThing once the feed has painted. One-shot.
  const BP_LENS_VIEW = { video: 'text', pixels: '2d', '2d': '2d', '3d': '3d', text: 'text', audio: 'text' };
  let __bpDeepLinked = false;
  function maybeThingLensDeepLink() {
    const lens = window.THING_LENS || {};
    if (__bpDeepLinked || !lens.uuid) return;
    __bpDeepLinked = true;
    const view = lens.facet ? BP_LENS_VIEW[lens.facet] : undefined;
    let tries = 0;
    (function attempt() {
      if (typeof window.rb2FocusThing === 'function') {
        window.rb2FocusThing(lens.uuid, view);
      } else if (tries++ < 40) {
        setTimeout(attempt, 100);
      }
    })();
  }

  // being.hexcraft.dev is a reserved tester — no being named "being" can exist.
  // Load profile from ?b=<name> query param instead.
  if (beingName === 'being') {
    const bParam = new URLSearchParams(location.search).get('b');
    if (!bParam) return;
    beingName = bParam;
    beingHost = bParam + '.' + parts.slice(1).join('.');
  }

  const handle = '@' + beingHost;

  // Skip on system/portal subdomains — only run on actual being subdomains
  const SYSTEM_SUBDOMAINS = ['www', 'api', 'static', 'cdn', 'admin', 'dev'];
  if (!beingName || SYSTEM_SUBDOMAINS.includes(beingName.toLowerCase())) return;

  // Being-specific light palette bg — very light tint of each being's accent.
  // Applied as --being-bg-light on :root so html.bp-palette-light picks it up.
  var BEING_LIGHT_BG = { hex: swatch('grey-11') };
  if (BEING_LIGHT_BG[beingName]) {
    document.documentElement.style.setProperty('--being-bg-light', BEING_LIGHT_BG[beingName]);
  }

  // Diagnostic counter — every IIFE invocation increments and tags itself
  // with a stable id. Logging includes the run id everywhere so we can
  // correlate which run actually reached fetchThings, painted the feed,
  // and won the __bpBooted race. Without this, multi-run boot bugs are
  // invisible from the console because every log line looks the same.
  window.__bpRunCount = (window.__bpRunCount || 0) + 1;
  var __bpRun = window.__bpRunCount;
  console.log('[bp #' + __bpRun + '] IIFE start, host=' + host + ', booted=' + !!window.__bpBooted);

  // Auth state — owner-of-this-page sees private Things, anon sees public only.
  // The cookie is set by init-terminal.setAuth() on this same origin, so it's
  // automatically forwarded to /api/things via fetch's same-origin credentials.
  // We mirror it here so the chip can swap query params + UI affordances based
  // on whether someone is logged in. Server-side the sift handler still
  // enforces public-only for non-owners, so this is presentation-only.
  //
  // Traveler tokens (`scrd_trav_*`) are the anonymous identity the WS hands
  // out on every fresh handshake. Treating them as authed makes the page
  // light up `.bp-authed` for visitors who never logged in — and worse, makes
  // /logout look broken: the WS replants a Traveler cookie on reconnect, so
  // the next isAuthed() call still returns true. Match by prefix and reject.
  function isAuthed() {
    var m = /(?:^|;\s*)hex_session=([^;]+)/.exec(document.cookie || '');
    if (!m) return false;
    var token = decodeURIComponent(m[1]);
    if (!token || token.indexOf('scrd_trav_') === 0) return false;
    return true;
  }

  // Rings the chip uses for the tab bar.
  //   Shape: [{ id, onyx, subtitle }, ...]
  // Initially seeded from `window.BEING_RINGS`, which serve_being_page()
  // injects into the HTML for fast first-paint. That server-rendered list is
  // computed without auth context (no cookie at HTML render time on the
  // legacy path), so on a being page after login it would otherwise show a
  // public-only set of tabs. reloadRings() refetches with the cookie and
  // replaces this list, so the owner sees their private-only Rings too.
  let beingRings = Array.isArray(window.BEING_RINGS) ? window.BEING_RINGS.slice() : [];

  // kebab-case → "Title Case". Used for ring tab labels so they stay short
  // and consistent regardless of how verbose pearl.title got.
  function prettifyOnyx(s) {
    if (!s) return '';
    return String(s)
      .split(/[-_\s]+/)
      .filter(Boolean)
      .map(w => w.charAt(0).toUpperCase() + w.slice(1))
      .join(' ');
  }
  function ringLabel(ring) {
    return prettifyOnyx(ring.morganite || ring.onyx || '')
        || (ring.subtitle || ring.title || '')
        || ring.id.slice(0, 8);
  }
  function ringSubtitle(ring) {
    return ring.subtitle || ring.title || '';
  }

  // Find or create container
  let container = document.getElementById('being-profile');
  if (!container) {
    container = document.createElement('div');
    container.id = 'being-profile';
    const world = document.getElementById('world');
    if (world) {
      world.prepend(container);
    } else {
      document.body.prepend(container);
    }
  }

  // Shared feed chrome (.bp-item/.bp-feed grid, glass lid, stamp, scroll
  // typography) — same stylesheet World Feed pages opt into via thing-feed-
  // shared.js, loaded before this chip on every page that needs it.
  if (window.ThingFeedShared) window.ThingFeedShared.injectFeedChromeStyles();

  // Inject styles
  const style = document.createElement('style');
  style.textContent = `
    /* Being page — body scrolls, no overflow div */
    body { overflow: auto !important; height: auto !important; min-height: 100dvh; }
    :is(#being-profile, .bp-scope) {
      width: 100%;
      position: relative;
      margin-bottom: var(--space-page-tail, 4rem);
    }
    /* The 4rem page-tail belongs to PAGE-level scopes only — bp-scope
       wrappers inside the runeboard mylar are content, not pages. */
    #rb2 .bp-scope, #rb2-mylar-fs, #rb2-mylar-fs .bp-scope { margin-bottom: 0; }
    :is(#being-profile, .bp-scope) .bp-card {
      background: var(--swatch-grey-2, #121212);
      border: var(--border-thin, 1px) solid color-mix(in srgb, var(--swatch-grey-6, #707070) 55%, transparent);
      box-shadow: 0 0 14px rgba(112,112,112,0.35), 0 0 32px rgba(112,112,112,0.15), inset 0 0 10px rgba(112,112,112,0.06) /* token: art */;
      border-radius: var(--radius-xl, 12px);
      padding: var(--space-14, 3.5rem) var(--space-12, 3rem);
      text-align: center;
      box-shadow: 0 4px 24px rgba(112,112,112,0.15) /* token: art */;
      position: relative;
      z-index: calc(var(--z-dropdown, 10) + 10);
      margin-top: 242px /* token: art */;
      max-width: 96vw;
      margin-left: auto;
      margin-right: auto;
    }
    :is(#being-profile, .bp-scope) .bp-name { color: var(--accent); font-family: var(--font-family-display, 'dazzle-unicase', sans-serif); font-size: var(--font-size-2xl, 1.75rem); font-weight: var(--font-weight-bold, 700); letter-spacing: var(--tracking-wide, 0.04em); margin-bottom: var(--space-2, 0.5rem) }
    :is(#being-profile, .bp-scope) .bp-handle { color: var(--link); font-size: var(--font-size-label, 0.9rem); margin-bottom: var(--space-1, 0.25rem) }
    /* Auth indicator — subtle dot beside the handle, only visible when the
       hex_session cookie is present. Signals "you're seeing your private
       feed, not the public one" without shouting. */
    :is(#being-profile, .bp-scope) .bp-auth-dot {
      display: none;
      margin-left: var(--space-1-5, 0.4rem);
      color: var(--swatch-chrome-success);
      font-size: var(--font-size-xs, 0.65rem);
      vertical-align: middle;
      text-shadow: 0 0 6px rgba(139,139,139,0.7);
    }
    :is(#being-profile, .bp-scope).bp-authed .bp-auth-dot { display: inline; }
    :is(#being-profile, .bp-scope) .bp-bio { color: var(--muted, #888); font-size: var(--font-size-label, 0.9rem); line-height: 1.5 }
    :is(#being-profile, .bp-scope) .bp-did { color: var(--swatch-grey-4, #444); font-size: var(--font-size-caption, 0.7rem); margin-top: 0; margin-bottom: var(--space-4, 1rem); word-break: break-all }
    :is(#being-profile, .bp-scope) .bp-section { text-align: left }
    :is(#being-profile, .bp-scope) #bp-things-section { position: relative; z-index: 1; margin-top: 0; }
    :is(#being-profile, .bp-scope) .bp-section-title { color: var(--accent); font-family: var(--font-family-display, 'dazzle-unicase', sans-serif); font-size: var(--font-size-md, 0.95rem); margin-bottom: var(--space-3, 0.75rem); text-transform: uppercase; letter-spacing: var(--tracking-wider, 0.08em) }
    /* sbf-001 (DAW): Timeline transport — sits between Ring tabs and feed.
       Single-track for v1; multi-track Calendar DAW lives in sacred-calendars. */
    :is(#being-profile, .bp-scope) .bp-timeline {
      margin: var(--space-1-5, 0.4rem) 0 var(--space-4, 1rem);
      font-family: var(--font-family-display, 'dazzle-unicase', sans-serif);
      font-size: var(--font-size-caption, 0.7rem);
      color: var(--swatch-grey-7, #888);
      letter-spacing: var(--tracking-wide, 0.04em);
      user-select: none;
    }
    :is(#being-profile, .bp-scope) .bp-tl-transport {
      display: flex;
      justify-content: space-between;
      align-items: center;
      gap: var(--space-2, 0.5rem);
      margin-bottom: var(--space-1-5, 0.4rem);
      flex-wrap: wrap;
    }
    :is(#being-profile, .bp-scope) .bp-tl-seek,
    :is(#being-profile, .bp-scope) .bp-tl-zoom { display: flex; gap: var(--space-1, 0.3rem) }
    /* sbf-010: all transport + zoom buttons are icon-only — share styling. */
    :is(#being-profile, .bp-scope) .bp-tl-btn,
    :is(#being-profile, .bp-scope) .bp-tl-zbtn {
      background: transparent;
      color: var(--swatch-grey-7, #888);
      border: var(--border-thin, 1px) solid var(--swatch-grey-3, #272727);
      border-radius: var(--radius-sm, 3px);
      padding: var(--space-1, 0.25rem) var(--space-2, 0.45rem);
      font-family: inherit;
      font-size: var(--font-size-md, 0.95rem);
      line-height: 1;
      letter-spacing: var(--tracking-wide, 0.05em);
      cursor: pointer;
      transition: all var(--duration-fast, 0.15s);
      display: inline-flex;
      align-items: center;
      justify-content: center;
    }
    :is(#being-profile, .bp-scope) .bp-tl-btn:hover,
    :is(#being-profile, .bp-scope) .bp-tl-zbtn:hover {
      border-color: var(--link);
      color: var(--link);
    }
    :is(#being-profile, .bp-scope) .bp-tl-now {
      color: var(--accent);
      border-color: color-mix(in srgb, var(--swatch-grey-8, #a7a7a7) 40%, transparent);
    }
    :is(#being-profile, .bp-scope) .bp-tl-zbtn.bp-tl-z-active {
      background: color-mix(in srgb, var(--swatch-grey-8, #a7a7a7) 10%, transparent);
      border-color: var(--link);
      color: var(--link);
    }
    :is(#being-profile, .bp-scope) .bp-tl-track {
      position: relative;
      height: 28px;
      background: var(--swatch-grey-2, #121212);
      border: var(--border-thin, 1px) solid var(--swatch-grey-3, #272727);
      border-radius: var(--radius-sm, 4px);
      overflow: hidden;
      cursor: crosshair;
    }
    :is(#being-profile, .bp-scope) .bp-tl-lane-label {
      position: absolute;
      left: 0.5rem;
      top: 50%;
      transform: translateY(-50%);
      color: var(--swatch-grey-6, #707070);
      font-size: var(--font-size-xs, 0.62rem);
      letter-spacing: var(--tracking-wider, 0.1em);
      pointer-events: none;
      z-index: 3;
      text-transform: uppercase;
    }
    /* sbf-006: density waveform — sits inside the track behind the green/
       purple wash so bar tone matches the segment it's under. */
    :is(#being-profile, .bp-scope) .bp-tl-density {
      position: absolute;
      inset: 0;
      pointer-events: none;
      z-index: 0;
    }
    :is(#being-profile, .bp-scope) .bp-tl-bar {
      position: absolute;
      bottom: 0;
      min-height: 2px;
      border-radius: var(--radius-xs, 1px) var(--radius-xs, 1px) 0 0;
      transition: height var(--duration-normal, 0.18s) ease-out, opacity var(--duration-normal, 0.18s) ease-out;
    }
    :is(#being-profile, .bp-scope) .bp-tl-bar-past   { background: color-mix(in srgb, var(--swatch-grey-7, #8b8b8b) 85%, transparent)  }
    :is(#being-profile, .bp-scope) .bp-tl-bar-today  { background: color-mix(in srgb, var(--swatch-grey-10, #e1e1e1) 95%, transparent); box-shadow: 0 0 4px rgba(225,225,225,0.6) /* token: art */ }
    :is(#being-profile, .bp-scope) .bp-tl-bar-future { background: color-mix(in srgb, var(--swatch-grey-6, #707070) 85%, transparent) }
    /* SubuGlass palette — past=foundation green, today=gold, future=purple. */
    :is(#being-profile, .bp-scope) .bp-tl-past {
      position: absolute;
      top: 0; bottom: 0; left: 0;
      background: linear-gradient(90deg, color-mix(in srgb, var(--swatch-grey-7, #8b8b8b) 10%, transparent), color-mix(in srgb, var(--swatch-grey-7, #8b8b8b) 28%, transparent));
    }
    :is(#being-profile, .bp-scope) .bp-tl-future {
      position: absolute;
      top: 0; bottom: 0;
      background: linear-gradient(90deg, color-mix(in srgb, var(--swatch-grey-6, #707070) 28%, transparent), color-mix(in srgb, var(--swatch-grey-6, #707070) 10%, transparent));
    }
    :is(#being-profile, .bp-scope) .bp-tl-today {
      position: absolute;
      top: 0; bottom: 0;
      background: color-mix(in srgb, var(--swatch-grey-10, #e1e1e1) 55%, transparent);
      box-shadow: 0 0 6px rgba(225,225,225,0.45) /* token: art */;
    }
    :is(#being-profile, .bp-scope) .bp-tl-playhead {
      position: absolute;
      top: -3px; bottom: -3px;
      width: 2px;
      background: var(--swatch-grey-10, #e1e1e1);
      box-shadow: 0 0 8px rgba(225,225,225,0.75) /* token: art */;
      z-index: 2;
      pointer-events: none;
    }
    :is(#being-profile, .bp-scope) .bp-tl-ruler {
      position: relative;
      height: 14px;
      margin-top: var(--space-0-5, 0.1rem);
    }
    :is(#being-profile, .bp-scope) .bp-tl-tick {
      position: absolute;
      top: 0;
      transform: translateX(-50%);
      color: var(--swatch-grey-5, #565656);
      font-size: var(--font-size-xs, 0.6rem);
      letter-spacing: var(--tracking-wide, 0.04em);
      white-space: nowrap;
    }
    :is(#being-profile, .bp-scope) .bp-tl-tick::before {
      content: '';
      display: block;
      width: 1px;
      height: 4px;
      background: var(--swatch-grey-3, #272727);
      margin: 0 auto var(--space-px, 1px);
    }
    /* sbf-009: kiloday overlay floats inside the bar at window center,
       falling onto the playhead when at NOW. Edge classes nudge the
       transform so the text doesn't clip when center is near 0% / 100%. */
    :is(#being-profile, .bp-scope) .bp-tl-overlay {
      position: absolute;
      top: 50%;
      transform: translate(-50%, -50%);
      padding: var(--space-px, 1px) var(--space-1-5, 6px);
      font-size: var(--font-size-caption, 0.7rem);
      letter-spacing: var(--tracking-wide, 0.06em);
      color: var(--swatch-grey-10, #e1e1e1);
      background: color-mix(in srgb, var(--swatch-grey-2, #121212) 85%, transparent);
      border: var(--border-thin, 1px) solid color-mix(in srgb, var(--swatch-grey-10, #e1e1e1) 45%, transparent);
      border-radius: var(--radius-sm, 3px);
      pointer-events: auto;
      cursor: pointer;
      z-index: 3;
      white-space: nowrap;
    }
    :is(#being-profile, .bp-scope) .bp-tl-overlay.bp-tl-overlay-l { transform: translate(0, -50%) }
    :is(#being-profile, .bp-scope) .bp-tl-overlay.bp-tl-overlay-r { transform: translate(-100%, -50%) }
    :is(#being-profile, .bp-scope) .bp-tl-overlay.bp-tl-overlay-confirm {
      background: var(--accent);
      color: var(--swatch-grey-0, #000);
      font-weight: var(--font-weight-bold, 700);
      letter-spacing: var(--tracking-wide, 0.05em);
    }
    :is(#being-profile, .bp-scope) .bp-tabs {
      display: flex;
      flex-wrap: wrap;
      gap: var(--space-1-5, 0.4rem);
      margin-bottom: var(--space-3-5, 0.85rem);
    }
    /* Rings section title sits on its own row with the tree-view toggle
       pushed to the right edge — keeps the toggle out of the wrapping
       tab row where it kept getting orphaned on a new line. */
    :is(#being-profile, .bp-scope) .bp-rings-title {
      display: flex;
      align-items: center;
      justify-content: space-between;
      gap: var(--space-2, 0.5rem);
    }
    :is(#being-profile, .bp-scope) .bp-rings-title .bp-tree-toggle {
      margin: 0;
      font-size: var(--font-size-caption, 0.75rem);
      padding: var(--space-1, 0.2rem) var(--space-2, 0.5rem);
    }
    :is(#being-profile, .bp-scope) .bp-tab {
      background: transparent;
      color: var(--link);
      border: var(--border-thin, 1px) solid var(--swatch-grey-3, #272727);
      border-radius: var(--radius-sm, 4px);
      padding: var(--space-1-5, 0.35rem) var(--space-3-5, 0.85rem);
      font-family: inherit;
      font-size: var(--font-size-sm, 0.8rem);
      cursor: pointer;
      transition: all var(--duration-normal, 0.2s);
      display: inline-flex;
      align-items: center;
      gap: var(--space-1-5, 0.35rem);
    }
    :is(#being-profile, .bp-scope) .bp-tab:hover { border-color: var(--link); background: color-mix(in srgb, var(--swatch-grey-8, #a7a7a7) 8%, transparent) }
    :is(#being-profile, .bp-scope) .bp-tab.bp-tab-active {
      background: color-mix(in srgb, var(--swatch-grey-8, #a7a7a7) 12%, transparent);
      border-color: var(--accent);
      color: var(--accent);
    }
    :is(#being-profile, .bp-scope) .bp-tab-icon { font-size: var(--font-size-md, 0.95rem); line-height: 1 }
    /* Small badge showing how many descendants live under a root tab when
       it's collapsed. Hidden inside an expanded case (children speak for
       themselves there). */
    :is(#being-profile, .bp-scope) .bp-tab-child-count {
      display: inline-block;
      font-size: var(--font-size-xs, 0.6rem);
      line-height: 1;
      padding: var(--space-px, 1px) var(--space-1, 4px);
      margin-left: var(--space-1, 0.25rem);
      border-radius: var(--radius-md, 6px);
      background: color-mix(in srgb, var(--swatch-grey-8, #a7a7a7) 18%, transparent);
      color: var(--swatch-grey-8, #aaa);
    }
    /* Expanded parent renders as a case: a single inline container that
       holds the parent label + child pills inline, in place of the parent's
       collapsed pill. Sits in the same .bp-tabs flex row, wrapping when
       the children overflow the viewport. */
    :is(#being-profile, .bp-scope) .bp-tab-case {
      display: inline-flex;
      align-items: center;
      flex-wrap: wrap;
      gap: var(--space-1-5, 0.35rem);
      padding: var(--space-1, 0.25rem) var(--space-2, 0.5rem);
      border: var(--border-thin, 1px) solid var(--accent);
      border-radius: var(--radius-lg, 8px);
      background: color-mix(in srgb, var(--swatch-grey-8, #a7a7a7) 7%, transparent);
      box-shadow: inset 0 0 0 1px rgba(167,167,167,0.08) /* token: art */;
    }
    /* Inside the case: parent label uses the accent color but no pill border,
       since the case itself is the visual container. Hover/active intensify
       the background instead of swapping borders. */
    :is(#being-profile, .bp-scope) .bp-tab.bp-case-label {
      border: none;
      background: transparent;
      color: var(--accent);
      font-weight: var(--font-weight-bold, 700);
      letter-spacing: var(--tracking-wide, 0.05em);
      text-transform: uppercase;
      padding: var(--space-1, 0.2rem) var(--space-1-5, 0.4rem);
      font-size: var(--font-size-sm, 0.78rem);
    }
    :is(#being-profile, .bp-scope) .bp-tab.bp-case-label:hover { background: color-mix(in srgb, var(--swatch-grey-8, #a7a7a7) 10%, transparent); border-color: transparent; }
    :is(#being-profile, .bp-scope) .bp-tab.bp-case-label.bp-tab-active {
      background: color-mix(in srgb, var(--swatch-grey-8, #a7a7a7) 22%, transparent);
      border-color: transparent;
      color: var(--accent);
    }
    /* Vertical separator between parent label and children. */
    :is(#being-profile, .bp-scope) .bp-case-sep {
      width: 1px;
      align-self: stretch;
      background: color-mix(in srgb, var(--swatch-grey-8, #a7a7a7) 35%, transparent);
      margin: var(--space-0-5, 2px) 0;
    }
    /* Children pills inside the case. Smaller than top-row tabs. */
    :is(#being-profile, .bp-scope) .bp-tab.bp-subtab {
      font-size: var(--font-size-caption, 0.72rem);
      padding: var(--space-1, 0.22rem) var(--space-2, 0.55rem);
    }
    :is(#being-profile, .bp-scope) .bp-subtab-count {
      display: inline-block;
      font-size: var(--font-size-xs, 0.6rem);
      line-height: 1;
      padding: var(--space-px, 1px) var(--space-1, 4px);
      margin-left: var(--space-1, 0.25rem);
      border-radius: var(--radius-md, 6px);
      background: color-mix(in srgb, var(--swatch-grey-8, #a7a7a7) 12%, transparent);
      color: var(--swatch-grey-7, #888);
    }
    :is(#being-profile, .bp-scope) .bp-tab-subtitle {
      color: var(--swatch-grey-8, #aaa);
      font-style: italic;
      font-size: var(--font-size-label, 0.85rem);
      margin: -0.35rem 0 0.85rem /* token: art */;
      padding-left: var(--space-0-5, 0.15rem);
    }

    

    

    

    

    

    

    

    

    

    

    

    

    

    

    /* Sticky sacred-day header. Pins to the viewport top while you scroll the
       feed; one header per day, dark/subtle to blend with the card. */
    :is(#being-profile, .bp-scope) .bp-day-header {
      grid-column: 1 / -1;
      position: sticky;
      top: 0;
      z-index: 5;
      background: var(--swatch-grey-2, #121212);
      padding: var(--space-2, 0.45rem) var(--space-0-5, 0.1rem) var(--space-1-5, 0.35rem);
      border-bottom: var(--border-thin, 1px) solid color-mix(in srgb, var(--swatch-grey-6, #707070) 25%, transparent);
      font-family: var(--font-family-display, 'dazzle-unicase', sans-serif);
      letter-spacing: var(--tracking-wider, 0.14em);
      font-size: var(--font-size-label, 0.85rem);
      color: var(--swatch-grey-7, #888);
      text-transform: uppercase;
    }
    :is(#being-profile, .bp-scope) .bp-tree .bp-day-header,
    :is(#being-profile, .bp-scope) .bp-tree-folder-children .bp-day-header { grid-column: auto }
    :is(#being-profile, .bp-scope) .bp-day-num { color: var(--accent) }
    /* Small square card for relational Things — icon + direction + stacked
       sacred-day / time. Aspect-ratio keeps them square in the 4-column grid. */
    :is(#being-profile, .bp-scope) .bp-feed > .bp-item.bp-rel {
      grid-column: span 1;
      grid-row: span 1;
      overflow: hidden;
      padding: var(--space-1, 0.25rem);
      display: flex;
      flex-direction: column;
      align-items: center;
      justify-content: center;
      gap: var(--space-1, 0.2rem);
      cursor: grab;
    }
    /* Passive glyph — hollow triangle, dim */
    :is(#being-profile, .bp-scope) .bp-glyph-passive {
      font-size: var(--font-size-sm, 0.8rem);
      opacity: 0.4;
      margin-right: var(--space-0-5, 2px);
    }
    
    /* elemental direction glyphs — smaller, orange out / green in */
    :is(#being-profile, .bp-scope) .bp-stamp-icon .bp-rel-dir { font-size: 0.55em /* token: art */; }
    :is(#being-profile, .bp-scope) .bp-rel-like-out .bp-rel-dir,
    :is(#being-profile, .bp-scope) .bp-rel-repost .bp-rel-dir,
    :is(#being-profile, .bp-scope) .bp-rel-follow .bp-rel-dir { color: var(--accent); }
    :is(#being-profile, .bp-scope) .bp-rel-like-in .bp-rel-dir { color: var(--swatch-grey-8, #a7a7a7); }
    /* stb-s — package card: icon centered above, title centered, time right */
    :is(#being-profile, .bp-scope) .bp-item[data-scale="stb-s"] {
      display: flex;
      flex-direction: column;
      align-items: center;
      text-align: center;
      padding: var(--space-3-5, 0.9rem) var(--space-3, 0.75rem) var(--space-6, 1.4rem);
    }

    
    
    #being-profile .bp-item-content { overflow: hidden !important; overscroll-behavior: auto; }
    :is(#being-profile, .bp-scope) .bp-item-subtitle { margin-top: var(--space-1, 0.25rem); color: var(--swatch-grey-8, #aaa); font-family: var(--font-family-body, "hanken-grotesk", sans-serif); font-size: var(--font-size-sm, 0.8rem) }
    :is(#being-profile, .bp-scope) .bp-video-link { margin-top: var(--space-1, 0.25rem); font-size: var(--font-size-label, 0.85rem); color: var(--swatch-grey-7, #888) }
    :is(#being-profile, .bp-scope) .bp-video-link a { color: var(--accent); text-decoration: none }
    :is(#being-profile, .bp-scope) .bp-sg-panel {
      margin-top: var(--space-2-5, 0.6rem);
      max-height: 260px;
      overflow-y: auto;
      scroll-behavior: smooth;
      border-top: var(--border-thin, 1px) solid var(--swatch-chrome-border-blue);
      padding: var(--space-1, 0.25rem) 0 0;
    }
    :is(#being-profile, .bp-scope) .bp-sg-chunk {
      display: flex;
      align-items: flex-start;
      gap: var(--space-2-5, 0.6rem);
      padding: var(--space-1, 0.3rem) var(--space-2, 0.5rem);
      border-radius: var(--radius-sm, 4px);
      cursor: pointer;
      transition: background var(--duration-fast, 0.12s);
      font-size: var(--font-size-label, 0.85rem);
      color: var(--swatch-grey-7, #888);
      line-height: 1.4;
    }
    :is(#being-profile, .bp-scope) .bp-sg-chunk:hover { background: color-mix(in srgb, var(--swatch-grey-11, #ffffff) 4%, transparent) }
    :is(#being-profile, .bp-scope) .bp-sg-chunk.sg-active {
      background: color-mix(in srgb, var(--swatch-grey-8, #a7a7a7) 8%, transparent);
      color: var(--swatch-grey-11, #fff);
    }
    :is(#being-profile, .bp-scope) .bp-sg-chunk.sg-active .bp-sg-ts { color: var(--accent) }
    :is(#being-profile, .bp-scope) .bp-sg-ts {
      flex-shrink: 0;
      font-family: var(--font-family-display, 'dazzle-unicase', sans-serif);
      font-size: var(--font-size-caption, 0.72rem);
      color: var(--swatch-grey-5, #555);
      padding-top: var(--space-0-5, 0.15rem);
      min-width: 2.8rem;
    }
    

    

    /* filled stamp — solid accent, black ink */
    :is(#being-profile, .bp-scope) .bp-item[data-type^="app.bsky.feed.post"]:not([data-reply="1"]) .bp-item-stamp {
      background: var(--swatch-grey-9, #c3c3c3);
    }
    :is(#being-profile, .bp-scope) .bp-item[data-reply="1"] .bp-item-stamp {
      background: var(--swatch-grey-7, #8b8b8b);
    }
    :is(#being-profile, .bp-scope) .bp-item[data-type^="app.bsky.feed.post"] .bp-item-day {
      color: var(--swatch-grey-0, #000);
    }
    :is(#being-profile, .bp-scope) .bp-item[data-type^="app.bsky.feed.post"] .bp-item-clock {
      color: color-mix(in srgb, var(--swatch-grey-0, #000000) 65%, transparent);
    }

    

    

    

    

    

    

    

    

    

    

    

    

    
    
    .bp-tmt-sentinel { grid-column: 1 / -1; height: 1px; pointer-events: none; }
    @keyframes ttmt-shimmer { 0% { background-position: -200% 0 } 100% { background-position: 200% 0 } }
    .bp-ttmt-skeleton {
      background: linear-gradient(90deg, color-mix(in srgb, var(--swatch-grey-11, #ffffff) 3%, transparent) 25%, color-mix(in srgb, var(--swatch-grey-11, #ffffff) 7%, transparent) 50%, color-mix(in srgb, var(--swatch-grey-11, #ffffff) 3%, transparent) 75%);
      background-size: 200% 100%;
      animation: ttmt-shimmer 1.6s ease-in-out infinite /* token: art */;
      border-radius: var(--radius-lg, 8px);
      border: var(--border-thin, 1px) solid color-mix(in srgb, var(--swatch-grey-11, #ffffff) 5%, transparent);
    }
    .bp-ttmt-pier { grid-column: 1 / -1; display: flex; align-items: center; justify-content: center; padding: var(--space-12, 3rem) 0 var(--space-8, 2rem); opacity: 0; animation: ttmt-pier-fade 0.8s ease forwards /* token: art */; }
    @keyframes ttmt-pier-fade { to { opacity: 1 } }
    .bp-ttmt-pier-line { width: 38%; height: 1px; background: linear-gradient(to right, transparent, color-mix(in srgb, var(--swatch-grey-11, #ffffff) 12%, transparent) 40%, color-mix(in srgb, var(--swatch-grey-11, #ffffff) 12%, transparent) 60%, transparent); }

    :is(#being-profile, .bp-scope) .bp-links { display: flex; flex-wrap: wrap; gap: var(--space-2, 0.5rem); margin-top: var(--space-3, 0.75rem); margin-bottom: var(--space-2, 0.5rem); justify-content: center }
    :is(#being-profile, .bp-scope) .bp-link {
      color: var(--link);
      text-decoration: none;
      font-size: var(--font-size-sm, 0.8rem);
      padding: var(--space-1-5, 0.35rem) var(--space-3-5, 0.85rem);
      border: var(--border-thin, 1px) solid var(--swatch-grey-3, #272727);
      border-radius: var(--radius-sm, 4px);
      transition: all var(--duration-normal, 0.2s);
      background: color-mix(in srgb, var(--swatch-grey-8, #a7a7a7) 4%, transparent);
    }
    :is(#being-profile, .bp-scope) .bp-link:hover { border-color: var(--link); background: color-mix(in srgb, var(--swatch-grey-8, #a7a7a7) 10%, transparent) }
    :is(#being-profile, .bp-scope) .bp-link-icon { margin-right: var(--space-1, 0.3rem) }
    var section = document.getElementById('bp-things-section');
    if (!section || section.__pickupWired) return;
    section.__pickupWired = true;

    var drag = null;
    var settle = null; // { item, content, timer } — lid resting open after drop

    function pt(e) { return e.touches ? e.touches[0] : e; }

    // Hold briefly before a pickup engages, so a quick scroll/swipe passes through
    // untouched. A move past SCROLL_CANCEL before the hold elapses = scroll → abandon.
    var HOLD_MS = 140, SCROLL_CANCEL = 10, DRAG_THRESHOLD = 4;
    var S_DEFAULT = '0 2px 8px rgba(0,0,0,.40), 0 1px 3px rgba(0,0,0,.25)';
    var S_LIFTED  = '0 28px 60px rgba(0,0,0,.78), 0 12px 22px rgba(0,0,0,.48)';
    var S_FLOAT   = '0 22px 52px rgba(0,0,0,.72), 0 8px 18px rgba(0,0,0,.42)';
    var S_SETTLE  = '0 6px 20px rgba(0,0,0,.50), 0 2px 7px rgba(0,0,0,.28)';

    function onDown(e) {
      if (e.target.closest('a, button, .bp-scroll-readmore')) return;
      var item = e.target.closest && e.target.closest('.bp-item');
      if (!item) return;
      var p = pt(e);
      var pend = { item: item, x0: p.clientX, y0: p.clientY, timer: null };
      function cancelPending() {
        clearTimeout(pend.timer);
        document.removeEventListener('mousemove', preMove);
        document.removeEventListener('touchmove', preMove);
        document.removeEventListener('mouseup', cancelPending);
        document.removeEventListener('touchend', cancelPending);
      }
      function preMove(ev) {
        var q = pt(ev);
        if (Math.abs(q.clientX - pend.x0) + Math.abs(q.clientY - pend.y0) > SCROLL_CANCEL) {
          cancelPending(); // moved before the hold elapsed — it's a scroll, let it be
        }
      }
      pend.timer = setTimeout(function() {
        cancelPending();
        startDrag(item, pend.x0, pend.y0);
      }, HOLD_MS);
      document.addEventListener('mousemove', preMove, { passive: true });
      document.addEventListener('touchmove', preMove, { passive: true });
      document.addEventListener('mouseup', cancelPending);
      document.addEventListener('touchend', cancelPending);
    }

    function startDrag(item, x0, y0) {
      if (settle && settle.item === item) {
        clearTimeout(settle.timer);
        settle = null;
        if (window.anime) { window.anime.remove(item); }
        item.style.transform = '';
        var sc = item.querySelector(':scope > .bp-item-content');
        if (sc) { if (window.anime) window.anime.remove(sc); sc.style.transform = ''; }
      }
      var content = item.querySelector(':scope > .bp-item-content');
      drag = { el: item, content: content, x0: x0, y0: y0, dx: 0, dy: 0, moved: false, liftScale: 1 };
      item.classList.add('bp-item--lifted');
      item.style.position = 'relative';
      item.style.zIndex = '50';
      item.style.overflow = 'visible';            // words counter-hold outside the lifting card
      item.style.willChange = 'transform';
      if (content) content.style.willChange = 'transform';
      if (window.anime) {
        window.anime({ targets: drag, liftScale: 1.05, duration: 180, easing: 'easeOutExpo' });
        window.anime({ targets: item, boxShadow: S_LIFTED, duration: 180, easing: 'easeOutExpo' });
      }
      document.addEventListener('mousemove', onMove);
      document.addEventListener('mouseup', onUp);
      document.addEventListener('touchmove', onMove, { passive: false });
      document.addEventListener('touchend', onUp);
    }

    function onMove(e) {
      if (!drag) return;
      if (e.cancelable) e.preventDefault();
      var p = pt(e);
      drag.dx = p.clientX - drag.x0;
      drag.dy = p.clientY - drag.y0;
      if (!drag.moved && Math.abs(drag.dx) + Math.abs(drag.dy) > DRAG_THRESHOLD) {
        drag.moved = true;
        if (window.anime) {
          window.anime.remove(drag);
          window.anime({ targets: drag, liftScale: 0.97, duration: 220, easing: 'easeOutSine' });
          window.anime({ targets: drag.el, boxShadow: S_FLOAT, duration: 220, easing: 'easeOutSine' });
        }
      }
      // The whole colored card (lid) follows the cursor; words counter-translate to
      // hold their slot. Lift it away and there's no box left — just the words.
      drag.el.style.transform = 'translate(' + drag.dx + 'px,' + drag.dy + 'px) scale(' + (drag.liftScale || 1) + ')';
      if (drag.content) drag.content.style.transform = 'translate(' + (-drag.dx) + 'px,' + (-drag.dy) + 'px)';
    }

    function onUp() {
      if (!drag) return;
      document.removeEventListener('mousemove', onMove);
      document.removeEventListener('mouseup', onUp);
      document.removeEventListener('touchmove', onMove);
      document.removeEventListener('touchend', onUp);
      var item = drag.el, content = drag.content, moved = drag.moved, dx = drag.dx, dy = drag.dy, liftScale = drag.liftScale || 1;
      drag = null;
      function cleanup() {
        settle = null;
        item.classList.remove('bp-item--lifted');
        item.style.position = ''; item.style.zIndex = ''; item.style.overflow = '';
        item.style.transform = ''; item.style.willChange = ''; item.style.boxShadow = '';
        if (content) { content.style.transform = ''; content.style.willChange = ''; content.style.transition = ''; }
      }
      function snapBack() {
        if (window.anime) {
          if (content) {
            window.anime({ targets: content, translateX: [-dx, 0], translateY: [-dy, 0],
              easing: 'spring(0.6, 220, 18, 16)', duration: 600 });
          }
          window.anime({ targets: item, translateX: [dx, 0], translateY: [dy, 0],
            easing: 'spring(0.6, 220, 18, 16)', duration: 600, complete: cleanup });
          window.anime({ targets: item, boxShadow: S_DEFAULT, duration: 500, easing: 'easeOutSine' });
        } else {
          item.style.transition = 'transform 0.4s cubic-bezier(0.34,1.56,0.64,1)';
          item.style.transform = '';
          if (content) { content.style.transition = 'transform 0.4s cubic-bezier(0.34,1.56,0.64,1)'; content.style.transform = ''; }
          setTimeout(cleanup, 420);
        }
      }
      if (!moved) { cleanup(); return; } // tap — let the click fire normally
      // Swallow the click that fires after a drag so the forge doesn't open on release
      item.addEventListener('click', function(ev) { ev.stopPropagation(); }, { once: true, capture: true });
      // Settle: scale back to 1.0 + resting shadow, lid stays open for ~10s then springs back
      if (window.anime) {
        var scaleProxy = { val: liftScale };
        window.anime({ targets: scaleProxy, val: 1.0, duration: 300, easing: 'easeOutExpo',
          update: function() { item.style.transform = 'translate(' + dx + 'px,' + dy + 'px) scale(' + scaleProxy.val + ')'; }
        });
        window.anime({ targets: item, boxShadow: S_SETTLE, duration: 300, easing: 'easeOutExpo' });
      }
      settle = { item: item, content: content, timer: setTimeout(snapBack, 10000) };
    }

    section.addEventListener('mousedown', onDown);
    section.addEventListener('touchstart', onDown, { passive: false });
    var items = document.querySelectorAll('#bp-things-section .bp-item:not([data-glassed])');
    items.forEach(function(item) {
      item.setAttribute('data-glassed', '1');
      var glass = document.createElement('div');
      glass.className = 'bp-item-glass';
      var stamp = item.querySelector(':scope > .bp-item-stamp');
      if (stamp) item.insertBefore(glass, stamp); // keep stamp last; z-index puts it above glass
      else item.appendChild(glass);
    return beingRings.filter(function(r) { return r.parent_id === parentId; });
    var result = [];
    var queue = getRingChildren(ringId);
    while (queue.length) {
      var r = queue.shift();
      result.push(r.id);
      queue = queue.concat(getRingChildren(r.id));
    }
    return result;
    /* Gaze pill — web equivalent of "△ xo gaze". Lives on body, positioned
       by Floating UI relative to the hovered .bp-item. Two tabs: a polished
       Content view (display_title, body preview, type badge, like roll-up)
       and the raw Gems inspector. pointer-events:auto so users can click
       between tabs and select text. */
    .bp-gaze-tooltip {
      position: fixed;
      top: 0;
      left: 0;
      width: 360px;
      max-width: 92vw;
      max-height: 70vh;
      background: var(--bg);
      border: var(--border-thin, 1px) solid var(--swatch-grey-4, #333);
      border-radius: var(--radius-md, 6px);
      color: var(--swatch-grey-10, #e1e1e1);
      font-size: var(--font-size-sm, 0.78rem);
      line-height: 1.45;
      box-shadow: var(--shadow-2, 0 6px 24px rgba(0,0,0,0.55));
      z-index: var(--z-max, 99999);
      pointer-events: auto;
      display: flex;
      flex-direction: column;
      overflow: hidden;
    }
    .bp-gaze-tooltip .gp-tabs {
      display: flex;
      gap: 0;
      flex: 0 0 auto;
      border-bottom: var(--border-thin, 1px) solid var(--swatch-grey-3, #272727);
      background: var(--swatch-grey-2, #121212);
    }
    .bp-gaze-tooltip .gp-tab {
      flex: 1;
      background: transparent;
      border: 0;
      color: var(--swatch-grey-7, #888);
      padding: var(--space-2, 8px) var(--space-2-5, 10px);
      font-family: var(--font-family-display, 'dazzle-unicase', sans-serif);
      letter-spacing: var(--tracking-wide, 0.06em);
      text-transform: uppercase;
      font-size: var(--font-size-caption, 0.7rem);
      cursor: pointer;
      border-bottom: var(--border-thick, 2px) solid transparent;
      transition: color var(--duration-fast, 0.12s), border-color var(--duration-fast, 0.12s);
    }
    .bp-gaze-tooltip .gp-tab:hover { color: var(--swatch-grey-9, #ccc) }
    .bp-gaze-tooltip .gp-tab.gp-tab-active {
      color: var(--swatch-grey-9, #c3c3c3);
      border-bottom-color: var(--swatch-grey-9, #c3c3c3);
    }
    .bp-gaze-tooltip .gp-pane {
      display: none;
      padding: var(--space-3, 12px);
      overflow-y: auto;
      flex: 1 1 auto;
    }
    .bp-gaze-tooltip .gp-pane.gp-pane-active { display: block }

    /* Thing tab — relational banner (likes/follows/reposts pivot to parent). */
    .bp-gaze-tooltip .gp-rel-banner {
      display: flex;
      align-items: center;
      gap: var(--space-1-5, 6px);
      padding: var(--space-1, 4px) var(--space-2, 8px);
      margin-bottom: var(--space-2, 8px);
      background: color-mix(in srgb, var(--swatch-grey-9, #c3c3c3) 8%, transparent);
      border: var(--border-thin, 1px) solid color-mix(in srgb, var(--swatch-grey-9, #c3c3c3) 25%, transparent);
      border-radius: var(--radius-sm, 4px);
      color: var(--swatch-grey-9, #c3c3c3);
      font-family: var(--font-family-display, 'dazzle-unicase', sans-serif);
      letter-spacing: var(--tracking-wide, 0.06em);
      text-transform: uppercase;
      font-size: var(--font-size-caption, 0.7rem);
    }
    .bp-gaze-tooltip .gp-rel-banner-icon { font-size: var(--font-size-md, 0.95rem); line-height: 1 }
    .bp-gaze-tooltip .gp-rel-banner-text {
      flex: 1 1 auto;
      min-width: 0;
      font-family: inherit;
      letter-spacing: normal;
      text-transform: none;
      font-size: var(--font-size-sm, 0.78rem);
      color: var(--swatch-grey-10, #e1e1e1);
      line-height: 1.35;
      word-break: break-word;
    }
    .bp-gaze-tooltip .gp-rel-handle {
      color: var(--swatch-page-link);
      font-family: var(--font-family-system-mono, 'SF Mono', SFMono-Regular, Menlo, monospace);
      font-size: var(--font-size-sm, 0.78rem);
    }
    .bp-gaze-tooltip .gp-rel-display { color: var(--swatch-grey-9, #c3c3c3) }
    .bp-gaze-tooltip .gp-rel-action {
      color: var(--swatch-grey-9, #c3c3c3);
      font-family: var(--font-family-display, 'dazzle-unicase', sans-serif);
      letter-spacing: var(--tracking-wide, 0.06em);
      text-transform: uppercase;
      font-size: var(--font-size-caption, 0.7rem);
    }
    .bp-gaze-tooltip .gp-rel-when {
      color: var(--swatch-grey-7, #888);
      font-family: var(--font-family-system-mono, 'SF Mono', SFMono-Regular, Menlo, monospace);
      font-size: var(--font-size-caption, 0.72rem);
      margin: -4px 0 10px /* token: art */;
      padding-left: var(--space-1, 4px);
    }
    .bp-gaze-tooltip .gp-rel-target {
      color: var(--swatch-grey-7, #888);
      font-family: var(--font-family-system-mono, 'SF Mono', SFMono-Regular, Menlo, monospace);
      font-size: var(--font-size-caption, 0.72rem);
      word-break: break-all;
    }
    /* Thing tab — polished view of the Thing. */
    .bp-gaze-tooltip .gp-content-head {
      display: flex;
      align-items: center;
      gap: var(--space-2, 8px);
      margin-bottom: var(--space-2-5, 10px);
      padding-bottom: var(--space-2, 8px);
      border-bottom: var(--border-thin, 1px) solid color-mix(in srgb, var(--swatch-grey-9, #c3c3c3) 15%, transparent);
    }
    .bp-gaze-tooltip .gp-content-glyph {
      font-size: var(--font-size-md, 1.1rem);
      color: var(--swatch-grey-9, #c3c3c3);
      flex: 0 0 auto;
    }
    .bp-gaze-tooltip .gp-content-type {
      color: var(--swatch-grey-9, #c3c3c3);
      font-family: var(--font-family-display, 'dazzle-unicase', sans-serif);
      letter-spacing: var(--tracking-wide, 0.06em);
      text-transform: uppercase;
      font-size: var(--font-size-caption, 0.7rem);
      padding: var(--space-0-5, 2px) var(--space-1-5, 6px);
      border: var(--border-thin, 1px) solid color-mix(in srgb, var(--swatch-grey-9, #c3c3c3) 35%, transparent);
      border-radius: var(--radius-sm, 3px);
    }
    .bp-gaze-tooltip .gp-content-time {
      margin-left: auto;
      color: var(--swatch-grey-7, #888);
      font-family: var(--font-family-system-mono, 'SF Mono', SFMono-Regular, Menlo, monospace);
      font-size: var(--font-size-caption, 0.7rem);
    }
    .bp-gaze-tooltip .gp-content-title {
      color: var(--swatch-page-text);
      font-size: var(--font-size-md, 0.95rem);
      line-height: 1.3;
      margin-bottom: var(--space-2, 8px);
      word-break: break-word;
    }
    .bp-gaze-tooltip .gp-content-body {
      color: var(--swatch-grey-9, #c3c3c3);
      white-space: pre-wrap;
      word-break: break-word;
      max-height: 14em;
      overflow-y: auto;
      margin-bottom: var(--space-2-5, 10px);
    }
    .bp-gaze-tooltip .gp-likes {
      margin-top: var(--space-2-5, 10px);
      padding-top: var(--space-2, 8px);
      border-top: var(--border-thin, 1px) dashed color-mix(in srgb, var(--swatch-grey-9, #c3c3c3) 15%, transparent);
      color: var(--swatch-grey-9, #ccc);
    }
    .bp-gaze-tooltip .gp-likes-head {
      color: var(--swatch-grey-9, #c3c3c3);
      font-family: var(--font-family-display, 'dazzle-unicase', sans-serif);
      letter-spacing: var(--tracking-wide, 0.06em);
      text-transform: uppercase;
      font-size: var(--font-size-caption, 0.7rem);
      margin-bottom: var(--space-1, 4px);
    }
    .bp-gaze-tooltip .gp-likes-list {
      display: flex;
      flex-wrap: wrap;
      gap: var(--space-1, 4px) var(--space-2, 8px);
      font-family: var(--font-family-system-mono, 'SF Mono', SFMono-Regular, Menlo, monospace);
      font-size: var(--font-size-caption, 0.72rem);
    }
    .bp-gaze-tooltip .gp-liker { color: var(--swatch-grey-9, #c3c3c3) }
    .bp-gaze-tooltip .gp-liker-handle { color: var(--swatch-page-link) }
    .bp-gaze-tooltip .gp-sg-link { margin-top: var(--space-2, 0.5rem); padding-top: var(--space-1-5, 0.4rem); border-top: var(--border-thin, 1px) solid var(--swatch-chrome-border-blue) }
    .bp-gaze-tooltip .gp-sg-link a { color: var(--accent); font-size: var(--font-size-sm, 0.8rem); letter-spacing: var(--tracking-wide, 0.03em) }
    .bp-gaze-tooltip .gp-sg-link a:hover { text-decoration: underline }

    /* Gems tab — inspector. */
    .bp-gaze-tooltip .gaze-header {
      color: var(--swatch-grey-9, #c3c3c3);
      font-family: var(--font-family-system-mono, 'SF Mono', SFMono-Regular, Menlo, monospace);
      font-size: var(--font-size-sm, 0.78rem);
      padding-bottom: var(--space-2, 8px);
      margin-bottom: var(--space-1, 4px);
      border-bottom: var(--border-thin, 1px) solid color-mix(in srgb, var(--swatch-grey-9, #c3c3c3) 25%, transparent);
    }
    .bp-gaze-tooltip .gaze-row {
      display: grid;
      grid-template-columns: 64px 1fr;
      column-gap: var(--space-2-5, 10px);
      align-items: start;
      padding: var(--space-0-5, 3px) 0;
    }
    .bp-gaze-tooltip .gaze-row + .gaze-row {
      border-top: var(--border-thin, 1px) dashed color-mix(in srgb, var(--swatch-grey-9, #c3c3c3) 15%, transparent);
    }
    .bp-gaze-tooltip .gaze-label {
      color: var(--swatch-grey-9, #c3c3c3);
      font-family: var(--font-family-display, 'dazzle-unicase', sans-serif);
      letter-spacing: var(--tracking-wide, 0.06em);
      text-transform: uppercase;
      font-size: var(--font-size-caption, 0.7rem);
    }
    .bp-gaze-tooltip .gaze-value {
      color: var(--swatch-grey-9, #ccc);
      font-family: var(--font-family-system-mono, 'SF Mono', SFMono-Regular, Menlo, monospace);
      white-space: pre-wrap;
      word-break: break-word;
    }
    /* Tree view — Ring hierarchy (sub-Rings via diamond.ring, lazy-loaded) */
    :is(#being-profile, .bp-scope) .bp-tree-toggle { margin-left: auto }
    :is(#being-profile, .bp-scope) .bp-tree { margin-top: var(--space-2, 0.5rem) }
    :is(#being-profile, .bp-scope) .bp-tree-folder { margin: var(--space-0-5, 2px) 0 }
    :is(#being-profile, .bp-scope) .bp-tree-folder-header {
      display: flex;
      align-items: center;
      gap: var(--space-2, 0.5rem);
      width: 100%;
      background: transparent;
      border: 0;
      color: var(--text);
      padding: var(--space-1-5, 0.4rem) var(--space-2, 0.5rem);
      cursor: pointer;
      font-family: inherit;
      font-size: var(--font-size-label, 0.85rem);
      text-align: left;
      border-radius: var(--radius-sm, 4px);
    }
    :is(#being-profile, .bp-scope) .bp-tree-folder-header:hover { background: color-mix(in srgb, var(--swatch-grey-8, #a7a7a7) 6%, transparent) }
    :is(#being-profile, .bp-scope) .bp-tree-chevron { color: var(--link); font-size: var(--font-size-md, 0.95rem); line-height: 1 }
    :is(#being-profile, .bp-scope) .bp-tree-folder-name { flex: 1; color: var(--accent); font-weight: var(--font-weight-semibold, 600) }
    :is(#being-profile, .bp-scope) .bp-tree-count {
      color: var(--swatch-grey-7, #888);
      font-size: var(--font-size-caption, 0.7rem);
      padding: var(--space-0-5, 0.1rem) var(--space-1-5, 0.4rem);
      border: var(--border-thin, 1px) solid var(--swatch-grey-3, #272727);
      border-radius: var(--radius-sm, 3px);
    }
    :is(#being-profile, .bp-scope) .bp-tree-ring-count {
      color: var(--link);
      font-size: var(--font-size-caption, 0.7rem);
      padding: var(--space-0-5, 0.1rem) var(--space-1-5, 0.4rem);
      border: var(--border-thin, 1px) solid var(--swatch-grey-3, #272727);
      border-radius: var(--radius-sm, 3px);
    }
    :is(#being-profile, .bp-scope) .bp-tree-folder-children {
      display: none;
      padding-left: var(--space-4, 16px);
      margin-left: var(--space-2, 8px);
      border-left: var(--border-thin, 1px) solid var(--swatch-grey-3, #272727);
    }
    :is(#being-profile, .bp-scope) .bp-tree-folder.bp-tree-open > .bp-tree-folder-children { display: block }
    :is(#being-profile, .bp-scope) .bp-tree-leaf { margin: var(--space-1-5, 0.4rem) 0 }
    :is(#being-profile, .bp-scope) .bp-tree-loading { color: var(--swatch-grey-7, #888); padding: var(--space-1, 0.3rem) var(--space-2, 0.5rem); font-size: var(--font-size-caption, 0.75rem); font-style: italic }
    /* Light palette overrides — follow html.bp-palette-light toggle */
    html.bp-palette-light :is(#being-profile, .bp-scope) .bp-card {
      background: var(--surface, #fff);
      box-shadow: var(--shadow-soft, 0 4px 24px rgba(0,0,0,0.08));
    }
    html.bp-palette-light :is(#being-profile, .bp-scope) .bp-item {
      background: var(--surface, #fff);
    }
    html.bp-palette-light :is(#being-profile, .bp-scope) .bp-feed > .bp-item[data-scale="stb-subu"] {
      background: var(--swatch-grey-10, #e1e1e1);
      box-shadow: 0 12px 32px rgba(0,0,0,.12), 0 4px 10px rgba(86,86,86,.12), inset 0 1px 0 rgba(139,139,139,.30) /* token: art */;
    }
    html.bp-palette-light :is(#being-profile, .bp-scope) .bp-day-header {
      background: var(--surface, #fff); color: var(--muted, #666);
      border-bottom-color: color-mix(in srgb, var(--swatch-grey-0, #000000) 8%, transparent);
    }
    html.bp-palette-light :is(#being-profile, .bp-scope) .bp-bio { color: var(--muted, #666); }
    html.bp-palette-light :is(#being-profile, .bp-scope) .bp-tree-folder-children {
      border-left-color: var(--border);
    }
    /* ── Forge 2D — full Thing detail panel (rendered in Runeboard mylar) ── */
    .bp-forge2d {
      padding: var(--space-4, 1rem) var(--space-5, 1.25rem) var(--space-8, 2rem);
      display: flex;
      flex-direction: column;
      gap: 0;
      font-family: var(--font-body, 'hanken-grotesk', sans-serif);
      font-size: var(--text-sm, 12px);
      color: var(--col-fg, var(--swatch-page-text));
      line-height: 1.5;
    }
    .bp2d-head {
      display: flex;
      align-items: flex-start;
      gap: var(--space-2, 0.5rem);
      padding-bottom: var(--space-3, 0.75rem);
      border-bottom: var(--border-thin, 1px) solid var(--col-border-subtle, #222);
      margin-bottom: var(--space-3, 0.75rem);
    }
    .bp2d-glyph { font-size: var(--font-size-md, 1.1rem); line-height: 1; flex-shrink: 0; }
    .bp2d-type {
      font-family: var(--font-mono-vf, ui-monospace);
      font-size: var(--text-xs, 11px);
      color: var(--col-accent, var(--swatch-page-accent));
      letter-spacing: var(--tracking-label, 1px);
      text-transform: uppercase;
      line-height: 1.6;
    }
    .bp2d-uuid-short {
      font-family: var(--font-mono, ui-monospace);
      font-size: var(--text-xs, 11px);
      color: var(--col-fg-dim, var(--swatch-grey-5, #565656));
      letter-spacing: var(--tracking-wide, 0.04em);
    }
    .bp2d-time {
      margin-left: auto;
      font-family: var(--font-mono, ui-monospace);
      font-size: var(--text-xs, 11px);
      color: var(--col-fg-muted, #888);
    }
    .bp2d-title {
      font-size: var(--text-lg, 16px);
      font-weight: var(--weight-semibold, 600);
      color: var(--col-fg, var(--swatch-page-text));
      line-height: 1.35;
      margin-bottom: var(--space-2, 0.5rem);
    }
    .bp2d-body {
      font-size: var(--text-sm, 12px);
      color: var(--col-fg-muted, #888);
      line-height: 1.6;
      white-space: pre-wrap;
      word-break: break-word;
      margin-bottom: var(--space-5, 1.25rem);
    }
    .bp2d-body p { margin: 0 0 var(--space-2, 0.5rem); }
    .bp2d-body h1,.bp2d-body h2,.bp2d-body h3 {
      color: var(--col-fg, var(--swatch-page-text)); font-size: var(--text-md, 14px);
      font-weight: var(--weight-semibold, 600); margin: var(--space-3, 0.75rem) 0 var(--space-1, 0.25rem);
    }
    .bp2d-body code {
      font-family: var(--font-mono, ui-monospace); font-size: 0.9em /* token: art */;
      background: var(--col-bg-inset, var(--swatch-grey-2, #121212));
      border-radius: var(--radius-sm, 3px); padding: 0.1em 0.3em /* token: art */;
    }
    .bp2d-body .md-table {
      border-collapse: collapse; margin: var(--space-2, 0.5rem) 0; width: 100%;
      font-size: 0.92em /* token: art */;
    }
    .bp2d-body .md-table th, .bp2d-body .md-table td {
      border: var(--border-thin, 1px) solid var(--col-border-subtle, #222);
      padding: 0.3em 0.6em /* token: art */; text-align: left;
    }
    .bp2d-body .md-table th {
      color: var(--col-fg, var(--swatch-page-text)); font-weight: var(--weight-semibold, 600);
      background: var(--col-bg-inset, var(--swatch-grey-2, #121212));
    }
    .bp2d-gems {
      border-top: var(--border-thin, 1px) solid var(--col-border-subtle, #222);
      padding-top: var(--space-3, 0.75rem);
      margin-top: var(--space-1, 0.25rem);
      display: flex;
      flex-direction: column;
      gap: 0;
    }
    .bp2d-gems-label {
      font-family: var(--font-mono-vf, ui-monospace);
      font-size: var(--text-subu, 7px);
      letter-spacing: var(--tracking-loose, 3px);
      text-transform: uppercase;
      color: var(--col-fg-dim, var(--swatch-grey-5, #565656));
      margin-bottom: var(--space-2, 0.5rem);
    }
    .bp2d-gem-row {
      display: grid;
      grid-template-columns: minmax(110px, max-content) 1fr;
      gap: var(--space-1, 0.25rem) var(--space-3, 0.75rem);
      padding: var(--space-1, 0.2rem) 0;
      border-bottom: var(--border-thin, 1px) solid transparent;
    }
    .bp2d-gem-row:hover { background: var(--col-bg-inset, var(--swatch-grey-2, #121212)); border-radius: var(--radius-sm, 4px); }
    .bp2d-gem-key {
      font-family: var(--font-mono-vf, ui-monospace);
      font-size: var(--text-xs, 11px);
      letter-spacing: var(--tracking-wide, 0.04em);
      padding-top: var(--space-0-5, 0.1rem);
      flex-shrink: 0;
      align-self: start;
    }
    .bp2d-gem-subkey { color: var(--col-fg-dim, var(--swatch-grey-5, #565656)); }
    .bp2d-gem-val {
      font-family: var(--font-mono, ui-monospace);
      font-size: var(--text-xs, 11px);
      color: var(--col-fg-muted, #888);
      word-break: break-all;
      white-space: pre-wrap;
    }
    .bp2d-gem-obj {
      display: flex;
      flex-direction: column;
      gap: var(--space-0-5, 0.1rem);
    }
    .bp2d-gem-obj-row {
      display: grid;
      grid-template-columns: 100px 1fr;
      gap: var(--space-1, 0.25rem) var(--space-2, 0.5rem);
    }
    .bp2d-gem-obj-key {
      color: var(--col-fg-faint, var(--swatch-grey-6, #707070));
      font-size: var(--text-xs, 11px);
    }
    .bp2d-gem-obj-val {
      color: var(--col-fg-muted, #888);
      word-break: break-all;
    }
    .bp2d-arr-item {
      display: block;
      padding: var(--space-px, 0.05rem) 0;
      color: var(--col-fg-muted, #888);
    }
    .bp2d-uuid-val { color: var(--col-fg-dim, var(--swatch-grey-5, #565656)); }
    .bp2d-foot {
      border-top: var(--border-thin, 1px) solid var(--col-border-subtle, #222);
      margin-top: var(--space-4, 1rem);
      padding-top: var(--space-2, 0.5rem);
    }
    .bp2d-full-uuid {
      font-family: var(--font-mono, ui-monospace);
      font-size: var(--text-subu, 7px);
      color: var(--col-fg-dim, var(--swatch-grey-5, #565656));
      letter-spacing: var(--tracking-wide, 0.06em);
      word-break: break-all;
    }
    /* ── Forge 2D tabs: Thing / Gems ── */
    .bp2d-tabs {
      display: flex;
      gap: var(--space-1, 0.25rem);
      margin-bottom: var(--space-3, 0.75rem);
      border-bottom: var(--border-thin, 1px) solid var(--col-border-subtle, #222);
      padding-bottom: var(--space-2, 0.5rem);
    }
    .bp2d-tab {
      display: inline-flex;
      align-items: center;
      gap: var(--space-1, 0.3rem);
      background: none;
      border: none;
      cursor: pointer;
      font-family: var(--font-mono-vf, ui-monospace);
      font-size: var(--text-xs, 11px);
      letter-spacing: var(--tracking-label, 1px);
      text-transform: uppercase;
      color: var(--col-fg-dim, var(--swatch-grey-5, #565656));
      padding: var(--space-1, 0.2rem) var(--space-2, 0.5rem);
      border-radius: var(--radius-sm, 4px);
      transition: color var(--duration-fast, 0.15s), background var(--duration-fast, 0.15s);
    }
    .bp2d-tab:hover { color: var(--col-fg-muted, #888); background: var(--col-bg-inset, var(--swatch-grey-2, #121212)); }
    .bp2d-tab-active {
      color: var(--col-accent, var(--swatch-page-accent)) !important;
      background: var(--col-bg-inset, var(--swatch-grey-2, #121212)) !important;
    }
    .bp2d-tab i { font-size: var(--font-size-label, 0.9rem); line-height: 1; }
    .bp2d-pane { display: none; }
    .bp2d-pane-active { display: block; }
    .bp2d-on-gems .bp2d-head { display: none; }
    .bp2d-media { display: block; max-width: 100%; max-height: 60vh; border-radius: var(--radius-lg, 8px); margin-bottom: var(--space-2, 8px); background: var(--swatch-grey-0, #000); }
  `;
  document.head.appendChild(style);

  // Only paint the loading placeholder if we haven't already rendered the
  // page. A re-executing IIFE that wipes the painted feed and then bails on
  // the boot guard further down would leave "loading..." stuck forever —
  // skip the wipe entirely if a prior IIFE already finished the rebuild.
  if (!window.__bpBooted && !container.querySelector('#bp-things-section')) {
    container.innerHTML = '<div class="bp-loading">loading...</div>';
  }

  function esc(s) {
    const d = document.createElement('div');
    d.textContent = s == null ? '' : String(s);
    return d.innerHTML;
  }

  function fmtTime(iso) {
    if (!iso) return '';
    try {
      return new Date(iso).toLocaleString('en-US', {
        year: 'numeric', month: 'short', day: 'numeric', hour: 'numeric', minute: '2-digit'
      }).replace(',', ' •');
    } catch (e) { return ''; }
  }

  // Sacred day from the primary journey's genesis (window.HexJourney). Prefer the server-stamped emerald.sacred-day
  // when available — it's resolved in the configured Things timezone, so a
  // Thing inserted at 22:00 Phoenix isn't bumped into tomorrow's bucket.
  // Fall back to computing from created_at in *local* time (not UTC) for the
  // same reason.
  function sacredDay(arg) {
    if (arg && typeof arg === 'object') {
      const gv = arg.gem_values || {};
      const em = gv.emerald || {};
      const stamped = em['sacred-day'];
      if (typeof stamped === 'number') return stamped >= 0 ? stamped : null;
      if (typeof stamped === 'string' && /^\d+$/.test(stamped)) return parseInt(stamped, 10);
      arg = arg.created_at;
    }
    if (!arg) return null;
    const d = new Date(arg);
    if (isNaN(d.getTime())) return null;
    const n = window.HexJourney.dayOf(d);
    return n >= 0 ? n : null;
  }
  function pad5(n) { return String(n).padStart(5, '0'); }
  function pad2(n) { return String(n).padStart(2, '0'); }
  function sacredTime(iso) {
    if (!iso) return '';
    const d = new Date(iso);
    if (isNaN(d.getTime())) return '';
    return pad2(d.getHours()) + ':' + pad2(d.getMinutes());
  }

  // Strip YAML frontmatter (--- ... ---) from a scroll body.
  function stripFrontmatter(s) {
    if (!s) return '';
    const m = s.match(/^---\s*\n([\s\S]*?)\n---\s*\n?/);
    return m ? s.slice(m[0].length) : s;
  }

  // Plain-text markdown stripper for compact previews (stb-s body snippet) —
  // unlike mdToHtml, this never emits tags; headers/bold/etc. collapse to
  // their bare text so a tiny card never tries to render an <h1>.
  function mdToPlainText(s) {
    if (!s) return '';
    s = stripFrontmatter(s).trim();
    s = s.replace(/```[\s\S]*?```/g, ' ');           // fenced code blocks
    s = s.replace(/^#{1,6}\s+/gm, '');               // headers
    s = s.replace(/^[-*]\s+/gm, '');                 // list markers
    s = s.replace(/^---\s*$/gm, '');                 // hr
    s = s.replace(/\*\*([^*]+)\*\*/g, '$1');         // bold
    s = s.replace(/\*([^*]+)\*/g, '$1');             // italic
    s = s.replace(/`([^`]+)`/g, '$1');               // inline code
    s = s.replace(/\[([^\]]+)\]\([^)]+\)/g, '$1');   // links
    s = s.replace(/\s*\n\s*/g, ' ').replace(/\s{2,}/g, ' ');
    return s.trim();
  }

  // Tiny markdown → HTML for scroll previews. Escapes first, then marks up.
  // Handles: # headers, **bold**, *italic*, `code`, ```fences```, [text](url),
  // - lists, --- hr, paragraphs, line breaks. Defensive for truncated input.
  function mdToHtml(md) {
    if (!md) return '';
    md = stripFrontmatter(md);
    // If it already looks like HTML, trust it.
    if (/^\s*<(h[1-6]|p|div|ul|ol|pre|blockquote)\b/i.test(md)) {
      return md;
    }

    // Pull out fenced code blocks first so their contents are not marked up.
    const fences = [];
    md = md.replace(/```([\s\S]*?)(?:```|$)/g, function(_, code) {
      fences.push(code);
      return '\x01FENCE' + (fences.length - 1) + '\x01';
    });

    // Escape HTML.
    md = md.replace(/&/g, '&amp;').replace(/</g, '&lt;').replace(/>/g, '&gt;');

    // Headers (#, ##, ###) — only at line start.
    md = md.replace(/^### (.+)$/gm, '<h3>$1</h3>');
    md = md.replace(/^## (.+)$/gm, '<h2>$1</h2>');
    md = md.replace(/^# (.+)$/gm, '<h1>$1</h1>');

    // Horizontal rules.
    md = md.replace(/^---\s*$/gm, '<hr>');

    // GFM tables: header row + delimiter row (|---|---|) + body rows.
    md = md.replace(
      /(^\|.+\|[ \t]*\n)(\|[ \t]*:?-+:?[ \t]*(?:\|[ \t]*:?-+:?[ \t]*)+\|[ \t]*\n)((?:^\|.*\|[ \t]*\n?)*)/gm,
      function(_, header, _delim, body) {
        function cells(row) {
          return row.trim().replace(/^\|/, '').replace(/\|[ \t]*$/, '').split('|')
            .map(function(c) { return c.trim(); });
        }
        const th = cells(header).map(function(c) { return '<th>' + c + '</th>'; }).join('');
        const trs = body.trim().split('\n').filter(function(r) { return r.trim(); })
          .map(function(r) {
            return '<tr>' + cells(r).map(function(c) { return '<td>' + c + '</td>'; }).join('') + '</tr>';
          }).join('');
        return '<table class="md-table"><thead><tr>' + th + '</tr></thead><tbody>' + trs + '</tbody></table>\n';
      }
    );

    // Inline code.
    md = md.replace(/`([^`\n]+)`/g, '<code>$1</code>');

    // Bold then italic (bold first to avoid eating *).
    md = md.replace(/\*\*([^*\n]+)\*\*/g, '<strong>$1</strong>');
    md = md.replace(/(^|[^*])\*([^*\n]+)\*/g, '$1<em>$2</em>');

    // Links [text](url) — url is escaped already.
    md = md.replace(/\[([^\]]+)\]\(([^)\s]+)\)/g, function(_, t, u) {
      return '<a href="' + u + '" target="_blank" rel="noopener">' + t + '</a>';
    });

    // Bullet lists: collapse runs of "- " lines into a <ul>.
    md = md.replace(/(?:^|\n)((?:- [^\n]*\n?)+)/g, function(_, block) {
      const items = block.trim().split(/\n/).map(function(line) {
        return '<li>' + line.replace(/^- /, '') + '</li>';
      }).join('');
      return '\n<ul>' + items + '</ul>';
    });

    // Restore fences.
    md = md.replace(/\x01FENCE(\d+)\x01/g, function(_, i) {
      const code = fences[+i].replace(/&/g, '&amp;').replace(/</g, '&lt;').replace(/>/g, '&gt;');
      return '<pre><code>' + code + '</code></pre>';
    });

    // Paragraphs: split on blank lines for chunks not already wrapped.
    const blocks = md.split(/\n{2,}/);
    md = blocks.map(function(b) {
      const t = b.trim();
      if (!t) return '';
      if (/^<(h[1-3]|ul|ol|pre|blockquote|hr|table)/.test(t)) return t;
      return '<p>' + t.replace(/\n/g, '<br>') + '</p>';
    }).join('\n');

    return md;
  }

  // Glyph by sapphire type — Phosphor fill icons
  const TYPE_GLYPH = {
    video: '<i class="ph-fill ph-video-camera"></i>',
    scroll: '<i class="ph-fill ph-scroll"></i>',
    segment: '<i class="ph-fill ph-cube"></i>',
    card: '<i class="ph-fill ph-cards"></i>',
    deck: '<i class="ph-fill ph-stack"></i>',
    ring: '<i class="ph-fill ph-circle"></i>',
    object: '<i class="ph-fill ph-cube"></i>',
    string: '<i class="ph-fill ph-text-aa"></i>',
    flag: '<i class="ph-fill ph-flag"></i>',
    lexicon: '<i class="ph-fill ph-book-open"></i>',
    image: '<i class="ph-fill ph-image"></i>',
    audio: '<i class="ph-fill ph-music-note"></i>',
    code: '<i class="ph-fill ph-code"></i>',
    link: '<i class="ph-fill ph-link"></i>',
    'app.bsky.feed.post': '<i class="ph-fill ph-megaphone"></i>',
    'app.bsky.actor.profile': '<i class="ph-fill ph-user-circle"></i>',
  };

  // Non-interaction passives get a hollow triangle + type icon
  var PASSIVE_TYPES = new Set(['snapshot', 'command-history', 'updated', 'status-change',
    'app.bsky.actor.profile', 'protocol', 'mesh', 'solidified', 'fingerprint', 'session']);
  function glyphFor(type) {
    var icon = TYPE_GLYPH[type] || '<i class="ph-fill ph-cube"></i>';
    if (PASSIVE_TYPES.has(type)) {
      return '<span class="bp-glyph-passive">△</span>' + icon;
    }
    return icon;
  }

  // Definition-class Things — gem/value-type definitions (sapphire="object"|"string"
  // joined to the gem ring) have a single-word onyx (e.g. "pearl") and a long
  // descriptive pearl.title ("Content — WHAT it says…"). For these the onyx IS
  // the canonical display name; pearl.title reads as a subtitle.
  function isDefinitionThing(t) {
    const type = (t.type || '').trim();
    if (type !== 'object' && type !== 'string') return false;
    const nm = t.gem_values && (t.gem_values.morganite || t.gem_values.onyx);
    const onyx = (typeof nm === 'string' ? nm : '').trim();
    return !!onyx && !/\s/.test(onyx) && onyx.length <= 32;
  }

  // Relational Things are likes, follows, reposts, and anything with a
  // diamond.target pointing at a parent Thing. They render as small square
  // cards in a 4-across grid instead of full-width feed rows so the feed
  // doesn't get drowned in low-content rows.
  function relKind(t) {
    const gv = (t && t.gem_values) || {};
    const sapphire = (typeof gv.sapphire === 'string' ? gv.sapphire : '') || t.type || '';
    if (sapphire === 'app.bsky.feed.like') return 'like-out';
    if (sapphire === 'received-like') return 'like-in';
    if (sapphire === 'app.bsky.feed.repost') return 'repost';
    if (sapphire === 'app.bsky.graph.follow') return 'follow';
    if (sapphire === 'arrival') return 'arrival';
    if (sapphire === 'interaction') return 'interaction';
    const dia = gv.diamond || {};
    if (dia && dia.target) return 'rel';
    return null;
  }
  // Interaction icons: solid ▲ = outgoing, solid ▼ = incoming, paired with type icon.
  // Non-interaction passives (profile edits etc) get hollow △ / ▽.
  var REL_TYPE_ICON = {
    'like-out': '♥',
    'like-in':  '♥',
    'repost':   '<i class="ph-fill ph-arrows-clockwise"></i>',
    'follow':   '<i class="ph-fill ph-user-plus"></i>',
    'arrival':  '<i class="ph-fill ph-footprints"></i>',
    'interaction': '<i class="ph-fill ph-cursor-click"></i>',
  };
  // Interaction sub-kind → icon (morganite carries click/scroll/media:*/key:*).
  function interactionIcon(t) {
    var k = String((t && t.gem_values && t.gem_values.morganite) || '');
    if (k === 'scroll') return '<i class="ph-fill ph-arrows-down-up"></i>';
    if (k.indexOf('media') === 0) return '<i class="ph-fill ph-play"></i>';
    if (k.indexOf('key') === 0) return '<i class="ph-fill ph-keyboard"></i>';
    if (k === 'submit') return '<i class="ph-fill ph-paper-plane-tilt"></i>';
    return '<i class="ph-fill ph-cursor-click"></i>';
  }
  // Cluster size (a subu can hold a ~30s window of events) — show ×N when >1.
  function interactionCount(t) {
    var c = (t && t.gem_values && t.gem_values.ruby && t.gem_values.ruby.count) || 0;
    return c > 1 ? '<span class="bp-rel-count" style="font-size:var(--font-size-xs, 9px);opacity:.65;margin-left:var(--space-px, 1px)">×' + c + '</span>' : '';
  }
  // How much a visitor did (Day 00557): /api/capture counts each flush onto the public
  // arrival's Data.interactions — a number only; the interactions themselves stay private.
  function arrivalActions(t) {
    var c = (t && t.gem_values && t.gem_values.topaz && t.gem_values.topaz.interactions) || 0;
    return c > 0
      ? '<span class="bp-rel-count bp-arrival-actions" title="' + c + ' action' + (c === 1 ? '' : 's') + '" style="display:block;font-size:var(--font-size-xs, 9px);opacity:.75"><i class="ph-fill ph-cursor-click"></i> ' + c + '</span>'
      : '';
  }
  function relIcon(kind) {
    var dir = (kind === 'like-in' || kind === 'arrival' || kind === 'interaction') ? '▼' : '▲';
    var typeIcon = REL_TYPE_ICON[kind] || '<i class="ph-fill ph-link"></i>';
    return '<span class="bp-rel-type-icon">' + typeIcon + '</span><span class="bp-rel-dir">' + dir + '</span>';
  }
  // Direction arrow — glyph already encodes direction for like/follow; others get none.
  function relArrow(kind) {
    return '';
  }
  // Short human label for the gaze pill banner.
  function relLabel(kind) {
    switch (kind) {
      case 'like-out': return 'liked';
      case 'like-in':  return 'received like';
      case 'repost':   return 'reposted';
      case 'follow':   return 'followed';
      case 'interaction': return 'interacted';
      default:         return 'related to';
    }
  }
  // Action phrase for the polished Thing tab — what the relational item
  // actually represents from the page-owner's perspective.
  function relPhrase(kind) {
    switch (kind) {
      case 'like-in':  return 'liked your post';
      case 'like-out': return 'you liked';
      case 'repost':   return 'reposted your post';
      case 'follow':   return 'followed you';
      default:         return 'related';
    }
  }

  // feed-mass: Scale mapping — derive grid span from Thing type + content volume
  // 8-level canonical scale (stb-subu=1 to stb-tab=128 units).
  // Content driver determines position within type's range.
  function calcScale(t) {
    const type = t.type || 'thing';
    const bodyLen = (t.body || '').length;
    const titleLen = (t.display_title || '').length;
    const gv = (t && t.gem_values) || {};
    const topaz = gv.topaz || {};

    // Relational Things (likes, follows, reposts) → always smallest (stb-subu: 1 unit)
    const kind = relKind(t);
    if (kind) return 'stb-subu';

    // Video: map by duration → card size (thumbnail in feed, player in Runeboard)
    if (type === 'video') {
      const duration = topaz.duration_sec || 0;
      if (duration > 600) return 'stb-xxl';  // >10min
      if (duration > 180) return 'stb-xl';   // >3min
      if (duration > 60)  return 'stb-l';    // >1min
      return 'stb-m';
    }

    // Scroll (markdown article) → stb-m to stb-xl based on length
    if (type === 'scroll') {
      if (bodyLen > 2000) return 'stb-xl';
      if (bodyLen > 1000) return 'stb-l';
      if (bodyLen > 500)  return 'stb-m';
      return 'stb-s';
    }

    // Post / Chat → stb-s to stb-l based on length
    if (type && type.indexOf('app.bsky.feed.post') === 0) {
      if (bodyLen > 500)  return 'stb-l';
      if (bodyLen > 200)  return 'stb-m';
      return 'stb-s';
    }

    // segment / Card / Deck / Ring → stb-m (structured, medium impact)
    if (type === 'segment' || type === 'card' || type === 'deck' || type === 'ring') {
      return 'stb-m';
    }

    // Definition Things (gem definitions) → stb-tiny (compact reference)
    if (isDefinitionThing(t)) {
      return 'stb-tiny';
    }

    // Profile → stb-m
    if (type === 'app.bsky.actor.profile') {
      return 'stb-m';
    }

    // Generic fallback → stb-s
    return 'stb-s';
  }

  function renderRelSquare(t, kind) {
    const clock = sacredTime(t.created_at) || '';
    const sd = sacredDay(t);
    const dayNum = sd != null ? pad5(sd) : '';
    const docAttr = t.document_id ? ' data-doc="' + esc(t.document_id) + '"' : '';
    const scale = calcScale(t);
    if (t.document_id) thingIndex.set(String(t.document_id), t);
    var stamp = '<span class="bp-item-stamp">'
      + '<span class="bp-stamp-icon">' + relIcon(kind) + '</span>'
      + (dayNum ? '<span class="bp-item-day">' + dayNum + '</span>' : '')
      + (clock ? '<span class="bp-item-clock">' + esc(clock) + '</span>' : '')
      + (kind === 'arrival' ? arrivalActions(t) : '')
      + '</span>';
    var bedded = (kind === 'like-in' || kind === 'like-out')
      ? '<div class="bp-item-content"><div class="bp-heart"><i class="ph-fill ph-heart"></i></div></div>'
      : kind === 'repost'
      ? '<div class="bp-item-content"><div class="bp-repost"><i class="ph-fill ph-arrows-clockwise"></i></div></div>'
      : kind === 'follow'
      ? '<div class="bp-item-content"><div class="bp-follow"><i class="ph-fill ph-user-plus"></i></div></div>'
      : kind === 'arrival'
      ? '<div class="bp-item-content"><div class="bp-follow"><i class="ph-fill ph-footprints"></i></div></div>'
      : kind === 'interaction'
      ? '<div class="bp-item-content"><div class="bp-follow">' + interactionIcon(t) + interactionCount(t) + '</div></div>'
      : '';
    // Expose the target + kind so the runeboard can highlight the source Thing
    // (light-blue related wisp) and dim sibling hearts for the same post.
    var relTarget = (t.gem_values && t.gem_values.diamond && t.gem_values.diamond.target) || '';
    var relAttrs = (relTarget ? ' data-target="' + esc(relTarget) + '"' : '') + ' data-relkind="' + esc(kind) + '"';
    return ''
      + '<div class="bp-item bp-rel bp-rel-' + esc(kind) + '" data-scale="' + esc(scale) + '" data-type="rel"' + docAttr + relAttrs + '>'
      +   bedded
      +   stamp
      + '</div>';
  }

  function renderThing(t) {
    const type = t.type || 'thing';
    // Relational Things — likes/follows/reposts/anything with diamond.target —
    // render as small square cards. Still indexed so likersForPost and the
    // gaze pill's Thing tab can resolve them.
    const kind = relKind(t);
    if (kind) {
      return renderRelSquare(t, kind);
    }
    const glyph = glyphFor(type);
    const tooltip = fmtTime(t.created_at);
    const sd = sacredDay(t);
    const gv = (t && t.gem_values) || {};
    const isReply = !!(type && type.indexOf('app.bsky.feed.post') === 0 && gv.ruby && gv.ruby.reply);
    const replyAttr = isReply ? ' data-reply="1"' : '';

    const titleText = t.display_title || '';
    const scale = calcScale(t);
    const typeTooltip = esc(type) + ' | ' + esc(scale.replace('stb-', ''));

    // Day 00561 (Hex): a Being-page card is its title and its stamp — icon,
    // day, time — and nothing more: no body, snippet, subtitle, CID or media.
    // The card names the Thing; opening it (gaze / Mylar) shows what's inside.
    // The scrolling card bodies were overpowering the page.
    {
      if (t.document_id) thingIndex.set(String(t.document_id), t);
      const st0 = sacredTime(t.created_at);
      const day0 = sd != null ? pad5(sd) : '';
      const time0 = st0 || esc(tooltip);
      const docAttr0 = t.document_id ? ' data-doc="' + esc(t.document_id) + '"' : '';
      return '<div class="bp-item bp-title-only" data-scale="' + esc(scale) + '" data-type="' + esc(type) + '"' + docAttr0 + replyAttr + ' title="' + typeTooltip + '">'
           + '<div class="bp-item-content"><div class="bp-item-row"><span class="bp-item-title">' + esc(titleText || type) + '</span></div></div>'
           + '<span class="bp-item-stamp">'
           + '<span class="bp-stamp-icon">' + glyph + '</span>'
           + (day0 ? '<span class="bp-item-day">' + day0 + '</span>' : '')
           + (time0 ? '<span class="bp-item-clock">' + time0 + '</span>' : '')
           + '</span>'
           + '</div>';
    }

    // Text-kind Things render as the shared BOX CARD (Title · Subtitle ·
    // CID · Size) — the box says what it is, the Mylar shows what's inside.
    // Media, posts, and profiles keep their content-forward cards.
    const BOX_KINDS = { scroll: 1, chronicle: 1, segment: 1, card: 1, deck: 1, ring: 1, lexicon: 1, object: 1, string: 1, flag: 1, code: 1, link: 1, pulse: 1 };
    if (BOX_KINDS[type] && window.ThingFeedShared && window.ThingFeedShared.renderBoxCard) {
      if (t.document_id) thingIndex.set(String(t.document_id), t);
      const stB = sacredTime(t.created_at);
      return window.ThingFeedShared.renderBoxCard(t, {
        glyphHtml: glyph,
        dayStr: sd != null ? pad5(sd) : '',
        clockStr: stB || ''
      });
    }

    // stb-s: package card — icon centered above, title centered, 5-digit day right-aligned.
    // Scale compresses content to fit the card; it never hides it, so even the
    // smallest cards carry a (truncated, if needed) snippet of the body.
    if (scale === 'stb-s' && !(/\n\|[^\n]*\|/.test('\n' + (t.body || '')))) {
      const st2 = sacredTime(t.created_at);
      const sd2 = sacredDay(t);
      const dayNum = sd2 != null ? pad5(sd2) : '';
      if (t.document_id) thingIndex.set(String(t.document_id), t);
      const docAttr2 = t.document_id ? ' data-doc="' + esc(t.document_id) + '"' : '';
      const bodyText = mdToPlainText(t.body || '');
      const bodySnippet = bodyText.length > 320 ? bodyText.slice(0, 317) + '…' : bodyText;
      return '<div class="bp-item" data-scale="' + esc(scale) + '" data-type="' + esc(type) + '"' + docAttr2 + replyAttr + '>'
           + '<div class="bp-item-content">'
           + '<div class="bp-s-title">' + esc(titleText) + '</div>'
           + (bodySnippet ? '<div class="bp-s-body">' + esc(bodySnippet) + '</div>' : '')
           + '</div>'
           + '<span class="bp-item-stamp">'
           + '<span class="bp-stamp-icon">' + glyph + '</span>'
           + (dayNum ? '<span class="bp-item-day">' + dayNum + '</span>' : '')
           + (st2 ? '<span class="bp-item-clock">' + esc(st2) + '</span>' : '')
           + '</span>'
           + '</div>';
    }

    // stb-m: pull-quote layout — single text block, heavier, no header/body split.
    // Markdown-shaped bodies (headings/tables/bold) skip the flattening and
    // fall through to the full card so the renderer can format them.
    const __looksMd = (b) => /^#{1,3} /m.test(b || '') || /\n\|[^\n]*\|/.test('\n' + (b || '')) || /\*\*[^*]+\*\*/.test(b || '');
    if (scale === 'stb-m' && !__looksMd(t.body)) {
      const pullText = (t.body || '').trim() || titleText;
      if (pullText) {
        const st2 = sacredTime(t.created_at);
        const day2 = sd != null ? pad5(sd) : '';
        const clock2 = st2 || esc(tooltip);
        if (t.document_id) thingIndex.set(String(t.document_id), t);
        const docAttr2 = t.document_id ? ' data-doc="' + esc(t.document_id) + '"' : '';
        return '<div class="bp-item" data-scale="' + esc(scale) + '" data-type="' + esc(type) + '"' + docAttr2 + replyAttr + '>'
             + '<div class="bp-item-content">'
             + '<div class="bp-item-pullquote">' + esc(pullText) + '</div>'
             + '</div>'
             + '<span class="bp-item-stamp">'
             + '<span class="bp-stamp-icon">' + glyph + '</span>'
             + (day2 ? '<span class="bp-item-day">' + day2 + '</span>' : '')
             + (clock2 ? '<span class="bp-item-clock">' + clock2 + '</span>' : '')
             + '</span>'
             + '</div>';
      }
    }

    // Beating heart — bedded content (ruby.content==='heart'), same marker as the 3D box.
    // Sits inside .bp-item-content, so it's revealed (and keeps beating) under the lifted lid.
    const heartHtml = (gv.ruby && gv.ruby.content === 'heart')
      ? '<div class="bp-heart"><i class="ph-fill ph-heart"></i></div>'
      : '';

    let inner = heartHtml
              + '<div class="bp-item-row">'
              + '<span class="bp-item-title">' + esc(titleText) + '</span>'
              + '</div>';

    // Definition Things: pearl.title is the description sentence — render
    // it as a subtitle below the onyx (which is now the title).
    if (isDefinitionThing(t)) {
      const subtitle = (t.title || '').trim();
      if (subtitle) {
        inner += '<div class="bp-item-subtitle">' + esc(subtitle) + '</div>';
      }
      const body = (t.body || '').trim();
      if (body) {
        const preview = body.length > 280 ? body.substring(0, 280) + '…' : body;
        inner += '<div class="bp-item-body">' + esc(preview).replace(/\n/g, '<br>') + '</div>';
      }
    } else if (type === 'video') {
      // No poster → centered camera icon as cover art
      if (!t.handle) {
        inner += '<div class="bp-video-icon-cover"><i class="ph-fill ph-video-camera"></i></div>';
      }
    } else if (type === 'scroll' || type === 'chronicle') {
      const body = t.body || '';
      if (body) {
        // Body comes back truncated to 400 chars; track how much of the full
        // text is shown so "expand" can grow it a chunk at a time rather
        // than dumping the whole rest in one go.
        const shownLen = Math.min(body.length, 400);
        const html = mdToHtml(body.slice(0, shownLen));
        inner += '<div class="bp-scroll-html" data-doc="' + esc(t.document_id) + '" data-shown="' + shownLen + '">' + html + '</div>';
        if (body.length >= 380) {
          inner += '<button class="bp-scroll-expand" data-doc="' + esc(t.document_id) + '" title="Show more">⌄</button>';
        }
      }
    } else if (type && type.indexOf('app.bsky.feed.post') === 0) {
      const body = t.body || '';
      // Title already shows first line — only show body if it's longer.
      if (body && body.length > 100) {
        const preview = body.length > 280 ? body.substring(0, 280) + '…' : body;
        inner += '<div class="bp-item-body">' + esc(preview).replace(/\n/g, '<br>') + '</div>';
      }
    } else if (type === 'segment') {
      const body = t.body || '';
      const preview = body.length > 280 ? body.substring(0, 280) + '…' : body;
      if (preview) {
        inner += '<div class="bp-item-body">' + esc(preview).replace(/\n/g, '<br>') + '</div>';
      }
    } else if (type === 'card' || type === 'deck' || type === 'ring' || type === 'lexicon') {
      const body = t.body || '';
      if (body) {
        const preview = body.length > 200 ? body.substring(0, 200) + '…' : body;
        inner += '<div class="bp-item-body">' + esc(preview) + '</div>';
      }
    } else if (type === 'app.bsky.actor.profile') {
      const desc = t.description || '';
      if (desc) {
        const preview = desc.length > 280 ? desc.substring(0, 280) + '…' : desc;
        inner += '<div class="bp-item-body">' + esc(preview).replace(/\n/g, '<br>') + '</div>';
      }
    } else if (t.body) {
      const body = t.body.trim();
      if (body && body !== titleText.trim()) {
        // Markdown-shaped bodies (headings, tables, bold) get the real
        // renderer — raw #/pipes on the feed was the tell.
        const looksMd = /^#{1,3} /m.test(body) || /\n\|[^\n]*\|/.test('\n' + body) || /\*\*[^*]+\*\*/.test(body);
        if (looksMd) {
          const shownLenG = Math.min(body.length, 400);
          inner += '<div class="bp-scroll-html" data-doc="' + esc(t.document_id) + '" data-shown="' + shownLenG + '">' + mdToHtml(body.slice(0, shownLenG)) + '</div>';
          if (body.length >= 380) {
            inner += '<button class="bp-scroll-expand" data-doc="' + esc(t.document_id) + '" title="Show more">⌄</button>';
          }
        } else {
          const preview = body.length > 200 ? body.substring(0, 200) + '…' : body;
          inner += '<div class="bp-item-body">' + esc(preview).replace(/\n/g, '<br>') + '</div>';
        }
      }
    }

    // Footer: clock inline, day tab absolutely positioned at bottom-center of card.
    const st = sacredTime(t.created_at);
    const dayNum = sd != null ? pad5(sd) : '';
    const timePart = st || esc(tooltip);
    // Stamp (icon + day tab + clock) is lid furniture — rides the shell, not bedded with content.
    var stampHtml = '<span class="bp-item-stamp">'
           + '<span class="bp-stamp-icon">' + glyph + '</span>'
           + (dayNum ? '<span class="bp-item-day">' + dayNum + '</span>' : '')
           + (timePart ? '<span class="bp-item-clock">' + timePart + '</span>' : '')
           + '</span>';
    // Index the Thing so the gaze tooltip can look it up by document_id.
    if (t.document_id) thingIndex.set(String(t.document_id), t);
    const docAttr = t.document_id ? ' data-doc="' + esc(t.document_id) + '"' : '';
    // Video: poster image as CSS custom property background on the card itself
    const vidStyle = (type === 'video' && t.handle)
      ? ' style="--bp-vid-cover:url(' + esc('/v/' + encodeURIComponent(t.handle) + '/poster.jpg') + ')"'
      : '';
    return '<div class="bp-item" data-scale="' + esc(scale) + '" data-type="' + esc(type) + '"' + docAttr + replyAttr + vidStyle + '><div class="bp-item-content">' + inner + '</div>' + stampHtml + '</div>';
  }

  // ─── Gaze tooltip ────────────────────────────────────────────────────
  // Web equivalent of Portal's `△ xo gaze`. Hover a .bp-item, see its gems.
  // Each rendered Thing is stored in `thingIndex` keyed by document_id; the
  // tooltip pulls from there so we don't re-fetch on hover.
  const thingIndex = new Map();
  // Gem display order + label/colour (label rendered Dazzle, value mono).
  const GEM_ROWS = [
    { key: 'sapphire', label: 'sapphire' },
    { key: 'onyx',     label: 'onyx' },
    { key: 'pearl',    label: 'pearl' },
    { key: 'ruby',     label: 'ruby' },
    { key: 'diamond',  label: 'diamond' },
    { key: 'citrine',  label: 'citrine' },
    { key: 'topaz',    label: 'topaz' },
    { key: 'emerald',  label: 'emerald' },
    { key: 'amethyst', label: 'amethyst' },
  ];
  const UUID_RE = /^[0-9a-f]{8}-[0-9a-f]{4}-[0-9a-f]{4}-[0-9a-f]{4}-[0-9a-f]{12}$/i;
  // X-ray: collapse any value to a short, structural representation.
  function summarize(v) {
    if (v == null) return '';
    if (Array.isArray(v)) {
      if (v.length === 0) return '[0 items]';
      if (v.length === 1 && typeof v[0] === 'string' && v[0].length <= 40) {
        return '[' + v[0] + ']';
      }
      return '[' + v.length + ' items]';
    }
    if (typeof v === 'object') {
      const n = Object.keys(v).length;
      return '{' + n + ' key' + (n === 1 ? '' : 's') + '}';
    }
    if (typeof v === 'string') {
      if (UUID_RE.test(v)) return v.slice(0, 8);
      return v.length > 40 ? v.slice(0, 40) + '…' : v;
    }
    return String(v);
  }
  function gazeValue(key, t) {
    const gv = (t && t.gem_values) || {};
    let raw = gv[key];
    // sapphire falls back to row-level type if gem missing
    if (key === 'sapphire' && raw == null) raw = t.type || '';
    if (raw == null) return '';
    if (typeof raw === 'string') return raw;
    if (typeof raw !== 'object') return String(raw);
    if (Array.isArray(raw)) return summarize(raw);
    return Object.entries(raw)
      .map(([k, v]) => k + ': ' + summarize(v))
      .join('\n');
  }
  function renderGazeGems(t) {
    if (!t) return '';
    const header = t && t.created_at
      ? '<div class="gaze-header">' + esc(fmtTime(t.created_at)) + '</div>'
      : '';
    const rows = [];
    for (const { key, label } of GEM_ROWS) {
      const v = gazeValue(key, t);
      if (!v) continue;
      rows.push(
        '<div class="gaze-row">'
        + '<div class="gaze-label">' + esc(label) + '</div>'
        + '<div class="gaze-value">' + esc(v) + '</div>'
        + '</div>'
      );
    }
    return header + rows.join('');
  }

  // ─── Forge 2D — full Thing detail ────────────────────────────────────
  const GEM_ORDER_2D = ['sapphire','onyx','pearl','ruby','diamond','citrine','topaz','emerald','amethyst','obsidian'];
  const GEM_COLORS_2D = {
    sapphire: swatch('grey-8'),  // sapphire blue
    onyx:     '#888',     // dark slate
    pearl:    swatch('grey-9'),  // warm cream
    ruby:     swatch('grey-8'),  // ruby red
    diamond:  swatch('grey-9'),  // ice / diamond
    citrine:  swatch('grey-9'),  // citrine yellow
    topaz:    swatch('page-accent'),  // topaz amber
    emerald:  swatch('grey-8'),  // emerald green
    amethyst: swatch('grey-8'),  // amethyst purple
    obsidian: swatch('grey-8'),  // legacy — renamed to diamond
  };

  function renderGemVal2D(raw) {
    if (raw == null) return '';
    if (typeof raw === 'boolean') return raw ? 'true' : 'false';
    if (typeof raw === 'number') return esc(String(raw));
    if (typeof raw === 'string') {
      if (UUID_RE.test(raw)) return '<span class="bp2d-uuid-val">' + esc(raw) + '</span>';
      return esc(raw);
    }
    if (Array.isArray(raw)) {
      if (raw.length === 0) return '<span class="bp2d-gem-obj-val">(empty)</span>';
      return raw.map(function(v) {
        const s = (typeof v === 'object' && v !== null) ? JSON.stringify(v) : String(v);
        return '<span class="bp2d-arr-item">' + esc(s) + '</span>';
      }).join('');
    }
    if (typeof raw === 'object') {
      const entries = Object.entries(raw);
      if (entries.length === 0) return '<span class="bp2d-gem-obj-val">{}</span>';
      return '<div class="bp2d-gem-obj">'
        + entries.map(function([k, v]) {
            const vs = (typeof v === 'object' && v !== null)
              ? JSON.stringify(v)
              : String(v);
            const vsHtml = UUID_RE.test(vs)
              ? '<span class="bp2d-uuid-val">' + esc(vs) + '</span>'
              : esc(vs);
            return '<div class="bp2d-gem-obj-row">'
              + '<span class="bp2d-gem-obj-key">' + esc(k) + '</span>'
              + '<span class="bp2d-gem-obj-val">' + vsHtml + '</span>'
              + '</div>';
          }).join('')
        + '</div>';
    }
    return esc(String(raw));
  }

  function fmtType2D(type) {
    var parts = String(type).split('.');
    if (parts.length >= 4) {
      return esc(parts.slice(0, 2).join('.')) + '<br>' + esc(parts[2]) + '<br>' + esc(parts.slice(3).join('.'));
    }
    return esc(type);
  }

  function renderForge2D(t) {
    if (!t) return '<div class="bp-forge2d"><div class="bp2d-head"><span class="bp2d-type">—</span></div></div>';
    const gv = t.gem_values || {};
    const type = t.type || gv.sapphire || 'thing';
    const glyph = glyphFor(type);
    const title = (t.display_title || '').trim();
    const body = (t.body || '').trim();
    const sd = sacredDay(t);
    const st = sacredTime(t.created_at);
    const dayStr = sd != null ? 'Day ' + pad5(sd) : '';
    const timeStr = st || (t.created_at ? fmtTime(t.created_at) : '');
    const uuid = t.document_id || '';

    // Header is redundant on the Gems tab (type/uuid/time all appear as gem
    // rows there) — flag the container so CSS hides it for gems.
    const onGems = (typeof _forge2dTab !== 'undefined' && _forge2dTab === 'gems');
    let html = '<div class="bp-forge2d' + (onGems ? ' bp2d-on-gems' : '') + '">';

    // Header — visible on the Thing tab; hidden on Gems (see .bp2d-on-gems).
    html += '<div class="bp2d-head">'
      + '<span class="bp2d-glyph">' + glyph + '</span>'
      + '<span class="bp2d-type">' + fmtType2D(type) + '</span>'
      + (uuid ? '<span class="bp2d-uuid-short">' + esc(uuid.slice(0, 8)) + '</span>' : '')
      + '<span class="bp2d-time">' + esc([dayStr, timeStr].filter(Boolean).join(' · ')) + '</span>'
      + '</div>';

    // Tab bar: Thing (DNA) | Gems (diamond) — respects last-active tab
    const activeTab = (typeof _forge2dTab !== 'undefined' ? _forge2dTab : 'thing');
    const thingActive = activeTab === 'thing';
    html += '<div class="bp2d-tabs">'
      + '<button type="button" class="bp2d-tab' + (thingActive ? ' bp2d-tab-active' : '') + '" data-2d-tab="thing"'
      +   ' onclick="window.__bp2dTab(this,\'thing\')">'
      +   '<i class="ph ph-dna"></i>Thing'
      + '</button>'
      + '<button type="button" class="bp2d-tab' + (!thingActive ? ' bp2d-tab-active' : '') + '" data-2d-tab="gems"'
      +   ' onclick="window.__bp2dTab(this,\'gems\')">'
      +   '<i class="ph ph-diamond"></i>Gems'
      + '</button>'
      + '</div>';

    // ── Thing pane: polished content for display ──
    let thingPane = '';
    // Media Things show their actual content in the Thing view (Gems shows data).
    const mPath = (gv.citrine && (gv.citrine.path || gv.citrine.poster_path)) || '';
    const mMime = (gv.ruby && gv.ruby.mime) || ((gv.turquoise || gv.pearl || {}).mime) || '';
    const isVideo = type === 'video';
    const isImage = type === 'image' || (typeof mMime === 'string' && mMime.indexOf('image/') === 0) ||
      /\.(png|jpe?g|gif|webp|avif)$/i.test(mPath);
    if (isVideo) {
      thingPane += '<video class="bp2d-media" controls playsinline preload="metadata" src="/video/' + esc(uuid) + '"></video>';
    } else if (isImage) {
      thingPane += '<img class="bp2d-media" loading="lazy" src="/api/things/' + esc(uuid) + '/content" alt="' + esc(title) + '">';
    }
    if (title) thingPane += '<div class="bp2d-title">' + esc(title) + '</div>';
    if (body) {
      const isRich = type === 'scroll' || type === 'segment' || body.includes('\n\n');
      thingPane += '<div class="bp2d-body">' + (isRich ? mdToHtml(body) : esc(body).replace(/\n/g, '<br>')) + '</div>';
    }
    if (!thingPane) thingPane = '<div class="bp2d-body" style="color:var(--col-fg-dim,var(--swatch-grey-5, #565656))">—</div>';
    html += '<div class="bp2d-pane' + (thingActive ? ' bp2d-pane-active' : '') + '" data-2d-pane="thing">' + thingPane + '</div>';

    // ── Gems pane: flat gem.subkey: val rows, pearl.cid injected, canonical colors ──
    const seen = new Set();
    const gemEntries = [];
    for (const key of GEM_ORDER_2D) {
      const raw = gv[key] != null ? gv[key] : (key === 'sapphire' ? (t.type || null) : null);
      if (raw == null) continue;
      seen.add(key);
      gemEntries.push([key, raw]);
    }
    for (const key of Object.keys(gv)) {
      if (!seen.has(key)) gemEntries.push([key, gv[key]]);
    }
    // Flatten into { gem, sub, val } rows
    const flatRows = [];
    for (const [key, raw] of gemEntries) {
      if (raw && typeof raw === 'object' && !Array.isArray(raw)) {
        for (const [sub, subval] of Object.entries(raw)) {
          flatRows.push({ gem: key, sub: sub, val: subval });
        }
      } else {
        flatRows.push({ gem: key, sub: null, val: raw });
      }
    }
    // Inject Body-slot cid from document_id if not already present. Body label
    // is turquoise (post-reslot) or pearl; match whichever the Thing carries.
    const bodyKey = (gv && gv.turquoise) ? 'turquoise' : 'pearl';
    if (uuid && !flatRows.some(function(r) { return r.gem === bodyKey && r.sub === 'cid'; })) {
      const pi = flatRows.findIndex(function(r) { return r.gem === bodyKey; });
      const cidRow = { gem: bodyKey, sub: 'cid', val: uuid };
      if (pi >= 0) flatRows.splice(pi, 0, cidRow); else flatRows.unshift(cidRow);
    }
    let gemsPane = '';
    if (flatRows.length > 0) {
      gemsPane += '<div class="bp2d-gems"><div class="bp2d-gems-label">gems</div>';
      for (const row of flatRows) {
        const col = GEM_COLORS_2D[row.gem] || 'var(--col-fg-dim,var(--swatch-grey-5, #565656))';
        const keyHtml = '<span style="color:' + col + '">' + esc(row.gem) + '</span>'
          + (row.sub ? '<span class="bp2d-gem-subkey">.' + esc(row.sub) + '</span>' : '');
        gemsPane += '<div class="bp2d-gem-row">'
          + '<div class="bp2d-gem-key">' + keyHtml + '</div>'
          + '<div class="bp2d-gem-val">' + renderGemVal2D(row.val) + '</div>'
          + '</div>';
      }
      gemsPane += '</div>';
    }
    html += '<div class="bp2d-pane' + (!thingActive ? ' bp2d-pane-active' : '') + '" data-2d-pane="gems">' + gemsPane + '</div>';

    html += '</div>';
    return html;
  }

  // Remembered tab for forge2d — persists across re-renders so switching Things
  // doesn't reset you back to Thing when you're on Gems.
  var _forge2dTab = 'thing';

  window.__bp2dTab = function(btn, which) {
    _forge2dTab = which;
    const forge = btn.closest('.bp-forge2d');
    if (!forge) return;
    forge.querySelectorAll('.bp2d-tab').forEach(function(b) {
      b.classList.toggle('bp2d-tab-active', b.getAttribute('data-2d-tab') === which);
    });
    forge.querySelectorAll('.bp2d-pane').forEach(function(p) {
      p.classList.toggle('bp2d-pane-active', p.getAttribute('data-2d-pane') === which);
    });
    forge.classList.toggle('bp2d-on-gems', which === 'gems');
  };

  // Parse an AT URI (`at://did/collection/rkey`) into its parts. Returns
  // null on anything that doesn't match.
  function parseAtUri(uri) {
    if (!uri) return null;
    const m = String(uri).match(/^at:\/\/([^\/]+)\/([^\/]+)\/(.+)$/);
    if (!m) return null;
    return { did: m[1], collection: m[2], rkey: m[3] };
  }
  // Walk thingIndex looking for a Thing whose diamond.atproto_* fields
  // reconstruct the given AT URI. Used by the gaze pill to resolve outbound
  // likes (ruby.subject_uri) to the local post Thing they reference.
  function findThingByAtUri(uri) {
    const parsed = parseAtUri(uri);
    if (!parsed) return null;
    for (const t of thingIndex.values()) {
      const dia = (t && t.gem_values && t.gem_values.diamond) || {};
      if (dia.atproto_did === parsed.did
          && dia.atproto_collection === parsed.collection
          && dia.atproto_rkey === parsed.rkey) return t;
    }
    return null;
  }
  // Build a bsky.app permalink for an AT URI. Posts → /profile/:did/post/:rkey;
  // profiles → /profile/:did. Anything else returns '' so callers can fall
  // back to plain text.
  function bskyAppUrl(uri) {
    const parsed = parseAtUri(uri);
    if (!parsed) return '';
    if (parsed.collection === 'app.bsky.feed.post') {
      return 'https://bsky.app/profile/' + parsed.did + '/post/' + parsed.rkey;
    }
    if (parsed.collection === 'app.bsky.actor.profile') {
      return 'https://bsky.app/profile/' + parsed.did;
    }
    return '';
  }

  // Walk thingIndex once and pull every received-like Thing whose
  // diamond.target points at the given local post document_id. The poller
  // (forge::bsky_notifications) creates one Thing per inbound like with
  // sapphire="received-like" and ruby.{liker_handle,liker_display_name}.
  function likersForPost(docId) {
    const out = [];
    for (const t of thingIndex.values()) {
      const gv = (t && t.gem_values) || {};
      if (gv.sapphire !== 'received-like') continue;
      const dia = gv.diamond || {};
      if (dia.target !== docId) continue;
      const ruby = gv.ruby || {};
      out.push({
        handle: ruby.liker_handle || '',
        displayName: ruby.liker_display_name || '',
        did: dia.atproto_did || '',
        when: ruby.indexed_at || '',
      });
    }
    return out;
  }

  function renderGazeContent_polished(t) {
    if (!t) return '';
    // Relational Thing? Lead with a richer banner — WHO did the action, the
    // direction phrase ("liked your post" / "you liked") and a formatted
    // WHEN — then pivot to render the parent Thing as the main card.
    let relBanner = '';
    {
      const kind = relKind(t);
      if (kind) {
        const gv = t.gem_values || {};
        const dia = gv.diamond || {};
        const ruby = gv.ruby || {};
        // WHO — handle is the durable identifier; displayName is bonus.
        const handle = (ruby.liker_handle || '').trim();
        const displayName = (ruby.liker_display_name || '').trim();
        let who = '';
        if (handle) {
          who = '<span class="gp-rel-handle">@' + esc(handle) + '</span>';
          if (displayName) {
            who += ' <span class="gp-rel-display">(' + esc(displayName) + ')</span>';
          }
        } else if (displayName) {
          who = '<span class="gp-rel-display">' + esc(displayName) + '</span>';
        } else if (dia.atproto_did) {
          who = '<span class="gp-rel-display">' + esc(dia.atproto_did) + '</span>';
        }
        // WHEN — prefer the relational event's own timestamp over the
        // wrapper Thing's created_at.
        const eventIso = ruby.indexed_at || ruby.created_at || ruby.createdAt || t.created_at || '';
        const whenStr = fmtTime(eventIso);
        const phrase = relPhrase(kind);
        relBanner = '<div class="gp-rel-banner">'
                  +   '<span class="gp-rel-banner-icon">' + relIcon(kind) + '</span>'
                  +   '<span class="gp-rel-banner-text">'
                  +     (who ? who + ' ' : '')
                  +     '<span class="gp-rel-action">' + esc(phrase) + '</span>'
                  +   '</span>'
                  + '</div>';
        if (whenStr) {
          relBanner += '<div class="gp-rel-when">' + esc(whenStr) + '</div>';
        }
        // Resolve parent Thing — diamond.target (local), then ruby.subject_uri
        // (remote AT URI we may have ingested elsewhere).
        let parent = null;
        if (dia.target) {
          parent = thingIndex.get(String(dia.target)) || null;
        }
        if (!parent && ruby.subject_uri) {
          parent = findThingByAtUri(ruby.subject_uri);
        }
        if (parent) {
          t = parent;
        } else if (ruby.subject_uri) {
          const url = bskyAppUrl(ruby.subject_uri);
          const display = String(ruby.subject_uri);
          return relBanner
               + '<div class="gp-rel-target">'
               + (url
                   ? '<a href="' + esc(url) + '" target="_blank" rel="noopener">'
                       + esc(display) + '</a>'
                   : esc(display))
               + '</div>';
        } else if (kind === 'follow') {
          // Follow has no parent post — banner alone is the whole story.
          return relBanner;
        } else if (dia.target) {
          return relBanner
               + '<div class="gp-rel-target">target: '
               + esc(String(dia.target)) + '</div>';
        }
      }
    }
    const type = t.type || (t.gem_values && t.gem_values.sapphire) || 'thing';
    const glyph = glyphFor(type);
    const title = (t.display_title || '').trim() || '(untitled)';
    const body = (t.body || '').trim();
    const preview = body.length > 600 ? body.slice(0, 600) + '…' : body;

    const sd = sacredDay(t);
    const st = sacredTime(t.created_at);
    let when = '';
    if (sd != null) when = (st ? pad5(sd) + ' • ' + st : pad5(sd));
    else if (t.created_at) when = fmtTime(t.created_at);

    let html = relBanner
      + '<div class="gp-content-head">'
      +   '<span class="gp-content-glyph">' + glyph + '</span>'
      +   '<span class="gp-content-type">' + esc(type) + '</span>'
      +   (when ? '<span class="gp-content-time">' + esc(when) + '</span>' : '')
      + '</div>'
      + '<div class="gp-content-title">' + esc(title) + '</div>';
    if (preview) {
      html += '<div class="gp-content-body">' + esc(preview) + '</div>';
    }

    // Likes roll-up: only meaningful for posts (local or atproto). Show
    // count + handles. We treat any non-received-like Thing as a candidate;
    // a Thing with zero matching likes silently renders nothing.
    if (type !== 'received-like' && t.document_id) {
      const likers = likersForPost(String(t.document_id));
      if (likers.length > 0) {
        const N = likers.length;
        const chips = likers.map(function(l) {
          if (l.handle) {
            return '<span class="gp-liker"><span class="gp-liker-handle">@' + esc(l.handle) + '</span>'
                 + (l.displayName ? ' (' + esc(l.displayName) + ')' : '')
                 + '</span>';
          }
          return '<span class="gp-liker">' + esc(l.displayName || l.did || '?') + '</span>';
        }).join('');
        html += '<div class="gp-likes">'
              + '<div class="gp-likes-head">🜃 ' + N + ' like' + (N === 1 ? '' : 's') + '</div>'
              + '<div class="gp-likes-list">' + chips + '</div>'
              + '</div>';
      }
    }

    // SpectreGlyph link — any Thing with a citrine.handle can deep-link to /sg/.
    // Use t.handle (top-level, guaranteed by the API SQL) first; fall back to
    // the nested path in gem_values as a safety net.
    // ✦ signals SRT chunks are known to exist on this Thing.
    const vidHandle = t.handle
        || (t.gem_values && t.gem_values.citrine && t.gem_values.citrine.handle);
    if (vidHandle) {
      const sgLabel = t._sg_has_srt ? 'SpectreGlyph ✦' : 'SpectreGlyph →';
      html += '<div class="gp-sg-link"><a href="/sg/' + esc(vidHandle) + '">' + sgLabel + '</a></div>';
    }

    return html;
  }

  function renderGazePill(t, activeTab) {
    const tab = activeTab === 'gems' ? 'gems' : 'content';
    const tabsHtml = ''
      + '<div class="gp-tabs">'
      +   '<button type="button" class="gp-tab' + (tab === 'content' ? ' gp-tab-active' : '') + '" data-gp-tab="content">Thing</button>'
      +   '<button type="button" class="gp-tab' + (tab === 'gems' ? ' gp-tab-active' : '') + '" data-gp-tab="gems">Gems</button>'
      + '</div>';
    const contentHtml = '<div class="gp-pane gp-pane-content' + (tab === 'content' ? ' gp-pane-active' : '') + '">'
                     + renderGazeContent_polished(t) + '</div>';
    const gemsHtml    = '<div class="gp-pane gp-pane-gems' + (tab === 'gems' ? ' gp-pane-active' : '') + '">'
                     + renderGazeGems(t) + '</div>';
    return tabsHtml + contentHtml + gemsHtml;
  }

  // Lazy-create the tooltip DOM. Lives on document.body so it can escape
  // overflow:hidden ancestors and stays above the runeboard (z-index 99999).
  let tooltipEl = null;
  let activeItem = null;
  let activeTab = 'content';
  let hideTimer = null;
  let switchTimer = null;

  function cancelHide() {
    if (hideTimer) { clearTimeout(hideTimer); hideTimer = null; }
  }
  function cancelSwitch() {
    if (switchTimer) { clearTimeout(switchTimer); switchTimer = null; }
  }
  function scheduleHide() {
    cancelHide();
    hideTimer = setTimeout(hideTooltip, 200);
  }

  function ensureTooltip() {
    if (tooltipEl) return tooltipEl;
    tooltipEl = document.createElement('div');
    tooltipEl.className = 'bp-gaze-tooltip';
    tooltipEl.style.display = 'none';
    document.body.appendChild(tooltipEl);
    // Keep the pill open while cursor is over it; hide shortly after leaving.
    // Also cancel any pending card-switch so transient passes through adjacent
    // cards (en-route to the tooltip) don't re-render it for the wrong Thing.
    tooltipEl.addEventListener('mouseenter', function() { cancelHide(); cancelSwitch(); });
    tooltipEl.addEventListener('mouseleave', scheduleHide);
    // Tab clicks switch panes without re-fetching the Thing.
    tooltipEl.addEventListener('click', function(e) {
      const tab = e.target.closest && e.target.closest('.gp-tab');
      if (!tab) return;
      const which = tab.getAttribute('data-gp-tab');
      if (!which) return;
      activeTab = which;
      // Toggle classes locally — avoid full re-render so pane scroll persists.
      const tabs = tooltipEl.querySelectorAll('.gp-tab');
      tabs.forEach(function(b) {
        b.classList.toggle('gp-tab-active', b.getAttribute('data-gp-tab') === which);
      });
      const panes = tooltipEl.querySelectorAll('.gp-pane');
      panes.forEach(function(p) {
        const isContent = p.classList.contains('gp-pane-content');
        const want = (which === 'content' && isContent) || (which === 'gems' && !isContent);
        p.classList.toggle('gp-pane-active', want);
      });
    });
    return tooltipEl;
  }
  function positionTooltip(item) {
    const FUI = window.FloatingUIDOM;
    if (!tooltipEl || !FUI || !item) return;
    FUI.computePosition(item, tooltipEl, {
      strategy: 'fixed',
      placement: 'right-start',
      middleware: [
        FUI.offset(8),
        FUI.flip({ fallbackPlacements: ['left-start', 'top-start', 'bottom-start'] }),
        FUI.shift({ padding: 8 }),
      ],
    }).then(({ x, y }) => {
      tooltipEl.style.left = x + 'px';
      tooltipEl.style.top = y + 'px';
    });
  }
  function showTooltipFor(item) {
    if (!item) return;
    const doc = item.getAttribute('data-doc');
    if (!doc) return;
    const t = thingIndex.get(doc);
    if (!t) return;
    const tip = ensureTooltip();
    tip.innerHTML = renderGazePill(t, activeTab);
    tip.style.display = 'flex';
    activeItem = item;
    positionTooltip(item);
  }
  function hideTooltip() {
    cancelHide();
    cancelSwitch();
    if (tooltipEl) tooltipEl.style.display = 'none';
    activeItem = null;
  }

  // Delegates to thing-feed-shared.js (loaded before this chip) — the exact
  // same hold/lift/drag/settle/snap-back mechanism world-feed.js's Grimoire/
  // Gnosis cards use, parameterized back to this file's own selectors/classes
  // so behavior is byte-identical to before this was factored out.
  function wirePickup() {
    window.ThingFeedShared.wireThingBoxPickup({
      sectionSelector: '#bp-things-section',
      itemSelector: '.bp-item',
      contentSelector: '.bp-item-content',
      liftedClass: 'bp-item--lifted',
      excludeSelector: 'a, button, .bp-scroll-readmore'
    });
  }

  // Insert the translucent lid (glass top) over each card's words. The glass is a
  // child of .bp-item, so the existing lift transform carries it off with the stamp,
  // revealing the bedded content beneath. Idempotent via data-glassed.
  function decorateLids() {
    window.ThingFeedShared.decorateThingBoxLids({
      sectionSelector: '#bp-things-section',
      itemSelector: '.bp-item',
      glassClass: 'bp-item-glass',
      stampSelector: '.bp-item-stamp' // keep stamp last; z-index puts it above glass
    });
  }

  // Beating heart — anime.js lub-dub loop on any bedded heart not yet beating.
  // Idempotent (data-beating flag), so safe to call after every paint/append.
  function beatHearts() {
    if (!window.anime) return;
    var hearts = document.querySelectorAll('#bp-things-section .bp-heart i:not([data-beating])');
    hearts.forEach(function(el) {
      el.setAttribute('data-beating', '1');
      window.anime({
        targets: el,
        scale: [
          { value: 1.18, duration: 130, easing: 'easeOutQuad' }, // lub
          { value: 1.00, duration: 150, easing: 'easeInQuad'  },
          { value: 1.10, duration: 110, easing: 'easeOutQuad' }, // dub
          { value: 1.00, duration: 220, easing: 'easeInQuad'  },
          { value: 1.00, duration: 520 }                         // rest between beats
        ],
        loop: true
      });
    });
  }

  // Spinning prism — continuous rotate + CSS hue-rotate for rainbow shimmer on repost icons.
  // Idempotent via data-spinning flag.
  function animateReposts() {
    if (!window.anime) return;
    var icons = document.querySelectorAll('#bp-things-section .bp-repost i:not([data-spinning])');
    icons.forEach(function(el) {
      el.setAttribute('data-spinning', '1');
      window.anime({
        targets: el,
        rotate: 360,
        duration: 1800,
        easing: 'linear',
        loop: true
      });
    });
  }

  // Follow bounce — rises, drops with squash on landing, recovers, rests, repeats.
  // Idempotent via data-bouncing flag.
  function animateFollows() {
    if (!window.anime) return;
    var icons = document.querySelectorAll('#bp-things-section .bp-follow i:not([data-bouncing])');
    icons.forEach(function(el) {
      el.setAttribute('data-bouncing', '1');
      window.anime({
        targets: el,
        keyframes: [
          { translateY: 0,   scaleX: 1,    scaleY: 1,    duration: 50,  easing: 'linear' },
          { translateY: -9,  scaleX: 0.92, scaleY: 1.08, duration: 270, easing: 'easeOutCubic' },
          { translateY: 0,   scaleX: 1.22, scaleY: 0.78, duration: 160, easing: 'easeInCubic' },
          { translateY: 0,   scaleX: 1,    scaleY: 1,    duration: 220, easing: 'easeOutElastic(1, 0.4)' },
          { translateY: 0,   scaleX: 1,    scaleY: 1,    duration: 680 }
        ],
        loop: true
      });
    });
  }

  function fireGaze(docId) {
    if (!docId) return;
    // Bridge to Runeboard: it listens for this and runs △ thing <id> over /hx,
    // surfacing the Thing's data in the portal Mylar.
    window.dispatchEvent(new CustomEvent('hex:thing-click', { detail: { id: docId } }));
    if (isAuthed()) return; // owner's own views aren't visitor data
    fetch(location.origin + '/api/things/ingest', {
      method: 'POST',
      headers: { 'Content-Type': 'application/json' },
      credentials: 'include',
      body: JSON.stringify({ sapphire: 'gaze', diamond: { target: docId } })
    }).catch(function() {});
  }

  function wireGaze() {
    return; // popup moved to Runeboard forge 2D view
    if (!container || container.__gazeWired) return;
    container.__gazeWired = true;
    // mouseover/mouseout bubble (mouseenter/leave do not). Use closest()
    // to find the .bp-item and relatedTarget to detect leaving the item
    // entirely — without that, moving onto a child fires mouseout.
    container.addEventListener('mouseover', function(e) {
      const item = e.target.closest && e.target.closest('.bp-item, .bp-sg-chunk');
      if (!item || !container.contains(item)) return;
      cancelHide();
      cancelSwitch();
      if (activeItem === item) return;
      // When the tooltip is already showing, debounce the switch so transient
      // passes through adjacent cards (en-route to the tooltip) don't re-render
      // the pill for the wrong Thing. 120ms is long enough to avoid false
      // positives and short enough that deliberate hovers feel instant.
      if (activeItem && tooltipEl && tooltipEl.style.display !== 'none') {
        const capturedItem = item;
        switchTimer = setTimeout(function() {
          switchTimer = null;
          showTooltipFor(capturedItem);
        }, 120);
      } else {
        showTooltipFor(item);
      }
    });
    container.addEventListener('mouseout', function(e) {
      const item = e.target.closest && e.target.closest('.bp-item, .bp-sg-chunk');
      if (!item) return;
      // Moving into the item's children — keep the pill.
      if (item.contains(e.relatedTarget)) return;
      // Moving onto the pill itself — keep the pill (mouseenter on tooltip
      // will cancel hide; we still schedule it here in case relatedTarget
      // is some intermediate element).
      if (tooltipEl && tooltipEl.contains(e.relatedTarget)) return;
      scheduleHide();
    });
    // Touch: long-press to show, tap outside to dismiss.
    let pressTimer = null;
    container.addEventListener('touchstart', function(e) {
      const item = e.target.closest && e.target.closest('.bp-item, .bp-sg-chunk');
      if (!item) return;
      pressTimer = setTimeout(function() {
        showTooltipFor(item);
        pressTimer = null;
      }, 450);
    }, { passive: true });
    function cancelPress() {
      if (pressTimer) { clearTimeout(pressTimer); pressTimer = null; }
    }
    container.addEventListener('touchmove', cancelPress, { passive: true });
    container.addEventListener('touchend', cancelPress);
    container.addEventListener('touchcancel', cancelPress);
    document.addEventListener('touchstart', function(e) {
      if (!tooltipEl || tooltipEl.style.display === 'none') return;
      const item = e.target.closest && e.target.closest('.bp-item, .bp-sg-chunk');
      const inTip = tooltipEl.contains(e.target);
      if (!item && !inTip) hideTooltip();
    }, { passive: true });
  }

  // .bp-feed uses fixed-height grid rows (grid-auto-rows), and the glass lid
  // (.bp-item-glass) is position:absolute;inset:0 against its parent .bp-item
  // — it tracks the CARD's box, not the content's. So when expanded content
  // grows taller than the card's original grid-row allocation, the card
  // (and the lid riding on it) must grow too, or the overflow shows through
  // with no lid over it. Measure content height, convert to row units, and
  // widen the card's own grid-row span to fit.
  function growCardToFitContent(item) {
    if (!item) return;
    const feed = item.closest('.bp-feed');
    if (!feed) return;
    const rowPx = parseFloat(getComputedStyle(feed).gridAutoRows) || 80;
    const gapPx = parseFloat(getComputedStyle(feed).rowGap || getComputedStyle(feed).gap) || 0;
    const neededPx = item.scrollHeight;
    const neededRows = Math.ceil((neededPx + gapPx) / (rowPx + gapPx));
    const currentRows = parseInt((item.style.gridRow || '').replace(/[^\d]/g, ''), 10) || 0;
    if (neededRows > currentRows) {
      item.style.gridRow = 'span ' + neededRows;
    }
  }

  // Wire up scroll-expand glyphs inside a target node. First click fetches
  // the full Thing body (cached on the button); every click after that just
  // reveals one more chunk of it — never the whole remaining text at once.
  const SCROLL_EXPAND_CHUNK = 400;
  function wireReadMore(target) {
    spawnSpectrePanels(target);
    const buttons = target.querySelectorAll('.bp-scroll-expand');
    buttons.forEach(function(btn) {
      btn.addEventListener('click', function() {
        const doc = btn.getAttribute('data-doc');
        if (!doc) return;
        const host = btn.parentNode.querySelector('.bp-scroll-html[data-doc="' + doc + '"]');
        if (!host) return;
        const item = btn.closest('.bp-item');

        const expandMore = function(fullBody) {
          const shown = parseInt(host.getAttribute('data-shown'), 10) || 0;
          const nextLen = Math.min(fullBody.length, shown + SCROLL_EXPAND_CHUNK);
          host.innerHTML = mdToHtml(fullBody.slice(0, nextLen));
          host.setAttribute('data-shown', nextLen);
          host.setAttribute('data-full', fullBody);
          if (nextLen >= fullBody.length) btn.remove();
          growCardToFitContent(item);
        };

        const cachedFull = host.getAttribute('data-full');
        if (cachedFull) { expandMore(cachedFull); return; }

        btn.disabled = true;
        fetch(location.origin + '/api/things/' + encodeURIComponent(doc))
          .then(function(r) { return r.ok ? r.json() : null; })
          .then(function(data) {
            const _gv = data && data.data && data.data.gem_values;
            const _b = _gv && (_gv.turquoise || _gv.pearl);
            const body = _b && _b.body;
            btn.disabled = false;
            if (!body) { btn.title = 'Could not load'; return; }
            expandMore(body);
          })
          .catch(function() { btn.disabled = false; btn.title = 'Could not load'; });
      });
    });
  }

  // ─── SpectreGlyph ────────────────────────────────────────────────────────
  // For every video Thing in the feed that has SRT chunks, render a
  // time-synced subtitle panel. Called after each feed paint.
  function spawnSpectrePanels(container) {
    var panels = container.querySelectorAll('.bp-sg-panel[data-video]');
    panels.forEach(function(panel) {
      var docId  = panel.getAttribute('data-video');
      var vidId  = panel.getAttribute('data-vid');
      if (!docId || panel.getAttribute('data-sg-wired')) return;
      panel.setAttribute('data-sg-wired', '1');

      var being  = window.BEING_NAME ? '&being=' + encodeURIComponent(window.BEING_NAME) : '';
      var url    = '/api/things?sapphire=srt&video=' + encodeURIComponent(docId) + being + '&limit=500';
      fetch(url)
        .then(function(r) { return r.ok ? r.json() : null; })
        .then(function(data) {
          var things = data && data.things;
          if (!things || !things.length) return;
          panel.style.display = '';
          _sgRender(panel, vidId, things);
        })
        .catch(function() {});
    });
  }

  function _sgMsToTs(ms) {
    var s   = Math.floor(ms / 1000);
    var m   = Math.floor(s / 60);
    var sec = s % 60;
    return (m < 10 ? '0' : '') + m + ':' + (sec < 10 ? '0' : '') + sec;
  }

  function _sgRender(panel, vidId, things) {
    var html = '';
    things.forEach(function(t, i) {
      var ruby   = (t.gem_values && t.gem_values.ruby) || {};
      var startMs = ruby.start_ms || 0;
      var endMs   = ruby.end_ms   || 0;
      var text    = (t.gem_values && (t.gem_values.morganite || t.gem_values.onyx)) || t.display_title || '';
      var docAttr = t.document_id ? ' data-doc="' + esc(t.document_id) + '"' : '';
      html += '<div class="bp-sg-chunk"'
            + docAttr
            + ' data-start="' + startMs + '"'
            + ' data-end="'   + endMs   + '"'
            + ' data-i="' + i + '">'
            + '<span class="bp-sg-ts">' + _sgMsToTs(startMs) + '</span>'
            + '<span class="bp-sg-text">' + esc(text) + '</span>'
            + '</div>';
    });
    panel.innerHTML = html;

    // Register chunks in thingIndex so the gaze tooltip can look them up
    things.forEach(function(t) {
      if (t.document_id) thingIndex.set(String(t.document_id), t);
    });

    // Mark parent video Thing so gaze pill can show "SpectreGlyph ✦"
    var vidDocId = panel.getAttribute('data-video');
    if (vidDocId) {
      var vidThing = thingIndex.get(String(vidDocId));
      if (vidThing) vidThing._sg_has_srt = true;
    }

    // Click to seek
    panel.addEventListener('click', function(e) {
      var chunk = e.target.closest('.bp-sg-chunk');
      if (!chunk) return;
      var vid = document.getElementById(vidId);
      if (!vid) return;
      vid.currentTime = parseInt(chunk.getAttribute('data-start'), 10) / 1000;
      vid.play();
    });

    // Time-sync tick — mirrors vessel lyric panel
    var video = document.getElementById(vidId);
    if (!video) return;
    var activeCue = -1;
    function sgTick() {
      var t = video.currentTime * 1000;
      var active = -1;
      var chunks = panel.querySelectorAll('.bp-sg-chunk');
      for (var i = 0; i < chunks.length; i++) {
        var s = parseInt(chunks[i].getAttribute('data-start'), 10);
        var e = parseInt(chunks[i].getAttribute('data-end'), 10);
        if (t >= s && t < e) { active = i; break; }
      }
      if (active !== activeCue) {
        activeCue = active;
        for (var j = 0; j < chunks.length; j++) {
          var isActive = j === active;
          chunks[j].className = isActive ? 'bp-sg-chunk sg-active' : 'bp-sg-chunk';
          if (isActive) chunks[j].scrollIntoView({ block: 'nearest', behavior: 'smooth' });
        }
      }
      if (!video.paused && !video.ended) requestAnimationFrame(sgTick);
    }
    video.addEventListener('timeupdate', function() {
      if (video.paused) { requestAnimationFrame(sgTick); }
    });
    video.addEventListener('play', function() { requestAnimationFrame(sgTick); });
  }

  // Active tab state — null = "Things" (all public), otherwise a Ring id.
  let activeRingId = window.BEING_RING || null;
  // View mode: false = flat (chronological feed), true = tree (citrine.path).
  let treeView = false;
  // Cached feed contents so we can re-render when the user toggles modes
  // without re-fetching, and accumulate across "Load more" pages.
  let feedThings = [];
  let feedNextCursor = null;

  // sbf-001 (DAW redesign): Sacred-day timeline transport. Center is the
  // sacred day pinned to the playhead's horizontal position; zoom decides
  // the visible window width. The window doubles as the sift filter range.
  // Today's sacred day — the primary journey's (window.HexJourney).
  function currentSacredDay() { return window.HexJourney.day(); }
  // Zoom widths in days. SubuGlob intervals — 'all' is the whole primary
  // journey (its length once HexJourney loads; 10000 = the built-in 10k),
  // mega/major/minor are the canonical subu zooms. Ticks land on subu
  // boundaries (50/100/1000); density bucket size groups per-day counts
  // into bars (10K → 100d buckets, MEGA → 10d, MAJOR/MINOR → per-day).
  // sbf-009: icon = Phosphor glyph; label moves to the button title attr.
  const TIMELINE_ZOOMS = {
    all:   { width: 10000, tick: 1000, bucket: 100, label: '10K',
             icon: 'ph-globe-hemisphere-east' },
    mega:  { width:  1000, tick:  100, bucket:  10, label: 'MEGA',
             icon: 'ph-magnifying-glass-minus' },
    major: { width:   100, tick:   50, bucket:   1, label: 'MAJOR',
             icon: 'ph-magnifying-glass' },
    minor: { width:    50, tick:   10, bucket:   1, label: 'MINOR',
             icon: 'ph-magnifying-glass-plus' },
  };
  let timelineCenter = (window.PULSE_DAY != null) ? window.PULSE_DAY : currentSacredDay();
  let timelineZoom   = (window.PULSE_DAY != null) ? 'major' : 'all';
  // Once the primary journey is known: 'all' spans ITS length, and the
  // playhead re-centres on today by its genesis.
  window.HexJourney.ready.then(function (j) {
    if (!j.loaded) return;
    if (j.length) {
      TIMELINE_ZOOMS.all.width = j.length;
      TIMELINE_ZOOMS.all.label = j.length >= 1000 && j.length % 1000 === 0 ? (j.length / 1000) + 'K' : String(j.length);
      TIMELINE_ZOOMS.all.tick = Math.max(10, Math.pow(10, Math.floor(Math.log10(j.length)) - 1));
    }
    if (window.PULSE_DAY == null) timelineCenter = currentSacredDay();
    if (typeof renderTimeline === 'function') { try { renderTimeline(); } catch (e) {} }
  });

  // The visible sacred-day window. start may be negative (pre-genesis); the
  // sift filter clamps it to 0 so we don't query nonsense days.
  function timelineWindow() {
    const z = TIMELINE_ZOOMS[timelineZoom] || TIMELINE_ZOOMS.all;
    const half = Math.floor(z.width / 2);
    const start = timelineCenter - half;
    const end   = start + z.width;
    return { start: start, end: end, width: z.width, tick: z.tick,
             bucket: z.bucket, today: currentSacredDay(),
             center: timelineCenter, zoom: timelineZoom };
  }

  // sbf-007: Display sacred days as kilodays (÷1000). Decimal precision is
  // picked from the current zoom's tick size so tick labels stay clean —
  // 10K/MEGA-tick=1000 → integers, MEGA-tick=100 → tenths,
  // MAJOR-tick=50/MINOR-tick=10 → hundredths. Internal day arithmetic
  // stays in whole days; this is presentation only.
  function kilodayDigits() {
    const t = (TIMELINE_ZOOMS[timelineZoom] || TIMELINE_ZOOMS.all).tick;
    if (t >= 1000) return 0;
    if (t >= 100)  return 1;
    if (t >= 10)   return 2;
    return 3;
  }
  function formatKD(day, digits) {
    const d = (digits == null) ? kilodayDigits() : digits;
    const v = day / 1000;
    // Trim trailing zeros for whole numbers (1.0 → 1) but keep precision
    // for fractional values so the ruler reads as 0.1, 0.2, etc.
    return d === 0 ? String(Math.round(v)) : v.toFixed(d);
  }

  // sbf-006: Density waveform — Things-per-day histogram drawn behind the
  // segment wash. Cached per (being, start, end) so panning back to a
  // visited window is instant and we don't slam the API on every click.
  const densityCache = new Map();
  function fetchDensity(start, end) {
    const startClamped = Math.max(0, start);
    if (end < startClamped) return Promise.resolve({ days: {}, max: 0 });
    const key = beingName + ':' + startClamped + ':' + end;
    if (densityCache.has(key)) return Promise.resolve(densityCache.get(key));
    const url = '/api/things/density?being=' + encodeURIComponent(beingName)
              + '&start_day=' + startClamped + '&end_day=' + end;
    return fetch(url).then(r => r.ok ? r.json() : null).then(data => {
      const result = {
        days: (data && data.days) ? data.days : {},
        max:  (data && data.max)  ? data.max  : 0,
      };
      densityCache.set(key, result);
      return result;
    }).catch(() => ({ days: {}, max: 0 }));
  }

  // Aggregate per-day counts into zoom-appropriate buckets and return one
  // bar per non-empty bucket. side ∈ {past, today, future} keys the color.
  function densityBars(dens, w) {
    const bucket = Math.max(1, w.bucket);
    const buckets = new Map();
    const days = dens && dens.days ? dens.days : {};
    for (const k in days) {
      const day = parseInt(k, 10);
      if (isNaN(day) || day < w.start || day > w.end) continue;
      const idx = Math.floor((day - w.start) / bucket);
      buckets.set(idx, (buckets.get(idx) || 0) + (+days[k] || 0));
    }
    if (buckets.size === 0) return '';
    let max = 0;
    buckets.forEach(v => { if (v > max) max = v; });
    if (max <= 0) return '';
    const numBuckets = Math.max(1, Math.ceil(w.width / bucket));
    const slotPct = 100 / numBuckets;
    // Bars are slightly narrower than slots so neighbours read separately.
    const widthPct = Math.max(0.4, slotPct - 0.15).toFixed(3);
    let html = '';
    buckets.forEach((cnt, idx) => {
      const leftDay = w.start + idx * bucket;
      const center  = leftDay + Math.floor(bucket / 2);
      const side = center < w.today ? 'past'
                 : center > w.today ? 'future'
                 : 'today';
      // Square-root scale: rare days still register, hot days don't blow out.
      const heightPct = Math.min(100, 8 + Math.sqrt(cnt / max) * 92).toFixed(2);
      const left = (idx * slotPct).toFixed(3);
      const range = bucket > 1
        ? formatKD(leftDay, 3) + '–' + formatKD(leftDay + bucket - 1, 3)
        : formatKD(leftDay, 3);
      html += '<div class="bp-tl-bar bp-tl-bar-' + side
           +  '" style="left:' + left + '%; width:' + widthPct
           +  '%; height:' + heightPct + '%"'
           +  ' title="day ' + range + ': ' + cnt + ' Things"></div>';
    });
    return html;
  }

  function loadDensity() {
    const target = document.querySelector('#bp-things-section .bp-tl-density');
    if (!target) return;
    const w = timelineWindow();
    fetchDensity(w.start, w.end).then(dens => {
      // Re-query in case the timeline was re-rendered while we waited.
      const fresh = document.querySelector('#bp-things-section .bp-tl-density');
      if (!fresh) return;
      fresh.innerHTML = densityBars(dens, w);
    });
  }

  // sbf-008: Active-rings filter — which Rings have any Things in the
  // current timeline window. Tabs prune to that set so zooming in hides
  // empty tabs. activeRingIds = null means "show all" (the 10K-arc default,
  // identical to legacy behaviour); a Set means "filter to these ids".
  // "Things" tab is always rendered regardless.
  let activeRingIds = null;
  const activeRingsCache = new Map();
  function fetchActiveRings(start, end) {
    const startClamped = Math.max(0, start);
    if (end < startClamped) return Promise.resolve([]);
    const key = beingName + ':' + startClamped + ':' + end;
    if (activeRingsCache.has(key)) return Promise.resolve(activeRingsCache.get(key));
    const url = '/api/things/rings?being=' + encodeURIComponent(beingName)
              + '&visibility=public'
              + '&exclude=' + encodeURIComponent(SIFT_EXCLUDE)
              + '&start_day=' + startClamped + '&end_day=' + end;
    return fetch(url).then(r => r.ok ? r.json() : null).then(data => {
      const rings = (data && data.rings) ? data.rings : [];
      activeRingsCache.set(key, rings);
      return rings;
    }).catch(() => []);
  }
  // Refetch the FULL Ring list (no time window) and replace `beingRings`.
  // Same-origin fetch carries the hex_session cookie, so the server runs the
  // owner-bypass branch of api_things_rings and we get private-only Rings
  // too. Result is normalized to the {id, onyx, subtitle} shape the tab bar
  // already understands; pearl.title isn't on this endpoint, so subtitle is
  // empty for owner-only Rings (the tooltip just falls back to the label).
  // Re-renders the tab bar in-place; bails if the active tab vanished.
  function reloadRings() {
    if (!beingName) return Promise.resolve(beingRings);
    // The tab counts must use the SAME exclude list as the feed query, or
    // the badge lies — for the owner, fetchThings uses SIFT_EXCLUDE_AUTHED
    // (gaps/segments/commands kept) but the tree=1 endpoint here was always
    // querying with SIFT_EXCLUDE (public), which is why the Gap tab read
    // (1) while a click into Gap loaded a feed full of gaps. Mirror the
    // auth split that fetchThings already does.
    var tabExclude = isAuthed() ? SIFT_EXCLUDE_AUTHED : SIFT_EXCLUDE;
    var url = '/api/things/rings?being=' + encodeURIComponent(beingName)
            + '&tree=1'
            + '&exclude=' + encodeURIComponent(tabExclude);
    if (!isAuthed()) url += '&visibility=public';
    return fetch(url).then(function(r) { return r.ok ? r.json() : null; })
      .then(function(data) {
        var rings = (data && data.rings) ? data.rings : null;
        if (!rings) return beingRings;
        // Preserve any subtitles we already had (the tree endpoint includes
        // pearl.title, but only for rings the SQL touched — fallback covers
        // the rare case where a server-rendered ring is no longer present).
        var existingSubtitles = {};
        beingRings.forEach(function(r) { existingSubtitles[r.id] = r.subtitle || ''; });
        beingRings = rings.map(function(r) {
          return {
            id: r.id,
            onyx: r.morganite || r.onyx || '',
            subtitle: r.subtitle || existingSubtitles[r.id] || '',
            count: r.count || 0,
            is_root: !!r.is_root,
            root_id: r.root_id || null,
            parent_id: r.parent_id || null,
          };
        });

        // Layer recursive subtree counts over the flat tree=1 list. The
        // tree=1 endpoint reports each Ring's DIRECT thing count only;
        // a parent like Deck (with Card now nested under it) would show 0
        // even though the subtree holds hundreds. Walk top-level rings via
        // api_being_ring_children — that endpoint returns recursive
        // thing_count per immediate child of "root". Replace the flat
        // counts with subtree counts where we have them; rings the
        // recursive endpoint doesn't reach keep their direct count.
        var countsUrl = '/api/being/' + encodeURIComponent(beingName)
                      + '/rings/root/children';
        return fetch(countsUrl).then(function(r) { return r.ok ? r.json() : null; })
          .then(function(cdata) {
            var children = (cdata && cdata.children) ? cdata.children : [];
            var subtreeById = {};
            for (var i = 0; i < children.length; i++) {
              subtreeById[children[i].id] = children[i].thing_count;
            }
            beingRings = beingRings.map(function(r) {
              if (r.is_root && subtreeById[r.id] != null) {
                r = Object.assign({}, r, { count: subtreeById[r.id] });
              }
              return r;
            });
          })
          .catch(function() { /* recursive counts are a polish layer; ignore failures */ })
          .then(function() {
            // Drop the active-window cache; counts may have changed under
            // the new visibility scope.
            activeRingsCache.clear();
            // If the active tab no longer exists, fall back to "Things".
            if (activeRingId && !beingRings.some(function(r) { return r.id === activeRingId; })) {
              activeRingId = null;
            }
            rerenderTabs();
            return beingRings;
          });
      })
      .catch(function() { return beingRings; });
  }

  // Refresh the tab bar for the current window. Returns a promise so the
  // caller can chain a feed fetch after activeRingId may have been bumped
  // to null (when the previously-active Ring drops out of the window).
  function refreshTabsForWindow() {
    const w = timelineWindow();
    // 10K-arc: all Rings show. Skip the API roundtrip — it'd just return
    // the full set anyway and we'd waste a query on the common case.
    if (timelineZoom === 'all') {
      activeRingIds = null;
      return Promise.resolve().then(rerenderTabs);
    }
    return fetchActiveRings(w.start, w.end).then(rings => {
      activeRingIds = new Set(rings.map(r => r.id));
      // If the previously-active tab no longer has content in this window,
      // fall back to "Things" so the feed isn't pinned to an empty Ring.
      if (activeRingId && !activeRingIds.has(activeRingId)) {
        activeRingId = null;
      }
      rerenderTabs();
    });
  }
  function rerenderTabs() {
    const section = document.getElementById('bp-things-section');
    if (!section) return;
    const wrapEl = section.querySelector('.bp-tabs-wrap');
    if (!wrapEl) return;
    const fresh = document.createElement('div');
    fresh.innerHTML = renderTabs();
    if (!fresh.firstChild) return;
    wrapEl.parentNode.replaceChild(fresh.firstChild, wrapEl);
    // Don't re-call wireTabs — the click listener lives on document, so it
    // survives any wrap replacement. updateTabSubtitle still needs to run.
    updateTabSubtitle();
  }

  // Tab tree helpers — `beingRings` is a flat list with `is_root`/`root_id`/
  // `parent_id` tags. Roots render as the top tab bar; descendants render as
  // a sub-row when their root is the active tab.
  function getRootRings() {
    return beingRings.filter(function(r) { return r.is_root; });
  }
  // Delegates to thing-feed-shared.js (loaded before this chip) — same code
  // world-feed.js's ring tabs use, not a parallel copy. Local wrappers keep
  // every other call site in this file unchanged (still just getRingChildren(id)).
  function getRingChildren(parentId) {
    return window.ThingFeedShared.getRingChildren(beingRings, parentId);
  }
  // Walk the full subtree under ringId (any depth), not just direct
  // children — a ring with zero direct Things but a grandchild that has
  // content (e.g. Right Hand → Bsky, Deck → Card) still needs every level
  // pulled in or its own tab/case shows up empty.
  function getAllDescendantRingIds(ringId) {
    return window.ThingFeedShared.getAllDescendantRingIds(beingRings, ringId);
  }
  // ring.count is direct-members-only — organizational parents like Deck
  // (→ Card) or Right Hand (→ Bsky) always show 0 there even though they
  // hold real content one or more levels down. Badges should reflect what
  // clicking the tab actually reveals (fetchThings now expands to the full
  // subtree too), so sum direct + every descendant's direct count.
  function ringTotalCount(ring) {
    var total = ring.count || 0;
    for (const id of getAllDescendantRingIds(ring.id)) {
      const r = beingRings.find(function(x) { return x.id === id; });
      if (r) total += (r.count || 0);
    }
    return total;
  }
  // Returns the root id we should highlight for the current activeRingId.
  // - null when "Things" tab is active
  // - the ring's own id when activeRingId is itself a root
  // - the ring's `root_id` when activeRingId is a descendant
  function activeRootId() {
    if (!activeRingId) return null;
    var ring = beingRings.find(function(r) { return r.id === activeRingId; });
    if (!ring) return null;
    return ring.is_root ? ring.id : (ring.root_id || null);
  }

  // Build tabs HTML — "Things" + each root Ring + tree-view toggle, all in
  // a single .bp-tabs flex row. Exactly one root may be "expanded": that root
  // renders as a `.bp-tab-case` (a labeled inline container) with its child
  // pills nested directly inside, replacing its collapsed pill. Other roots
  // stay as collapsed pills. activeRingIds === null means show every Ring
  // (legacy 10K-arc behaviour); otherwise we prune to rings present in the
  // timeline window.
  function renderTabs() {
    let html = '<div class="bp-tabs-wrap">';
    html += '<div class="bp-tabs">';
    const expandedRootId = activeRootId();
    const thingsActive = activeRingId === null ? ' bp-tab-active' : '';
    html += '<button class="bp-tab' + thingsActive + '" data-ring="">'
          + '<span class="bp-tab-icon"><i class="ph-fill ph-cube"></i></span>'
          + 'Things'
          + '</button>';
    for (const ring of getRootRings()) {
      // A root counts as "active in window" if it OR any of its descendants
      // is in activeRingIds — keeps the parent pill visible even though the
      // sift API returns only leaf ids.
      if (activeRingIds !== null) {
        const inWindow = activeRingIds.has(ring.id)
          || getRingChildren(ring.id).some(function(c) { return activeRingIds.has(c.id); });
        if (!inWindow) continue;
      }
      const label = ringLabel(ring);
      const isExpanded = (expandedRootId === ring.id);
      if (!isExpanded) {
        // Collapsed pill — counts badge tells the user how many descendants
        // would appear if they clicked.
        const childCount = getRingChildren(ring.id).length;
        html += '<button class="bp-tab" data-ring="' + esc(ring.id) + '">'
              + '<span class="bp-tab-icon"><i class="ph-fill ph-circle"></i></span>'
              + esc(label)
              + (childCount > 0 ? '<span class="bp-tab-child-count">' + childCount + '</span>' : '')
              + '</button>';
        continue;
      }
      // Expanded "case": parent label + children pills, all inline.
      // The wrapper is a div so it can hold the inner buttons; the click
      // handler keys off `.bp-tab` on the inner elements (label and each
      // child pill), so the wrapper itself is not clickable.
      const labelActiveCls = (activeRingId === ring.id) ? ' bp-tab-active' : '';
      html += '<div class="bp-tab-case">';
      html += '<button class="bp-tab bp-case-label' + labelActiveCls + '"'
            + ' data-ring="' + esc(ring.id) + '">'
            + esc(label)
            + '</button>';
      var children = getRingChildren(ring.id);
      if (activeRingIds !== null) {
        children = children.filter(function(c) { return activeRingIds.has(c.id); });
      }
      if (children.length > 0) {
        html += '<span class="bp-case-sep" aria-hidden="true"></span>';
        for (const child of children) {
          const ca = activeRingId === child.id ? ' bp-tab-active' : '';
          const childTotal = ringTotalCount(child);
          html += '<button class="bp-tab bp-subtab' + ca + '" data-ring="' + esc(child.id) + '">'
                + esc(ringLabel(child))
                + (childTotal ? '<span class="bp-subtab-count">' + childTotal + '</span>' : '')
                + '</button>';
        }
      }
      html += '</div>';
    }
    // Tree-view toggle now lives inline with the "Rings" section title (see
    // renderRingsTitle) so the wrapping tab row never orphans it on a new
    // line. The click handler still keys off [data-tree-toggle] either way.
    html += '</div>';   // closes .bp-tabs
    html += '</div>';   // closes .bp-tabs-wrap (was missing — caused the
                        // browser parser to nest everything after this row
                        // inside .bp-tabs-wrap, so when rerenderTabs() did
                        // wrapEl.parentNode.replaceChild(...) the swap took
                        // out the feed too and the freshly-painted Things
                        // disappeared)
    return html;
  }

  // Render the "Rings" section title with the tree-view toggle pinned to the
  // right edge. Re-renders on every tree-mode flip so the icon/title stays
  // accurate. The toggle keeps the same data-tree-toggle attribute the click
  // delegator already handles — no wiring change needed.
  function renderRingsTitle() {
    const treeActive = treeView ? ' bp-tab-active' : '';
    const treeTip = treeView ? 'Flat view' : 'Tree view';
    return '<div class="bp-section-title bp-rings-title">'
         + '<span>Rings</span>'
         + '<button class="bp-tab bp-tree-toggle' + treeActive + '"'
         +   ' data-tree-toggle="1" type="button"'
         +   ' title="' + treeTip + '" aria-label="' + treeTip + '">'
         +   '<span class="bp-tab-icon"><i class="ph-fill ph-tree-structure"></i></span>'
         + '</button>'
         + '</div>';
  }

  // Fetch Things scoped to active tab. Uses the universal sift API
  // (/api/things) — being-scoped, visibility-aware, structural sapphires
  // excluded. Relative URL keeps subdomain context (hex.hexcraft.dev) and
  // lets the hex_session cookie ride along automatically.
  //
  // SIFT_EXCLUDE is the public-feed view: noisy/structural sapphires the
  // anonymous viewer doesn't need. SIFT_EXCLUDE_AUTHED is the owner view:
  // strip only the deeply-structural plumbing (rings/decks/chips/sessions)
  // and let gaps, segments, commands, snapshots, etc. show through so the owner
  // can actually see their working state on their own page.
  // moment: chronicle parts (Day 00561) — the sealed chronicle/blip is the card, its
  // moments are read back with △ day, never listed beside their whole.
  const SIFT_EXCLUDE = 'gap,segment,command,command-history,snapshot,updated,'
                     + 'moon,fingerprint,session,ring,deck,chip,flag,moment';
  const SIFT_EXCLUDE_AUTHED = 'session,fingerprint,chip,ring,deck,gap,moment';
  function fetchThings(ringId, cursor) {
    const authed = isAuthed();
    const exclude = authed ? SIFT_EXCLUDE_AUTHED : SIFT_EXCLUDE;
    let url = '/api/things?being=' + encodeURIComponent(beingName)
            + '&exclude=' + encodeURIComponent(exclude)
            + '&limit=20'
;
    // Anonymous viewers are pinned to public Things. Authed viewers leave
    // the visibility filter off — the server drops it for the owner anyway,
    // and an authed-but-not-owner request is still re-pinned to public on
    // the server side (defense in depth).
    if (!authed) url += '&visibility=public';
    if (ringId) {
      // Many rings (not just roots) hold no Things directly — content can
      // live any number of levels deeper (Deck → Card, Right Hand → Bsky,
      // Right Hand → Mesh-sphere → Database-mirror-architecture). Asking the
      // API for just the clicked ring id returns an empty feed for these
      // organizational parents, so we always expand to "this ring + its full
      // descendant subtree" via the comma-separated form the sift API
      // already supports.
      var ringParam = ringId;
      var descendants = getAllDescendantRingIds(ringId);
      if (descendants.length > 0) {
        ringParam = [ringId].concat(descendants).join(',');
      }
      url += '&ring=' + encodeURIComponent(ringParam);
    }
    if (cursor) url += '&cursor=' + encodeURIComponent(cursor);
    // On pulse day pages, always pin the feed to exactly that day.
    // Otherwise apply the timeline window when zoomed in (sbf-002).
    if (window.PULSE_DAY != null) {
      url += '&start_day=' + window.PULSE_DAY + '&end_day=' + window.PULSE_DAY;
    } else if (timelineZoom !== 'all') {
      const w = timelineWindow();
      url += '&start_day=' + Math.max(0, w.start) + '&end_day=' + w.end;
    }
    return fetch(url).then(r => r.ok ? r.json() : null).catch(() => null);
  }

  // ─── Tree view (Ring hierarchy) ──────────────────────────────────────
  // Tree mode walks the Ring tree via the API: each folder is a Ring Thing,
  // children are sub-Rings (sapphire='ring' AND diamond.ring=parent_id), and
  // leaves are Things in that Ring. citrine.path is no longer parsed — it
  // stays only as gaze-tooltip metadata.

  // Cache keyed by Ring id (UUID) or the literal "root" for top-level Rings.
  // Each entry: { children: [{id,title,order_by,thing_count,ring_count}],
  //               directThings: [...], loaded: bool }.
  const ringCache = new Map();
  // Set of Ring ids whose folders are currently expanded.
  const expandedRings = new Set();

  // Fetch one Ring's children + direct Things. "root" has no direct Things
  // because it's a virtual parent for top-level Rings.
  function loadRingNode(ringId) {
    const existing = ringCache.get(ringId);
    if (existing && existing.loaded) return Promise.resolve(existing);
    const childrenUrl = location.origin
      + '/api/being/' + encodeURIComponent(beingName)
      + '/rings/' + encodeURIComponent(ringId) + '/children';
    const childrenP = fetch(childrenUrl).then(r => r.ok ? r.json() : null).catch(() => null);
    const thingsP = ringId === 'root'
      ? Promise.resolve({ things: [] })
      : fetchThings(ringId, null);
    return Promise.all([childrenP, thingsP]).then(([cdata, tdata]) => {
      const children = (cdata && cdata.children) ? cdata.children : [];
      const directThings = (tdata && tdata.things) ? tdata.things : [];
      const node = { children, directThings, loaded: true };
      ringCache.set(ringId, node);
      return node;
    });
  }

  // Render one Ring as a folder. If expanded + loaded, recurse into children.
  function renderRingFolder(ring) {
    const open = expandedRings.has(ring.id);
    const cached = ringCache.get(ring.id);
    const cnt = ring.thing_count || 0;
    const subRings = ring.ring_count || 0;
    let html = '<div class="bp-tree-folder' + (open ? ' bp-tree-open' : '') + '">';
    html += '<button class="bp-tree-folder-header" type="button"'
          + ' data-folder-id="' + esc(ring.id) + '">';
    html += '<i class="bp-tree-chevron ph-fill '
          + (open ? 'ph-folder-open' : 'ph-folder') + '"></i>';
    html += '<span class="bp-tree-folder-name">'
          + esc(ring.title || ring.morganite || ring.onyx || ring.id.slice(0, 8))
          + '</span>';
    if (subRings > 0) {
      html += '<span class="bp-tree-ring-count" title="sub-Rings">'
            + subRings + '○</span>';
    }
    if (cnt > 0) html += '<span class="bp-tree-count">' + cnt + '</span>';
    html += '</button>';
    html += '<div class="bp-tree-folder-children">';
    if (open) {
      if (cached && cached.loaded) {
        html += renderThingsList(cached.directThings, function(item) {
          return '<div class="bp-tree-leaf">' + item + '</div>';
        });
        for (const sub of cached.children) {
          html += renderRingFolder(sub);
        }
      } else {
        html += '<div class="bp-tree-loading">loading…</div>';
      }
    }
    html += '</div></div>';
    return html;
  }

  // Render the tree for the active tab. activeRingId=null → "root" (top-level
  // Rings as folders). activeRingId=<uuid> → that Ring's direct Things plus
  // its sub-Rings as folders.
  function renderRingTree(target) {
    const rootId = activeRingId || 'root';
    const node = ringCache.get(rootId);
    if (!node || !node.loaded) {
      target.innerHTML = '<div class="bp-loading">loading…</div>';
      return;
    }
    if (node.children.length === 0 && node.directThings.length === 0) {
      target.innerHTML = '<div class="bp-empty">No public Things yet</div>';
      return;
    }
    let html = '<div class="bp-tree">';
    html += renderThingsList(node.directThings, function(item) {
      return '<div class="bp-tree-leaf">' + item + '</div>';
    });
    for (const ring of node.children) {
      html += renderRingFolder(ring);
    }
    html += '</div>';
    target.innerHTML = html;
  }

  // Click handler — toggles expand/collapse, lazy-loads children on first
  // expand, then re-renders the whole tree (cheap; everything is cached).
  // Delegated on the feed element itself so it survives innerHTML rewrites;
  // a flag keeps it idempotent across re-renders.
  function wireTreeToggles(target) {
    if (target.__treeWired) return;
    target.__treeWired = true;
    target.addEventListener('click', function(e) {
      const header = e.target.closest && e.target.closest('[data-folder-id]');
      if (!header) return;
      const ringId = header.getAttribute('data-folder-id');
      if (!ringId) return;
      if (expandedRings.has(ringId)) {
        expandedRings.delete(ringId);
        renderRingTree(target);
        return;
      }
      expandedRings.add(ringId);
      const cached = ringCache.get(ringId);
      if (cached && cached.loaded) {
        renderRingTree(target);
        return;
      }
      // Optimistic render so the user sees the chevron flip + spinner;
      // the cached structure stays consistent because we set expanded first.
      renderRingTree(target);
      loadRingNode(ringId).then(() => renderRingTree(target));
    });
  }

  // Sticky sacred-day header — one per day, inserted before the first Thing
  // of that day. The CSS pins it to the top of the viewport while you scroll.
  function renderDayHeader(sd) {
    return '<div class="bp-day-header">'
         + '<span class="bp-day-num">Day ' + pad5(sd) + '</span>'
         + '</div>';
  }
  // Render a list of Things with a day header inserted whenever the sacred
  // day rolls over. `wrap` is an optional per-Thing wrapper (used by tree
  // mode for `<div class="bp-tree-leaf">`). lastDay carries between calls
  // so callers that emit multiple groups (e.g. tree folders) can chain.
  // System/machinery Things — gaze exhaust, not content. Hidden from the feed
  // so days aren't crowded (or left looking empty) by command logs, snapshots,
  // moons, etc. The being page is for real Things, not the daily noise.
  var FEED_HIDDEN_TYPES = new Set([
    'command-history', 'snapshot', 'moon', 'status-change', 'session',
    'build-metrics', 'gem-slot', 'fingerprint', 'solidified', 'gaze'
  ]);
  function isFeedHidden(t) {
    var gv = t.gem_values || {};
    var sap = (typeof gv.sapphire === 'string' ? gv.sapphire : '') || t.type || '';
    return FEED_HIDDEN_TYPES.has(sap);
  }
  function renderThingsList(things, wrap, lastDayRef) {
    let html = '';
    for (const t of things) {
      if (isFeedHidden(t)) continue;
      const item = renderThing(t);
      if (!item) continue;
      html += wrap ? wrap(item, t) : item;
    }
    return html;
  }

  function renderFlatFeed(things, nextCursor) {
    let html = '';
    if (things && things.length > 0) {
      html += renderThingsList(things);
      if (nextCursor) {
        html += '<button class="bp-more" data-cursor="' + esc(nextCursor) + '">Retrieve More Things…</button>';
      }
    } else {
      html += '<div class="bp-empty">No public Things yet</div>';
    }
    return html;
  }

  // Render the cached feed into target using the current mode. Flat mode
  // pulls from feedThings/feedNextCursor; tree mode walks ringCache and
  // lazy-loads the active root if it isn't cached yet.
  // Return a live reference to the feed element. Re-queries every call so a
  // detached node from a previous IIFE / container.innerHTML reset can never
  // be silently written to. If the element is missing (mid-rebuild or never
  // scaffolded), recreate it under #bp-things-section so the feed always has
  // somewhere to land. Returns null only when the section itself is gone.
  function getFeedEl() {
    var section = document.getElementById('bp-things-section');
    if (!section) return null;
    var feed = section.querySelector('.bp-feed');
    if (feed) return feed;
    feed = document.createElement('div');
    feed.className = 'bp-feed';
    section.appendChild(feed);
    return feed;
  }

  // ─── TTMT — Thing Mover Thing ────────────────────────────────────────────
  // Conveyor belt for Things: scroll-driven infinite loader, append-only DOM,
  // skeleton placeholders, pier end state. Feed is its own scroll container.

  function getTMTRowPx() {
    const w = window.innerWidth;
    return w >= 1200 ? 80 : w >= 800 ? 72 : 64;
  }
  function getTMTCols() {
    return window.innerWidth >= 1200 ? 12 : window.innerWidth >= 800 ? 8 : 6;
  }
  var TMT_SCALE_MAP = {
    'stb-subu': [[2,1],[1,1],[1,1]],
    'stb-tiny': [[4,1],[2,1],[2,1]],
    'stb-s':    [[4,3],[3,3],[2,3]],
    'stb-m':    [[6,4],[4,3],[3,3]],
    'stb-l':    [[12,4],[8,4],[6,4]],
    'stb-xl':   [[12,5],[8,5],[6,5]],
    'stb-xxl':  [[12,7],[8,7],[6,7]],
    'stb-tab':  [[12,3],[8,3],[6,3]],
  };
  function getTMTSpec(scale, type) {
    var cols = getTMTCols();
    var idx = cols === 12 ? 0 : cols === 8 ? 1 : 2;
    if (type === 'video') return [cols, 4];
    return (TMT_SCALE_MAP[scale] || [[cols,2],[cols,2],[cols,2]])[idx];
  }
  function tmt_estimateHeight(things) {
    var cols = getTMTCols();
    var rowFill = [];
    function used(r) { return r < rowFill.length ? rowFill[r] : 0; }
    function mark(r, add) { while (rowFill.length <= r) rowFill.push(0); rowFill[r] += add; }
    things.forEach(function(t) {
      var spec = getTMTSpec(t.scale || calcScale(t), t.type);
      var c = spec[0], rows = spec[1];
      for (var row = 0; ; row++) {
        var fits = true;
        for (var rr = row; rr < row + rows; rr++) { if (used(rr) + c > cols) { fits = false; break; } }
        if (fits) { for (var rr = row; rr < row + rows; rr++) mark(rr, c); break; }
      }
    });
    return rowFill.length * getTMTRowPx();
  }
  var _tmtResizeOff = null;
  function ttmt_lockScroll(feedEl, then) {
    // Window scrolls now — no height locking needed.
    if (_tmtResizeOff) { _tmtResizeOff(); _tmtResizeOff = null; }
    _tmtResizeOff = function() {};
    if (then) requestAnimationFrame(function() { requestAnimationFrame(then); });
  }
  function ttmt_appendItems(feedEl, things) {
    var sentinel = feedEl.querySelector('.bp-tmt-sentinel');
    var temp = document.createElement('div');
    temp.innerHTML = renderThingsList(things);
    var node;
    while ((node = temp.firstElementChild)) {
      if (sentinel) feedEl.insertBefore(node, sentinel);
      else feedEl.appendChild(node);
    }
    wireReadMore(feedEl);
  }
  var _tmtSkeletonScales = ['stb-s','stb-tiny','stb-m','stb-tiny','stb-s','stb-tiny'];
  function ttmt_showSkeletons(feedEl, count) {
    var sentinel = feedEl.querySelector('.bp-tmt-sentinel');
    for (var i = 0; i < (count || 6); i++) {
      var sk = document.createElement('div');
      sk.className = 'bp-item bp-ttmt-skeleton';
      sk.setAttribute('data-scale', _tmtSkeletonScales[i % _tmtSkeletonScales.length]);
      if (sentinel) feedEl.insertBefore(sk, sentinel);
      else feedEl.appendChild(sk);
    }
  }
  function ttmt_clearSkeletons(feedEl) {
    feedEl.querySelectorAll('.bp-ttmt-skeleton').forEach(function(n) { n.remove(); });
  }
  function ttmt_showPier(feedEl) {
    if (feedEl.querySelector('.bp-ttmt-pier')) return;
    var pier = document.createElement('div');
    pier.className = 'bp-ttmt-pier';
    pier.innerHTML = '<div class="bp-ttmt-pier-line"></div>';
    feedEl.appendChild(pier);
  }
  var _tmtScrollOff = null;
  function wireTMT(feedEl) {
    if (_tmtScrollOff) { _tmtScrollOff(); _tmtScrollOff = null; }
    feedEl.querySelectorAll('.bp-tmt-sentinel').forEach(function(s) { s.remove(); });
    feedEl.querySelectorAll('.bp-ttmt-pier').forEach(function(p) { p.remove(); });
    if (treeView) return;
    var moreBtn = feedEl.querySelector('.bp-more');
    if (moreBtn) moreBtn.style.display = 'none';
    if (!feedNextCursor) { ttmt_showPier(feedEl); return; }
    var fetching = false;
    // Auto-load (the self-loop that fills the initial viewport) is capped so a
    // tall viewport / non-growing layout can't runaway-load the whole DB. Past
    // the cap, further loads happen only on genuine user scroll.
    var autoLoads = 0, MAX_AUTOLOADS = 12;
    function check(userScroll) {
      if (fetching || !feedNextCursor) return;
      var fromBottom = document.documentElement.scrollHeight - window.scrollY - window.innerHeight;
      if (fromBottom > 600) return;
      if (!userScroll && autoLoads >= MAX_AUTOLOADS) return;
      fetching = true;
      ttmt_showSkeletons(feedEl, 6);
      fetchThings(activeRingId, feedNextCursor).then(function(data) {
        fetching = false;
        ttmt_clearSkeletons(feedEl);
        if (!data) {
          // Network error or bad response — keep cursor so next scroll retries
          return;
        }
        var more = data.things || [];
        feedThings = feedThings.concat(more);
        feedNextCursor = data.next_cursor || null;
        if (more.length) { ttmt_appendItems(feedEl, more); decorateLids(); beatHearts(); animateReposts(); animateFollows(); }
        if (!feedNextCursor) {
          if (_tmtScrollOff) { _tmtScrollOff(); _tmtScrollOff = null; }
          ttmt_showPier(feedEl);
        } else {
          autoLoads++;
          setTimeout(check, 100);
        }
      });
    }
    function onFeedScroll() { check(true); }
    window.addEventListener('scroll', onFeedScroll, { passive: true });
    _tmtScrollOff = function() { window.removeEventListener('scroll', onFeedScroll); };
    setTimeout(check, 0);
  }

  function renderFeed(target) {
    if (!treeView) {
      var feedEl = target.classList && target.classList.contains('bp-feed')
        ? target
        : target.querySelector('.bp-feed');
      if (!feedEl) return;
      feedEl.innerHTML = renderThingsList(feedThings);
      wireReadMore(feedEl);
      ttmt_lockScroll(feedEl, function() { wireTMT(feedEl); });
      return;
    }
    const rootId = activeRingId || 'root';
    const cached = ringCache.get(rootId);
    wireTreeToggles(target);
    if (!cached || !cached.loaded) {
      target.innerHTML = '<div class="bp-loading">loading…</div>';
      loadRingNode(rootId).then(() => {
        if (!treeView) return;
        if ((activeRingId || 'root') !== rootId) return;
        renderRingTree(target);
        wireReadMore(target);
      });
      return;
    }
    renderRingTree(target);
    wireReadMore(target);
  }

  // Replace the cached feed with a fresh page and render.
  function renderFeedInto(target, things, nextCursor) {
    feedThings = (things || []).slice();
    feedNextCursor = nextCursor || null;
    renderFeed(target);
  }

  // Wire up the "Load more" pagination button — fetches next page,
  // appends to the cached feed, and re-renders in the active mode.
  function wireMoreButton(target) {
    const moreBtn = target.querySelector('.bp-more');
    if (!moreBtn) return;
    moreBtn.addEventListener('click', function() {
      const cursor = moreBtn.getAttribute('data-cursor');
      if (!cursor) return;
      moreBtn.disabled = true;
      moreBtn.textContent = 'Retrieving…';
      const savedScrollY = window.scrollY;
      fetchThings(activeRingId, cursor).then(function(data) {
        const more = (data && data.things) ? data.things : [];
        feedThings = feedThings.concat(more);
        feedNextCursor = (data && data.next_cursor) ? data.next_cursor : null;
        renderFeed(target);
        // Restore scroll after innerHTML replacement — prevents jump to anchor
        // element (usually a failing <video>) caused by browser scroll anchoring.
        window.scrollTo({ top: savedScrollY, behavior: 'instant' });
      });
    });
  }

  // Reflect the active ring's long descriptive title (pearl.title) below the
  // tab bar. Empty when "Things" or no subtitle exists, so the row collapses.
  function updateTabSubtitle() {
    const sub = document.getElementById('bp-tab-subtitle');
    if (!sub) return;
    const ring = beingRings.find(r => r.id === activeRingId);
    const text = ring ? ringSubtitle(ring) : '';
    sub.textContent = text;
    sub.style.display = text ? '' : 'none';
  }

  // sbf-001 (DAW): Render the timeline transport — top row of controls,
  // a track with past/future segments + the NOW playhead, ruler ticks, and
  // a small readout of the current center day. Single-track for v1; the
  // full multi-calendar DAW is sacred-calendars territory.
  function renderTimeline() {
    const w = timelineWindow();
    // Position helpers — fraction across the visible window (clamped 0..1).
    const frac = (day) => Math.max(0, Math.min(1, (day - w.start) / w.width));
    const todayPct = (frac(w.today) * 100).toFixed(2) + '%';
    // Past segment ends at today (or at window end if today is past it).
    const pastEnd = Math.min(w.today, w.end);
    const pastPct = pastEnd > w.start
      ? ((pastEnd - w.start) / w.width * 100).toFixed(2) + '%'
      : '0%';
    // Today-marker is a 1-day band so it has visible width even at full zoom.
    const todayLeft = (frac(w.today) * 100).toFixed(2) + '%';
    const dayWidth = Math.max(0.5, (1 / w.width) * 100).toFixed(3) + '%';

    // Tick marks aligned to multiples of w.tick within the visible range.
    // Labels render as kilodays (sbf-007) — formatted with the precision
    // appropriate for the current zoom.
    let ticks = '';
    const firstTick = Math.ceil(w.start / w.tick) * w.tick;
    for (let d = firstTick; d <= w.end; d += w.tick) {
      const left = (frac(d) * 100).toFixed(2) + '%';
      ticks += '<div class="bp-tl-tick" style="left:' + left + '">'
            +  '<span>' + formatKD(d) + '</span></div>';
    }

    let html = '<div class="bp-timeline">';
    // Transport row.
    html += '<div class="bp-tl-transport">';
    html += '<div class="bp-tl-seek">';
    // Seek stride = one window width at the current zoom (sbf-008).
    // Phosphor transport icons; labels live in title (sbf-010).
    html += '<button class="bp-tl-btn" data-tl="back" title="−' + w.width + ' days" aria-label="seek back">'
         +  '<i class="ph-fill ph-skip-back"></i></button>';
    html += '<button class="bp-tl-btn bp-tl-now" data-tl="now" title="NOW" aria-label="NOW">'
         +  '<i class="ph-fill ph-crosshair"></i></button>';
    html += '<button class="bp-tl-btn" data-tl="fwd" title="+' + w.width + ' days" aria-label="seek forward">'
         +  '<i class="ph-fill ph-skip-forward"></i></button>';
    html += '</div>';
    html += '<div class="bp-tl-zoom">';
    // Icon-only zoom buttons; label moves to title for hover (sbf-009).
    for (const k of Object.keys(TIMELINE_ZOOMS)) {
      const z = TIMELINE_ZOOMS[k];
      const active = timelineZoom === k ? ' bp-tl-z-active' : '';
      html += '<button class="bp-tl-zbtn' + active + '" data-zoom="' + esc(k) + '"'
            + ' type="button" title="' + esc(z.label) + '" aria-label="' + esc(z.label) + '">'
            + '<i class="ph-fill ' + esc(z.icon) + '"></i></button>';
    }
    html += '</div>';
    html += '</div>';

    // Track — single Time lane (extends before & after the 10K cycle).
    // Past=green, today=gold, future=purple (matches ThreeJS SubuGlass).
    // Clicking seeks center to day.
    html += '<div class="bp-tl-track" data-tl-seek="1" title="Click to seek">';
    html += '<div class="bp-tl-lane-label">Time</div>';
    // sbf-006: density bars sit behind the segment wash (z-index 0); the
    // sqrt-scaled height comes from /api/things/density loaded async.
    html += '<div class="bp-tl-density"></div>';
    html += '<div class="bp-tl-past" style="width:' + pastPct + '"></div>';
    if (w.today < w.end) {
      // Future band starts at today and extends to the right edge of the
      // window (or covers the whole bar when today is before the window).
      const futureStartDay = Math.max(w.today, w.start);
      const futureLeftPct = (frac(futureStartDay) * 100).toFixed(2) + '%';
      const futureWidthPct = ((w.end - futureStartDay) / w.width * 100).toFixed(2) + '%';
      html += '<div class="bp-tl-future" style="left:' + futureLeftPct
           +  '; width:' + futureWidthPct + '"></div>';
    }
    if (w.today >= w.start && w.today <= w.end) {
      html += '<div class="bp-tl-today" style="left:' + todayLeft + '; width:' + dayWidth + '"></div>';
      html += '<div class="bp-tl-playhead" style="left:' + todayPct + '"></div>';
    }
    // sbf-009: collapsed readout — kiloday floats inside the bar at the
    // window center, naturally landing on the playhead when at NOW. Pull
    // toward the relevant edge near the boundary so the text never clips.
    const centerFracPct = (frac(w.center) * 100);
    const centerStyle = 'left:' + centerFracPct.toFixed(2) + '%';
    const centerClass = centerFracPct > 80 ? ' bp-tl-overlay-r'
                      : centerFracPct < 20 ? ' bp-tl-overlay-l' : '';
    html += '<div class="bp-tl-overlay' + centerClass + '" style="' + centerStyle
         +  '" title="window ' + formatKD(Math.max(0, w.start)) + '–' + formatKD(w.end) + '">'
         +  formatKD(w.center, 3) + '</div>';
    html += '</div>';

    // Ruler beneath the track — tick labels at multiples of zoom's tick size.
    html += '<div class="bp-tl-ruler">' + ticks + '</div>';

    html += '</div>';
    return html;
  }

  // Extract track-only HTML (no transport buttons) for Runeboard SubuGlass 2D.
  function renderTimelineTrack() {
    const w = timelineWindow();
    const frac = (day) => Math.max(0, Math.min(1, (day - w.start) / w.width));
    const todayPct  = (frac(w.today) * 100).toFixed(2) + '%';
    const pastEnd   = Math.min(w.today, w.end);
    const pastPct   = pastEnd > w.start ? ((pastEnd - w.start) / w.width * 100).toFixed(2) + '%' : '0%';
    const todayLeft = (frac(w.today) * 100).toFixed(2) + '%';
    const dayWidth  = Math.max(0.5, (1 / w.width) * 100).toFixed(3) + '%';
    let ticks = '';
    const firstTick = Math.ceil(w.start / w.tick) * w.tick;
    for (let d = firstTick; d <= w.end; d += w.tick) {
      ticks += '<div class="bp-tl-tick" style="left:' + (frac(d) * 100).toFixed(2) + '%">'
             + '<span>' + formatKD(d) + '</span></div>';
    }
    const centerFracPct = (frac(w.center) * 100);
    const centerClass = centerFracPct > 80 ? ' bp-tl-overlay-r' : centerFracPct < 20 ? ' bp-tl-overlay-l' : '';
    let html = '<div class="bp-tl-track">';
    html += '<div class="bp-tl-lane-label">Time</div>';
    html += '<div class="bp-tl-density"></div>';
    html += '<div class="bp-tl-past" style="width:' + pastPct + '"></div>';
    if (w.today < w.end) {
      const futureStartDay = Math.max(w.today, w.start);
      html += '<div class="bp-tl-future" style="left:' + (frac(futureStartDay) * 100).toFixed(2)
            + '%; width:' + ((w.end - futureStartDay) / w.width * 100).toFixed(2) + '%"></div>';
    }
    if (w.today >= w.start && w.today <= w.end) {
      html += '<div class="bp-tl-today" style="left:' + todayLeft + '; width:' + dayWidth + '"></div>';
      html += '<div class="bp-tl-playhead" style="left:' + todayPct + '"></div>';
    }
    html += '<div class="bp-tl-overlay' + centerClass + '" style="left:' + centerFracPct.toFixed(2) + '%">'
          + formatKD(w.center, 3) + '</div>';
    html += '</div>';
    html += '<div class="bp-tl-ruler">' + ticks + '</div>';
    return html;
  }

  // Expose renderThing for Runeboard forge 2D view
  window.__bpRenderThing = renderThing;
  window.__bpRenderForge2D = renderForge2D;
  // Gem data-point clicks route the Runeboard straight to the Gems tab.
  window.__bp2dSetTab = function (which) { if (which === 'gems' || which === 'thing') _forge2dTab = which; };
  // Resolves relational Things (reposts/likes/follows) to their SOURCE content
  // (or a bsky.app link) — the Runeboard uses this so a focused repost shows
  // the post it points at instead of a dump of raw DIDs/CIDs.
  window.__bpRenderGaze = renderGazeContent_polished;

  // Expose timeline API for Runeboard SubuGlass 2D view
  window.__bpTimeline = {
    track: renderTimelineTrack,
    window: timelineWindow,
    zoom:  function(z) { if (TIMELINE_ZOOMS[z]) { timelineZoom = z; } },
    seek:  function(dir) {
      const stride = (TIMELINE_ZOOMS[timelineZoom] || TIMELINE_ZOOMS.all).width;
      if (dir === 'back') timelineCenter -= stride;
      else if (dir === 'fwd') timelineCenter += stride;
      else if (typeof dir === 'number') timelineCenter = dir;
      else timelineCenter = currentSacredDay();
      timelineCenter = Math.max(0, Math.round(timelineCenter));
    },
    getZoom: function() { return timelineZoom; },
    getCenter: function() { return timelineCenter; },
    loadDensityInto: function(el) {
      if (!el) return;
      const w = timelineWindow();
      fetchDensity(w.start, w.end).then(dens => {
        if (el.isConnected) el.innerHTML = densityBars(dens, w);
      });
    }
  };

  // sbf-002 (DAW): Wire the timeline — transport, zoom, and click-to-seek.
  // Any change re-renders the timeline in place and reloads the feed with
  // the new window. The Ring tab survives (timeline × ring intersect).
  function wireTimeline() {
    const section = document.getElementById('bp-things-section');
    if (!section) return;
    const tlEl = section.querySelector('.bp-timeline');
    if (!tlEl) return;

    function reload() {
      // Re-render the timeline so the playhead, segments, and active zoom
      // reflect the new state, then refetch the feed with the new window.
      const fresh = document.createElement('div');
      fresh.innerHTML = renderTimeline();
      tlEl.parentNode.replaceChild(fresh.firstChild, tlEl);
      // Re-bind on the new node.
      wireTimeline();
      // sbf-006: refresh density waveform for the new window (cached).
      loadDensity();
      // Always re-query .bp-feed — it can be replaced by container.innerHTML
      // resets on multi-boot, and the captured ref would be stale.
      const feedEl = getFeedEl();
      if (feedEl) feedEl.innerHTML = '<div class="bp-loading">loading...</div>';
      // sbf-008: prune the tab bar to Rings with content in this window
      // BEFORE fetching the feed. refreshTabsForWindow may bump
      // activeRingId to null if the previously-active Ring drops out, so
      // the feed fetch needs to happen after that's settled — otherwise
      // the feed would still be pinned to the now-hidden Ring.
      refreshTabsForWindow().then(() => {
        const liveFeed = getFeedEl();
        if (!liveFeed) return;
        if (treeView) {
          ringCache.clear();
          renderFeed(liveFeed);
          return;
        }
        return fetchThings(activeRingId, null).then(data => {
          const things = (data && data.things) ? data.things : [];
          const next = (data && data.next_cursor) ? data.next_cursor : null;
          // Re-query again post-fetch in case another boot replaced the
          // section while we were waiting on the network.
          const stillLive = getFeedEl();
          if (stillLive) renderFeedInto(stillLive, things, next);
        });
      });
    }

    tlEl.addEventListener('click', function(e) {
      // Zoom buttons.
      const zbtn = e.target.closest('[data-zoom]');
      if (zbtn) {
        const z = zbtn.getAttribute('data-zoom');
        if (!z || z === timelineZoom || !TIMELINE_ZOOMS[z]) return;
        timelineZoom = z;
        reload();
        return;
      }
      // Transport buttons — stride = current window width (sbf-008).
      const tbtn = e.target.closest('[data-tl]');
      if (tbtn) {
        const action = tbtn.getAttribute('data-tl');
        const stride = timelineWindow().width;
        if (action === 'back') timelineCenter -= stride;
        else if (action === 'fwd') timelineCenter += stride;
        else if (action === 'now') timelineCenter = currentSacredDay();
        else return;
        reload();
        return;
      }
      // bp-tl-overlay: two-step pulse navigation (mirrors dice UX).
      const overlay = e.target.closest('.bp-tl-overlay');
      if (overlay) {
        e.stopPropagation();
        if (overlay.classList.contains('bp-tl-overlay-confirm')) {
          var d = Math.max(0, Math.round(timelineCenter));
          window.location.href = '/pulse-' + String(d).padStart(5, '0');
        } else {
          overlay.classList.add('bp-tl-overlay-confirm');
          var origText = overlay.textContent;
          overlay.textContent = 'Enter →';
          setTimeout(function() {
            document.addEventListener('click', function dismiss(ev) {
              if (!ev.target || !ev.target.closest || !ev.target.closest('.bp-tl-overlay-confirm')) {
                overlay.classList.remove('bp-tl-overlay-confirm');
                overlay.textContent = origText;
              }
              document.removeEventListener('click', dismiss);
            });
          }, 0);
        }
        return;
      }
      // Click-to-seek on the track — translate click x to a sacred day.
      const track = e.target.closest('[data-tl-seek]');
      if (track) {
        const rect = track.getBoundingClientRect();
        const x = (e.clientX - rect.left) / rect.width;
        const w = timelineWindow();
        timelineCenter = Math.round(w.start + x * w.width);
        reload();
        return;
      }
    });
  }

  // Wire tab clicks — refresh the feed when the active tab changes,
  // and flip view mode when the tree toggle is clicked.
  // Click listener is bound ONCE on document — that's the only DOM node
  // guaranteed to outlive every rerender + every IIFE re-execution. Each
  // wireTabs call only updates the subtitle and (idempotently) ensures the
  // global listener exists. Element references are re-queried inside the
  // handler each time it fires (via getFeedEl), so a stale wrap from a
  // prior render can never silently swallow clicks.
  let __bpTabsBound = false;
  function wireTabs() {
    updateTabSubtitle();
    if (__bpTabsBound) return;
    __bpTabsBound = true;
    document.addEventListener('click', function(e) {
      if (!e.target.closest || !e.target.closest('#bp-things-section')) return;

      // Gaze: log card clicks as Things for Traveler tracking.
      const gazeItem = e.target.closest('.bp-item');
      if (gazeItem) fireGaze(gazeItem.getAttribute('data-doc'));

      // Tree-view toggle — flip mode and re-render from cached state.
      const treeBtn = e.target.closest('[data-tree-toggle]');
      if (treeBtn) {
        treeView = !treeView;
        treeBtn.classList.toggle('bp-tab-active', treeView);
        const tip = treeView ? 'Flat view' : 'Tree view';
        treeBtn.setAttribute('title', tip);
        treeBtn.setAttribute('aria-label', tip);
        const fEl = getFeedEl();
        if (fEl) renderFeed(fEl);
        return;
      }

      const btn = e.target.closest('.bp-tab');
      if (!btn) return;
      const ringId = btn.getAttribute('data-ring') || null;
      if (ringId === activeRingId) return;
      activeRingId = ringId;
      updateTabSubtitle();
      // Replace the wrap so the case appears/swaps. Listener stays put.
      rerenderTabs();
      const fEl = getFeedEl();
      if (!fEl) return;
      fEl.innerHTML = '<div class="bp-loading">loading...</div>';
      if (treeView) {
        renderFeed(fEl);
        return;
      }
      fetchThings(activeRingId, null).then(function(data) {
        const things = (data && data.things) ? data.things : [];
        const next = (data && data.next_cursor) ? data.next_cursor : null;
        // The feed element may have been re-rendered between fetch start and
        // resolution — re-query so we always paint into the current DOM.
        const liveFeed = getFeedEl();
        if (liveFeed) renderFeedInto(liveFeed, things, next);
      });
    });
  }

  // Resolve a did:plc or did:web string to its real PDS serviceEndpoint.
  // location.origin is only the PDS when Portal itself hosts the repo --
  // false for a did:plc identity (e.g. Hex's own), whose real repo lives
  // wherever its PLC record points (often Bluesky's own infra). Works for
  // any {name}.hexcraft.dev Being subdomain too: each resolves its own
  // did via /.well-known/atproto-did, independent of this host.
  function resolveAtprotoPds(did) {
    var docUrl;
    if (did.indexOf('did:plc:') === 0) {
      docUrl = 'https://plc.directory/' + encodeURIComponent(did);
    } else if (did.indexOf('did:web:') === 0) {
      var domain = did.slice('did:web:'.length).split(':')[0].replace(/%3A/gi, ':');
      docUrl = 'https://' + domain + '/.well-known/did.json';
    } else {
      return Promise.resolve(null);
    }
    return fetch(docUrl)
      .then(r => r.ok ? r.json() : null)
      .then(doc => {
        if (!doc || !Array.isArray(doc.service)) return null;
        const pds = doc.service.find(s => s.id === '#atproto_pds' || s.type === 'AtprotoPersonalDataServer');
        return (pds && pds.serviceEndpoint) ? pds.serviceEndpoint : null;
      })
      .catch(() => null);
  }

  // Step 1: Resolve handle → DID (atproto)
  const didUrl = location.origin + '/.well-known/atproto-did';

  // Idempotent boot guard — only the FIRST IIFE that reaches the rebuild
  // step actually rewrites container.innerHTML. Subsequent IIFEs (the chip
  // can re-execute on multi-load paths we can't always control) skip the
  // destructive rebuild so a later, slower boot never wipes a feed that's
  // already painted. Each IIFE can still call reloadRings() on its own to
  // refresh the in-memory tab data; the rebuild is what matters.
  console.log('[bp #' + __bpRun + '] reaching DID fetch');
  fetch(didUrl)
    .then(r => r.ok ? r.text() : null)
    .catch(() => null)
    .then(did => {
      console.log('[bp #' + __bpRun + '] DID resolved=' + (did ? did.trim() : '(none)') + ', booted=' + !!window.__bpBooted);
      // If another IIFE has already rendered the page, leave it alone.
      if (window.__bpBooted) { reloadRings(); return; }
      if (!did) {
        // Only show the empty-state if nothing has been rendered yet —
        // never wipe a working profile because of a transient DID hiccup.
        if (!document.getElementById('bp-things-section')) {
          container.innerHTML = '<div class="bp-empty">Being not found</div>';
        }
        return;
      }
      did = did.trim();

    // Resolve the real PDS before building profileUrl — location.origin is
    // only correct when this DID's repo is actually hosted here. Falls back
    // to location.origin if resolution fails, same as before this fix.
    const profileFetch = resolveAtprotoPds(did).then(pdsBase => {
      const profileUrl = (pdsBase || location.origin) + '/xrpc/com.atproto.repo.getRecord?repo=' +
        encodeURIComponent(did) + '&collection=app.bsky.actor.profile&rkey=self';
      return fetch(profileUrl).then(r => r.ok ? r.json() : null);
    }).catch(() => null);

    console.log('[bp #' + __bpRun + '] starting Promise.all (profile + nerve + fetchThings)');
    Promise.all([
      // Bluesky profile is best-effort — a 404 (not yet published) or any
      // network error must NOT propagate into the rebuild path. Both .ok
      // check and .catch coerce every failure mode to null, which the
      // destructure below treats as "no profile" and falls back to the
      // being's onyx name.
      profileFetch,
      fetch(location.origin + '/api/domains/' + host).then(r => r.ok ? r.json() : null).catch(() => null),
      fetchThings(null, null),
    ]).then(([profileData, nerveData, thingsData]) => {
      var thingsCount = (thingsData && thingsData.things) ? thingsData.things.length : 0;
      console.log('[bp #' + __bpRun + '] Promise.all resolved, things=' + thingsCount + ', booted=' + !!window.__bpBooted);
      // Same guard at the inner edge — Promise.all latency means a second
      // IIFE could have completed between our fetch start and resolve.
      if (window.__bpBooted) { console.log('[bp #' + __bpRun + '] losing race, abort rebuild'); return; }
      window.__bpBooted = true;
      const profile = profileData && profileData.value ? profileData.value : {};
      const displayName = profile.displayName || beingName || 'Being';
      const description = profile.description || '';
      const things = thingsData && thingsData.things ? thingsData.things : [];
      const nextCursor = thingsData && thingsData.next_cursor ? thingsData.next_cursor : null;
      // bp-anchor chip instances — each a standalone Thing (sapphire=bp-anchor),
      // hydrated client-side by /init/chips/bp-anchor.js. Replaces the old
      // nerveData.data.links-driven .bp-link loop. Per-being ordered list
      // comes from this domain's nerve config (nerve-<name>.anchor_links);
      // falls back to Hex's default set for hosts with no override.
      const DEFAULT_ANCHOR_LINKS = [
        '24908561-dd0a-4426-98e6-21d8499b59b3', // Portal
        '64b39997-b1aa-4b32-b85a-616365e43b1c', // Lumen
        '58a98dba-034a-4478-b7ff-14769e24624a', // GitHub
        '6c55ebda-750e-4a23-a8c8-c4b401620923', // Bluesky
        '918b2b7b-92d4-4d98-a691-624797b86a32', // Music
        '98466713-3ca9-472d-8817-46c2fd5ae94f'  // Email
      ];
      const anchorThingIds = (nerveData && nerveData.sacred && nerveData.data && Array.isArray(nerveData.data.anchor_links))
        ? nerveData.data.anchor_links
        : DEFAULT_ANCHOR_LINKS;

      let html = '<div class="bp-card">';
      html += '<div class="bp-glyph" data-icon="lego"></div>';
      html += '<div class="bp-name">' + esc(displayName) + '</div>';
      html += '<div class="bp-handle">' + esc(handle)
            + '<span class="bp-auth-dot" id="bp-auth-dot"'
            + ' title="Showing your private feed"'
            + ' aria-label="Authenticated">●</span>'
            + '</div>';
      html += '<div class="bp-did">' + esc(did) + '</div>';
      // Links sit below the handle/did group, inside the card.
      // No section title — the link chips speak for themselves.
      html += '<div class="bp-links">';
      for (const thingId of anchorThingIds) {
        html += '<div class="bp-anchor" data-thing-id="' + esc(thingId) + '"></div>';
      }
      html += '</div>';
      if (description) {
        html += '<div class="bp-bio">' + esc(description) + '</div>';
      }
      html += '</div>';

      // SECTION 2 — three stacked blocks, each with its own bp-section-title:
      //   SubuGlass → the DAW timeline (sacred-arc transport).
      //   Rings     → the Ring tab bar (filters down to Rings with content
      //               in the SubuGlass window).
      //   Things    → the feed itself (the actual Things matching the
      //               timeline window × active Ring intersection).
      // The wrapping #bp-things-section stays so wireTabs/wireTimeline can
      // still scope their queries — the children are what got renamed.
      html += '<div class="bp-section" id="bp-things-section">';
      html += renderRingsTitle();
      html += renderTabs();
      html += '<div class="bp-tab-subtitle" id="bp-tab-subtitle"></div>';
      html += '<div class="bp-feed"></div>';
      html += '</div>';

      container.innerHTML = html;
      console.log('[bp #' + __bpRun + '] container rebuilt, painting ' + things.length + ' things into feed');

      // .bp-anchor / .bp-glyph instances just landed in the DOM — hydrate them now
      // (each chip's own DOMContentLoaded scan already fired before this point).
      if (window.hxBpAnchor) window.hxBpAnchor.hydrate(container);
      if (window.hxBpGlyph) window.hxBpGlyph.hydrate(container);

      // Thing Lens deep-link: /thing/<facet>/<uuid> on a being subdomain opens
      // that Thing in-place on the Slab via runeboard_II's window.rb2FocusThing
      // (same path as a card click — no page takeover). Fires once; RB2 may
      // still be booting so retry briefly. See Thing-Lens.00382 scroll.
      maybeThingLensDeepLink();

      // The avatar glyph paints with the "lego" default immediately above for
      // a fast first render, then upgrades to this being's own ruby.icon if
      // one is set — every being should show its own icon, not a shared
      // default. being.id is already in thingsData (no extra round-trip to
      // resolve it), so this is just one follow-up fetch for the full Thing.
      const beingId = thingsData && thingsData.being && thingsData.being.id;
      if (beingId) {
        fetch(location.origin + '/api/things/' + encodeURIComponent(beingId))
          .then(r => r.ok ? r.json() : null)
          .catch(() => null)
          .then(res => {
            const icon = res && res.data && res.data.gem_values && res.data.gem_values.ruby && res.data.gem_values.ruby.icon;
            if (!icon || icon === 'lego') return;
            const glyphEl = container.querySelector('.bp-glyph');
            if (!glyphEl) return;
            glyphEl.setAttribute('data-icon', icon);
            if (window.hxBpGlyph) window.hxBpGlyph.hydrate(container);
          });
      }

      // Render the feed for the default ("Things") tab and wire up tabs.
      const feedEl = getFeedEl();
      if (feedEl) renderFeedInto(feedEl, things, nextCursor);
      else console.warn('[bp #' + __bpRun + '] getFeedEl() returned null after rebuild — feed will not paint');

      // Forensic MutationObserver on the freshly-painted feed. The feed is
      // disappearing even though the chip only runs once and paints 20
      // Things successfully — meaning something OUTSIDE the chip is wiping
      // .bp-feed after we paint. The observer logs every mutation that
      // touches the feed (or its descendants) along with a stack trace, so
      // the next console replay tells us who the culprit is — another chip,
      // a setTimeout callback, an event listener, anything.
      try {
        var feedWatch = getFeedEl();
        // Forensic-only: logs every feed mutation with a stack trace. Gated off
        // by default — with the infinite loader it fires thousands of times and
        // freezes the page. Enable with window.__bpDebugFeed = true when hunting.
        if (window.__bpDebugFeed && feedWatch && !feedWatch.__bpFeedObserved) {
          feedWatch.__bpFeedObserved = true;
          var obs = new MutationObserver(function(mutations) {
            mutations.forEach(function(m) {
              var addedTags = [];
              for (var i = 0; i < m.addedNodes.length; i++) {
                var n = m.addedNodes[i];
                addedTags.push((n.tagName || n.nodeName) + (n.className ? '.' + String(n.className).split(' ')[0] : ''));
              }
              var removedTags = [];
              for (var j = 0; j < m.removedNodes.length; j++) {
                var n2 = m.removedNodes[j];
                removedTags.push((n2.tagName || n2.nodeName) + (n2.className ? '.' + String(n2.className).split(' ')[0] : ''));
              }
              var live = getFeedEl();
              var liveCount = live ? live.children.length : -1;
              console.warn(
                '[bp #' + __bpRun + '] FEED MUTATED type=' + m.type +
                ' target=' + (m.target.tagName || m.target.nodeName) +
                '.' + (m.target.className || '') +
                ' attr=' + (m.attributeName || '-') +
                ' added=[' + addedTags.join(',') + ']' +
                ' removed=[' + removedTags.join(',') + ']' +
                ' liveFeedChildren=' + liveCount
              );
              console.warn('[bp #' + __bpRun + '] FEED MUTATED stack:\n' + new Error('feed-mutation').stack);
            });
          });
          obs.observe(feedWatch, { childList: true, subtree: true, attributes: true, characterData: true });
          console.log('[bp #' + __bpRun + '] feed MutationObserver attached, watching .bp-feed');
        }
      } catch (e) {
        console.warn('[bp #' + __bpRun + '] failed to attach feed observer:', e);
      }

      // Defensive post-paint retry. Hex reported that the initial fetch
      // sometimes lands the feed empty even when the API returns Things,
      // and that clicking any tab fixes it (same fetchThings path, just
      // running a moment later). Microtask the same call here so a silent
      // first-paint failure recovers without a user click. The renderFlatFeed
      // path guarantees the feed shows either bp-item children or a
      // .bp-empty marker on success, so we can detect a no-op render and
      // re-attempt without stomping a working paint.
      setTimeout(function() {
        var live = getFeedEl();
        if (!live) return;
        if (live.querySelector('.bp-item') || live.querySelector('.bp-empty')) return;
        console.log('[bp #' + __bpRun + '] post-paint retry: feed empty, re-fetching');
        fetchThings(activeRingId, null).then(function(data) {
          var t = (data && data.things) ? data.things : [];
          var nc = (data && data.next_cursor) ? data.next_cursor : null;
          var f = getFeedEl();
          if (f) renderFeedInto(f, t, nc);
          console.log('[bp #' + __bpRun + '] post-paint retry: painted ' + t.length + ' things');
        });
      }, 0);

      wireTabs();
      wireTimeline();
      loadDensity();
      wirePickup();
      decorateLids();
      beatHearts();
      animateReposts();
      animateFollows();
      wireGaze();
      // Server-rendered BEING_RINGS is public-only. Once the chip is up,
      // refetch the Ring list with the cookie attached so the owner's
      // private-only Rings appear as tabs without waiting for a user action.
      reloadRings();

      // Auth-aware feed refresh. init-terminal.setAuth() dispatches
      // window 'hex:auth' on login/logout. We flip the indicator class on
      // the container, drop cached anonymous responses (so paginating won't
      // mix public + private pages), and re-fetch the active tab from page
      // 1 with the new visibility scope.
      function applyAuthState() {
        if (isAuthed()) container.classList.add('bp-authed');
        else container.classList.remove('bp-authed');
      }
      function refetchFeed() {
        // Tree-mode caches are scoped by Ring id; blow them away so reopening
        // a folder fetches with the new auth scope instead of a stale page.
        ringCache.clear();
        const target = getFeedEl();
        if (!target) return;
        if (treeView) {
          renderFeed(target);
          return;
        }
        fetchThings(activeRingId, null).then(data => {
          const t = (data && data.things) ? data.things : [];
          const nc = (data && data.next_cursor) ? data.next_cursor : null;
          // Re-query post-fetch so a replaced section doesn't leave the new
          // page painted onto a detached node.
          const live = getFeedEl();
          if (live) renderFeedInto(live, t, nc);
        });
      }
      applyAuthState();
      window.addEventListener('hex:auth', function() {
        applyAuthState();
        // Refetch Ring list first — private-only Rings appear/disappear with
        // auth state. Then refetch the feed and density so they line up with
        // whatever tab the user ends up on.
        reloadRings().then(function() {
          refetchFeed();
          if (typeof loadDensity === 'function') loadDensity();
        });
      });
    });
  });
})();
```
