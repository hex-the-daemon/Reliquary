---
Name: runeboard_II
Kind: chip
Body:
  title: init-runeboard_II
Mark:
  content_type: application/javascript
Time:
  edited: 1797983550
Access:
  tags:
  - portal
  - init
  - runeboard
  - 3d
  - mylar
  visibility: public
---

# runeboard_II

The exact body served at `/init/chips/runeboard_II.js`.

```javascript
// HXC v2 (Day 00553, css-tokens): token colors for canvas and three.js, live with the wand.
// rgb/rgba/num resolve a swatch (--swatch-*) or a Color by value (--color-<OKLCh name>) ONCE —
// painted to a 1×1 canvas and read back, so hex and the wand's oklch() both work — and cache it.
// track(scene) registers a three.js scene: when the wand changes a color (hx-color-changed), every
// material in a tracked scene whose color was that swatch's old value is repainted to the new one
// (meshes runeboard_II tints by chamber anchor — userData.hxAnchor — are left to it).
var HXC = window.HXC || {}; window.HXC = HXC;
if (!(HXC.v >= 2)) (function () {
  var cache = {}, probe = null, scenes = [], last = {};
  function varOf(name) { return (/^\d{3}_\d{2}-/.test(name) ? '--color-' : '--swatch-') + name; }
  function rgb(name, fb) {
    if (cache[name]) return cache[name];
    var v = getComputedStyle(document.documentElement).getPropertyValue(varOf(name)).trim(), out = fb;
    if (v) { try {
      probe = probe || document.createElement('canvas'); probe.width = probe.height = 1;
      var p = probe.getContext('2d', { willReadFrequently: true });
      p.clearRect(0, 0, 1, 1); p.fillStyle = '#000'; p.fillStyle = v; p.fillRect(0, 0, 1, 1);
      var d = p.getImageData(0, 0, 1, 1).data; out = [d[0], d[1], d[2]];
    } catch (e) {} }
    if (out) cache[name] = out; return out;
  }
  function toNum(c) { return (c[0] << 16) | (c[1] << 8) | c[2]; }
  HXC.rgb = rgb;
  HXC.rgba = function (name, a, fb) { var c = rgb(name, fb) || fb; return 'rgba(' + c[0] + ',' + c[1] + ',' + c[2] + ',' + a + ')'; };
  HXC.num = function (name, fb) { var c = rgb(name, null); var n = c ? toNum(c) : fb; if (last[name] === undefined) last[name] = n; return n; };
  HXC.track = function (scene) { if (scene && scenes.indexOf(scene) < 0) scenes.push(scene); return scene; };
  function repaint() {
    cache = {};
    var remap = {}, any = false;
    Object.keys(last).forEach(function (name) {
      var c = rgb(name, null); if (!c) return; var nv = toNum(c);
      if (nv !== last[name]) { remap[last[name]] = nv; last[name] = nv; any = true; }
    });
    if (!any) return;
    function fix(col) { if (col && col.getHex) { var h = col.getHex(); if (Object.prototype.hasOwnProperty.call(remap, h)) col.setHex(remap[h]); } }
    scenes.forEach(function (s) {
      if (s.background && s.background.isColor) fix(s.background);
      s.traverse(function (o) {
        if (o.isLight) fix(o.color);
        var ms = o.material ? (Array.isArray(o.material) ? o.material : [o.material]) : [];
        ms.forEach(function (m) { if (!m || (m.userData && m.userData.hxAnchor)) return; fix(m.color); fix(m.emissive); });
      });
    });
  }
  document.addEventListener('hx-color-changed', function () { setTimeout(repaint, 0); });
  HXC.v = 2;
})();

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


// Suppress RB1 immediately — before IIFE, before DOMContentLoaded.
(function() { var r = document.getElementById('runeboard'); if (r) r.style.cssText = 'display:none!important'; })();

/* runeboard_II.js — Runeboard II
 * Pill that morphs through four states. As it grows, its corners
 * soften less — radius shrinks as footprint expands.
 *
 * State cycle (toggle advances forward, ◌ collapses):
 *   COMPRESSED → MORGANITE → EXPANDED → MYLAR → COMPRESSED
 *
 * Requires: anime.js (loaded before this script in init-shell.html)
 */

var RuneboardII = (function () {
  // Self-contained swatch resolver — colors come from --swatch-<name> :root vars
  // (Swatch/Color Things), not hardcoded. window.swatch if present, else inline.
  // Falls back when the CSS var is empty (no Color/Swatch Things impressed
  // yet, or the page never rendered palette_root_css()) instead of
  // returning "" -- an empty value read falsy, silencing dot-tint CSS
  // entirely and rendering LEDs/dots black-on-black. Many swatch names
  // already encode their own hex (e.g. "ui-4ab8d0" -> #4ab8d0); use that
  // when present for the exact real color, else a visible neutral so
  // nothing is ever invisible for lack of a Color Thing.
  var swatch = window.swatch || function (n) {
    var v = getComputedStyle(document.documentElement).getPropertyValue((/^\d{3}_\d{2}-/.test(n) ? '--color-' : '--swatch-') + n).trim();
    if (v) return v;
    var hexMatch = /(?:^|-)([0-9a-fA-F]{6})$/.exec(n);
    return hexMatch ? '#' + hexMatch[1] : '#888888';
  };

    // Width is constant. Only height and corner radius change as the board grows.
    var RB2_WIDTH = 360;
    var STATES = {
        compressed: {
            height: 62, radius: 14,
            showMorganite: false, expanded: false
        },
        // Mylar Solo: content pane only, no keyboard — tooltip replacement.
        // Opened by clicking any .bp-item when the board is closed.
        mylar_solo: {
            height: 500, radius: 14,
            showMorganite: false, expanded: false,
            mylar: true
        },
        morganite: {
            height: 240, radius: 18,   // keys out: bar + keys, no spare band (Day 00562; was 306)
            showMorganite: true, expanded: false
        },
        expanded: {
            height: 460, radius: 14,
            showMorganite: true, expanded: true, input: true
        },
        // Mylar: content pane above the keyboard, no input area.
        // mylar key names the content variant — 'dev' wires the debug pane.
        mylar: {
            height: 864, radius: 12,
            showMorganite: true, expanded: false,
            mylar: true
        },
        // Mylar + Input: the working state — content pane AND the composer
        // together (mirrors forge.app, where input always sits with the views).
        // The keyboard stays below; the composer rides between mylar and keys.
        mylar_input: {
            height: 864, radius: 12,
            showMorganite: true, expanded: false,
            mylar: true, input: true
        }
    };

    // Cycle order — keyboard first. Mylar Solo is NOT in the cycle:
    // it only appears when a box is clicked (transitionTo('mylar_solo')
    // from the .bp-item handler); advancing from there adds the keyboard.
    //
    //   Air                        (compressed)
    //   Earth · Morganite          (morganite — keyboard only)
    //   Fire  · Mylar + Keyboard   (mylar)
    //   Fire  · Keyboard + Input   (expanded)
    var ORDER = ['compressed', 'morganite', 'mylar', 'mylar_input', 'expanded'];
    var orderIdx = 0;

    // No glyph prefix (Day 00556): a command goes out exactly as typed. A glyph is
    // typed like any other character — the elemental wand puts one in the composer.

    // Mylar = the *subject* (what is being looked at). View = the *lens*
    // (2D / 3D / Text) — orthogonal axis selected by the View pill on
    // the result box. The Mylar State button cycles subjects; switching
    // subject snaps to that subject's default view.
    //
    // Things/Gems share a focusedThing — the pair toggle hops between
    // those two subjects without changing what's focused.
    var MYLAR_SUBJECTS = ['portal', 'subuglass', 'spiral', 'pulse', 'hexcube', 'grimoire', 'slab', 'forge', 'cycles', 'state', 'ache'];
    var VIEWS = ['text', '2d', '3d'];
    var SUBJECT_DEFAULT_VIEW = {
        portal:     'text',   // text = Portal manifest, 2D = spectraglyph feed (audio wisps)
        subuglass:  '2d',     // default: responsive timeline track
        pulse:      '2d',     // the heartbeat — cycle donut, flat lens
        hexcube:    '2d',
        grimoire:   'text',
        slab:       '2d',     // coin / card / dice unified
        feed:       '2d',     // spectraglyph (audio wisps)
        forge:      '2d',     // default: rich Thing detail card
        spiral:     '2d',     // The Spiral — baked ribbon + live gap dice, top view
        // cycles/state/ache (Day 401): anchors + subject dots exist, but no
        // baked mylar content yet — 'text' view falls through to the
        // existing '— rendering not yet implemented —' placeholder.
        cycles:     'text',
        state:      'text',
        ache:       'text'
    };
    // Glyph layer that best matches each Mylar subject's interaction context.
    // 'being' is the outer page context (not a Mylar subject) — used on load.
    var SUBJECT_DEFAULT_LAYER = {
        portal:     'wands',
        subuglass:  'cycles',
        pulse:      'cycles',
        hexcube:    'coords',
        grimoire:   'wands',
        slab:       'coords',
        feed:       'cycles',
        forge:      'elemental',
        spiral:     'wands',
        being:      'wands'
    };
    var currentSubject = 'portal';
    var subjectIdx = MYLAR_SUBJECTS.indexOf(currentSubject);
    var currentView = SUBJECT_DEFAULT_VIEW[currentSubject];
    // Cached "focused Thing" used by both thing + gems variants so a
    // single fetch feeds both views.
    var focusedThing = null;
    var focusedThingFetching = false;
    // A gem data-point was clicked on the feed card — remember WHICH gem so
    // the Mylar opens on the gems palette (not the Thing view). Persists
    // across the multiple renders an open triggers; cleared when the user
    // switches lens/pair or opens another Thing without a gem click.
    var focusedGemsWant = null;

    // Portal-authoritative cosmic cycle table (△ pulse json). SubuGlass +
    // Pulse read THIS instead of re-deriving from the clock — one source, no
    // period drift (the old chip Moon-period=29 vs canonical 29.5 bug). Null
    // until the socket answers; both lenses fall back to epoch math meanwhile.
    var livePulse = null;
    var livePulseFetching = false;
    function refreshLivePulse() {
        if (livePulseFetching || typeof hxRun !== 'function') return;
        livePulseFetching = true;
        hxRun('△ pulse json').then(function (out) {
            try {
                var j = JSON.parse(out);
                if (j && Array.isArray(j.cycles)) livePulse = j;
            } catch (e) {}
            livePulseFetching = false;
            rerenderIfActive('subuglass');
            rerenderIfActive('pulse');
        }).catch(function () { livePulseFetching = false; });
    }

    // HexCube 2D nav state cache
    var hexcubeNav = null;
    var hexcubeNavFetching = false;

    // Subu / Spectraglyph clock helpers — the Spectraglyph Mylar renders this.
    // phase and the Spectraglyph Mylar render this content.
    //   sacred day → 5-digit zero-padded ("00358")
    //   time       → 4-digit HHMM
    //   cycle      → moon/mercury/venus phase counters (TBD layout)
    function pad(n, w) { return String(n).padStart(w, '0'); }
    function subuDigits() {
        var now = new Date();
        return {
            day:  pad(sacredDay(), 5),
            time: pad(now.getHours(), 2) + pad(now.getMinutes(), 2),
            seconds: pad(now.getSeconds(), 2)
        };
    }

    // Dev Mylar reads the same data dev-overlay surfaces:
    //   world chip manifest (fetched), exposed gems (window.__hexGems),
    //   Sacred Day (epoch math), and a recent-rolls counter for context.
    // Sacred day from the primary journey (window.HexJourney — top of
    // this chip). Was a copied epoch (1749400000, 16:26 UTC day flips).
    function sacredDay() { return window.HexJourney.day(); }
    var devChips = [];
    var devChipsFetching = false;
    function kickDevChipsFetch() {
        if (devChips.length || devChipsFetching) return;
        devChipsFetching = true;
        var world = window.WORLD_NAME ||
            new URLSearchParams(location.search).get('world') || 'cosmostack';
        fetch('/api/things/' + encodeURIComponent(world) + '/chips')
            .then(function (r) { return r.ok ? r.json() : null; })
            .then(function (j) {
                devChipsFetching = false;
                devChips = (j && j.chips) || [];
                rerenderIfActive('portal');
            })
            .catch(function () { devChipsFetching = false; });
    }

    // Roll Mylar consumes the dice world's existing event stream —
    // every settled die dispatches 'dice-landed' on window. We
    // keep a newest-first ring buffer feeding our rendering.
    var diceLandings = [];
    var MAX_LANDINGS = 12;
    window.addEventListener('dice-landed', function (e) {
        var d = (e && e.detail) || {};
        diceLandings.unshift({
            face: d.face != null ? d.face : (d.faceIndex != null ? d.faceIndex : '?'),
            title: d.title || d.faceTitle || '',
            t: Date.now()
        });
        if (diceLandings.length > MAX_LANDINGS) diceLandings.length = MAX_LANDINGS;
        rerenderIfActive('slab');
    });

    // Click a .bp-item → focus that Thing into the Thing/Gems Mylar
    // and pop the Runeboard open if it isn't already in mylar state.
    function fetchAndFocus(docId, onSet) {
        fetch('/api/things/' + encodeURIComponent(docId))
            .then(function (r) { return r.ok ? r.json() : null; })
            .then(function (j) {
                if (!j) return;
                focusedThing = j.data || j;
                if (onSet) onSet();
            })
            .catch(function () {});
    }

    document.addEventListener('click', function (e) {
        // LED toggle — yellow = light palette, purple = dark palette
        var led = e.target.closest('#rb2-led');
        if (led) {
            ledOn = !ledOn;
            led.classList.toggle('off', !ledOn);
            document.documentElement.classList.toggle('bp-palette-light', ledOn);
            return;
        }
        // Wand pip cycle
        var pip = e.target.closest('.rb2-wand-pip');
        if (pip) {
            var wandIdx = parseInt(pip.dataset.wandIdx, 10);
            if (currentLayer === 'color' && wandIdx === 0) { colorChainPip(0); return; }
            // Day 00553 — wand sets: the pip cycles THIS column through the set you're in, then the
            // charge wand (the wand for wands), then round again. Leaving a set = pip to charge.
            var setW = (LAYER_WAND_MAP[currentLayer] || []).filter(function (w, k, a) { return a.indexOf(w) === k; });
            var saved = columnFace[wandIdx]; columnFace[wandIdx] = null;
            var base = wandFaceName(currentLayer, wandIdx) || (currentLayer === 'keyboard' ? null : setW[0]);
            columnFace[wandIdx] = saved;
            var cyc = [base].concat(setW.filter(function (w) { return w !== base; })).concat(['charge']);
            var curF = columnFace[wandIdx] || base;
            var nextF = cyc[(cyc.indexOf(curF) + 1) % cyc.length];
            columnFace[wandIdx] = (nextF === base) ? null : nextF;
            if (nextF === 'charge') renderChargeWand();
            applyWandLayer(wandIdx, currentLayer);
            if (nextF === 'colorchain' || nextF === 'coloradj') setTimeout(paintColorLayer, 0);
            document.dispatchEvent(new CustomEvent('rb2-layer-changed'));
            saveWandPref();
            logEvent('wand[' + wandIdx + '] \u2192 ' + (nextF || (currentLayer + ' (default)')));
            return;
        }
        // Pull Mylar's action button.
        var pullBtn = e.target.closest('.rb2-pull-btn[data-action="pull"]');
        if (pullBtn) { doPull(); return; }
        // Forge card mass-truncation toggle (more / less).
        var moreBtn = e.target.closest('.rb2-forge-more');
        if (moreBtn) {
            forgeBodyExpanded = !forgeBodyExpanded;
            var fmp = document.querySelector('#rb2 .rb2-pane-mylar');
            if (fmp) renderMylarPane(fmp, currentSubject, currentView);
            e.preventDefault();
            return;
        }
        // View pill — switch lens without changing subject.
        var vchip = e.target.closest('.rb2-view-chip');
        if (vchip) {
            var nv = vchip.dataset.view;
            if (viewsFor(currentSubject).indexOf(nv) >= 0 && nv !== currentView) {
                focusedGemsWant = null;   // lens change leaves the gem palette
                currentView = nv;
                logEvent('view · ' + currentSubject + ' · ' + nv);
                if (current !== 'mylar') transitionTo('mylar');
                var vpane = document.querySelector('#rb2 .rb2-pane-mylar');
                renderMylarPane(vpane, currentSubject, currentView);
            }
            e.preventDefault();
            return;
        }
        // Dot-pill view button — view selector inside expanded active subject dot
        var dvchip = e.target.closest('.rb2-dot-view');
        if (dvchip) {
            var dnv = dvchip.dataset.view;
            if (viewsFor(currentSubject).indexOf(dnv) >= 0 && dnv !== currentView) {
                focusedGemsWant = null;   // lens change leaves the gem palette
                currentView = dnv;
                logEvent('view · ' + currentSubject + ' · ' + dnv);
                if (current !== 'mylar') transitionTo('mylar');
                var dvpane = document.querySelector('#rb2 .rb2-pane-mylar');
                renderMylarPane(dvpane, currentSubject, currentView);
                // Re-render the dot pill so active view icon updates
                var dlp = document.querySelector('#rb2 .rb2-layer-pill');
                if (dlp) { var dtmp = document.createElement('div'); dtmp.innerHTML = dotsPillHtml(currentLayer, currentSubject, currentView); if (dtmp.firstChild) dlp.replaceWith(dtmp.firstChild); }
            }
            e.preventDefault();
            return;
        }
        // Bar dots — mylar subject switching only, no layer changes
        var gchip = e.target.closest('.rb2-led-cell');
        if (gchip) {
            var ns = gchip.dataset.subject;
            if (ns && MYLAR_SUBJECTS.indexOf(ns) >= 0 && ns !== currentSubject) {
                logEvent('subject · ' + currentSubject + ' → ' + ns);
                setSubject(ns);
            }
            // Expand to mylar on dot click
            if (current !== 'mylar' && current !== 'mylar_solo') {
                transitionTo('mylar');
            }
            var lp = document.querySelector('#rb2 .rb2-layer-pill');
            if (lp) { var tmp = document.createElement('div'); tmp.innerHTML = dotsPillHtml(currentLayer, currentSubject, currentView); if (tmp.firstChild) lp.replaceWith(tmp.firstChild); }
            updateRb2Bar();
            // The revealed word regresses off the sides — the click is the
            // move that releases it back into the frequency.
            if (barFx) {
                barFx.regress(currentSubject.toUpperCase(), '#fff');
            } else {
                var lbl2 = document.getElementById('rb2-bar-label');
                if (lbl2) {
                    var name2 = currentSubject.toUpperCase();
                    var th2 = '';
                    for (var i2 = 0; i2 < name2.length; i2++) th2 += '<span style="color:var(--swatch-grey-11, #fff)">' + name2[i2] + '</span>';
                    lbl2.innerHTML = '<span class="rb2-noise-l"></span><span class="rb2-noise-t">' + th2 + '</span><span class="rb2-noise-r"></span>';
                }
            }
            // Ripple animation outward from the clicked subject
            setTimeout(function() { animateDotPulse(currentSubject); }, 0);
            e.preventDefault();
            return;
        }
        // Pair toggle inside Forge — stays within forge subject.
        var pair = e.target.closest('.rb2-pair-toggle');
        if (pair) {
            var target = pair.dataset.target;
            if (target === 'forge') {
                focusedGemsWant = null;   // pair toggle returns to the Thing
                setSubject(target);
                e.preventDefault();
            }
            return;
        }
        // Journey calendar subscribe (SubuGlass caption strip).
        var subLink = e.target.closest('[data-journey-sub]');
        if (subLink) { e.preventDefault(); journeySubscribe(subLink.getAttribute('data-journey-sub'), subLink); return; }
        // Wand key tap — dispatch by the wand FACE under this column
        // (wandNameAt), not the global layer: per-wand pips can put the
        // camera/world/color wands on any column at any time.
        var wandKey = e.target.closest('.rb2-pane-morganite .rb2-key:not(.mod)');
        if (wandKey) {
            var srow0 = wandKey.closest('.rb2-row');
            var smorg0 = wandKey.closest('.rb2-pane-morganite');
            if (srow0 && smorg0) {
                var srows0 = smorg0.querySelectorAll('.rb2-row');
                var sri0 = Array.prototype.indexOf.call(srows0, srow0);
                var skeys0 = srow0.querySelectorAll('.rb2-key:not(.mod)');
                var sci0 = Array.prototype.indexOf.call(skeys0, wandKey);
                var swand0 = Math.floor(sci0 / 3), swc0 = sci0 % 3;
                if (sri0 >= 0 && sri0 <= 2) {
                    var wname = wandNameAt(swand0);
                    if (wname === 'camera') {
                        sceneCameraKey(sri0, swc0);
                        e.preventDefault(); return;
                    }
                    if (wname === 'world3d') {
                        sceneWorldKey(sri0, swc0);
                        e.preventDefault(); return;
                    }
                    if (wname === 'pill') {
                        scenePillKey(sri0, swc0);
                        e.preventDefault(); return;
                    }
                    // Cycles layer on SubuGlass: a planet key picks the cycle the glass is cut by.
                    if ((wname === 'subu' || currentLayer === 'cycles') && currentSubject !== 'subuglass' &&
                        SUBU_PLANET_GLYPHS.indexOf(((wandKey.querySelector('.rb2-daw') || wandKey).textContent || '').trim()) >= 0) {
                        // A planet away from SubuGlass opens it, cut by that cycle.
                        var pg = ((wandKey.querySelector('.rb2-daw') || wandKey).textContent || '').trim();
                        setSubject('subuglass');
                        subuCycleKey(pg);
                        e.preventDefault(); return;
                    }
                    if (currentSubject === 'subuglass' &&
                        subuCycleKey(((wandKey.querySelector('.rb2-daw') || wandKey).textContent || '').replace(/[\uFE0E\uFE0F]/g, '').trim())) {
                        e.preventDefault(); return;
                    }
                    // DAW layer on SubuGlass: transport/spectraglyph play the journey stack.
                    if ((wname === 'transport' || wname === 'spectraglyph') && currentSubject === 'subuglass') {
                        journeyDawKey(wname, sri0, swc0);
                        e.preventDefault(); return;
                    }
                    if (wname === 'charge') { enterSetAt(sri0 * 3 + swc0); e.preventDefault(); return; }
                    if (wname === 'elemental') { elementalKey(wandRole(swand0), sri0 * 3 + swc0); e.preventDefault(); return; }
                    if (wandRole(swand0) === 'drill') { hcEnsure(); hcDrillInto(swc0 - 1, sri0 - 1); paintElemental(); e.preventDefault(); return; }
                    if (wname === 'colorchain') { colorChainKey(sri0 * 3 + swc0); e.preventDefault(); return; }
                    if (wname === 'colorsel' || wname === 'colorsel2' || wname === 'colorsel3' || wname === 'colorpreview' || wname === 'coloradj') {
                        if (wname === 'colorsel') {
                            var ci = sri0 * 3 + swc0;
                            if (HXColor.ANCHORS[ci]) colorSel = HXColor.ANCHORS[ci];
                        } else if (wname === 'colorsel2') {
                            var ci2 = 9 + sri0 * 3 + swc0;
                            if (HXColor.ANCHORS[ci2]) colorSel = HXColor.ANCHORS[ci2];
                        } else if (wname === 'colorsel3') {
                            var ci3 = 18 + sri0 * 3 + swc0;
                            if (HXColor.ANCHORS[ci3]) colorSel = HXColor.ANCHORS[ci3];
                        } else if (wname === 'coloradj') {
                            var chn = ['L', 'C', 'H'][sri0];
                            if (swc0 === 0) HXColor.nudge(colorSel, chn, -1);
                            else if (swc0 === 2) HXColor.nudge(colorSel, chn, +1);
                            else HXColor.resetChan(colorSel, chn);
                        }
                        paintColorLayer();
                        e.preventDefault(); return;
                    }
                    // Symbol wand pip'd onto a column (outside the whole-board
                    // symbols layer, which is handled below) — insert the char.
                    if (wname && wname.indexOf('sym_') === 0 && currentLayer !== 'symbols') {
                        var symc = (wandKey.textContent || '').trim();
                        var composer0 = document.querySelector('#rb2 .rb2-composer');
                        if (symc && composer0 && composer0.offsetParent) {
                            composer0.focus();
                            document.execCommand('insertText', false, symc);
                            e.preventDefault(); return;
                        }
                    }
                }
            }
        }
        if (wandKey) {
            // Symbols layer — insert UTF character directly into composer
            if (currentLayer === 'symbols') {
                var sym = (wandKey.textContent || '').trim();
                if (sym) {
                    var composer = document.querySelector('#rb2 .rb2-composer');
                    if (composer) {
                        composer.focus();
                        document.execCommand('insertText', false, sym);
                    }
                }
                e.preventDefault();
                return;
            }
            var row = wandKey.closest('.rb2-row');
            var morganite = wandKey.closest('.rb2-pane-morganite');
            if (row && morganite) {
                var rows = morganite.querySelectorAll('.rb2-row');
                var rowIdx = Array.prototype.indexOf.call(rows, row);
                var keys = row.querySelectorAll('.rb2-key:not(.mod)');
                var colIdx = Array.prototype.indexOf.call(keys, wandKey);
                var wand = Math.floor(colIdx / 3);       // 0=wand1, 1=wand2, 2=wand3
                var wc = colIdx % 3;                      // col within wand (0-2)
                var wr = rowIdx;                          // row within wand (0-2, no number row)
                if (wr >= 0 && wr <= 2) {
                    // Glyph-gated control: only specific wand *glyphs* drive the
                    // camera/feed — not every glyphset just because of position.
                    // Arrows fly (rotate the card, or spatially select the feed);
                    // transport play toggles auto-orbit; fast-forward/rewind dolly.
                    var kicon = wandKey.querySelector('[class*="ph-"]');
                    var kcls = kicon ? (kicon.getAttribute('class') || '') : '';
                    var isArrow = /ph-arrow-(up|down|left|right)/.test(kcls);
                    var mylarOpen = (current === 'mylar' || current === 'mylar_solo');

                    if (currentSubject === 'slab' && currentView === 'card' && mylarOpen) {
                        var cpane = document.querySelector('#rb2 .rb2-pane-mylar');
                        var ch = cpane && cpane.__card3d;
                        if (ch) {
                            if (isArrow) { ch.rotate((wc - 1) * 0.35, (wr - 1) * 0.35); e.preventDefault(); return; }
                            if (/ph-play|ph-pause/.test(kcls)) { ch.toggleSpin(); e.preventDefault(); return; }
                            if (/ph-fast-forward/.test(kcls)) { ch.zoom(0.6); e.preventDefault(); return; }
                            if (/ph-rewind/.test(kcls)) { ch.zoom(-0.6); e.preventDefault(); return; }
                        }
                    }
                    // Keys-only (no Mylar): the arrow glyphs fly the feed.
                    if (!mylarOpen && isArrow) {
                        spatialSelect(wc - 1, wr - 1); e.preventDefault(); return;
                    }
                    if (!mylarOpen && /ph-dot-outline/.test(kcls)) {
                        if (planSel && document.body.contains(planSel)) planSel.click();
                        e.preventDefault(); return;
                    }
                    // With 2–5 wands the "center" wand is the middle column
                    // (falls to the right wand at 2).
                    var centerWand = Math.floor(rb2WandCount / 2);
                    // HexCube mode: center wand = coord navigation, left wand = back
                    var hcMylar = currentSubject === 'hexcube' && (current === 'mylar' || current === 'mylar_solo');
                    if (hcMylar) {
                        if (wand === centerWand) {
                            // Center coord wand: 9 cells map to ternary positions
                            // wc=0→x=-1, wc=1→x=0, wc=2→x=1; wr=0→y=-1, etc.
                            hcDrillInto(wc - 1, wr - 1);
                        } else if (wand === 0 && wc === 0 && wr === 0) {
                            // Left wand rewind = ascend one level
                            hcGoBack();
                        } else if (wand === 0) {
                            // Other left wand keys: scroll fallback
                            window.scrollBy({ left: (wc - 1) * 200, top: (wr - 1) * 200, behavior: 'smooth' });
                        }
                    } else if (wand === 0) {
                        // Wand 1: scroll the page
                        var dx = (wc - 1) * 200;
                        var dy = (wr - 1) * 200;
                        window.scrollBy({ left: dx, top: dy, behavior: 'smooth' });
                    } else if (wand === centerWand) {
                        // Center wand: Mylar subject select when mylar open, else feed nav.
                        if (current === 'mylar' || current === 'mylar_solo') {
                            var sub = (wr <= 1) ? MYLAR_SUBJECT_POSITIONS[wr * 3 + wc] : null;
                            if (sub && sub !== currentSubject) {
                                logEvent('subject · ' + currentSubject + ' → ' + sub);
                                setSubject(sub);
                            }
                        } else {
                            // Feed navigation — spatial. Each key is a compass
                            // direction over the actual box geometry (8-way),
                            // center key opens the selected box.
                            var dirC = wc - 1, dirR = wr - 1;
                            if (dirC === 0 && dirR === 0) {
                                if (planSel && document.body.contains(planSel)) planSel.click();
                            } else {
                                spatialSelect(dirC, dirR);
                            }
                        }
                    }
                }
            }
            e.preventDefault();
            return;
        }

        var bp = e.target.closest('.bp-item[data-doc]');
        if (!bp) return;
        var docId = bp.dataset.doc;
        if (!docId) return;
        openThingInPlace(docId);
    });

    // Open a single Thing on the Slab, in-place (no page takeover). Shared by
    // the .bp-item click handler above and the Thing Lens deep-link
    // (window.rb2FocusThing, used by world-feed.js / being-profile.js when the
    // URL is /thing/<facet>/<uuid>). `forceView` ('text'|'2d'|'3d') overrides
    // the default lens — that's how the Thing Lens facet leads (e.g. /thing/3D
    // forces the 3D lens even on a non-asset Thing that carries a 3D facet).
    function openThingInPlace(docId, forceView) {
        if (!docId) return;
        // Was this open triggered from a gem data-point? Capture it now —
        // the flag is set in capture phase by thing-feed-shared before this
        // bubble handler runs. Re-arm/clear on every open.
        focusedGemsWant = window.__rb2GemsWant || null;
        window.__rb2GemsWant = null;
        // Select the matching feed card if it's on the page (deep-link may
        // open a Thing that isn't currently rendered — that's fine).
        var bp = document.querySelector('.bp-item[data-doc="' + (window.CSS && CSS.escape ? CSS.escape(docId) : docId) + '"]');
        if (bp) selectItem(bp, true);
        // Clicking a Thing Box adds the Thing to the Slab — you gaze at it
        // there. Park △ gaze <id> for the slab text view, focus the Thing.
        // Asset Things (baked GLB/USD, sapphire='asset') land straight on
        // the 3D lens since the model IS the content — everything else
        // lands on text (2D/3D lenses still reachable via the toggle).
        logEvent('▶ △ gaze ' + docId);
        slabTermCmd = '△ gaze ' + docId;
        // Unfurl — when the viewport has room, the board widens to show as
        // much of the Thing as it can. Restored on collapse.
        var rbUf = document.getElementById('rb2');
        if (rbUf && window.innerWidth > 760) {
            var ufw = Math.min(720, window.innerWidth - 48);
            if (rb2ApplyWidth) rb2ApplyWidth(ufw);
            else rbUf.style.setProperty('--rb2-w', ufw + 'px');
        }
        fetchAndFocus(docId, function () {
            // A box opens the Thing WITH the scene wands (Day 00559): camera | subject | world,
            // so you can turn what you're gazing at. Content + keyboard, not content alone.
            if (currentLayer !== 'scene') { columnFace = []; currentLayer = 'scene'; }
            if (current !== 'mylar' && current !== 'mylar_input') {
                transitionTo('mylar');
            } else {
                applyLayer('scene', true);
            }
            setSubject('slab');
            var fgAsset = (focusedThing && focusedThing.gem_values) || {};
            // A gem data-point click lands on the GEMS lens (pill follows);
            // assets land on 3D; everything else on the DNA/text lens.
            currentView = forceView || (focusedGemsWant ? 'gems'
                : (fgAsset.sapphire === 'asset') ? '3d' : 'text');
            updateRb2Bar(); // move the active dot pill onto the slab
            // Bar title follows — same release-into-frequency as a dot click.
            if (barFx) {
                barFx.regress('SLAB', '#fff');
            } else {
                var lbl = document.getElementById('rb2-bar-label');
                if (lbl) {
                    var nm = 'SLAB', th = '';
                    for (var li = 0; li < nm.length; li++) th += '<span style="color:var(--swatch-grey-11, #fff)">' + nm[li] + '</span>';
                    lbl.innerHTML = '<span class="rb2-noise-l"></span><span class="rb2-noise-t">' + th + '</span><span class="rb2-noise-r"></span>';
                }
            }
            var rb = document.getElementById('rb2');
            var pane = rb && rb.querySelector('.rb2-pane-mylar');
            if (pane) renderMylarPane(pane, currentSubject, currentView);
            // Relational Thing → highlight its source + dim sibling hearts.
            var hg = (focusedThing && focusedThing.gem_values) || {};
            var hsap = hg.sapphire || (focusedThing && focusedThing.type) || '';
            if (/repost|like|follow/.test(hsap) || (hg.diamond && hg.diamond.target)) {
                highlightRelated(focusedThing);
            } else {
                clearRelated();
            }
        });
    }

    // Thing Lens deep-link entry point. world-feed.js / being-profile.js call
    // this when window.THING_LENS.uuid is set (URL = /thing/<facet>/<uuid>) to
    // open that Thing in-place, the facet mapped to a forced lens view.
    window.rb2FocusThing = openThingInPlace;

    // ── Planchette — spatial feed selection ─────────────────────────────
    // The selection wisp is a floating frame that glides across the boxes
    // like a planchette: it lives above the feed (own z-index, document
    // coords so it scrolls with the page) and follows the selected
    // .bp-item. When the selection scrolls out of view a blip appears at
    // the top/bottom edge until it returns or a new in-view box is picked.
    var planSel = null, planHov = null;
    var planEl = null, hovEl = null, blipEl = null;

    function planchetteEl() {
        if (planEl && document.body.contains(planEl)) return planEl;
        planEl = document.createElement('div');
        planEl.id = 'rb2-planchette';
        document.body.appendChild(planEl);
        return planEl;
    }
    function hovEl_() {
        if (hovEl && document.body.contains(hovEl)) return hovEl;
        hovEl = document.createElement('div');
        hovEl.id = 'rb2-planchette-hov';
        document.body.appendChild(hovEl);
        return hovEl;
    }
    function blipEl_() {
        if (blipEl && document.body.contains(blipEl)) return blipEl;
        blipEl = document.createElement('div');
        blipEl.id = 'rb2-blip';
        blipEl.addEventListener('click', function () {
            if (planSel && document.body.contains(planSel)) {
                planSel.scrollIntoView({ behavior: 'smooth', block: 'center' });
            }
        });
        document.body.appendChild(blipEl);
        return blipEl;
    }
    function feedItems() {
        return Array.prototype.slice.call(document.querySelectorAll('.bp-item[data-doc]'));
    }
    function rectCenter(r) { return { x: r.left + r.width / 2, y: r.top + r.height / 2 }; }

    function glideFrame(el, item, animate) {
        var r = item.getBoundingClientRect();
        var x = r.left + window.scrollX, y = r.top + window.scrollY;
        var firstShow = el.style.display !== 'block';
        el.style.display = 'block';
        if (window.anime && animate && !firstShow) {
            window.anime.remove(el);
            window.anime({
                targets: el,
                left: x + 'px', top: y + 'px',
                width: r.width + 'px', height: r.height + 'px',
                easing: 'spring(1, 90, 14, 0)'
            });
        } else {
            el.style.left = x + 'px'; el.style.top = y + 'px';
            el.style.width = r.width + 'px'; el.style.height = r.height + 'px';
        }
    }
    function glideTo(item, animate) { glideFrame(planchetteEl(), item, animate); }

    function selectItem(item, animate) {
        if (!item) return;
        planSel = item;
        feedItems().forEach(function (i) { i.classList.toggle('rb2-feed-focus', i === item); });
        glideTo(item, animate);
        // Hover wisp yields to the selection when they land on the same box.
        if (planHov === item) { hovEl_().style.display = 'none'; planHov = null; }
        item.scrollIntoView({ behavior: 'smooth', block: 'nearest' });
        updateBlip();
    }

    // Related wisp — a light-blue frame (orange/white are taken) that glides to
    // the SOURCE Thing of a focused relational Thing (a like/RT-with-a-source),
    // and dims the sibling hearts for that same post.
    var relWispEl = null;
    function relWisp_() {
        if (relWispEl && document.body.contains(relWispEl)) return relWispEl;
        relWispEl = document.createElement('div');
        relWispEl.id = 'rb2-rel-wisp';
        document.body.appendChild(relWispEl);
        return relWispEl;
    }
    // Blip for the related (light-blue) wisp — appears when its source item is
    // scrolled off-screen, click to jump there (mirrors the selection blip).
    var relBlipEl = null, relTargetEl = null;
    function relBlip_() {
        if (relBlipEl && document.body.contains(relBlipEl)) return relBlipEl;
        relBlipEl = document.createElement('div');
        relBlipEl.id = 'rb2-rel-blip';
        relBlipEl.addEventListener('click', function () {
            if (relTargetEl && document.body.contains(relTargetEl)) {
                relTargetEl.scrollIntoView({ behavior: 'smooth', block: 'center' });
            }
        });
        document.body.appendChild(relBlipEl);
        return relBlipEl;
    }
    function updateRelBlip() {
        var b = relBlip_();
        if (!relTargetEl || !document.body.contains(relTargetEl)) { b.style.display = 'none'; return; }
        var r = relTargetEl.getBoundingClientRect();
        if (r.bottom < 0) { b.className = 'rb2-blip-top'; b.textContent = '△'; b.style.display = 'flex'; }
        else if (r.top > window.innerHeight) { b.className = 'rb2-blip-bottom'; b.textContent = '▽'; b.style.display = 'flex'; }
        else { b.style.display = 'none'; }
    }
    function cssEsc(v) { return (window.CSS && CSS.escape) ? CSS.escape(v) : String(v).replace(/"/g, '\\"'); }
    // The currently-highlighted related hearts. When focus moves elsewhere they
    // dim (kept until reselected) — highlight on select, dim on leave.
    var glowedHearts = [];
    var prevSel = null;
    function dimGlowed() {
        glowedHearts.forEach(function (i) { i.classList.remove('rb2-rel-glow'); i.classList.add('rb2-rel-dim'); });
        glowedHearts = [];
        // What WAS selected also dims (deep grey) once we move on.
        if (prevSel) { prevSel.classList.add('rb2-rel-dim'); prevSel = null; }
    }
    function clearRelated() {
        if (relWispEl) relWispEl.style.display = 'none';
        relTargetEl = null; updateRelBlip();
        dimGlowed();
    }
    function highlightRelated(thing) {
        if (relWispEl) relWispEl.style.display = 'none';
        dimGlowed(); // the previous selection + its hearts dim as we move on
        prevSel = planSel || null;  // remember this selection to dim next move
        var gv = (thing && thing.gem_values) || {};
        var sap = gv.sapphire || thing && thing.type || '';
        var kind = /repost/.test(sap) ? 'repost' : /like/.test(sap) ? 'like' : /follow/.test(sap) ? 'follow' : '';
        var target = (gv.diamond && gv.diamond.target) || '';
        if (!target) return;
        // Glide the blue wisp to the source post if it's in the feed.
        var src = document.querySelector('.bp-item[data-doc="' + cssEsc(target) + '"]');
        relTargetEl = src || null;
        if (src) glideFrame(relWisp_(), src, true); else if (relWispEl) relWispEl.style.display = 'none';
        updateRelBlip();
        // Highlight the sibling hearts (same post) with a wisp glow — undim them.
        if (kind === 'like') {
            document.querySelectorAll('.bp-item[data-target="' + cssEsc(target) + '"][data-relkind*="like"]').forEach(function (i) {
                i.classList.remove('rb2-rel-dim');
                i.classList.add('rb2-rel-glow');
                glowedHearts.push(i);
            });
        }
    }

    // Hover wisp — trails the pointer across boxes, in tandem with the
    // selection wisp. Hides over the selected box and off the feed.
    document.addEventListener('mouseover', function (e) {
        var it = e.target.closest ? e.target.closest('.bp-item[data-doc]') : null;
        if (!it || it === planSel) {
            if (planHov) { hovEl_().style.display = 'none'; planHov = null; }
            return;
        }
        if (it === planHov) return;
        planHov = it;
        glideFrame(hovEl_(), it, true);
    }, { passive: true });

    function spatialSelect(dirC, dirR) {
        var items = feedItems();
        if (!items.length) return;
        if (!planSel || !document.body.contains(planSel)) {
            // No live selection — pick the box nearest the viewport center.
            var vc = { x: window.innerWidth / 2, y: window.innerHeight / 2 };
            var seed = null, sd = Infinity;
            items.forEach(function (it) {
                var c = rectCenter(it.getBoundingClientRect());
                var d = Math.hypot(c.x - vc.x, c.y - vc.y);
                if (d < sd) { sd = d; seed = it; }
            });
            selectItem(seed, false);
            return;
        }
        var len = Math.hypot(dirC, dirR) || 1;
        var dx = dirC / len, dy = dirR / len;
        var from = rectCenter(planSel.getBoundingClientRect());
        var best = null, bestScore = Infinity;
        items.forEach(function (it) {
            if (it === planSel) return;
            var c = rectCenter(it.getBoundingClientRect());
            var vx = c.x - from.x, vy = c.y - from.y;
            var fwd = vx * dx + vy * dy;            // progress along the direction
            if (fwd <= 1) return;                    // must be ahead of us
            var perp = Math.abs(vx * dy - vy * dx);  // off-axis drift penalty
            var score = fwd + perp * 2.5;
            if (score < bestScore) { bestScore = score; best = it; }
        });
        if (best) selectItem(best, true);
    }

    function updateBlip() {
        var b = blipEl_();
        if (!planSel || !document.body.contains(planSel)) { b.style.display = 'none'; return; }
        var r = planSel.getBoundingClientRect();
        if (r.bottom < 0) {
            b.className = 'rb2-blip-top'; b.textContent = '△'; b.style.display = 'flex';
        } else if (r.top > window.innerHeight) {
            b.className = 'rb2-blip-bottom'; b.textContent = '▽'; b.style.display = 'flex';
        } else {
            b.style.display = 'none';
        }
    }
    window.addEventListener('scroll', function () { requestAnimationFrame(function () { updateBlip(); updateRelBlip(); }); }, { passive: true });
    window.addEventListener('resize', function () {
        requestAnimationFrame(function () {
            if (planSel && document.body.contains(planSel)) glideTo(planSel, false);
            if (relTargetEl && document.body.contains(relTargetEl)) glideFrame(relWisp_(), relTargetEl, false);
            updateBlip();
            updateRelBlip();
        });
    });

    function rerenderIfActive(subject) {
        var rb = document.getElementById('rb2');
        if (!rb || !rb.classList.contains('has-mylar')) return;
        if (currentSubject !== subject) return;
        var pane = rb.querySelector('.rb2-pane-mylar');
        renderMylarPane(pane, currentSubject, currentView);
    }

    // Set subject + reset view to its default. Re-renders pane if open.
    // What the Mylar is pointing at — the bar's label names it while it's hovered or
    // pinned (it used to be a tip panel over the Mylar's bottom quarter); the detail
    // line rides the bar's tooltip. Cleared on a subject change.
    var barHint = null, barHintTimer = 0;
    var rb2RestorePageFromPane = null;   // set when the board is built; Escape leaves fullscreen through it
    function setBarHint(title, sub, pinned) {
        var bar = document.getElementById('rb2-bar');
        if (bar) bar.title = title ? title + (sub ? ' — ' + sub : '') + (pinned ? '  ◉ selected' : '') : '';
        var next = title ? String(title).toUpperCase() : null;
        if (next === barHint) return;
        barHint = next;
        clearTimeout(barHintTimer);
        barHintTimer = setTimeout(function () { if (barFx) barFx.settle(); }, 90);
    }
    // The Mylar's caption strip stays only when it says something the bar doesn't —
    // a focused Thing's name, a journey's details; a repeat of the subject is hidden.
    function quietThreeLabels(pane) {
        if (!pane) return;
        var subj = String(currentSubject || '').toLowerCase();
        var pl = String(((typeof PUCK_DEFS !== 'undefined' && PUCK_DEFS[currentSubject]) || {}).label || '').toLowerCase();
        pane.querySelectorAll('.rb2-three-label').forEach(function (l) {
            var t = (l.textContent || '').trim().toLowerCase();
            var repeat = !t || t === '—' || t === subj || t === pl || t.replace(/^the /, '') === subj;
            l.classList.toggle('rb2-label-quiet', repeat);
        });
    }

    function setSubject(subject) {
        if (barHint) setBarHint(null);
        if (MYLAR_SUBJECTS.indexOf(subject) < 0) return;
        // Refresh hexcube nav cache on every entry so state is live.
        if (subject === 'hexcube') { hexcubeNav = null; hexcubeNavFetching = false; }
        currentSubject = subject;
        subjectIdx = MYLAR_SUBJECTS.indexOf(subject);
        currentView = SUBJECT_DEFAULT_VIEW[subject];
        // In Mylar the center wand follows the subject; otherwise switch to
        // the subject's default glyph layer.
        var pinned = wandsHeld();
        if (current === 'mylar' || current === 'mylar_solo') {
            // Control layers (scene/color) stay mounted across subject
            // changes — prev/next must not rip the wands out of your hands.
            if (!pinned) applyMylarWand(true);
            else applyLayer(currentLayer, false);
        } else if (!pinned) {
            var defaultLayer = SUBJECT_DEFAULT_LAYER[subject] || 'wands';
            if (defaultLayer !== currentLayer) {
                currentLayer = defaultLayer;
                applyLayer(currentLayer, true);
            }
        }
        var btn = document.getElementById('rb2-mylar-toggle');
        if (btn) btn.innerHTML = mylarIcon(subject);
        // The fullscreen world attends whatever the Mylar holds.
        worldTotemFocus(subject);
        var rb = document.getElementById('rb2');
        if (rb && rb.classList.contains('has-mylar')) {
            var pane = rb.querySelector('.rb2-pane-mylar');
            renderMylarPane(pane, currentSubject, currentView);
        }
        // World wand wears the new world's dot color — repaint pips/tints.
        document.dispatchEvent(new CustomEvent('rb2-layer-changed'));
    }
    var current = 'compressed';
    var lastTransitionAt = 0;
    // Set by attachResize — the one width-sizing path (wand count, key
    // geometry). Anything that widens the board programmatically (unfurl)
    // must go through this, not raw --rb2-w writes.
    var rb2ApplyWidth = null;

    var RB2_CSS = [
        // Chrome is not selectable — dragging across keys/pills/bar must
        // never paint blue selection (looks cheap). Only the Mylar content
        // and the composer are text surfaces.
        '#rb2, #rb2 * { -webkit-user-select: none; user-select: none; }',
        '#rb2 .rb2-pane-mylar, #rb2 .rb2-pane-mylar *, #rb2 .rb2-composer, #rb2 .rb2-composer * {',
        '    -webkit-user-select: text; user-select: text;',
        '}',
        // …but controls INSIDE the mylar (pills, buttons, tip chrome) are
        // still chrome, not text.
        '#rb2 .rb2-pane-mylar button, #rb2 .rb2-pane-mylar button *, #rb2 .rb2-view-pill, #rb2 .rb2-view-pill *,',
        '#rb2 .rb2-mylar-head, #rb2 .rb2-glyph-pill, #rb2 .rb2-wand-pips, #rb2 .rb2-wand-pips * {',
        '    -webkit-user-select: none; user-select: none;',
        '}',
        '#rb2 {',
        '    position: fixed;',
        '    left: 16px;',
        '    top: 16px;',
        '    width: var(--rb2-w, 360px);',
        '    height: 62px;',
        '    background: var(--swatch-grey-2, #111);',
        '    border: 1.5px solid #333 /* token: art */;',
        '    border-radius: var(--radius-xl, 14px);',
        '    box-shadow: var(--shadow-soft, 0 6px 24px rgba(0,0,0,0.18));',
        '    z-index: calc(var(--z-sticky, 100) + 1);',
        '    opacity: 0;',
        '    overflow: hidden;',
        '    display: flex;',
        '    flex-direction: column;',
        '    box-sizing: border-box;',
        '    transform: translateY(-8px);',
        '    font-family: var(--font-family-display, "dazzle-unicase", "SF Mono", monospace);',
        '}',
        // Expanded: the Runeboard wrapper stays its normal color; the
        // body itself becomes the one sage shape that holds both the
        // typing area and the keys. Citrine pill floats inside it.
        '#rb2.expanded #rb2-body {',
        '    padding: 0;',
        '    gap: 0;',
        '    margin: var(--space-2-5, 10px);',
        '    background: var(--swatch-grey-2, #1a1a1a);',
        '    border-radius: var(--radius-2xl, 16px);',
        '    overflow: visible;',
        '    flex: 1;',
        '    display: flex;',
        '    flex-direction: column;',
        '    box-sizing: border-box;',
        '}',
        // 3 wand pips — one per wand column, below the keyboard
        // Title stays its normal red in every state — no dim on input.
        '#rb2-toggle {',
        '    width: 20px; height: 20px;',
        '    background: transparent;',
        '    border: none;',
        '    cursor: pointer;',
        '    padding: 0;',
        '    display: flex;',
        '    align-items: center;',
        '    justify-content: center;',
        '    transition: transform var(--duration-normal, 0.18s) ease;',
        '}',
        '#rb2-toggle:hover { filter: brightness(1.18); }',
        '#rb2-toggle svg { width: 18px; height: 18px; display: block; }',
        '#rb2-morganite-toggle {',
        '    width: 24px; height: 16px;',
        '    background: transparent;',
        '    border: none;',
        '    cursor: pointer;',
        '    padding: 0;',
        '    margin-left: var(--space-2, 8px);',
        '    display: flex;',
        '    align-items: center;',
        '    justify-content: center;',
        '    transition: transform var(--duration-normal, 0.18s) ease;',
        '}',
        '#rb2-morganite-toggle:hover { filter: brightness(1.18); }',
        '#rb2-morganite-toggle:active { transform: scale(0.85); }',
        '#rb2-morganite-toggle svg { width: 22px; height: 14px; display: block; }',
        '#rb2-mylar-toggle {',
        '    width: 20px; height: 20px;',
        '    background: transparent;',
        '    border: none;',
        '    cursor: pointer;',
        '    padding: 0;',
        '    margin-left: var(--space-2, 8px);',
        '    display: none;',
        '    align-items: center;',
        '    justify-content: center;',
        '    transition: transform var(--duration-normal, 0.18s) ease, opacity var(--duration-normal, 0.18s) ease;',
        '}',
        '#rb2.has-mylar #rb2-mylar-toggle { display: flex; }',
        '#rb2-mylar-toggle:hover { filter: brightness(1.18); }',
        '#rb2-mylar-toggle:active { transform: scale(0.85); }',
        '#rb2-mylar-toggle svg { width: 14px; height: 14px; display: block; }',
        '#rb2-collapse {',
        '    width: 12px; height: 12px;',
        '    border-radius: var(--radius-circle, 50%);',
        '    background: transparent;',
        '    border: 1.5px solid var(--swatch-grey-6, #c62828) /* token: art */;',
        '    cursor: pointer;',
        '    padding: 0;',
        '    margin-right: var(--space-2, 8px);',
        '    transition: background var(--duration-normal, 0.18s) ease;',
        '}',
        '#rb2-collapse:hover { background: var(--swatch-grey-6, #c62828); }',
        '#rb2-collapse { transition: transform var(--duration-normal, 0.18s) ease, background var(--duration-normal, 0.18s) ease; }',
        '#rb2-collapse:active { transform: scale(0.85); }',
        '#rb2.expanded #rb2-collapse { border-color: var(--swatch-grey-9, #ffb4b4); }',
        '.rb2-wand-pips {',
        '    display: flex; width: 100%;',
        '    gap: calc(var(--space-1, 4px) + var(--wand-gap, 0px));',
        '    margin-top: var(--space-1, 4px); padding: var(--space-0-5, 2px) 0;',
        '}',
        '.rb2-wand-pip {',
        '    flex: 1; display: flex; justify-content: center; cursor: pointer; touch-action: manipulation; min-height: 18px; align-items: center;',
        '}',
        '.rb2-wand-pip::after {',
        '    content: ""; display: block;',
        '    width: 5px; height: 5px; border-radius: var(--radius-circle, 50%);',
        '    background: var(--pip-color, var(--swatch-grey-9, #00e84c));',
        '    box-shadow: 0 0 4px var(--pip-color, var(--swatch-grey-9, #00e84c)) /* token: art */;',
        '    opacity: 0.55;',
        '    transition: background var(--duration-normal, 0.2s) ease, box-shadow var(--duration-normal, 0.2s) ease, opacity var(--duration-normal, 0.2s) ease;',
        '}',
        '.rb2-wand-pip.active::after { background: var(--swatch-terminal-cursor, #888888); box-shadow: 0 0 5px #fff, 0 0 10px #fff8 /* token: art */; opacity: 1; }',
        '.rb2-wand-pip:hover::after { opacity: 0.85; }',
        // Reading label — e.g. "hexcube" / "drill" beside the pip dot.
        '.rb2-wand-pip:not([data-role=""])::before { content: attr(data-role); margin-right: var(--space-1, 4px);',
        '    font-size: var(--font-size-2xs, 10px); line-height: 1; letter-spacing: var(--tracking-wide, 0.5px);',
        '    color: var(--pip-color, var(--swatch-grey-9, #888)); opacity: 0.75; text-transform: lowercase; }',
        // Key surface
        '.rb2-pane-morganite {',
        '    display: none;',
        '    flex-direction: column;',
        '    gap: var(--space-1, 4px);',
        '    padding: var(--space-1-5, 6px) var(--space-1-5, 6px) var(--space-1, 4px);',
        '    background: var(--swatch-grey-2, #1a1a1a);',
        '}',
        // Body — floating input container
        '#rb2-body {',
        '    display: none;',
        '    opacity: 0;',
        '    margin: var(--space-2, 8px) var(--space-1-5, 6px) 0;',
        '    background: var(--swatch-grey-2, #1a1a1a);',
        '    border-radius: var(--radius-xl, 12px);',
        '    box-shadow: 0 4px 16px rgba(0,0,0,0.22), 0 1px 4px rgba(0,0,0,0.12) /* token: art */;',
        '}',
        // Wand groups: keys are fixed squares/bricks (--key-w/--key-h set by
        // applyWidth); once keys hit their brick cap the leftover width goes
        // into the space BETWEEN wands (space-between), not into the keys.
        '.rb2-row { display: flex; gap: calc(var(--space-1, 4px) + var(--wand-gap, 0px)); width: 100%; justify-content: space-between; }',
        '.rb2-wand { display: flex; flex: 0 1 auto; gap: calc(var(--space-1, 4px) + var(--key-gap, 0px)); justify-content: center; }',
        // Side resize handle — right edge
        '.rb2-side-handle {',
        '    position: absolute; top: 15%; right: 0; width: 5px; height: 70%;',
        '    cursor: ew-resize; border-radius: 0 var(--radius-sm, 3px) var(--radius-sm, 3px) 0;',
        '    background: transparent; transition: background var(--duration-fast, 0.15s) ease;',
        '}',
        '.rb2-side-handle:hover { background: color-mix(in srgb, var(--swatch-grey-11, #ffffff) 12%, transparent); }',
        // …and the left edge, mirrored: pulling it widens leftward, the right edge stays put.
        '.rb2-side-handle.rb2-side-left { right: auto; left: 0; border-radius: var(--radius-sm, 3px) 0 0 var(--radius-sm, 3px); }',
        // Corner handle — sits at right end of the bottom strip
        '.rb2-corner-handle {',
        '    position: absolute; bottom: 0; right: 0;',
        '    width: 28px; height: 14px; cursor: nwse-resize;',
        '}',
        '.rb2-corner-handle::after {',
        '    content: ""; position: absolute; right: 6px; bottom: 4px;',
        '    width: 14px; height: 2px; border-radius: var(--radius-xs, 1px);',
        '    background: color-mix(in srgb, var(--swatch-grey-3, #272727) 18%, transparent); transition: background var(--duration-fast, 0.15s) ease;',
        '}',
        '.rb2-corner-handle:hover::after { background: color-mix(in srgb, var(--swatch-grey-11, #ffffff) 25%, transparent); }',
        // Placeholder — needed so the next string concat works
        '.rb2-row-placeholder { display: none; }',
        '.rb2-key {',
        '    flex: 0 1 var(--key-w, 34px);',
        '    min-width: 26px;',
        '    width: var(--key-w, 34px);',
        '    height: var(--key-h, 34px);',
        '    background: color-mix(in srgb, var(--wand-color, var(--swatch-grey-3, #1f2622)) 12%, var(--swatch-grey-3, #1f2622));',
        '    border: var(--border-thin, 1px) solid color-mix(in srgb, var(--wand-color, var(--swatch-grey-4, #3a4a42)) 30%, var(--swatch-grey-4, #3a4a42));',
        '    border-radius: var(--radius-lg, 8px);',
        '    display: flex;',
        '    align-items: center;',
        '    justify-content: center;',
        '    font-size: var(--font-size-caption, 11px);',
        '    color: var(--swatch-page-text, #888888);',
        '}',
        '.rb2-key.mod { flex: 1.2; width: auto; font-size: var(--font-size-xs, 9px); color: var(--color-067_05-0_023-158_3, #8a9a90); background: var(--swatch-grey-3, #1a2220); border-color: var(--swatch-grey-4, #2e3e38); }',
        '#rb2.expanded .rb2-key { background: var(--swatch-grey-3, #1f2622); border-color: var(--swatch-grey-4, #3a4a42); color: var(--swatch-page-text, #888888); }',
        '#rb2.expanded .rb2-key.mod { background: var(--swatch-grey-3, #1a2220); color: var(--color-067_05-0_023-158_3, #8a9a90); }',
        '.rb2-key i.ph-light, .rb2-key i.ph-fill { font-size: var(--font-size-lg, 21px); line-height: 1; }',
        '.rb2-key .rb2-glyph { width: 21px; height: 21px; display: block; }',
        // 2-triangle coord glyph is wider than the single-tri/circle.
        '.rb2-key .rb2-glyph.rb2-coord { width: 32px; height: 21px; }',
        // DAW Unicode glyphs — astronomical symbols benefit from a
        // symbol-aware font fallback and a slight bump in size.
        '.rb2-key .rb2-daw {',
        '    font-size: var(--font-size-lg, 22px);',
        '    line-height: 1;',
        '    font-family: var(--font-family-symbols, "Segoe UI Symbol", "Apple Symbols", "Noto Sans Symbols 2", "Noto Sans Symbols", sans-serif);',
        '}',
        // Composer is a region inside the body shape — no separate
        // background box. The body itself is the sage "input" surface;
        // composer just provides the typing affordance at its top.
        '.rb2-composer {',
        '    background: transparent;',
        '    min-height: 36px;',
        '    max-height: 80px;',
        '    padding: var(--space-2, 8px) var(--space-3, 12px);',
        '    color: var(--swatch-grey-10, #dde8e4);',
        '    font-family: var(--font-family-system-mono, ui-monospace, monospace);',
        '    font-size: var(--font-size-sm, 13px);',
        '    line-height: 1.4;',
        '    outline: none;',
        '    display: block;',
        '    box-sizing: border-box;',
        '    overflow-y: auto;',
        '    width: 100%;',
        '}',
        '.rb2-composer:empty::before {',
        '    content: attr(data-placeholder);',
        '    color: var(--color-067_05-0_023-158_3, #8a9a90);',
        '    pointer-events: none;',
        '}',
        // Input row — the composer, full width.
        '.rb2-input-row { display: flex; align-items: flex-start; width: 100%; }',
        '.rb2-input-row .rb2-composer { flex: 1; min-width: 0; }',
        // Live-hydrated repost source (fetched from Bluesky AppView).
        '.rb2-rt-source { margin-top: var(--space-2, 8px); padding: var(--space-2, 8px) var(--space-2-5, 10px); border-left: var(--border-thick, 2px) solid var(--swatch-grey-4, #3a4a42); background: color-mix(in srgb, var(--swatch-grey-11, #ffffff) 3%, transparent); border-radius: var(--radius-md, 6px); font-size: var(--font-size-caption, 12px); color: var(--swatch-grey-10, #cdd); }',
        '.rb2-rt-author { font-weight: var(--font-weight-semibold, 600); color: var(--color-073_19-0_083-258_3, #8ad); margin-bottom: var(--space-0-5, 3px); }',
        '.rb2-rt-text { white-space: pre-wrap; line-height: 1.4; }',
        '.rb2-rt-img { display: block; max-width: 100%; border-radius: var(--radius-md, 6px); margin-top: var(--space-1-5, 6px); }',
        '#rb2-rel-wisp { position: absolute; z-index: calc(var(--z-sticky, 100) - 12); pointer-events: none; box-sizing: border-box;',
        '    border: var(--border-thick, 2px) solid var(--swatch-grey-9, #7fd4ff); border-radius: var(--radius-xl, 10px); box-shadow: 0 0 14px rgba(195,195,195,0.55) /* token: art */; display: none; }',
        '#rb2-rel-blip { position: fixed; right: 10px; display: none; align-items: center; justify-content: center;',
        '    width: 26px; height: 26px; border-radius: var(--radius-circle, 50%); background: color-mix(in srgb, var(--swatch-grey-9, #c3c3c3) 92%, transparent); color: var(--swatch-grey-3, #06283a);',
        '    border: var(--border-thin, 1px) solid color-mix(in srgb, var(--swatch-grey-9, #c3c3c3) 50%, transparent); font: 700 13px ui-monospace,monospace; cursor: pointer; z-index: calc(var(--z-sticky, 100) - 8); }',
        '#rb2-rel-blip.rb2-blip-top { top: 40px; }',
        '#rb2-rel-blip.rb2-blip-bottom { bottom: 116px; }',
        '.bp-item.rb2-rel-dim { filter: brightness(0.2) grayscale(0.5); opacity: 0.8; transition: filter var(--duration-slow, 0.35s) ease, opacity var(--duration-slow, 0.35s) ease; }',
        '.bp-item.rb2-rel-glow { opacity: 1; box-shadow: 0 0 0 2px var(--swatch-grey-9, #7fd4ff), 0 0 14px rgba(195,195,195,0.6) /* token: art */; border-radius: var(--radius-lg, 8px); transition: box-shadow var(--duration-normal, 0.25s) ease, opacity var(--duration-normal, 0.25s) ease; }',
        '.rb2-rt-wrap { padding: var(--space-1, 4px); }',
        '.rb2-rt-banner { font-size: var(--font-size-caption, 12px); color: var(--color-067_05-0_023-158_3, #8a9a90); margin-bottom: var(--space-1-5, 6px); letter-spacing: var(--tracking-wide, 0.3px); }',
        '.rb2-rt-kind { font-size: var(--font-size-xs, 10px); text-transform: uppercase; letter-spacing: var(--tracking-wide, 0.5px); color: var(--swatch-grey-7, #7a8a80); }',
        '.rb2-rt-title { font-size: var(--font-size-sm, 13px); color: var(--color-097_11-0_042-164_0, #dfe); }',
        '.rb2-rt-body { margin-top: var(--space-1, 4px); font-size: var(--font-size-caption, 11px); color: var(--color-073_03-0_031-248_3, #9ab); white-space: pre-wrap; }',
        '.rb2-rt-profile { display: flex; gap: var(--space-2, 8px); align-items: flex-start; }',
        '.rb2-rt-avatar { width: 36px; height: 36px; border-radius: var(--radius-circle, 50%); flex: 0 0 auto; }',
        '.rb2-rt-name { font-size: var(--font-size-sm, 13px); color: var(--color-097_11-0_042-164_0, #dfe); }',
        '.rb2-rt-handle { font-size: var(--font-size-caption, 11px); color: var(--color-067_05-0_023-158_3, #8a9a90); }',
        '.rb2-rt-bio { margin-top: var(--space-1, 4px); font-size: var(--font-size-caption, 11px); color: var(--color-073_03-0_031-248_3, #9ab); }',
        '#rb2.expanded .rb2-pane-morganite { padding: var(--space-1-5, 6px) var(--space-1-5, 6px) var(--space-1, 4px); }',
        '#rb2.expanded .rb2-key { border-color: var(--swatch-grey-4, #3a4a42); }',
        // Mylar + Input working state: the composer rides as a sage pill between
        // the mylar pane and the keyboard (the .expanded sage-box does not apply).
        '#rb2.has-input:not(.expanded) #rb2-body { flex: none; margin: 0 var(--space-2-5, 10px) var(--space-2, 8px); }',
        '#rb2.has-input:not(.expanded) .rb2-composer { background: var(--swatch-grey-2, #1a1a1a); border-radius: var(--radius-xl, 12px); }',
        // Mylar (output) pane — sibling of the input box, lives in
        // the Runeboard's outer surface below the keyboard. Matches
        // the input box's footprint exactly: same width, same height.
        '.rb2-pane-mylar {',
        '    display: none;',
        '    margin: var(--space-2, 8px) var(--space-1-5, 6px) var(--space-1, 4px);',
        '    background: var(--swatch-grey-2, #0f0f0f);',
        '    color: var(--hex-fg, var(--swatch-grey-10, #dde8e4));',
        '    border-radius: var(--radius-2xl, 16px);',
        '    box-shadow: 0 6px 24px rgba(0,0,0,0.6), 0 2px 6px rgba(0,0,0,0.4) /* token: art */;',
        '    padding: 0;',
        '    font-family: var(--font-family-system-mono, ui-monospace, monospace);',
        '    font-size: var(--font-size-caption, 12px);',
        '    line-height: 1.6;',
        '    overflow-y: auto;',
        '    overscroll-behavior: contain;',
        '    box-sizing: border-box;',
        '    flex-shrink: 0;',
        '    position: relative;',
        '}',
        // Sticky header — three pills on a single row inside the
        // result-pane width. Each pill scrolls horizontally INSIDE
        // itself when it overflows; the row never wraps and never
        // extends past the Runeboard.
        '.rb2-mylar-head-bar {',
        '    position: sticky;',
        '    top: 0;',
        '    background: color-mix(in srgb, var(--swatch-grey-2, #0f0f0f) 88%, transparent);',
        '    backdrop-filter: blur(6px);',
        '    -webkit-backdrop-filter: blur(6px);',
        '    padding: var(--space-1-5, 7px) var(--space-2-5, 10px);',
        '    display: flex;',
        '    align-items: center;',
        '    flex-wrap: nowrap;',
        '    gap: var(--space-1-5, 6px);',
        '    z-index: var(--z-dropdown, 10);',
        '    border-radius: var(--radius-2xl, 16px) var(--radius-2xl, 16px) 0 0;',
        '    border-bottom: var(--border-thin, 1px) solid color-mix(in srgb, var(--swatch-grey-11, #ffffff) 6%, transparent);',
        '    justify-content: space-between;',
        '}',
        // Day 00561: no box of its own — the pane (.rb2-pane-mylar) is the
        // frame; content just flows in it.
        '.rb2-mylar-content {',
        '    padding: 0; margin: 0; background: none; border: 0; box-shadow: none; border-radius: 0;',
        '    font-size: var(--font-size-sm, 13px);',
        '}',
        // Persistent floating bar — always visible from morganite state up,
        // sits between keyboard and mylar, elevated z-index so it floats above both
        '#rb2-bar {',
        '    display: flex; order: -1;',
        '    margin: var(--space-1-5, 6px); padding: var(--space-1, 5px) var(--space-3-5, 14px) var(--space-2, 8px);',
        '    background: var(--swatch-grey-2, #0d0d0d);',
        '    border-radius: var(--radius-xl, 10px);',
        '    box-shadow: var(--shadow-1, 0 4px 16px rgba(0,0,0,0.5));',
        '    z-index: calc(var(--z-dropdown, 10) + 10); position: relative;',
        '    flex-direction: column; gap: var(--space-0-5, 3px);',
        '    cursor: grab;',
        '}',
        '#rb2.dragging #rb2-bar { cursor: grabbing; }',
        // Day 00561 (Hex): the Runeboard is ONE unit — only #rb2 carries a
        // surface and shadow. The bar, the body and the Mylar pane sit flat
        // on it (each had its own background, radius and drop shadow, so the
        // board read as stacked pieces).
        '#rb2 #rb2-bar, #rb2 #rb2-body, #rb2 .rb2-pane-mylar, #rb2 .rb2-mylar-content, #rb2 .rb2-feed-card { box-shadow: none !important; background: transparent !important; }',
        'html.bp-palette-light #rb2 #rb2-bar { box-shadow: none !important; background: transparent !important; }',
        // Only show LED row in expanded states; in compressed the label IS the face
        '#rb2-bar-top { display: none; }',
        '#rb2.morganite #rb2-bar-top, #rb2.expanded #rb2-bar-top, #rb2.has-mylar #rb2-bar-top { display: flex; }',
        // Top row: LED + dots + state icon
        '#rb2-bar-top { display: flex; align-items: center; gap: var(--space-1-5, 6px); width: 100%; touch-action: manipulation; }',
        '#rb2-bar-top .rb2-layer-pill { flex: 1; }',
        // Day 00556: the scene set's pill wand already holds the dot interface as a 3×3, so the
        // bar's dots (and their view pill) are hidden for now — the label and the mode toggle
        // share one row. Remove these lines to bring the dots back.
        '#rb2-bar-top .rb2-layer-pill { display: none; }',
        '#rb2-bar { flex-direction: row; align-items: center; gap: var(--space-2, 8px); padding: var(--space-1-5, 6px) var(--space-2, 8px); }',
        // A spacer the toggle's width on the left keeps the label centered on the bar.
        '#rb2-bar::before { content: ""; flex: none; width: 20px; }',
        '#rb2-bar #rb2-bar-label { flex: 1; width: auto; }',
        '#rb2-bar #rb2-bar-top { width: auto; flex: none; }',
        // Bottom row: departure-board label with noise on both sides
        '#rb2-bar-label {',
        '    display: flex; align-items: center; width: 100%;',
        '    font-size: var(--font-size-lg, 20px); line-height: 1; min-height: 20px;',
        '    font-family: var(--font-family-dot, anuparp-dot, ui-monospace, monospace); font-weight: var(--font-weight-normal, 400); font-style: normal;',
        '    letter-spacing: var(--tracking-wider, 1.5px); text-transform: uppercase; pointer-events: none;',
        '    min-width: 0; overflow: hidden;',
        '}',
        // Sides are flex rows so overflow spills OUTWARD on both: the left
        // packs to its right edge (overflowing left), the right packs left.
        '.rb2-noise-l { flex: 1; overflow: hidden; white-space: nowrap; min-width: 0;',
        '    display: flex; justify-content: flex-end; opacity: 0.85; }',
        '.rb2-noise-r { flex: 1; overflow: hidden; white-space: nowrap; min-width: 0;',
        '    display: flex; justify-content: flex-start; opacity: 0.85; }',
        '.rb2-noise-t { flex-shrink: 0; padding: 0 var(--space-2, 8px); white-space: nowrap; }',
        // Fixed-width cells: glyph churn never reflows the bar.
        '.rb2-cell { display: inline-block; text-align: center; overflow: visible; }',
        '.rb2-noise-l .rb2-cell, .rb2-noise-r .rb2-cell { width: 0.75em; flex-shrink: 0; }',
        // LED toggle
        '#rb2-led {',
        '    width: 8px; height: 8px; border-radius: var(--radius-circle, 50%); flex-shrink: 0;',
        '    border: none; padding: 0; cursor: pointer; touch-action: manipulation;',
        '    transition: background var(--duration-normal, 0.2s) ease, box-shadow var(--duration-normal, 0.2s) ease;',
        '    background: var(--swatch-grey-9, #d4c84c);',
        '    box-shadow: 0 0 5px var(--swatch-grey-9, #d4c84c), 0 0 10px var(--swatch-grey-9, #d4c84c)88 /* token: art */;',
        '}',
        '#rb2-led.off {',
        '    background: var(--swatch-grey-6, #8844bb);',
        '    box-shadow: 0 0 4px var(--swatch-grey-6, #8844bb)88, 0 0 8px var(--swatch-grey-6, #8844bb)44 /* token: art */;',
        '}',
        // (Fullscreen toggle now lives inside the view pill — see .rb2-dot-fs)
        // Fullscreen mylar overlay — rendered as a body-level div to escape
        // #rb2's transform containment block. #rb2 floats above at z:9999.
        '#rb2-mylar-fs {',
        '    display: block;',
        '    position: fixed;',
        '    inset: 0;',
        '    z-index: calc(var(--z-top, 9999) - 9);',
        '    overflow: hidden;',
        '    padding: 0;',
        '    box-sizing: border-box;',
        '    background: var(--swatch-grey-1, #0b0303);',
        '    border-radius: 0;',
        '    color: var(--swatch-grey-10, #c8d8d0);',
        '    font-family: var(--font-family-display, "dazzle-unicase", "SF Mono", monospace);',
        '}',
        'html.bp-palette-light #rb2-mylar-fs { background: var(--swatch-grey-11, #f5f5f5); }',
        // The world canvas always fills the overlay — the render loop keeps
        // the buffer in sync, CSS keeps the element stretched (inline sizes
        // from the initial setSize would otherwise stick at open-time px).
        '#rb2-mylar-fs canvas { position: absolute; inset: 0; width: 100% !important; height: 100% !important; display: block; }',
        // Keep #rb2 above the overlay so the fs button stays clickable
        'body.rb2-fs #rb2 { z-index: var(--z-top, 9999); }',
        'body.rb2-fs { overflow: hidden; }',
        // Swap: page content scaled into the in-runeboard pane while fullscreen is active
        '.rb2-fs-swap { width: 100%; height: 100%; overflow: hidden; position: relative; }',
        '.rb2-fs-swap-inner { position: absolute; top: 0; left: 0; pointer-events: none; transform-origin: top left; }',
        // Bottom handle strip — only while the Mylar is up (it resizes the Mylar; without one
        // it had nothing to pull), full width
        '.rb2-mylar-handle { display: none; }',
        '#rb2.has-mylar .rb2-mylar-handle {',
        '    height: 14px; display: flex; align-items: center; justify-content: center;',
        '    margin: 0; cursor: ns-resize; position: relative;',
        '}',
        '.rb2-mylar-handle::before {',
        '    content: ""; display: block; width: 32px; height: 2px;',
        '    border-radius: var(--radius-xs, 1px); background: color-mix(in srgb, var(--swatch-grey-11, #ffffff) 15%, transparent);',
        '    transition: background var(--duration-fast, 0.15s) ease;',
        '}',
        '.rb2-mylar-handle:hover::before { background: color-mix(in srgb, var(--swatch-grey-11, #ffffff) 30%, transparent); }',
        // Subject pill — widest by chip count; shares grow space with
        // glyph pill, scrolls inside if too narrow.
        // Subject pill — clip window. The inner tape slides via translateX;
        // mask gradient fades chips that are scrolled partially out of view.
        // Active subject glyph — inline in head bar, hover shows name via title
        '.rb2-mylar-subject-glyph {',
        '    display: flex; align-items: center; justify-content: center;',
        '    color: var(--swatch-grey-7, #e5734a); flex-shrink: 0; cursor: default;',
        '    opacity: 0.8; transition: opacity var(--duration-fast, 0.15s) ease;',
        '}',
        '.rb2-mylar-subject-glyph:hover { opacity: 1; }',
        '.rb2-mylar-subject-glyph svg { width: 12px; height: 12px; display: block; }',
        '.rb2-mylar-subject-glyph svg.rb2-coord { width: 16px; height: 11px; }',
        // Glyph pill host — slot above the keyboard. Hidden until the
        // morganite pane is shown (set in transitionTo).
        // Dot-pill row — dots in compressed (bar-top hidden), pills on reveal
        '.rb2-layer-pill { flex: 1; display: inline-flex; align-items: center; padding: 0; background: transparent; min-height: 0; box-shadow: none; border-radius: 0; }',
        '.rb2-led-row { display: inline-flex; align-items: center; gap: var(--space-0-5, 3px); flex-wrap: nowrap; }',
        // Each cell is a small pill; pip is hidden (cell IS the pill)
        // Subject dots — macOS-dock style. The cell is a stable hit
        // area; the pip is the visible dot that the dock effect scales.
        // Active subject grows into the view-picker pill (.rb2-dot-pill).
        '.rb2-led-cell {',
        '    width: 16px; height: 18px; padding: 0; border: none;',
        '    display: flex; align-items: center; justify-content: center;',
        '    cursor: pointer; flex-shrink: 0; background: transparent;',
        '    position: relative;',
        '    transition: transform 0.08s ease-out /* token: art */;',
        '    will-change: transform;',
        '}',
        '.rb2-led-pip {',
        '    display: block; width: 9px; height: 9px; border-radius: var(--radius-circle, 50%);',
        '    transition: transform 0.08s ease-out, background 0.15s ease /* token: art */;',
        '    will-change: transform;',
        '}',
        // Category colors — dim inactive dots
        '.rb2-led-cell.led-portal .rb2-led-pip { background: var(--swatch-grey-3, #1e2d3f); }',
        '.rb2-led-cell.led-cosmo  .rb2-led-pip { background: var(--swatch-grey-3, #3a1c0c); }',
        '.rb2-led-cell.led-layer  .rb2-led-pip { background: var(--swatch-grey-3, #1a2e18); }',
        '.rb2-led-cell.led-linked .rb2-led-pip { background: var(--swatch-grey-3, #2a1e42); }',
        '.rb2-led-cell.active .rb2-led-pip { background: var(--swatch-grey-11, #fff); box-shadow: 0 0 4px #fff, 0 0 8px #fffc /* token: art */; }',
        // Hover brightens the dot
        '.rb2-led-cell.led-portal:hover .rb2-led-pip { background: var(--swatch-grey-4, #2d4060); }',
        '.rb2-led-cell.led-cosmo:hover  .rb2-led-pip { background: var(--swatch-grey-4, #5a2e14); }',
        '.rb2-led-cell.led-layer:hover  .rb2-led-pip { background: var(--swatch-grey-4, #2a4a28); }',
        '.rb2-led-cell.led-linked:hover .rb2-led-pip { background: var(--swatch-grey-4, #3d2a66); }',
        // Cosmostack-synced dots — each subject carries its division
        // core via --dot-color (see SUBJECT_DOT_COLORS / PUCK_DEFS).
        '.rb2-led-cell.led-tinted .rb2-led-pip { background: color-mix(in srgb, var(--dot-color) 45%, var(--swatch-grey-2, #161a18)); }',
        '.rb2-led-cell.led-tinted:hover .rb2-led-pip { background: color-mix(in srgb, var(--dot-color) 80%, var(--swatch-grey-2, #161a18)); }',
        '.rb2-led-cell.led-tinted.active .rb2-led-pip { background: var(--dot-color); box-shadow: 0 0 4px var(--dot-color), 0 0 9px color-mix(in srgb, var(--dot-color) 75%, transparent) /* token: art */; }',
        '.rb2-dot-pill.led-tinted { background: color-mix(in srgb, var(--dot-color) 36%, var(--swatch-grey-2, #161a18)); }',
        // Group separator
        '.rb2-led-sep { width: 5px; flex-shrink: 0; }',
        // Active subject expands into view-picker pill
        '.rb2-dot-pill {',
        '    display: inline-flex; align-items: center; gap: var(--space-px, 1px);',
        '    border-radius: var(--radius-pill, 999px); padding: var(--space-0-5, 2px) var(--space-0-5, 3px); border: none; height: 18px;',
        '}',
        '.rb2-dot-pill.led-portal { background: var(--swatch-grey-3, #1e2d3f); }',
        '.rb2-dot-pill.led-cosmo  { background: var(--swatch-grey-3, #3a1c0c); }',
        '.rb2-dot-view {',
        '    display: flex; align-items: center; justify-content: center;',
        '    width: 20px; height: 14px; border-radius: var(--radius-pill, 999px); border: none;',
        '    background: transparent; padding: 0; cursor: pointer;',
        '    color: color-mix(in srgb, var(--swatch-grey-11, #ffffff) 35%, transparent); font-size: var(--font-size-xs, 10px);',
        '    transition: color var(--duration-fast, 0.15s) ease, background var(--duration-fast, 0.15s) ease;',
        '}',
        '.rb2-dot-view:hover { color: color-mix(in srgb, var(--swatch-grey-11, #ffffff) 75%, transparent); }',
        '.rb2-dot-view.active { color: var(--swatch-grey-11, #fff); background: color-mix(in srgb, var(--swatch-grey-11, #ffffff) 14%, transparent); }',
        // In-pill fullscreen toggle (Forge.app parity) — hairline separates it
        // from the lens chips; active = orange like the old standalone LED.
        '.rb2-dot-fs-sep { width: 1px; height: 10px; flex-shrink: 0; margin: 0 var(--space-0-5, 2px);',
        '    background: color-mix(in srgb, var(--swatch-grey-11, #ffffff) 18%, transparent); }',
        '.rb2-dot-fs {',
        '    display: flex; align-items: center; justify-content: center;',
        '    width: 18px; height: 14px; border-radius: var(--radius-pill, 999px); border: none;',
        '    background: transparent; padding: 0; cursor: pointer;',
        '    color: color-mix(in srgb, var(--swatch-grey-11, #ffffff) 35%, transparent);',
        '    transition: color var(--duration-fast, 0.15s) ease, background var(--duration-fast, 0.15s) ease;',
        '}',
        '.rb2-dot-fs svg { width: 11px; height: 11px; display: block; }',
        '.rb2-dot-fs:hover { color: color-mix(in srgb, var(--swatch-grey-11, #ffffff) 75%, transparent); }',
        '.rb2-dot-fs.active { color: var(--swatch-grey-7, #e5734a); background: color-mix(in srgb, var(--swatch-grey-7, #8b8b8b) 16%, transparent); }',
        // LMNL · 3D x-ray control panel (wireframe + live lighting). Overlays the
        // active 3D surface — in-runeboard pane or fullscreen totem.
        '.rb2-lmnl-panel {',
        '    position: absolute; top: 10px; right: 10px; z-index: calc(var(--z-max, 99999) + 3);',
        '    display: flex; flex-direction: column; gap: var(--space-1-5, 6px);',
        '    min-width: 168px; padding: var(--space-2, 9px) var(--space-2-5, 11px);',
        '    background: color-mix(in srgb, var(--swatch-grey-2, #121212) 86%, transparent); border: var(--border-thin, 1px) solid color-mix(in srgb, var(--swatch-grey-7, #8b8b8b) 45%, transparent);',
        '    border-radius: var(--radius-lg, 8px); backdrop-filter: blur(6px);',
        '    font: 10px/1.3 ui-monospace, monospace; color: var(--swatch-grey-10, #c8d8d0);',
        '    box-shadow: var(--shadow-2, 0 6px 22px rgba(0,0,0,0.5)); pointer-events: auto;',
        '}',
        '.rb2-lmnl-head { color: var(--swatch-grey-7, #e5734a); font-weight: var(--font-weight-bold, 700); letter-spacing: var(--tracking-wide, 0.04em); margin-bottom: var(--space-0-5, 2px); }',
        '.rb2-lmnl-row { display: flex; align-items: center; justify-content: space-between; gap: var(--space-2, 8px); cursor: pointer; }',
        '.rb2-lmnl-row span { opacity: 0.8; text-transform: capitalize; }',
        '.rb2-lmnl-row input[type=range] { flex: 1; max-width: 92px; accent-color: var(--swatch-grey-7, #e5734a); }',
        '.rb2-lmnl-row input[type=checkbox] { accent-color: var(--swatch-grey-7, #e5734a); }',
        '.rb2-lmnl-reset {',
        '    margin-top: var(--space-1, 4px); padding: var(--space-1, 4px) 0; border: var(--border-thin, 1px) solid color-mix(in srgb, var(--swatch-grey-11, #ffffff) 18%, transparent);',
        '    background: transparent; color: var(--swatch-grey-10, #c8d8d0); border-radius: var(--radius-md, 5px); cursor: pointer;',
        '    font: 10px/1 ui-monospace, monospace;',
        '}',
        '.rb2-lmnl-reset:hover { border-color: var(--swatch-grey-7, #e5734a); color: var(--swatch-grey-7, #e5734a); }',
        // Grow animation — bar-top pills bloom in when the panel opens
        '@keyframes rb2-pills-in { from { opacity: 0; transform: scaleX(0.4); } to { opacity: 1; transform: scaleX(1); } }',
        '#rb2.morganite #rb2-bar-top .rb2-led-row,',
        '#rb2.expanded #rb2-bar-top .rb2-led-row,',
        '#rb2.has-mylar #rb2-bar-top .rb2-led-row {',
        '    animation: rb2-pills-in var(--duration-normal, 0.22s) cubic-bezier(0.34,1.56,0.64,1) both;',
        '    transform-origin: left center;',
        '}',
        '.rb2-glyph-chip {',
        '    background: transparent;',
        '    color: var(--swatch-grey-8, #aab5af);',
        '    border: none;',
        '    border-radius: var(--radius-pill, 999px);',
        '    padding: var(--space-0-5, 3px) var(--space-2, 9px);',
        '    font-family: var(--font-family-system-mono, ui-monospace, monospace);',
        '    font-size: var(--font-size-xs, 9px);',
        '    letter-spacing: var(--tracking-wide, 0.5px);',
        '    text-transform: lowercase;',
        '    cursor: pointer;',
        '    transition: background var(--duration-normal, 0.18s) ease, color var(--duration-normal, 0.18s) ease;',
        '    white-space: nowrap;',
        '}',
        '.rb2-glyph-chip:hover { color: var(--swatch-grey-11, #fff); }',
        '.rb2-glyph-chip.active { background: var(--swatch-grey-7, #e5734a); color: var(--swatch-grey-11, #fff); }',
        // View pill — only 3 chips, never overflows; pinned at natural
        // width so it doesn't consume the subject/glyph share.
        '.rb2-view-pill {',
        '    background: var(--swatch-grey-2, #0a0a0a);',
        '    border-radius: var(--radius-pill, 999px);',
        '    padding: var(--space-0-5, 3px);',
        '    display: inline-flex;',
        '    gap: var(--space-0-5, 2px);',
        '    flex: 0 0 auto;',
        '    box-shadow: var(--shadow-1, 0 2px 8px rgba(0,0,0,0.35));',
        '}',
        '.rb2-view-chip {',
        '    background: transparent;',
        '    color: var(--swatch-grey-8, #aab5af);',
        '    border: none;',
        '    border-radius: var(--radius-pill, 999px);',
        '    padding: var(--space-1, 4px) var(--space-2, 8px);',
        '    cursor: pointer;',
        '    display: flex; align-items: center; justify-content: center;',
        '    transition: background var(--duration-normal, 0.18s) ease, color var(--duration-normal, 0.18s) ease;',
        '}',
        '.rb2-view-chip:hover { color: var(--swatch-grey-11, #fff); }',
        '.rb2-view-chip.active { background: var(--swatch-grey-7, #e5734a); color: var(--swatch-grey-11, #fff); }',
        '#rb2.has-mylar .rb2-pane-mylar { display: block; flex: 1; }',
        '.rb2-mylar-row { display: flex; justify-content: space-between; gap: var(--space-3, 12px); }',
        '.rb2-mylar-key { color: var(--hex-fg-dim, var(--swatch-grey-5, #4a6060)); flex-shrink: 0; font-size: var(--font-size-xs, 10px); text-transform: uppercase; letter-spacing: var(--tracking-wide, 0.6px); font-family: var(--font-family-mono, config-mono-vf, sans-serif); font-variation-settings: "wght" 200; }',
        '.rb2-mylar-val { color: var(--hex-fg, var(--swatch-grey-10, #dde8e4)); font-size: var(--font-size-sm, 13px); text-align: right; word-break: break-word; font-family: var(--font-family-mono, config-mono-vf, sans-serif); font-variation-settings: "wght" 200; }',
        // Inline subject titles — the sticky head bar's dropdown shows
        // subject now, so the redundant in-content titles are hidden.
        '.rb2-mylar-title { display: none; }',
        '.rb2-mylar-loading { color: var(--swatch-grey-6, #6e7a72); font-style: italic; }',
        // SubuGlass 2D — full panel: counter + timeline + cycles
        '.rb2-subu-2d { display: flex; flex-direction: column; gap: var(--space-2, 8px); }',
        '.rb2-subu-counter { display: flex; align-items: baseline; gap: var(--space-1-5, 6px); }',
        '.rb2-subu-counter-n { font-size: var(--font-size-2xl, 28px); font-family: var(--font-family-dot, anuparp-dot, ui-monospace, monospace); font-weight: var(--font-weight-normal, 400); color: var(--swatch-grey-7, #e5734a); line-height: 1; }',
        '.rb2-subu-counter-label { font-size: var(--font-size-xs, 9px); text-transform: uppercase; letter-spacing: var(--tracking-wider, 1.5px); color: var(--swatch-grey-6, #6e7a72); }',
        '.rb2-subu-timeline { font-family: var(--font-family-display, dazzle-unicase, ui-monospace, monospace); font-size: var(--font-size-caption, 0.7rem); color: var(--swatch-grey-7, #888); letter-spacing: var(--tracking-wide, 0.04em); user-select: none; }',
        '.rb2-subu-timeline .bp-tl-track { position: relative; height: 28px; background: var(--swatch-grey-2, #0e1530); border: var(--border-thin, 1px) solid var(--swatch-grey-4, #2a3a5e); border-radius: var(--radius-sm, 4px); overflow: hidden; margin-bottom: var(--space-1, 4px); }',
        '.rb2-subu-timeline .bp-tl-lane-label { position: absolute; left: 0.5rem; top: 50%; transform: translateY(-50%); color: var(--swatch-grey-6, #5a6a8e); font-size: var(--font-size-xs, 0.62rem); letter-spacing: var(--tracking-wider, 0.1em); pointer-events: none; z-index: 3; text-transform: uppercase; }',
        '.rb2-subu-timeline .bp-tl-density { position: absolute; inset: 0; pointer-events: none; z-index: 0; }',
        '.rb2-subu-timeline .bp-tl-past { position: absolute; left: 0; top: 0; height: 100%; background: color-mix(in srgb, var(--swatch-grey-6, #707070) 28%, transparent); z-index: 1; pointer-events: none; }',
        '.rb2-subu-timeline .bp-tl-future { position: absolute; top: 0; height: 100%; background: color-mix(in srgb, var(--swatch-grey-5, #565656) 22%, transparent); z-index: 1; pointer-events: none; }',
        '.rb2-subu-timeline .bp-tl-today { position: absolute; top: 0; height: 100%; background: color-mix(in srgb, var(--swatch-grey-9, #c3c3c3) 55%, transparent); z-index: 2; pointer-events: none; }',
        '.rb2-subu-timeline .bp-tl-playhead { position: absolute; top: 0; height: 100%; width: 1px; background: var(--swatch-page-accent, #888888); z-index: 3; pointer-events: none; }',
        '.rb2-subu-timeline .bp-tl-overlay { position: absolute; top: 50%; transform: translateY(-50%); font-size: var(--font-size-xs, 0.65rem); color: var(--swatch-grey-8, #aaa); pointer-events: none; z-index: 4; white-space: nowrap; }',
        '.rb2-subu-timeline .bp-tl-overlay-r { right: 0.4rem; left: auto !important; }',
        '.rb2-subu-timeline .bp-tl-overlay-l { left: 0.4rem !important; }',
        '.rb2-subu-timeline .bp-tl-ruler { position: relative; height: 18px; }',
        '.rb2-subu-timeline .bp-tl-tick { position: absolute; top: 0; height: 6px; width: 1px; background: var(--swatch-grey-4, #2a3a5e); }',
        '.rb2-subu-timeline .bp-tl-tick span { position: absolute; top: 7px; left: 50%; transform: translateX(-50%); font-size: var(--font-size-xs, 0.6rem); color: var(--swatch-grey-6, #5a6a8e); white-space: nowrap; }',
        // Cycle completion markers on the track
        '.rb2-cycle-marker { position: absolute; top: 0; width: 1px; height: 100%; opacity: 0.55; z-index: 4; pointer-events: none; }',
        // Cycles grid
        '.rb2-subu-cycles { display: flex; flex-direction: column; gap: var(--space-1, 4px); }',
        '.rb2-cycle-row { display: flex; align-items: center; gap: var(--space-1-5, 6px); }',
        '.rb2-cycle-sym { width: 14px; font-size: var(--font-size-caption, 11px); flex-shrink: 0; font-family: var(--font-family-symbols, "Apple Symbols", "Segoe UI Symbol", "Noto Sans Symbols 2", ui-monospace, monospace); }',
        '.rb2-cycle-bar { flex: 1; height: 4px; background: color-mix(in srgb, var(--swatch-grey-0, #000000) 12%, transparent); border-radius: var(--radius-xs, 2px); overflow: hidden; }',
        '.rb2-cycle-fill { height: 100%; border-radius: var(--radius-xs, 2px); transition: width var(--duration-slow, 0.3s) ease; }',
        '.rb2-cycle-info { font-size: var(--font-size-xs, 9px); color: var(--swatch-grey-6, #6e7a72); white-space: nowrap; flex-shrink: 0; }',
        // Forge 2D — rich Thing card
        '.rb2-forge-thing-wrap { height: 100%; overflow-y: auto; background: var(--swatch-feed-body, #121212); border-radius: var(--radius-lg, 8px); box-shadow: 0 8px 24px rgba(0,0,0,.5), inset 0 1px 0 rgba(167,167,167,.15) /* token: art */; color: var(--text, #ccc); }',
        '.rb2-thing-card { padding: var(--space-3-5, 0.9rem) var(--space-4, 1.1rem) var(--space-5, 1.3rem); font-size: var(--font-size-sm, 0.78rem); line-height: 1.5; }',
        '.rb2-thing-head { display: flex; gap: var(--space-2-5, 0.6rem); align-items: baseline; padding-bottom: var(--space-2, 0.5rem); margin-bottom: var(--space-2-5, 0.6rem); border-bottom: var(--border-thin, 1px) solid color-mix(in srgb, var(--swatch-grey-11, #ffffff) 9%, transparent); font-family: var(--font-family-system-mono, ui-monospace, monospace); font-size: var(--font-size-caption, 0.68rem); }',
        '.rb2-thing-type { text-transform: uppercase; letter-spacing: var(--tracking-wider, 0.08em); color: var(--accent, var(--swatch-page-accent, #888888)); }',
        '.rb2-thing-uuid { color: var(--swatch-grey-6, #6e7a72); }',
        '.rb2-thing-day { margin-left: auto; color: var(--swatch-grey-6, #6e7a72); }',
        '.rb2-thing-title { font-family: var(--font-family-body, "hanken-grotesk", sans-serif); font-weight: var(--font-weight-bold, 700); font-size: var(--font-size-md, 0.95rem); line-height: 1.35; margin-bottom: var(--space-2, 0.5rem); }',
        '.rb2-thing-body { color: var(--text, #c3c3c3); }',
        '.rb2-thing-body h1, .rb2-thing-body h2, .rb2-thing-body h3 { margin: var(--space-2, 0.5rem) 0 var(--space-1, 0.25rem); }',
        '.rb2-thing-body h1:first-child, .rb2-thing-body h2:first-child { margin-top: 0; }',
        '.rb2-thing-body table { border-collapse: collapse; margin: var(--space-2, 0.5rem) 0; font-size: var(--font-size-caption, 0.72rem); }',
        '.rb2-thing-body th, .rb2-thing-body td { border: var(--border-thin, 1px) solid color-mix(in srgb, var(--swatch-grey-11, #ffffff) 12%, transparent); padding: var(--space-0-5, 2px) var(--space-1-5, 7px); text-align: left; }',
        '.rb2-gems { display: flex; flex-direction: column; gap: var(--space-0-5, 2px); font-family: var(--font-family-mono, config-mono-vf, ui-monospace, monospace); font-size: var(--font-size-caption, 0.7rem); }',
        '.rb2-gem-row { display: flex; gap: 0.8em /* token: art */; padding: var(--space-0-5, 3px) var(--space-1-5, 6px); border-radius: var(--radius-md, 5px); min-width: 0; }',
        '.rb2-gem-row:nth-child(odd) { background: color-mix(in srgb, var(--swatch-grey-11, #ffffff) 3%, transparent); }',
        '.rb2-gem-k { color: var(--accent, var(--swatch-page-accent, #888888)); flex-shrink: 0; min-width: 9em; }',
        '.rb2-gem-v { color: var(--swatch-grey-8, #a7a7a7); overflow: hidden; text-overflow: ellipsis; white-space: nowrap; }',
        '.rb2-gem-hit { background: color-mix(in srgb, var(--swatch-grey-11, #ffffff) 10%, transparent) !important; outline: var(--border-thin, 1px) solid color-mix(in srgb, var(--swatch-grey-11, #ffffff) 20%, transparent); }',
        '.rb2-gem-hit .rb2-gem-v { color: var(--swatch-grey-10, #e1e1e1); white-space: normal; word-break: break-all; }',
        '.rb2-ck, .rb2-ck-val, .rb2-ck-reset { font-size: var(--font-size-caption, 11px); letter-spacing: var(--tracking-wide, 0.04em); }',
        // Color keys show color: a stripe per group/palette, a fill per swatch (names = tooltips).
        '.rb2-cgroup, .rb2-cpal { display: flex; width: 100%; height: 100%; align-items: center; justify-content: center; }',
        '.rb2-cstripe { display: flex; width: 78%; height: 42%; border-radius: var(--radius-sm, 3px); overflow: hidden; }',
        '.rb2-cstripe i { flex: 1; display: block; }',
        '.rb2-cswatch { display: flex; width: 100%; height: 100%; align-items: center; justify-content: center; border-radius: var(--radius-sm, 3px); color: var(--swatch-grey-11, #fff); text-shadow: 0 0 3px #000; }',
        // Anchor-pulse — outlines the wand cell(s) driving a clicked mesh's
        // color. Rides box-shadow/outline only, never touches the cell's
        // own background color (that background IS the anchor's live LCH
        // value — a selection indicator has no business overwriting it).
        '.rb2-ck-selected { outline: var(--border-thick, 2px) solid var(--color-084_20-0_116-219_5, #66ddff); outline-offset: 1px; animation: rb2-ck-pulse 1s ease-in-out infinite /* token: art */; }',
        '@keyframes rb2-ck-pulse { 0%,100% { outline-color: var(--color-084_20-0_116-219_5, #66ddff); } 50% { outline-color: transparent; } }',
        '.rb2-ck-val { font-family: var(--font-family-system-mono, ui-monospace, monospace); color: var(--swatch-page-text, #888888); }',
        '.rb2-ck-dim { opacity: 0.35; }',
        '.rb2-ck-ic { display: flex; align-items: center; justify-content: center; }',
        '.rb2-ck-ic svg { width: 21px; height: 21px; display: block; }',
        '.rb2-ck-tri { font-size: var(--font-size-label, 15px); line-height: 1; }',
        '@media (max-width: 640px) {',
        '  #rb2 { width: calc(100vw - 16px) !important; left: 8px; top: 8px; }',
        '  .rb2-pane-mylar { max-height: 62vh; }',
        '  .rb2-mylar-content { max-height: 60vh; overflow-y: auto; }',
        '}',
        '.rb2-forge-thing-wrap .bp-item { height: 100%; box-sizing: border-box; overflow-y: auto; border-radius: 0; border: none; border-top: var(--border-thin, 1px) solid var(--swatch-grey-3, #222); }',
        '.rb2-forge-card { display: flex; flex-direction: column; gap: var(--space-2, 8px); }',
        '.rb2-forge-card-head { display: flex; justify-content: space-between; align-items: center; }',
        '.rb2-forge-card-type { font-size: var(--font-size-xs, 9px); text-transform: uppercase; letter-spacing: var(--tracking-wider, 1px); color: var(--swatch-grey-7, #e5734a); }',
        '.rb2-forge-card-vis { font-size: var(--font-size-xs, 9px); color: var(--swatch-grey-6, #6e7a72); }',
        '.rb2-forge-card-title { font-size: var(--font-size-sm, 13px); font-weight: var(--font-weight-semibold, 600); color: var(--swatch-grey-10, #dde8e4); line-height: 1.3; }',
        '.rb2-forge-card-body { font-size: var(--font-size-caption, 11px); color: var(--swatch-grey-5, #4a5a52); line-height: 1.5; }',
        '.rb2-forge-card-meta { display: flex; justify-content: space-between; font-size: var(--font-size-xs, 9px); color: var(--swatch-grey-6, #6e7a72); padding-top: var(--space-1, 4px); border-top: var(--border-thin, 1px) solid color-mix(in srgb, var(--swatch-grey-0, #000000) 8%, transparent); }',
        '.rb2-forge-more { display: inline-block; margin-top: var(--space-1, 4px); background: transparent; border: none; padding: 0; cursor: pointer; font-size: var(--font-size-xs, 10px); color: var(--swatch-grey-7, #e5734a); font-family: inherit; }',
        '.rb2-forge-more:hover { color: var(--swatch-grey-9, #ff9966); }',
        '.rb2-roll-faces { display: grid; grid-template-columns: repeat(3, 1fr); gap: var(--space-1-5, 6px); margin-bottom: var(--space-3, 12px); }',
        '.rb2-roll-face { aspect-ratio: 1; display: flex; align-items: center; justify-content: center; background: var(--swatch-grey-11, #fff); border: var(--border-thin, 1px) solid var(--swatch-grey-2, #1a1a1a); border-radius: var(--radius-md, 6px); color: var(--swatch-grey-6, #6e7a72); font-size: var(--font-size-md, 16px); }',
        '.rb2-roll-face.lit { background: var(--swatch-grey-7, #e5734a); color: var(--swatch-grey-11, #fff); border-color: var(--swatch-grey-7, #c95a30); font-weight: var(--font-weight-bold, 700); font-size: var(--font-size-lg, 20px); }',
        '.rb2-roll-result { text-align: center; color: var(--swatch-grey-2, #1a1a1a); font-size: var(--font-size-sm, 13px); }',
        '.rb2-mylar-section { color: var(--swatch-grey-6, #6e7a72); margin: var(--space-2-5, 10px) 0 var(--space-1, 4px); font-size: var(--font-size-caption, 11px); text-transform: uppercase; letter-spacing: var(--tracking-wider, 1px); }',
        // Thing/Gems share one slot — each pane carries a tiny link
        // button to flip to its partner without changing focusedThing.
        '.rb2-mylar-head { display: flex; align-items: center; justify-content: space-between; gap: var(--space-2, 8px); margin-bottom: var(--space-2-5, 10px); }',
        '.rb2-mylar-head .rb2-mylar-title { margin-bottom: 0; }',
        '.rb2-pair-toggle {',
        '    background: transparent;',
        '    color: var(--swatch-grey-6, #6e7a72);',
        '    border: var(--border-thin, 1px) solid var(--swatch-grey-6, #6e7a72);',
        '    border-radius: var(--radius-pill, 999px);',
        '    padding: var(--space-0-5, 2px) var(--space-2-5, 10px);',
        '    font-family: var(--font-family-system-mono, ui-monospace, monospace);',
        '    font-size: var(--font-size-xs, 10px);',
        '    letter-spacing: var(--tracking-wide, 0.5px);',
        '    text-transform: lowercase;',
        '    cursor: pointer;',
        '    transition: background var(--duration-normal, 0.18s) ease, color var(--duration-normal, 0.18s) ease;',
        '}',
        '.rb2-pair-toggle:hover { background: var(--swatch-grey-2, #1a1a1a); color: var(--swatch-grey-11, #fff); border-color: var(--swatch-grey-2, #1a1a1a); }',
        // 3D Mylar — canvas fills, label sits below on the lightest
        // grey background so it reads as the window's caption.
        '.rb2-three-container { width: 100%; height: 100%; min-height: 240px; display: block; position: relative; overflow: hidden; border-radius: var(--radius-xl, 12px); }',
        '.rb2-three-container canvas { display: block; width: 100% !important; height: 100% !important; }',
        '.rb2-journey-links { font-weight: var(--font-weight-normal, 400); font-size: var(--font-size-xs, 10px); margin-top: var(--space-0-5, 3px); }',
        '.rb2-journey-links a { color: inherit; opacity: 0.85; text-decoration: none; border-bottom: var(--border-thin, 1px) dotted currentColor; cursor: pointer; }',
        '.rb2-journey-links a:hover { opacity: 1; }',
        '.rb2-journey-sub { font-weight: var(--font-weight-normal, 400); font-size: var(--font-size-xs, 10px); letter-spacing: var(--tracking-wide, 0.3px); opacity: 0.75; margin-top: var(--space-0-5, 2px); font-variant-numeric: tabular-nums; }',
        '.rb2-three-label.rb2-label-quiet { display: none; }',
        '.rb2-three-label { text-align: center; color: var(--swatch-grey-8, #aab5af); font-weight: var(--font-weight-semibold, 600); font-size: var(--font-size-caption, 12px); padding-top: var(--space-2, 8px); border-top: var(--border-thin, 1px) solid var(--swatch-grey-8, #aab5af); }',
        // Mylar 3D content slot — flex so the container can fill.
        '.rb2-mylar-3d { position: absolute; inset: 0; padding: 0; display: flex; flex-direction: column; }',
        '.rb2-mylar-3d .rb2-three-container { flex: 1; min-height: 0; border-radius: var(--radius-2xl, 16px); }',
        // In 3D mode the canvas fills the full pane — head-bar becomes
        // transparent so pills float directly over the scene, no grey bar.
        '.rb2-mylar-3d .rb2-mylar-head-bar { background: transparent; backdrop-filter: none; -webkit-backdrop-filter: none; border-bottom: none; position: relative; z-index: var(--z-dropdown, 10); }',
        // Glass Mylar — hexcube 3D shows world through transparent pane.
        '.rb2-mylar-glass {',
        '    background: transparent !important;',
        '    backdrop-filter: none !important;',
        '    -webkit-backdrop-filter: none !important;',
        '}',
        '.rb2-mylar-glass .rb2-mylar-head-bar {',
        '    background: color-mix(in srgb, var(--swatch-grey-2, #0a0a0a) 55%, transparent);',
        '    backdrop-filter: blur(8px);',
        '    -webkit-backdrop-filter: blur(8px);',
        '    border-bottom: var(--border-thin, 1px) solid color-mix(in srgb, var(--swatch-grey-11, #ffffff) 8%, transparent);',
        '}',
        // Suppress cycle-daw tooltip while any Mylar pane is open.
        // Body class beats any inline display:block set by cycle-daw/dc-cards event handlers.
        'body.rb2-open #cycle-daw-tip { display: none !important; }',
        'body.rb2-open #cycle-daw-wrap { display: none !important; }',
        'body.rb2-open .dc-hover-card { display: none !important; visibility: hidden !important; }',
        // Docked world — strip the fixed-fullscreen positioning, fill
        // the Mylar container instead. Important to outrank the world's
        // own inline + #world-canvas { position: fixed } selectors.
        '.rb2-docked-world {',
        '    position: relative !important;',
        '    top: auto !important; left: auto !important;',
        '    right: auto !important; bottom: auto !important;',
        '    width: 100% !important; height: 100% !important;',
        '    z-index: auto !important;',
        '    transform-origin: top left;',
        '    opacity: 1 !important;',
        '}',
        '.rb2-docked-world canvas { width: 100% !important; height: 100% !important; }',
        // Terminal lines — timestamp gutter + monospace text.
        '.rb2-term-stream {',
        '    font-size: var(--font-size-caption, 11px); color: var(--swatch-grey-10, #c8dcd6);',
        // Symbol fonts appended so astro glyphs (☽☿♀♂♃♄) in △ pulse etc. render
        // per-glyph instead of tofu; monospace still covers ASCII/box-drawing.
        '    font-family: var(--font-family-mono, config-mono-vf, ui-monospace, "Apple Symbols", "Segoe UI Symbol", "Noto Sans Symbols 2", monospace);',
        '    font-variation-settings: "wght" 200;',
        '    white-space: pre; overflow-x: auto; line-height: 1.5;',
        '    padding: var(--space-1, 4px) 0;',
        '}',
        '.rb2-term-prompt { color: var(--swatch-grey-5, #4a6060); font-size: var(--font-size-xs, 10px); margin-bottom: var(--space-1-5, 6px); font-family: var(--font-family-mono, config-mono-vf, ui-monospace, monospace); font-variation-settings: "wght" 200; }',
        // 2D Mylar — host container holds the cloned .bp-feed at scale.
        // Feed 2D cards — card-per-Thing layout.
        '.rb2-feed-card { background: var(--swatch-feed-body, #121212); color: var(--text, #c3c3c3); border-radius: var(--radius-lg, 8px); padding: var(--space-2, 9px) var(--space-2-5, 11px); margin-bottom: var(--space-1-5, 7px); box-shadow: 0 8px 24px rgba(0,0,0,.4), inset 0 1px 0 rgba(167,167,167,.12) /* token: art */; }',
        '.rb2-feed-kind { font-size: var(--font-size-xs, 9px); color: var(--accent, var(--swatch-page-accent, #888888)); text-transform: uppercase; letter-spacing: var(--tracking-wide, 0.8px); margin-bottom: var(--space-0-5, 3px); }',
        '.rb2-feed-title { color: var(--text, #e1e1e1); font-weight: var(--font-weight-semibold, 600); font-size: var(--font-size-caption, 12px); line-height: 1.4; margin-bottom: var(--space-0-5, 3px); }',
        '.rb2-feed-body { color: var(--text, #c3c3c3); font-size: var(--font-size-caption, 11px); line-height: 1.5; }',
        '.rb2-feed-body table { border-collapse: collapse; margin: var(--space-1-5, 0.4rem) 0; font-size: var(--font-size-caption, 0.68rem); }',
        '.rb2-feed-body th, .rb2-feed-body td { border: var(--border-thin, 1px) solid color-mix(in srgb, var(--swatch-grey-11, #ffffff) 12%, transparent); padding: var(--space-0-5, 2px) var(--space-1-5, 6px); text-align: left; }',
        '.rb2-feed-meta { color: var(--swatch-grey-6, #6e7a72); font-size: var(--font-size-xs, 10px); margin-top: var(--space-1, 5px); }',
        '.rb2-feed-loading, .rb2-feed-empty { color: var(--swatch-grey-6, #6e7a72); font-style: italic; font-size: var(--font-size-caption, 12px); padding: var(--space-2, 8px) 0; }',
        // HexCube 2D visualizer
        '.rb2-hc { display: flex; flex-direction: column; gap: var(--space-2, 8px); height: 100%; box-sizing: border-box; }',
        '.rb2-hc-header { display: flex; align-items: baseline; gap: var(--space-2, 8px); flex-shrink: 0; }',
        '.rb2-hc-level { font-size: var(--font-size-xs, 9px); text-transform: uppercase; letter-spacing: var(--tracking-wider, 1.5px); font-weight: var(--font-weight-bold, 700); }',
        '.rb2-hc-depth { font-size: var(--font-size-xs, 9px); color: var(--swatch-grey-5, #4a5a52); font-family: var(--font-family-mono, config-mono-vf, ui-monospace, monospace); margin-left: auto; }',
        '.rb2-hc-crumb { display: flex; align-items: center; gap: var(--space-1, 4px); flex-shrink: 0; flex-wrap: wrap; font-family: var(--font-family-mono, config-mono-vf, ui-monospace, monospace); font-size: var(--font-size-caption, 11px); line-height: 1.4; }',
        '.rb2-hc-sep { color: var(--swatch-grey-4, #3a4a42); font-size: var(--font-size-xs, 9px); }',
        '.rb2-hc-seg { font-size: var(--font-size-caption, 11px); }',
        // HexCube dial — the 2D is the top-down of the 3D artifact:
        // 5 concentric level rings around a recursive 3×3-in-3×3.
        // No buttons — the coords wand navigates.
        '.rb2-hc-dial { flex: 1; min-height: 235px; display: flex; align-items: center; justify-content: center; }',
        '.rb2-hc-disc { position: relative; width: min(100%, 280px); max-height: 100%; aspect-ratio: 1; margin: 0 auto; }',
        '.rb2-hc-rings { position: absolute; inset: 0; width: 100%; height: 100%; }',
        '.rb2-hc-grid9 {',
        '    position: absolute; inset: 27%;',
        '    display: grid; grid-template-columns: repeat(3, 1fr); grid-template-rows: repeat(3, 1fr); gap: 7% /* token: art */;',
        '}',
        '.rb2-hc-c9 {',
        '    display: grid; grid-template-columns: repeat(3, 1fr); grid-template-rows: repeat(3, 1fr);',
        '    gap: 12% /* token: art */; padding: 16% /* token: art */; box-sizing: border-box; border-radius: 18% /* token: art */;',
        '    border: var(--border-thin, 1px) solid color-mix(in srgb, var(--swatch-grey-11, #ffffff) 7%, transparent); background: color-mix(in srgb, var(--swatch-grey-11, #ffffff) 2%, transparent);',
        '    transition: border-color var(--duration-normal, 0.2s), box-shadow var(--duration-normal, 0.2s), background var(--duration-normal, 0.2s);',
        '}',
        '.rb2-hc-c9.hc-here {',
        '    border-color: var(--hc-level-color, var(--swatch-grey-6, #7c4dff));',
        '    box-shadow: 0 0 14px var(--hc-level-color, var(--swatch-grey-6, #7c4dff)), inset 0 0 8px color-mix(in srgb, var(--hc-level-color, var(--swatch-grey-6, #7c4dff)) 25%, transparent) /* token: art */;',
        '    background: color-mix(in srgb, var(--hc-level-color, var(--swatch-grey-6, #7c4dff)) 10%, transparent);',
        '}',
        '.rb2-hc-dot { display: block; width: 100%; aspect-ratio: 1; border-radius: var(--radius-circle, 50%); background: color-mix(in srgb, var(--swatch-grey-11, #ffffff) 10%, transparent); }',
        '.rb2-hc-c9.hc-here .rb2-hc-dot { background: color-mix(in srgb, var(--hc-level-color, var(--swatch-grey-6, #7c4dff)) 55%, color-mix(in srgb, var(--swatch-grey-11, #ffffff) 10%, transparent)); }',
        '.rb2-hc-dot.hc-dot-next { background: var(--hc-next-color, #fff); box-shadow: 0 0 6px var(--hc-next-color, #fff) /* token: art */; animation: rb2-hc-pulse 1.8s ease-in-out infinite /* token: art */; }',
        '@keyframes rb2-hc-pulse { 0%,100% { opacity: 1; } 50% { opacity: 0.45; } }',
        '.rb2-hc-max { display: flex; align-items: center; justify-content: center; flex: 1; color: var(--swatch-grey-5, #4a5a52); font-size: var(--font-size-xs, 10px); font-style: italic; }',
        // Pull button — full width inside the Pull pane.
        '.rb2-pull-btn {',
        '    margin-top: var(--space-3, 12px);',
        '    width: 100%;',
        '    padding: var(--space-2-5, 10px) var(--space-3, 12px);',
        '    background: var(--swatch-grey-6, #c62828);',
        '    color: var(--swatch-grey-11, #fff);',
        '    border: none;',
        '    border-radius: var(--radius-xl, 10px);',
        '    font-family: var(--font-family-system-mono, ui-monospace, monospace);',
        '    font-size: var(--font-size-caption, 12px);',
        '    letter-spacing: var(--tracking-wide, 0.5px);',
        '    text-transform: uppercase;',
        '    cursor: pointer;',
        '    transition: background var(--duration-normal, 0.18s) ease;',
        '}',
        '.rb2-pull-btn:hover { background: var(--swatch-grey-5, #b51e1e); }',
        // Spectraglyph Mylar — full-size Subu display.
        '.rb2-sg-stack { display: flex; flex-direction: column; gap: var(--space-4, 18px); margin-top: var(--space-4, 18px); }',
        '.rb2-sg-row { display: flex; align-items: baseline; justify-content: space-between; gap: var(--space-3, 12px); }',
        '.rb2-sg-label { color: var(--swatch-grey-6, #6e7a72); font-size: var(--font-size-caption, 11px); text-transform: uppercase; letter-spacing: 2px /* token: art */; }',
        '.rb2-sg-led {',
        '    font-family: var(--font-family-system-mono, ui-monospace, monospace);',
        '    font-weight: var(--font-weight-bold, 700);',
        '    color: var(--swatch-grey-6, #2e8b57);',
        '    text-shadow: 0 0 8px rgba(112,112,112,0.45);',
        '    letter-spacing: 3px /* token: art */;',
        '}',
        '.rb2-sg-day { font-size: var(--font-size-3xl, 38px); }',
        '.rb2-sg-time { font-size: var(--font-size-2xl, 32px); }',
        '.rb2-sg-secs { font-size: var(--font-size-label, 14px); opacity: 0.7; margin-left: var(--space-1-5, 6px); letter-spacing: var(--tracking-wider, 1px); }',
        '.rb2-sg-cycle .rb2-sg-placeholder { color: var(--swatch-grey-8, #aab5af); font-style: italic; font-size: var(--font-size-caption, 12px); }',
        // Wand 2 feed navigation — highlight focused item
        // The planchette frame carries the highlight now; the class
        // remains as a semantic marker only.
        '.bp-item.rb2-feed-focus { }',
        // Planchette wisps — floating frames over the feed, UNDER the
        // runeboard (#rb2 z:101). Selection = white + thicker; hover =
        // orange, trails the pointer. They work in tandem.
        'html.rb2-dice-open #rb2-planchette, html.rb2-dice-open #rb2-planchette-hov, html.rb2-dice-open #rb2-blip { display: none !important; }',
        'html:not(.rb2-dice-open) #dc-hud { display: none !important; }',
        '.rb2-dice-row { padding: var(--space-1, 4px) 0; border-top: 1px solid color-mix(in srgb, currentColor 14%, transparent); }',
        '.rb2-dice-die { font-size: var(--font-size-caption, 11px); opacity: .6; }',
        '.rb2-dice-title { font-weight: 600; }',
        '.rb2-dice-sub { font-size: var(--font-size-caption, 11px); opacity: .75; white-space: normal; }',
        '.rb2-dice-acts { display: flex; gap: var(--space-1, 4px); margin-top: var(--space-1, 4px); flex-wrap: wrap; }',
        '.rb2-dice-act { font: inherit; font-size: var(--font-size-caption, 11px); padding: 2px var(--space-2, 8px); border-radius: var(--radius-sm, 4px); border: 1px solid currentColor; background: transparent; color: inherit; cursor: pointer; }',
        '#rb2-planchette {',
        '    position: absolute; display: none; pointer-events: none; z-index: calc(var(--z-sticky, 100) - 10);',
        '    border: 3px solid rgba(255,255,255,.92) /* token: art */; border-radius: var(--radius-lg, 8px);',
        '    box-shadow: 0 0 0 1px rgba(255,255,255,.25), 0 10px 34px rgba(255,255,255,.14), inset 0 0 18px rgba(255,255,255,.08) /* token: art */;',
        '}',
        '#rb2-planchette-hov {',
        '    position: absolute; display: none; pointer-events: none; z-index: calc(var(--z-sticky, 100) - 11);',
        '    border: var(--border-thick, 2px) solid var(--swatch-grey-7, #e5734a); border-radius: var(--radius-lg, 8px);',
        '    box-shadow: 0 0 0 1px rgba(139,139,139,.22), 0 10px 34px rgba(139,139,139,.16), inset 0 0 18px rgba(139,139,139,.07) /* token: art */;',
        '}',
        // Blip — edge indicator when the selection is scrolled out of view
        '#rb2-blip {',
        '    position: fixed; right: 10px; z-index: var(--z-sticky, 100);',
        '    display: none; align-items: center; justify-content: center;',
        '    min-width: 34px; height: 20px; padding: 0 var(--space-2, 8px);',
        '    background: color-mix(in srgb, var(--swatch-grey-2, #121212) 85%, transparent); color: var(--swatch-grey-11, #fff);',
        '    border: var(--border-thin, 1px) solid color-mix(in srgb, var(--swatch-grey-11, #ffffff) 35%, transparent); border-radius: var(--radius-xl, 10px);',
        '    font-size: var(--font-size-caption, 11px); line-height: 1; cursor: pointer;',
        '    backdrop-filter: blur(6px); -webkit-backdrop-filter: blur(6px);',
        '    animation: rb2-blip-pulse 1.6s ease-in-out infinite /* token: art */;',
        '}',
        '#rb2-blip.rb2-blip-top { top: 10px; }',
        '#rb2-blip.rb2-blip-bottom { bottom: 84px; }',
        '@keyframes rb2-blip-pulse { 0%,100% { opacity: 1; } 50% { opacity: .55; } }',
        'html.bp-palette-light #rb2-blip { background: color-mix(in srgb, var(--swatch-grey-11, #ffffff) 90%, transparent); color: var(--swatch-grey-2, #1a1a1a); border-color: color-mix(in srgb, var(--swatch-grey-0, #000000) 30%, transparent); }',
        'html.bp-palette-light #rb2-planchette { border-color: color-mix(in srgb, var(--swatch-grey-2, #121212) 85%, transparent); box-shadow: 0 0 0 1px rgba(0,0,0,.2), 0 10px 34px rgba(0,0,0,.12), inset 0 0 18px rgba(0,0,0,.05) /* token: art */; }',

        // ── Light palette overrides ──────────────────────────────────────────
        'html.bp-palette-light #rb2 { background: var(--swatch-terminal-cursor, #888888); border-color: var(--swatch-grey-9, #d0d0d0); box-shadow: var(--shadow-soft, 0 4px 20px rgba(0,0,0,0.10)); }',
        'html.bp-palette-light #rb2-bar { background: var(--swatch-grey-11, #f0f0f0); box-shadow: var(--shadow-soft, 0 2px 8px rgba(0,0,0,0.08)); }',
        'html.bp-palette-light .rb2-pane-mylar { background: var(--swatch-grey-11, #fafafa); color: var(--swatch-grey-2, #1a1a1a); box-shadow: var(--shadow-soft, 0 4px 16px rgba(0,0,0,0.08)); }',
        'html.bp-palette-light .rb2-pane-morganite { background: var(--swatch-grey-11, #f5f5f5); }',
        'html.bp-palette-light #rb2-body { background: var(--swatch-grey-11, #f2f2f2); box-shadow: none; }',
        'html.bp-palette-light #rb2.expanded #rb2-body { background: var(--swatch-grey-11, #f2f2f2); }',
        'html.bp-palette-light .rb2-mylar-head-bar { background: color-mix(in srgb, var(--swatch-grey-11, #f2f2f2) 92%, transparent); border-bottom-color: color-mix(in srgb, var(--swatch-grey-0, #000000) 7%, transparent); }',
        'html.bp-palette-light .rb2-key { background: var(--swatch-grey-10, #e4e4e4); border-color: var(--swatch-grey-9, #cacaca); color: var(--swatch-grey-2, #1a1a1a); }',
        'html.bp-palette-light .rb2-key.mod { background: var(--swatch-grey-10, #dcdcdc); border-color: var(--swatch-grey-9, #c4c4c4); color: var(--swatch-grey-6, #666); }',
        'html.bp-palette-light #rb2.expanded .rb2-key { background: var(--swatch-grey-10, #e4e4e4); border-color: var(--swatch-grey-9, #cacaca); color: var(--swatch-grey-2, #1a1a1a); }',
        'html.bp-palette-light #rb2.expanded .rb2-key.mod { background: var(--swatch-grey-10, #dcdcdc); color: var(--swatch-grey-6, #666); }',
        'html.bp-palette-light .rb2-composer { color: var(--swatch-grey-2, #1a1a1a); }',
        'html.bp-palette-light .rb2-composer:empty::before { color: var(--swatch-grey-8, #999); }',
        'html.bp-palette-light .rb2-mylar-key { color: var(--swatch-grey-6, #666); }',
        'html.bp-palette-light .rb2-mylar-val { color: var(--swatch-grey-2, #1a1a1a); }',
        'html.bp-palette-light .rb2-mylar-loading { color: var(--swatch-grey-8, #999); font-style: italic; }',
        'html.bp-palette-light .rb2-mylar-section { color: var(--swatch-grey-7, #888); }',
        'html.bp-palette-light .rb2-view-pill { background: var(--swatch-page-text, #888888); }',
        'html.bp-palette-light .rb2-view-chip { color: var(--swatch-grey-5, #555); }',
        'html.bp-palette-light .rb2-glyph-chip { color: var(--swatch-grey-5, #555); }',
        'html.bp-palette-light .rb2-glyph-chip:hover { color: var(--swatch-grey-2, #111); }',
        'html.bp-palette-light .rb2-term-stream { color: var(--swatch-grey-3, #1e3030); }',
        'html.bp-palette-light .rb2-term-prompt { color: var(--swatch-grey-6, #666); }',
        'html.bp-palette-light .rb2-pair-toggle { color: var(--swatch-grey-7, #888); border-color: var(--swatch-grey-9, #ccc); }',
        'html.bp-palette-light .rb2-pair-toggle:hover { background: var(--swatch-grey-10, #e4e4e4); color: var(--swatch-grey-4, #333); border-color: var(--swatch-grey-9, #bbb); }',
        'html.bp-palette-light .rb2-subu-counter-label { color: var(--swatch-grey-7, #888); }',
        'html.bp-palette-light .rb2-subu-timeline { color: var(--swatch-grey-6, #666); }',
        'html.bp-palette-light .rb2-sg-label { color: var(--swatch-grey-7, #888); }',
        'html.bp-palette-light .rb2-mylar-handle::before { background: color-mix(in srgb, var(--swatch-grey-0, #000000) 14%, transparent); }',
        'html.bp-palette-light .rb2-mylar-handle:hover::before { background: color-mix(in srgb, var(--swatch-grey-0, #000000) 26%, transparent); }',
        'html.bp-palette-light .rb2-side-handle:hover { background: color-mix(in srgb, var(--swatch-grey-0, #000000) 9%, transparent); }',
        'html.bp-palette-light .rb2-corner-handle::after { background: color-mix(in srgb, var(--swatch-grey-0, #000000) 12%, transparent); }',
        'html.bp-palette-light .rb2-corner-handle:hover::after { background: color-mix(in srgb, var(--swatch-grey-0, #000000) 22%, transparent); }',
        // Dot pills — invert to light tints so they're visible on the light bar
        'html.bp-palette-light .rb2-led-cell.led-portal .rb2-led-pip { background: var(--swatch-grey-9, #b8d4ec); }',
        'html.bp-palette-light .rb2-led-cell.led-cosmo  .rb2-led-pip { background: var(--swatch-grey-9, #ecc8a0); }',
        'html.bp-palette-light .rb2-led-cell.active .rb2-led-pip { background: var(--swatch-grey-2, #1a1a1a); box-shadow: 0 0 4px var(--swatch-grey-2, #1a1a1a)88 /* token: art */; }',
        'html.bp-palette-light .rb2-led-cell.led-portal:hover .rb2-led-pip { background: var(--swatch-grey-9, #9abede); }',
        'html.bp-palette-light .rb2-led-cell.led-cosmo:hover  .rb2-led-pip { background: var(--swatch-grey-9, #d4ae84); }',
        'html.bp-palette-light .rb2-dot-pill.led-portal { background: var(--swatch-grey-9, #b8d4ec); }',
        'html.bp-palette-light .rb2-led-cell.led-tinted .rb2-led-pip { background: color-mix(in srgb, var(--dot-color) 55%, var(--swatch-grey-10, #e6e6e6)); }',
        'html.bp-palette-light .rb2-led-cell.led-tinted:hover .rb2-led-pip { background: color-mix(in srgb, var(--dot-color) 85%, var(--swatch-grey-10, #e6e6e6)); }',
        'html.bp-palette-light .rb2-dot-pill.led-tinted { background: color-mix(in srgb, var(--dot-color) 48%, var(--swatch-grey-10, #e6e6e6)); }',
        'html.bp-palette-light .rb2-dot-pill.led-cosmo  { background: var(--swatch-grey-9, #ecc8a0); }',
        'html.bp-palette-light .rb2-dot-view { color: color-mix(in srgb, var(--swatch-grey-0, #000000) 35%, transparent); }',
        'html.bp-palette-light .rb2-dot-view:hover { color: color-mix(in srgb, var(--swatch-grey-0, #000000) 70%, transparent); }',
        'html.bp-palette-light .rb2-dot-view.active { color: var(--swatch-grey-2, #1a1a1a); background: color-mix(in srgb, var(--swatch-grey-0, #000000) 10%, transparent); }',
    ].join('\n');

    function injectCSS() {
        if (document.getElementById('rb2-styles')) return;
        var style = document.createElement('style');
        style.id = 'rb2-styles';
        style.textContent = RB2_CSS;
        document.head.appendChild(style);
    }
    // Pages currently only load Phosphor's 'fill' weight; the Runeboard
    // uses the lighter 'light' weight for the arrow keys. Pull that
    // stylesheet in from the chip so the arrows actually render.
    function injectPhosphorLight() {
        if (document.getElementById('rb2-ph-light')) return;
        var l = document.createElement('link');
        l.id = 'rb2-ph-light';
        l.rel = 'stylesheet';
        l.href = 'https://unpkg.com/@phosphor-icons/web@2.1.1/src/light/style.css';
        document.head.appendChild(l);
    }

    function mount() {
        injectCSS();
        injectPhosphorLight();
        // Hide the legacy rb1 once RB2 mounts — both being scaffolded
        // together produces the "two runeboards stacked" glitch.
        var legacy = document.getElementById('runeboard');
        if (legacy) legacy.style.display = 'none';

        var el = document.createElement('div');
        el.id = 'rb2';
        // Self-register for the LMNL/dev 2D x-ray (manifest-driven; no hardcoded
        // CHIP_REGIONS entry needed — the runeboard IS a chip: init-runeboard_II).
        el.setAttribute('data-chip', 'init-runeboard_II');
        el.innerHTML =
            '<div class="rb2-pane-mylar"></div>' +
            '<div class="rb2-mylar-handle"></div>' +
            '<div id="rb2-body">' +
                '<div class="rb2-input-row">' +
                    '<div class="rb2-composer" contenteditable="true" data-placeholder="input"></div>' +
                '</div>' +
            '</div>' +
            '<div id="rb2-bar"></div>' +
            '<div class="rb2-pane-morganite">' + buildKeyboard() + '</div>' +
            '<div class="rb2-side-handle"></div>' +
            '<div class="rb2-side-handle rb2-side-left"></div>' +
            '<div class="rb2-corner-handle"></div>';
        document.body.appendChild(el);

        updateRb2Bar();

        // ── Fullscreen swap helpers ────────────────────────────────────────────
        // When mylar goes fullscreen the in-runeboard pane shows a scaled-down
        // view of the current page content (.bp-feed or #being-profile). This
        // creates the bidirectional swap: mylar expands out, page pops in.
        function swapPageIntoPane() {
            var pane = el.querySelector('.rb2-pane-mylar');
            if (!pane) return;
            var pageEl = document.querySelector('.bp-feed') || document.querySelector('#being-profile');
            if (!pageEl) return;

            var paneW = pane.offsetWidth || 340;
            var scale = paneW / window.innerWidth;

            pane._fsSrc = pageEl;
            pane._fsParent = pageEl.parentNode;
            pane._fsNext = pageEl.nextSibling;

            var wrap = document.createElement('div');
            wrap.className = 'rb2-fs-swap';
            var inner = document.createElement('div');
            inner.className = 'rb2-fs-swap-inner';
            inner.style.transform = 'scale(' + scale.toFixed(4) + ')';
            inner.style.width = window.innerWidth + 'px';
            inner.appendChild(pageEl);
            wrap.appendChild(inner);
            pane.innerHTML = '';
            pane.appendChild(wrap);
        }

        function restorePageFromPane() {
            var pane = el.querySelector('.rb2-pane-mylar');
            if (!pane || !pane._fsSrc) return;
            if (pane._fsParent) {
                pane._fsParent.insertBefore(pane._fsSrc, pane._fsNext || null);
            }
            delete pane._fsSrc;
            delete pane._fsParent;
            delete pane._fsNext;
        }
        rb2RestorePageFromPane = restorePageFromPane;   // Escape (attachComposer) needs it too

        // Bar click: toggle button advances in any state; label advances only from compressed
        el.addEventListener('click', function(e) {
            if (e.target.closest('#rb2-toggle')) { advance(); return; }
            var fsBtn = e.target.closest('.rb2-dot-fs');
            if (fsBtn) {
                e.stopPropagation();
                e.preventDefault();
                var overlay = document.getElementById('rb2-mylar-fs');
                if (overlay) {
                    teardownWorldTotem();
                    restorePageFromPane();
                    overlay.remove();
                    document.body.classList.remove('rb2-fs');
                    fsBtn.classList.remove('active');
                    var paneBack = el.querySelector('.rb2-pane-mylar');
                    if (paneBack) renderMylarPane(paneBack, currentSubject, currentView);
                } else {
                    document.body.classList.add('rb2-fs');
                    fsBtn.classList.add('active');
                    var ov = document.createElement('div');
                    ov.id = 'rb2-mylar-fs';
                    ov.className = 'bp-scope';
                    document.body.appendChild(ov);
                    // Fullscreen = the WORLD — all divisions as one totem,
                    // attending the subject the Runeboard Mylar holds. The
                    // mylar pane rides along in the 2D lens (the old page
                    // minimap scaled text down to unreadable).
                    initWorldTotem(ov, currentSubject);
                    currentView = '2d';
                    var fp = el.querySelector('.rb2-pane-mylar');
                    if (fp) renderMylarPane(fp, currentSubject, '2d');
                }
                return;
            }
            if (current !== 'compressed') return;
            if (e.target.closest('#rb2-bar-top, button, input, [data-action]')) return;
            advance();
        });
        // Wheel containment — the page never scrolls under the runeboard.
        // Inner scrollables (terminal stream, mylar content) still consume
        // the wheel while they have room; past their edges it stops dead.
        el.addEventListener('wheel', function (e) {
            var n = e.target;
            while (n && n !== el) {
                if (n.scrollHeight > n.clientHeight + 1) {
                    var canUp = n.scrollTop > 0;
                    var canDown = n.scrollTop + n.clientHeight < n.scrollHeight - 1;
                    if ((e.deltaY < 0 && canUp) || (e.deltaY > 0 && canDown)) return;
                }
                n = n.parentElement;
            }
            e.preventDefault();
        }, { passive: false });
        attachDrag(el);
        attachDockEffect(el);
        attachResize(el);
        attachMylarResize(el);
        attachContentFit(el);
        attachBarHover();
        attachWandLeds(el);
        prewarmWorld();
        // Persisted color knobs re-apply on every load (CSS vars + the
        // hx-color-changed event that retints any live 3D scene).
        setTimeout(function () { try { HXColor.apply(); } catch (e) {} }, 400);
        attachComposer(el.querySelector('.rb2-composer'));
        attachPhysicalKeyboard(el.querySelector('.rb2-composer'));
        loadKeyboardLayout();

        anime({
            targets: '#rb2',
            opacity: [0, 1],
            translateY: [-8, 0],
            duration: 420,
            easing: 'easeOutCubic'
        });

        // Subu tick — refreshes Subu Mylar every second, but ONLY the 2D clock
        // view. Re-rendering the text (</>) view would re-run hxRun every second
        // (display → vanish → refetch loop), and 3D manages its own animation.
        setInterval(function () {
            if (currentSubject === 'subuglass' && currentView === '2d') {
                rerenderIfActive('subuglass');
            }
        }, 1000);

        // Active tooltip suppressor — runs on every pointermove so
        // cycle-daw / dc-cards can't win a race against the CSS class.
        document.addEventListener('pointermove', function () {
            if (!document.body.classList.contains('rb2-open')) return;
            var ids = ['cycle-daw-tip', 'cycle-daw-wrap'];
            ids.forEach(function (id) {
                var el = document.getElementById(id);
                if (el && el.style.display !== 'none') {
                    el.style.setProperty('display', 'none', 'important');
                }
            });
        }, { passive: true });

        console.log('[RuneboardII] mounted in compressed state');
        fetchChambers();   // chamber Things (spiral-as-thing) before any totem or column lays out

        // Discovery chain: the `wands` meta-ring lists whatever wand
        // rings exist right now — one look-up yields the updated list,
        // then each member hydrates through the same members API
        // (wand-<name>, 9 key-Things, pearl.title = glyph spec). A new
        // wand reaches the board by joining the meta-ring; no chip edit.
        // The hardcoded WANDS table is the offline fallback.
        function hydrateWand(localName) {
            if (localName === 'charge' && WANDS.charge && WANDS.charge.__nav) localName = 'elemental';
            loadWandRing('wand-' + localName, localName, function (ok) {
                if (!ok) return;
                LAYERS.wands   = composeWands('move', 'elemental', 'coords');
                LAYERS.daw     = composeWands('transport', 'spectraglyph', 'transport');
                LAYERS.symbols = composeWands('sym_portal', 'sym_astro', 'sym_text');
                LAYERS.subu    = composeWands('transport', 'subu', 'transport');
                LAYERS.color   = composeWands('colorchain', 'coloradj', 'colorpreview');
                if (typeof rebuildSetLayers === 'function') rebuildSetLayers();
                LAYERS.scene   = composeWands('camera', 'sym_astro', 'world3d');
                if ((current === 'mylar' || current === 'mylar_solo') && !wandsHeld()) applyMylarWand(false);
                else if (LAYERS[currentLayer]) applyLayer(currentLayer, false);
            });
        }
        fetch('/api/things/rings/wands/members?limit=50')
            .then(function (r) { return r.ok ? r.json() : null; })
            .then(function (j) {
                var names = ((j && j.members) || [])
                    .map(function (m) { return String(m.name || ''); })
                    .filter(function (n) { return n.indexOf('wand-') === 0; })
                    .map(function (n) { return n.slice(5); });
                if (!names.length) names = Object.keys(WANDS);
                names.forEach(hydrateWand);
            })
            .catch(function () { Object.keys(WANDS).forEach(hydrateWand); });

        // Default page-load state is compressed. The LMNL x-ray opens mylar directly.
        // LMNL = x-ray, not navigation: it reveals the structure of what's on screen.
        //   ?lmnl       → BOTH x-rays (2D chips/divs + 3D wireframe/lighting)
        //   ?lmnl=2d    → 2D x-ray only (chips + their divs) — same as legacy ?dev
        //   ?lmnl=3d    → 3D x-ray only (wireframe + lighting/camera/hud)
        //   ?dev        → alias for ?lmnl=2d
        var params = new URLSearchParams(location.search);
        var lmnlVal = params.has('lmnl') ? (params.get('lmnl') || '').toLowerCase()
                    : (params.has('dev') ? '2d' : null);
        window.__lmnl2d = (lmnlVal === '' || lmnlVal === '2d');
        window.__lmnl3d = (lmnlVal === '' || lmnlVal === '3d');
        var initialState = 'compressed';
        var initialLayerCtx = window.BEING_NAME ? 'being' : currentSubject;
        currentLayer = SUBJECT_DEFAULT_LAYER[initialLayerCtx] || 'wands';
        // Day 00553 — your wands come back: the set you were in and each
        // column's pip-chosen wand. A first visit opens on the charge wand
        // (the wand for wands), so the sets are the first thing you see.
        var wpref = loadWandPref();
        if (wpref) { currentLayer = wpref.layer; columnFace = wpref.faces; savedChain = wpref.chain; colorSel = wpref.sw; wandPrefPinned = true; }
        else { columnFace = ['charge']; }
        if (lmnlVal !== null) {
            currentSubject = 'portal';
            subjectIdx = MYLAR_SUBJECTS.indexOf('portal');
            // 3d-only opens the 3D lens; bare/2d land on the Portal text view
            // where the 2D x-ray (dev slot: chips + divs) lives.
            currentView = (lmnlVal === '3d') ? '3d' : SUBJECT_DEFAULT_VIEW.portal;
            currentLayer = SUBJECT_DEFAULT_LAYER.portal;
            initialState = 'mylar';
        }
        setTimeout(function () { transitionTo(initialState); }, 480);
    }

    // ── Subject pill — hover scroll + linger-unfurl + dwell-select ──────────
    // ── Dock magnification on glyph dots ────────────────────────────────────
    // macOS-style proximity scaling: hovered dot grows, neighbours taper off.
    function attachDockEffect(rb) {
        var SIGMA = 32, BASE = 1, PEAK = 3.2;
        function dockScale(dist) {
            return BASE + (PEAK - BASE) * Math.exp(-(dist * dist) / (2 * SIGMA * SIGMA));
        }
        var barTop = rb.querySelector('#rb2-bar-top');
        if (!barTop) return;
        barTop.addEventListener('mousemove', function(e) {
            var cells = barTop.querySelectorAll('.rb2-led-cell, #rb2-led');
            cells.forEach(function(cell) {
                var r = cell.getBoundingClientRect();
                var cx = r.left + r.width / 2;
                var scale = dockScale(Math.abs(e.clientX - cx));
                // Scale the whole cell — transforms grow the HIT AREA with
                // the dot — and stack the biggest on top so the dot under
                // the cursor wins the overlap, not its transparent neighbor.
                cell.style.transform = 'scale(' + scale.toFixed(2) + ')';
                cell.style.zIndex = String(100 + Math.round(scale * 100));
            });
        });
        barTop.addEventListener('mouseleave', function() {
            barTop.querySelectorAll('.rb2-led-cell, .rb2-led-pip, #rb2-led').forEach(function(p) {
                p.style.transform = '';
                p.style.zIndex = '';
            });
        });
    }

    // ── /hx WebSocket — Portal command channel ───────────────────────────────
    var hxSocket = null;
    var hxPending = {}; // id → { resolve, lines }

    function hxConnect() {
        if (hxSocket && hxSocket.readyState < 2) return hxSocket; // open/connecting
        var proto = location.protocol === 'https:' ? 'wss' : 'ws';
        var sock = new WebSocket(proto + '://' + location.host + '/hx');
        hxSocket = sock;
        sock.onmessage = function(ev) {
            try {
                var msg = JSON.parse(ev.data);
                var c = msg.content || {};
                var id = c.id;
                var p = id && hxPending[id];
                if (!p) return;
                if (msg.type === 'out' && c.data != null) {
                    p.lines.push(typeof c.data === 'string' ? c.data : JSON.stringify(c.data));
                } else if (msg.type === 'err' && c.data != null) {
                    p.lines.push('⚠ ' + (typeof c.data === 'string' ? c.data : JSON.stringify(c.data)));
                } else if (msg.type === 'json' || msg.type === 'pulse') {
                    // Structured Portal output — most △ commands land here.
                    var d = c.data;
                    if (d && Array.isArray(d.lines)) p.lines.push(d.lines.join('\n'));
                    else if (typeof d === 'string') p.lines.push(d);
                    else if (d != null) p.lines.push(JSON.stringify(d, null, 2));
                } else if (msg.type === 'end') {
                    p.resolve(p.lines.join('')); delete hxPending[id];
                }
            } catch (_) {}
        };
        // Reject ONLY requests bound to THIS socket — never a fresh request that
        // was just opened on a replacement socket (that race caused spurious
        // "Portal not connected" once the retry loop was removed).
        var failThis = function() {
            if (hxSocket === sock) hxSocket = null;
            Object.keys(hxPending).forEach(function(k) {
                var p = hxPending[k];
                if (p && p.sock === sock) { delete hxPending[k]; if (p.reject) p.reject(new Error('hx disconnected')); }
            });
        };
        sock.onerror = failThis;
        sock.onclose = failThis;
        return sock;
    }

    function hxRun(cmd) {
        var sock = hxConnect();
        return new Promise(function(resolve, reject) {
            var id = 'xxxxxxxx-xxxx-4xxx-yxxx-xxxxxxxxxxxx'.replace(/[xy]/g, function(c) {
                var r = Math.random() * 16 | 0;
                return (c === 'x' ? r : (r & 0x3 | 0x8)).toString(16);
            });
            var token = (document.cookie.match(/hex_session=([^;]+)/) || [])[1] || '';
            var entry = { lines: [], sock: sock };
            var timer = setTimeout(function() {
                if (hxPending[id]) { delete hxPending[id]; reject(new Error('hx timeout')); }
            }, 12000);
            entry.resolve = function(v) { clearTimeout(timer); resolve(v); };
            entry.reject  = function(e) { clearTimeout(timer); reject(e); };
            hxPending[id] = entry;
            var payload = JSON.stringify({ id: id, cmd: cmd, context: { token: token } });
            if (sock && sock.readyState === 1) {
                sock.send(payload);
            } else if (sock) {
                sock.addEventListener('open', function() {
                    try { sock.send(payload); } catch (e) { entry.reject(e); }
                }, { once: true });
            } else {
                entry.reject(new Error('hx socket unavailable'));
            }
        });
    }

    // Fingerprint auth — the glyph form `▼ being aware <fingerprint>` (earth =
    // auth; fire requires you to already be authenticated, so it can't carry the
    // token in). Portal's `being aware` deliberately REJECTS raw fingerprints
    // (they must never cross /hx / terminal history), so we exchange the
    // fingerprint for a session token client-side via /api/aware/login, set the
    // cookie, and reconnect the socket. (Match is glyph-agnostic — any leading
    // glyph works — but earth is the canonical auth element.)
    // A non-fingerprint `being aware <token>` is left to pass through to Portal.
    function vesselAwareLogin(fp) {
        portalEcho('🔐 Authenticating…');
        return fetch('/api/aware/login', {
            method: 'POST',
            headers: { 'Content-Type': 'application/json' },
            body: JSON.stringify({ fingerprint: fp })
        }).then(function(r) { return r.json(); }).then(function(j) {
            if (!j || j.status !== 200 || !j.data || !j.data.session) {
                throw new Error((j && j.message) || 'authentication failed');
            }
            var tok = j.data.session.session_token;
            var being = (j.data.being && j.data.being.being_name) || 'being';
            // Domain scoped to the CURRENT base domain, not hardcoded —
            // the mesh serves several base domains (hexcraft.dev, hex-os.dev,
            // hexos.dev, hexperiment.dev, cocotrix.stream, things.xyz,
            // hxcft.xyz) and a Set-Cookie/document.cookie whose Domain
            // doesn't match the current host is silently REJECTED by the
            // browser, not just scoped wrong — so a hardcoded '.hexcraft.dev'
            // would break login entirely on every other domain. Was host-
            // only before (no Domain attribute at all) — that's why session
            // identity didn't carry across *.hexcraft.dev subdomains
            // (hex.hexcraft.dev vs lumen.hexcraft.dev vs portal.hexcraft.dev
            // were three separate cookie jars).
            var _hostParts = location.hostname.split('.');
            var _cookieDomain = _hostParts.length > 2 ? ';domain=.' + _hostParts.slice(-2).join('.') : '';
            try { sessionStorage.removeItem('hex_logged_out'); } catch (e) {}
            if (typeof setAuth === 'function') setAuth(being, tok);   // terminal chip: cookie + hex:auth
            document.cookie = 'hex_session=' + tok + ';path=/;max-age=2592000;SameSite=Strict' + _cookieDomain;
            reconnectAfterAuth();
            portalEcho('🜂 Welcome, ' + being + ' — session ' + maskCredentials(tok));
        }).catch(function(err) {
            portalEcho('❌ ' + (err && err.message ? err.message : 'login failed'));
        });
    }

    // Credentials never shown in full: 64-hex fingerprints and scrd_ tokens keep their last 4.
    function maskCredentials(t) {
        return String(t)
            .replace(/\b(scrd_(?:dmn_|trav_)?|dmn_)([A-Za-z0-9_\-]{8,})/g, function (m, p, tail) { return p + '…' + tail.slice(-4); })
            .replace(/\b[0-9a-f]{64}\b/gi, function (m) { return '••••' + m.slice(-4); });
    }
    // Both sockets (this chip's /hx and the terminal chip's) re-handshake so the server
    // reads the new cookie — or, after /logout, hands back a fresh Traveler.
    function reconnectAfterAuth() {
        if (hxSocket) { try { hxSocket.close(); } catch (e) {} hxSocket = null; }
        setTimeout(hxConnect, 300);
        try {
            if (typeof socket !== 'undefined' && socket && typeof connect === 'function') {
                intentionalReconnect = true; socket.close(); setTimeout(connect, 300);
            }
        } catch (e) {}
    }
    function vesselAuthCommand(action, arg) {
        if (action === 'login') {
            var fp = arg.replace(/^["'\s]+|["'\s]+$/g, '');
            portalEcho('❯ /login ' + (fp ? maskCredentials(fp) : ''));
            if (!/^[0-9a-f]{64}$/i.test(fp)) {
                portalEcho(fp ? '❌ A fingerprint is 64 hex characters (got ' + fp.length + ')' : '⚠️ Usage: /login <fingerprint>');
                return;
            }
            vesselAwareLogin(fp.toLowerCase());
            return;
        }
        // logout — mark the tab, end the session server-side, clear every trace.
        portalEcho('❯ /logout');
        try { sessionStorage.setItem('hex_logged_out', '1'); } catch (e) {}
        var m = (document.cookie || '').match(/(?:^|;\s*)hex_session=([^;]+)/);
        var tok = m ? decodeURIComponent(m[1]) : null;
        var done = function () {
            if (typeof setAuth === 'function') setAuth(null, null);
            else {
                var hp = location.hostname.split('.');
                var dom = hp.length > 2 ? ';domain=.' + hp.slice(-2).join('.') : '';
                document.cookie = 'hex_session=;path=/;max-age=0' + dom;
                document.cookie = 'hex_session=;path=/;max-age=0';
            }
            reconnectAfterAuth();
            portalEcho('🜁 Logged out');
        };
        if (!tok) { done(); return; }
        fetch('/api/aware/logout', { method: 'DELETE', headers: { 'Content-Type': 'application/json' }, body: JSON.stringify({ sessionToken: tok }) })
            .catch(function () {}).then(done);
    }

    // ── Physical keyboard -> wand slot dispatch ───────────────────────────
    // A slot is (wandIndex,row,col) — a fixed physical position. A wand's
    // CONTENT (which glyph-set currently occupies that column) rotates
    // independently (pip-cycling, subject-linked auto-swap, wand-count
    // 2..5) — so this binds the SLOT and resolves whatever's currently
    // rendered there at keydown time, by finding the actual .rb2-key DOM
    // element and calling .click() on it — reusing the existing delegated
    // click dispatch (camera/world3d/pill/colorsel*/sym_*/generic) exactly
    // as-is, no duplicated logic. Shared with Forge.app via the
    // keyboard-wand-layout Portal Thing (sapphire=layout); this literal is
    // the fallback, same discover-then-fallback pattern as WANDS/KEY_ROWS.
    var KEYBOARD_LAYOUT = (function () {
        var wands = [
            [0, [['KeyQ','KeyW','KeyE'],['KeyA','KeyS','KeyD'],['KeyZ','KeyX','KeyC']]],
            [1, [['KeyR','KeyT','KeyY'],['KeyF','KeyG','KeyH'],['KeyV','KeyB','KeyN']]],
            [2, [['KeyU','KeyI','KeyO'],['KeyJ','KeyK','KeyL'],['KeyM','Comma','Period']]],
            [3, [['Digit1','Digit2','Digit3'],['Digit4','Digit5','Digit6'],['Digit7','Digit8','Digit9']]],
            [4, [['Numpad7','Numpad8','Numpad9'],['Numpad4','Numpad5','Numpad6'],['Numpad1','Numpad2','Numpad3']]]
        ];
        var m = {};
        wands.forEach(function (w) {
            var idx = w[0], rows = w[1];
            rows.forEach(function (row, r) {
                row.forEach(function (code, c) { m[code] = { wandIndex: idx, row: r, col: c }; });
            });
        });
        return m;
    })();

    function loadKeyboardLayout() {
        fetch('/api/things?sapphire=layout&limit=20')
            .then(function (r) { return r.ok ? r.json() : null; })
            .then(function (j) {
                var things = (j && j.things) || [];
                var doc = things.find(function (t) {
                    var g = t.gem_values || {};
                    return g.morganite === 'keyboard-wand-layout';
                });
                var wandsRaw = doc && doc.gem_values && doc.gem_values.topaz && doc.gem_values.topaz.wands;
                if (!wandsRaw || !wandsRaw.length) return;
                var m = {};
                wandsRaw.forEach(function (w) {
                    (w.rows || []).forEach(function (row, r) {
                        (row || []).forEach(function (code, c) { m[code] = { wandIndex: w.index, row: r, col: c }; });
                    });
                });
                if (Object.keys(m).length) {
                    Object.keys(KEYBOARD_LAYOUT).forEach(function (k) { delete KEYBOARD_LAYOUT[k]; });
                    Object.assign(KEYBOARD_LAYOUT, m);
                }
            })
            .catch(function () {});
    }

    function physicalKeySlotElement(wandIndex, row, col) {
        var pane = document.querySelector('#rb2 .rb2-pane-morganite');
        if (!pane) return null;
        var rows = pane.querySelectorAll('.rb2-row');
        var rowEl = rows[row];
        if (!rowEl) return null;
        var keys = rowEl.querySelectorAll('.rb2-key:not(.mod)');
        return keys[wandIndex * 3 + col] || null;
    }

    function attachPhysicalKeyboard(composer) {
        document.addEventListener('keydown', function (e) {
            // Typing a command normally — don't hijack the composer.
            if (composer && document.activeElement === composer) return;
            var slot = KEYBOARD_LAYOUT[e.code];
            if (!slot || slot.wandIndex >= rb2WandCount) return;
            var el = physicalKeySlotElement(slot.wandIndex, slot.row, slot.col);
            if (!el) return;
            el.click();
            e.preventDefault();
        });
    }

    // ── Composer input — Enter submits to /hx ────────────────────────────────
    function attachComposer(composer) {
        if (!composer) return;
        document.addEventListener('keydown', function(e) {
            if (e.key === 'Escape') {
                var fsOverlay = document.getElementById('rb2-mylar-fs');
                if (fsOverlay) {
                    teardownWorldTotem();
                    if (rb2RestorePageFromPane) rb2RestorePageFromPane();
                    fsOverlay.remove();
                    document.body.classList.remove('rb2-fs');
                    var fsb = document.querySelector('.rb2-dot-fs.active');
                    if (fsb) fsb.classList.remove('active');
                    var rbEsc = document.getElementById('rb2');
                    var paneEsc = rbEsc && rbEsc.querySelector('.rb2-pane-mylar');
                    if (paneEsc) renderMylarPane(paneEsc, currentSubject, currentView);
                }
            }
        });

        composer.addEventListener('keydown', function(e) {
            if (e.key !== 'Enter' || e.shiftKey) return;
            e.preventDefault();
            var cmd = (composer.textContent || composer.innerText || '').trim();
            if (!cmd) return;
            composer.textContent = '';
            stopPlaceholder();
            // /login <fingerprint> and /logout are vessel commands: handled here in the
            // browser, never sent over /hx — so a fingerprint can't reach Portal or its
            // command history.
            var vAuth = cmd.match(/^\/(login|logout)\b\s*(.*)$/i);
            if (vAuth) {
                if (current !== 'mylar_input') transitionTo('mylar_input');
                setSubject('portal');
                vesselAuthCommand(vAuth[1].toLowerCase(), vAuth[2].trim());
                return;
            }
            logEvent('▶ ' + cmd);
            // Open the Portal text Mylar — its transcript is where command
            // output lands (login, daemon tokens, everything), in full.
            portalEcho('❯ ' + maskCredentials(cmd));
            // Land in the mylar+input working state so the output is visible
            // WITHOUT losing the composer (you can keep typing).
            if (current !== 'mylar_input') transitionTo('mylar_input');
            setSubject('portal');
            // `▼ being aware <fingerprint>` (earth = auth) → client-side exchange.
            var fpMatch = cmd.match(/being\s+aware\s+([0-9a-f]{64})\b/i);
            if (fpMatch) { vesselAwareLogin(fpMatch[1].toLowerCase()); return; }
            hxRun(cmd).then(function(output) {
                portalEcho(output != null ? String(output).replace(/\x1b\[[0-9;]*m/g, '').replace(/\s+$/, '') : '(no output)');
            }).catch(function(err) {
                portalEcho('⚠️ ' + (err && err.message ? err.message : 'command failed'));
            });
        });
    }

    // Pointer-based drag on the header. The buttons inside the header
    // suppress drag so clicking them doesn't move the panel.
    function attachDrag(rb) {
        var startX = 0, startY = 0, originLeft = 0, originTop = 0, dragging = false;

        function onDown(e) {
            // Only drag from non-interactive surfaces — let buttons, inputs,
            // scrollable content, and the composer area through untouched.
            var t = e.target;
            if (t.closest('button, input, textarea, select, a, [data-action]')) return;
            if (t.closest('.rb2-pane-mylar, .rb2-composer')) return;
            // Keyboard + bar are interactive (keys are <div>, pips are <span> —
            // not caught by the button guard). Don't start a drag over them or
            // pointer-capture swallows the click. Drag only from the board's chrome.
            if (t.closest('.rb2-pane-morganite, #rb2-bar-top, .rb2-key, .rb2-wand-pip, .rb2-wand-pips')) return;
            dragging = true;
            rb.classList.add('dragging');
            var r = rb.getBoundingClientRect();
            originLeft = r.left;
            originTop = r.top;
            startX = e.clientX;
            startY = e.clientY;
            rb.style.left = originLeft + 'px';
            rb.style.top = originTop + 'px';
            rb.style.right = 'auto';
            rb.style.bottom = 'auto';
            try { rb.setPointerCapture(e.pointerId); } catch (_) {}
            e.preventDefault();
        }
        function onMove(e) {
            if (!dragging) return;
            var dx = e.clientX - startX;
            var dy = e.clientY - startY;
            var maxX = window.innerWidth - rb.offsetWidth - 8;
            var maxY = window.innerHeight - rb.offsetHeight - 8;
            rb.style.left = Math.min(Math.max(8, originLeft + dx), maxX) + 'px';
            rb.style.top  = Math.min(Math.max(8, originTop  + dy), maxY) + 'px';
        }
        function onUp(e) {
            if (!dragging) return;
            dragging = false;
            rb.classList.remove('dragging');
            try { rb.releasePointerCapture(e.pointerId); } catch (_) {}
        }

        rb.addEventListener('pointerdown', onDown);
        rb.addEventListener('pointermove', onMove);
        rb.addEventListener('pointerup', onUp);
        rb.addEventListener('pointercancel', onUp);
    }

    // Bar hover — continuous rolling gibberish, drills down to name on pause.
    // The 3 wand LEDs cycle through LAYER_ORDER. Active LED = layerIdx % 3.
    // Layers that are linked (DOT_LINKS) and keyboard are excluded — those
    // switch via their subject LED. Cycling LEDs covers the "free" layers only.
    function attachWandLeds(rb) {
        var FREE_LAYERS = LAYER_ORDER.filter(function(l) { return !DOT_LINKS[l] && l !== 'keyboard'; });

        function wandColor(wandIdx) {
            // Cosmostack-synced: color by the wand under this column,
            // falling back to the layer color for uncomposed layers.
            var layer = wandLayers[wandIdx];
            var wn = wandFaceName(layer, wandIdx);
            // The WORLD wand wears the dot color of the world it's on —
            // updated live on subject change (rb2-layer-changed repaints).
            if (wn === 'world3d') return SUBJECT_DOT_COLORS[currentSubject] || swatch('terminal-cursor');
            if (wn && WAND_COLORS[wn]) return WAND_COLORS[wn];
            return LAYER_COLORS[layer] || swatch('rb-fire');
        }

        function updatePips() {
            var pips = rb.querySelectorAll('.rb2-wand-pip');
            pips.forEach(function(pip, i) {
                var col = wandColor(i);
                pip.style.setProperty('--pip-color', col);
                // The pip names how this column's wand reads in this set.
                var role = wandRole(i), wn = wandNameAt(i);
                pip.dataset.role = role || '';
                pip.title = (WAND_DISPLAY[wn] || wn || '') + (role ? ' \u00b7 ' + role : '');
                pip.classList.remove('active');
            });
            // Apply wand color tint to each wand column's keys
            var rows = rb.querySelectorAll('.rb2-pane-morganite .rb2-row');
            rows.forEach(function(row) {
                var wands = row.querySelectorAll('.rb2-wand');
                wands.forEach(function(wand, i) {
                    wand.style.setProperty('--wand-color', wandColor(i));
                });
            });
        }


        document.addEventListener('rb2-layer-changed', updatePips);
        updatePips();
    }

    // Bar gibberish FX surface — set by attachBarHover, used by the
    // subject-pill click handler (regress-off-the-sides).
    var barFx = null;

    function attachBarHover() {
        // Departure-board label — ONE tide, one frame loop.
        //
        // The label is a fixed row of cells: SIDE noise cells · the title ·
        // SIDE noise cells. Nothing is ever re-laid-out mid-motion; only each
        // cell's glyph and opacity change. Every cell has a depth p — how far
        // it sits from the centre of the title (title cells negative, side
        // cells positive). The tide front f sweeps across p: cells beyond the
        // front are gibberish, cells inside it show the title. A soft band
        // (SOFT cells wide) fades between the two, so the wave has a feathered
        // edge instead of a char-by-char step.
        //
        //   wave in  — f drops: glyphs roll in from the far edges toward
        //              the centre until they cover the name;
        //   swap     — under full cover, the title becomes the new name;
        //   recede   — f rises: the gibberish draws back outward and the
        //              name is revealed from its centre.
        //
        // f eases toward its target every frame (critically damped), so a new
        // hover mid-wave just bends the motion — no timers to cancel, no jumps.
        var GLYPHS = 'ABCDEFGHJKLMNPQRSTUVWXYZ0123456789▲△▼';
        var SIDE = 40;          // noise cells each side (overflow clips the rest)
        var SOFT = 4;           // feather width of the wave front, in cells
        var SPEED = 9;          // tide responsiveness (higher = snappier)
        var DCOLS = [swatch('072_92-0_104-214_7'), swatch('grey-9'), swatch('080_43-0_146-219_5'), swatch('grey-10'), swatch('grey-6')];
        var reduce = window.matchMedia && window.matchMedia('(prefers-reduced-motion: reduce)').matches;

        var title = '', titleColor = '';
        var pending = null;      // { text, color } waiting for full cover
        var mode = 'rest';       // rest (clear) · idle (breathing on a pill) · open (full noise)
        var f = 8 + SOFT;        // tide front; > cap+SOFT = no visible noise
        var fv = 0;              // front velocity (spring)
        var onBar = false, lastTarget = '';
        var el = null, cells = [], raf = 0, t0 = performance.now();
        var cap = 8;             // side cells actually visible (measured)

        function settleText()  {
            if (current === 'compressed') return 'RUNEBOARD';
            if (barHint) return barHint;
            if (typeof diceWorldOpen !== 'undefined' && diceWorldOpen) return 'DICE WORLD';   // inside the Slab (Day 00562)
            if (currentSubject === 'hexcube' && typeof hcBarText === 'function') return hcBarText() || 'HEXCUBE';
            return currentSubject.toUpperCase();
        }
        function settleColor() {
            var light = document.documentElement.classList.contains('bp-palette-light');
            if (current === 'compressed') return light ? '#555' : '#666';
            return light ? swatch('grey-2') : swatch('terminal-cursor');
        }
        function rndChar() { return GLYPHS[Math.floor(Math.random() * GLYPHS.length)]; }
        function rndCol()  { return DCOLS[Math.floor(Math.random() * DCOLS.length)]; }
        function fullCover() { return -(Math.ceil(title.length / 2) + 1) - SOFT; }  // every cell noise
        function clear()     { return cap + SOFT; }                                   // no visible noise
        // How many side cells fit — the tide works in what you can see.
        function measure() {
            if (!el) return;
            var side = el.querySelector('.rb2-noise-r'), c0 = side && side.firstChild;
            var cw = c0 ? c0.getBoundingClientRect().width : 0;
            if (side && cw > 0) cap = Math.max(3, Math.min(SIDE, Math.ceil(side.clientWidth / cw)));
        }

        // Build the fixed cell row. Called when the title changes (always under
        // full cover, so the reflow is invisible) or when the bar's label
        // element was rebuilt by updateRb2Bar.
        function build() {
            el = document.getElementById('rb2-bar-label');
            if (!el) return false;
            var L = document.createElement('span'), T = document.createElement('span'), R = document.createElement('span');
            L.className = 'rb2-noise-l'; T.className = 'rb2-noise-t'; R.className = 'rb2-noise-r';
            cells = [];
            function cell(parent, p, ch) {
                var s = document.createElement('span');
                s.className = 'rb2-cell';
                s.textContent = ch === null ? '\u00a0' : ch;
                parent.appendChild(s);
                cells.push({ el: s, p: p, ch: ch, g: '', next: 0, shown: null, op: -1, col: '' });
            }
            // Left side: outermost first (text-align:right keeps the inner
            // cells hugging the title).
            for (var i = SIDE; i >= 1; i--) cell(L, i, null);
            var n = title.length, half = (n - 1) / 2;
            for (var c = 0; c < n; c++) cell(T, Math.abs(c - half) - half - 1, title[c]);
            for (var j = 1; j <= SIDE; j++) cell(R, j, null);
            el.textContent = '';
            el.appendChild(L); el.appendChild(T); el.appendChild(R);
            // Pin each title cell to its own letter's width (the dot font is
            // proportional), so churning glyphs never shift the name.
            for (var q = 0; q < cells.length; q++) {
                var kq = cells[q];
                if (kq.ch !== null) { kq.el.style.width = kq.el.getBoundingClientRect().width + 'px'; kq.shown = kq.ch; }
                else kq.shown = '\u00a0';
            }
            el.__rb2Tide = true;
            measure();
            return true;
        }

        // Coverage of a cell at depth p for front f: 0 = clear, 1 = noise.
        function cover(p) {
            var x = (p - f) / SOFT;
            if (x <= 0) return 0;
            if (x >= 1) return 1;
            return x * x * (3 - 2 * x);   // smoothstep feather
        }

        function targetFront(now) {
            if (pending) return fullCover() - 1;
            if (mode === 'open') return fullCover();
            if (mode === 'idle') {
                // Breathing: the tide laps at the title's edges, never biting
                // more than a cell or two into the name.
                var t = (now - t0) / 1000;
                var swell = 0.5 + 0.5 * Math.sin(t * 1.1) * (0.7 + 0.3 * Math.sin(t * 0.37));
                return 1 + swell * Math.max(1, cap - 2);
            }
            return clear();
        }

        function paint(now) {
            for (var i = 0; i < cells.length; i++) {
                var k = cells[i], cv = cover(k.p);
                var noisy = k.ch === null ? cv > 0.02 : cv >= 0.5;
                var op, txt, col;
                if (noisy) {
                    // Each cell re-rolls on its own clock — a shimmer, not a
                    // whole-bar redraw.
                    if (!k.g || now >= k.next) {
                        k.g = rndChar(); k.col = rndCol();
                        k.next = now + 70 + Math.random() * 110;
                    }
                    txt = k.g; col = k.col;
                    op = k.ch === null ? cv * 0.85 : 0.35 + 0.5 * cv;
                } else if (k.ch !== null) {
                    txt = k.ch; col = titleColor;
                    op = 1 - cv * 1.2;   // the name dims as the front nears
                    k.g = '';
                } else {
                    txt = ' '; col = ''; op = 0; k.g = '';
                }
                op = Math.round(Math.max(0, Math.min(1, op)) * 50) / 50;
                if (k.shown !== txt) { k.el.textContent = txt; k.shown = txt; }
                if (col && k.sc !== col) { k.el.style.color = col; k.sc = col; }
                if (k.op !== op) { k.el.style.opacity = op; k.op = op; }
            }
        }

        function frame(now) {
            raf = 0;
            if (!el || !el.isConnected || !el.__rb2Tide) { if (!build()) return; }
            var dt = Math.min(0.05, (now - (frame.last || now)) / 1000);
            frame.last = now;
            var tgt = targetFront(now);
            // Critically damped spring toward the target front.
            var w = SPEED, a = w * w * (tgt - f) - 2 * w * fv;
            fv += a * dt; f += fv * dt;
            // Under full cover: swap in the waiting name, then recede.
            if (pending && f <= fullCover() + 0.25) {
                title = pending.text; titleColor = pending.color; pending = null;
                var keepF = f; build(); f = Math.min(keepF, fullCover());
            }
            paint(now);
            var settled = Math.abs(tgt - f) < 0.02 && Math.abs(fv) < 0.02;
            if (settled && mode === 'rest' && !pending) { f = tgt; fv = 0; paint(now); frame.last = 0; return; }
            raf = requestAnimationFrame(frame);
        }
        function kick() { measure(); if (!raf) { frame.last = 0; raf = requestAnimationFrame(frame); } }

        // Show `text` — wave in, swap under cover, recede to reveal it.
        function show(text, color, nextMode) {
            mode = nextMode || mode;
            color = color || swatch('terminal-cursor');
            if (reduce) {
                title = text; titleColor = color; pending = null;
                f = mode === 'open' ? fullCover() : clear(); fv = 0;
                build(); paint(performance.now());
                return;
            }
            if (text === title && color === titleColor && !pending) { kick(); return; }
            pending = { text: text, color: color };
            kick();
        }
        function setMode(m) { mode = m; if (reduce) { show(title, titleColor, m); return; } kick(); }

        // First paint: the settled name, no wave.
        title = settleText(); titleColor = settleColor();
        build(); paint(performance.now());

        // Hooks for handlers outside the bar.
        barFx = {
            // Click releases the word back into the frequency: full noise
            // while the pointer is on the bar, else reveal where we are.
            regress: function () {
                lastTarget = '';
                if (onBar) { setMode('open'); pending = null; }
                else show(settleText(), settleColor(), 'rest');
            },
            // Something outside the bar changed the subject — drill it in.
            announce: function (text, color) { show(text, color, onBar ? 'idle' : 'rest'); },
            // State change — land on the settled name.
            settle: function () { show(settleText(), settleColor(), onBar ? 'idle' : 'rest'); }
        };

        function getDotColor(dot) {
            if (!dot) return swatch('rb-fire');
            if (dot.classList.contains('active'))      return swatch('terminal-cursor');
            // Cosmostack-synced: subject pills reveal in their division color
            var s = dot.dataset && dot.dataset.subject;
            if (s && SUBJECT_DOT_COLORS[s])            return SUBJECT_DOT_COLORS[s];
            if (dot.classList.contains('led-portal'))  return swatch('grey-8');
            if (dot.classList.contains('led-cosmo'))   return swatch('rb-fire');
            if (dot.classList.contains('led-layer'))   return swatch('grey-9');
            if (dot.classList.contains('led-linked'))  return swatch('grey-8');
            return swatch('rb-fire');
        }

        document.addEventListener('mousemove', function(e) {
            var bar = document.getElementById('rb2-bar');
            if (!bar) return;
            var was = onBar;
            onBar = !!e.target.closest('#rb2-bar');

            // Left the bar — the tide goes out on the section we're in.
            if (!onBar) {
                if (was) { lastTarget = ''; show(settleText(), settleColor(), 'rest'); }
                return;
            }

            var dot = e.target.closest && e.target.closest('.rb2-led-cell');
            if (!dot) {
                // On the bar, tuned to nothing — open frequency.
                if (lastTarget !== '_open_') { lastTarget = '_open_'; pending = null; setMode('open'); }
                return;
            }

            var label = (dot.title || dot.dataset.layer || dot.dataset.subject || '').split(' ·')[0].toUpperCase();
            if (!label || label === lastTarget) return;
            lastTarget = label;
            show(label, getDotColor(dot), 'idle');
        });
    }

    // Content fit — in the Mylar states the board grows as long as the
    // content needs, up to the viewport; only past that does the inner pane
    // scroll. A MutationObserver catches async fills (terminal streams,
    // hydrated sources) without every render site having to call in.
    function attachContentFit(rb) {
        var pane = rb.querySelector('.rb2-pane-mylar');
        if (!pane || rb.__contentFitWired) return;
        rb.__contentFitWired = true;
        var t = null;
        function fitBoardHeight() {
            var s = STATES[current];
            if (!s || !s.mylar) return;
            // Let a state transition's own height/radius animation land
            // first — re-check just after it finishes.
            if (Date.now() - lastTransitionAt < 520) {
                clearTimeout(t);
                t = setTimeout(fitBoardHeight, 540 - (Date.now() - lastTransitionAt));
                return;
            }
            // 3D lenses size themselves to the pane — don't feedback-loop.
            if (currentView === '3d' || currentView === 'card') return;
            var overflow = pane.scrollHeight - pane.clientHeight;
            if (overflow <= 2) return;
            var maxH = Math.max(220, window.innerHeight - 32);
            var target = Math.min(rb.offsetHeight + overflow, maxH);
            if (target > rb.offsetHeight + 2) {
                anime.remove('#rb2');
                anime({ targets: '#rb2', height: target, duration: 300, easing: 'easeOutQuart' });
            }
        }
        new MutationObserver(function () {
            quietThreeLabels(pane);
            clearTimeout(t);
            t = setTimeout(fitBoardHeight, 80);
        }).observe(pane, { childList: true, subtree: true, characterData: true });
    }

    // Side + corner resize — horizontal and combined H+V.
    function attachResize(rb) {
        var BASE_W = 360, MIN_W = 300;
        var MIN_H = 200;

        function applyWidth(w) {
            w = Math.max(MIN_W, w);
            rb.style.setProperty('--rb2-w', w + 'px');
            // Wand count follows brick saturation: keys stretch square → brick
            // (56px cap); once the current wands are full bricks plus a bit of
            // extra stretching, the next wand is added — 2 at the narrowest,
            // up to 5 super wide.
            var BRICK = 60, KGAP = 4, WGAP = 8, SLACK = 24;
            var inner = w - 24;
            // Saturation of n wands = every key a full brick; a bit of
            // stretching past that (SLACK) births the next wand, whose keys
            // start small and stretch again.
            function sat(n) { return n * (3 * BRICK + 2 * KGAP) + (n - 1) * WGAP; }
            var W = 2;
            while (W < 5 && inner >= sat(W) + SLACK) W++;
            setWandCount(W);
            // Keys share the space evenly up to the brick cap; keys within a
            // wand stay flush (fixed 4px) — leftover width goes ONLY into the
            // spacing between wands (space-between rows).
            var keyW = Math.min(BRICK, Math.max(30, (inner - W * 2 * KGAP - (W - 1) * WGAP) / (W * 3)));
            rb.style.setProperty('--key-w', keyW.toFixed(1) + 'px');
            rb.style.setProperty('--key-h', Math.min(keyW, 48).toFixed(1) + 'px');
            rb.style.setProperty('--key-gap', '0px');
            notifyThreeJsResize();
            return w;
        }
        rb2ApplyWidth = applyWidth;
        applyWidth(rb.offsetWidth || BASE_W);

        var mode = null; // 'h' | 'hv' | 'hl' (left edge)
        var startX = 0, startY = 0, startW = 0, startH = 0, startLeft = 0;

        function onDown(e, m) {
            mode = m;
            startX = e.clientX; startY = e.clientY;
            startW = rb.offsetWidth; startH = rb.offsetHeight;
            startLeft = rb.getBoundingClientRect().left;
            if (m === 'hl') {   // pin by left/top so moving the left edge can't fight a right anchor
                rb.style.left = startLeft + 'px'; rb.style.top = rb.getBoundingClientRect().top + 'px';
                rb.style.right = 'auto'; rb.style.bottom = 'auto';
            }
            e.currentTarget.setPointerCapture(e.pointerId);
            e.preventDefault(); e.stopPropagation();
        }
        function onMove(e) {
            if (!mode) return;
            var dx = e.clientX - startX;
            var dy = e.clientY - startY;
            if (mode === 'h' || mode === 'hv') {
                applyWidth(startW + dx);
            }
            if (mode === 'hl') {
                // Wider to the left, never past the screen edge; the right edge stays where it was.
                var w = applyWidth(Math.min(startW - dx, startLeft + startW - 8));
                rb.style.left = (startLeft + startW - w) + 'px';
            }
            if (mode === 'hv') {
                var newH = Math.min(Math.max(MIN_H, startH + dy), window.innerHeight - 80);
                rb.style.height = newH + 'px';
                if (STATES[current]) STATES[current].height = newH;
            }
        }
        function onUp() { mode = null; }

        var side   = rb.querySelector('.rb2-side-handle:not(.rb2-side-left)');
        var sideL  = rb.querySelector('.rb2-side-left');
        var corner = rb.querySelector('.rb2-corner-handle');
        if (sideL) {
            sideL.addEventListener('pointerdown', function(e) { onDown(e, 'hl'); });
            sideL.addEventListener('pointermove', onMove);
            sideL.addEventListener('pointerup',   onUp);
            sideL.addEventListener('pointercancel', onUp);
        }
        if (side) {
            side.addEventListener('pointerdown', function(e) { onDown(e, 'h'); });
            side.addEventListener('pointermove', onMove);
            side.addEventListener('pointerup',   onUp);
            side.addEventListener('pointercancel', onUp);
        }
        if (corner) {
            corner.addEventListener('pointerdown', function(e) { onDown(e, 'hv'); });
            corner.addEventListener('pointermove', onMove);
            corner.addEventListener('pointerup',   onUp);
            corner.addEventListener('pointercancel', onUp);
        }
    }

    // Handle drag — resize mylar by dragging the grip strip below it.
    function attachMylarResize(rb) {
        var handle = rb.querySelector('.rb2-mylar-handle');
        if (!handle) return;
        var resizing = false, startY = 0, startH = 0;
        var MIN_H = 200, MAX_H = window.innerHeight - 120;

        handle.addEventListener('pointerdown', function(e) {
            if (current !== 'mylar' && current !== 'mylar_solo' && current !== 'expanded') return;
            resizing = true;
            startY = e.clientY;
            startH = rb.offsetHeight;
            handle.setPointerCapture(e.pointerId);
            e.preventDefault();
            e.stopPropagation();
        });
        handle.addEventListener('pointermove', function(e) {
            if (!resizing) return;
            var delta = e.clientY - startY;
            var newH = Math.min(Math.max(MIN_H, startH + delta), MAX_H);
            rb.style.height = newH + 'px';
            notifyThreeJsResize();
        });
        handle.addEventListener('pointerup', function(e) {
            if (!resizing) return;
            resizing = false;
            handle.releasePointerCapture(e.pointerId);
            // Persist as the new height for this state so advance() doesn't snap back.
            if (STATES[current]) STATES[current].height = rb.offsetHeight;
        });
        handle.addEventListener('pointercancel', function() { resizing = false; });
    }

    // State Button glyph. Four states map to three elemental shapes:
    //   compressed → Air   (hollow ▲)  light blue
    //   morganite  → Earth (filled ▼)  green
    //   expanded   → Fire  (filled ▲)  orange
    //   mylar      → Fire  (filled ▲)  orange (same as expanded)
    var ICON_COLORS = {
        blue:   swatch('078_11-0_092-219_2'),
        green:  swatch('073_53-0_141-144_0'),
        orange: swatch('rb-fire')
    };
    // Fullscreen-corners glyph for the in-pill fullscreen toggle.
    var FS_GLYPH = '<svg viewBox="0 0 14 14" aria-hidden="true">' +
        '<path d="M2,5 V2 H5 M9,2 H12 V5 M12,9 V12 H9 M5,12 H2 V9" ' +
        'fill="none" stroke="currentColor" stroke-width="1.5" stroke-linecap="round" stroke-linejoin="round"/></svg>';
    function iconForState(name) {
        var up   = '2.5,15 9,3 15.5,15';
        var down = '2.5,3 15.5,3 9,15';
        switch (name) {
            case 'compressed':
                return '<svg viewBox="0 0 18 18" aria-hidden="true">' +
                    '<polygon points="' + up + '" fill="none" stroke="' + ICON_COLORS.blue + '" stroke-width="1.6" stroke-linejoin="round"/></svg>';
            case 'mylar_solo':
                return '<svg viewBox="0 0 18 18" aria-hidden="true">' +
                    '<polygon points="' + up + '" fill="' + ICON_COLORS.blue + '"/></svg>';
            case 'morganite':
                return '<svg viewBox="0 0 18 18" aria-hidden="true">' +
                    '<polygon points="' + down + '" fill="' + ICON_COLORS.green + '"/></svg>';
            case 'expanded':
            case 'mylar':
            case 'mylar_input':
                return '<svg viewBox="0 0 18 18" aria-hidden="true">' +
                    '<polygon points="' + up + '" fill="' + ICON_COLORS.orange + '"/></svg>';
            default:
                return '';
        }
    }

    // Key labels mirror hex.hexcraft.dev's runeboard I keymap: numbers
    // 1-9 on top, then QWERTY/ASDFGH/ZXCVBNM rows split into 3×3
    // sub-grids (nav | wand | rune). Every key is a rounded square —
    // stretching to a brick as the board widens. No circle keys.
    var KEY_ROWS = [
        ['1','2','3','4','5','6','7','8','9'],
        ['Q','W','E','R','T','Y','U','I','O'],
        ['A','S','D','F','G','H','J','K','L'],
        ['Z','X','C','V','B','N','M',',','.']
    ];

    // Morganite-only state cycles the keys through four layers.
    // Each entry is the per-key content for that layer in row-major order.
    // Phosphor icons render via <i class="ph-light ph-NAME"></i> — the
    // being page already pulls in the Phosphor stylesheet.
    // ── WANDS — composable 3×3 faces ─────────────────────────────────────
    // A wand is a movable unit, not welded to a glyphset. Each is a 9-cell
    // row-major face. A glyphset is an *arrangement* of three wands
    // (left | center | right) — rearrange the three and the keyboard's
    // meaning changes. composeWands() stitches them under the number row.
    // ── HXColor — the six anchor knobs ─────────────────────────────────
    // Each swatch's linkedColor carries its CANONICAL OKLCh (preserved
    // through the monochrome reset). A knob stores a per-anchor delta;
    // families = every linked swatch nearest that anchor's canonical hue.
    // Applying = css oklch() vars (canon + delta) — hue returns as six
    // numbers. No override = the served palette (the grey ramp) stands.
    var HXColor = (function () {
        // 18 anchors on two FULL 3×3 targeting wands. Order mirrors the wand
        // faces row-major: colorsel = 0-8, colorsel2 = 9-17. Families cascade
        // from whichever anchor is nearest in hue until ccr-declare bakes
        // real declarations. (Reset key retired Day 398 — the LCH wand's
        // middle column resets per-channel.)
        var ANCHORS = ['page.bg', 'page.accent', 'page.link',
                       'things.ring', 'things.rune', 'ache.system',
                       'page.text', 'page.border', 'terminal-cursor',
                       'page.surface', 'things.being', 'feed.heart',
                       'subu.today', 'cycle.moon', 'hexcube.air',
                       'things.gap', 'feed.body', 'rb-fire',
                       // Chamber wand (colorsel3, anchors 18-26): each 3D
                       // chamber's meshes tint from its OWN anchor — the
                       // pre-monochrome identity hues, minted Day 398.
                       // cycles/state/ache added Day 401 — cosmostack has
                       // 11 chambers, only 8 had mylar-* anchors before.
                       // state/ache (27-28) have no wand cell (grid full at
                       // 9) but still count for family grouping + the mylar
                       // subject dot-picker.
                       'mylar-portal', 'mylar-subuglass', 'mylar-pulse',
                       'mylar-hexcube', 'mylar-grimoire', 'mylar-slab',
                       'mylar-forge', 'mylar-spiral', 'mylar-cycles',
                       'mylar-state', 'mylar-ache'];
        // Pending nudges live in memory until saved (▲ swatch set, when you leave the
        // swatch). The old browser-only knobs (hx.anchor.knobs) never reached a Thing;
        // they're dropped so the page shows what Portal holds.
        var overrides = {};
        try { localStorage.removeItem('hx.anchor.knobs'); } catch (e) {}
        var committed = {};   // css var → value saved this visit (the page's stylesheet is from load)
        function parseLCH(s) {
            var p = (s || '').split('-');
            if (p.length < 3) return null;
            function num(x) { var q = String(x).split('_'); return parseFloat(q[0] + '.' + (q[1] || '0')); }
            var v = { L: num(p[0]), C: num(p[1]), H: num(p[2]) };
            return isNaN(v.L) || isNaN(v.C) || isNaN(v.H) ? null : v;
        }
        var families = null;
        var ownSwatches = null;   // self-fetched when the palette chip isn't on the page
        // Day 00552 (values are king): every Color joins a family too, so a color a chip uses
        // directly by value (var(--color-<OKLCh name>)) moves with the wand like a swatch.
        // Colors are named by their OKLCh coordinates, so parseLCH(name) is the value.
        var colorNames = null;
        function fetchColors() {
            if (colorNames !== null) return;
            colorNames = [];
            fetch('/api/things?sapphire=color&limit=500').then(function (r) { return r.ok ? r.json() : null; }).then(function (d) {
                colorNames = ((d && d.things) || []).map(function (t) { return t.display_title; }).filter(Boolean);
                families = null; apply();
            }).catch(function () {});
        }
        function swatchMap() {
            // PALETTE.swatches (the on-page chip) keys its LCH string as
            // .color; ownSwatches (self-fetched fallback, built from
            // /api/palette's `all` array below) keys it .linkedColor —
            // same data, drifted field name. Normalize once here so every
            // consumer (ensureFamilies, wouldBe, currentCss) can just read
            // .linkedColor regardless of source.
            if (window.PALETTE && PALETTE.swatches && Object.keys(PALETTE.swatches).length) {
                var raw = PALETTE.swatches;
                if (swatchMap._normSrc !== raw) {
                    var norm = {};
                    Object.keys(raw).forEach(function (k) {
                        var s = raw[k];
                        norm[k] = { hex: s.hex, linkedColor: s.linkedColor || s.color };
                    });
                    swatchMap._norm = norm;
                    swatchMap._normSrc = raw;
                }
                return swatchMap._norm;
            }
            return ownSwatches;
        }
        function fetchOwn() {
            if (ownSwatches !== null) return;
            ownSwatches = {};   // sentinel: fetch in flight / done
            fetch('/api/palette').then(function (r) { return r.ok ? r.json() : null; }).then(function (d) {
                if (!d || !d.all) return;
                d.all.forEach(function (s) { ownSwatches[s.name] = { hex: s.hex, linkedColor: s.linkedColor }; });
                families = null;
                apply();
                if (typeof paintColorLayer === 'function') paintColorLayer();
            }).catch(function () {});
        }
        function ensureFamilies() {
            if (families) return families;
            var sw = swatchMap();
            if (!sw || !Object.keys(sw).length) { fetchOwn(); return null; }
            var SW = sw;
            var aLCH = {};
            ANCHORS.forEach(function (a) {
                var s = SW[a];
                if (s && s.linkedColor) aLCH[a] = parseLCH(s.linkedColor);
            });
            families = {};
            ANCHORS.forEach(function (a) { families[a] = []; });
            // Day 00553: ownership before proximity. After the monochrome reset many anchors
            // hold the SAME grey (cycle.moon = page.accent = #A7A7A7), so "nearest anchor" handed
            // every tie to the first one and left the rest with empty families — dead wand keys.
            // An anchor owns its own swatch (dash or dot name) and a chamber anchor (mylar-<c>)
            // owns its chamber palette (chamber.<c>-rim/glass/core); only the rest go by nearness.
            // Each CSS variable is assigned once, so no two families fight over one.
            var dashed = function (n) { return n.replace(/\./g, '-'); };
            var anchorByVar = {};
            ANCHORS.forEach(function (a) { anchorByVar[dashed(a)] = a; });
            var ownerOf = function (n) {
                var d = dashed(n);
                if (anchorByVar[d]) return anchorByVar[d];
                var m = /^chamber-([a-z]+)-(rim|glass|core)$/.exec(d);
                if (m && anchorByVar['mylar-' + m[1]]) return anchorByVar['mylar-' + m[1]];
                return null;
            };
            var seenVar = {};
            Object.keys(SW).forEach(function (n) {
                var s = SW[n];
                if (!s.linkedColor) return;
                var l = parseLCH(s.linkedColor);
                if (!l) return;
                var vk = dashed(n);
                if (seenVar[vk]) return;
                var own = ownerOf(n);
                if (own) { seenVar[vk] = 1; families[own].push({ name: n, lch: l }); return; }
            });
            Object.keys(SW).forEach(function (n) {
                var s = SW[n];
                if (!s.linkedColor) return;
                var l = parseLCH(s.linkedColor);
                if (!l) return;
                var vk = dashed(n);
                if (seenVar[vk]) return;
                seenVar[vk] = 1;
                var best = null, bd = 1e9;
                ANCHORS.forEach(function (a) {
                    if (!aLCH[a]) return;
                    var dh = Math.abs((((l.H - aLCH[a].H) % 360) + 540) % 360 - 180);
                    var d = dh + Math.abs(l.L - aLCH[a].L) * 0.5;
                    if (d < bd) { bd = d; best = a; }
                });
                if (best) families[best].push({ name: n, lch: l });
            });
            fetchColors();
            (colorNames || []).forEach(function (n) {
                var l = parseLCH(n);
                if (!l) return;
                var best = null, bd = 1e9;
                ANCHORS.forEach(function (a) {
                    if (!aLCH[a]) return;
                    var dh = Math.abs((((l.H - aLCH[a].H) % 360) + 540) % 360 - 180);
                    var d = dh + Math.abs(l.L - aLCH[a].L) * 0.5;
                    if (d < bd) { bd = d; best = a; }
                });
                if (best) families[best].push({ name: n, lch: l, color: true });
            });
            return families;
        }
        function varNames(n, isColor) { return isColor ? ['--color-' + n] : ['--swatch-' + n.replace(/\./g, '-'), '--palette-' + n]; }
        function cssFor(lch, o) {
            var L = Math.max(0, Math.min(100, lch.L + (o.dL || 0)));
            var C = Math.max(0, lch.C + (o.dC || 0));
            var H = (((lch.H + (o.dH || 0)) % 360) + 360) % 360;
            return 'oklch(' + L.toFixed(2) + '% ' + C.toFixed(3) + ' ' + H.toFixed(1) + ')';
        }
        // Day 00553: an override may target an anchor (as before), a palette ('pal:<name>') or one
        // swatch; deltas stack (palette + swatch add). Every swatch var gets base + Σ deltas.
        var appliedVars = {};
        function targetFamily(t, fams) {
            if (fams[t]) return fams[t];
            var sw = swatchMap() || {};
            var names = t.indexOf('pal:') === 0 ? ((window.RB2_PALETTES || {})[t.slice(4)] || []) : [t];
            return names.map(function (n) { var e = sw[n]; var l = e && parseLCH(e.linkedColor); return l ? { name: n, lch: l } : null; }).filter(Boolean);
        }
        function apply() {
            var fams = ensureFamilies();
            if (!fams) return false;
            setTimeout(function () { document.dispatchEvent(new CustomEvent('hx-color-changed')); }, 0);
            var root = document.documentElement, want = {};
            Object.keys(overrides).forEach(function (t) {
                var o = overrides[t]; if (!o) return;
                // Colors used by value (var(--color-<lch>)) can't be re-pointed, so a
                // save can't move them — preview only what a save will keep.
                targetFamily(t, fams).filter(function (sw) { return !sw.color; }).forEach(function (sw) {
                    varNames(sw.name, sw.color).forEach(function (v) {
                        var w = want[v] || (want[v] = { lch: sw.lch, dL: 0, dC: 0, dH: 0 });
                        w.dL += o.dL || 0; w.dC += o.dC || 0; w.dH += o.dH || 0;
                    });
                });
            });
            Object.keys(appliedVars).forEach(function (v) { if (!want[v] && !committed[v]) root.style.removeProperty(v); });
            appliedVars = {};
            Object.keys(committed).forEach(function (v) { if (!want[v]) { root.style.setProperty(v, committed[v]); appliedVars[v] = 1; } });
            Object.keys(want).forEach(function (v) { var w = want[v]; root.style.setProperty(v, cssFor(w.lch, w)); appliedVars[v] = 1; });
            return true;
        }
        function persist() {}
        // The Color name for a value — same canon as Portal (L %·2, C·3, H°·1).
        function colorName(L, C, H) {
            var li = Math.round(Math.max(0, Math.min(100, L)) * 100), ci = Math.round(Math.max(0, C) * 1000);
            var hi = Math.round((((H % 360) + 360) % 360) * 10) % 3600;
            var pad = function (n, w) { n = String(n); while (n.length < w) n = '0' + n; return n; };
            return pad(Math.floor(li / 100), 3) + '_' + pad(li % 100, 2) + '-' + Math.floor(ci / 1000) + '_' + pad(ci % 1000, 3) + '-' + pad(Math.floor(hi / 10), 3) + '_' + (hi % 10);
        }
        // What a save of target t would write: one {name, L, C, H} per swatch the preview moved.
        function pendingPairs(t) {
            var o = overrides[t], fams = ensureFamilies();
            if (!o || !fams) return [];
            return targetFamily(t, fams).filter(function (sw) { return !sw.color; }).map(function (sw) {
                return { name: sw.name,
                    L: +Math.max(0, Math.min(100, sw.lch.L + (o.dL || 0))).toFixed(2),
                    C: +Math.max(0, sw.lch.C + (o.dC || 0)).toFixed(3),
                    H: +((((sw.lch.H + (o.dH || 0)) % 360) + 360) % 360).toFixed(1) };
            });
        }
        // Portal now holds these values: they become the base, the pending nudge clears.
        function saved(t, pairs) {
            var sw = swatchMap() || {};
            pairs.forEach(function (p) {
                var nm = colorName(p.L, p.C, p.H), css = 'oklch(' + p.L.toFixed(2) + '% ' + p.C.toFixed(3) + ' ' + p.H.toFixed(1) + ')';
                if (sw[p.name]) { sw[p.name].linkedColor = nm; sw[p.name].hex = css; }
                if (window.PALETTE && PALETTE.swatches && PALETTE.swatches[p.name]) { PALETTE.swatches[p.name].color = nm; PALETTE.swatches[p.name].linkedColor = nm; }
                varNames(p.name, false).forEach(function (v) { committed[v] = css; });
            });
            delete overrides[t];
            families = null;
            apply();
        }
        function nudge(a, ch, dir) {
            var o = overrides[a] = overrides[a] || { dL: 0, dC: 0, dH: 0 };
            if (ch === 'L') o.dL = +(((o.dL || 0) + dir * 2).toFixed(2));
            if (ch === 'C') o.dC = +(((o.dC || 0) + dir * 0.02).toFixed(3));
            if (ch === 'H') o.dH = ((o.dH || 0) + dir * 15) % 360;
            persist(); apply();
        }
        function resetChan(a, ch) {
            var o = overrides[a];
            if (!o) return;
            if (ch === 'L') o.dL = 0; if (ch === 'C') o.dC = 0; if (ch === 'H') o.dH = 0;
            if (!o.dL && !o.dC && !o.dH) delete overrides[a];
            persist(); apply();
        }
        function resetAnchor(a) { delete overrides[a]; persist(); apply(); }
        function currentCss(name) {
            var sw = swatchMap();
            var s = sw && sw[name];
            if (!s) return '';
            var fams = ensureFamilies();
            if (fams) {
                for (var a in fams) {
                    if (overrides[a]) {
                        for (var i = 0; i < fams[a].length; i++) {
                            if (fams[a][i].name === name) return cssFor(fams[a][i].lch, overrides[a]);
                        }
                    }
                }
            }
            return s.hex;
        }
        function delta(a) { return overrides[a] || { dL: 0, dC: 0, dH: 0 }; }
        // The color this anchor WOULD become if the given knob key were
        // pressed (dir -1/+1) — or its current color (dir 0).
        function wouldBe(a, ch, dir) {
            var sw = swatchMap();
            // a palette target previews through its middle member (Day 00553)
            var pm = a.indexOf('pal:') === 0 ? ((window.RB2_PALETTES || {})[a.slice(4)] || []) : null;
            var s = sw && sw[pm ? pm[Math.floor(pm.length / 2)] : a];
            if (!s || !s.linkedColor) return '';
            var lch = parseLCH(s.linkedColor);
            if (!lch) return '';
            var o = overrides[a] || { dL: 0, dC: 0, dH: 0 };
            var p = { dL: o.dL || 0, dC: o.dC || 0, dH: o.dH || 0 };
            if (ch === 'L') p.dL += dir * 2;
            if (ch === 'C') p.dC += dir * 0.02;
            if (ch === 'H') p.dH += dir * 15;
            if (dir === 0 && !o.dL && !o.dC && !o.dH) return s.hex;
            return cssFor(lch, p);
        }
        // Boot-apply once the palette chip has loaded its swatches.
        var tries = 0;
        (function boot() {
            if (apply()) return;
            if (tries++ < 60) setTimeout(boot, 300);
        })();
        return { ANCHORS: ANCHORS, apply: apply, nudge: nudge, resetChan: resetChan,
                 pendingPairs: pendingPairs, saved: saved, colorName: colorName,
                 resetAnchor: resetAnchor, families: ensureFamilies, delta: delta,
                 currentCss: currentCss, wouldBe: wouldBe };
    })();
    var colorSel = null;   // the swatch (or 'pal:<palette>') the LCH wand edits; null = none picked

    var WANDS = {
        // Move — outward phosphor arrows from origin.
        move: [
            ph('arrow-up-left'),   ph('arrow-up'),     ph('arrow-up-right'),
            ph('arrow-left'),      ph('dot-outline'),  ph('arrow-right'),
            ph('arrow-down-left'), ph('arrow-down'),   ph('arrow-down-right')
        ],
        // Charge — elemental triangles + circles (center = charge ▲).
        // Elemental — one alphabet, read three ways (the set says which):
        //   ▼ △ ▲ = −1 · 0 · +1 (earth · air · fire); ○ stateless; ◌ ● ◆ ◉ ✦ marks.
        elemental: [
            tri('down','fill'),   tri('up'),          tri('up','fill'),
            '◌',                  circ(),             circ('fill'),
            '◆',                  '◉',                '✦'
        ],
        // Coords — 2-triangle coordinate glyphs, one per cell position.
        coords: [
            coord(0,0), coord(1,0), coord(2,0),
            coord(0,1), coord(1,1), coord(2,1),
            coord(0,2), coord(1,2), coord(2,2)
        ],
        // Transport — DAW playback row.
        transport: [
            ph('rewind'),  ph('skip-back'),               ph('skip-forward'),
            ph('stop'),    ph('play'),                    ph('pause'),
            ph('record'),  ph('arrow-counter-clockwise'), ph('fast-forward')
        ],
        // Spectraglyph wand — seek + magnify + globe (controls the
        // spectraglyph feed: scrub, zoom, world).
        spectraglyph: [
            ph('skip-back'),        ph('crosshair'),              ph('skip-forward'),
            ph('magnifying-glass'), ph('magnifying-glass'),       ph('magnifying-glass-plus'),
            '',                     ph('globe-hemisphere-east'),  ''
        ],
        // Subu wand — the planetary cycles, same symbols the being page's
        // cycle-daw timeline uses: Sun · Moon · Mercury / Venus · Earth ·
        // Mars / Jupiter · Saturn · Uranus.
        subu: [
            dawSym('☉'), dawSym('☽'), dawSym('☿'),
            dawSym('♀'), dawSym('♁'), dawSym('♂'),
            dawSym('♃'), dawSym('♄'), dawSym('⛢')
        ],
        // Portal glyphs — command prefix symbols + elemental marks
        sym_portal: [
            '△', '◆', '○',
            '▲', '●', '◉',
            '▼', '◌', '✦'
        ],
        // Astronomical — the Sacred Day planetary symbols
        sym_astro: [
            '☽', '☿', '♀',
            '♂', '☉', '♃',
            '♄', '⊕', '⛢'
        ],
        // Text — typographic symbols for composition
        sym_text: [
            '«', '»', '…',
            '—', '“', '”',
            '‘', '’', '‽'
        ],
    };
    // Paired wands are two hands of one instrument — summoning either
    // surfaces its counterpart. SELECT without ADJUST is a pointer with
    // no pen; ADJUST without SELECT is a pen with no subject.
    var WAND_PAIRS = { colorsel: 'coloradj', colorsel2: 'coloradj', colorsel3: 'coloradj',
                       coloradj: 'colorsel', camera: 'world3d', world3d: 'camera' };
    // Compose a full 36-cell layer from three wand names. Number row is
    // always digits; the three wands fill cols 0-2 | 3-5 | 6-8.
    // Pairing rule: if a composed layer carries one half of a pair, the
    // counterpart takes the OPPOSITE flank (center is never displaced).
    function composeWands(left, center, right) {
        var names = [left, center, right];
        for (var pi = 0; pi < 3; pi++) {
            var mate = WAND_PAIRS[names[pi]];
            if (mate && names.indexOf(mate) === -1) {
                // A family sibling that pairs WITH this wand already serves
                // as its counterpart (colorsel2/3 satisfy coloradj — don't
                // stomp the chamber wand back to colorsel).
                var served = names.some(function (n, ni) {
                    return ni !== pi && WAND_PAIRS[n] === names[pi];
                });
                if (!served) names[pi === 0 ? 2 : 0] = mate;
            }
        }
        left = names[0]; center = names[1]; right = names[2];
        var w = [WANDS[left] || [], WANDS[center] || [], WANDS[right] || []];
        var out = [];
        for (var i = 0; i < 9; i++) out.push(KEY_ROWS[0][i]);
        for (var r = 0; r < 3; r++) {
            for (var c = 0; c < 9; c++) {
                var wand = Math.floor(c / 3);
                out.push(w[wand][r * 3 + (c % 3)] || '');
            }
        }
        return out;
    }

    // In Mylar the keyboard's CENTER wand follows the active subject — the
    // keys always control what the Mylar is showing. Transport flanks it.
    // Color layer wands — SELECT (anchors) | PREVIEW (family) | ADJUST (LCH)
    WANDS.colorsel = [
        '<span class="rb2-ck" data-ca="page.bg">bg</span>', '<span class="rb2-ck" data-ca="page.accent">accent</span>', '<span class="rb2-ck" data-ca="page.link">link</span>',
        '<span class="rb2-ck" data-ca="things.ring">ring</span>', '<span class="rb2-ck" data-ca="things.rune">rune</span>', '<span class="rb2-ck" data-ca="ache.system">ache</span>',
        '<span class="rb2-ck" data-ca="page.text">text</span>', '<span class="rb2-ck" data-ca="page.border">border</span>', '<span class="rb2-ck" data-ca="terminal-cursor">cursor</span>'
    ];
    // Second targeting wand — anchors 10-18, chosen Day 398 by real usage:
    // gaps (the spiral's own color), feed body, and the fire accent.
    WANDS.colorsel2 = [
        '<span class="rb2-ck" data-ca="page.surface">surf</span>', '<span class="rb2-ck" data-ca="things.being">being</span>', '<span class="rb2-ck" data-ca="feed.heart">heart</span>',
        '<span class="rb2-ck" data-ca="subu.today">today</span>', '<span class="rb2-ck" data-ca="cycle.moon">moon</span>', '<span class="rb2-ck" data-ca="hexcube.air">air</span>',
        '<span class="rb2-ck" data-ca="things.gap">gaps</span>', '<span class="rb2-ck" data-ca="feed.body">feed</span>', '<span class="rb2-ck" data-ca="rb-fire">fire</span>'
    ];
    // Chamber wand — per-chamber mesh anchors (fullscreen totem colors).
    WANDS.colorsel3 = [
        '<span class="rb2-ck" data-ca="mylar-portal">portal</span>', '<span class="rb2-ck" data-ca="mylar-subuglass">subu</span>', '<span class="rb2-ck" data-ca="mylar-pulse">pulse</span>',
        '<span class="rb2-ck" data-ca="mylar-hexcube">cube</span>', '<span class="rb2-ck" data-ca="mylar-grimoire">grim</span>', '<span class="rb2-ck" data-ca="mylar-slab">slab</span>',
        '<span class="rb2-ck" data-ca="mylar-forge">forge</span>', '<span class="rb2-ck" data-ca="mylar-spiral">spiral</span>', '<span class="rb2-ck" data-ca="mylar-cycles">cycles</span>'
    ];
    // state/ache (Day 401) have no free cell in this 3x3 grid (9 slots, now
    // full) — reachable via the mylar view's own subject dot-picker instead
    // (MYLAR_SUBJECTS below), not the keyboard wand. A true 4th targeting
    // wand to hold them would need its own base-offset wiring through the
    // click dispatcher, WAND_PAIRS, and COLOR_FACES — deferred, not done here.

    WANDS.colorpreview = ['', '', '', '', '', '', '', '', ''];
    WANDS.coloradj = [
        'L\u2212', '<span class="rb2-ck-val" data-cv="L"></span>', 'L+',
        'C\u2212', '<span class="rb2-ck-val" data-cv="C"></span>', 'C+',
        'H\u2212', '<span class="rb2-ck-val" data-cv="H"></span>', 'H+'
    ];

    // Scene layer wands — CAMERA (view) | subject | WORLD (verbs)
    // CAMERA = pure movement. WORLD = the dots/pills as keys — lenses,
    // chamber walk, fullscreen: everything that moves you BETWEEN views.
    WANDS.camera = [
        '\u27f2', '<span class="rb2-ck-tri">\u25b2</span>', '\u27f3',
        '<i class="ph ph-magnifying-glass-minus"></i>', '<i class="ph ph-arrows-in"></i>', '<i class="ph ph-magnifying-glass-plus"></i>',
        '', '<span class="rb2-ck-tri">\u25bc</span>', ''
    ];
    // WORLD is pure verbs now: subject walk, fullscreen, dice verbs.
    // The lenses moved onto their own PILL wand (see WANDS.pill below,
    // defined next to VIEW_GLYPHS so keys and pill share one glyph set).
    WANDS.world3d = [
        '<i class="ph ph-caret-left"></i>', '<i class="ph ph-crosshair-simple"></i>', '<i class="ph ph-caret-right"></i>',
        '', '<span class="rb2-ck">fs</span>', '',
        '<span class="rb2-ck">enter</span>', '<span class="rb2-ck">roll</span>', '<span class="rb2-ck">smash</span>'
    ];

    var SUBJECT_WAND = {
        portal:     'spectraglyph',
        subuglass:  'subu',
        pulse:      'subu',
        hexcube:    'coords',
        grimoire:   'move',
        slab:       'transport',
        forge:      'elemental',
        spiral:     'elemental'
    };
    // The wands in your hands stay (Day 00559, one rule for every path): a chosen set/pip, or a
    // control layer (scene/color) — Mylar doesn't swap the center wand for the subject's.
    function wandsHeld() { return wandPrefPinned || currentLayer === 'scene' || currentLayer === 'color'; }
    function applyMylarWand(animate) {
        var center = SUBJECT_WAND[currentSubject] || 'spectraglyph';
        LAYERS._mylar = composeWands('transport', center, 'transport');
        LAYER_WAND_MAP._mylar = ['transport', center, 'transport'];
        applyLayer('_mylar', animate);
    }

    // A composed glyphset arranges three faces (left|center|right). With
    // 2–5 physical wands: flanks always carry the left/right faces (the
    // paired main sets — camera|world, select|adjust); the first middle is
    // the center face.
    function wandFacePos(wandIdx) {
        if (wandIdx <= 0) return 0;
        if (wandIdx >= rb2WandCount - 1) return 2;
        return 1;
    }

    // Extra middles (4th/5th wand) pull from this pool instead of repeating
    // a face — no wand appears twice on the board.
    var EXTRA_FACES = ['transport', 'sym_astro', 'sym_portal', 'subu', 'move'];
    // ── Wand sets (Day 00553) ─────────────────────────────────────────────────────────────
    // A set = the wands one system needs (color, scene, DAW…), a `wand-set` Thing; the charge
    // wand lists the sets and a tap enters one. Things first, the built-in layers as fallback.
    var SETS = [];
    var SET_FALLBACK = ['scene', 'color', 'wands', 'daw', 'subu', 'symbols', 'keyboard'];
    function setTitle(n) { return { wands: 'wands', daw: 'DAW', subu: 'subu', scene: 'scene', color: 'color', symbols: 'symbols', keyboard: 'keys' }[n] || n; }
    // A set entry may carry a reading — "elemental:hexcube" — the same wand
    // read a different way in that set. SET_ROLES[set][wand] = reading.
    var SET_ROLES = {};
    var WAND_DEFAULT_ROLE = {};   // elemental with no reading types its glyph
    function rebuildSetLayers() {
        SETS.forEach(function (st) {
            if (st.wands && st.wands.length === 3) {
                var names = [], roles = {};
                st.wands.forEach(function (w) {
                    var p = String(w).split(':');
                    names.push(p[0]);
                    if (p[1]) roles[p[0]] = p[1];
                });
                SET_ROLES[st.name] = roles;
                LAYER_WAND_MAP[st.name] = names;
                LAYERS[st.name] = composeWands(names[0], names[1], names[2]);
            }
        });
    }
    // How column wandIdx's wand reads right now (null = it has one meaning).
    // What a wand is called on hover — its code name is an implementation
    // detail ("pill" = the view pill as keys, Day 00562).
    var WAND_DISPLAY = { pill: 'views', world3d: 'world', sym_astro: 'astro', sym_portal: 'portal glyphs',
                         sym_text: 'text glyphs', colorsel: 'colors', colorsel2: 'colors', colorsel3: 'colors',
                         coloradj: 'color adjust', colorpreview: 'color preview', colorchain: 'color chain' };
    function wandRole(wandIdx) {
        var nm = wandNameAt(wandIdx), lay = wandLayers[wandIdx] || currentLayer;
        if (!nm) return null;
        var r = SET_ROLES[lay] && SET_ROLES[lay][nm];
        return r || WAND_DEFAULT_ROLE[nm] || null;
    }
    function renderChargeWand() {
        var face = [];
        for (var k = 0; k < 9; k++) {
            var st = SETS[k];
            face.push(st ? '<span class="rb2-set" data-set="' + st.name + '">' + escapeHtml(st.title) + '</span>' : '');
        }
        face.__nav = true;
        WANDS.charge = face;
    }
    function loadWandSets() {
        SETS = SET_FALLBACK.map(function (n, k) { return { name: n, title: setTitle(n), wands: LAYER_WAND_MAP[n] || null, order: k }; });
        renderChargeWand();
        fetch('/api/things?sapphire=wand-set&limit=50').then(function (r) { return r.ok ? r.json() : null; }).then(function (d) {
            var things = (d && d.things) || [];
            if (!things.length) return;
            SETS = things.map(function (t) {
                var g = t.gem_values || {}, mk = g.ruby || {}, nm = String(g.morganite || g.onyx || '').replace(/^set-/, '');
                return { name: nm, title: (g.turquoise && g.turquoise.title) || (g.pearl && g.pearl.title) || setTitle(nm), wands: mk.wands || null, subject: mk.subject || null, order: mk.order || 99 };
            }).filter(function (x) { return x.name; }).sort(function (a, b) { return a.order - b.order; });
            rebuildSetLayers(); renderChargeWand();
            if (document.getElementById('rb2')) { applyLayer(currentLayer, false); document.dispatchEvent(new CustomEvent('rb2-layer-changed')); }
        }).catch(function () {});
    }
    function enterSetAt(idx) {
        var st = SETS[idx]; if (!st) return;
        columnFace = [];
        var goSubj = st.subject || DOT_LINKS[st.name];
        if (goSubj && goSubj !== currentSubject && typeof setSubject === 'function') {
            setSubject(goSubj);
            updateRb2Bar();
            if (barFx) barFx.announce(goSubj.toUpperCase(), SUBJECT_DOT_COLORS[goSubj] || swatch('terminal-cursor'));
        }
        currentLayer = st.name;
        applyLayer(st.name, true);
        if (st.name === 'color') { renderColorWands(); applyLayer('color', false); setTimeout(paintColorLayer, 0); }
        document.dispatchEvent(new CustomEvent('rb2-layer-changed'));
        saveWandPref();
        logEvent('charge → set ' + st.name);
    }
    // ── Elemental: one alphabet, two readings ───────────────────────────────
    //   (none)  — the glyph goes into the composer (type it; there is no prefix mode)
    //   hexcube — the current level's value: ▼ −1 · △ 0 · ▲ +1; ○ ascends
    var ELEM_CHARS = ['▼', '△', '▲', '◌', '○', '●', '◆', '◉', '✦'];
    // Typing a glyph opens the input line if it isn't showing.
    function typeGlyph(ch) {
        if (!ch) return;
        var composer = document.querySelector('#rb2 .rb2-composer');
        function put() {
            var c = document.querySelector('#rb2 .rb2-composer');
            if (!c) return;
            c.focus();
            document.execCommand('insertText', false, ch);
        }
        if (composer && composer.offsetParent) { put(); return; }
        transitionTo('expanded');
        setTimeout(put, 520);
    }
    function hcEnsure() { if (!hexcubeNav) { hexcubeNav = { hc_state: 0, hc_pos: { x: 0, y: 0 }, path: [] }; hcRefreshCells(); } }
    // The state you TRAVEL in (▼ sealed, △ active, ▲ potential) — the canon's
    // journey state. It doesn't rewrite where you stand: the next level opens
    // in it (the drill wand lists that layer), and a drill records it.
    // Defaults to the state of the level you're on.
    function hcLevelState() {
        if (!hexcubeNav) return 0;
        if (hexcubeNav.mode != null) return hexcubeNav.mode;
        var p = hexcubeNav.path;
        return p.length ? p[p.length - 1].state : (hexcubeNav.atArray ? 0 : hexcubeNav.hc_state);
    }
    function hcSetState(v) {
        hcEnsure();
        hexcubeNav.mode = v;
        hcRerender();
    }
    function elementalKey(role, cell) {
        if (role === 'hexcube') {
            if (cell <= 2) hcSetState(cell - 1);
            else if (cell === 4) { hcEnsure(); hcGoBack(); }
        } else {
            typeGlyph(ELEM_CHARS[cell]);
        }
        paintElemental();
    }
    // Outline the key holding the current value — the reading made visible.
    function paintElemental() {
        var rb = document.getElementById('rb2');
        if (!rb) return;
        var rows = rb.querySelectorAll('.rb2-pane-morganite .rb2-row');
        for (var w = 0; w < rb2WandCount; w++) {
            var role = wandNameAt(w) === 'elemental' ? wandRole(w) : null;
            var on = role === 'hexcube' ? hcLevelState() + 1 : -1;
            for (var r = 0; r < 3 && r < rows.length; r++) {
                var ks = rows[r].querySelectorAll('.rb2-key:not(.mod)');
                for (var c = 0; c < 3; c++) {
                    var k = ks[w * 3 + c];
                    if (!k || k.dataset.elemPaint === undefined && !role) continue;
                    var hit = role && (r * 3 + c) === on;
                    k.style.outline = hit ? '1px solid var(--pip-color, currentColor)' : '';
                    k.style.outlineOffset = hit ? '-3px' : '';
                    if (role) k.dataset.elemPaint = '1'; else delete k.dataset.elemPaint;
                }
            }
        }
    }
    document.addEventListener('rb2-layer-changed', function () { setTimeout(paintElemental, 0); });
    // ── The color set: palettes | swatches | L/C/H ─────────────────────────────────────────
    window.RB2_PALETTES = {};
    // ── Wand chains (Day 00556) ──────────────────────────────────────────────────────────
    // A wand is any Thing whose members are its keys. A column shows one wand; tapping a key
    // that is itself a wand opens it (a wand of wands opens straight into its first child —
    // the pip walks the rest). The pip cycles the shown wand's SIBLINGS, then the face you
    // came from (to back out and choose again), then charge, then round again. A wand with
    // more than nine keys is pages of nine, and the pip walks its pages first — every key
    // always holds a key, none is spent on paging. A provider describes the Things:
    //   root() → id · keysOf(id) → [id|null] (null = an empty cell) · isWand(id) →
    //   keyHtml(id) → html · leaf(id) when a non-wand key is tapped.
    function WandChain(p) {
        var c = { trail: [], skip: [], parked: null, atCharge: false, page: 0 };
        function kids(w) { return (w && p.keysOf(w)) || []; }
        function wandsOf(w) { return kids(w).filter(function (k) { return k && p.isWand(k); }); }
        function allWands(w) { var k = kids(w).filter(Boolean); return k.length > 0 && k.every(p.isWand); }
        function parentIdx() { for (var j = c.trail.length - 2; j >= 0; j--) if (!c.skip[j]) return j; return -1; }
        c.reset = function () { c.trail = [p.root()]; c.skip = [false]; c.parked = null; c.atCharge = false; c.page = 0; };
        c.shown = function () { return c.trail[c.trail.length - 1] || null; };
        c.open = function (w) {
            c.parked = null; c.atCharge = false; c.page = 0;
            c.trail.push(w); c.skip.push(false);
            if (allWands(w)) { c.skip[c.skip.length - 1] = true; c.trail.push(wandsOf(w)[0]); c.skip.push(false); }
        };
        function restore(first) {
            c.trail = c.parked.trail.slice(); c.skip = c.parked.skip.slice();
            if (first) c.trail[c.trail.length - 1] = first;
            c.parked = null; c.page = 0;
        }
        // → 'charge' when the column should show the charge wand, else null.
        c.pip = function () {
            // More pages of the shown wand come first.
            if (!c.parked && !c.atCharge && c.page + 1 < c.pages()) { c.page++; return null; }
            var base = c.parked || c;
            var sibs = base.trail.length >= 2 ? wandsOf(base.trail[base.trail.length - 2]) : [];
            if (c.atCharge) { c.atCharge = false; if (c.parked) restore(sibs[0]); return null; }
            if (c.parked || base.trail.length < 2) { c.atCharge = true; return 'charge'; }
            var i = sibs.indexOf(c.shown());
            if (i >= 0 && i < sibs.length - 1) { c.trail[c.trail.length - 1] = sibs[i + 1]; c.page = 0; return null; }
            var j = parentIdx();
            if (j < 0) { c.atCharge = true; return 'charge'; }
            c.parked = { trail: c.trail.slice(), skip: c.skip.slice() };
            c.trail = c.trail.slice(0, j + 1); c.skip = c.skip.slice(0, j + 1); c.page = 0;
            return null;
        };
        c.pages = function () { return Math.max(1, Math.ceil(kids(c.shown()).length / 9)); };
        c.keys = function () {
            var all = kids(c.shown());
            c.page = c.page % c.pages();
            return { list: all.slice(c.page * 9, c.page * 9 + 9) };
        };
        c.face = function () {
            var k = c.keys(), out = [];
            for (var n = 0; n < 9; n++) out.push(k.list[n] ? p.keyHtml(k.list[n]) : '');
            return out;
        };
        // A tap on cell n of the shown face → 'open' | 'leaf' | null.
        c.tap = function (n) {
            var k = c.keys();
            var id = k.list[n];
            if (!id) return null;
            if (p.isWand(id)) { c.open(id); return 'open'; }
            p.leaf(id);
            return 'leaf';
        };
        c.state = function () { return { trail: c.trail, skip: c.skip }; };
        // The full path you're on — including where you came from while backed out.
        c.path = function () { return (c.parked || c).trail; };
        c.load = function (st) {
            if (!st || !Array.isArray(st.trail) || !st.trail.length || st.trail[0] !== p.root()) return false;
            for (var n = 1; n < st.trail.length; n++) if (kids(st.trail[n - 1]).indexOf(st.trail[n]) < 0) return false;
            c.trail = st.trail.slice(); c.skip = (st.skip || []).slice(0, c.trail.length);
            while (c.skip.length < c.trail.length) c.skip.push(false);
            c.parked = null; c.atCharge = false; c.page = 0;
            return true;
        };
        c.reset();
        return c;
    }

    // ── Colors as a wand chain: groups (in their hexcube cells) → palettes → swatches ──────
    // A group is a wand of palettes, a palette a wand of swatches, a swatch a key. Tapping a
    // group opens its first palette (the pip walks the rest, then back to the groups). Keys
    // show color — names are tooltips; ◆ marks an anchor (a nudge moves its family). Tapping
    // a swatch brings up the LCH wand; tapping it again edits the whole palette.
    var GROUP_AT = [], GROUP_PALS = {}, PAL_SW = {}, colorsLoaded = false, savedChain = null;
    var PAL_SKIP = { 'world-spheres': 1, 'world-categories': 1, 'scale-tiers': 1, 'timepiece-palette': 1 };
    function swVar(n) { return 'var(--swatch-' + String(n).replace(/\./g, '-') + ')'; }
    function escAttr(t) { return String(t).replace(/&/g, '&amp;').replace(/"/g, '&quot;').replace(/</g, '&lt;'); }
    function stripe(names) {
        return '<span class="rb2-cstripe">' + names.slice(0, 9).map(function (n) { return '<i style="background:' + swVar(n) + '"></i>'; }).join('') + '</span>';
    }
    function colorAnchorSize(n) {
        var fams = HXColor.families() || {};
        if (HXColor.ANCHORS.indexOf(n) < 0) return 0;
        return (fams[n] || []).filter(function (x) { return !x.color; }).length || 1;
    }
    var colorChain = WandChain({
        root: function () { return 'colors'; },
        keysOf: function (id) {
            if (id === 'colors') { var g = []; for (var k = 0; k < 9; k++) g.push(GROUP_AT[k] ? 'grp:' + GROUP_AT[k] : null); return g; }
            if (id.indexOf('grp:') === 0) return (GROUP_PALS[id.slice(4)] || []).map(function (x) { return 'pal:' + x; });
            if (id.indexOf('pal:') === 0) return (PAL_SW[id.slice(4)] || []).map(function (x) { return 'sw:' + x; });
            return [];
        },
        isWand: function (id) { return id === 'colors' || id.indexOf('grp:') === 0 || id.indexOf('pal:') === 0; },
        keyHtml: function (id) {
            var nm = id.slice(id.indexOf(':') + 1);
            if (id.indexOf('grp:') === 0) return '<span class="rb2-ck rb2-cgroup" data-ca="' + escAttr(id) + '" title="' + escAttr(nm) + '">' +
                stripe((GROUP_PALS[nm] || []).map(function (p) { return (PAL_SW[p] || [])[0]; }).filter(Boolean)) + '</span>';
            if (id.indexOf('pal:') === 0) return '<span class="rb2-ck rb2-cpal" data-ca="' + escAttr(id) + '" title="' + escAttr(nm) + '">' + stripe(PAL_SW[nm] || []) + '</span>';
            var an = colorAnchorSize(nm);
            return '<span class="rb2-ck rb2-cswatch" data-ca="' + escAttr(id) + '" title="' + escAttr(nm) +
                (an ? ' — anchor: a nudge moves ' + an + ' swatch' + (an > 1 ? 'es' : '') : '') + ' · tap again for the whole palette' +
                '" style="background:' + swVar(nm) + '">' + (an ? '◆' : '') + '</span>';
        },
        leaf: function (id) {
            var nm = id.slice(3), pal = colorChain.shown();
            var next = (colorSel === nm && pal && pal.indexOf('pal:') === 0) ? pal : nm;
            if (next !== colorSel) { commitColorEdit(); colorSel = next; }
        }
    });
    function shownPalette() { var s = colorChain.shown(); return s && s.indexOf('pal:') === 0 ? s.slice(4) : null; }
    function loadPalettes() {
        fetch('/api/things?sapphire=palette&limit=100').then(function (r) { return r.ok ? r.json() : null; }).then(function (d) {
            var fams = [], leaves = {};
            ((d && d.things) || []).forEach(function (t) {
                var g = t.gem_values || {}, nm = g.morganite || g.onyx, mk = g.ruby || {};
                if (!nm || PAL_SKIP[nm]) return;
                if (Array.isArray(mk.palettes)) fams.push({ name: nm, palettes: mk.palettes, hc: ((g.citrine || {}).hc) || '' });
                else if (Array.isArray(mk.swatches)) leaves[nm] = mk.swatches;
            });
            // A group's cell is its hexcube position (row by row, ▼ △ ▲ = −1 0 +1).
            var TRIT = { '▼': 0, '△': 1, '▲': 2 };
            function cellIdx(hc) { var sg = String(hc).split('/').pop() || ''; return (TRIT[sg.charAt(1)] || 0) * 3 + (TRIT[sg.charAt(0)] || 0); }
            GROUP_AT = []; GROUP_PALS = {};
            var spill = [];
            fams.forEach(function (f) {
                GROUP_PALS[f.name] = f.palettes.filter(function (p) { return leaves[p]; });
                var c = f.hc ? cellIdx(f.hc) : -1;
                if (c >= 0 && !GROUP_AT[c]) GROUP_AT[c] = f.name; else spill.push(f.name);
            });
            spill.forEach(function (n) { for (var k = 0; k < 9; k++) if (!GROUP_AT[k]) { GROUP_AT[k] = n; return; } });
            PAL_SW = leaves;
            window.RB2_PALETTES = leaves;
            colorsLoaded = true;
            if (!colorChain.load(savedChain)) colorChain.reset();
            var sp = shownPalette();
            if (colorSel && !(sp && (colorSel === 'pal:' + sp || (PAL_SW[sp] || []).indexOf(colorSel) >= 0))) colorSel = null;
            renderColorWands();
            if (currentLayer === 'color' && document.getElementById('rb2')) { applyLayer('color', false); setTimeout(paintColorLayer, 0); }
        }).catch(function () {});
    }
    function renderColorWands() { WANDS.colorchain = colorsLoaded ? colorChain.face() : ['', '', '', '', '', '', '', '', '']; }
    function colorRefresh() {
        saveWandPref();
        renderColorWands();
        for (var wi = 0; wi < rb2WandCount; wi++) applyWandLayer(wi, currentLayer);
        setTimeout(paintColorLayer, 0);
    }
    function colorChainKey(cell) {
        var before = colorChain.shown();
        var r = colorChain.tap(cell);
        if (!r) return;
        if (r === 'open' && colorChain.shown() !== before) { commitColorEdit(); colorSel = null; }
        colorRefresh();
        logEvent('color → ' + (colorSel || colorChain.shown()));
    }
    // The chain column's pip: siblings → the face you came from → charge → round again.
    function colorChainPip(wandIdx) {
        var before = colorChain.shown();
        var r = colorChain.pip();
        if (colorChain.shown() !== before || r === 'charge') { commitColorEdit(); colorSel = null; }
        columnFace[wandIdx] = r === 'charge' ? 'charge' : null;
        if (r === 'charge') renderChargeWand();
        colorRefresh();
        document.dispatchEvent(new CustomEvent('rb2-layer-changed'));
        logEvent('wand[' + wandIdx + '] → ' + (r || colorChain.shown()));
    }
    // Save what the LCH wand changed on the current target, if anything.
    function commitColorEdit() {
        var t = colorSel;
        if (!t) return;
        var pairs = HXColor.pendingPairs(t);
        var dl = HXColor.delta(t);
        if (!pairs.length || (!dl.dL && !dl.dC && !dl.dH)) return;
        var cmd = '▲ swatch set ' + pairs.map(function (p) { return p.name + '=' + p.L.toFixed(2) + ',' + p.C.toFixed(3) + ',' + p.H.toFixed(1); }).join(' ');
        hxRun(cmd).then(function (out) {
            var o = String(out == null ? '' : out).replace(/\x1b\[[0-9;]*m/g, '');
            if (o.indexOf('→') >= 0 && !/failed|privilege|No swatch/i.test(o)) {
                HXColor.saved(t, pairs);
                logEvent('colors saved · ' + pairs.length + ' swatch' + (pairs.length > 1 ? 'es' : ''));
                if (barFx) barFx.announce('SAVED', swatch('grey-11'));
                if (currentLayer === 'color') setTimeout(paintColorLayer, 0);
            } else {
                portalEcho('⚠️ Color not saved — ' + (o.trim() || 'no answer') + '\n(the change stays as a preview in this tab)');
                logEvent('colors NOT saved · ' + (o.trim() || 'no answer'));
                if (barFx) barFx.announce(/privilege|crown|authenticat|Traveler/i.test(o) ? 'LOG IN TO SAVE' : 'NOT SAVED', swatch('grey-11'));
            }
        }).catch(function (e) {
            portalEcho('⚠️ Color not saved — ' + (e && e.message ? e.message : 'Portal unreachable'));
            if (barFx) barFx.announce('NOT SAVED', swatch('grey-11'));
        });
    }
    // Leaving the color set (or the page) saves the edit in hand.
    var lastLayerForColor = null;
    document.addEventListener('rb2-layer-changed', function () {
        if (lastLayerForColor === 'color' && currentLayer !== 'color') commitColorEdit();
        lastLayerForColor = currentLayer;
    });
    window.addEventListener('pagehide', function () { commitColorEdit(); });
    setTimeout(function () { loadWandSets(); loadPalettes(); }, 0);

    var columnFace = [];
    var WAND_PREF_KEY = 'hx.rb2.wands';
    var wandPrefPinned = false;   // true once you've chosen wands — subjects stop swapping them
    function loadWandPref() {
        try {
            var p = JSON.parse(localStorage.getItem(WAND_PREF_KEY) || 'null');
            if (!p || typeof p.layer !== 'string' || !p.layer) return null;
            return { layer: p.layer, chain: p.chain && typeof p.chain === 'object' ? p.chain : null, sw: typeof p.sw === 'string' ? p.sw : null, faces: Array.isArray(p.faces) ? p.faces.map(function (f) { return typeof f === 'string' ? f : null; }) : [] };
        } catch (e) { return null; }
    }
    function saveWandPref() {
        if (!wandPrefPinned && typeof glyphCycleTimer !== 'undefined' && glyphCycleTimer) stopGlyphCycle();
        wandPrefPinned = true;
        try { localStorage.setItem(WAND_PREF_KEY, JSON.stringify({ layer: currentLayer, faces: columnFace, chain: colorChain.state(), sw: colorSel })); } catch (e) {}
    }   // Day 00553: a column's pip-chosen wand (set wands + charge)
    function wandFaceName(layerName, wandIdx) {
        if (columnFace[wandIdx]) return columnFace[wandIdx];
        if (layerName === 'color') {
            // Column 0 walks the color wand chain; the LCH wand joins once a swatch is picked.
            if (wandIdx === 0) return 'colorchain';
            if (wandIdx === 1 && colorSel) return 'coloradj';
            return 'colorpreview';
        }
        var map = LAYER_WAND_MAP[layerName];
        if (!map) return null;
        if (wandIdx <= 0) return map[0];
        if (wandIdx >= rb2WandCount - 1) return map[2];
        if (wandIdx === 1) return map[1];
        var extras = EXTRA_FACES.filter(function (n) { return map.indexOf(n) < 0; });
        return extras[wandIdx - 2] || map[1];
    }

    // Which wand face is actually under wand column `wandIdx` right now —
    // per-wand pips can put any wand on any column, so dispatch reads THIS,
    // never the global layer alone.
    function wandNameAt(wandIdx) {
        var lay = wandLayers[wandIdx] || currentLayer;
        return wandFaceName(lay, wandIdx);
    }

    // A key-Thing stores its glyph as a spec string ("ph:rewind",
    // "tri:up,fill", "circ:fill", "coord:0,0", "text:1"). Render it to the
    // same HTML the hardcoded wands produce — the renderer is the vessel,
    // the spec is the data.
    function renderGlyphSpec(spec) {
        if (!spec) return '';
        var i = spec.indexOf(':');
        if (i < 0) return escapeHtml(spec);
        var kind = spec.slice(0, i), arg = spec.slice(i + 1), p = arg.split(',');
        switch (kind) {
            case 'ph':    return ph(p[0]);
            case 'tri':   return tri(p[0], p[1]);
            case 'circ':  return circ(p[0]);
            case 'coord': return coord(parseInt(p[0], 10), parseInt(p[1], 10));
            case 'daw':   return dawSym(p[0]);
            case 'text':  return escapeHtml(arg);
            default:      return escapeHtml(arg);
        }
    }

    // Load a wand from its ring of 9 key-Things. Each key's onyx ends in
    // its position (wand-transport-0…8); pearl.title is the glyph spec.
    // On success, overwrites WANDS[localName] and recomposes affected
    // glyphsets. Falls back silently to the hardcoded face on any error.
    function loadWandRing(ringName, localName, onDone) {
        fetch('/api/things/rings/' + encodeURIComponent(ringName) + '/members?limit=20')
            .then(function (r) { return r.ok ? r.json() : null; })
            .then(function (j) {
                if (!j || !j.members || !j.members.length) { if (onDone) onDone(false); return; }
                var face = ['', '', '', '', '', '', '', '', ''];
                j.members.forEach(function (m) {
                    var pos = parseInt(String(m.name || '').replace(/^.*-/, ''), 10);
                    if (pos >= 0 && pos < 9) face[pos] = renderGlyphSpec(m.description);
                });
                WANDS[localName] = face;
                if (onDone) onDone(true);
            })
            .catch(function () { if (onDone) onDone(false); });
    }

    var LAYERS = {
        // Layer 0: ordinary keyboard
        keyboard: KEY_ROWS.flat(),
        // Layer 1: elemental glyphs (triangles + circles per rb1 keymap)
        elemental: [
            '1','2','3','4','5','6','7','8','9',
            ph('arrow-up-left'), ph('arrow-up'), ph('arrow-up-right'),
                tri('up'),  tri('up','fill'),  tri('up'),
                tri('up'),  tri('up','fill'),  tri('up'),
            ph('arrow-left'), ph('crosshair'), ph('arrow-right'),
                circ(),     tri('up'),         circ('fill'),
                circ(),     tri('up'),         circ('fill'),
            ph('arrow-down-left'), ph('arrow-down'), ph('arrow-down-right'),
                tri('up','fill'), tri('down','fill'), tri('up','fill'),
                tri('up','fill'), tri('down','fill'), tri('up','fill')
        ],
        // Layer 2: binary — read column as a 4-bit count, top row = 1s
        binary: (function () {
            var out = [];
            for (var r = 0; r < 4; r++) {
                for (var c = 0; c < 9; c++) {
                    out.push(((c + 1) >> r) & 1 ? '1' : '0');
                }
            }
            return out;
        })(),
        // Layer 3: arrows.
        //   Wand 1: outward arrows from origin (move)
        //   Wand 2: repeat of wand 1
        //   Wand 3: inward arrows toward a centre crosshair (target / look)
        arrows: [
            '','','','','','','','','',
            // Top wand row
            ph('arrow-up-left'),   ph('arrow-up'),   ph('arrow-up-right'),
            ph('arrow-up-left'),   ph('arrow-up'),   ph('arrow-up-right'),
            ph('arrow-down-right'),ph('arrow-down'), ph('arrow-down-left'),
            // Middle wand row
            ph('arrow-left'),      ph('dot-outline'), ph('arrow-right'),
            ph('arrow-left'),      ph('dot-outline'), ph('arrow-right'),
            ph('arrow-right'),     ph('crosshair'),   ph('arrow-left'),
            // Bottom wand row
            ph('arrow-down-left'), ph('arrow-down'),  ph('arrow-down-right'),
            ph('arrow-down-left'), ph('arrow-down'),  ph('arrow-down-right'),
            ph('arrow-up-right'),  ph('arrow-up'),    ph('arrow-up-left')
        ],
        // Layer 4: glyph coordinates — every wand cell gets a 2-triangle
        // coord. Same pattern repeats in all three wands; meaning of
        // the wand (move/select/look) is independent of the encoding.
        coords: (function () {
            var out = [];
            for (var i = 0; i < 9; i++) out.push(String(i + 1));
            for (var r = 0; r < 3; r++) {
                for (var c = 0; c < 9; c++) out.push(coord(c % 3, r));
            }
            return out;
        })(),
        // Composed glyphsets — three movable wands each. Rearrange the
        // three names to change the keyboard's meaning by arrangement.
        //   wands:   Move | Charge | Coords
        wands: composeWands('move', 'elemental', 'coords'),
        //   daw:     Transport | Spectraglyph | Transport
        daw: composeWands('transport', 'spectraglyph', 'transport'),
        //   symbols: Portal glyphs | Astronomical | Typographic
        symbols: composeWands('sym_portal', 'sym_astro', 'sym_text'),
        //   subu:  Transport | Subu | Transport
        subu: composeWands('transport', 'subu', 'transport'),
        color: composeWands('colorsel', 'colorsel2', 'coloradj'),
        scene: composeWands('pill', 'camera', 'world3d'),
        // Layer 6: Cycles — Subu planet symbols. Same shape as DAW but
        // semantically different: these are cycle counters, not
        // transport controls.
        cycles: (function () {
            var nums = ['☉','☽','☿','♀','♁','♂','♃','♄','⛢'];
            var wand = ['☽','☿','♀','♂','☉','♃','♄','⊕','⛢'];
            var out = [];
            for (var i = 0; i < 9; i++) out.push(dawSym(nums[i]));
            for (var r = 0; r < 3; r++) {
                for (var c = 0; c < 9; c++) {
                    var pos = (r * 3) + (c % 3);
                    out.push(dawSym(wand[pos]));
                }
            }
            return out;
        })()
    };
    // Wand 2 (center wand, cols 3-5) as Mylar remote — position → subject.
    // Keys stay in their current layer visually; behavior routes to subjects.
    // row×wand positions: row1=[0,1,2], row2=[3,4,5] within wand 2.
    var MYLAR_SUBJECT_POSITIONS = [
        'portal', 'subuglass', 'hexcube',   // wand 2, row 1 (wr=0)
        'grimoire', 'slab', 'forge'          // wand 2, row 2 (wr=1)
    ];

    // Layer cycle order — Glyph pill walks this forward. Binary kept
    // in LAYERS but dropped from the cycle.
    // Scene (pill|camera|world — the main sets) IS the default board;
    // color next in the pip cycle.
    var LAYER_ORDER = ['scene', 'color', 'wands', 'daw', 'subu', 'keyboard', 'symbols'];
    // Pairs that switch together — selecting either activates both dots.
    var DOT_LINKS     = { daw: 'subuglass', keyboard: 'portal' };    // layer → subject (daw controls SubuGlass)
    var DOT_LINKS_REV = { subuglass: 'daw', portal: 'keyboard' };    // subject → layer
    var COSMOSTACK    = ['subuglass', 'spiral', 'pulse', 'hexcube', 'grimoire', 'slab', 'forge'];
    var currentLayer = 'scene';
    // Per-wand layer — each of the 3 wand columns can cycle independently
    var wandLayers = ['scene', 'scene', 'scene'];

    function ph(name) {
        return '<i class="ph-light ph-' + name + '"></i>';
    }
    function tri(dir, fill) {
        var f = fill === 'fill';
        var pts = dir === 'down' ? '2,4 14,4 8,14' : '8,2 14,14 2,14';
        return '<svg viewBox="0 0 16 16" class="rb2-glyph"><polygon points="' + pts + '" ' +
            (f ? 'fill="currentColor"' : 'fill="none" stroke="currentColor" stroke-width="1.5" stroke-linejoin="round"') + '/></svg>';
    }
    function circ(fill) {
        var f = fill === 'fill';
        return '<svg viewBox="0 0 16 16" class="rb2-glyph"><circle cx="8" cy="8" r="5" ' +
            (f ? 'fill="currentColor"' : 'fill="none" stroke="currentColor" stroke-width="1.5"') + '/></svg>';
    }

    // Glyph-coordinate system — each wand key is a 2-triangle glyph
    // encoding (column, row) within its 3×3 wand. Left triangle = col
    // (▼ left / △ mid / ▲ right). Right triangle = row (▲ top / △ mid /
    // ▼ bottom). Center cell of every wand is △△ = the charge key.
    function coordTri(x, kind) {
        var pts;
        if (kind === 'fd') {
            pts = x + ',4 ' + (x + 9) + ',4 ' + (x + 4.5) + ',12';
            return '<polygon points="' + pts + '" fill="currentColor"/>';
        }
        pts = x + ',12 ' + (x + 9) + ',12 ' + (x + 4.5) + ',4';
        if (kind === 'fu') {
            return '<polygon points="' + pts + '" fill="currentColor"/>';
        }
        // hu — hollow up
        return '<polygon points="' + pts + '" fill="none" stroke="currentColor" stroke-width="1.4" stroke-linejoin="round"/>';
    }
    function coord(c, r) {
        var leftKind  = ['fd', 'hu', 'fu'][c];
        var rightKind = ['fu', 'hu', 'fd'][r];
        return '<svg viewBox="0 0 24 16" class="rb2-glyph rb2-coord">' +
            coordTri(2,  leftKind) +
            coordTri(13, rightKind) +
        '</svg>';
    }
    // DAW symbol — wraps a Unicode astronomical glyph so it can be
    // sized/styled independently of the default key font.
    function dawSym(s) { return '<span class="rb2-daw">' + s + '</span>'; }

    // The board holds 2–5 wands depending on how wide it's opened. Every key
    // is a square (stretching to a brick as the board widens) — no circle
    // keys anymore.
    var rb2WandCount = 3;
    function buildKeyboard(wandCount) {
        var W = wandCount || rb2WandCount || 3;
        var html = '';
        // Pure 3×3 wands — no number row; the freed height goes into
        // bigger keys and glyphs.
        for (var r = 1; r < KEY_ROWS.length; r++) {
            html += '<div class="rb2-row">';
            for (var w = 0; w < W; w++) {
                html += '<div class="rb2-wand">';
                for (var k = 0; k < 3; k++) {
                    var c = (w * 3 + k) % 9;
                    var label = KEY_ROWS[r][c];
                    html += '<div class="rb2-key" data-key="' + label + '">' + label + '</div>';
                }
                html += '</div>';
            }
            html += '</div>';
        }
        var mods = ['ctrl','opt','cmd','space','tab','shift','esc','del','back'];
        html += '<div class="rb2-row">';
        mods.forEach(function (m) {
            html += '<div class="rb2-key mod" data-key="' + m + '">' + m + '</div>';
        });
        html += '</div>';
        html += '<div class="rb2-wand-pips">';
        for (var p = 0; p < W; p++) {
            html += '<span class="rb2-wand-pip" data-wand-idx="' + p + '"></span>';
        }
        html += '</div>';
        return html;
    }

    // Re-render the keyboard at a new wand count, preserving each wand's
    // pip'd layer (new wands inherit the current global layer).
    function setWandCount(W) {
        W = Math.max(2, Math.min(5, W));
        if (W === rb2WandCount) return;
        rb2WandCount = W;
        var pane = document.querySelector('#rb2 .rb2-pane-morganite');
        if (!pane) return;
        while (wandLayers.length < W) wandLayers.push(currentLayer);
        wandLayers.length = W;
        pane.innerHTML = buildKeyboard(W);
        for (var i = 0; i < W; i++) applyWandLayer(i, wandLayers[i]);
        var rows = pane.querySelectorAll('.rb2-row');
        var modRow = rows[rows.length - 1];
        if (modRow) modRow.style.display = (currentLayer === 'keyboard') ? '' : 'none';
        setTimeout(paintColorLayer, 0);
        document.dispatchEvent(new CustomEvent('rb2-layer-changed'));
    }

    // Three.js Mylar — lazy-loaded scene that mirrors the 2D page in
    // 3D. Right now: a rotating icosahedron coloured from focusedThing's
    // sapphire (Thing type) with a label below. Hover/click any
    // .bp-item and the 3D updates to follow. No interaction yet.
    var threedState = null;
    var threedLoading = false;
    var THREEJS_URL = 'https://cdnjs.cloudflare.com/ajax/libs/three.js/r128/three.min.js';
    function loadThreeJs(cb) {
        if (window.THREE) { cb(); return; }
        if (threedLoading) { setTimeout(function () { loadThreeJs(cb); }, 100); return; }
        threedLoading = true;
        var s = document.createElement('script');
        s.src = THREEJS_URL;
        s.onload = function () { threedLoading = false; cb(); };
        s.onerror = function () { threedLoading = false; };
        document.head.appendChild(s);
    }
    // GLTFLoader + OrbitControls live alongside THREE r128 (examples/js build).
    var GLTF_URL = 'https://cdn.jsdelivr.net/npm/three@0.128.0/examples/js/loaders/GLTFLoader.js';
    var ORBIT_URL = 'https://cdn.jsdelivr.net/npm/three@0.128.0/examples/js/controls/OrbitControls.js';
    function loadScript(url, cb) {
        var s = document.createElement('script');
        s.src = url; s.onload = cb; s.onerror = cb;
        document.head.appendChild(s);
    }
    // Ensure THREE + GLTFLoader + OrbitControls are all present, then call cb.
    // Studio look — one place for how every runeboard 3D scene is lit and
    // put on screen (Day 00543). Measured before: a third of the totem's
    // pixels clipped to pure white, a quarter crushed near black, a thin
    // middle — the grey ramp couldn't show. Three parts:
    //  1. Tone curve: Reinhard rolls highlights off instead of clipping
    //     (hue-faithful — colour swatches keep their look; output gamma is
    //     left alone so palette colours map exactly as before).
    //  2. Studio environment: a grey room with softbox panels, pre-filtered
    //     once per renderer (PMREM, core three r128) as scene.environment —
    //     polished metal (rims: metalness 0.94) needs something to reflect.
    //  3. Light balance: less flat fill (ambient/hemisphere), more key
    //     (directional), applied to whatever rig the scene adds right after.
    // Tune: STUDIO_LOOK, or ?look=exposure,fill,key on the URL.
    // Material colours are never touched — retintScenes still owns hue
    // (swatch) and lightness (grey ramp). Any failure leaves the scene as is.
    //  Tone curve is EXTENDED Reinhard: plain Reinhard never reaches white
    //  (measured: brightest surfaces stopped at ~190/255 — the ramp lost its
    //  top); with a white point W, input W maps to exactly 1.0, so the ramp
    //  spans true black to true white while highlights still roll off.
    // Tuned by luminance histogram on hexperiment's baked totem (Day 00543):
    // Hex picked the high-contrast balance (fill 0.35, key 1.6); exposure set
    // so lit surfaces roll off near white without blowing the tops.
    var STUDIO_LOOK = { exposure: 1.4, fill: 0.35, key: 1.6, white: 2.8, room: 90 };
    (function () {
        var q = (new URLSearchParams(location.search).get('look') || '').split(',').map(parseFloat);
        if (q.length >= 3 && q.every(function (v) { return v >= 0 && v < 300; })) {
            STUDIO_LOOK.exposure = q[0]; STUDIO_LOOK.fill = q[1]; STUDIO_LOOK.key = q[2];
            if (q[3]) STUDIO_LOOK.white = q[3];
            if (q[4]) STUDIO_LOOK.room = q[4];
        }
    })();
    var studioToneInstalled = false;
    function installStudioTone() {
        if (studioToneInstalled) return true;     // installed once, valid for every renderer
        if (!THREE.ShaderChunk || THREE.CustomToneMapping === undefined) return false;
        var W = STUDIO_LOOK.white.toFixed(3);
        THREE.ShaderChunk.tonemapping_pars_fragment = THREE.ShaderChunk.tonemapping_pars_fragment.replace(
            /vec3 CustomToneMapping\( vec3 color \) \{[^}]*\}/,
            'vec3 CustomToneMapping( vec3 color ) {\n' +
            '\tcolor *= toneMappingExposure;\n' +
            '\treturn saturate( color * ( 1.0 + color / vec3( ' + W + ' * ' + W + ' ) ) / ( 1.0 + color ) );\n}');
        studioToneInstalled = /1\.0 \+ color \/ vec3/.test(THREE.ShaderChunk.tonemapping_pars_fragment);
        return studioToneInstalled;
    }
    function applyStudioLook(renderer, scene) {
        if (!renderer || !scene) return;
        try {
            if (installStudioTone()) {
                renderer.toneMapping = THREE.CustomToneMapping;
                renderer.toneMappingExposure = STUDIO_LOOK.exposure;
            } else if (THREE.ReinhardToneMapping !== undefined) {
                renderer.toneMapping = THREE.ReinhardToneMapping;   // fallback: rolls off, no true white
                renderer.toneMappingExposure = STUDIO_LOOK.exposure;
            }
            if (THREE.PMREMGenerator) {
                var env = HXC.track(new THREE.Scene());
                env.add(new THREE.Mesh(new THREE.BoxGeometry(10, 10, 10),
                    new THREE.MeshBasicMaterial({ color: new THREE.Color(STUDIO_LOOK.room / 255, (STUDIO_LOOK.room + 4) / 255, (STUDIO_LOOK.room + 7) / 255), side: THREE.BackSide })));
                var panel = function (w, h, x, y, z, rx, ry, k) {
                    var m = new THREE.Mesh(new THREE.PlaneGeometry(w, h),
                        new THREE.MeshBasicMaterial({ color: new THREE.Color(k, k, k), side: THREE.DoubleSide }));
                    m.position.set(x, y, z); m.rotation.set(rx, ry, 0);
                    env.add(m);
                };
                // Overhead softbox: big and soft — glossy puck tops mirror it, and
                // a small bright one blew the tops out (measured) at any exposure.
                panel(8, 3.2, 0, 4.9, 0, Math.PI / 2, 0, 0.9);           // overhead softbox
                panel(2.4, 5, -4.9, 0.6, 0, 0, Math.PI / 2, 1.2);        // left strip
                panel(2.4, 5, 4.9, 0.6, 0, 0, -Math.PI / 2, 0.8);        // right strip (softer)
                panel(4, 2, 0, 1.2, -4.9, 0, 0, 0.5);                    // dim back panel
                var pm = new THREE.PMREMGenerator(renderer);
                scene.environment = pm.fromScene(env, 0.04).texture;
                pm.dispose();
                env.traverse(function (o) { if (o.geometry) o.geometry.dispose(); if (o.material) o.material.dispose(); });
            }
            // The scene adds its own lights right after this call — rebalance
            // them once they exist.
            setTimeout(function () {
                scene.traverse(function (o) {
                    if (!o.isLight || o.userData.studioBalanced) return;
                    if (o.isAmbientLight || o.isHemisphereLight) o.intensity *= STUDIO_LOOK.fill;
                    else if (o.isDirectionalLight) o.intensity *= STUDIO_LOOK.key;
                    o.userData.studioBalanced = true;
                });
            }, 0);
        } catch (e) { console.warn('studio look:', e && e.message || e); }
    }

    function loadGLTFStack(cb) {
        loadThreeJs(function () {
            if (window.THREE && THREE.GLTFLoader && THREE.OrbitControls) { cb(); return; }
            loadScript(GLTF_URL, function () {
                if (THREE.OrbitControls) { cb(); return; }
                loadScript(ORBIT_URL, cb);
            });
        });
    }

    function b64ToArrayBuffer(b64) {
        var bin = atob(b64), len = bin.length, bytes = new Uint8Array(len);
        for (var i = 0; i < len; i++) bytes[i] = bin.charCodeAt(i);
        return bytes.buffer;
    }
    // Resolve a subject's real geometry: the focused Thing if it's a GLB asset,
    // otherwise the subject's baked model (sapphire=asset, ruby.of_world=subject,
    // ruby.format=glb). /api/things only filters by sapphire, so we filter here.
    // ONE asset-list fetch per page — every chamber resolve shares it (the
    // response carries full base64 GLB bodies; refetching it per subject was
    // most of the first-fullscreen wait).
    // whm-004 (Day 00562): the asset list refreshes after 5 minutes, and parsed
    // bakes are cached by subject + the asset's content hash — a re-baked mesh
    // (new content_cid, same subject) is fetched and parsed fresh, an unchanged
    // one never twice. (Keyed by subject alone, a changed mesh needed a reload.)
    var assetListPromise = null, assetListAt = 0;
    function fetchAssetList() {
        if (assetListPromise && Date.now() - assetListAt > 5 * 60 * 1000) assetListPromise = null;
        if (!assetListPromise) {
            assetListAt = Date.now();
            assetListPromise = fetch('/api/things?sapphire=asset&limit=500')
                .then(function (r) { return r.ok ? r.json() : null; })
                .then(function (d) { return (d && d.things) || []; })
                .catch(function () { assetListPromise = null; return []; });
        }
        return assetListPromise;
    }
    function resolveSubjectAsset(subject, focused) {
        var fg = (focused && focused.gem_values) || {};
        if ((fg.ruby && (fg.ruby.format === 'glb' || fg.ruby.format === 'gltf')) || fg.sapphire === 'asset') {
            return Promise.resolve(focused);
        }
        return fetchAssetList()
            .then(function (ths) {
                var m = ths.filter(function (t) {
                    var g = t.gem_values || {}, ru = g.ruby || {}, di = g.diamond || {};
                    return ru.format === 'glb' && ru.of_world === subject && di.status !== 'entombed';
                });
                if (!m.length) return null;
                m.sort(function (a, b) { return (b.created_at || '').localeCompare(a.created_at || ''); });
                return m[0];
            });
    }
    // Pre-parsed bake templates — the GLTF parse happens ONCE per subject
    // (ideally during the post-first-paint prewarm); consumers get a clone.
    var bakeTemplates = {};   // subject → Promise<THREE.Object3D|null>
    function bakedTemplate(subject) {
        // Forge is a procedural glass column (Day 00561): its old baked washer
        // sat inside the column and hid it. No bake → the Mylar and the totem
        // both build the column (buildDivisionGroup 'forge').
        if (subject === 'forge' || subject === 'spiral' || subject === 'pulse') return Promise.resolve(null);
        return resolveSubjectAsset(subject, null).then(function (t) {
            if (!t) return null;
            var g = t.gem_values || {}, ru = g.ruby || {};
            var p = g.turquoise || g.pearl || {};
            if (!p.body) return null;
            var cid = (g.topaz && g.topaz.content_cid) || g.cid || ((t.document_id || '') + '@' + (t.updated_at || t.created_at || ''));
            var key = subject + ':' + cid;
            if (bakeTemplates[key]) return bakeTemplates[key];
            var houdini = !!(ru.source && ru.source.indexOf('world_houdini') !== -1);
            bakeTemplates[key] = new Promise(function (res) {
                loadGLTFStack(function () {
                    if (!window.THREE || !THREE.GLTFLoader) { res(null); return; }
                    new THREE.GLTFLoader().parse(b64ToArrayBuffer(p.body), '',
                        function (gltf) { res({ scene: gltf.scene, houdini: houdini }); },
                        function () { res(null); });
                });
            });
            return bakeTemplates[key];
        }).catch(function () { return null; });
    }
    // Clone a template with per-instance materials — tuning/dim/retint on
    // one scene's copy must never leak into another's.
    function cloneBake(tpl) {
        var c = tpl.clone(true);
        c.traverse(function (o) {
            if (!o.isMesh || !o.material) return;
            o.material = Array.isArray(o.material)
                ? o.material.map(function (m) { return m.clone(); })
                : o.material.clone();
        });
        return c;
    }
    // Warm the world after first paint: 3D scripts + one asset fetch + all
    // chamber parses happen while the page idles, so the first fullscreen
    // (or 3D lens) only clones and mounts.
    function prewarmWorld() {
        var idle = window.requestIdleCallback || function (f) { setTimeout(f, 1200); };
        idle(function () {
            loadGLTFStack(function () {
                ['subuglass', 'slab', 'spiral', 'grimoire', 'hexcube'].forEach(function (s) {
                    bakedTemplate(s);
                });
            });
        });
    }
    // Render a subject's real geometry (its baked GLB) resting on its puck.
    // Decoded from the asset Thing's own base64 body (self-contained).
    // ── Pick priority — one hover rule for every chamber and lens ─────
    // GEMS (dice/globs/rings — the content) always win the pick over
    // anything overlapping them; glass is passthrough (it only wins when
    // nothing solid sits behind it); solid structure is in between.
    //   weight 2 = gem · 1 = solid structure · 0 = glass
    function pickWeight(mesh) {
        var o = mesh;
        while (o) {
            if (o.userData && (o.userData.gem || o.userData.tip || o.userData.ringName)) return 2;
            o = o.parent;
        }
        var mats = Array.isArray(mesh.material) ? mesh.material : [mesh.material];
        var glass = mats.length && mats.every(function (m) {
            return m && m.transparent && (m.userData.o0 != null ? m.userData.o0 : m.opacity) < 0.6;
        });
        return glass ? 0 : 1;
    }
    // hits arrive in ray order (nearest first) — the nearest mesh of the
    // highest weight class wins.
    function pickBest(hits) {
        var best = null, bw = -1, bp = null;
        for (var i = 0; i < hits.length; i++) {
            if (!hits[i].object.isMesh || hits[i].object.userData.columnWall) continue;   // column glass is pass-through
            var w = pickWeight(hits[i].object);
            if (w > bw) { bw = w; best = hits[i].object; bp = hits[i].point; if (w === 2) break; }
        }
        pickBest.point = bp;    // where the winning ray landed (the calendar ring reads its day from it)
        return best;
    }

    // ── Calendar ring: a point on a journey arc is a DAY (Day 00561) ──
    // Hover names the day under the pointer; click opens △ day N — the day
    // read back from its moments — in the Slab.
    function journeyHit(o, wp) {
        var ref = o && o.userData && o.userData.journeyRef;
        if (!ref || !wp || !o.parent) return null;
        var lp = o.parent.worldToLocal(wp.clone());
        var a = Math.atan2(ref.zs * lp.z, lp.x);
        var d = ref.A - a;
        while (d > Math.PI) d -= Math.PI * 2;
        while (d < -Math.PI) d += Math.PI * 2;
        var rel = Math.round(ref.OFF + d * ref.W / (ref.zs * Math.PI * 2));
        var j = ref.j;
        var day = rel - (j.started ? -j.day : j.days_until_start);
        if (day < 0 || (j.length != null && day > j.length)) return null;
        return { day: day, rel: rel, j: j };
    }
    function journeyDayTip(h) {
        var g = String(h.j.genesis || '').split('-');
        var date = '';
        if (g.length === 3) {
            var dt = new Date(+g[0], +g[1] - 1, +g[2] + h.day);
            date = dt.getFullYear() + '-' + String(dt.getMonth() + 1).padStart(2, '0') + '-' + String(dt.getDate()).padStart(2, '0');
        }
        var lens = (typeof subuLens !== 'undefined' && subuLens.cycle) || 'Moon';
        var P = lens === 'Year' ? 365.25 : lens === 'Day' ? 1 : null;
        (h.j.cycles || []).forEach(function (c) { if (P == null && c.name === lens) P = c.period; });
        var cyc = (P && P > 1) ? ' · ' + lens + ' ' + (Math.floor((h.day - 1) / P) + 1) + ', day ' + (h.day - Math.floor(Math.floor((h.day - 1) / P) * P)) : '';
        var when = h.rel === 0 ? 'today' : (h.rel < 0 ? (-h.rel) + ' days ago' : 'in ' + h.rel + ' days');
        return { title: 'day ' + h.day + (date ? ' · ' + date : ''), sub: when + cyc + ' · click: read the day' };
    }
    // ── The dice world: the inside of the Slab (Day 00562) ─────────────
    // The fullscreen totem is the outside (the chambers as artifacts); the
    // dice world is where you go in. Enter from the Slab (enter key, or click
    // the focused Slab again); Esc comes back out. One world runs at a time:
    // the totem pauses while the dice world has the screen, and vice versa.
    var diceWorldOpen = false;
    var diceWandSaved = null;
    function renderDiceMylar(pane) {
        if (threedState) teardown3D();
        if (worldDocked) restoreWorldCanvas();
        if (!pane.querySelector('.rb2-tray-host')) {
            if (trayDocked) undockCardTray();
            pane.classList.remove('rb2-mylar-glass');
            pane.innerHTML = '<div class="rb2-mylar-content">' +
                '<div class="rb2-dice-caption" style="color:var(--swatch-grey-7, #8b8b8b);font-size:var(--font-size-caption, 11px);margin:var(--space-1, 4px) 0">dice world \u00b7 roll on the world wand \u00b7 Esc to come back to the Slab</div>' +
                '<div class="rb2-dice-landed"></div>' +
                '<div class="rb2-tray-host"></div></div>';
        }
        if (!trayDocked) dockCardTray(pane.querySelector('.rb2-tray-host'));
        renderDiceLanded(pane);
    }
    // What the last roll landed on — every settled die's face, what it means,
    // and its doors (enter · smash · …) as buttons. Same handlers as the card.
    function renderDiceLanded(pane) {
        var box = pane && pane.querySelector('.rb2-dice-landed');
        if (!box) return;
        var dice = (window.DC && window.DC.dice) || [], rows = [];
        dice.forEach(function (die) {
            if (!die.settled || die.landedFace < 0 || !die.group || !die.group.visible) return;
            var ld = die.landing && die.landing.face === die.landedFace ? die.landing : null;
            var fi = window.DC.getFaceInfo ? window.DC.getFaceInfo(die, die.landedFace) : null;
            var title = (ld && ld.title) || (fi && fi.onyx !== 'empty' && (fi.title || fi.onyx)) || ('face ' + (die.landedFace + 1));
            var acts = ld && ld.actions && ld.actions.length ? ld : (window.DC.hoverActionsForFace ? window.DC.hoverActionsForFace(fi, die) : null);
            rows.push({ die: die, name: die.cube ? (die.cube.title || die.cube.onyx) : (die.solid && die.solid.solid) || 'die',
                        title: title, sub: (ld && ld.subtitle) || '', acts: acts });
        });
        if (!rows.length) { box.innerHTML = ''; return; }
        var esc = function (t) { return String(t == null ? '' : t).replace(/[&<>"]/g, function (c) { return { '&': '&amp;', '<': '&lt;', '>': '&gt;', '"': '&quot;' }[c]; }); };
        box.innerHTML = rows.map(function (r, i) {
            var btns = (r.acts && r.acts.actions || []).map(function (a) {
                return '<button class="rb2-dice-act" data-i="' + i + '" data-k="' + esc(a.key) + '">' + esc(a.label) + '</button>';
            }).join('');
            return '<div class="rb2-dice-row"><div class="rb2-dice-die">' + esc(r.name) + ' \u00b7 face ' + (r.die.landedFace + 1) + '</div>' +
                '<div class="rb2-dice-title">' + esc(r.title) + '</div>' +
                (r.sub ? '<div class="rb2-dice-sub">' + esc(r.sub).replace(/\n/g, '<br>') + '</div>' : '') +
                (btns ? '<div class="rb2-dice-acts">' + btns + '</div>' : '') + '</div>';
        }).join('');
        box.querySelectorAll('.rb2-dice-act').forEach(function (b) {
            b.addEventListener('click', function (e) {
                e.stopPropagation();
                var r = rows[+b.getAttribute('data-i')], h = r && r.acts && r.acts.handlers && r.acts.handlers[b.getAttribute('data-k')];
                if (!h) return;
                if (window.DC.hideLandedCard) window.DC.hideLandedCard(r.die);
                h();
            });
        });
    }
    var diceLandedTimer = 0, diceMylarAutoAt = 0;
    function refreshDiceLanded(e) {
        if (!diceWorldOpen) return;
        clearTimeout(diceLandedTimer);
        diceLandedTimer = setTimeout(function () {
            // A roll's result shows in the Mylar — open it (once per roll) if only the keys are out.
            if (e && e.type === 'dc-landing' && current !== 'mylar' && current !== 'mylar_input' && current !== 'mylar_solo' &&
                Date.now() - diceMylarAutoAt > 5000) {
                diceMylarAutoAt = Date.now();
                transitionTo('mylar');
                var dp = document.querySelector('#rb2 .rb2-pane-mylar');
                if (dp) renderDiceMylar(dp);
                return;
            }
            renderDiceLanded(document.querySelector('#rb2 .rb2-pane-mylar'));
        }, 120);
    }
    window.addEventListener('dc-landing', refreshDiceLanded);
    window.addEventListener('dice-landed', refreshDiceLanded);
    // A die's address between the Slab and the dice world: what it is, by name.
    function slabDieKey(die) {
        var cb = die.cube || {};
        return [cb.subuRole || '', cb.onyx || '', cb.title || '', (die.solid && die.solid.solid) || ''].join('|');
    }
    // The dice world loads quietly once the Slab has focus — paused, unseen —
    // so the Slab can carry its opening dice. cb(…) once the set has settled.
    var slabPreloading = false;
    function preloadSlabDice(cb) {
        if (typeof window.loadDiceWorld !== 'function' || slabPreloading) return;
        slabPreloading = true;
        window.loadDiceWorld(function () {
            if (!diceWorldOpen && window.DC && window.DC.pause) window.DC.pause();
            waitDiceStable(function () { if (!diceWorldOpen && window.DC && window.DC.pause) window.DC.pause(); cb(); });
        });
    }
    // The opening set arrives in parts (some dice wait on solids) — wait until
    // the count holds still.
    function waitDiceStable(cb) {
        var last = -1, still = 0, tries = 0;
        (function poll() {
            var DCx = window.DC, n = (DCx && DCx.dice) ? DCx.dice.length : 0;
            if (n > 0 && n === last) still++; else still = 0;
            last = n;
            if (still >= 3 || tries++ > 80) return cb();
            setTimeout(poll, 250);
        })();
    }
    // Inside the dice world, go into the die the Slab named: its whole-die
    // door when it has one (Grimoire, segments, decks), else its top face's.
    function enterDieInWorld(key) {
        var DCx = window.DC; if (!DCx) return;
        function go() {
            var die = (DCx.dice || []).filter(function (d) { return slabDieKey(d) === key; })[0];
            if (!die) { if (typeof logEvent === 'function') logEvent('that die isn\u2019t in the dice world now'); return; }
            var face = die.landedFace >= 0 ? die.landedFace : DCx.getTopFace(die);
            window.dispatchEvent(new CustomEvent('dice-landed', { detail: {
                solid: die.solid && die.solid.solid, face: face, faces: die.solid && die.solid.faces,
                sacredFace: DCx.getBottomFace ? DCx.getBottomFace(die) : face,
                cube: die.cube ? die.cube.onyx : null, isScaleCube: die.isScaleCube, die: die } }));
            setTimeout(function () {
                var h = (die.landing && die.landing.face === face && die.landing.handlers) || {};
                var fn = h.enterDie || h.enter;
                if (DCx.hideLandedCard) DCx.hideLandedCard(die);
                if (fn) fn();
                if (typeof logEvent === 'function') logEvent('\u25b6 enter \u00b7 ' + ((die.cube && (die.cube.title || die.cube.onyx)) || 'die'));
            }, 60);
        }
        if (DCx.phase !== 'home' && DCx.enterHomePhase) { DCx.enterHomePhase(); waitDiceStable(go); } else go();
    }
    function enterDiceWorld(opts) {
        if (diceWorldOpen) return;
        var dieKey = opts && opts.die;
        if (!dieKey) { if (typeof logEvent === 'function') logEvent('the dice world opens from a die on the Slab \u2014 click one'); return; }
        if (typeof window.loadDiceWorld !== 'function') {
            if (typeof logEvent === 'function') logEvent('the dice world opens from a Being page');
            return;
        }
        diceWorldOpen = true;
        document.documentElement.classList.add('rb2-dice-open');   // planchette + blip step aside
        // The dice world is driven by the scene wands (views | camera | world) —
        // whatever set was up goes back on exit.
        if (currentLayer !== 'scene') {
            diceWandSaved = { layer: currentLayer, faces: columnFace.slice() };
            columnFace = []; currentLayer = 'scene';
            applyLayer('scene', true);
            document.dispatchEvent(new CustomEvent('rb2-layer-changed'));
        }
        if (current === 'compressed') transitionTo('morganite');
        if (typeof logEvent === 'function') logEvent('\u25b6 enter \u00b7 the Slab opens into the dice world \u2014 Esc to come back');
        // The totem up? Dive into the Slab while the dice world loads; it
        // shows once both are done (whichever finishes last).
        var dived = !(worldTotem && worldTotem.dive && worldTotem.container && worldTotem.container.isConnected), loaded = false;
        function arrive() {
            if (!dived || !loaded || !diceWorldOpen) return;
            showDiceWorld();
            // The totem steps aside once the dice world has faded in over it.
            setTimeout(function () { if (diceWorldOpen && worldTotem && worldTotem.pause) worldTotem.pause(); }, 520);
        }
        if (!dived) worldTotem.dive(function () { dived = true; arrive(); });
        window.loadDiceWorld(function () { loaded = true; arrive(); });
        function showDiceWorld() {
            var wc = document.getElementById('world-canvas');
            if (!wc) return;
            // On Being pages the canvas lives inside a container with its own
            // stacking context, where no z-index can lift it over the page — so
            // it rides on <body> while open and goes home on exit.
            if (wc.parentNode !== document.body) {
                wc.__rb2Home = { parent: wc.parentNode, next: wc.nextSibling };
                document.body.appendChild(wc);
            }
            // Being pages keep #world-canvas as an invisible, click-through
            // placeholder (opacity 0, pointer-events none) — the dice world needs
            // it seen and touchable while open; the inline style is restored on exit.
            if (wc.__rb2Style == null) wc.__rb2Style = wc.getAttribute('style') || '';
            wc.style.display = 'block';
            wc.style.transition = 'opacity .45s ease-out';
            wc.style.opacity = '0';
            requestAnimationFrame(function () { requestAnimationFrame(function () { wc.style.opacity = '1'; }); });
            wc.classList.add('dc-world-open');     // the dice chips' keys and door cards come alive
            wc.style.pointerEvents = 'auto';
            wc.style.zIndex = '99000';            // over the page …
            var rbOn = document.getElementById('rb2');  // … and the Runeboard stays over it
            if (rbOn) { if (rbOn.__rb2Z == null) rbOn.__rb2Z = rbOn.style.zIndex || ''; rbOn.style.zIndex = '99500'; }
            // The dice world's own overlays (HUD, cards, panels) ride the popover
            // layers — lift those layers with it while it's open.
            document.documentElement.style.setProperty('--z-popover', '99050');
            document.documentElement.style.setProperty('--z-sticky', '99020');
            if (window.DC && window.DC.resume) window.DC.resume();
            if (!diceCamHome && window.DC && window.DC.camera && window.DC.controls)
                diceCamHome = { pos: window.DC.camera.position.clone(), target: window.DC.controls.target.clone() };
            window.dispatchEvent(new Event('resize'));
            var dp = document.querySelector('#rb2 .rb2-pane-mylar');
            if (dp) renderDiceMylar(dp);
            if (barFx) barFx.announce('DICE WORLD', swatch('terminal-cursor')); else updateRb2Bar();
            enterDieInWorld(dieKey);
        }
    }
    function exitDiceWorld() {
        if (!diceWorldOpen) return;
        diceWorldOpen = false;
        document.documentElement.classList.remove('rb2-dice-open');
        if (window.DC && window.DC.phase !== 'home' && window.DC.enterHomePhase) { try { window.DC.enterHomePhase(); } catch (e) {} }
        if (diceWandSaved && currentLayer === 'scene') {
            columnFace = diceWandSaved.faces; currentLayer = diceWandSaved.layer;
            applyLayer(currentLayer, true);
            document.dispatchEvent(new CustomEvent('rb2-layer-changed'));
        }
        diceWandSaved = null;
        if (window.DC && window.DC.pause) window.DC.pause();
        if (window.DC && window.DC.hideAllCards) { try { window.DC.hideAllCards(); } catch (e) {} }
        var wc = document.getElementById('world-canvas');
        if (wc) {
            wc.classList.remove('dc-world-open');
            if (wc.__rb2Style != null) { wc.setAttribute('style', wc.__rb2Style); wc.__rb2Style = null; }
            wc.style.zIndex = '0'; wc.style.display = 'none';
            var home = wc.__rb2Home;
            if (home && home.parent && home.parent.isConnected) {
                home.parent.insertBefore(wc, home.next && home.next.parentNode === home.parent ? home.next : null);
            }
            wc.__rb2Home = null;
        }
        var rbOff = document.getElementById('rb2');
        if (rbOff && rbOff.__rb2Z != null) { rbOff.style.zIndex = rbOff.__rb2Z; rbOff.__rb2Z = null; }
        document.documentElement.style.removeProperty('--z-popover');
        document.documentElement.style.removeProperty('--z-sticky');
        if (trayDocked) undockCardTray();
        var cardTrayEl = findCardTray(); if (cardTrayEl) cardTrayEl.style.display = 'none';
        var xp = document.querySelector('#rb2 .rb2-pane-mylar');
        if (xp) renderMylarPane(xp, currentSubject, currentView);
        if (worldTotem && worldTotem.surface) worldTotem.surface();
        if (worldTotem && worldTotem.resume) worldTotem.resume();
        if (barFx) barFx.announce(currentSubject.toUpperCase(), SUBJECT_DOT_COLORS[currentSubject] || swatch('terminal-cursor')); else updateRb2Bar();
        if (typeof logEvent === 'function') logEvent('\u25c0 back out to the totem');
    }
    document.addEventListener('keydown', function (e) {
        if (e.key !== 'Escape' || !diceWorldOpen) return;
        var DCx = window.DC, busy = false;
        if (DCx && DCx.landedCards && DCx.landedCards.length) busy = true;
        if (DCx && DCx.dice) DCx.dice.forEach(function (d) { if (d.activeWisp && d.activeWisp.state === 'anchored') busy = true; });
        if (busy) return;              // let the dice world close its card first
        exitDiceWorld(); e.preventDefault(); e.stopPropagation();
    }, true);
    window.rb2DiceWorld = { enter: enterDiceWorld, exit: exitDiceWorld, isOpen: function () { return diceWorldOpen; },
        focusSlab: function () { setSubject('slab'); updateRb2Bar(); },
        slabDieAt: function (i) { return worldTotem && worldTotem.slabDieAt ? worldTotem.slabDieAt(i) : null; },
        state: function () { var w = worldTotem; return { totem: !!w, focus: w && w.focus, slabDice: w && w.slabDice ? w.slabDice() : 0, raf: w && w.raf, diving: !!(w && w.diving && w.diving()),
            opacity: w && w.container.style.opacity, shown: !!(document.getElementById('world-canvas') || {}).classList && document.getElementById('world-canvas').classList.contains('dc-world-open') }; } };

    // ── enter · roll · smash — one grammar for every chamber (dib-013, dwc-010) ──
    //   enter = go into what you're on · roll = a chance pick from it ·
    //   smash = break it into its parts.
    // Inside the dice world the verbs are the dice world's own (doors, rolls,
    // smashes on the landed dice). Each chamber reads them in its own terms;
    // anything without a meaning yet says so instead of doing nothing.
    function pickRandom(list) { return list && list.length ? list[Math.floor(Math.random() * list.length)] : null; }
    function diceKey(code) { window.dispatchEvent(new KeyboardEvent('keydown', { code: code, key: code === 'Space' ? ' ' : code, bubbles: true })); }
    function diceLanded(handler) {
        var lcs = (window.DC && window.DC.landedCards) || [];
        for (var i = 0; i < lcs.length; i++) {
            var h = lcs[i].actionHandlers || {};
            if (handler === 'enter' && (h.enter || lcs[i].enterFn)) {
                var fn = h.enter || lcs[i].enterFn;
                if (window.DC.hideLandedCard) window.DC.hideLandedCard(lcs[i].die);
                fn(); return true;
            }
            if (handler === 'smash' && h.smash) {
                if (window.DC.hideLandedCard) window.DC.hideLandedCard(lcs[i].die);
                h.smash(); return true;
            }
        }
        return false;
    }
    var JOURNEY_LENS_ORDER = ['Saturn', 'Jupiter', 'Mars', 'Venus', 'Mercury', 'Moon', 'Day'];
    function worldVerb(verb) {
        var say = function (m) { if (typeof logEvent === 'function') logEvent(verb + ' \u00b7 ' + m); };
        if (diceWorldOpen) {
            if (verb === 'roll') { diceKey('Space'); return say('the dice'); }
            if (verb === 'enter') { if (!diceLanded('enter')) say('roll first \u2014 a landed die offers its door'); return; }
            if (verb === 'smash') { if (!diceLanded('smash')) say('nothing landed to smash'); return; }
        }
        var s = currentSubject;
        if (s === 'slab') {
            // The Slab's dice are the doors: roll = a chance pick among them.
            if (verb === 'roll') {
                var DCr = window.DC, pool = (DCr && DCr.dice) ? DCr.dice.filter(function (d) { return d.mesh; }) : [];
                if (!pool.length) return say('the Slab\u2019s dice are still arriving');
                var pick = pickRandom(pool);
                say((pick.cube && (pick.cube.title || pick.cube.onyx)) || 'a die');
                return enterDiceWorld({ die: slabDieKey(pick) });
            }
            return say('click a die on the Slab to go into it');
        }
        if (s === 'subuglass' || s === 'pulse') {
            var j = (typeof subuJourney === 'function') ? subuJourney() : null;
            var today = (j && j.day) || sacredDay();
            if (verb === 'enter') return openDayInPlace(today);
            if (verb === 'roll') return openDayInPlace(1 + Math.floor(Math.random() * today));
            if (verb === 'smash') {   // one cycle finer — the period breaks into its parts
                var cur = subuLens.cycle, i = JOURNEY_LENS_ORDER.indexOf(cur);
                var next = JOURNEY_LENS_ORDER[Math.min(JOURNEY_LENS_ORDER.length - 1, i < 0 ? 5 : i + 1)];
                if (s === 'pulse') setSubject('subuglass');
                subuLens.cycle = next;
                try { localStorage.setItem('rb2.subuCycle', next); } catch (e) {}
                rerenderIfActive('subuglass');
                return say(cur + ' \u2192 ' + next);
            }
        }
        if (s === 'spiral' || s === 'forge' || s === 'grimoire') {
            if (verb === 'enter') {
                if (focusedThing && focusedThing.document_id) return openThingInPlace(focusedThing.document_id);
                return say('focus a piece first (click it)');
            }
            if (verb === 'roll') {
                var fetcher = s === 'spiral' ? fetchSpiralGaps : (s === 'forge' ? fetchForgeSpiralData : fetchGrimoireSpiralData);
                return fetcher().then(function (data) {
                    var ids = [];
                    if (data && data.segs) Object.keys(data.segs).forEach(function (k) {
                        (data.segs[k] || []).forEach(function (g) { if (g.doc && (s !== 'spiral' || !g.done)) ids.push(g.doc); });
                    });
                    var id = pickRandom(ids);
                    if (id) openThingInPlace(id); else say('nothing to pick');
                });
            }
            if (verb === 'smash') { sceneSetView('text'); return say('its parts, as text'); }
        }
        if (s === 'hexcube') {
            if (verb === 'enter') { if (typeof hcDrillInto === 'function') { hcEnsure(); hcDrillInto(0, 0); paintElemental(); } return; }
            if (verb === 'roll') { if (typeof hcDrillInto === 'function') { hcEnsure(); hcDrillInto(Math.floor(Math.random() * 3) - 1, Math.floor(Math.random() * 3) - 1); paintElemental(); } return; }
        }
        say('no meaning here yet');
    }
    // The dice world's camera on the camera wand: orbit, tilt, zoom, reset.
    var diceCamHome = null;
    function diceOrbit(dTheta, dPhi, zoomK) {
        var DCx = window.DC; if (!DCx || !DCx.camera || !DCx.controls) return;
        var c = DCx.controls, cam = DCx.camera, n = 16, i = 0;
        (function step() {
            if (i++ >= n) return;
            var off = cam.position.clone().sub(c.target);
            var sph = new THREE.Spherical().setFromVector3(off);
            sph.theta += (dTheta || 0) / n;
            sph.phi = Math.max(0.15, Math.min(c.maxPolarAngle || 1.5, sph.phi + (dPhi || 0) / n));
            if (zoomK) sph.radius = Math.max(c.minDistance || 1, Math.min(c.maxDistance || 60, sph.radius * Math.pow(zoomK, 1 / n)));
            cam.position.copy(c.target).add(new THREE.Vector3().setFromSpherical(sph));
            c.update();
            requestAnimationFrame(step);
        })();
    }
    function diceCamReset() {
        var DCx = window.DC; if (!DCx || !DCx.camera || !DCx.controls || !diceCamHome) return;
        DCx.camera.position.copy(diceCamHome.pos); DCx.controls.target.copy(diceCamHome.target); DCx.controls.update();
    }

    function openDayInPlace(day) {
        focusedThing = null; focusedGemsWant = null;
        slabTermCmd = '\u25b3 day ' + day;
        if (typeof logEvent === 'function') logEvent('\u25b6 ' + slabTermCmd);
        if (current !== 'mylar' && current !== 'mylar_input') transitionTo('mylar');
        setSubject('slab');
        currentView = 'text';
        updateRb2Bar();
        var pane = document.querySelector('#rb2 .rb2-pane-mylar');
        if (pane) renderMylarPane(pane, 'slab', 'text');
    }

    // ── Hover sync — one hovered identity across every live lens ──────
    // Hovering a mesh in the fullscreen world highlights its twin in the
    // mylar pane's scene, and vice versa. Identity = the tip title.
    var HoverSync = {
        key: null, src: null, cbs: [],
        set: function (k, src) {
            if (this.key === k && this.src === src) return;
            this.key = k; this.src = src;
            this.cbs.forEach(function (cb) { try { cb(k, src); } catch (e) {} });
        },
        on: function (cb) { this.cbs.push(cb); }
    };

    // ── Mylar tip — one shared panel for every rollover ────────────────
    // Bottom quarter of the pane, semi-transparent. Hover: highlight the
    // mesh + show its info. Click: PIN the info (stays until another mesh
    // — or empty space — is clicked). Drags never pin.
    function tipInfoFor(obj) {
        var o = obj;
        while (o) {
            if (o.userData && o.userData.journeyRef && pickBest.point) {
                var jh = journeyHit(o, pickBest.point);
                if (jh) return journeyDayTip(jh);
            }
            if (o.userData && o.userData.tip) return o.userData.tip;
            if (o.userData && o.userData.ringName) return { title: o.userData.ringName, sub: 'ring' };
            o = o.parent;
        }
        var n = obj.name || (obj.parent && obj.parent.name) || '';
        var NAMES = {
            tank_past: ['Past tank', 'sealed days — solid glass'],
            tank_present: ['Present tank', 'open days — ghost glass'],
            ribbon: ['The Spiral', 'guide ribbon — the gaps ride it'],
            binding: ['Binding', 'the closed book rim'],
            bore: ['Bore', 'slab center'],
            rim: ['Lip', 'raised rolling edge'],
            slab: ['The Slab', 'tray — dice rest here']
        };
        if (NAMES[n]) return { title: NAMES[n][0], sub: NAMES[n][1] };
        // A bake's unnamed parts (Blender/Houdini defaults: 'Cylinder',
        // 'Cylinder_1', 'Cube.002' …) are the chamber's own vessel — name the
        // chamber, the same name a click already gives (Day 00561).
        if (/^(cylinder|cube|plane|circle|mesh|torus|sphere|object|disc|ring)([._ ]?\d+)*$/i.test(n) || !n) {
            var co = obj, ck = null;
            while (co && !ck) { ck = co.userData && co.userData.subjectKey; co = co.parent; }
            ck = ck || currentSubject;
            var cdef = (typeof PUCK_DEFS !== 'undefined' && PUCK_DEFS[ck]) || null;
            if (cdef) return { title: cdef.label || ck, sub: 'chamber vessel' };
        }
        // Baked vessel's OWN track node — hit when no live overlay arc
        // covers this exact point (thin/empty subtrees leave gaps in the
        // ring-tree overlay). This is the static Houdini bake's internal
        // naming, unrelated to the live ring hierarchy's depth — don't
        // phrase it like real ring data.
        if (n.indexOf('track_') === 0) return { title: 'Grimoire vessel', sub: 'baked structure — no ring at this point (track ' + n.slice(6) + ')' };
        if (n.indexOf('ring_') === 0) return { title: 'Level ' + n.slice(5), sub: 'hexcube dial ring' };
        if (n.indexOf('slab') === 0) return { title: 'The Slab', sub: 'tray' };
        return n ? { title: n, sub: '' } : null;
    }
    function attachMylarTip(state) {
        var container = state.container;
        if (!container || !state.renderer) return;
        state.tipEl = null;   // hover/pin info names itself on the bar (setBarHint)
        var ray = new THREE.Raycaster();
        var ndc = new THREE.Vector2(-2, -2);
        var hovered = null, pinned = null;
        var downAt = null, moved = 0;
        function setHighlight(obj, on) {
            if (!obj || !obj.isMesh) return;
            if (on) {
                if (obj.userData.__origMat) return;
                obj.userData.__origMat = obj.material;
                var mats = Array.isArray(obj.material) ? obj.material : [obj.material];
                var clones = mats.map(function (m) {
                    var c = m.clone();
                    if (c.emissive) c.emissiveIntensity = (c.emissiveIntensity || 0.2) * 2 + 0.25;
                    return c;
                });
                obj.material = Array.isArray(obj.material) ? clones : clones[0];
            } else if (obj.userData.__origMat) {
                var cl = obj.material;
                obj.material = obj.userData.__origMat;
                delete obj.userData.__origMat;
                (Array.isArray(cl) ? cl : [cl]).forEach(function (c) { try { c.dispose(); } catch (e) {} });
            }
        }
        // Selection = solid mesh + a wireframe twin, NOT a retint of the
        // mesh's own material. Its own color's L channel may already be
        // encoding real data (e.g. the spiral tiers' arc/segment identity)
        // — a selection indicator has no business overwriting that, so it
        // rides as a separate overlay object instead.
        function setWireframe(obj, on) {
            if (!obj || !obj.isMesh || !obj.geometry) return;
            if (on) {
                if (obj.userData.__wire) return;
                var wireGeo = new THREE.WireframeGeometry(obj.geometry);
                // depthTest:false + high renderOrder — coincident geometry
                // (wireframe sits exactly on the solid mesh's own surface)
                // z-fights against depthTest:true and can render invisible.
                // Always-on-top is also the more useful behavior for a
                // selection indicator: it should read even when occluded.
                var wireMat = new THREE.LineBasicMaterial({ color: HXC.num('084_20-0_116-219_5', 0x66ddff), transparent: true, opacity: 0.9, depthTest: false });
                var wire = new THREE.LineSegments(wireGeo, wireMat);
                wire.renderOrder = 999;
                wire.frustumCulled = false;
                obj.add(wire);
                obj.userData.__wire = wire;
            } else if (obj.userData.__wire) {
                obj.remove(obj.userData.__wire);
                obj.userData.__wire.geometry.dispose();
                obj.userData.__wire.material.dispose();
                delete obj.userData.__wire;
            }
        }
        // Anchor pulse — outline the wand cell(s) that drive the selected
        // mesh's color (data-ca matches userData.hxAnchor). A mesh with no
        // hxAnchor at all correctly pulses nothing — that's real signal
        // about anchor coverage, not a bug in this hookup (see ccr-declare).
        var pulsedAnchors = [];
        function pulseAnchor(obj, on) {
            pulsedAnchors.forEach(function (a) {
                document.querySelectorAll('.rb2-ck[data-ca="' + a + '"]').forEach(function (el) { el.classList.remove('rb2-ck-selected'); });
            });
            pulsedAnchors = [];
            if (!on || !obj || !obj.material) return;
            var mats = Array.isArray(obj.material) ? obj.material : [obj.material];
            mats.forEach(function (m) {
                var a = m && m.userData && m.userData.hxAnchor;
                if (a && pulsedAnchors.indexOf(a) === -1) pulsedAnchors.push(a);
            });
            pulsedAnchors.forEach(function (a) {
                document.querySelectorAll('.rb2-ck[data-ca="' + a + '"]').forEach(function (el) { el.classList.add('rb2-ck-selected'); });
            });
        }
        // A mesh that stands for a Thing (gap die, segment band, ring arc —
        // userData.doc) belongs to that Thing's own spaces, not the Runeboard
        // title (Day 00561, Hex): hover only highlights it, click opens it in
        // the Thing / GEMS lenses exactly like a feed card. Calendar meshes
        // (day gems, cycle tracks, today) are not Things and keep the bar.
        function docOf(obj) {
            var o = obj;
            while (o) { if (o.userData && o.userData.doc) return o.userData.doc; o = o.parent; }
            return null;
        }
        function show(info, isPin, obj) {
            if (!state.container || !state.container.isConnected) return;
            if (obj && docOf(obj)) { setBarHint(null, '', false); return; }
            setBarHint(info ? info.title : null, info ? info.sub : '', isPin);
        }
        function pick(e) {
            var r = state.renderer.domElement.getBoundingClientRect();
            ndc.x = ((e.clientX - r.left) / r.width) * 2 - 1;
            ndc.y = -((e.clientY - r.top) / r.height) * 2 + 1;
            ray.setFromCamera(ndc, state.camera);
            var hits = ray.intersectObjects(state.scene.children, true);
            return pickBest(hits);
        }
        var dom = state.renderer.domElement;
        dom.addEventListener('pointerdown', function (e) { downAt = [e.clientX, e.clientY]; moved = 0; });
        dom.addEventListener('pointermove', function (e) {
            if (downAt) moved += Math.abs(e.clientX - downAt[0]) + Math.abs(e.clientY - downAt[1]);
            var m = pick(e);
            if (m !== hovered) {
                if (hovered && hovered !== pinned) setHighlight(hovered, false);
                hovered = m;
                if (hovered) setHighlight(hovered, true);
                var ki = m ? tipInfoFor(m) : null;
                HoverSync.set(ki ? ki.title : null, state);
            }
            if (!pinned) show(m ? tipInfoFor(m) : null, false, m);
        });
        // Inbound sync — another lens hovered something; light our twin.
        var synced = null;
        HoverSync.on(function (k, src) {
            if (src === state) return;
            if (!state.container || !state.container.isConnected) return;
            if (synced && synced !== hovered && synced !== pinned) setHighlight(synced, false);
            synced = null;
            if (!k) { if (!pinned) show(hovered ? tipInfoFor(hovered) : null, false, hovered); return; }
            state.scene.traverse(function (o) {
                if (synced || !o.isMesh) return;
                var i = tipInfoFor(o);
                if (i && i.title === k) synced = o;
            });
            if (synced) { setHighlight(synced, true); if (!pinned) show(tipInfoFor(synced), false, synced); }
        });
        dom.addEventListener('click', function (e) {
            if (moved > 6) return;   // drag, not a pick
            var m = pick(e);
            if (pinned && pinned !== m) { if (pinned !== hovered) setHighlight(pinned, false); setWireframe(pinned, false); }
            pinned = m || null;
            if (pinned) {
                setHighlight(pinned, true);
                setWireframe(pinned, true);
                pulseAnchor(pinned, true);
                var pinDoc = docOf(pinned);
                if (pinDoc) { openThingInPlace(pinDoc); return; }
                var pinDay = journeyHit(pinned, pickBest.point);
                if (pinDay) { openDayInPlace(pinDay.day); return; }
                if (pinned.userData.day) { openDayInPlace(pinned.userData.day); return; }
                show(tipInfoFor(pinned), true, pinned);
                // Bring the color wand forward if a selected mesh actually
                // has an anchor to show and we're not already looking at it
                // — the whole point of the click-to-select is discovery, so
                // don't make the user separately remember to switch layers.
                if (pulsedAnchors.length && currentLayer !== 'color') {
                    currentLayer = 'color';
                    applyLayer('color', true);
                }
            } else {
                pulseAnchor(null, false);
                show(hovered ? tipInfoFor(hovered) : null, false, hovered);
            }
        });
    }

    function initGlbThing(container, subject, focused, glbFlat) {
        if (!container) return;
        loadGLTFStack(function () {
            if (!window.THREE || !THREE.GLTFLoader) {
                container.innerHTML = '<div class="rb2-mylar-loading">3D loader unavailable</div>';
                return;
            }
            teardown3D();
            var w = container.clientWidth || 360, h = container.clientHeight || 360;
            var scene = HXC.track(new THREE.Scene());
            var cam = new THREE.PerspectiveCamera(45, w / h, 0.01, 1000);
            cam.position.set(0, 0.6, 3);
            var renderer = new THREE.WebGLRenderer({ alpha: true, antialias: true });
            applyStudioLook(renderer, scene);   // tone curve + studio reflections + light balance
            renderer.setPixelRatio(window.devicePixelRatio || 1);
            renderer.setSize(w, h);
            renderer.setClearColor(HXC.num('grey-1', 0x020202), 0);
            container.innerHTML = '';
            container.appendChild(renderer.domElement);
            scene.add(new THREE.AmbientLight(HXC.num('grey-11', 0xffffff), 0.7));
            var dl = new THREE.DirectionalLight(HXC.num('grey-11', 0xffffff), 0.8);
            dl.position.set(2, 3, 2); scene.add(dl);
            var controls = new THREE.OrbitControls(cam, renderer.domElement);
            controls.enableDamping = true; controls.enablePan = false;
            // The subject's puck — the model rests on it (things rest on the Slab).
            var PUCK_TOP = 0.15;
            // SubuGlass's own division is a full tank — under its baked GLB
            // twin that reads as a double render. Instead the slab nests IN
            // the tank's hole, scaled to fit through it.
            var puckSubject = (subject === 'subuglass' || subject === 'grimoire' || subject === 'hexcube') ? 'slab' : subject;
            var puck = (typeof buildDivisionGroup === 'function')
                ? buildDivisionGroup(puckSubject, PUCK_DEFS[puckSubject] || PUCK_DEFS.slab) : null;
            if (puck) {
                if (subject === 'subuglass' || subject === 'grimoire' || subject === 'hexcube') { puck.scale.setScalar(0.7); PUCK_TOP = 0.02; }
                scene.add(puck);
            }
            // Column chambers stand taller — start the camera further back.
            if (subject === 'forge' || subject === 'pulse' || subject === 'spiral') cam.position.set(0, 1.5, 4.6);
            else cam.position.set(0, 1.1, 3.2);
            controls.target.set(0, 0.5, 0);
            threedState = { container: container, renderer: renderer, camera: cam, scene: scene, controls: controls, raf: null, glbSubject: subject };
            applyLensCamera(threedState, !!glbFlat);
            Lmnl3D.attach(threedState);
            attachMylarTip(threedState);
            function addGroup(group) {
                // Scale to fit, center on X/Z, and rest its base on the puck top.
                var box = new THREE.Box3().setFromObject(group);
                var size = box.getSize(new THREE.Vector3());
                var maxDim = Math.max(size.x, size.y, size.z) || 1;
                group.scale.setScalar(1.5 / maxDim);
                var box2 = new THREE.Box3().setFromObject(group);
                var c2 = box2.getCenter(new THREE.Vector3());
                group.position.x -= c2.x;
                group.position.z -= c2.z;
                group.position.y += (PUCK_TOP - box2.min.y);
                scene.add(group);
            }
            // On failure keep the puck (don't wipe the scene) — just log.
            function fail(e) { try { console.warn('GLB load:', e); } catch (x) {} }
            // Mount a resolved GLB scene: lay-flat first (houdini-grammar
            // bakes), THEN grow the live gems — they're authored in the bake
            // frame and must not be re-rotated.
            function mountGlb(g) {
                tuneLoadedMeshes(g, subject === 'subuglass' || subject === 'slab' || subject === 'spiral' || subject === 'grimoire' || subject === 'hexcube', subject);
                if (subject === 'hexcube') hcAssemble(g);
                // Live gems ride the baked vessel — the bake is the grammar,
                // the census is the state.
                if (subject === 'subuglass') overlaySubuGlobs(g);
                // The journey stack is horizontal pucks on the totem axis — mount it on
                // the puck (world frame), not inside the bake's own XY-plane frame.
                if (subject === 'subuglass') hydrateJourneyStack(puck || g, true, false, true);
                if (subject === 'grimoire') overlayGrimoireRings(g);
                // Spiral's dice/bands come from an async fetch -- await it
                // before mounting so addGroup(g) never runs on a still-empty
                // g (same race fixed in bakeTotemLayer's World Totem path).
                // Grimoire rides the same ribbon, sourced from its own ring
                // tree via fetchGrimoireSpiralData -- spiral-first, before
                // the real concentric-ring display.
                var spiralReady = (subject === 'spiral')
                    ? hydrateSpiralDice(g.getObjectByName('ribbon') || g, true)
                    : (subject === 'grimoire')
                        ? hydrateSpiralDice(g.getObjectByName('ribbon') || g, true, fetchGrimoireSpiralData)
                        : (subject === 'pulse')
                            ? hydrateTimeSpiralDice(g.getObjectByName('ribbon') || g, true, fetchPulseTimeSpiralData)
                            : Promise.resolve();
                (spiralReady || Promise.resolve()).then(function () {
                    addGroup(g);
                    setTimeout(retintScenes, 50);
                    Lmnl3D.refresh();
                });
            }
            var fg0 = (focused && focused.gem_values) || {};
            var focusedIsAsset = (fg0.ruby && (fg0.ruby.format === 'glb' || fg0.ruby.format === 'gltf')) || fg0.sapphire === 'asset';
            if (!focusedIsAsset) {
                // Subject bake — clone the pre-parsed template (prewarmed
                // after first paint, so this is instant).
                bakedTemplate(subject)
                    .then(function (tpl) {
                        if (tpl) { mountGlb(cloneBake(tpl.scene)); return; }
                        // No baked asset for this subject (real on any
                        // instance that never had one impressed) — spiral's
                        // content was always meant to be procedural, not
                        // baked-only (buildDivisionGroup's own 'spiral' case
                        // calls hydrateSpiralDice, but that branch is dead
                        // here since puckSubject forces 'slab' styling for
                        // spiral's container). Hydrate directly onto the
                        // puck, already stably mounted via scene.add(puck)
                        // above, so there's no race to lose this time.
                        if (subject === 'grimoire' && puck) hydrateSpiralDice(puck, true, fetchGrimoireSpiralData);
                        // Docked pane has no procedural fallback for
                        // subuglass at all otherwise (unlike buildDivisionGroup's
                        // own 'subuglass' case, used by the fullscreen totem's
                        // fillProcedural) -- no baked asset means puck gets
                        // nothing added here, genuinely blank on any instance
                        // without the real bake (Vacuum, Atomize).
                        if (subject === 'subuglass' && puck) hydrateJourneyStack(puck, true, false, true);
                    })
                    .catch(fail);
            } else {
                // A focused GLB asset Thing — parse its own body directly.
                resolveSubjectAsset(subject, focused)
                    .then(function (t) {
                        if (!t) return;  // no GLB — puck only
                        var _g = t.gem_values || {};
                        var p = _g.turquoise || _g.pearl || {};
                        if (!p.body) return;
                        new THREE.GLTFLoader().parse(b64ToArrayBuffer(p.body), '',
                            function (gltf) { mountGlb(gltf.scene); }, fail);
                    })
                    .catch(fail);
            }
            (function loop() {
                if (!threedState || threedState.scene !== scene) return;
                if (!container.isConnected) { teardown3D(); return; }
                var cw = container.clientWidth, ch = container.clientHeight;
                if (cw && ch && (renderer.domElement.width !== Math.round(cw * (window.devicePixelRatio || 1)) ||
                    renderer.domElement.height !== Math.round(ch * (window.devicePixelRatio || 1)))) {
                    renderer.setSize(cw, ch, false); cam.aspect = cw / ch; cam.updateProjectionMatrix();
                }
                controls.update();
                renderer.render(scene, cam);
                threedState.raf = requestAnimationFrame(loop);
            })();
        });
    }

    function teardown3D() {
        if (!threedState) return;
        Lmnl3D.clearPanelFor(threedState);
        if (threedState.raf) cancelAnimationFrame(threedState.raf);
        if (threedState.renderer) threedState.renderer.dispose();
        threedState = null;
    }
    function notifyThreeJsResize() {
        if (!threedState || !threedState.container || !threedState.renderer) return;
        var c = threedState.container;
        var cw = c.clientWidth, ch = c.clientHeight;
        if (!cw || !ch) return;
        threedState.renderer.setSize(cw, ch, false);
        if (threedState.camera) {
            threedState.camera.aspect = cw / ch;
            threedState.camera.updateProjectionMatrix();
        }
        threedState.renderer.render(threedState.scene, threedState.camera);
    }

    // ── LMNL · 3D x-ray ───────────────────────────────────────────────────────
    // The revival of `lmnl` (removed in the RB2 redesign): an OVERLAY that reveals
    // the structure of whatever 3D is showing — wireframe + live lighting control.
    // Not navigation. Activated by ?lmnl / ?lmnl=3d (window.__lmnl3d). Attaches to
    // any scene state {container, scene, camera, renderer, controls?} — works on
    // both the in-runeboard pane (threedState) and the fullscreen totem (worldTotem).
    var Lmnl3D = (function () {
        var panel = null, activeState = null;
        function meshMats(o) { return Array.isArray(o.material) ? o.material : [o.material]; }
        function setWireframe(scene, on) {
            if (!scene) return;
            scene.traverse(function (o) {
                if (!o.isMesh || !o.material) return;
                meshMats(o).forEach(function (m) {
                    if (!m) return;
                    if (on) { if (m.__lmnlWire === undefined) m.__lmnlWire = !!m.wireframe; m.wireframe = true; }
                    else if (m.__lmnlWire !== undefined) { m.wireframe = m.__lmnlWire; delete m.__lmnlWire; }
                });
            });
        }
        function lights(scene) { var ls = []; if (scene) scene.traverse(function (o) { if (o.isLight) ls.push(o); }); return ls; }
        function lightLabel(l, i) {
            var t = l.type ? l.type.replace('Light', '') : 'Light';
            return t.toLowerCase() + (i != null ? ' ' + (i + 1) : '');
        }
        function buildPanel(state) {
            var ls = lights(state.scene);
            var p = document.createElement('div');
            p.className = 'rb2-lmnl-panel';
            var rows = '<div class="rb2-lmnl-head">🔦 LMNL · 3D x-ray</div>' +
                '<label class="rb2-lmnl-row"><input type="checkbox" data-lmnl="wire" checked> wireframe</label>';
            ls.forEach(function (l, i) {
                rows += '<label class="rb2-lmnl-row"><span>' + lightLabel(l, i) + '</span>' +
                    '<input type="range" min="0" max="2" step="0.05" value="' + (l.intensity != null ? l.intensity : 1) +
                    '" data-lmnl="light" data-idx="' + i + '"></label>';
            });
            rows += '<button class="rb2-lmnl-reset" data-lmnl="reset">reset camera</button>';
            p.innerHTML = rows;
            p.addEventListener('input', function (e) {
                var k = e.target.getAttribute('data-lmnl');
                if (k === 'wire') setWireframe(state.scene, e.target.checked);
                else if (k === 'light') {
                    var li = ls[parseInt(e.target.getAttribute('data-idx'), 10)];
                    if (li) li.intensity = parseFloat(e.target.value);
                }
            });
            p.addEventListener('click', function (e) {
                if (e.target.getAttribute('data-lmnl') !== 'reset') return;
                if (state.controls && state.controls.reset) state.controls.reset();
            });
            var host = state.container || document.body;
            // Anchor the absolute panel to the surface, not some distant ancestor.
            if (host !== document.body && getComputedStyle(host).position === 'static') {
                host.style.position = 'relative';
            }
            host.appendChild(p);
            return p;
        }
        function attach(state) {
            if (!window.__lmnl3d || !state || !state.scene) return;
            detach();
            activeState = state;
            setWireframe(state.scene, true);
            panel = buildPanel(state);
        }
        function detach() {
            if (activeState && activeState.scene) setWireframe(activeState.scene, false);
            if (panel) { try { panel.remove(); } catch (e) {} panel = null; }
            activeState = null;
        }
        // Re-apply wireframe to the active scene (after async geometry like GLBs load).
        function refresh() { if (activeState && activeState.scene) setWireframe(activeState.scene, true); }
        // Clear our panel on teardown only if it belongs to the state being torn down.
        function clearPanelFor(state) { if (activeState === state) detach(); }
        return { attach: attach, detach: detach, refresh: refresh, clearPanelFor: clearPanelFor };
    })();

    // ── Spectraglyph mylar — embeds the 3x3 gem wisps Three.js scene ──
    // Uses window.SpectraGlyph (init-spectraglyph chip) when present;
    // falls back to a placeholder if the chip isn't loaded on this page.
    var spectraState = null;
    function teardownSpectra() {
        if (!spectraState) return;
        if (spectraState.raf) cancelAnimationFrame(spectraState.raf);
        if (spectraState.renderer) spectraState.renderer.dispose();
        spectraState = null;
    }
    function initSpectraScene(container) {
        if (!window.THREE || !container) return;
        teardownSpectra();
        var w = container.clientWidth || 360, h = container.clientHeight || 360;
        var scene = HXC.track(new THREE.Scene());
        scene.background = null;
        var cam = new THREE.PerspectiveCamera(45, w / h, 0.1, 100);
        cam.position.set(0, 0, 12);
        var renderer = new THREE.WebGLRenderer({ alpha: true, antialias: true });
        applyStudioLook(renderer, scene);   // tone curve + studio reflections + light balance
        renderer.setPixelRatio(window.devicePixelRatio || 1);
        renderer.setSize(w, h);
        renderer.setClearColor(HXC.num('grey-1', 0x020202), 0);
        container.innerHTML = '';
        container.appendChild(renderer.domElement);
        // Minimal lighting so wisp shells are visible.
        scene.add(new THREE.AmbientLight(HXC.num('grey-11', 0xffffff), 0.55));
        var dl = new THREE.DirectionalLight(HXC.num('grey-11', 0xffffff), 0.5);
        dl.position.set(2, 3, 4); scene.add(dl);
        var hasSpectra = !!(window.SpectraGlyph && typeof window.SpectraGlyph.init === 'function');
        if (hasSpectra) {
            try { window.SpectraGlyph.init(scene); } catch (e) { hasSpectra = false; }
        }
        spectraState = { renderer: renderer, scene: scene, camera: cam,
                         container: container, hasSpectra: hasSpectra, t0: performance.now(), raf: 0 };
        function tick(now) {
            if (!spectraState || spectraState.renderer !== renderer) return;
            var dt = (now - spectraState.t0) / 1000; spectraState.t0 = now;
            // Resize-on-the-fly so the scene scales with the pill state.
            var cw = container.clientWidth, ch = container.clientHeight;
            if (cw && ch && (renderer.domElement.width !== cw * (window.devicePixelRatio || 1) ||
                             renderer.domElement.height !== ch * (window.devicePixelRatio || 1))) {
                renderer.setSize(cw, ch, false);
                cam.aspect = cw / ch; cam.updateProjectionMatrix();
            }
            var energy = (window.AudioReactor && window.AudioReactor.active)
                ? window.AudioReactor.getTotalEnergy() : 0;
            if (hasSpectra && window.SpectraGlyph.update) {
                try { window.SpectraGlyph.update(dt, energy); } catch (e) {}
            }
            renderer.render(scene, cam);
            updateSpectraMeta();
            spectraState.raf = requestAnimationFrame(tick);
        }
        spectraState.raf = requestAnimationFrame(tick);
    }
    function updateSpectraMeta() {
        var rb = document.getElementById('rb2');
        if (!rb) return;
        var meta = rb.querySelector('.rb2-spectra-meta');
        if (!meta) return;
        var ar = window.AudioReactor;
        if (!ar || !ar.active) {
            meta.innerHTML = '<span class="rb2-spectra-dim">audio: off — click to open mic</span>';
            return;
        }
        var bands = ['X','S','P','O','R','A','T','C','E'];
        var html = '';
        for (var i = 0; i < bands.length; i++) {
            var e = (ar.getBandEnergy && ar.getBandEnergy(i, 9)) || 0;
            var pct = Math.min(100, Math.round(e * 100));
            html += '<span class="rb2-spectra-band">' + bands[i] +
                    '<span class="rb2-spectra-bar" style="width:' + pct + '%"></span>' +
                    '</span>';
        }
        meta.innerHTML = html;
    }
    // Video attach — handles both live HLS streams (.m3u8) and filesystem
    // sources (.mp4/.webm/.mov/.ogg). HLS needs hls.js (or native on Safari);
    // filesystem files play natively via <video src>.
    var hlsLoading = false;
    var HLS_URL = 'https://cdn.jsdelivr.net/npm/hls.js@1/dist/hls.min.js';
    function attachVideo(videoEl, src) {
        var isHls = src.toLowerCase().indexOf('.m3u8') > -1;
        if (!isHls) {
            // Filesystem / progressive file — browser plays directly.
            videoEl.src = src;
            return;
        }
        function go() {
            if (window.Hls && window.Hls.isSupported()) {
                var hls = new window.Hls();
                hls.loadSource(src);
                hls.attachMedia(videoEl);
            } else if (videoEl.canPlayType('application/vnd.apple.mpegurl')) {
                videoEl.src = src; // Safari native HLS
            }
        }
        if (window.Hls) { go(); return; }
        if (hlsLoading) { setTimeout(function () { attachVideo(videoEl, src); }, 100); return; }
        hlsLoading = true;
        var s = document.createElement('script');
        s.src = HLS_URL;
        s.onload = function () { hlsLoading = false; go(); };
        s.onerror = function () { hlsLoading = false; };
        document.head.appendChild(s);
    }
    function sapphireColor(s) {
        var m = {
            being: HXC.num('078_11-0_092-219_2', 0x6ec6e0), video: HXC.num('068_06-0_152-040_0', 0xe5734a), scroll: HXC.num('051_68-0_215-321_2', 0x9c27b0),
            chip: HXC.num('073_53-0_141-144_0', 0x6ec06e), ring: HXC.num('062_11-0_188-316_0', 0xb15bd1), temple: HXC.num('084_42-0_172-084_9', 0xffc107),
            'mesh-node': HXC.num('069_32-0_114-183_1', 0x2bb3a3)
        };
        return m[s] || HXC.num('grey-9', 0xc3c3c3);
    }
    function init3D(container) {
        if (!window.THREE) return;
        teardown3D();
        var W = container.clientWidth || 320;
        var H = container.clientHeight || 280;
        var renderer = new THREE.WebGLRenderer({ antialias: true, alpha: true });
        renderer.setPixelRatio(window.devicePixelRatio || 1);
        renderer.setSize(W, H);
        renderer.setClearColor(HXC.num('grey-1', 0x020202), 0);
        container.appendChild(renderer.domElement);
        var scene = HXC.track(new THREE.Scene());
        applyStudioLook(renderer, scene);   // tone curve + studio reflections + light balance
        var camera = new THREE.PerspectiveCamera(45, W / H, 0.1, 100);
        camera.position.z = 4;
        var geom = new THREE.IcosahedronGeometry(1.1, 0);
        var mat = new THREE.MeshStandardMaterial({ color: HXC.num('grey-9', 0xc3c3c3), flatShading: true, metalness: 0.2, roughness: 0.6 });
        var mesh = new THREE.Mesh(geom, mat);
        scene.add(mesh);
        var key = new THREE.DirectionalLight(HXC.num('grey-11', 0xffffff), 1.2);
        key.position.set(2, 3, 2);
        scene.add(key);
        scene.add(new THREE.AmbientLight(HXC.num('052_14-0_024-181_2', 0x5b6e6a), 0.7));
        threedState = { renderer: renderer, scene: scene, camera: camera, mesh: mesh, container: container };
        Lmnl3D.attach(threedState);
        update3DFromFocused();
        function loop() {
            if (!threedState) return;
            if (!container.isConnected) { teardown3D(); return; }
            threedState.mesh.rotation.x += 0.006;
            threedState.mesh.rotation.y += 0.009;
            renderer.render(scene, camera);
            threedState.raf = requestAnimationFrame(loop);
        }
        loop();
    }
    function update3DFromFocused() {
        if (!threedState || !threedState.mesh) return;
        var g = (focusedThing && focusedThing.gem_values) || {};
        threedState.mesh.material.color.setHex(sapphireColor(g.sapphire));
    }

    // ── Cosmostack pucks ──────────────────────────────────────────────
    // Cylinder pucks — metallic rim, frosted glass faces, glowing core.
    // CylinderGeometry group order: 0=side(rim), 1=top(glass), 2=bottom(glass).
    var PUCK_DEFS = {
        portal:   { label: 'Portal',    rim: HXC.num('chamber-portal-rim', 0x2e8aa0), glass: HXC.num('chamber-portal-glass', 0x4ab8d0), core: HXC.num('chamber-portal-core', 0x4ab8d0) },
        subuglass:{ label: 'SubuGlass', rim: HXC.num('chamber-subuglass-rim', 0x4ab8d0), glass: HXC.num('chamber-subuglass-glass', 0x7eddf0), core: HXC.num('chamber-subuglass-core', 0x00d4ff) },
        subu:     { label: 'SubuGlass', rim: HXC.num('chamber-subuglass-rim', 0x4ab8d0), glass: HXC.num('chamber-subuglass-glass', 0x7eddf0), core: HXC.num('chamber-subuglass-core', 0x00d4ff) },
        pulse:    { label: 'Pulse',     rim: HXC.num('chamber-pulse-rim', 0x9966cc), glass: HXC.num('chamber-pulse-glass', 0xbb88ee), core: HXC.num('chamber-pulse-core', 0xcc88ff) },
        cycles:   { label: 'Cycles',    rim: HXC.num('chamber-cycles-rim', 0x33996a), glass: HXC.num('chamber-cycles-glass', 0x55bb88), core: HXC.num('chamber-cycles-core', 0x44ffaa) },
        forge:    { label: 'Forge',     rim: HXC.num('chamber-forge-rim', 0xcc4422), glass: HXC.num('chamber-forge-glass', 0xee6644), core: HXC.num('chamber-forge-core', 0xff5533) },
        state:    { label: 'State',     rim: HXC.num('chamber-state-rim', 0x557799), glass: HXC.num('chamber-state-glass', 0x7799bb), core: HXC.num('chamber-state-core', 0x88aadd) },
        grimoire: { label: 'Grimoire',  rim: HXC.num('chamber-grimoire-rim', 0xbb9944), glass: HXC.num('chamber-grimoire-glass', 0xddbb66), core: HXC.num('chamber-grimoire-core', 0xeedd88) },
        ache:     { label: 'Achecloud', rim: HXC.num('chamber-ache-rim', 0x8866aa), glass: HXC.num('chamber-ache-glass', 0xaa88cc), core: HXC.num('chamber-ache-core', 0xccaaee) },
        hexcube:  { label: 'HexCube',   rim: HXC.num('chamber-hexcube-rim', 0x2244bb), glass: HXC.num('chamber-hexcube-glass', 0x4466dd), core: HXC.num('chamber-hexcube-core', 0x5577ff) },
        slab:     { label: 'The Slab',  rim: HXC.num('chamber-slab-rim', 0x445566), glass: HXC.num('chamber-slab-glass', 0x6677aa), core: HXC.num('chamber-slab-core', 0x8899cc) },
        spiral:   { label: 'The Spiral', rim: HXC.num('chamber-spiral-rim', 0xc3c3c3), glass: HXC.num('chamber-spiral-glass', 0xe1e1e1), core: HXC.num('chamber-spiral-core', 0xe1e1e1) },
    };

    function initPuck(container, def, subjectKey, flat) {
        if (!window.THREE || !container) return;
        teardown3D();
        var W = container.clientWidth || 320;
        var H = container.clientHeight || 280;

        var renderer = new THREE.WebGLRenderer({ antialias: true, alpha: true });
        renderer.setPixelRatio(window.devicePixelRatio || 1);
        renderer.setSize(W, H);
        renderer.setClearColor(HXC.num('grey-1', 0x020202), 0);
        container.innerHTML = '';
        container.appendChild(renderer.domElement);

        var scene = HXC.track(new THREE.Scene());
        applyStudioLook(renderer, scene);   // tone curve + studio reflections + light balance
        // One perspective camera, two stances. The 2D lens is the same
        // camera pushed overhead with a narrow FOV — the perspective is
        // enforced flat — so switching lenses is a continuous camera
        // move, never a rebuild.
        var camera = new THREE.PerspectiveCamera(flat ? 16 : 34, W / H, 0.1, 100);
        // Column chambers (Day 00561) stand tall — aim at the column's middle.
        var tallCol = (subjectKey === 'forge' || subjectKey === 'pulse' || subjectKey === 'spiral');
        if (flat) camera.position.set(0, 9.5, 0.9);
        else if (tallCol) camera.position.set(0, 2.0, 4.9);
        else camera.position.set(0, 1.6, 4.2);
        camera.lookAt(0, tallCol && !flat ? 0.4 : 0, 0);

        // Division geometry — the single artifact, alone in its space.
        var puck = buildDivisionGroup(subjectKey || 'portal', def);
        scene.add(puck);

        // Cosmoscale (Day 425) — REPLACES the old per-body smooth
        // progress-arc (removed above in case 'pulse') with per-instance
        // ticked rings for all six bodies, at the exact same radii the
        // old rings used. CLI→command→json→math→3D, built tonight.
        // (Day 00561: the Pulse column — buildDivisionGroup 'pulse' — carries
        // every cycle's instances now; Cosmoscale's ticked rings would draw a
        // second Pulse over it.)

        // Inner core glow — flat disc, visible through washer holes
        var coreGeom = new THREE.CylinderGeometry(0.45, 0.45, 0.004, 48);
        var coreMat = new THREE.MeshBasicMaterial({
            color: def.core,
            transparent: true,
            opacity: 0.52,
            blending: THREE.AdditiveBlending,
            depthWrite: false
        });
        var core = new THREE.Mesh(coreGeom, coreMat);
        core.position.y = -0.04;
        scene.add(core);

        // Clean-room lighting — high-key, even, white from everywhere;
        // the chrome rims and glass read brilliant instead of moody.
        scene.add(new THREE.AmbientLight(HXC.num('grey-11', 0xffffff), 0.55));
        scene.add(new THREE.HemisphereLight(HXC.num('grey-11', 0xffffff), HXC.num('grey-9', 0xb8c4c0), 0.85));
        var key = new THREE.DirectionalLight(HXC.num('grey-11', 0xffffff), 1.3);
        key.position.set(2.5, 5, 3);
        scene.add(key);
        var fillL = new THREE.DirectionalLight(HXC.num('grey-11', 0xffffff), 0.55);
        fillL.position.set(-4, 2, 1);
        scene.add(fillL);
        var fillB = new THREE.DirectionalLight(HXC.num('grey-11', 0xffffff), 0.45);
        fillB.position.set(0, 3, -4);
        scene.add(fillB);
        var fillPt = new THREE.PointLight(def.core, 1.2, 7);
        fillPt.position.set(0, 0.5, 0);
        scene.add(fillPt);

        var mouseState = { down: false, startX: 0, startY: 0 };
        var cameraEuler = { x: 0, y: 0 };
        var orbitDist = 4.2, overheadDist = 9.5;

        threedState = { renderer: renderer, scene: scene, camera: camera,
                        mesh: puck, core: core, subject: subjectKey || 'portal',
                        lensFlat: !!flat, container: container, raf: 0 };
        Lmnl3D.attach(threedState);
        attachMylarTip(threedState);

        // Scroll = zoom (dolly either stance) — never the page.
        renderer.domElement.addEventListener('wheel', function (e) {
            e.preventDefault();
            var f = 1 + e.deltaY * 0.0012;
            if (threedState && threedState.lensFlat) {
                overheadDist = Math.max(5.0, Math.min(16.0, overheadDist * f));
            } else {
                orbitDist = Math.max(2.0, Math.min(9.0, orbitDist * f));
            }
        }, { passive: false });

        // Pointer events (not mouse) so touch drags orbit the camera too —
        // mouse-only listeners here meant touch drags on mobile fell through
        // as unhandled native gestures, which the page's own document-level
        // touch/scroll listeners (drag-to-lift cards, infinite-scroll) then
        // picked up instead: the "interacting with the feed layer" bug.
        // touch-action: none stops the browser claiming the gesture for
        // panning/scrolling before JS ever sees it.
        renderer.domElement.style.touchAction = 'none';

        // Look — drag orbits the camera (3D) or spins the artifact (2D)
        renderer.domElement.addEventListener('pointermove', function(e) {
            if (!mouseState.down) return;
            e.preventDefault();
            var dx = (e.clientX - mouseState.startX) * 0.008;
            var dy = (e.clientY - mouseState.startY) * 0.005;
            if (threedState && threedState.lensFlat) {
                (threedState.mesh || puck).rotation.y += dx;
            } else {
                cameraEuler.y += dx;
                cameraEuler.x += dy;
                cameraEuler.x = Math.max(-Math.PI * 0.45, Math.min(Math.PI * 0.45, cameraEuler.x));
            }
            mouseState.startX = e.clientX;
            mouseState.startY = e.clientY;
        });

        renderer.domElement.addEventListener('pointerdown', function(e) {
            mouseState.down = true;
            mouseState.startX = e.clientX;
            mouseState.startY = e.clientY;
            if (renderer.domElement.setPointerCapture) {
                try { renderer.domElement.setPointerCapture(e.pointerId); } catch (_) {}
            }
        });

        renderer.domElement.addEventListener('pointerup', function(e) {
            mouseState.down = false;
        });
        renderer.domElement.addEventListener('pointercancel', function(e) {
            mouseState.down = false;
        });
        renderer.domElement.addEventListener('pointerleave', function(e) {
            // Only mouse actually "leaves" mid-drag while still down (touch
            // is captured via setPointerCapture above and won't fire this).
            if (e.pointerType === 'mouse') mouseState.down = false;
        });
        document.addEventListener('pointerup', function(e) {
            if (mouseState.down) mouseState.down = false;
        });

        renderer.domElement.addEventListener('click', function(e) {
            // Select — log or dispatch event on click
            console.log('[puck click] subject=' + currentSubject);
            // Can wire to setSubject() or other action here
        });

        function loop() {
            if (!threedState) return;
            if (!container.isConnected) { teardown3D(); return; }
            var cw = container.clientWidth, ch = container.clientHeight;
            if (cw && ch) {
                var dpr = window.devicePixelRatio || 1;
                if (renderer.domElement.width !== Math.round(cw * dpr) ||
                    renderer.domElement.height !== Math.round(ch * dpr)) {
                    renderer.setSize(cw, ch, false);
                    camera.aspect = cw / ch;
                    camera.updateProjectionMatrix();
                }
            }

            // The camera eases toward its lens stance: overhead narrow-FOV
            // (2D, enforced flat) or the orbit (3D). Flipping the lens is
            // just a change of target — the move is continuous.
            var tX, tY, tZ, tFov;
            if (threedState.lensFlat) {
                tX = 0; tY = overheadDist; tZ = overheadDist * 0.095; tFov = 16;
            } else {
                tX = Math.sin(cameraEuler.y) * orbitDist;
                tY = (1.6 + Math.sin(cameraEuler.x) * 2.0) * (orbitDist / 4.2);
                tZ = Math.cos(cameraEuler.y) * orbitDist;
                tFov = 34;
            }
            camera.position.x += (tX - camera.position.x) * 0.09;
            camera.position.y += (tY - camera.position.y) * 0.09;
            camera.position.z += (tZ - camera.position.z) * 0.09;
            if (Math.abs(camera.fov - tFov) > 0.05) {
                camera.fov += (tFov - camera.fov) * 0.09;
                camera.updateProjectionMatrix();
            }
            camera.lookAt(0, 0, 0);

            var m = threedState.mesh || puck;
            m.rotation.y += 0.004;
            if (m.userData.beat && !m.userData.swapping) {
                m.scale.setScalar(1 + 0.04 * Math.sin(Date.now() * 0.0045));
            }
            core.rotation.y -= 0.0015;
            renderer.render(scene, camera);
            threedState.raf = requestAnimationFrame(loop);
        }
        loop();
    }

    // Swap the artifact in place — the Mylar just changes views, no cut:
    // the old geometry recedes while the new one grows out of the same
    // space, the core glow re-tints, and the camera never blinks.
    function swapArtifact(def, subjectKey) {
        if (!threedState || !threedState.scene || !window.THREE) return false;
        if (threedState.subject === subjectKey) return true;
        var scene = threedState.scene;
        var old = threedState.mesh;
        var next = buildDivisionGroup(subjectKey, def);
        next.scale.setScalar(0.01);
        next.userData.swapping = true;
        if (old) next.rotation.y = old.rotation.y;
        scene.add(next);
        threedState.mesh = next;
        threedState.subject = subjectKey;
        if (threedState.core) threedState.core.material.color.copy(greyOf(def.core));
        var t0 = Date.now(), DUR = 420;
        (function step() {
            if (!threedState || threedState.mesh !== next) { if (old && old.parent) old.parent.remove(old); return; }
            var k = Math.min(1, (Date.now() - t0) / DUR);
            var e = 1 - Math.pow(1 - k, 3);
            next.scale.setScalar(0.01 + 0.99 * e);
            if (old) old.scale.setScalar(Math.max(0.01, 1 - e));
            if (k < 1) { requestAnimationFrame(step); return; }
            next.userData.swapping = false;
            if (old && old.parent) old.parent.remove(old);
        })();
        return true;
    }

    // ── Division geometry — the shape vocabulary of the world ─────────
    // Every division is a washer or a puck on a shared axis; they nest.
    // R=1.35 outer, r=0.55 hole, H=0.22 — the Slab puck fits every hole.
    function washerGeo(Ro, Ri, h, a0, a1) {
        var shape;
        if ((a1 - a0) >= Math.PI * 2 - 0.001) {
            shape = new THREE.Shape();
            shape.absarc(0, 0, Ro, 0, Math.PI * 2, false);
            var hole = new THREE.Path();
            hole.absarc(0, 0, Ri, 0, Math.PI * 2, true);
            shape.holes.push(hole);
        } else {
            shape = new THREE.Shape();
            shape.moveTo(Math.cos(a0) * Ro, Math.sin(a0) * Ro);
            shape.absarc(0, 0, Ro, a0, a1, false);
            shape.lineTo(Math.cos(a1) * Ri, Math.sin(a1) * Ri);
            shape.absarc(0, 0, Ri, a1, a0, true);
            shape.closePath();
        }
        var g = new THREE.ExtrudeGeometry(shape, { depth: h, bevelEnabled: false, curveSegments: 48 });
        g.rotateX(-Math.PI / 2);
        g.translate(0, -h / 2, 0);
        return g;
    }

    function spiralGeo(R0, R1, turns, w, h) {
        var s = new THREE.Shape(), N = 160, i, t, a, rad;
        for (i = 0; i <= N; i++) {
            t = i / N; a = t * turns * Math.PI * 2; rad = R0 - (R0 - R1) * t;
            var x = Math.cos(a) * (rad + w / 2), y = Math.sin(a) * (rad + w / 2);
            if (i === 0) s.moveTo(x, y); else s.lineTo(x, y);
        }
        for (i = N; i >= 0; i--) {
            t = i / N; a = t * turns * Math.PI * 2; rad = R0 - (R0 - R1) * t;
            s.lineTo(Math.cos(a) * (rad - w / 2), Math.sin(a) * (rad - w / 2));
        }
        s.closePath();
        var g = new THREE.ExtrudeGeometry(s, { depth: h, bevelEnabled: false, curveSegments: 24 });
        g.rotateX(-Math.PI / 2);
        g.translate(0, -h / 2, 0);
        return g;
    }

    // ── Subu glob census — the one source of glob truth ────────────────
    // The glass shows ONE calendar (the DAW's selected journey) cut by ONE
    // cycle (the lens): ☽ Moon → a gem per lunation, ☿ Mercury → per 88 d,
    // ♄ Saturn → one, ☉ → every day a subu. The live cycle is cracked open
    // into past / today / future. Journey + cycles come from Portal
    // (/api/pulse/journeys — journeys and cycles are Things, mig 017); until
    // it answers, the built-in calendar and a 29.5-day Moon stand in.
    // Shared by the procedural washer AND the baked-GLB overlay so the
    // lenses can't drift. (Day 00561: was megas of 365 — ~28 gems — and the
    // overlay read stale GEMS dice frozen on the world Thing, 6 gems.)
    var SUBU_CYCLE_GLYPHS = { '☽': 'Moon', '☿': 'Mercury', '♀': 'Venus', '♂': 'Mars', '♃': 'Jupiter', '♄': 'Saturn', '☉': 'Day', '♁': 'Year', '⊕': 'Year' };
    // Every planet glyph on any SubuGlass wand belongs to the lens — never to
    // navigation (Day 00561: on the subu layer the planet wand fell through to
    // the transport handlers). Uranus outlasts the journey: noted, not a lens.
    var SUBU_PLANET_GLYPHS = '☉☽☿♀♁⊕♂♃♄⛢';
    var subuLens = (function () {
        var st = { cycle: 'Moon' };
        try { var s = localStorage.getItem('rb2.subuCycle'); if (s) st.cycle = s; } catch (e) {}
        var q = new URLSearchParams(location.search).get('cycle');
        if (q) st.cycle = q.charAt(0).toUpperCase() + q.slice(1).toLowerCase();
        return st;
    })();
    var subuJourneys = null;            // /api/pulse/journeys, once loaded
    function subuJourney() {
        if (!subuJourneys || !subuJourneys.length) return null;
        var sel = (typeof journeyDaw !== 'undefined' && journeyDaw) ? journeyDaw.sel : 0;
        return subuJourneys[sel] || subuJourneys.filter(function (j) { return j.primary; })[0] || subuJourneys[0];
    }
    function subuLoadJourneys() {
        if (subuJourneys) return;
        fetchJourneyStack().then(function (all) {
            subuJourneys = all || [];
            if (subuJourneys.length) rerenderIfActive('subuglass');
        });
    }
    // Cycles layer on SubuGlass: a planet key picks the lens. True if handled.
    function subuCycleKey(glyph) {
        if (!glyph || SUBU_PLANET_GLYPHS.indexOf(glyph) < 0) return false;
        var name = SUBU_CYCLE_GLYPHS[glyph];
        if (!name) {
            if (typeof logEvent === 'function') logEvent('subu · ' + glyph + ' outlasts this journey — no lens');
            return true;
        }
        var j = subuJourney();
        if (name !== 'Day' && name !== 'Year' && j && j.cycles && !j.cycles.some(function (c) { return c.name === name; })) {
            if (typeof logEvent === 'function') logEvent('subu · no ' + name + ' cycle on ' + j.name);
            return true;
        }
        subuLens.cycle = name;
        try { localStorage.setItem('rb2.subuCycle', name); } catch (e) {}
        if (typeof logEvent === 'function') logEvent('subu · lens ' + glyph + ' ' + name);
        rerenderIfActive('subuglass');
        return true;
    }
    function subuGlobCensus() {
        subuLoadJourneys();
        var j = subuJourney();
        var DAY = (j && j.day != null) ? j.day : sacredDay();
        var SPAN = (j && j.length) || window.HexJourney.length || 10000;
        var name = subuLens.cycle, P = 1;
        if (name === 'Year') {
            P = 365.25;
        } else if (name !== 'Day') {
            var cy = null;
            ((j && j.cycles) || []).forEach(function (c) { if (c.name === name) cy = c; });
            if (!cy && j && j.cycles && j.cycles.length) { cy = j.cycles[0]; name = cy.name; }
            P = cy ? cy.period : 29.5;
            if (!cy) name = 'Moon';
        }
        var total = Math.ceil(SPAN / P);
        var globs = [];
        for (var k = 0; k < total; k++) {
            var s0 = Math.floor(k * P) + 1, s1 = Math.min(SPAN, Math.floor((k + 1) * P));
            if (s1 < s0) continue;
            var n = s1 - s0 + 1, idx = k + 1;
            if (DAY > s1) globs.push({ n: n, kind: 'past', idx: idx });
            else if (DAY < s0) globs.push({ n: n, kind: 'future', idx: idx });
            else {
                if (DAY - s0 > 0) globs.push({ n: DAY - s0, kind: 'past', idx: idx, live: true });
                globs.push({ n: 1, kind: 'today', idx: idx, live: true });
                if (s1 - DAY > 0) globs.push({ n: s1 - DAY, kind: 'future', idx: idx, live: true });
            }
        }
        var past = [], future = [], today = null;
        globs.forEach(function (g) {
            if (g.kind === 'today') today = g;
            else if (g.kind === 'past') past.push(g);
            else future.push(g);
        });
        return { globs: globs, past: past, future: future, today: today, DAY: DAY,
                 MEGA: P, period: P, cycle: name, total: total, span: SPAN, journey: j ? j.name : null };
    }
    function subuGemTip(g, census) {
        var unit = census.cycle === 'Day' ? 'day ' + g.idx : (census.cycle === 'Year' ? 'year ' : census.cycle + ' ') + g.idx + ' of ' + census.total;
        return { title: unit + ' — ' + g.kind + (g.live ? ' (live)' : ''),
                 sub: g.n + (g.n === 1 ? ' day' : ' days') + (census.journey ? ' · ' + census.journey : '') };
    }
    // Pack one half-tank of gems in time order: columns walk the arc, rows
    // stack across the band, and the cell shrinks to fit any count — 1 gem
    // for Saturn, 10,000 for days. t = radial fraction of the band, s = gem
    // size as a fraction of the band width. midOverBand = mid-radius / band.
    function packSubuArc(list, a0, a1, midOverBand, P) {
        var n = list.length, out = [];
        if (!n) return out;
        var L = Math.abs(a1 - a0) * midOverBand;            // arc length in band widths
        var rows = Math.max(1, Math.min(n, Math.round(1 / Math.sqrt(L / n))));
        var cols = Math.ceil(n / rows);
        var cell = Math.min(1 / rows, L / cols);
        list.forEach(function (g, i) {
            var col = Math.floor(i / rows), row = i % rows;
            var frac = Math.max(0.15, Math.cbrt(Math.min(1, g.n / P)));   // a cracked live cycle is smaller
            out.push({ g: g, a: a0 + (a1 - a0) * ((col + 0.5) / cols),
                       t: 0.08 + 0.84 * ((row + 0.5) / rows),
                       s: Math.min(0.083, cell * 0.42) * frac, i: i });
        });
        return out;
    }
    // Draw packed gems into `parent`. place(a, t) → Vector3 in the parent's
    // frame; band = band width in that frame. Past a few hundred gems they go
    // into one InstancedMesh per kind (10,000 Meshes would stall the frame).
    function drawSubuGems(parent, packed, geo, MATS, band, place, census) {
        if (!packed.length) return;
        if (packed.length <= 400) {
            packed.forEach(function (p) {
                var gd = new THREE.Mesh(geo, MATS[p.g.kind]);
                gd.userData.gem = true;
                gd.userData.tip = subuGemTip(p.g, census);
                gd.frustumCulled = false;
                gd.renderOrder = 1;
                gd.scale.setScalar(Math.max(band * 0.004, p.s * band));   // floor relative to the tank (the baked frame is ~0.02 units wide)
                gd.position.copy(place(p.a, p.t));
                gd.rotation.set(p.i * 0.7, p.i * 1.3, 0);
                parent.add(gd);
            });
            return;
        }
        var byKind = {};
        packed.forEach(function (p) { (byKind[p.g.kind] = byKind[p.g.kind] || []).push(p); });
        Object.keys(byKind).forEach(function (kind) {
            var list = byKind[kind];
            var im = new THREE.InstancedMesh(geo, MATS[kind], list.length);
            var m = new THREE.Matrix4(), q = new THREE.Quaternion(), e = new THREE.Euler(), v = new THREE.Vector3();
            list.forEach(function (p, i) {
                e.set(p.i * 0.7, p.i * 1.3, 0); q.setFromEuler(e);
                var sc = Math.max(band * 0.003, p.s * band);
                m.compose(place(p.a, p.t), q, v.set(sc, sc, sc));
                im.setMatrixAt(i, m);
            });
            im.instanceMatrix.needsUpdate = true;
            im.userData.gem = true;
            im.userData.tip = { title: list.length + ' ' + (census.cycle === 'Day' ? 'days' : census.cycle + ' cycles') + ' — ' + kind,
                                sub: (census.journey || 'journey') + ' · ' + census.total + ' in all' };
            im.frustumCulled = false;
            im.renderOrder = 1;
            parent.add(im);
        });
    }
    function subuGlobMats() {
        // Monochrome canon: kind reads as LIGHTNESS + finish, not hue —
        // past solid mid-grey, today brilliant near-white, future pale glass.
        return {
            past:   (function () { var m = new THREE.MeshStandardMaterial({ color: HXC.num('grey-7', 0x8b8b8b), emissive: HXC.num('grey-7', 0x8b8b8b), emissiveIntensity: 0.25, roughness: 0.35, metalness: 0.15 }); m.userData.hxAnchor = 'things.ring'; return m; })(),
            today:  (function () { var m = new THREE.MeshStandardMaterial({ color: HXC.num('grey-11', 0xffffff), emissive: HXC.num('grey-11', 0xffffff), emissiveIntensity: 0.45, roughness: 0.25, metalness: 0.1 }); m.userData.hxAnchor = 'page.accent'; return m; })(),
            future: (function () { var m = new THREE.MeshStandardMaterial({ color: HXC.num('grey-10', 0xe1e1e1), transparent: true, opacity: 0.35, roughness: 0.1, metalness: 0 }); m.userData.hxAnchor = 'things.rune'; return m; })()
        };
    }
    // ── GEMS formula ────────────────────────────────────────────────────
    // A collection of n Things globs down to dice: the fewest platonic dice
    // whose face-product (capacity) covers n, ties broken by least waste —
    // same regime the world Thing's topaz.past/present carry.
    function gemsDiceFor(n) {
        var faces = [4, 6, 8, 12, 20];
        if (!n || n <= 0) return [4];
        var best = null;
        function consider(combo) {
            var cap = 1;
            for (var c = 0; c < combo.length; c++) cap *= combo[c];
            if (cap < n) return;
            var w = cap - n;
            if (!best || combo.length < best.dice.length ||
                (combo.length === best.dice.length && w < best.waste)) {
                best = { dice: combo.slice(), waste: w };
            }
        }
        for (var i = 0; i < faces.length; i++) {
            consider([faces[i]]);
            for (var j = i; j < faces.length; j++) {
                consider([faces[i], faces[j]]);
                for (var k = j; k < faces.length; k++) consider([faces[i], faces[j], faces[k]]);
            }
        }
        return best ? best.dice : [20, 20, 20];
    }
    // A die IS its solid — d4 tetra, d6 cube, d8 octa, d12 dodeca, d20 icosa.
    function platonicGeo(face) {
        switch (face) {
            case 4:  return new THREE.TetrahedronGeometry(1, 0);
            case 6:  return new THREE.BoxGeometry(1.3, 1.3, 1.3);
            case 8:  return new THREE.OctahedronGeometry(1, 0);
            case 20: return new THREE.IcosahedronGeometry(1, 0);
            default: return new THREE.DodecahedronGeometry(1, 0);
        }
    }
    // Die size — smallest stays readable, big dice compressed so a d20
    // doesn't dwarf the tank: d4 0.14 · d12 0.18 · d20 0.22.
    function dieSize(face) { return 0.14 + (face - 4) * 0.005; }
    // Today's single-gem sizing (procedural washer): volume from the day's
    // actual Thing creation.
    function sizeTodayGlob(td, DAY, k, lo, hi) {
        fetch('/api/things?start_day=' + DAY + '&end_day=' + DAY + '&limit=100')
            .then(function (r) { return r.ok ? r.json() : null; })
            .then(function (j) {
                var n = Math.max(1, (j && (j.things || []).length) || 1);
                td.scale.setScalar(Math.min(hi, Math.max(lo, k * Math.cbrt(n))));
            })
            .catch(function () {});
    }
    // Lens camera — one scene, two lenses. 2D locks the polar angle to
    // straight-down (azimuthal spin stays free, so the object spins but
    // never tilts out of plane) and PRESERVES the current zoom distance;
    // 3D unlocks the orbit, again keeping the distance the user chose.
    function applyLensCamera(state, flat) {
        // Called ONLY on lens transitions (state.lensFlat gates re-entry) —
        // re-renders must never touch the camera, or the user's spin/zoom
        // snaps back. Azimuth and distance are preserved through the tilt;
        // in 2D the polar angle is clamped so drag = in-plane spin, never
        // a tilt out of the plane.
        var c = state.controls, cam = state.camera;
        var d = cam.position.distanceTo(c.target) || 3.4;
        var az = Math.atan2(cam.position.x - c.target.x, cam.position.z - c.target.z) || 0;
        if (flat) {
            c.target.set(0, 0.15, 0);
            cam.position.set(Math.sin(az) * 0.001, 0.15 + d, Math.cos(az) * 0.001);
            c.minPolarAngle = 0;
            c.maxPolarAngle = 0.02;
        } else {
            c.minPolarAngle = 0;
            c.maxPolarAngle = Math.PI;
            c.target.set(0, 0.5, 0);
            cam.position.set(Math.sin(az) * d * 0.983, 0.5 + d * 0.184, Math.cos(az) * d * 0.983);
        }
        state.lensFlat = flat;
        c.update();
    }
    // ── Baked-GLB hygiene + live overlay ───────────────────────────────
    // Loaded assets arrive with DoubleSide transparent glass and default
    // frustum culling — the same popping/flicker the procedural build had.
    // Front faces only, no depthWrite, glass drawn last, no culling.
    // Chamber anchor — each chamber's meshes tint from their OWN knob.
    // grimoire excluded: its 'mylar-grimoire' anchor has no registered
    // swatch/key (only page.bg/accent/link, things.ring/rune, ache.system
    // are live in HXColor.ANCHORS), so it fell through retintScenes as a
    // permanent no-op. Routed onto things.ring — the key already labeled
    // "ring" — so the puck body actually responds to it.
    var CHAMBER_ANCHORS = { portal: 1, subuglass: 1, pulse: 1, hexcube: 1, slab: 1, forge: 1, spiral: 1, cycles: 1, state: 1, ache: 1 };
    function chamberAnchor(subject) {
        return CHAMBER_ANCHORS[subject] ? ('mylar-' + subject) : 'things.ring';
    }
    // Lay an object flat in WORLD terms: if its world bounding box is a plate
    // (one axis under half the next) that isn't thin along Y, rotate it about
    // `pivot` (world point; default its own world origin) so the thin axis
    // points up. Used for content built in a bake's own vertical frame.
    function layFlatWorld(o, pivot) {
        if (!o || !o.parent) return false;
        o.updateMatrixWorld(true);
        var sz = new THREE.Box3().setFromObject(o).getSize(new THREE.Vector3());
        var ax = [['x', sz.x], ['y', sz.y], ['z', sz.z]].sort(function (a, b) { return a[1] - b[1]; });
        if (!(ax[0][1] < ax[1][1] * 0.5) || ax[0][0] === 'y') return false;
        var p = pivot || new THREE.Vector3().setFromMatrixPosition(o.matrixWorld);
        var rot = ax[0][0] === 'z' ? new THREE.Matrix4().makeRotationX(-Math.PI / 2)
                                   : new THREE.Matrix4().makeRotationZ(Math.PI / 2);
        var world = new THREE.Matrix4().makeTranslation(p.x, p.y, p.z).multiply(rot)
            .multiply(new THREE.Matrix4().makeTranslation(-p.x, -p.y, -p.z)).multiply(o.matrixWorld);
        new THREE.Matrix4().copy(o.parent.matrixWorld).invert().multiply(world)
            .decompose(o.position, o.quaternion, o.scale);
        o.updateMatrixWorld(true);
        return true;
    }

    function tuneLoadedMeshes(group, layFlat, subject) {
        var anchor = chamberAnchor(subject);
        group.traverse(function (o) {
            if (!o.isMesh) return;
            o.frustumCulled = false;
            // world_houdini bakes are XY-planar; Blender's USD import
            // re-planes their vertices before the root's +90°X, so every
            // mesh arrives standing like a wheel. COMPOSE a -90°X onto the
            // node (rotateX, not assignment) — some bakes put the +90 on a
            // parent node (subuglass), some on the mesh node itself
            // (spiral); composition nets flat in both topologies.
            if (layFlat) o.rotateX(-Math.PI / 2);
            // Blender's USD→GLB export drops UsdPreviewSurface opacity, so
            // baked glass arrives opaque — restore it by node name.
            var isTank = o.name && o.name.indexOf('tank') === 0;
            var isGlass = false;
            (Array.isArray(o.material) ? o.material : [o.material]).forEach(function (m) {
                if (!m) return;
                if (isTank) { m.transparent = true; m.opacity = 0.28; }
                if (m.transparent) {
                    m.depthWrite = false;
                    m.side = THREE.FrontSide;
                    isGlass = true;
                }
                // Every bake material joins the palette — structure AND
                // glass — anchored to ITS chamber's knob (mylar-<subject>),
                // so each chamber colors fully and independently.
                m.userData.hxAnchor = anchor;
            });
            o.renderOrder = isGlass ? 2 : 1;
            // The hexcube's cell is a library PART — the vessel assembles the
            // 3×3 from it (hcAssemble); the part itself never shows.
            if (subject === 'hexcube' && o.name === 'cell') o.visible = false;
        });
        // The per-mesh -90°X above assumes every bake arrives standing; some
        // parts don't (where the +90 lives varies by bake/exporter), and
        // those end up on their sides — wheels, not pucks — often mixed with
        // correctly-flat parts in the same model (spiral, grimoire, hexcube,
        // forge). Measure each part instead of assuming: a PLATE (one axis
        // clearly thinner than the other two, which are comparable) must be
        // thin along Y. A plate thin along Z or X is turned flat about the
        // model's centre, so concentric rings stay concentric. Dice,
        // pillars, ribbons with no plate shape are left alone.
        if (layFlat) {
            group.updateMatrixWorld(true);
            var centre = new THREE.Box3().setFromObject(group).getCenter(new THREE.Vector3());
            var toC = new THREE.Matrix4().makeTranslation(centre.x, centre.y, centre.z);
            var fromC = new THREE.Matrix4().makeTranslation(-centre.x, -centre.y, -centre.z);
            // A part = meshes sharing a parent (a segmented ring is judged as
            // the ring its segments make); a cluster that isn't one plate
            // (flat base + upright ring as siblings) falls back to per-mesh.
            function plateAxis(box) {
                var sz = box.getSize(new THREE.Vector3());
                var ax = [['x', sz.x], ['y', sz.y], ['z', sz.z]].sort(function (a, b) { return a[1] - b[1]; });
                return ax[0][1] < ax[1][1] * 0.5 ? ax[0][0] : null;   // one axis under half the next
            }
            function layDown(o, axis) {
                var rot = axis === 'z' ? new THREE.Matrix4().makeRotationX(-Math.PI / 2)
                                       : new THREE.Matrix4().makeRotationZ(Math.PI / 2);
                var world = new THREE.Matrix4().multiplyMatrices(toC, rot).multiply(fromC).multiply(o.matrixWorld);
                var local = new THREE.Matrix4().copy(o.parent.matrixWorld).invert().multiply(world);
                local.decompose(o.position, o.quaternion, o.scale);
                o.updateMatrixWorld(true);
            }
            var clusters = new Map();
            group.traverse(function (o) {
                if (!o.isMesh || !o.parent) return;
                if (!clusters.has(o.parent)) clusters.set(o.parent, []);
                clusters.get(o.parent).push(o);
            });
            clusters.forEach(function (ms) {
                var box = new THREE.Box3();
                ms.forEach(function (m) { box.expandByObject(m); });
                var a = plateAxis(box);
                if (a === 'y') return;                                 // already flat
                if (a) { ms.forEach(function (m) { layDown(m, a); }); return; }
                ms.forEach(function (m) {                              // mixed cluster: per mesh
                    var am = plateAxis(new THREE.Box3().setFromObject(m));
                    if (am && am !== 'y') layDown(m, am);
                });
            });
        }
        // Apply any live knob overrides to the freshly loaded bake.
        setTimeout(retintScenes, 0);
    }
    // Live gems over the baked vessel — strip the bake-time globs (frozen
    // at bake day) and grow today's real census inside the tank. Positions
    // use the bake's own convention (world_houdini.py build_subuglass: XY
    // plane, Z = thickness, ring r=1.12, tank halves offset y ±0.05, tank
    // top at z=0.30) so the gems land in the glass however the USD→GLB
    // chain oriented the group.
    function overlaySubuGlobs(group) {
        // Live gems inside the baked tank. Placement is MEASURED from the
        // tank as loaded (after lay-flat), not taken from bake constants:
        // the old fixed ring (r=1.32, dice ~0.14 in bake units, bake XY
        // plane) didn't match the loaded model — gems came out huge, on the
        // rim, and (in the never-flattened bake frame) standing up.
        var dead = [], tanks = [];
        group.traverse(function (o) {
            if (!o.name) return;
            if (o.name.indexOf('glob') === 0) dead.push(o);
            else if (o.name.indexOf('tank') === 0 && o.isMesh) tanks.push(o);
        });
        dead.forEach(function (o) { if (o.parent) o.parent.remove(o); });
        // Tank geometry in the model's own frame.
        group.updateMatrixWorld(true);
        var toLocal = new THREE.Matrix4().copy(group.matrixWorld).invert();
        function localBox(o) { return new THREE.Box3().setFromObject(o).applyMatrix4(toLocal); }
        function radiusOf(b) { var z = b.getSize(new THREE.Vector3()); return Math.max(z.x, z.z) / 2; }
        var Ri = null;
        if (!tanks.length) {
            // Unnamed bake (meshes 'Cylinder', 'Cylinder_1'…): the tank is the
            // widest disc; the next disc inside it is the hole. Blender's GLB
            // export dropped the glass opacity and the restore only matches
            // 'tank*' names, so the tank arrived opaque — gems inside it were
            // invisible. Restore its glass here.
            var discs = [];
            group.traverse(function (o) { if (o.isMesh && !o.userData.gem && !o.userData.journey) discs.push({ m: o, r: radiusOf(localBox(o)) }); });
            discs.sort(function (p, q) { return q.r - p.r; });
            if (discs.length) {
                tanks = [discs[0].m];
                for (var di = 1; di < discs.length; di++) {
                    if (discs[di].r < discs[0].r * 0.85 && discs[di].r > discs[0].r * 0.2) { Ri = discs[di].r; break; }
                }
                (Array.isArray(discs[0].m.material) ? discs[0].m.material : [discs[0].m.material]).forEach(function (mt) {
                    if (!mt) return;
                    mt.transparent = true; mt.opacity = 0.28; mt.depthWrite = false; mt.side = THREE.FrontSide;
                });
                discs[0].m.renderOrder = 2;
            }
        }
        // The tank IS SubuGlass's cylinder: it fades like the column walls —
        // faint when focused, full glass otherwise (Day 00561).
        tanks.forEach(function (tm) {
            (Array.isArray(tm.material) ? tm.material : [tm.material]).forEach(function (mt) {
                if (!mt) return;
                if (mt.userData.o0 == null) mt.userData.o0 = mt.transparent ? mt.opacity : 1;
                mt.userData.columnWall = true;
            });
        });
        var box = new THREE.Box3();
        (tanks.length ? tanks : [group]).forEach(function (m) { box.union(localBox(m)); });
        var c = box.getCenter(new THREE.Vector3());
        var Ro = radiusOf(box);
        if (!Ri) Ri = Ro * (0.92 / 1.72);             // the bake's inner/outer ratio
        var R_MID = (Ri + Ro) / 2;
        var S = (Ro - Ri) / 0.8;                      // bake band width 0.8 → this model's units
        var Y = c.y;                                  // inside the glass, mid-height
        var host = new THREE.Group();
        host.name = 'subu-gem-overlay';
        group.add(host);
        var census = subuGlobCensus(), MATS = subuGlobMats();
        // a: angle round the tank (future half 0..π, past half π..2π, as the
        // bake laid them out); ys: the bake's ±0.05 half offset.
        function die(mat, face, a, ys, z, i) {
            var gd = new THREE.Mesh(platonicGeo(face), mat);
            gd.userData.gem = true;
            gd.scale.setScalar(dieSize(face) * S * 0.7);  // sits inside the band, not over the rim
            gd.position.set(c.x + Math.cos(a) * R_MID, Y, c.z - (Math.sin(a) * R_MID + ys * S));
            gd.rotation.set(i * 0.7, i * 1.3, 0);
            gd.frustumCulled = false;
            gd.renderOrder = 1;
            host.add(gd);
            return gd;
        }
        // Today, GLOBBED: every visible Thing created today runs through the
        // GEMS formula — a cluster of gold dice over the hole, not one blob.
        fetch('/api/things?start_day=' + census.DAY + '&end_day=' + census.DAY + '&limit=100')
            .then(function (r) { return r.ok ? r.json() : null; })
            .then(function (j) {
                var n = Math.max(1, (j && (j.things || []).length) || 1);
                var dice = gemsDiceFor(n);
                dice.forEach(function (face, i) {
                    var gd = new THREE.Mesh(platonicGeo(face), MATS.today);
                    gd.userData.gem = true;
                    gd.userData.tip = { title: 'today — d' + face, sub: n + ' Things created today · GEMS ' + dice.join('×') };
                    gd.scale.setScalar(dieSize(face) * 0.8 * S * 0.7);
                    var a = (i / dice.length) * Math.PI * 2;
                    var r = dice.length > 1 ? 0.24 * S : 0;
                    gd.position.set(c.x + Math.cos(a) * r, Y, c.z - Math.sin(a) * r);   // over the hole
                    gd.rotation.set(i * 0.9, i * 1.4, 0);
                    gd.frustumCulled = false;
                    gd.renderOrder = 1;
                    host.add(gd);
                });
            })
            .catch(function () {});
        // Tank gems: the selected journey cut by the lens cycle (shared
        // census + packer with the procedural washer). Day 00561: these used
        // to come from GEMS dice frozen on the world Thing (6 dice for
        // 10,000 days, written once on Jul 23 and never updated).
        var olGeo = new THREE.DodecahedronGeometry(1, 0);
        function olArc(list, a0, a1, ys) {
            var packed = packSubuArc(list, a0, a1, R_MID / (Ro - Ri), census.period);
            drawSubuGems(host, packed, olGeo, MATS, (Ro - Ri) * 0.7, function (a, t) {
                var rr = Ri + (Ro - Ri) * t;
                return new THREE.Vector3(c.x + Math.cos(a) * rr, Y, c.z - (Math.sin(a) * rr + ys * S));
            }, census);
        }
        olArc(census.future, 0.12, Math.PI - 0.12, 0.05);
        olArc(census.past, Math.PI + 0.12, Math.PI * 2 - 0.12, -0.05);
    }

    // ── Grimoire rings — the rooted donut over the baked vessel ────────
    // Ring 0 = Left / Right / Membrane (plus the loose domains, dimmed);
    // each band outward = one more level of relational ring depth. Arc
    // width ∝ log of subtree membership (raw counts are too skewed —
    // membrane holds ~40k while cry holds 0). Monochrome: top arcs get
    // golden-angle LIGHTNESS, children inherit slightly darker.
    var grimoireRingsPromise = null;
    function fetchGrimoireRings() {
        if (grimoireRingsPromise) return grimoireRingsPromise;
        grimoireRingsPromise = fetch('/api/things/rings')
            .then(function (r) { return r.ok ? r.json() : null; })
            .then(function (j) { return (j && j.rings) || null; })
            .catch(function () { return null; });
        return grimoireRingsPromise;
    }
    // Bake-frame arc geometry (XY plane, extruded along Z) — the overlay
    // lives inside the laid-flat GLB host, which keeps bake coordinates.
    function bakeArcGeo(Ro, Ri, h, a0, a1) {
        var shape = new THREE.Shape();
        var segs = 40;
        shape.moveTo(Math.cos(a0) * Ro, Math.sin(a0) * Ro);
        shape.absarc(0, 0, Ro, a0, a1, false);
        shape.lineTo(Math.cos(a1) * Ri, Math.sin(a1) * Ri);
        shape.absarc(0, 0, Ri, a1, a0, true);
        shape.closePath();
        var g = new THREE.ExtrudeGeometry(shape, { depth: h, bevelEnabled: false, curveSegments: segs });
        g.translate(0, 0, -h / 2);
        return g;
    }
    function overlayGrimoireRings(group) {
        var host = null;
        group.traverse(function (o) {
            if (!host && o.name && (o.name.indexOf('track') === 0 || o.name === 'binding')) host = o.parent;
        });
        host = host || group;
        // Arcs are built in the bake's own frame; collect them in one group
        // and lay that group flat as a whole ring once drawn (the bake's
        // meshes were flattened one by one, the host frame wasn't).
        var ringHost = new THREE.Group();
        ringHost.name = 'grimoire-ring-overlay';
        host.add(ringHost);
        fetchGrimoireRings().then(function (rings) {
            if (!rings || !rings.length) return;
            var kids = {}, byName = {};
            rings.forEach(function (r) {
                byName[r.name] = r;
                var p = r.parent || '';
                (kids[p] = kids[p] || []).push(r);
            });
            // Rings are keyed by Name and Names aren't unique, so a ring can
            // turn up as its own descendant (a same-Named parent/child) — the
            // unguarded walk recursed forever ("Maximum call stack size
            // exceeded", fullscreen totem) and the Grimoire overlay never drew.
            // A Name already on the current path counts 0; results memoized.
            var wMemo = {};
            function weight(r, path) {
                if (r.name in wMemo) return wMemo[r.name];
                path = path || {};
                if (path[r.name]) return 0;
                path[r.name] = true;
                var w = Math.log(2 + (r.member_count || 0));
                (kids[r.name] || []).forEach(function (c) { w += weight(c, path); });
                delete path[r.name];
                return (wMemo[r.name] = w);
            }
            var R_IN = 0.92, R_OUT = 1.72, BANDS = 4;
            var step = (R_OUT - R_IN) / BANDS;
            var HANDS = { 'left-hand': true, 'right-hand': true, 'membrane': true };
            var top = (kids['grimoire'] || []).slice().sort(function (a, b) {
                return (HANDS[b.name] ? 1 : 0) - (HANDS[a.name] ? 1 : 0);
            });
            var tau = Math.PI * 2;
            // White is reserved for open/empty rings (member_count===0) —
            // every populated ring carries a stable golden-angle hue so
            // the RING key's tint has something to grab besides luminance.
            function greyFor(node, i, depth) {
                var l = 0.35 + ((i * 0.618034) % 1) * 0.5 - depth * 0.07;
                l = Math.max(0.15, Math.min(0.85, l));
                var c = new THREE.Color();
                if (!node.member_count) {
                    c.setHSL(0, 0, l);
                } else {
                    c.setHSL((i * 0.618034) % 1, 0.38, l);
                }
                return c;
            }
            function arc(node, a0, a1, depth, topIdx) {
                if (depth >= BANDS || (a1 - a0) < 0.015) return;
                var r0 = R_IN + depth * step + 0.02, r1 = R_IN + (depth + 1) * step - 0.02;
                var col = greyFor(node, topIdx, depth);
                var gmMat = new THREE.MeshStandardMaterial({
                    color: col, emissive: col,
                    emissiveIntensity: HANDS[node.name] || depth > 0 ? 0.3 : 0.12,
                    roughness: 0.35, metalness: 0.15
                });
                gmMat.userData.hxAnchor = 'things.ring';
                var m = new THREE.Mesh(
                    // Mirrored angles — the laid-flat GLB frame is
                    // handedness-flipped (same as the spiral ribbon).
                    bakeArcGeo(r1, r0, 0.12, -a1 + 0.008, -a0 - 0.008),
                    gmMat
                );
                m.frustumCulled = false;
                m.renderOrder = 1;
                m.userData.ringName = node.name;
                if (node.id) m.userData.doc = node.id;
                m.userData.tip = { title: node.name, sub: 'depth ' + depth + ' · ' + (node.member_count || 0) + ' direct things' };
                ringHost.add(m);
                var children = kids[node.name] || [];
                if (!children.length) return;
                // dwc-009 (Day 00562): at the last band the tree is cut — say so.
                // A bright cap rides the arc's outer edge and the tip counts the
                // rings below it (cycle-safe: a same-Named child can recur).
                if (depth + 1 >= BANDS) {
                    var seen = {}, hidden = 0;
                    (function count(n) {
                        (kids[n.name] || []).forEach(function (c) {
                            if (seen[c.name]) return;
                            seen[c.name] = 1; hidden++; count(c);
                        });
                    })(node);
                    m.userData.tip.sub += ' · ⋯ ' + hidden + ' deeper ring' + (hidden === 1 ? '' : 's') + ' not shown';
                    var capMat = new THREE.MeshBasicMaterial({ color: HXC.num('grey-11', 0xffffff), transparent: true, opacity: 0.85 });
                    var cap = new THREE.Mesh(bakeArcGeo(r1 + 0.03, r1 + 0.008, 0.12, -a1 + 0.008, -a0 - 0.008), capMat);
                    cap.frustumCulled = false; cap.renderOrder = 1;
                    cap.userData.ringName = node.name; cap.userData.tip = m.userData.tip;
                    if (node.id) cap.userData.doc = node.id;
                    ringHost.add(cap);
                    return;
                }
                var total = 0;
                children.forEach(function (c) { total += weight(c); });
                var a = a0;
                children.forEach(function (c) {
                    var span = (a1 - a0) * (weight(c) / total);
                    arc(c, a, a + span, depth + 1, topIdx);
                    a += span;
                });
            }
            var totalW = 0;
            top.forEach(function (r) { totalW += weight(r); });
            var a = -Math.PI / 2;
            top.forEach(function (r, i) {
                var span = tau * (weight(r) / totalW);
                arc(r, a, a + span, 0, i);
                a += span;
            });
            // Lay the finished ring flat about the bake's centre axis.
            var axisPt = new THREE.Vector3().setFromMatrixPosition(host.matrixWorld);
            layFlatWorld(ringHost, axisPt);
        });
    }

    // Monochrome canon: divisions render as luminance-greys (the canonical
    // hues stay in PUCK_DEFS, like linkedColor on swatches); hue returns
    // through the color knobs via hxAnchor tags.
    function greyOf(hex) {
        var c = new THREE.Color(hex);
        var l = 0.3 * c.r + 0.59 * c.g + 0.11 * c.b;
        return new THREE.Color(l, l, l);
    }
    function buildDivisionGroup(subject, def) {
        def = def || PUCK_DEFS.subu;
        var grp = new THREE.Group();
        var rimMat = new THREE.MeshStandardMaterial({ color: greyOf(def.rim), metalness: 0.94, roughness: 0.07 });
        var glassMat = new THREE.MeshStandardMaterial({ color: greyOf(def.glass), transparent: true, opacity: 0.16, roughness: 0.04, metalness: 0, side: THREE.DoubleSide, depthWrite: false });
        var coreMat = new THREE.MeshStandardMaterial({ color: greyOf(def.core), emissive: greyOf(def.core), emissiveIntensity: 0.5, metalness: 0.15, roughness: 0.4 });
        var divAnchor = chamberAnchor(subject);
        rimMat.userData.hxAnchor = divAnchor;
        glassMat.userData.hxAnchor = divAnchor;
        coreMat.userData.hxAnchor = (divAnchor === 'things.ring') ? 'page.accent' : divAnchor;
        var R = 1.35, r = 0.55, H = 0.22;
        function add(geo, mat) {
            var m = new THREE.Mesh(geo, mat || rimMat);
            // Never frustum-cull division meshes (few dozen total; culling
            // saves nothing here and pops meshes at frame edges), and pin
            // the draw order — glass last — so the per-frame transparent
            // depth-sort can't flip globs in/out behind the glass.
            m.frustumCulled = false;
            var mats = Array.isArray(mat) ? mat : [mat || rimMat];
            m.renderOrder = mats.indexOf(glassMat) !== -1 ? 2 : 1;
            grp.add(m); return m;
        }

        switch (subject) {
            case 'portal':
                // A washer — the whole, with the hole: the Slab must be
                // able to float through Portal like every other division.
                add(washerGeo(R, r, 0.3, 0, Math.PI * 2), [glassMat, rimMat]);
                break;
            case 'subuglass': (function () {
                // A washer cut in half — BOTH tanks are glass: the globs
                // are the content, the vessel just holds them. The past
                // half keeps a slim outer rim so the halves stay readable.
                // Front faces only — DoubleSide transparent glass renders
                // its own back faces through the front in arbitrary order
                // (depthWrite is off), which reads as overlap flicker.
                var tankGlass = glassMat.clone();
                tankGlass.side = THREE.FrontSide;
                tankGlass.userData.o0 = tankGlass.opacity;
                tankGlass.userData.columnWall = true;     // fades like the column walls (Day 00561)
                add(washerGeo(R, r, H, Math.PI, Math.PI * 2), tankGlass).renderOrder = 2;
                // Rim sits just PROUD of the glass (R + 0.008): at exactly R its
                // outer wall was the same cylinder as the tank's, and the two
                // z-fought — the streaky, rasterized-looking side band.
                add(washerGeo(R + 0.008, R - 0.05, H + 0.04, Math.PI, Math.PI * 2));
                add(washerGeo(R, r, H, 0, Math.PI), tankGlass).renderOrder = 2;
                // The vessel IS the container (both tanks are glass), so
                // no extra container ring — coplanar glass just flickers.
                // Keep the slab seat.
                var sgSeat = add(washerGeo(0.585, 0.555, 0.05, 0, Math.PI * 2));
                sgSeat.position.y = -0.045;
                // Subu globs over the 10,000 days, resting IN the glass:
                // census + materials shared with the baked-GLB overlay
                // (subuGlobCensus/subuGlobMats) so the two lenses can't drift.
                var census = subuGlobCensus();
                var GLOB_MATS = subuGlobMats();
                var sgGeo = new THREE.DodecahedronGeometry(1, 0);
                // Tanks: past lives in the solid half, future in the glass
                // half. Today floats in the middle — right over the hole,
                // so it's on the slab the moment the slab comes.
                // Gems: the selected journey cut by the lens cycle, packed
                // in time order across each half (band r 0.55 → R 1.35).
                function placeArc(list, a0, a1) {
                    var packed = packSubuArc(list, a0, a1, (R + r) / 2 / (R - r), census.period);
                    drawSubuGems(grp, packed, sgGeo, GLOB_MATS, R - r, function (a, t) {
                        var rr = r + (R - r) * t;
                        return new THREE.Vector3(Math.cos(a) * rr, 0.02, Math.sin(a) * rr);
                    }, census);
                }
                placeArc(census.past, Math.PI + 0.12, Math.PI * 2 - 0.12);
                placeArc(census.future, 0.12, Math.PI - 0.12);
                if (census.today) {
                    var td = new THREE.Mesh(sgGeo, GLOB_MATS.today);
                    td.userData.gem = true;
                    td.userData.tip = { title: 'today', sub: 'subu glob — created today' };
                    td.frustumCulled = false;
                    td.renderOrder = 1;
                    td.scale.setScalar(0.04);
                    td.position.set(0, 0.16, 0);
                    grp.add(td);
                    // Today is derived: every visible Thing created today
                    // (public or authed), globbed — its volume is the
                    // day's actual creation.
                    sizeTodayGlob(td, census.DAY, 0.024, 0.028, 0.12);
                }
                hydrateJourneyStack(grp, false);
            })(); break;
            case 'pulse': (function () {
                // Day 00561 (Hex): a column — one loop per cycle (Moon at the
                // floor → Saturn on top), each cut into its instances. Was a
                // donut of six rings plus a time spiral.
                hydratePulseColumn(grp, glassMat);
            })(); break;
            case 'hexcube': (function () {
                // Rings only — the five levels as concentric washers in
                // their level colors (HexCube outermost → Node innermost).
                // Flat lens = the dial itself. The 3×3-in-3×3 lives as
                // dice on the Slab now, not welded to the artifact.
                for (var k = 1; k <= 5; k++) {
                    var lvlCol = new THREE.Color((HC_LEVEL_COLORS[HC_LEVELS[k]] || swatch('grey-6')));
                    var ringMat = new THREE.MeshStandardMaterial({
                        color: lvlCol, emissive: lvlCol, emissiveIntensity: 0.22,
                        metalness: 0.6, roughness: 0.25
                    });
                    var ro = R - (k - 1) * 0.115;
                    add(washerGeo(ro, ro - 0.08, 0.14, 0, Math.PI * 2), ringMat);
                }
                // The standard chamber scaffold — every chamber carries
                // these two inside its domain rings: a glass dice-container
                // (the shelf, with volume — dice live IN their chamber)
                // and the slab seat, the gasket at the hole's edge where
                // the slab keys in.
                add(washerGeo(0.76, 0.60, 0.18, 0, Math.PI * 2), glassMat);
                var seat = add(washerGeo(0.585, 0.555, 0.05, 0, Math.PI * 2));
                seat.position.y = -0.045;
            })(); break;
            case 'grimoire': (function () {
                // Donut-graph washer — divided by ritual hands (two arcs),
                // concentric rings with finer segments inside.
                var gpad = 0.10;
                add(washerGeo(R, 0.98, H, gpad, Math.PI - gpad));
                add(washerGeo(R, 0.98, H, Math.PI + gpad, Math.PI * 2 - gpad));
                var segs = 6, k;
                for (k = 0; k < segs; k++) {
                    var a0 = (k / segs) * Math.PI * 2 + 0.07, a1 = ((k + 1) / segs) * Math.PI * 2 - 0.07;
                    add(washerGeo(0.88, r, H * 0.8, a0, a1), k % 2 ? glassMat : coreMat);
                }
            })(); break;
            case 'slab':
                // The Slab as baked (slab-glb): a wide tray ring, raised
                // outer lip, bright center bore — the procedural stand-in
                // and the bake read as one object. Sized to fit every
                // division hole (r=0.55) as it travels.
                add(washerGeo(0.51, 0.09, 0.14, 0, Math.PI * 2), coreMat);
                add(washerGeo(0.53, 0.47, 0.20, 0, Math.PI * 2));
                var sBore = add(washerGeo(0.11, 0.07, 0.17, 0, Math.PI * 2), glassMat);
                sBore.renderOrder = 2;
                break;
            case 'forge': (function () {
                // Day 00561 (Hex): Forge is a COLUMN — its Things stand
                // inside a glass cylinder, one loop per level, levels
                // stacked; the wall is as tall as the loops it holds. Was a
                // washer with a spiral winding inward (hydrated twice).
                hydrateForgeColumn(grp, glassMat);
            })(); break;
            case 'spiral':
                // Day 00561 (Hex): a column — one loop per arc, its gaps
                // inside the glass (was a ribbon winding to the centre).
                hydrateSpiralColumn(grp, glassMat);
                break;
            default:
                add(new THREE.CylinderGeometry(R, R, 0.3, 80), [rimMat, glassMat, glassMat]);
        }
        grp.userData.def = def;
        return grp;
    }

    // ── Spiral data — gaps as dice along the journey ───────────────────
    // Each gap is a die seated on the spiral ribbon, outside → center.
    // Data separation rides one spiral on several channels at once:
    //   fill   — done gaps are solid and lit; open gaps are dim glass
    //   hue    — each ARC owns a lightness band; its segments nest a
    //            smaller variance inside that band, so arc — not segment —
    //            is the grouping that actually reads as color
    //   band   — a thin colored strip rides the ribbon UNDER the dice,
    //            spanning each arc's t-range: the meso layer between the
    //            whole spiral (macro) and individual gaps (micro)
    //   run    — a segment's dice are contiguous, and a whole arc's
    //            segments are contiguous too, so both read as sections
    //   walls  — thin dividers stand between segment runs
    var spiralSegmentsPromise = null;
    function fetchSpiralSegments() {
        if (spiralSegmentsPromise) return spiralSegmentsPromise;
        function page(cursor, acc, depth) {
            var url = '/api/things?sapphire=segment&limit=100' + (cursor ? '&cursor=' + encodeURIComponent(cursor) : '');
            return fetch(url)
                .then(function (r) { return r.ok ? r.json() : null; })
                .then(function (j) {
                    if (!j) return acc;
                    acc = acc.concat(j.things || []);
                    if (j.next_cursor && depth < 3 && (j.things || []).length) {
                        return page(j.next_cursor, acc, depth + 1);
                    }
                    return acc;
                });
        }
        spiralSegmentsPromise = page(null, [], 0)
            .then(function (things) {
                var byId = {};
                things.forEach(function (t) {
                    var gv = t.gem_values || {};
                    byId[t.document_id] = {
                        name: gv.morganite || gv.onyx || t.document_id,
                        arc: (gv.citrine || {}).arc || 'untagged',
                        sars: (gv.ruby || {}).composite_sars
                    };
                });
                return byId;
            })
            .catch(function () { return {}; });
        return spiralSegmentsPromise;
    }
    var spiralGapsPromise = null;
    function fetchSpiralGaps() {
        if (spiralGapsPromise) return spiralGapsPromise;
        // Sift pages cap at 100 — walk up to 3 pages of gaps.
        function page(cursor, acc, depth) {
            var url = '/api/things?sapphire=gap&limit=100' + (cursor ? '&cursor=' + encodeURIComponent(cursor) : '');
            return fetch(url)
                .then(function (r) { return r.ok ? r.json() : null; })
                .then(function (j) {
                    if (!j) return acc;
                    acc = acc.concat(j.things || []);
                    if (j.next_cursor && depth < 14 && (j.things || []).length) {
                        return page(j.next_cursor, acc, depth + 1);
                    }
                    return acc;
                });
        }
        spiralGapsPromise = Promise.all([fetchSpiralSegments(), page(null, [], 0)])
            .then(function (r) {
                var segById = r[0], things = r[1];
                var segs = {}, segArc = {}, segName = {};
                things.forEach(function (t) {
                    var gv = t.gem_values || {};
                    var segment = (gv.diamond || {}).segment || '?';
                    var info = segById[segment];
                    if (!segs[segment]) {
                        segs[segment] = [];
                        segArc[segment] = (info && info.arc) || 'untagged';
                        segName[segment] = (info && info.name) || segment;
                    }
                    segs[segment].push({
                        doc: t.document_id || '',
                        onyx: gv.morganite || gv.onyx || '',
                        // 'done' status normalization matches the CLI
                        // (spiral.rs): done/closed/entombed all read as
                        // complete — a bare 'done' check left 'closed' gaps
                        // rendering as open (transparent) by mistake.
                        done: ['done', 'closed', 'entombed'].indexOf((gv.ruby || {}).status || '') !== -1,
                        // LOC mass — same weight the CLI spiral bars use
                        // (spiral.rs loc_estimate); floor at 1 so an unscored
                        // gap still claims a sliver of ribbon, never zero.
                        loc: Math.max(1, ((gv.topaz || {}).loc_estimate) || 1)
                    });
                });
                // Order = arc, then segment within arc — the grouping that
                // makes the ribbon read as sections instead of a shuffle.
                var arcOrder = [];
                Object.keys(segArc).forEach(function (s) {
                    if (arcOrder.indexOf(segArc[s]) === -1) arcOrder.push(segArc[s]);
                });
                arcOrder.sort();
                var order = Object.keys(segs).sort(function (a, b) {
                    var aa = arcOrder.indexOf(segArc[a]), ba = arcOrder.indexOf(segArc[b]);
                    if (aa !== ba) return aa - ba;
                    return segName[a] < segName[b] ? -1 : 1;
                });
                order.forEach(function (f) {
                    segs[f].sort(function (a, b) { return a.onyx < b.onyx ? -1 : 1; });
                });
                var segSars = {};
                Object.keys(segs).forEach(function (s) { segSars[s] = (segById[s] && segById[s].sars) || 0; });
                return { segs: segs, order: order, segArc: segArc, segName: segName, arcOrder: arcOrder, segSars: segSars };
            })
            .catch(function () { return null; });
        return spiralGapsPromise;
    }

    // Grimoire, spiral-first: same {segs,order,segArc,segName,arcOrder,segSars}
    // shape fetchSpiralGaps() builds, sourced from the ring tree instead of
    // segment/gap Things. Each root ring is an "arc"; each ring with content
    // (root-with-no-children counts as its own segment, same self-fallback
    // as before) is a "segment" -- but now every REAL member Thing inside
    // that ring gets its own die via /api/things/rings/<name>/members,
    // instead of one lumped synthetic die per ring. "Every public thing"
    // was the actual ask -- a single mass-weighted die per ring answered
    // "how much is in here" but not "show me each one."
    // Map with a cap on how many promises run at once; results keep input order.
    function poolMap(items, limit, fn) {
        return new Promise(function (resolve) {
            var out = new Array(items.length), next = 0, done = 0;
            if (!items.length) return resolve(out);
            function launch() {
                if (next >= items.length) return;
                var i = next++;
                Promise.resolve().then(function () { return fn(items[i], i); })
                    .then(function (v) { out[i] = v; }, function () { out[i] = undefined; })
                    .then(function () { done++; if (done === items.length) resolve(out); else launch(); });
            }
            for (var k = 0; k < Math.min(limit, items.length); k++) launch();
        });
    }
    var grimoireSpiralPromise = null;
    function fetchGrimoireSpiralData() {
        if (grimoireSpiralPromise) return grimoireSpiralPromise;
        grimoireSpiralPromise = fetch('/api/things/rings')
            .then(function (r) { return r.ok ? r.json() : null; })
            .then(function (j) {
                var rings = (j && j.rings) || [];
                if (!rings.length) return null;
                // Segment set: every ring with a parent (nested content
                // ring), PLUS every parentless ring that still carries real
                // content (root-with-no-children, so it isn't dropped).
                var segArc = {}, segName = {};
                rings.forEach(function (r) {
                    if (r.parent) { segArc[r.name] = r.parent; segName[r.name] = r.name; }
                });
                rings.forEach(function (r) {
                    if (!r.parent && !segArc[r.name] && (r.member_count > 0)) {
                        segArc[r.name] = r.name; segName[r.name] = r.name;
                    }
                });
                var segNames = Object.keys(segArc);
                if (!segNames.length) return null;
                // One /members fetch per segment ring, real Things included —
                // at most 4 in flight (Day 00562): ~490 at once filled every
                // connection the browser has to the host, and the rest of the
                // page (opening a Thing, a die's door) waited minutes behind them.
                return poolMap(segNames, 4, function (rn) {
                    return fetch('/api/things/rings/' + encodeURIComponent(rn) + '/members?limit=500')
                        .then(function (r) { return r.ok ? r.json() : null; })
                        .then(function (mj) { return (mj && mj.members) || []; })
                        .catch(function () { return []; });
                }).then(function (memberLists) {
                    var segs = {}, segSars = {};
                    segNames.forEach(function (rn, i) {
                        var members = memberLists[i];
                        segs[rn] = members.length
                            ? members.map(function (m) {
                                return { doc: m.id ? String(m.id) : '', onyx: m.name || m.description || rn, done: false, loc: 1 };
                            })
                            // Ring has a real member_count but /members came back
                            // empty (visibility-filtered, fetch failed) -- still
                            // claim a sliver rather than vanish from the ribbon.
                            : [{ onyx: rn, done: false, loc: 1 }];
                        segSars[rn] = 0;
                    });
                    var arcOrder = [];
                    segNames.forEach(function (s) {
                        if (arcOrder.indexOf(segArc[s]) === -1) arcOrder.push(segArc[s]);
                    });
                    arcOrder.sort();
                    var order = segNames.sort(function (a, b) {
                        var aa = arcOrder.indexOf(segArc[a]), ba = arcOrder.indexOf(segArc[b]);
                        if (aa !== ba) return aa - ba;
                        return segName[a] < segName[b] ? -1 : 1;
                    });
                    return { segs: segs, order: order, segArc: segArc, segName: segName, arcOrder: arcOrder, segSars: segSars };
                });
            })
            .catch(function () { return null; });
        return grimoireSpiralPromise;
    }

    // Pulse, ribbon-first: the second data-source kind (derived, no Things
    // query at all) proving the primitive against date-math instead of a
    // things filter. Six arcs (Moon..Saturn, same CYCLES table as case
    // 'pulse' below) -- each planet IS an arc, not a segment -- and each
    // arc's segments are its own cycles: one segment per COMPLETED round
    // (closed) plus one segment for the round in progress (waiting). Each
    // segment carries a single die for now -- a round doesn't subdivide
    // further yet; that's where Zulu/Subu granularity (days within a round,
    // as the dice) will eventually land, same arc/segment tiers, richer
    // segment contents. Reuses the live `△ pulse json` the app already
    // calls (hxRun), not a fresh computation -- the date math itself lives
    // server-side; this only reshapes it into the ribbon's shape.
    var pulseSpiralPromise = null;
    function fetchPulseSpiralData() {
        if (pulseSpiralPromise) return pulseSpiralPromise;
        var PULSE_CYCLES = [
            { name: 'Moon', period: 29 }, { name: 'Mercury', period: 88 },
            { name: 'Venus', period: 225 }, { name: 'Mars', period: 687 },
            { name: 'Jupiter', period: 4333 }, { name: 'Saturn', period: 10000 }
        ];
        pulseSpiralPromise = (typeof hxRun === 'function' ? hxRun('△ pulse json') : Promise.reject())
            .then(function (out) { return JSON.parse(out); })
            .catch(function () { return null; })
            .then(function (j) {
                var cycles = (j && Array.isArray(j.cycles)) ? j.cycles : null;
                var day = (j && j.day != null) ? j.day : 0;
                var segs = {}, segArc = {}, segName = {}, segSars = {}, order = [];
                PULSE_CYCLES.forEach(function (c) {
                    var lc = cycles ? cycles[PULSE_CYCLES.indexOf(c)] : null;
                    var completed = lc ? lc.completed : Math.floor(day / c.period);
                    for (var i = 0; i < completed; i++) {
                        var closedKey = c.name + '-round-' + (i + 1);
                        segs[closedKey] = [{ onyx: closedKey, done: true, loc: 1 }];
                        segArc[closedKey] = c.name;
                        segName[closedKey] = 'round ' + (i + 1);
                        segSars[closedKey] = 0;
                        order.push(closedKey);
                    }
                    var openKey = c.name + '-today';
                    segs[openKey] = [{ onyx: openKey, done: false, loc: 1 }];
                    segArc[openKey] = c.name;
                    segName[openKey] = 'today';
                    segSars[openKey] = 0;
                    order.push(openKey);
                });
                var arcOrder = PULSE_CYCLES.map(function (c) { return c.name; });
                return { segs: segs, order: order, segArc: segArc, segName: segName, arcOrder: arcOrder, segSars: segSars };
            });
        return pulseSpiralPromise;
    }

    // Pulse, time-accurate: every arc spans the SAME absolute duration
    // (10,000 days -- Saturn's own period, the longest cycle Pulse tracks),
    // not a slice proportional to how many dice happen to be in it. Saturn
    // is one long, mostly-empty arc (barely 4% into its single round);
    // Moon's arc is the identical physical length, chopped into ~339 equal
    // day-sized pieces. This is a genuinely different sizing model from
    // hydrateSpiralDice (which derives width from log-weighted item COUNT,
    // fine for The Spiral/Grimoire, wrong here) -- kept as its own function
    // rather than bent onto the shared one, so nothing here can regress
    // those. `total` (pieces across the full 10,000-day span) and
    // `completed` both come straight from `△ pulse json` -- no client-side
    // day math, same principle as fetchPulseSpiralData.
    var pulseTimeSpiralPromise = null;
    function fetchPulseTimeSpiralData() {
        if (pulseTimeSpiralPromise) return pulseTimeSpiralPromise;
        var PULSE_CYCLES = ['Moon', 'Mercury', 'Venus', 'Mars', 'Jupiter', 'Saturn'];
        pulseTimeSpiralPromise = (typeof hxRun === 'function' ? hxRun('△ pulse json') : Promise.reject())
            .then(function (out) { return JSON.parse(out); })
            .catch(function () { return null; })
            .then(function (j) {
                var cycles = (j && Array.isArray(j.cycles)) ? j.cycles : null;
                return {
                    arcs: PULSE_CYCLES.map(function (name, ci) {
                        var lc = cycles ? cycles[ci] : null;
                        return {
                            name: name,
                            total: Math.max(1, (lc && lc.total) || 1),
                            completed: (lc && lc.completed) || 0,
                            period: (lc && lc.period) || 0
                        };
                    })
                };
            });
        return pulseTimeSpiralPromise;
    }

    // Dedicated renderer for the time-accurate shape ({arcs:[{name,total,
    // completed}]}) -- equal angular span per arc regardless of piece
    // count, each arc's own span then divided evenly among its `total`
    // pieces (every piece is the same real-day length by construction,
    // since `total` already IS "10,000 days / this body's period"). Walls
    // only at arc boundaries -- a wall per piece would be hundreds of walls
    // for Moon alone, the same chunkiness problem the count-weighted
    // version hit, worse here since piece counts run into the hundreds.
    function hydrateTimeSpiralDice(grp, mirror, dataFetcher) {
        var zs = mirror ? -1 : 1, rs = mirror ? 1 : -1;
        return dataFetcher().then(function (data) {
            if (!data || !data.arcs || !data.arcs.length) return;
            (function dimRibbon(root) {
                var targets = [];
                if (root.isMesh) targets.push(root);
                (root.children || []).forEach(function (c) { c.traverse(function (o) { if (o.isMesh) targets.push(o); }); });
                targets.forEach(function (m) {
                    (Array.isArray(m.material) ? m.material : [m.material]).forEach(function (mat) {
                        if (!mat) return;
                        if (mat.color) { var hsl = { h: 0, s: 0, l: 0 }; mat.color.getHSL(hsl); mat.color.setHSL(0, 0, Math.max(0.3, Math.min(0.55, hsl.l))); }
                        if ('emissiveIntensity' in mat) mat.emissiveIntensity = 0;
                    });
                });
            })(grp);
            var R0 = 1.28, R1 = 0.67, TURNS = 2.25;
            var _oklchCache = {};
            function oklchGrey(Lpercent) {
                var key = Lpercent.toFixed(1);
                if (!_oklchCache[key]) { _oklchCache[key] = new THREE.Color(cssProbe('oklch(' + key + '% 0 0)')); }
                return _oklchCache[key];
            }
            var dieGeo = new THREE.BoxGeometry(0.17, 0.10, 0.085);
            var wallGeo = new THREE.BoxGeometry(0.2, 0.14, 0.018);
            var wallMat = new THREE.MeshStandardMaterial({ color: HXC.num('grey-11', 0xffffff), transparent: true, opacity: 0.3 });
            var nArcs = data.arcs.length;
            var arcSlot = 65 / nArcs;
            data.arcs.forEach(function (arc, ai) {
                var arcL = 20 + ai * arcSlot + arcSlot / 2;
                var doneCol = oklchGrey(Math.max(8, Math.min(92, arcL)));
                var openCol = oklchGrey(Math.max(8, Math.min(92, arcL)) * 0.4);
                var doneMat = new THREE.MeshStandardMaterial({ color: doneCol, emissive: doneCol, emissiveIntensity: 0.35, roughness: 0.35, metalness: 0.15 });
                var openMat = new THREE.MeshStandardMaterial({ color: openCol, transparent: true, opacity: 0.45, roughness: 0.08, metalness: 0 });
                doneMat.userData.hxAnchor = openMat.userData.hxAnchor = 'things.rune';
                var pieceSpan = arcSlot / 100 / arc.total; // arcSlot is a 0-100 percent-of-full-sweep unit
                for (var pi = 0; pi < arc.total; pi++) {
                    var t = (ai / nArcs) + (pi / arc.total) / nArcs;
                    var a = t * TURNS * Math.PI * 2;
                    var rad = R0 - (R0 - R1) * t;
                    var done = pi < arc.completed;
                    var die = new THREE.Mesh(dieGeo, done ? doneMat : openMat);
                    die.userData.tip = { title: arc.name + ' piece ' + (pi + 1) + '/' + arc.total, sub: (done ? 'done' : (pi === arc.completed ? 'today' : 'ahead')) };
                    die.position.set(Math.cos(a) * rad, 0.30, zs * Math.sin(a) * rad);
                    die.rotation.y = rs * a;
                    die.frustumCulled = false;
                    var ds = pieceSpan * TURNS * Math.PI * 2 * rad;
                    die.scale.z = Math.max(0.12, Math.min(2.2, (ds * 0.9) / 0.085));
                    grp.add(die);
                    if (pi === 0 && ai > 0) {
                        var wall = new THREE.Mesh(wallGeo, wallMat);
                        wall.position.set(Math.cos(a) * rad, 0.30, zs * Math.sin(a) * rad);
                        wall.rotation.y = rs * a;
                        wall.frustumCulled = false;
                        grp.add(wall);
                    }
                }
            });
        }).catch(function () {});
    }

    // SubuGlass = the 3D DAW of journeys (Day 00543). Every journey the
    // viewer may see (/api/pulse/journeys — visibility server-side; the
    // page's session cookie rides along) becomes one washer LAYER stacked
    // on the SubuGlass axis — the puck stack. Angle = days from TODAY, and
    // today sits at the same angle on every layer: one playhead down the
    // front. Each layer reaches back to its own genesis (past arc, lit) and
    // forward to its end (future arc, glass); an open-ended journey fades
    // ahead; one not yet started floats ahead of the playhead. Ticks mark
    // the journey's first cycle (its own Moon). Like the browser DAW, the
    // ring is a WINDOW centred on today: half behind, half ahead, the seam at
    // the back; each journey is clipped to it. Replaces the old single
    // 28-MegaSubu ribbon, which was just the primary journey drawn alone.
    // Played from the Runeboard DAW layer (transport | spectraglyph |
    // transport) while SubuGlass is the subject — journeyDawKey below.
    // State persists in localStorage 'rb2.journeyDaw'; ?jw= / ?journeys=
    // still seed it for links.
    var JOURNEY_ZOOMS = [10000, 1000, 100, 50];          // 10K · MEGA · MAJOR · MINOR
    var JOURNEY_ZOOM_LABEL = { 10000: '10K', 1000: 'MEGA', 100: 'MAJOR', 50: 'MINOR' };
    var journeyDaw = (function () {
        var st = { window: 1000, offset: 0, sel: 0, muted: [], solo: null };
        try { var j = JSON.parse(localStorage.getItem('rb2.journeyDaw') || 'null'); if (j) for (var k in st) if (k in j) st[k] = j[k]; } catch (e) {}
        var q = new URLSearchParams(location.search), jw = parseInt(q.get('jw'), 10);
        if (JOURNEY_ZOOMS.indexOf(jw) >= 0) st.window = jw;
        if (JOURNEY_ZOOMS.indexOf(st.window) < 0) st.window = 1000;
        st.only = (q.get('journeys') || '').split(',').map(function (x) { return x.trim(); }).filter(Boolean);
        return st;
    })();
    function saveJourneyDaw() {
        try { localStorage.setItem('rb2.journeyDaw', JSON.stringify({ window: journeyDaw.window, offset: journeyDaw.offset, sel: journeyDaw.sel, muted: journeyDaw.muted, solo: journeyDaw.solo })); } catch (e) {}
    }
    function journeyWindow() { return journeyDaw.window; }
    var journeyStackPromise = null;
    function fetchJourneyStack() {
        if (journeyStackPromise) return journeyStackPromise;
        journeyStackPromise = fetch('/api/pulse/journeys', { credentials: 'same-origin' })
            .then(function (r) { return r.ok ? r.json() : null; })
            .catch(function () { return null; })
            .then(function (j) {
                return (j && Array.isArray(j.journeys)) ? j.journeys : [];
            });
        return journeyStackPromise;
    }
    var journeyStackHosts = [];     // [{grp, mirror}] — redrawn in place on DAW keys
    function redrawJourneyStacks() {
        journeyStackHosts = journeyStackHosts.filter(function (h) {
            var o = h.grp; while (o && o.parent) o = o.parent;
            return o && o.isScene;                       // still mounted somewhere
        });
        journeyStackHosts.forEach(function (h) {
            var dead = [];
            h.grp.traverse(function (o) { if (o.userData && o.userData.journey) dead.push(o); });
            dead.forEach(function (o) { if (o.parent) o.parent.remove(o); });
            hydrateJourneyStack(h.grp, h.mirror, true, h.single);
        });
    }
    function journeyTracks(all) {
        var d = journeyDaw;
        if (d.only && d.only.length) all = all.filter(function (x) { return d.only.indexOf(x.name) >= 0; });
        if (d.solo) { var s = all.filter(function (x) { return x.name === d.solo; }); if (s.length) return s; }
        return all.filter(function (x) { return d.muted.indexOf(x.name) < 0; });
    }
    // Runeboard DAW keys → journey stack. row/col within the 3×3 wand.
    //   spectraglyph (centre): skip-back · today · skip-forward (scrub W/10)
    //                          zoom out · MEGA · zoom in
    //                          — · all tracks · —
    //   transport (sides — the only DAW wand at the docked width, so it
    //   carries everything; DAW conventions):
    //                          rewind (−W/2) · prev track · next track
    //                          stop (back to today) · solo/unsolo · mute/unmute
    //                          record (new journey) · loop (cycle zoom) · fast-forward (+W/2)
    function journeyDawKey(wname, row, col) {
        var d = journeyDaw, W = d.window, msg = null;
        return fetchJourneyStack().then(function (all) {
            all = all || [];
            var sel = all[d.sel] ? all[d.sel].name : null;
            function zoom(step) {
                var i = JOURNEY_ZOOMS.indexOf(d.window) + step;
                d.window = JOURNEY_ZOOMS[Math.max(0, Math.min(JOURNEY_ZOOMS.length - 1, i))];
                msg = 'window ' + JOURNEY_ZOOM_LABEL[d.window];
            }
            if (wname === 'spectraglyph') {
                if (row === 0 && col === 0) { d.offset -= Math.round(W / 10); msg = 'scrub ' + d.offset + 'd'; }
                if (row === 0 && col === 1) { d.offset = 0; msg = 'today'; }
                if (row === 0 && col === 2) { d.offset += Math.round(W / 10); msg = 'scrub +' + d.offset + 'd'; }
                if (row === 1 && col === 0) zoom(-1);
                if (row === 1 && col === 1) { d.window = 1000; msg = 'window MEGA'; }
                if (row === 1 && col === 2) zoom(+1);
                if (row === 2 && col === 1) { d.muted = []; d.solo = null; d.only = []; msg = 'all tracks'; }
            } else {
                if (row === 0 && col === 0) { d.offset -= Math.round(W / 2); msg = 'rewind ' + d.offset + 'd'; }
                if (row === 0 && col === 1 && all.length) { d.sel = (d.sel - 1 + all.length) % all.length; msg = 'track ' + all[d.sel].name; }
                if (row === 0 && col === 2 && all.length) { d.sel = (d.sel + 1) % all.length; msg = 'track ' + all[d.sel].name; }
                if (row === 1 && col === 0) { d.offset = 0; msg = 'today'; }
                if (row === 1 && col === 1 && sel) { d.solo = d.solo === sel ? null : sel; msg = d.solo ? 'solo ' + sel : 'solo off'; }
                if (row === 1 && col === 2 && sel) {
                    var mi = d.muted.indexOf(sel);
                    if (mi >= 0) d.muted.splice(mi, 1); else d.muted.push(sel);
                    msg = (mi >= 0 ? 'unmute ' : 'mute ') + sel;
                }
                if (row === 2 && col === 0) msg = 'new journey: ▲ xo impress floppies/journeys/journey.md --name <name> --set Time.genesis=<YYYY-MM-DD>';
                if (row === 2 && col === 1) {
                    var zi = (JOURNEY_ZOOMS.indexOf(d.window) + 1) % JOURNEY_ZOOMS.length;
                    d.window = JOURNEY_ZOOMS[zi]; msg = 'window ' + JOURNEY_ZOOM_LABEL[d.window];
                }
                if (row === 2 && col === 2) { d.offset += Math.round(W / 2); msg = 'fast-forward +' + d.offset + 'd'; }
            }
            if (!msg) return;
            saveJourneyDaw();
            if (typeof logEvent === 'function') logEvent('daw · ' + msg);
            redrawJourneyStacks();
        });
    }

    // The Mylar's caption strip (.rb2-three-label) names the selected
    // journey while SubuGlass is up: title, where today falls, its span,
    // track i/n, the DAW window and mute/solo state.
    function updateJourneyLabel(all) {
        if (currentSubject !== 'subuglass') return;
        var lbl = document.querySelector('#rb2 .rb2-pane-mylar .rb2-three-label');
        if (!lbl) return;
        var d = journeyDaw, j = all[d.sel];
        if (!j) { lbl.textContent = 'SubuGlass'; return; }
        var where = j.started
            ? 'day ' + j.day + (j.length ? ' / ' + j.length + ' · ' + Math.round(j.progress * 1000) / 10 + '%' : ' · open-ended')
            : 'starts in ' + j.days_until_start + ' day' + (j.days_until_start === 1 ? '' : 's');
        var span = j.genesis + (j.end ? ' → ' + j.end : ' →');
        var state = [];
        if (d.solo === j.name) state.push('solo');
        if (d.muted.indexOf(j.name) >= 0) state.push('muted');
        if (d.offset) state.push('view ' + (d.offset > 0 ? '+' : '') + d.offset + 'd');
        lbl.innerHTML = escapeHtml(j.title || j.name) + (j.primary ? ' ★' : '') +
            '<div class="rb2-journey-sub">' + escapeHtml(where) + ' · ' + escapeHtml(span) +
            ' · track ' + (d.sel + 1) + '/' + all.length + ' · ' + (JOURNEY_ZOOM_LABEL[d.window] || d.window) +
            (state.length ? ' · ' + state.join(' · ') : '') + '</div>' +
            // Calendar: download (session → private included) and subscribe
            // (scoped feed token → webcal://, see journeySubscribe).
            '<div class="rb2-journey-links">' +
                '<a href="/api/calendar.ics?journey=' + encodeURIComponent(j.name) + '" download="' + escapeHtml(j.name) + '.ics">⤓ .ics</a>' +
                ' · <a href="#" data-journey-sub="' + escapeHtml(j.name) + '">◎ subscribe</a>' +
            '</div>';
    }
    // ◎ subscribe — a scoped calendar feed for this journey (minted once per
    // browser via △ pulse feed; the URL is kept in localStorage), handed to
    // the calendar app as webcal:// on the OWNER's Being subdomain
    // (<being>.<domain>/calendar/<token>.ics), https copy on the clipboard.
    // Off a HEXCRAFT domain (localhost) it falls back to /api/calendar/… here.
    function journeySubscribe(name, linkEl) {
        var key = 'rb2.calendarFeedUrl.' + name;
        function open(url) {
            try { navigator.clipboard && navigator.clipboard.writeText(url.replace(/^webcal:/, 'https:')).catch(function () {}); } catch (e) {}
            if (linkEl) linkEl.textContent = '◎ subscribed · link copied';
            if (typeof logEvent === 'function') logEvent('calendar · subscribe ' + name);
            window.location.href = url;
        }
        function feedUrl(j) {
            var m = location.hostname.match(/(?:^|\.)((?:hexcraft|hexperiment)\.dev|hxcft\.xyz)$/);
            if (m && j.being) return 'webcal://' + j.being + '.' + m[1] + j.being_path;
            return 'webcal://' + location.host + j.path;
        }
        var have = null;
        try { have = localStorage.getItem(key); } catch (e) {}
        if (have) { open(have); return; }
        if (typeof hxRun !== 'function') return;
        if (linkEl) linkEl.textContent = '◎ …';
        hxRun('△ pulse feed @' + name + ' json').then(function (out) {
            var j = null; try { j = typeof out === 'string' ? JSON.parse(out) : out; } catch (e) {}
            if (!j || !j.path) {
                var txt = typeof out === 'string' ? out : JSON.stringify(out || '');
                if (linkEl) linkEl.textContent = /log in/i.test(txt) ? '◎ log in to subscribe' : '◎ subscribe failed';
                return;
            }
            var url = feedUrl(j);
            try { localStorage.setItem(key, url); } catch (e) {}
            open(url);
        }).catch(function () { if (linkEl) linkEl.textContent = '◎ subscribe failed'; });
    }

    // single: the docked Mylar shows ONE journey — the DAW's selected track
    // (skip keys switch it); the fullscreen totem shows the whole stack.
    function hydrateJourneyStack(grp, mirror, redraw, single) {
        var zs = mirror ? -1 : 1;
        if (!redraw) journeyStackHosts.push({ grp: grp, mirror: mirror, single: !!single });
        return fetchJourneyStack().then(function (all) {
            all = all || [];
            if (journeyDaw.sel >= all.length) journeyDaw.sel = 0;
            var selName = all[journeyDaw.sel] ? all[journeyDaw.sel].name : null;
            var journeys = single ? (all[journeyDaw.sel] ? [all[journeyDaw.sel]] : []) : journeyTracks(all);
            if (single) updateJourneyLabel(all);
            if (!journeys.length) return;
            // Quiet any baked ribbon under the stack (same pass the old spiral did).
            grp.traverse(function (o) {
                if (!o.isMesh || o.userData.journey) return;
                (Array.isArray(o.material) ? o.material : [o.material]).forEach(function (mat) {
                    if (!mat) return;
                    if (mat.color) { var hsl = { h: 0, s: 0, l: 0 }; mat.color.getHSL(hsl); mat.color.setHSL(0, 0, Math.max(0.3, Math.min(0.55, hsl.l))); }
                    if ('emissiveIntensity' in mat) mat.emissiveIntensity = 0;
                });
            });
            var W = journeyWindow(), HALF = W / 2, TWO_PI = Math.PI * 2;
            var A_TODAY = zs * Math.PI / 2;      // front: z = zs·sin(a) = +1, toward the camera, in either frame
            var H = 0.04, GAP = 0.11, Y0 = 0.30;
            var Ri = 0.98, Ro = 1.16;            // per layer: shrinks up the totem
            var OFF = journeyDaw.offset;         // scrub: days the view centre sits from today
            function ang(rel) { return A_TODAY - zs * ((rel - OFF) / W) * TWO_PI; }  // past one way, future the other
            function grey(L) { return new THREE.Color(cssProbe('oklch(' + L.toFixed(1) + '% 0 0)')); }
            function arc(rel0, rel1, y, mat, tip) {
                rel0 = Math.max(rel0, OFF - HALF + 0.5); rel1 = Math.min(rel1, OFF + HALF - 0.5);   // clip to the window
                if (rel1 - rel0 < 0.5) return null;
                // washerGeo lays the shape flat itself: (cos a, sin a) → (cos a, ·, −sin a),
                // thickness centred. Negate angles when zs>0 so every piece shares
                // the (cos a, ·, zs·sin a) frame the ticks and playhead use.
                var a0 = ang(rel0), a1 = ang(rel1);
                if (zs > 0) { a0 = -a0; a1 = -a1; }
                var lo = Math.min(a0, a1), hi = Math.max(a0, a1);
                var geo = washerGeo(Ro, Ri, H, lo, hi);
                var m = new THREE.Mesh(geo, mat);
                m.position.y = y + H / 2;
                m.userData.journey = true; m.userData.gem = true; m.userData.tip = tip;
                m.frustumCulled = false; m.renderOrder = 1;
                grp.add(m);
                return m;
            }
            var tickGeo = new THREE.BoxGeometry(0.006, 0.008, 1);   // z scaled per layer
            // A point at angle a, radius r, in the washers' frame: rotateX(±90°)
            // maps the shape's (cos a, sin a) to (cos a, ·, zs·sin a).
            function at(o, a, r, y) {
                o.position.set(Math.cos(a) * r, y, zs * Math.sin(a) * r);
                o.rotation.y = Math.atan2(Math.cos(a), zs * Math.sin(a));   // local +z points radially out
            }
            journeys.forEach(function (j, k) {
                var y = Y0 + k * (H + GAP);
                Ro = 1.16 - k * 0.07; Ri = Ro - 0.16;
                // Lit-grey, not white: a near-white top plus key light clips to flat
                // white under the tone curve (measured). White stays the playhead's.
                var L = (j.primary ? 66 : 56 - Math.min(20, k * 5)) + (j.name === selName ? 6 : 0);
                var lit = grey(L), dim = grey(L * 0.45);
                // Low self-glow: light and shadow shape the arc (0.35 burned flat tops white under the tone curve).
                var pastMat = new THREE.MeshStandardMaterial({ color: lit, emissive: lit, emissiveIntensity: 0.1, roughness: 0.35, metalness: 0.15 });
                var futMat = new THREE.MeshStandardMaterial({ color: dim, transparent: true, opacity: j.length == null ? 0.22 : 0.42, roughness: 0.08, metalness: 0 });
                pastMat.userData.hxAnchor = futMat.userData.hxAnchor = 'things.rune';
                var title = (j.title || j.name) + (j.primary ? ' ★' : '') + (j.name === selName ? '  ◂ selected' : '');
                var where = j.started ? ('day ' + j.day + (j.length ? ' / ' + j.length : '') + (j.length ? ' · ' + Math.round(j.progress * 1000) / 10 + '%' : ' · open-ended'))
                                      : ('starts in ' + j.days_until_start + ' day' + (j.days_until_start === 1 ? '' : 's'));
                var span = 'since ' + j.genesis + (j.end ? ' → ' + j.end : '');
                // rel = days relative to today (negative = past)
                var startRel = j.started ? -j.day : j.days_until_start;
                var endRel = j.length != null ? startRel + j.length : W / 2;  // open-ended: fade half a turn ahead
                var pa = j.started ? arc(startRel, 0, y, pastMat, { title: title, sub: where + ' · ' + span }) : null;
                var fa = arc(Math.max(0, startRel), endRel, y, futMat, { title: title + ' — ahead', sub: where + ' · ' + span });
                [pa, fa].forEach(function (m) { if (m) m.userData.journeyRef = { j: j, A: A_TODAY, zs: zs, W: W, OFF: OFF }; });
                // Ticks: the glass's lens cycle (☽ ☿ ♀ ♂ … , ♁ = years) — the ring
                // and the gems inside it are cut by the same calendar (Day 00561).
                var lensName = (typeof subuLens !== 'undefined' && subuLens.cycle) || 'Moon';
                var c = lensName === 'Year' ? { name: 'Year', period: 365.25 } : (lensName === 'Day' ? { name: 'Day', period: 1 } : null);
                (j.cycles || []).forEach(function (cc) { if (!c && cc.name === lensName) c = cc; });
                c = c || (j.cycles || [])[0];
                if (c && c.period > 0 && (c.period / W) * TWO_PI * Ro > 0.03) {
                    var tickMat = new THREE.MeshStandardMaterial({ color: dim, emissive: dim, emissiveIntensity: 0.6, transparent: true, opacity: 0.7 });
                    var d0 = startRel + c.period * Math.max(1, Math.ceil((OFF - HALF - startRel) / c.period));
                    for (var d = d0; d < Math.min(endRel, OFF + HALF) - 0.5; d += c.period) {
                        var a = ang(d), r = (Ri + Ro) / 2;
                        var t = new THREE.Mesh(tickGeo, tickMat);
                        t.scale.z = Ro - Ri;
                        at(t, a, r, y + H + 0.005);
                        t.userData.journey = true; t.frustumCulled = false;
                        grp.add(t);
                    }
                }
            });
            // The playhead: today, one line down the front of every layer.
            var top = Y0 + journeys.length * (H + GAP);
            var head = new THREE.Mesh(new THREE.BoxGeometry(0.02, top - Y0 + 0.08, 0.02),
                new THREE.MeshStandardMaterial({ color: HXC.num('grey-11', 0xffffff), emissive: HXC.num('grey-11', 0xffffff), emissiveIntensity: 0.9 }));
            var ah = ang(0);
            at(head, ah, 1.19, (Y0 + top) / 2);   // just outside the widest (bottom) layer
            head.visible = Math.abs(OFF) < HALF;  // today scrubbed out of the window → hide
            head.userData.journey = true; head.userData.gem = true;
            head.userData.tip = { title: 'today', sub: journeys.length + ' journey' + (journeys.length === 1 ? '' : 's') + ' aligned at today · ' + (JOURNEY_ZOOM_LABEL[W] || W) + ' window' + (OFF ? ' · view ' + (OFF > 0 ? '+' : '') + OFF + 'd' : '') };
            head.frustumCulled = false;
            grp.add(head);
        }).catch(function (e) { console.warn('journey stack:', e && e.message || e); });
    }

    // Forge, things-backed: what a forge actually IS -- what it retired.
    // ?status=entombed (added this session, was previously unreachable --
    // the endpoint hard-excluded entombed content from every query with no
    // override) returns every entombed Thing; grouped by sapphire kind,
    // one arc per kind, each entombed Thing its own die within that kind's
    // single segment -- same self-arc fallback shape fetchGrimoireSpiralData
    // already uses for a root ring with no children. `done: true` on every
    // die -- entombment IS the closed state, there's no "open" entombed
    // Thing.
    var forgeSpiralPromise = null;
    function fetchForgeSpiralData() {
        if (forgeSpiralPromise) return forgeSpiralPromise;
        forgeSpiralPromise = fetch('/api/things?' + chamberQueryString('forge', 'status=entombed') + '&limit=200')
            .then(function (r) { return r.ok ? r.json() : null; })
            .then(function (j) {
                var things = (j && j.things) || [];
                if (!things.length) return null;
                var segs = {}, segArc = {}, segName = {}, segSars = {};
                things.forEach(function (t) {
                    var kind = t.sapphire || t.gem_values && t.gem_values.sapphire || 'untyped';
                    if (!segs[kind]) {
                        segs[kind] = [];
                        segArc[kind] = kind;
                        segName[kind] = kind;
                        segSars[kind] = 0;
                    }
                    segs[kind].push({ doc: t.document_id || '', onyx: t.display_title || t.title || kind, done: true, loc: 1 });
                });
                var arcOrder = Object.keys(segArc).sort();
                var order = arcOrder.slice();
                return { segs: segs, order: order, segArc: segArc, segName: segName, arcOrder: arcOrder, segSars: segSars };
            })
            .catch(function () { return null; });
        return forgeSpiralPromise;
    }

    // ── Chamber columns (Day 00561) — content inside a glass cylinder ──
    // A chamber's content stands INSIDE its glass wall: one loop per level,
    // levels stacked upward, the wall as tall as the loops it holds (capped
    // at maxH so the totem's stack never collides — the levels thin out).
    // levels = [[item…]…]; item = { L (oklch lightness), state: 'done' |
    // 'live' | 'open', tip, doc? (opens the Thing), day? (opens △ day N) }.
    // The wall is pass-through glass: never picked, never highlighted.
    // Tallest a column may stand, per chamber — the totem's headroom is derived
    // from it, so a column never reaches the chamber above (Day 00561).
    var COLUMN_MAX_H = { forge: 0.62, pulse: 0.78, spiral: 1.15 };
    // spiral-as-thing (Day 00562): a column chamber is a Thing — Kind chamber,
    // Name = the chamber — holding Mark.layout, Link.data_source (things |
    // derived), Data.max_h / per_loop / source {query, group_by, derived} and
    // Loc.chamber_order. The values above are the fallback for a node without
    // chamber Things; once they arrive, the Things win.
    var chamberThings = {}, chambersPromise = null;
    function fetchChambers() {
        if (chambersPromise) return chambersPromise;
        chambersPromise = fetch('/api/things?sapphire=chamber&limit=50')
            .then(function (r) { return r.ok ? r.json() : null; })
            .then(function (j) {
                ((j && j.things) || []).forEach(function (th) {
                    var g = th.gem_values || {}, n = g.morganite || g.onyx;
                    if (n) chamberThings[n] = g;
                });
                Object.keys(chamberThings).forEach(function (n) {
                    var d = chamberThings[n].topaz || {};
                    if (typeof d.max_h === 'number') COLUMN_MAX_H[n] = d.max_h;
                });
                return chamberThings;
            })
            .catch(function () { return chamberThings; });
        return chambersPromise;
    }
    function chamberData(n) { return (chamberThings[n] && chamberThings[n].topaz) || {}; }
    function chamberQueryString(n, fallback) {
        var q = (chamberData(n).source || {}).query;
        if (!q || typeof q !== 'object') return fallback;
        return Object.keys(q).map(function (k) { return encodeURIComponent(k) + '=' + encodeURIComponent(q[k]); }).join('&');
    }
    function buildColumn(grp, glassMat, levels, opts) {
        opts = opts || {};
        levels = levels.filter(function (l) { return l && l.length; });
        if (!levels.length) return;
        var R_IN = 1.08, R_WALL = 1.3, Y0 = 0.02;
        var LEVEL_H = Math.min(0.11, (opts.maxH || 0.62) / levels.length);
        var wallH = levels.length * LEVEL_H + 0.04;
        var wallMat = glassMat.clone();
        wallMat.side = THREE.FrontSide;          // DoubleSide transparent glass flickers on itself
        // Record the glass's own opacity: the totem scales opacity from o0, and
        // a wall that arrives after the layer was built had none → read as 1,
        // so a focused column went opaque (Day 00561).
        wallMat.userData.o0 = wallMat.opacity;
        wallMat.userData.columnWall = true;      // the totem fades it the OTHER way round
        var wall = new THREE.Mesh(new THREE.CylinderGeometry(R_WALL, R_WALL, wallH, 72, 1, true), wallMat);
        wall.position.y = Y0 + wallH / 2;
        wall.renderOrder = 2; wall.frustumCulled = false;
        wall.userData.columnWall = true;
        grp.add(wall);
        var mats = {};
        function mat(L, state) {
            var k = Math.round(L) + state;
            if (mats[k]) return mats[k];
            var col = new THREE.Color(cssProbe('oklch(' + L.toFixed(1) + '% 0 0)'));
            var m = state === 'open'
                ? (function () { var gm = new THREE.MeshStandardMaterial({ color: col, transparent: true, opacity: 0.3, roughness: 0.1, metalness: 0, depthWrite: false }); gm.userData.o0 = 0.3; return gm; })()
                : state === 'live'
                    ? new THREE.MeshStandardMaterial({ color: HXC.num('grey-11', 0xffffff), emissive: HXC.num('grey-11', 0xffffff), emissiveIntensity: 0.55, roughness: 0.3, metalness: 0.1 })
                    : new THREE.MeshStandardMaterial({ color: col, emissive: col, emissiveIntensity: 0.15, roughness: 0.4, metalness: 0.1 });
            m.userData.hxAnchor = state === 'live' ? 'page.accent' : 'things.rune';
            return (mats[k] = m);
        }
        var geo = new THREE.BoxGeometry(1, 1, 1);
        levels.forEach(function (loop, lvl) {
            var n = loop.length, slotLen = Math.PI * 2 * R_IN / n;
            loop.forEach(function (it, i) {
                var a = (i / n) * Math.PI * 2;
                var b = new THREE.Mesh(geo, mat(it.L, it.state || 'done'));
                // A sparse loop (Saturn's 1, an arc of 3 gaps) keeps pieces piece-sized
                // and spaced, not stretched into bars around the wall.
                b.scale.set(0.05, LEVEL_H * 0.72, Math.max(0.004, Math.min(0.14, slotLen * 0.8)));   // x radial · y up · z along the loop
                b.position.set(Math.cos(a) * R_IN, Y0 + lvl * LEVEL_H + LEVEL_H * 0.4, Math.sin(a) * R_IN);
                b.rotation.y = -a;
                b.userData.gem = true;
                if (it.doc) b.userData.doc = it.doc;
                if (it.day) b.userData.day = it.day;
                b.userData.tip = it.tip;
                b.frustumCulled = false; b.renderOrder = 1;
                grp.add(b);
            });
        });
    }
    function bandL(i, n, lo, hi) { return n > 1 ? lo + (i / (n - 1)) * (hi - lo) : (lo + hi) / 2; }
    // Forge: its Things, 48 to a loop, Kinds as lightness bands.
    function hydrateForgeColumn(grp, glassMat) {
        return fetchChambers().then(fetchForgeSpiralData).then(function (data) {
            if (!data || !data.order || !data.order.length) return;
            var items = [];
            data.order.forEach(function (kind, ki) {
                (data.segs[kind] || []).forEach(function (it) {
                    items.push({ L: bandL(ki, data.order.length, 38, 82), state: 'done', doc: it.doc,
                                 tip: { title: it.onyx || kind, sub: kind } });
                });
            });
            var per = chamberData('forge').per_loop || 48, levels = [];
            for (var i = 0; i < items.length; i += per) levels.push(items.slice(i, i + per));
            levels.forEach(function (l, li) { l.forEach(function (it) { it.tip.sub += ' · level ' + (li + 1); }); });
            buildColumn(grp, glassMat, levels, { maxH: COLUMN_MAX_H.forge });
        });
    }
    // Pulse: one loop per cycle (Moon at the floor → Saturn on top), cut into
    // its instances — completed lit, the current one bright, the rest glass.
    // An instance opens its first day (△ day N).
    function hydratePulseColumn(grp, glassMat) {
        return fetchChambers().then(fetchPulseTimeSpiralData).then(function (data) {
            if (!data || !data.arcs) return;
            var nA = data.arcs.length;
            var levels = data.arcs.map(function (c, ci) {
                var L = bandL(ci, nA, 86, 46), loop = [];
                for (var idx = 1; idx <= c.total; idx++) {
                    var st = idx <= c.completed ? 'done' : (idx === c.completed + 1 ? 'live' : 'open');
                    var day = c.period ? Math.floor((idx - 1) * c.period) + 1 : null;
                    loop.push({ L: L, state: st, day: day,
                                tip: { title: c.name + ' ' + idx + ' of ' + c.total, sub: (st === 'live' ? 'current' : st === 'done' ? 'completed' : 'ahead') + (day ? ' · from day ' + day + ' · click: read that day' : '') } });
                }
                return loop;
            });
            buildColumn(grp, glassMat, levels, { maxH: COLUMN_MAX_H.pulse });
        });
    }
    // Spiral: one loop per arc, its gaps in segment order (segments alternate
    // lightness inside the arc's band) — done lit, open glass. A gap opens
    // in its Thing / GEMS spaces.
    function hydrateSpiralColumn(grp, glassMat) {
        return fetchChambers().then(fetchSpiralGaps).then(function (data) {
            if (!data || !data.order || !data.order.length) return;
            var arcs = data.arcOrder || [];
            var nA = arcs.length;
            var levels = arcs.map(function (arcName, ai) {
                var loop = [], segs = data.order.filter(function (sg) { return data.segArc[sg] === arcName; });
                var base = bandL(ai, nA, 40, 80);
                segs.forEach(function (sg, si) {
                    (data.segs[sg] || []).forEach(function (g) {
                        loop.push({ L: base + (si % 2 ? 6 : 0), state: g.done ? 'done' : 'open', doc: g.doc,
                                    tip: { title: g.onyx || 'gap', sub: arcName + ' · ' + (data.segName[sg] || sg) + ' · ' + (g.done ? 'done' : 'open') + ' · ' + g.loc + 'L' } });
                    });
                });
                return loop;
            });
            buildColumn(grp, glassMat, levels, { maxH: COLUMN_MAX_H.spiral });
        });
    }

    // `mirror` — the baked-GLB ribbon frame is handedness-flipped by the
    // USD→Blender→GLTF chain; dice for it wind with -z / +rotation.
    // `dataFetcher` defaults to the real Spiral (segment/gap); Grimoire
    // passes fetchGrimoireSpiralData to draw the same ribbon from its own
    // ring tree instead.
    function hydrateSpiralDice(grp, mirror, dataFetcher) {
        var fetchData = dataFetcher || fetchSpiralGaps;
        var zs = mirror ? -1 : 1, rs = mirror ? 1 : -1;
        return fetchData().then(function (data) {
            if (!data || !data.order.length) return;
            // Dim the ribbon's OWN baked material — it's a Houdini-era gold
            // that predates the monochrome canon and now carries no data
            // (arc/segment/gap tiers do that); only touches meshes that
            // exist BEFORE we add our own tiers below, so it never re-dims
            // our own dice/bands.
            (function dimRibbon(root) {
                var targets = [];
                if (root.isMesh) targets.push(root);
                (root.children || []).forEach(function (c) { c.traverse(function (o) { if (o.isMesh) targets.push(o); }); });
                targets.forEach(function (m) {
                    (Array.isArray(m.material) ? m.material : [m.material]).forEach(function (mat) {
                        if (!mat) return;
                        if (mat.color) { var hsl = { h: 0, s: 0, l: 0 }; mat.color.getHSL(hsl); mat.color.setHSL(0, 0, Math.max(0.3, Math.min(0.55, hsl.l))); }
                        if ('emissiveIntensity' in mat) mat.emissiveIntensity = 0;
                    });
                });
            })(grp);
            // Forge winds once (Hex, Day 00561): the made Things are one loop, not three.
            var R0 = 1.28, R1 = 0.67, TURNS = (dataFetcher === fetchForgeSpiralData) ? 1 : 2.25;
            // OKLCH-lightness grey, not THREE's native HSL — HSL's L channel
            // isn't perceptually uniform (equal numeric steps don't look
            // equally spaced), which is why widening the arc slots earlier
            // still read as weak. OKLCH's L is built for exactly this
            // "evenly distinguishable steps" case, and it's the color model
            // the rest of this app's palette (HXColor/cssProbe) already
            // runs on — reuse that same conversion instead of inventing a
            // second one. Cached: same L rounds to the same canvas probe.
            var _oklchCache = {};
            function oklchGrey(Lpercent) {
                var key = Lpercent.toFixed(1);
                if (!_oklchCache[key]) {
                    _oklchCache[key] = new THREE.Color(cssProbe('oklch(' + key + '% 0 0)'));
                }
                return _oklchCache[key];
            }
            var flat = [];
            var segIdxName = [], segIdxSars = [], segIdxId = [];
            data.order.forEach(function (segment, si) {
                var arcIdx = data.arcOrder.indexOf(data.segArc[segment]);
                segIdxName[si] = data.segName[segment];
                segIdxId[si] = segment;      // segments are keyed by their document_id
                segIdxSars[si] = data.segSars[segment];
                data.segs[segment].forEach(function (gap, gi) {
                    flat.push({ seg: si, arc: arcIdx, segName: data.segName[segment], doc: gap.doc, onyx: gap.onyx, first: gi === 0, done: gap.done, loc: gap.loc });
                });
            });
            var dieGeo = new THREE.BoxGeometry(0.17, 0.10, 0.085);
            var wallGeo = new THREE.BoxGeometry(0.2, 0.14, 0.018);
            var wallMat = new THREE.MeshStandardMaterial({ color: HXC.num('grey-11', 0xffffff), transparent: true, opacity: 0.3 });
            var segMats = {};
            var nArcs = Math.max(1, data.arcOrder.length);
            // LOC-weighted ribbon spacing — same mass model as the CLI spiral
            // bars (△ spiral: bar width ∝ loc_estimate), but LOG-weighted
            // (matches overlayGrimoireRings' Math.log(2+count) — raw mass is
            // too skewed: one heavy gap crushes dozens of 1-LOC gaps into
            // slivers thinner than a die, causing overlap).
            var totalW = 0;
            flat.forEach(function (d) { d.w = Math.log(2 + d.loc); totalW += d.w; });
            totalW = totalW || 1;
            var cum = 0.03;
            var arcBounds = []; // { arc, t0, t1 } per arc, built as we walk
            var segBounds = {}; // { t0, t1, seg } per segment, built as we walk
            flat.forEach(function (d, i) {
                var width = (d.w / totalW) * 0.94;
                var t = cum;
                cum += width;
                var a = t * TURNS * Math.PI * 2;
                var rad = R0 - (R0 - R1) * t;
                if (!arcBounds[d.arc]) arcBounds[d.arc] = { arc: d.arc, t0: t, t1: cum, open: 0, done: 0, loc: 0, segs: {} };
                else arcBounds[d.arc].t1 = cum;
                arcBounds[d.arc][d.done ? 'done' : 'open']++;
                arcBounds[d.arc].loc += d.loc;
                arcBounds[d.arc].segs[d.seg] = 1;
                if (!segBounds[d.seg]) segBounds[d.seg] = { seg: d.seg, arc: d.arc, t0: t, t1: cum, open: 0, done: 0, loc: 0 };
                else segBounds[d.seg].t1 = cum;
                segBounds[d.seg][d.done ? 'done' : 'open']++;
                segBounds[d.seg].loc += d.loc;
                if (!segMats[d.seg]) {
                    // Arc owns the lightness BAND (OKLCH L, 0-100 scale);
                    // segments inside it nest a SMALLER variance so arc-
                    // membership actually reads as color. Each arc gets a
                    // full slot of the 20-85 range (arcSlot); segment nudge
                    // is capped at a fraction of ONE slot so it can never
                    // bleed into a neighboring arc's band.
                    var arcSlot = 65 / nArcs;
                    var arcL = 20 + d.arc * arcSlot + arcSlot / 2;
                    var segNudge = ((d.seg * 0.618034) % 1 - 0.5) * arcSlot * 0.6;
                    var finalL = Math.max(8, Math.min(92, arcL + segNudge));
                    var col = oklchGrey(finalL);
                    // Bold=done, dim=open (ts-004 spec). Opacity alone wasn't
                    // reading in the 3D view — open dice now ALSO carry a
                    // darkened base lightness, not just lower alpha, so the
                    // done/open split survives retint (which preserves each
                    // material's own lightness) and reads at a glance.
                    var dimCol = oklchGrey(finalL * 0.4);
                    segMats[d.seg] = {
                        done: new THREE.MeshStandardMaterial({ color: col, emissive: col, emissiveIntensity: 0.35, roughness: 0.35, metalness: 0.15 }),
                        open: new THREE.MeshStandardMaterial({ color: dimCol, transparent: true, opacity: 0.45, roughness: 0.08, metalness: 0 })
                    };
                    segMats[d.seg].done.userData.hxAnchor = 'things.rune';
                    segMats[d.seg].open.userData.hxAnchor = 'things.rune';
                }
                var die = new THREE.Mesh(dieGeo, d.done ? segMats[d.seg].done : segMats[d.seg].open);
                if (d.doc) die.userData.doc = d.doc;
                die.userData.tip = { title: d.onyx || 'gap', sub: d.segName + ' — ' + (d.done ? 'done' : 'open') + ' · ' + d.loc + 'L' };
                die.position.set(Math.cos(a) * rad, 0.30, zs * Math.sin(a) * rad);  // top cake layer — gap dice
                die.rotation.y = rs * a;
                die.frustumCulled = false;
                // Fit the die to its LOCAL loc-weighted arc slot — tight near
                // the center, roomy outside, wider for heavier gaps — so
                // neighbors never overlap and z-fight.
                var ds = width * TURNS * Math.PI * 2 * rad;
                die.scale.z = Math.max(0.28, Math.min(2.2, (ds * 0.9) / 0.085));
                grp.add(die);
                if (d.first && i > 0) {
                    // The boundary is exactly this slot's start under the
                    // cumulative model — no half-span approximation needed.
                    var wall = new THREE.Mesh(wallGeo, wallMat);
                    wall.position.set(Math.cos(a) * rad, 0.30, zs * Math.sin(a) * rad);  // rides with dice, same cake layer
                    wall.rotation.y = rs * a;
                    wall.frustumCulled = false;
                    grp.add(wall);
                }
            });
            // Three tiers, one per Spiral grammar level (Arc → Segment → Gap):
            //   arc band     — near the base, right against the baked ribbon
            //   segment band — middle, one per segment
            //   gap dice     — top (built above, in the main flat.forEach)
            // Continuous extruded ribbon geometry — shared vertices between
            // samples (smooth curve, no sawtooth) AND a real rectangular
            // cross-section (top/bottom/side faces) so each tier reads as an
            // actual raised band, not a flush zero-thickness plane.
            function buildSpiralBandGeo(t0, t1, radialOffset, halfW, yBot, yTop) {
                var steps = Math.max(8, Math.round((t1 - t0) * 80));
                var positions = [], indices = [];
                for (var i = 0; i <= steps; i++) {
                    var t = t0 + (t1 - t0) * (i / steps);
                    var a = t * TURNS * Math.PI * 2;
                    var rad = R0 - (R0 - R1) * t + radialOffset;
                    var cx = Math.cos(a), cz = zs * Math.sin(a);
                    var rIn = rad - halfW, rOut = rad + halfW;
                    // 4 corners per sample: inner-bottom, outer-bottom, outer-top, inner-top
                    positions.push(cx * rIn, yBot, cz * rIn);
                    positions.push(cx * rOut, yBot, cz * rOut);
                    positions.push(cx * rOut, yTop, cz * rOut);
                    positions.push(cx * rIn, yTop, cz * rIn);
                    if (i > 0) {
                        var p = (i - 1) * 4, c = i * 4;
                        // top face, bottom face, outer side, inner side
                        indices.push(p + 3, p + 2, c + 3, p + 2, c + 2, c + 3);
                        indices.push(p + 0, c + 0, p + 1, c + 0, c + 1, p + 1);
                        indices.push(p + 1, c + 1, p + 2, c + 1, c + 2, p + 2);
                        indices.push(p + 3, c + 3, p + 0, c + 3, c + 0, p + 0);
                    }
                }
                var geo = new THREE.BufferGeometry();
                geo.setAttribute('position', new THREE.Float32BufferAttribute(positions, 3));
                geo.setIndex(indices);
                geo.computeVertexNormals();
                return geo;
            }
            // All three tiers share the SAME cross-section thickness as a
            // gap die (0.10) — arc/segment bands were thinner slivers before,
            // which read as a different scale of object instead of a peer
            // tier in the same Arc→Segment→Gap hierarchy.
            arcBounds.forEach(function (b) {
                if (!b) return;
                var arcL = 20 + b.arc * (65 / nArcs) + (65 / nArcs) / 2;
                var bandCol = oklchGrey(arcL);
                var bandMat = new THREE.MeshStandardMaterial({ color: bandCol, roughness: 0.5, metalness: 0.1, side: THREE.DoubleSide });
                bandMat.userData.hxAnchor = 'things.rune';
                var band = new THREE.Mesh(buildSpiralBandGeo(b.t0, b.t1, 0.045, 0.085, 0.0, 0.10), bandMat);
                band.frustumCulled = false;
                var arcName = data.arcOrder[b.arc] || 'untagged';
                var nSegs = Object.keys(b.segs).length;
                band.userData.tip = { title: 'arc: ' + arcName, sub: nSegs + ' segments · ' + b.open + ' open / ' + b.done + ' done · ' + b.loc + 'L' };
                grp.add(band);
            });
            Object.keys(segBounds).forEach(function (k) {
                var s = segBounds[k];
                var arcSlot = 65 / nArcs;
                var arcL = 20 + s.arc * arcSlot + arcSlot / 2;
                var segNudge = ((s.seg * 0.618034) % 1 - 0.5) * arcSlot * 0.6;
                var segCol = oklchGrey(Math.max(8, Math.min(92, arcL + segNudge)));
                var segMat = new THREE.MeshStandardMaterial({ color: segCol, roughness: 0.5, metalness: 0.1, side: THREE.DoubleSide });
                segMat.userData.hxAnchor = 'things.rune';
                var band = new THREE.Mesh(buildSpiralBandGeo(s.t0, s.t1, 0.09, 0.07, 0.14, 0.24), segMat);
                band.frustumCulled = false;
                var sars = segIdxSars[s.seg];
                if (segIdxId[s.seg] && segIdxId[s.seg] !== '?') band.userData.doc = segIdxId[s.seg];
                band.userData.tip = { title: segIdxName[s.seg] || 'segment', sub: (typeof sars === 'number' ? 'SARS ' + sars.toFixed(1) + ' · ' : '') + s.open + ' open / ' + s.done + ' done · ' + s.loc + 'L' };
                grp.add(band);
            });
        });
    }

    // ── The World — all divisions as one equal totem ───────────────────
    // Fullscreen shows the full world: every division stacked on the
    // shared axis. The camera attends to whichever subject the Runeboard
    // Mylar holds; the rest dim. The Slab is the actor — alone it works
    // full-width in its own slot (rolling); focused on forge (making) or
    // hexcube/grimoire (placing) it travels into that washer's hole.
    var worldTotem = null;
    // Stack order = dot order, read top-down (index rises with Y, so the
    // array is bottom-up): portal · subu · spiral · pulse · hexcube ·
    // grimoire · [slab home] · forge. The Spiral sits right under SubuGlass
    // (Day 00543): the journey stack above SubuGlass and the Spiral's
    // segments/gaps are the same time, read two ways. The slab is the
    // traveler — its home slot sits between grimoire and forge, and it
    // docks monotonically.
    var WORLD_ORDER = ['forge', 'grimoire', 'hexcube', 'pulse', 'spiral', 'subuglass', 'portal'];
    var WORLD_GAP = 0.72;
    // Extra room ABOVE a chamber — SubuGlass carries the journey stack
    // (one layer per journey rising off its puck), so it gets headroom
    // instead of borrowing Portal's slot.
    var WORLD_HEADROOM = { subuglass: 0.42 };
    // Columns stand as tall as their data (Day 00561): headroom = column height
    // + clearance for the chamber above (a baked tank like SubuGlass reaches
    // ~0.3 below its own slot) − the standard gap.
    ['forge', 'pulse', 'spiral'].forEach(function (s) {
        WORLD_HEADROOM[s] = Math.max(0, COLUMN_MAX_H[s] + 0.36 - 0.72);
    });
    // Slot Y per chamber: cumulative gaps (+ headroom), centred on 0.
    function worldSlotYs() {
        var ys = [], y = 0;
        WORLD_ORDER.forEach(function (s, i) {
            var prevS = WORLD_ORDER[i - 1];
            var room = COLUMN_MAX_H[prevS] != null ? Math.max(0, COLUMN_MAX_H[prevS] + 0.36 - 0.72) : (WORLD_HEADROOM[prevS] || 0);
            if (i > 0) y += WORLD_GAP + room;
            ys.push(y);
        });
        var mid = (ys[0] + ys[ys.length - 1]) / 2;
        var out = {};
        WORLD_ORDER.forEach(function (s, i) { out[s] = ys[i] - mid; });
        return out;
    }
    var SLAB_DOCKS = { portal: true, forge: true, hexcube: true, grimoire: true, subuglass: true, spiral: true, pulse: true };

    function teardownWorldTotem() {
        if (!worldTotem) return;
        Lmnl3D.clearPanelFor(worldTotem);
        cancelAnimationFrame(worldTotem.raf);
        try { worldTotem.renderer.dispose(); } catch (_) {}
        var dom = worldTotem.renderer.domElement;
        if (dom && dom.parentNode) dom.parentNode.removeChild(dom);
        worldTotem = null;
    }

    function worldTotemFocus(subject) {
        if (worldTotem) worldTotem.focus = subject;
    }

    // Swap a totem layer's procedural division for its baked GLB when the
    // bake is real houdini-grammar geometry (placeholder Saturn bakes stay
    // procedural). The layer GROUP survives — docking, dim, spin, and the
    // Slab's travel all target the group, only its contents change.
    function bakeTotemLayer(layers, s, keep) {
        // Columns are procedural only (Day 00561): their content arrives
        // async, so the empty-layer fallback below would build a second one.
        if (s === 'forge' || s === 'pulse' || s === 'spiral') return;
        // If the layer started empty (BAKED subject) and the asset never
        // arrives, fall back to the procedural division so the chamber is
        // never a hole in the stack.
        function fillProcedural() {
            var grp = layers[s];
            if (!grp || grp.children.length > (keep ? 1 : 0)) return;
            var pg = buildDivisionGroup(s, PUCK_DEFS[s]);
            // Mount the procedural group itself (identity transform — same
            // as moving its children, which ignored its transform), so async
            // additions made AFTER this — the SubuGlass journey stack, gems
            // fetched later — land in the scene instead of an orphan group.
            pg.position.set(0, 0, 0); pg.rotation.set(0, 0, 0); pg.scale.set(1, 1, 1);
            grp.add(pg);
        }
        bakedTemplate(s).then(function (tpl) {
            // Previously gated on `tpl.houdini` -- meant to keep unfinished
            // placeholder bakes (Saturn) out of the fullscreen totem, but
            // its actual check (ruby.source containing 'world_houdini')
            // excludes every legitimate NON-Houdini bake too, not just
            // placeholders. SubuGlass's baked asset is a real, finished
            // Blender bake ("Blender v5.1.2" in its own USD header) -- it
            // was silently falling to fillProcedural()'s generic cylinder
            // (no `case 'subuglass'` in buildDivisionGroup's switch at all)
            // every time in fullscreen, never reaching hydrateTimeSpiralDice
            // or overlaySubuGlobs, even though the exact same template and
            // overlay calls worked fine in the docked pane (mountGlb has no
            // such gate). `tpl` already being non-null means a real GLB
            // successfully parsed -- that's the actual "is this real
            // content" signal; whether Houdini or Blender produced it is
            // irrelevant to whether it should mount.
            if (!tpl || !layers[s]) { fillProcedural(); return; }
            (function () {
                {
                    var grp = layers[s];
                    if (!grp || !grp.parent) return;
                    var mdl = cloneBake(tpl.scene);
                    tuneLoadedMeshes(mdl, true, s);
                    if (s === 'subuglass') overlaySubuGlobs(mdl);
                    if (s === 'grimoire') overlayGrimoireRings(mdl);
                    // Spiral's dice/bands are built from an async fetch
                    // (fetchSpiralGaps) -- previously fired-and-forgot here,
                    // so the synchronous mount sequence below ran BEFORE the
                    // data arrived, then a LATER re-render of this same
                    // function (hover/resize/refresh) tore down and replaced
                    // mdl via the grp.remove loop before the original fetch
                    // ever resolved -- the dice landed on an already-
                    // orphaned mdl, real geometry, zero visible result.
                    // Await it here so mounting only happens once mdl
                    // actually has its content, closing the race instead of
                    // losing it.
                    var spiralReady = (s === 'spiral')
                        ? hydrateSpiralDice(mdl.getObjectByName('ribbon') || mdl, true)
                        : (s === 'grimoire')
                            ? hydrateSpiralDice(mdl.getObjectByName('ribbon') || mdl, true, fetchGrimoireSpiralData)
                            : (s === 'pulse')
                                ? hydrateTimeSpiralDice(mdl.getObjectByName('ribbon') || mdl, true, fetchPulseTimeSpiralData)
                                : Promise.resolve();
                    (spiralReady || Promise.resolve()).then(function () {
                        if (!grp.parent) return; // torn down while we waited
                        // Fit to the division footprint (R=1.35 → width 2.7) —
                        // except the Slab, which keeps its traveler footprint
                        // (0.53 outer) so the existing solo-2.55×/docked-1×
                        // scale logic still fits it through every chamber hole.
                        var fitW = (s === 'slab') ? 1.06 : 2.7;
                        var box = new THREE.Box3().setFromObject(mdl);
                        var size = box.getSize(new THREE.Vector3());
                        mdl.scale.multiplyScalar(fitW / (Math.max(size.x, size.z) || 1));
                        var b2 = new THREE.Box3().setFromObject(mdl);
                        var c2 = b2.getCenter(new THREE.Vector3());
                        mdl.position.x -= c2.x; mdl.position.z -= c2.z; mdl.position.y -= c2.y;
                        for (var i = grp.children.length - 1; i >= 0; i--) {
                            if (grp.children[i] !== keep) grp.remove(grp.children[i]);
                        }
                        grp.add(mdl);
                        // Journey stack on the slot itself (world frame, like the
                        // procedural slot) — AFTER the clear above, which would wipe it.
                        if (s === 'subuglass') hydrateJourneyStack(grp, false);
                        setTimeout(retintScenes, 50);
                        // Re-mark base opacities so the dim pass scales the new
                        // materials instead of clamping them to 1.
                        grp.traverse(function (o) {
                            if (!o.isMesh) return;
                            (Array.isArray(o.material) ? o.material : [o.material]).forEach(function (m) {
                                if (m.userData.o0 == null) m.userData.o0 = m.transparent ? m.opacity : 1;
                                m.transparent = true;
                            });
                        });
                    });
                }
            })();
        }).catch(function () { fillProcedural(); });
    }

    function initWorldTotem(container, focusSubject) {
        loadThreeJs(function () {
            if (!window.THREE || !container.isConnected) return;
            teardownWorldTotem();
            var W = container.clientWidth || window.innerWidth;
            var H = container.clientHeight || window.innerHeight;
            var renderer = new THREE.WebGLRenderer({ antialias: true, alpha: true });
            renderer.setPixelRatio(window.devicePixelRatio || 1);
            renderer.setSize(W, H);
            renderer.setClearColor(HXC.num('grey-1', 0x05080a), 0.96);
            container.appendChild(renderer.domElement);

            var scene = HXC.track(new THREE.Scene());
            applyStudioLook(renderer, scene);   // tone curve + studio reflections + light balance
            var camera = new THREE.PerspectiveCamera(36, W / H, 0.1, 100);

            var layers = {};
            var n = WORLD_ORDER.length;
            // Houdini-baked subjects start EMPTY — their GLB fills the
            // layer directly (no procedural stand-in flashing first).
            var BAKED = { subuglass: 1, slab: 1, grimoire: 1, hexcube: 1 };   // spiral/pulse/forge are procedural columns (Day 00561)
            var slotYs = worldSlotYs();
            WORLD_ORDER.forEach(function (s, i) {
                var grp = BAKED[s] ? new THREE.Group() : buildDivisionGroup(s, PUCK_DEFS[s]);
                grp.position.y = slotYs[s];
                grp.userData.slotY = grp.position.y;
                grp.userData.dim = s === focusSubject ? 1 : 0;
                scene.add(grp);
                layers[s] = grp;
            });
            // Slab — its own space above the stack; travels into washers.
            var slab = BAKED.slab ? new THREE.Group() : buildDivisionGroup('slab', PUCK_DEFS.slab);
            // Home = the slab's slot in the dot order: between grimoire and
            // forge — by name, so reordering chambers can't move it.
            var slabHomeY = (slotYs.grimoire + slotYs.forge) / 2;
            slab.position.y = slabHomeY;
            slab.userData.slotY = slabHomeY;
            slab.userData.dim = focusSubject === 'slab' ? 1 : 0;
            scene.add(slab);
            layers.slab = slab;

            // HexCube dice — the 3×3-in-3×3 lives ON the Slab (placing).
            // Eight cells as dice, the center cell recursing into a micro
            // 3×3 of the next level. Rises when the Slab docks at HexCube.
            var slabDice = new THREE.Group();
            (function () {
                var hcDef = PUCK_DEFS.hexcube;
                var dieMat = new THREE.MeshStandardMaterial({
                    color: hcDef.core, emissive: hcDef.core,
                    emissiveIntensity: 0.3, roughness: 0.3, metalness: 0.2
                });
                var dieGeo = new THREE.BoxGeometry(0.11, 0.11, 0.11);
                var micGeo = new THREE.BoxGeometry(0.035, 0.035, 0.035);
                var g3 = [-1, 0, 1];
                g3.forEach(function (gx) { g3.forEach(function (gz) {
                    if (gx === 0 && gz === 0) {
                        g3.forEach(function (mx) { g3.forEach(function (mz) {
                            var md = new THREE.Mesh(micGeo, dieMat);
                            md.position.set(mx * 0.05, 0.15, mz * 0.05);
                            slabDice.add(md);
                        }); });
                    } else {
                        var d = new THREE.Mesh(dieGeo, dieMat);
                        d.position.set(gx * 0.3, 0.185, gz * 0.3);
                        d.rotation.y = (gx * 3 + gz) * 0.35;
                        slabDice.add(d);
                    }
                }); });
            })();
            slabDice.scale.setScalar(0.001);
            // The dice world's opening dice rest on the Slab (Day 00562, Hex): the
            // same dice the dice world starts with, small, around the tray ring.
            // Entering one is the way in — the dice world opens inside that die.
            var slabTriptych = new THREE.Group();
            var slabDiceAsked = false;
            function buildSlabDice() {
                var DCx = window.DC;
                if (!DCx || !DCx.dice || !worldTotem) return;
                for (var r = slabTriptych.children.length - 1; r >= 0; r--) slabTriptych.remove(slabTriptych.children[r]);
                var list = DCx.dice.filter(function (d) { return d.mesh && d.mesh.geometry; });
                var n = list.length;
                list.forEach(function (die, i) {
                    var geo = die.mesh.geometry.clone();
                    geo.computeBoundingSphere();
                    var rad = (geo.boundingSphere && geo.boundingSphere.radius) || 1;
                    var mats = (Array.isArray(die.mesh.material) ? die.mesh.material : [die.mesh.material]).map(function (m) {
                        var c = m.clone(); c.transparent = true; c.userData = { o0: 1 }; return c;
                    });
                    var mesh = new THREE.Mesh(geo, Array.isArray(die.mesh.material) ? mats : mats[0]);
                    mesh.scale.setScalar(0.05 / rad);
                    mesh.rotation.set(0.5 + i * 0.7, i * 1.1, 0.3);
                    var key = slabDieKey(die);
                    var cb = die.cube || {};
                    mesh.userData.slabDie = key;
                    mesh.userData.tip = { title: (cb.title && cb.onyx && cb.title !== cb.onyx ? cb.onyx + ' \u00b7 ' + cb.title : (cb.title || cb.onyx || (die.solid && die.solid.solid) || 'die')),
                                          sub: 'enter \u2014 the dice world, inside this die' };
                    var hold = new THREE.Group();
                    var a = Math.PI / 2 + i * (Math.PI * 2 / Math.max(n, 1));
                    hold.position.set(Math.cos(a) * 0.37, 0.17, Math.sin(a) * 0.37);
                    hold.userData.triBase = 0.17;
                    hold.add(mesh);
                    slabTriptych.add(hold);
                });
            }
            slabTriptych.scale.setScalar(0.001);
            var slabRiders = new THREE.Group();
            slabRiders.add(slabDice); slabRiders.add(slabTriptych);
            slab.add(slabRiders);

            // Clean-room rig — bright, even, white; brilliance over mood.
            scene.add(new THREE.AmbientLight(HXC.num('grey-11', 0xffffff), 0.5));
            scene.add(new THREE.HemisphereLight(HXC.num('grey-11', 0xffffff), HXC.num('grey-9', 0xb8c4c0), 0.8));
            var key = new THREE.DirectionalLight(HXC.num('grey-11', 0xffffff), 1.25);
            key.position.set(3, 6, 4); scene.add(key);
            var fillL = new THREE.DirectionalLight(HXC.num('grey-11', 0xffffff), 0.5);
            fillL.position.set(-5, 1, 2); scene.add(fillL);
            var fillB = new THREE.DirectionalLight(HXC.num('grey-11', 0xffffff), 0.4);
            fillB.position.set(0, 2, -5); scene.add(fillB);
            var under = new THREE.PointLight(HXC.num('072_92-0_104-214_7', 0x4ab8d0), 0.6, 12);
            under.position.set(0, -3, 2); scene.add(under);

            // Mark base opacities so the dim pass can scale them.
            Object.keys(layers).forEach(function (s) {
                layers[s].traverse(function (o) {
                    if (o.isMesh) {
                        (Array.isArray(o.material) ? o.material : [o.material]).forEach(function (m) {
                            if (m.userData.o0 == null) m.userData.o0 = m.transparent ? m.opacity : 1;
                            m.transparent = true;
                        });
                    }
                });
            });
            // The new meshes: houdini-baked divisions replace their
            // procedural stand-ins in place (async, per layer). The slab's
            // riding dice survive the swap.
            Object.keys(layers).forEach(function (s) { bakeTotemLayer(layers, s, s === 'slab' ? slabRiders : null); });

            var mouse = { down: false, x: 0, y: 0, moved: 0 };
            var eul = { x: 0.12, y: 0.6 };
            // No more hover-parallax (pointer position used to steer a soft
            // gaze even when not dragging) — it made the totem feel like it
            // was reacting to accidental mouse position instead of
            // intentional input. Idle auto-spin (AUTO_SPIN_RATE, in the
            // render loop below) replaces it: the totem turns on its own
            // when untouched, and ONLY a drag changes the view otherwise.
            // ndc/raycaster stay — picking which chamber is under the
            // pointer (the hover highlight/tooltip) is a separate, already
            // correctly-scoped mechanism, untouched here.
            var AUTO_SPIN_RATE = 0.0012;
            // Spin eases to a stop while the pointer rests on a chamber and
            // eases back up after it leaves (Day 00561) — 0 = still, 1 = full.
            var spinK = 1;
            var ndc = new THREE.Vector2(-2, -2);
            var raycaster = new THREE.Raycaster();
            var camY = layers[focusSubject] ? layers[focusSubject].userData.slotY : 0;
            // Pointer events (not mouse) — see the matching note on the
            // single-mylar 3D view above. Without this, touch drags on the
            // totem fell through as unhandled gestures the feed's own
            // document-level touch listeners picked up instead.
            renderer.domElement.style.touchAction = 'none';
            renderer.domElement.addEventListener('pointerdown', function (e) {
                mouse.down = true; mouse.moved = 0; mouse.x = e.clientX; mouse.y = e.clientY;
                if (renderer.domElement.setPointerCapture) {
                    try { renderer.domElement.setPointerCapture(e.pointerId); } catch (_) {}
                }
            });
            window.addEventListener('pointerup', function () { mouse.down = false; });
            window.addEventListener('pointercancel', function () { mouse.down = false; });
            // Leaving the canvas clears the hover, so the spin eases back up.
            renderer.domElement.addEventListener('pointerleave', function () { ndc.set(-2, -2); });
            renderer.domElement.addEventListener('pointermove', function (e) {
                if (mouse.down) e.preventDefault();
                var r = renderer.domElement.getBoundingClientRect();
                ndc.x = ((e.clientX - r.left) / r.width) * 2 - 1;
                ndc.y = -((e.clientY - r.top) / r.height) * 2 + 1;
                if (mouse.down) {
                    mouse.moved += Math.abs(e.clientX - mouse.x) + Math.abs(e.clientY - mouse.y);
                    // Grab-and-turn: dragging right turns the totem's face right
                    // (the camera orbits the other way). It ran inverted before.
                    eul.y -= (e.clientX - mouse.x) * 0.006;
                    eul.x += (e.clientY - mouse.y) * 0.004;
                    eul.x = Math.max(-1.2, Math.min(1.2, eul.x));
                    mouse.x = e.clientX; mouse.y = e.clientY;
                }
            });
            // Pick — which division (and which mesh) is under the pointer.
            function pickSubject() {
                raycaster.setFromCamera(ndc, camera);
                var hits = raycaster.intersectObjects(scene.children, true);
                // Gems beat glass beat nothing — the shared pick rule; then
                // resolve the winning mesh's chamber.
                var mesh = pickBest(hits);
                var o = mesh;
                while (o && !o.userData.subjectKey) o = o.parent;
                if (mesh && o && o.userData.subjectKey) {
                    worldTotem && (worldTotem.hoverMesh = mesh);
                    return o.userData.subjectKey;
                }
                if (worldTotem) worldTotem.hoverMesh = null;
                return null;
            }
            Object.keys(layers).forEach(function (s) { layers[s].userData.subjectKey = s; });
            // Click a division → the Runeboard focuses it (drags don't
            // click) and the bar drills the chamber's name out of the noise.
            renderer.domElement.addEventListener('click', function () {
                if (mouse.moved > 6) return;
                var s = pickSubject();
                var mi = worldTotem.hoverMesh ? tipInfoFor(worldTotem.hoverMesh) : null;
                // A piece that IS something opens it, here as in the Mylar (Day 00561):
                // a Thing → its Thing / GEMS spaces; a Pulse instance or a calendar
                // day → △ day N. Only bare chamber geometry focuses the chamber.
                var hm = worldTotem.hoverMesh;
                if (hm) {
                    var hdoc = null, ho = hm;
                    while (ho && !hdoc) { hdoc = ho.userData && ho.userData.doc; ho = ho.parent; }
                    if (hdoc) { openThingInPlace(hdoc); return; }
                    if (hm.userData.day) { openDayInPlace(hm.userData.day); return; }
                    var hday = journeyHit(hm, pickBest.point);
                    if (hday) { openDayInPlace(hday.day); return; }
                }
                // A die on the Slab → the dice world, inside that die (Day 00562).
                var sdo = worldTotem.hoverMesh, sdk = null;
                while (sdo && !sdk) { sdk = sdo.userData && sdo.userData.slabDie; sdo = sdo.parent; }
                if (sdk) { enterDiceWorld({ die: sdk }); return; }
                if (s) {
                    // The walk's record goes to the Runeboard's terminal output (the
                    // Portal transcript) — not a panel of its own over the world.
                    portalEcho('\u25b3 ' + s + (mi && mi.title ? ' \u00b7 ' + mi.title : ''));
                }
                if (s && s !== worldTotem.focus) {
                    setSubject(s);
                    updateRb2Bar();
                    if (barFx) barFx.announce(s.toUpperCase(), SUBJECT_DOT_COLORS[s] || swatch('terminal-cursor'));
                    // The Mylar keeps the lens you were in (Day 00561) — it used
                    // to be forced to '2d', the straight-down top view.
                    var p2 = document.querySelector('#rb2 .rb2-pane-mylar');
                    if (p2) renderMylarPane(p2, s, currentView);
                }
            });
            // Scroll = dolly the world; never the page behind it.
            var worldDist = 6.4;
            var diveK = 0, diveWant = 0, diveCb = null, diveT0 = 0;
            renderer.domElement.addEventListener('wheel', function (e) {
                e.preventDefault();
                worldDist = Math.max(2.8, Math.min(13, worldDist * (1 + e.deltaY * 0.0012)));
            }, { passive: false });

            worldTotem = { renderer: renderer, scene: scene, camera: camera, layers: layers, focus: focusSubject, hover: null, hoverMesh: null, raf: 0, container: container };
            // The wand's hands on the world: expose the closure camera.
            worldTotem.eul = eul;
            worldTotem.flat = 0;
            worldTotem.dolly = function (k) { worldDist = Math.max(2.8, Math.min(13, worldDist * k)); };
            worldTotem.resetCam = function () { eul.x = 0.12; eul.y = 0.6; worldDist = 6.4; worldTotem.flat = 0; };
            Lmnl3D.attach(worldTotem);
            var lastTipMesh = null;
            // Hover names itself on the bar (as in the Mylar); clicks are logged to the
            // Runeboard's terminal output. No panel over the world.
            // Inbound sync — the mylar pane hovered something; light the
            // twin mesh inside the world.
            var totemSynced = null;
            HoverSync.on(function (k, src) {
                if (!worldTotem || src === worldTotem) return;
                if (totemSynced && totemSynced.userData.__origMat) {
                    var cl = totemSynced.material;
                    totemSynced.material = totemSynced.userData.__origMat;
                    delete totemSynced.userData.__origMat;
                    (Array.isArray(cl) ? cl : [cl]).forEach(function (c) { try { c.dispose(); } catch (e) {} });
                }
                totemSynced = null;
                if (!k) return;
                scene.traverse(function (o) {
                    if (totemSynced || !o.isMesh) return;
                    var i = tipInfoFor(o);
                    if (i && i.title === k) totemSynced = o;
                });
                if (totemSynced && !totemSynced.userData.__origMat) {
                    totemSynced.userData.__origMat = totemSynced.material;
                    var mats = Array.isArray(totemSynced.material) ? totemSynced.material : [totemSynced.material];
                    var clones = mats.map(function (m) {
                        var c = m.clone();
                        if (c.emissive) c.emissiveIntensity = (c.emissiveIntensity || 0.2) * 2 + 0.25;
                        return c;
                    });
                    totemSynced.material = Array.isArray(totemSynced.material) ? clones : clones[0];
                }
            });

            function loop() {
                if (!worldTotem) return;
                if (!container.isConnected) { teardownWorldTotem(); return; }
                var cw = container.clientWidth, ch = container.clientHeight;
                if (cw && ch && (renderer.domElement.width !== Math.round(cw * (window.devicePixelRatio || 1)) ||
                    renderer.domElement.height !== Math.round(ch * (window.devicePixelRatio || 1)))) {
                    renderer.setSize(cw, ch, false);
                    camera.aspect = cw / ch; camera.updateProjectionMatrix();
                }
                var focus = worldTotem.focus;
                // Hover pre-light — the division under the pointer warms up.
                worldTotem.hover = mouse.down ? null : pickSubject();
                if (worldTotem.hoverMesh !== lastTipMesh) {
                    lastTipMesh = worldTotem.hoverMesh;
                    var wki = lastTipMesh ? tipInfoFor(lastTipMesh) : null;
                    HoverSync.set(wki ? wki.title : null, worldTotem);
                    setBarHint(wki ? wki.title : null, wki ? wki.sub : '', false);
                }
                renderer.domElement.style.cursor = worldTotem.hover && worldTotem.hover !== focus ? 'pointer' : '';
                Object.keys(layers).forEach(function (s) {
                    var grp = layers[s];
                    var want = (s === focus) ? 1 : (s === worldTotem.hover ? 0.5 : 0);
                    // The Slab stays lit when it's working with the focus.
                    if (s === 'slab' && SLAB_DOCKS[focus]) want = 1;
                    grp.userData.dim += (want - grp.userData.dim) * 0.08;
                    var d = 0.16 + 0.84 * grp.userData.dim;
                    grp.traverse(function (o) {
                        if (o.isMesh) {
                            (Array.isArray(o.material) ? o.material : [o.material]).forEach(function (m) {
                                // A column's wall inverts (Day 00561, Hex): the focused
                                // column's glass goes faint so you see into it; the
                                // others show their glass at full strength.
                                var dm = m.userData.columnWall ? (0.16 + 0.84 * (1 - grp.userData.dim)) : d;
                                if (s !== 'slab' && diveK > 0.002) dm *= Math.max(0, 1 - diveK * 1.6);   // the dive clears the way
                                m.opacity = (m.userData.o0 == null ? 1 : m.userData.o0) * dm;
                            });
                        }
                    });
                    grp.rotation.y += 0.0022 * spinK * ((WORLD_ORDER.indexOf(s) % 2 === 0) ? 1 : -1);
                    if (grp.userData.beat) grp.scale.setScalar(1 + 0.04 * Math.sin(Date.now() * 0.0045));
                });
                // Slab travels — docks into the focused washer, or works alone.
                var slabTargetY = SLAB_DOCKS[focus] ? layers[focus].userData.slotY : slab.userData.slotY;
                var slabTargetS = (focus === 'slab') ? 2.55 : 1;
                slab.position.y += (slabTargetY - slab.position.y) * 0.06;
                slab.scale.x += (slabTargetS - slab.scale.x) * 0.06;
                slab.scale.z = slab.scale.x;
                // Division dice rise on the slab where it docks.
                var diceWant = (focus === 'hexcube') ? 1 : 0.001;
                slabDice.scale.x += (diceWant - slabDice.scale.x) * 0.08;
                slabDice.scale.y = slabDice.scale.z = slabDice.scale.x;
                // The triptych rises on the focused Slab, and keeps its shape
                // while the Slab stretches wide (x/z only) to fill the frame.
                var triWant = (focus === 'slab') ? 1 : 0.001;
                if (focus === 'slab' && !slabDiceAsked) { slabDiceAsked = true; preloadSlabDice(buildSlabDice); }
                slabTriptych.userData.k = (slabTriptych.userData.k || 0.001) + (triWant - (slabTriptych.userData.k || 0.001)) * 0.08;
                slabTriptych.scale.set(1, 1, 1);
                var tk = slabTriptych.userData.k, tnow = Date.now() * 0.001;
                slabTriptych.children.forEach(function (hold, i) {
                    hold.scale.set(tk / (slab.scale.x || 1), tk, tk / (slab.scale.z || 1));
                    hold.position.y = (hold.userData.triBase || 0.17) + 0.01 * Math.sin(tnow * 1.3 + i * 2.1);
                    if (hold.children[0]) hold.children[0].rotation.y += 0.004 * (i === 1 ? -1 : 1);
                });
                // The dive (Day 00562): enter flies the camera down onto the
                // Slab's dice; the dice world takes over at the bottom.
                // Clock-timed, not per-frame — a slow GPU dives as fast as a quick one.
                if (diveT0) {
                    var dp = Math.min(1, (performance.now() - diveT0) / (diveWant ? 1400 : 900));
                    diveK = diveWant ? dp : 1 - dp;
                    if (dp >= 1) diveT0 = 0;
                }
                if (diveWant && diveK >= 1 && diveCb) { var dcb = diveCb; diveCb = null; dcb(); }
                // Camera attends the focused layer. Idle auto-spin — only
                // while not dragging, so a drag always reads as intentional
                // and the totem otherwise just turns gently on its own.
                spinK += (((worldTotem.hover || mouse.down) ? 0 : 1) - spinK) * 0.035;
                if (!mouse.down) eul.y += AUTO_SPIN_RATE * spinK;
                var ty = layers[focus] ? layers[focus].userData.slotY : 0;
                camY += (ty - camY) * 0.05;
                var ay = eul.y, ax = eul.x;
                // Flat stance blend (0 = orbit, 1 = true top-down over the
                // focused chamber). Because camY follows focus, the flat
                // shot GLIDES along the stack as you walk prev/next.
                var ff = worldTotem.flat || 0;
                var hr = worldDist * (1 - ff) + 0.03 * ff;
                var oy = camY + worldDist * 0.19 + Math.sin(ax) * 3.0;
                var topY = camY + worldDist * 0.9;
                camera.position.set(Math.sin(ay) * hr, oy * (1 - ff) + topY * ff, Math.cos(ay) * hr);
                var lookY = camY;
                if (diveK > 0.002) {
                    var dt = diveK * diveK * (3 - 2 * diveK);
                    var sy = slab.position.y + 0.2;
                    camera.position.x += (Math.sin(ay) * 0.02 - camera.position.x) * dt;
                    camera.position.y += (sy + 1.15 - camera.position.y) * dt;
                    camera.position.z += (Math.cos(ay) * 0.02 - camera.position.z) * dt;
                    lookY += (sy - lookY) * dt;
                    // No fade-out here: the dice world fades in OVER the totem at
                    // the bottom of the dive, so the page never shows through.
                }
                camera.lookAt(0, lookY, 0);
                renderer.render(scene, camera);
                worldTotem.raf = requestAnimationFrame(loop);
            }
            loop();
            // The totem steps aside while the Slab's inside (the dice world)
            // has the screen — its loop stops, nothing of it shows.
            worldTotem.pause = function () {
                cancelAnimationFrame(worldTotem.raf); worldTotem.raf = 0;
                container.style.visibility = 'hidden';
            };
            worldTotem.resume = function () {
                container.style.visibility = '';
                if (!worldTotem.raf) loop();
            };
            // Dive onto the Slab's dice; cb fires at the bottom.
            worldTotem.dive = function (cb) {
                if (worldTotem.focus !== 'slab') { setSubject('slab'); updateRb2Bar(); }
                worldTotem.flat = 0;
                diveWant = 1; diveCb = cb; diveT0 = performance.now();
            };
            // Back out: start at the bottom and rise.
            worldTotem.surface = function () { diveK = 1; diveWant = 0; diveCb = null; diveT0 = performance.now(); };
            worldTotem.diving = function () { return diveWant === 1; };
            worldTotem.slabDice = function () { return slabTriptych.children.length; };
            // Where a Slab die sits on screen (its tip title too) — for pointing at it.
            worldTotem.slabDieAt = function (i) {
                var hold = slabTriptych.children[i]; if (!hold || !hold.children[0]) return null;
                var v = new THREE.Vector3(); hold.children[0].getWorldPosition(v); v.project(camera);
                var r = renderer.domElement.getBoundingClientRect();
                return { x: r.left + (v.x * 0.5 + 0.5) * r.width, y: r.top + (-v.y * 0.5 + 0.5) * r.height,
                         title: hold.children[0].userData.tip && hold.children[0].userData.tip.title };
            };
        });
    }

    // ── World-canvas docking ──────────────────────────────────────────
    // When 3D view is active, hoist the live page-background #world-canvas
    // INTO the Mylar pane via a FLIP transform animation. Restore on
    // leave. This reuses Web Vessel's actual Three.js world rather than
    // running a second renderer.
    var worldDocked = false;
    var worldHome = null;
    var trayDocked = false;
    var trayHome = null;
    function findWorldDiv() {
        // Only treat the world as "real" if it actually has a <canvas>
        // inside — an empty #world-canvas div means a page reserved a
        // slot but no world script ever populated it. Fall back to the
        // local icosahedron in that case.
        var div = document.getElementById('world-canvas');
        if (!div || !div.querySelector('canvas')) return null;
        return div;
    }

    function dockWorldCanvas(container) {
        if (worldDocked) return;
        var div = findWorldDiv();
        if (!div || !container) return;
        worldHome = {
            parent: div.parentElement,
            nextSibling: div.nextSibling,
            style: div.getAttribute('style') || ''
        };
        var first = div.getBoundingClientRect();
        container.appendChild(div);
        div.classList.add('rb2-docked-world');
        var last = div.getBoundingClientRect();
        var dx = first.left - last.left;
        var dy = first.top  - last.top;
        var sx = last.width  ? first.width  / last.width  : 1;
        var sy = last.height ? first.height / last.height : 1;
        // FLIP: snap to the divs old visible position, then glide home
        // over 720ms with an expo-out ease.
        anime.set(div, { translateX: dx, translateY: dy, scaleX: sx, scaleY: sy });
        anime({
            targets: div,
            translateX: 0, translateY: 0, scaleX: 1, scaleY: 1,
            duration: 720,
            easing: 'easeOutExpo',
            complete: function () {
                anime({
                    targets: div,
                    scaleX: [1, 1.04, 1],
                    scaleY: [1, 1.04, 1],
                    duration: 320,
                    easing: 'easeOutBack'
                });
                // dc-scene listens for 'resize' and calls setSize(innerWidth, innerHeight)
                // which would stretch the canvas inside the smaller Mylar pane.
                // Fire resize first (updates controls etc.), then immediately override
                // with the container's actual pixel dimensions.
                window.dispatchEvent(new Event('resize'));
                if (window.DC && window.DC.renderer && window.DC.camera) {
                    var cw = container.offsetWidth;
                    var ch = container.offsetHeight;
                    if (cw > 0 && ch > 0) {
                        window.DC.renderer.setSize(cw, ch, false);
                        window.DC.camera.aspect = cw / ch;
                        window.DC.camera.updateProjectionMatrix();
                    }
                }
            }
        });
        worldDocked = true;
        logEvent('dock · world → mylar');
    }

    function restoreWorldCanvas() {
        if (!worldDocked || !worldHome) return;
        var div = findWorldDiv();
        if (!div) { worldDocked = false; worldHome = null; return; }
        var first = div.getBoundingClientRect();
        worldHome.parent.insertBefore(div, worldHome.nextSibling || null);
        div.classList.remove('rb2-docked-world');
        var last = div.getBoundingClientRect();
        var dx = first.left - last.left;
        var dy = first.top  - last.top;
        var sx = last.width  ? first.width  / last.width  : 1;
        var sy = last.height ? first.height / last.height : 1;
        anime.set(div, { translateX: dx, translateY: dy, scaleX: sx, scaleY: sy });
        var savedStyle = worldHome.style;
        anime({
            targets: div,
            translateX: 0, translateY: 0, scaleX: 1, scaleY: 1,
            duration: 560,
            easing: 'easeOutExpo',
            complete: function () {
                if (savedStyle) div.setAttribute('style', savedStyle);
                else div.removeAttribute('style');
                window.dispatchEvent(new Event('resize'));
                // dc-scene's resize listener already restores to innerWidth/Height —
                // but call explicitly to ensure it fires with the right dimensions.
                if (window.DC && window.DC.renderer && window.DC.camera) {
                    window.DC.renderer.setSize(window.innerWidth, window.innerHeight);
                    window.DC.camera.aspect = window.innerWidth / window.innerHeight;
                    window.DC.camera.updateProjectionMatrix();
                }
            }
        });
        worldDocked = false;
        worldHome = null;
        logEvent('dock · world ← mylar');
    }

    function findCardTray() {
        var byId = document.getElementById('dc-card-tray');
        if (byId) return byId;
        // Older dc-cards: a fixed-position div (no id) at top:60px right:12px.
        var children = Array.prototype.slice.call(document.body.children);
        for (var i = 0; i < children.length; i++) {
            var el = children[i];
            if (el.style && el.style.position === 'fixed' &&
                el.style.top === '60px' && el.style.right === '12px') return el;
        }
        return null;
    }

    function dockCardTray(container) {
        if (trayDocked) return;
        var el = findCardTray();
        if (!el || !container) return;
        trayHome = { parent: el.parentElement, next: el.nextSibling, cssText: el.style.cssText };
        el.style.cssText = 'position:relative;top:auto;right:auto;width:100%;' +
            'max-height:none;overflow-y:auto;background:transparent;border:none;' +
            'border-radius:0;z-index:1;display:block;box-shadow:none;' +
            'font:13px "hanken-grotesk",sans-serif;pointer-events:auto;';
        container.appendChild(el);
        trayDocked = true;
        logEvent('dock · card-tray → mylar');
    }

    function undockCardTray() {
        if (!trayDocked || !trayHome) return;
        // The element is stored in trayHome indirectly — find it via its
        // position inside the Mylar content wrapper.
        var host = document.querySelector('#rb2 .rb2-tray-host');
        var el = host && host.firstElementChild;
        if (!el) { trayDocked = false; trayHome = null; return; }
        trayHome.parent.insertBefore(el, trayHome.next || null);
        el.style.cssText = trayHome.cssText;
        trayDocked = false;
        trayHome = null;
        logEvent('dock · card-tray ← mylar');
    }

    var VIEW_GLYPHS = {
        text: '<svg viewBox="0 0 24 16" style="width:20px;height:13px;display:block">' +
              '<text x="0" y="12" font-family="SFMono-Regular,ui-monospace,monospace" font-size="11" fill="currentColor">&lt;/&gt;</text>' +
              '</svg>',
        // 2D and 3D are the same puck through two lenses: the circle is
        // its top-down, the cylinder its orbit view.
        '2d': '<svg viewBox="0 0 14 14" style="width:12px;height:12px;display:block">' +
              '<circle cx="7" cy="7" r="5.4" fill="none" stroke="currentColor" stroke-width="1.5"/>' +
              '</svg>',
        '3d': '<svg viewBox="0 0 16 16" style="width:13px;height:13px;display:block">' +
              '<ellipse cx="8" cy="5" rx="6.2" ry="2.4" fill="none" stroke="currentColor" stroke-width="1.2"/>' +
              '<line x1="1.8" y1="5" x2="1.8" y2="10.5" stroke="currentColor" stroke-width="1.2"/>' +
              '<line x1="14.2" y1="5" x2="14.2" y2="10.5" stroke="currentColor" stroke-width="1.2"/>' +
              '<path d="M1.8,10.5 A6.2,2.4 0 0 0 14.2,10.5" fill="none" stroke="currentColor" stroke-width="1.2"/>' +
              '</svg>',
        // gems — the raw gem_values (jsonb), the Thing seen as its gems.
        'gems': '<i class="ph ph-sketch-logo" style="font-size:var(--font-size-label, 15px);display:block;line-height:1"></i>',
        // card — the Slab's focused Thing as a physical card (Phosphor club).
        'card': '<i class="ph ph-fill ph-club" style="font-size:var(--font-size-label, 14px);display:block;line-height:1"></i>'
    };
    // The PILL wand — the view pill as keys, wearing the SAME glyphs as the
    // pill chips: one visual language for one meaning, key or pill.
    //   row 0: DNA | Gems | Card    row 1: 2D | Code | 3D    row 2: — | Dice world | —
    WANDS.pill = [
        '<span class="rb2-ck-ic"><i class="ph ph-dna" style="font-size:var(--font-size-label, 15px);display:block;line-height:1"></i></span>',
        '<span class="rb2-ck-ic">' + VIEW_GLYPHS.gems + '</span>',
        '<span class="rb2-ck-ic">' + VIEW_GLYPHS.card + '</span>',
        '<span class="rb2-ck-ic">' + VIEW_GLYPHS['2d'] + '</span>',
        '<span class="rb2-ck-ic">' + VIEW_GLYPHS.text + '</span>',
        '<span class="rb2-ck-ic">' + VIEW_GLYPHS['3d'] + '</span>',
        // Day 00562: no dice-world key — the dice world opens by entering a die on the Slab.
        '', '', ''
    ];
    WANDS.world3d[4] = '<span class="rb2-ck-ic">' + FS_GLYPH + '</span>';
    LAYERS.scene = composeWands('pill', 'camera', 'world3d');
    // Views available per subject, in canonical pill order:
    //   DNA | Gems | Card | 2D | 3D | Code | Full Screen
    // No subject has all of them — each lists only the lenses it carries, in
    // that order. 'text' is DNA on Thing-bearing subjects (slab/forge — the
    // woven-strands content view) and Code on command subjects (the CLI/manifest
    // output); the glyph differentiates (see viewGlyph). Full Screen is the
    // separate in-pill toggle appended after the views (Forge.app parity).
    var THING_VIEWS = ['text', 'gems', 'card', '2d', '3d'];   // DNA Gems Card 2D 3D
    var LENS_VIEWS  = ['2d', '3d', 'text'];                   // 2D 3D Code
    var SUBJECT_VIEWS = {
        slab:      THING_VIEWS,                 // DNA Gems Card 2D 3D
        forge:     THING_VIEWS,                 // DNA Gems Card 2D 3D  (Gems, like gems)
        portal:    LENS_VIEWS,                  // 2D 3D Code
        grimoire:  LENS_VIEWS,                  // 2D 3D Code
        hexcube:   LENS_VIEWS,                  // 2D 3D Code
        pulse:     LENS_VIEWS,                  // 2D 3D Code
        subuglass: LENS_VIEWS,                  // 2D 3D Code
        spiral:    LENS_VIEWS,                  // 2D 3D Code — baked ribbon + live gap dice
    };
    function viewsFor(subject) {
        return SUBJECT_VIEWS[subject] || VIEWS;
    }
    // Lazy-load the Card3D module (decomposed out of this chip).
    function ensureCard3D(cb) {
        if (window.Card3D) { cb(); return; }
        var s = document.createElement('script');
        s.src = '/init/chips/card-3d.js';
        s.onload = function () { cb(); }; s.onerror = function () { cb(); };
        document.head.appendChild(s);
    }
    // The text lens on Thing-bearing subjects (slab/forge) is "focus on the
    // Thing", not code — use a cube-focus icon there instead of </>.
    function viewGlyph(subject, v) {
        // On Thing-bearing subjects the text lens is the polished content view —
        // mark it with the dna glyph (the Thing's woven strands), distinct from
        // the raw gems (sketch-logo, set on the Thing/Gems pair toggle).
        if (v === 'text' && (subject === 'slab' || subject === 'forge')) {
            return '<i class="ph ph-dna" style="font-size:var(--font-size-label, 15px);display:block;line-height:1"></i>';
        }
        return VIEW_GLYPHS[v] || v;
    }
    function viewPillHtml(subject, view) {
        return '<div class="rb2-view-pill">' +
            viewsFor(subject).map(function (v) {
                return '<button class="rb2-view-chip' +
                    (v === view ? ' active' : '') +
                    '" data-view="' + v + '" title="' + v + '">' +
                    viewGlyph(subject, v) +
                    '</button>';
            }).join('') +
        '</div>';
    }
    // Glyph pill — compact dot row + name of the active layer. Each
    // dot is clickable to jump to that layer.
    function glyphPillHtml(layer) {
        var dots = LAYER_ORDER.map(function (l) {
            return '<button class="rb2-glyph-dot' +
                (l === layer ? ' active' : '') +
                '" data-layer="' + l + '" title="' + l + '"></button>';
        }).join('');
        return '<div class="rb2-glyph-pill">' +
            '<span class="rb2-glyph-dots">' + dots + '</span>' +
        '</div>';
    }

    function updateCtrlBar(layer, subject, view, mylarOpen) {
        var host = document.querySelector('#rb2 .rb2-glyph-pill-host');
        if (!host) return;
        // Layer dots
        var wrap = host.querySelector('.rb2-glyph-dots-wrap');
        if (wrap) wrap.innerHTML = glyphPillHtml(layer);
        // Divider
        var div = host.querySelector('.rb2-ctrl-divider');
        if (div) div.classList.toggle('visible', mylarOpen);
        // Mylar group — animate width open/closed
        var mylarGroup = host.querySelector('.rb2-ctrl-mylar');
        if (mylarGroup) {
            var glyphEl = mylarGroup.querySelector('.rb2-mylar-subject-glyph');
            var viewEl  = mylarGroup.querySelector('.rb2-ctrl-view');
            if (glyphEl) glyphEl.innerHTML = subjectGlyph(subject);
            if (viewEl)  viewEl.innerHTML  = viewsFor(subject).map(function(v) {
                return '<button class="rb2-view-chip' + (v === view ? ' active' : '') +
                    '" data-view="' + v + '" title="' + v + '">' + viewGlyph(subject, v) + '</button>';
            }).join('');
            if (mylarOpen && mylarGroup.style.width === '0px' || mylarGroup.style.width === '') {
                anime({ targets: mylarGroup, width: [0, 96], opacity: [0, 1], duration: 280, easing: 'easeOutExpo' });
            } else if (!mylarOpen && mylarGroup.style.width !== '0px') {
                anime({ targets: mylarGroup, width: [96, 0], opacity: [1, 0], duration: 200, easing: 'easeInQuad',
                    complete: function() { mylarGroup.style.width = '0'; } });
            }
        }
    }
    // Subject pill — same shape, lists every Mylar subject. Replaces
    // the dropdown so everything in the head bar is the same idiom.
    function subjectGlyph(s) {
        switch (s) {
            case 'portal':    return circ();
            case 'subuglass': return dawSym('☽');
            case 'pulse':     return dawSym('✦');
            case 'hexcube':   return coord(1, 1);
            case 'grimoire':  return tri('down');
            case 'slab':      return circ('fill');
            case 'forge':     return tri('up', 'fill');
            default:          return '·';
        }
    }
    function subjectGlyphsHtml(subject) {
        return '<div class="rb2-mylar-glyph-row">' +
            MYLAR_SUBJECTS.map(function(s) {
                return '<button class="rb2-mylar-dot' +
                    (s === subject ? ' active' : '') +
                    '" data-subject="' + s +
                    '" data-label="' + s + '">' +
                    subjectGlyph(s) +
                    '</button>';
            }).join('') +
        '</div>';
    }
    // Unified dot pill — glyph layers + mylar subjects, 3 color kinds.
    // Order: linked pairs (layer+subject adjacent), then layer-only, then mylar-only.
    // The active subject dot expands into a view-picker pill (text/2d/3d).
    // LED cell — inactive: 1 pip at bottom. Active subject: 3 stacked pip-views (text/2D/3D).
    // Subject pill colors — same Cosmostack sync as WAND_COLORS: each
    // division's pill carries its PUCK_DEFS core (kin wands match).
    // Collapsed into 3 families: pulse+subu = cool, grimoire+hexcube = amber,
    // slab+forge+state = fire. The selected pill backing color-mixes from these.
    var SUBJECT_DOT_COLORS = {
        portal:    swatch('072_92-0_104-214_7'),  // portal lens (spectraglyph wand kin)
        subuglass: swatch('rb-emerald'),   // pulse+subu family
        pulse:     swatch('rb-emerald'),
        hexcube:   swatch('dot-citrine'),  // grimoire+hexcube family
        grimoire:  swatch('dot-citrine'),
        slab:      swatch('dot-red'),    // slab+forge+state family
        forge:     swatch('dot-red'),
        state:     swatch('dot-red'),
        spiral:    swatch('things-segment')   // Spiral core
    };

    function ledCellSubject(s, cat, isActive, view) {
        var dc = SUBJECT_DOT_COLORS[s];
        var tint = dc ? ' led-tinted" style="--dot-color:' + dc : '';
        if (isActive) {
            // Expand into view-picker pill. Fullscreen toggle lives INSIDE the
            // pill (Forge.app parity), after the lens chips, behind a hairline.
            var fsOn = document.body.classList.contains('rb2-fs');
            return '<span class="rb2-dot-pill led-' + cat + tint + '" data-subject="' + s + '">' +
                viewsFor(s).map(function(v) {
                    return '<button class="rb2-dot-view' + (v === view ? ' active' : '') +
                        '" data-view="' + v + '" data-subject="' + s + '">' + viewGlyph(s, v) + '</button>';
                }).join('') +
                '<span class="rb2-dot-fs-sep"></span>' +
                '<button class="rb2-dot-fs' + (fsOn ? ' active' : '') + '" title="Fullscreen Mylar">' + FS_GLYPH + '</button>' +
            '</span>';
        }
        var base = 'rb2-led-cell led-' + cat + tint;
        return '<button class="' + base + '" data-subject="' + s + '"><span class="rb2-led-pip"></span></button>';
    }
    function ledCellLayer(l, cat, isActive) {
        return '<button class="rb2-led-cell led-' + cat + (isActive ? ' active' : '') +
            '" data-layer="' + l + '"><span class="rb2-led-pip"></span></button>';
    }

    function dotsPillHtml(layer, subject, view) {
        var dots = '';

        // Portal subject only — keyboard layer dot removed
        dots += ledCellSubject('portal', 'portal', subject === 'portal', view);
        dots += '<span class="rb2-led-sep"></span>';

        // Cosmostack subjects — DAW layer dot removed
        COSMOSTACK.forEach(function(s) {
            dots += ledCellSubject(s, 'cosmo', subject === s, view);
        });
        return '<div class="rb2-layer-pill"><span class="rb2-led-row">' + dots + '</span></div>';
    }
    var ledOn = true;
    function updateRb2Bar() {
        var bar = document.getElementById('rb2-bar');
        if (!bar) return;
        var prevLabelEl = bar.querySelector('#rb2-bar-label');
        var prevLabel = prevLabelEl ? prevLabelEl.innerHTML : (function() {
            var light = document.documentElement.classList.contains('bp-palette-light');
            var n = current === 'compressed' ? 'RUNEBOARD' : (diceWorldOpen ? 'DICE WORLD' : currentSubject.toUpperCase());
            var c = current === 'compressed' ? (light ? '#555' : '#666') : (light ? swatch('grey-2') : '#fff');
            var h = '';
            for (var i = 0; i < n.length; i++) h += '<span style="color:' + c + '">' + n[i] + '</span>';
            return '<span class="rb2-noise-l"></span><span class="rb2-noise-t">' + h + '</span><span class="rb2-noise-r"></span>';
        })();
        var prevToggle = bar.querySelector('#rb2-toggle');
        var prevIconState = prevToggle ? prevToggle.dataset.iconState : current;
        var prevToggleHtml = prevToggle ? prevToggle.innerHTML : iconForState(current);
        bar.innerHTML =
            '<span id="rb2-bar-label" style="color:inherit">' + prevLabel + '</span>' +
            '<div id="rb2-bar-top">' +
                dotsPillHtml(currentLayer, currentSubject, currentView) +
                '<button id="rb2-toggle" title="Mode State — cycle modes" data-icon-state="' + prevIconState + '">' + prevToggleHtml + '</button>' +
            '</div>';
    }
    // Ripple wave outward from the anchor subject pill.
    // scaleY bounce + brightness flash, each pill delayed by distance.
    function animateDotPulse(anchorSubject) {
        if (!window.anime) return;
        var row = document.querySelector('#rb2-bar-top .rb2-led-row');
        if (!row) return;
        var pills = Array.from(row.querySelectorAll('.rb2-led-cell, .rb2-dot-pill'));
        if (!pills.length) return;
        var anchorIdx = 0;
        pills.forEach(function(el, i) {
            if (el.classList.contains('rb2-dot-pill')) { anchorIdx = i; return; }
            if (el.dataset && el.dataset.subject === anchorSubject) anchorIdx = i;
        });
        pills.forEach(function(el, i) {
            var dist = Math.abs(i - anchorIdx);
            var peakScale  = i === anchorIdx ? 1.9 : Math.max(1.55 - dist * 0.18, 1.08);
            var peakBright = i === anchorIdx ? 3.5 : Math.max(2.8 - dist * 0.55, 1.15);
            // Cells are transparent hit areas — ripple the visible pip.
            el = el.querySelector && el.querySelector('.rb2-led-pip') || el;
            anime.remove(el);
            anime({
                targets: el,
                scaleY: [
                    { value: peakScale, duration: 80 + dist * 12, easing: 'easeOutQuad' },
                    { value: 1,         duration: 380 + dist * 18, easing: 'easeOutElastic(1, 0.62)' }
                ],
                filter: [
                    { value: 'brightness(1)',              duration: 0 },
                    { value: 'brightness(' + peakBright + ')', duration: 80 + dist * 12, easing: 'easeOutQuad' },
                    { value: 'brightness(1)',              duration: 280 + dist * 10, easing: 'easeOutQuad' }
                ],
                delay: dist * 38,
            });
        });
    }
    function animateBarState() {
        var el = document.getElementById('rb2-bar-state');
        if (!el) return;
        var html = iconForState(current);
        if (!window.anime) { el.innerHTML = html; return; }
        anime({ targets: el, scale: [1, 0], duration: 90, easing: 'easeInQuad',
            complete: function() {
                el.innerHTML = html;
                anime({ targets: el, scale: [0, 1], duration: 160, easing: 'easeOutBack' });
            }
        });
    }
    function headBarHtml(subject, view) {
        var viewChips = viewsFor(subject).map(function(v) {
            return '<button class="rb2-view-chip' + (v === view ? ' active' : '') +
                '" data-view="' + v + '" title="' + v + '">' + viewGlyph(subject, v) + '</button>';
        }).join('');
        return '<div class="rb2-mylar-head-bar">' +
            dotsPillHtml(currentLayer, subject, view) +
            '<span class="rb2-mylar-subject-glyph" title="' + subject + '">' + subjectGlyph(subject) + '</span>' +
        '</div>';
    }

    // Subjects that share the dice world canvas in 3D view.
    // hexcube uses glass-Mylar + compress command (world stays full-screen).
    // slab docks the world canvas into the Mylar container.
    var SLAB_SUBJECTS = { slab: true };

    function emitCompress() {
        if (window.CS && window.CS.bus) window.CS.bus.emit('compress');
        else if (window.__cosmoFocusAll) window.__cosmoFocusAll();
    }

    function renderMylarPane(pane, subject, view) {
        if (!pane) return;
        // Inside the dice world (Day 00562) the Mylar is the dice world's own
        // panel — its card tray docks here instead of floating over the page.
        if (diceWorldOpen) { renderDiceMylar(pane); return; }
        // Dispose any live Card3D when leaving the card lens.
        if (pane.__card3d && view !== 'card') {
            try { pane.__card3d.dispose(); } catch (e) {}
            pane.__card3d = null;
        }
        // ── Card lens ── the focused Thing as a rotatable 3D card (Card3D).
        if (view === 'card') {
            if (threedState) teardown3D();
            if (worldDocked) restoreWorldCanvas();
            var cid = focusedThing && focusedThing.document_id;
            if (!cid) {
                pane.innerHTML = '<div class="rb2-mylar-content rb2-mylar-3d">' +
                    '<div class="rb2-three-container" style="display:flex;align-items:center;justify-content:center;color:var(--swatch-grey-6, #6e7a72);font-size:var(--font-size-caption, 11px);">focus a Thing to see its card</div></div>';
                return;
            }
            var cardLabel = (focusedThing.display_title || (focusedThing.gem_values || {}).onyx) || 'card';
            pane.innerHTML = '<div class="rb2-mylar-content rb2-mylar-3d">' +
                '<div class="rb2-three-container"></div>' +
                '<div class="rb2-three-label">' + escapeHtml(cardLabel) + '</div></div>';
            var cardBox = pane.querySelector('.rb2-three-container');
            ensureCard3D(function () {
                if (!window.Card3D || !cardBox.isConnected) return;
                if (pane.__card3d) { try { pane.__card3d.dispose(); } catch (e) {} }
                pane.__card3d = window.Card3D.mount(cardBox, cid);
            });
            return;
        }
        if (view === '3d') {
            // Division artifacts — every subject gets its real geometry.
            // (Slab included. HexCube too, unless the cosmostack world is
            // actually loaded — its glass-Mylar mode means nothing on a
            // being page and broke the 2D↔3D camera morph.)
            if (subject !== 'hexcube' || !window.__cosmoStackLoaded) {
                if (worldDocked) restoreWorldCanvas();
                if (spectraState) teardownSpectra();
                if (trayDocked) undockCardTray();
                // Slab/Forge/SubuGlass in 3D render their real baked GLB (the
                // subject's own model, or a focused asset Thing) resting on the
                // puck — not just the procedural division artifact. SubuGlass
                // gets its live past/today/future gems grown into the baked
                // tank at load (overlaySubuGlobs).
                if (subject === 'forge' || subject === 'slab' || subject === 'subuglass' || subject === 'spiral' || subject === 'grimoire' || subject === 'hexcube') {
                    if (threedState && threedState.glbSubject === subject &&
                        pane.querySelector('.rb2-three-container')) {
                        if (pane.dataset.rb2Flat) {
                            // Coming from the 2D lens — same scene, tilt the
                            // camera back to isometric. No rebuild, zoom kept.
                            delete pane.dataset.rb2Flat;
                            applyLensCamera(threedState, false);
                        }
                        return;  // this subject's GLB scene is already live
                    }
                    delete pane.dataset.rb2Flat;
                    if (threedState) teardown3D();
                    var glbLabel = (focusedThing && (focusedThing.display_title ||
                        (focusedThing.gem_values || {}).onyx)) || (PUCK_DEFS[subject] || {}).label || subject;
                    pane.innerHTML =
                        '<div class="rb2-mylar-content rb2-mylar-3d">' +
                            '<div class="rb2-three-container"></div>' +
                            '<div class="rb2-three-label">' + escapeHtml(glbLabel) + '</div>' +
                        '</div>';
                    initGlbThing(pane.querySelector('.rb2-three-container'), subject, focusedThing);
                    return;
                }
                var puckDef = PUCK_DEFS[subject];
                // A GLB scene (subuglass/forge/slab) can't be morphed by
                // swapArtifact — it would leave the baked model + gems in
                // place under the new division. Tear it down and rebuild.
                if (threedState && threedState.glbSubject && threedState.glbSubject !== subject) teardown3D();
                if (pane.querySelector('.rb2-three-container') && threedState) {
                    // Scene is alive — tilt down into orbit (if we were
                    // flat) and morph the subject if it changed.
                    threedState.lensFlat = false;
                    delete pane.dataset.rb2Flat;
                    var oldHeadT = pane.querySelector('.rb2-mylar-head-bar');
                    if (oldHeadT) { updateRb2Bar(); }
                    var lblT = pane.querySelector('.rb2-three-label');
                    if (lblT) lblT.textContent = puckDef ? puckDef.label : '—';
                    if (puckDef) swapArtifact(puckDef, subject);
                    return;
                }
                if (!pane.querySelector('.rb2-three-container') || pane.dataset.rb2Flat) {
                    delete pane.dataset.rb2Flat;
                    if (threedState) teardown3D();
                    pane.innerHTML =
                        
                        '<div class="rb2-mylar-content rb2-mylar-3d">' +
                            '<div class="rb2-three-container"></div>' +
                            '<div class="rb2-three-label">' + (puckDef ? puckDef.label : '—') + '</div>' +
                        '</div>';
                    var ic3 = pane.querySelector('.rb2-three-container');
                    if (puckDef) {
                        loadThreeJs(function () { initPuck(ic3, puckDef, subject); });
                    } else {
                        loadThreeJs(function () { init3D(ic3); });
                    }
                } else {
                    var oldHead3 = pane.querySelector('.rb2-mylar-head-bar');
                    if (oldHead3) { updateRb2Bar(); }
                    var lbl3 = pane.querySelector('.rb2-three-label');
                    if (lbl3) lbl3.textContent = puckDef ? puckDef.label : (focusedThing && (focusedThing.display_title || (focusedThing.gem_values || {}).onyx)) || '—';
                    // Same lens, new subject — morph in place, no cut.
                    if (puckDef) swapArtifact(puckDef, subject);
                }
                if (!puckDef) update3DFromFocused();
                return;
            }

            // ── Hexcube: glass Mylar over full-screen world, compress to overview ──
            if (subject === 'hexcube') {
                if (worldDocked) restoreWorldCanvas(); // undock if slab was docked
                if (!pane.classList.contains('rb2-mylar-glass')) {
                    updateRb2Bar();
                    pane.classList.add('rb2-mylar-glass');
                } else {
                    var oldHead = pane.querySelector('.rb2-mylar-head-bar');
                    if (oldHead) { updateRb2Bar(); }
                }
                // Only load cosmostack if it's already been explicitly requested
                // (loadCosmoStack called externally). On being pages #world-canvas
                // is an empty placeholder — loading cosmostack here would clobber
                // the page background with an opaque WebGL canvas.
                if (window.__cosmoStackLoaded) {
                    emitCompress();
                }
                return;
            }

            // ── Slab: dock the live world canvas (coin / card / dice) ──
            var realWorld = findWorldDiv();
            if (realWorld) {
                if (!pane.querySelector('.rb2-three-container')) {
                    pane.classList.remove('rb2-mylar-glass');
                    pane.innerHTML =
                        
                        '<div class="rb2-mylar-content rb2-mylar-3d">' +
                            '<div class="rb2-three-container"></div>' +
                        '</div>';
                    var c = pane.querySelector('.rb2-three-container');
                    dockWorldCanvas(c);
                } else {
                    var oldHead = pane.querySelector('.rb2-mylar-head-bar');
                    if (oldHead) { updateRb2Bar(); }
                }
                return;
            }
            // No live slab world yet — lazy-load dice world then re-render.
            if (typeof window.loadDiceWorld === 'function' && !window.__diceWorldLoaded) {
                pane.innerHTML = 
                    '<div class="rb2-mylar-content rb2-mylar-3d"><div class="rb2-three-container" style="display:flex;align-items:center;justify-content:center;color:var(--swatch-grey-6, #6e7a72);font-size:var(--font-size-caption, 11px);">loading world…</div></div>';
                window.loadDiceWorld(function() {
                    var p2 = document.querySelector('#rb2 .rb2-pane-mylar');
                    if (p2) renderMylarPane(p2, subject, '3d');
                });
                return;
            }
            // Fallback: local icosahedron scene.
            if (!pane.querySelector('.rb2-three-container')) {
                pane.innerHTML =
                    
                    '<div class="rb2-mylar-content">' +
                        '<div class="rb2-three-container"></div>' +
                        '<div class="rb2-three-label">—</div>' +
                    '</div>';
                var ic = pane.querySelector('.rb2-three-container');
                loadThreeJs(function () { init3D(ic); });
            } else {
                var oldHead2 = pane.querySelector('.rb2-mylar-head-bar');
                if (oldHead2) { updateRb2Bar(); }
            }
            update3DFromFocused();
            var label = pane.querySelector('.rb2-three-label');
            if (label) {
                var name = focusedThing &&
                    (focusedThing.display_title || (focusedThing.gem_values || {}).onyx);
                label.textContent = name || '—';
            }
            return;
        }
        // Spectraglyph subject mounts its own Three.js scene (wisps + audio).
        // 2D = wisps + audio-band metrics overlay (+ HLS panel below if stream src).
        // text = metrics-only readout.
        // Portal 2D is the flat lens of its 3D artifact, same as every sibling
        // (see the flat-lens block below). The Spectraglyph audio scene is now
        // opt-in: it only mounts when a stream is bound (HLS playback) — the
        // "click to open mic" feed is deferred to fullscreen and is not the
        // pill's default 2D anymore.
        var portalStreamSrc = (document.body && document.body.getAttribute('data-stream'))
            || new URLSearchParams(location.search).get('stream') || '';
        if (subject === 'portal' && view !== 'text' && portalStreamSrc) {
            if (worldDocked) restoreWorldCanvas();
            if (threedState) teardown3D();
            if (!pane.querySelector('.rb2-spectra-container')) {
                var streamSrc = portalStreamSrc;
                var hlsPanel = streamSrc
                    ? '<div class="rb2-spectra-hls">' +
                        '<video class="rb2-spectra-video" muted autoplay playsinline></video>' +
                        '<div class="rb2-spectra-hls-meta">stream: ' + escapeHtml(streamSrc) + '</div>' +
                      '</div>'
                    : '';
                pane.innerHTML = 
                    '<div class="rb2-mylar-content rb2-mylar-spectra">' +
                        '<div class="rb2-spectra-container"></div>' +
                        '<div class="rb2-spectra-meta"></div>' +
                        hlsPanel +
                    '</div>';
                var sc = pane.querySelector('.rb2-spectra-container');
                loadThreeJs(function () { initSpectraScene(sc); });
                if (streamSrc) {
                    var vid = pane.querySelector('.rb2-spectra-video');
                    if (vid) attachVideo(vid, streamSrc);
                }
            } else {
                var oldHeadS = pane.querySelector('.rb2-mylar-head-bar');
                if (oldHeadS) { updateRb2Bar(); }
            }
            return;
        }
        // 2D lens — the SAME 3D artifact, camera enforced flat from
        // overhead. One geometry, three lenses: TXT / 2D / 3D — and the
        // 2D↔3D flip is a continuous camera move, never a rebuild.
        if (view === '2d' && (subject === 'portal' || subject === 'forge' || subject === 'grimoire' || subject === 'spiral' || subject === 'slab' || subject === 'hexcube' || subject === 'pulse' || subject === 'subuglass')) {
            if (worldDocked) restoreWorldCanvas();
            if (spectraState) teardownSpectra();
            if (trayDocked) undockCardTray();
            pane.classList.remove('rb2-mylar-glass');
            // SubuGlass renders its baked GLB in BOTH lenses — 2D is the
            // same scene with the camera flat overhead, so 2D↔3D is a
            // camera move, never a rebuild into a different (old) artifact.
            if (subject === 'subuglass' || subject === 'spiral' || subject === 'grimoire' || subject === 'hexcube') {
                pane.dataset.rb2Flat = subject;
                if (threedState && threedState.glbSubject === subject && pane.querySelector('.rb2-three-container')) {
                    if (threedState.lensFlat !== true) applyLensCamera(threedState, true);
                    return;
                }
                if (threedState) teardown3D();
                pane.innerHTML =
                    '<div class="rb2-mylar-content rb2-mylar-3d">' +
                        '<div class="rb2-three-container"></div>' +
                        '<div class="rb2-three-label">' + ((PUCK_DEFS[subject] || {}).label || subject) + '</div>' +
                    '</div>';
                initGlbThing(pane.querySelector('.rb2-three-container'), subject, focusedThing, true);
                return;
            }
            var fDef = PUCK_DEFS[subject];
            // Never morph a GLB scene into a procedural division — the
            // baked model + gems would linger under the new artifact.
            if (threedState && threedState.glbSubject && threedState.glbSubject !== subject) teardown3D();
            if (pane.querySelector('.rb2-three-container') && threedState) {
                // Scene is alive — tilt the camera flat and morph the
                // subject if it changed.
                threedState.lensFlat = true;
                pane.dataset.rb2Flat = subject;
                if (fDef) swapArtifact(fDef, subject);
                var lblF = pane.querySelector('.rb2-three-label');
                if (lblF) lblF.textContent = fDef ? fDef.label : '—';
            } else {
                if (threedState) teardown3D();
                pane.dataset.rb2Flat = subject;
                pane.innerHTML =
                    '<div class="rb2-mylar-content rb2-mylar-3d">' +
                        '<div class="rb2-three-container"></div>' +
                        '<div class="rb2-three-label">' + (fDef ? fDef.label : '—') + '</div>' +
                    '</div>';
                var icF = pane.querySelector('.rb2-three-container');
                loadThreeJs(function () { initPuck(icF, fDef, subject, true); });
            }
            return;
        }
        delete pane.dataset.rb2Flat;
        // Leaving 3D / spectra / tray → restore everything before re-rendering.
        if (worldDocked) restoreWorldCanvas();
        if (threedState) teardown3D();
        if (spectraState) teardownSpectra();
        if (trayDocked) undockCardTray();
        pane.classList.remove('rb2-mylar-glass');
        // 2D dice — dock the dc-cards tray element into the Mylar content.
        if (subject === 'dice' && view === '2d') {
            pane.innerHTML = 
                '<div class="rb2-mylar-content rb2-tray-host"></div>';
            var th = pane.querySelector('.rb2-tray-host');
            dockCardTray(th);
            if (!trayDocked) {
                // dc-cards not on page yet — fall back to the HTML roll summary.
                pane.innerHTML = 
                    '<div class="rb2-mylar-content">' + buildMylar(subject, view) + '</div>';
            }
            return;
        }
        pane.innerHTML =
            '<div class="rb2-mylar-content">' + buildMylar(subject, view) + '</div>';
        // Wire SubuGlass 2D timeline interactions
        if (subject === 'subuglass' && view === '2d' && window.__bpTimeline) {
            var tlEl = pane.querySelector('.rb2-subu-timeline');
            if (tlEl) {
                tlEl.addEventListener('click', function(e) {
                    var track = e.target.closest('.bp-tl-track');
                    if (!track || !window.__bpTimeline) return;
                    var r = track.getBoundingClientRect();
                    var w = window.__bpTimeline.window();
                    var day = Math.round(w.start + ((e.clientX - r.left) / r.width) * w.width);
                    window.__bpTimeline.seek(day);
                    var p3 = document.querySelector('#rb2 .rb2-pane-mylar');
                    if (p3) renderMylarPane(p3, 'subuglass', '2d');
                });
            }
        }
        requestAnimationFrame(function() {});
    }

    // Mylar State button glyph — a small rightward triangle (▶) that
    // tints by variant so the user can see which output is active.
    // Subject color — used by both the Mylar State button glyph and
    // any subject-tinted UI in the pane.
    var MYLAR_COLORS = {
        portal:     swatch('mylar-portal'),      // grey — distinguishable by lightness, not hue
        subuglass:  swatch('mylar-subuglass'),
        pulse:      swatch('mylar-pulse'),
        hexcube:    swatch('mylar-hexcube'),
        grimoire:   swatch('mylar-grimoire'),
        slab:       swatch('mylar-slab'),
        forge:      swatch('mylar-forge'),
        spiral:     swatch('mylar-spiral'),
        cycles:     swatch('mylar-cycles'),
        state:      swatch('mylar-state'),
        ache:       swatch('mylar-ache')
    };
    function mylarIcon(subject) {
        var color = MYLAR_COLORS[subject] || '#888';
        return '<svg viewBox="0 0 16 16" aria-hidden="true">' +
            '<polygon points="4,2 13,8 4,14" fill="' + color + '"/></svg>';
    }

    function advanceMylar() {
        if (MYLAR_SUBJECTS.length === 0) return;
        var next = (subjectIdx + 1) % MYLAR_SUBJECTS.length;
        var prev = currentSubject;
        subjectIdx = next;
        currentSubject = MYLAR_SUBJECTS[next];
        currentView = SUBJECT_DEFAULT_VIEW[currentSubject];
        logEvent('mylar · ' + prev + ' → ' + currentSubject);
        var mylarBtn = document.getElementById('rb2-mylar-toggle');
        if (mylarBtn) mylarBtn.innerHTML = mylarIcon(currentSubject);
        var rb = document.getElementById('rb2');
        if (rb && rb.classList.contains('has-mylar')) {
            var pane = rb.querySelector('.rb2-pane-mylar');
            renderMylarPane(pane, currentSubject, currentView);
        }
        updateRb2Bar();
        setTimeout(function() { animateDotPulse(currentSubject); }, 0);
    }

    // Build the content for a given Mylar variant. The dev variant is
    // a structured read-out of Runeboard internals — it's the dev
    // window from ?dev re-housed inside the Mylar layout, so the
    // panel acts as a debug HUD while the composer below stays live
    // for input.
    function rowsHtml(rows) {
        return rows.map(function (r) {
            return '<div class="rb2-mylar-row"><span class="rb2-mylar-key">' +
                escapeHtml(r[0]) + '</span><span class="rb2-mylar-val">' +
                escapeHtml(r[1]) + '</span></div>';
        }).join('');
    }
    function escapeHtml(s) {
        s = String(s == null ? '' : s);
        return s.replace(/[&<>"]/g, function (c) {
            return { '&':'&amp;', '<':'&lt;', '>':'&gt;', '"':'&quot;' }[c];
        });
    }

    // ── Content mass — weighted "visual heft" of a body, in line-units ──────
    // Structure weighs more than raw length: an H1 outweighs a plain line; bold,
    // links, lists, quotes, code each add. The hexcraftian alternative to a dumb
    // char-count cutoff. Same content → same mass (deterministic, cacheable as
    // topaz.mass keyed by CID later). 1 unit ≈ one line of visual height.
    function lineMass(line) {
        var t = line.trim();
        if (t === '') return 0.4;                                   // paragraph break
        var m = 0;
        var h = t.match(/^(#{1,6})\s/);
        if (h) { m += [0, 8, 5, 3, 2, 2, 2][h[1].length] || 2; }    // heading by level
        else { m += t.length / 40; }                                // plain text by length
        m += (t.match(/\*\*|__/g) || []).length * 0.25;             // bold/emphasis runs
        m += (t.match(/\[[^\]]+\]\([^)]+\)/g) || []).length;        // links
        if (/^\s*([-*+]|\d+\.)\s/.test(line)) m += 0.6;             // list item
        if (/^\s*>/.test(line)) m += 0.8;                           // blockquote
        if (/^\s*```/.test(line)) m += 1.5;                         // code fence
        return Math.max(m, 0.5);
    }
    function contentMass(body) {
        if (!body) return 0;
        return body.split('\n').reduce(function (s, l) { return s + lineMass(l); }, 0);
    }
    // Truncate a body to a mass budget. Returns { text, more } — more=true if cut.
    function massTruncate(body, budget) {
        if (!body) return { text: '', more: false };
        var lines = body.split('\n'), acc = 0, out = [];
        for (var i = 0; i < lines.length; i++) {
            var lm = lineMass(lines[i]);
            if (acc + lm > budget && out.length > 0) return { text: out.join('\n'), more: true };
            out.push(lines[i]); acc += lm;
        }
        return { text: out.join('\n'), more: false };
    }
    // Map raw content-mass (line-units) → the canonical stb scale (subu=1 … tab=128,
    // doubling per level). This is the same 8-level scale the mason feed uses, so a
    // Thing's mass and its tile size speak one language.
    function massScale(mass) {
        if (mass < 2)   return { stb: 'stb-subu', units: 1 };
        if (mass < 4)   return { stb: 'stb-tiny', units: 2 };
        if (mass < 8)   return { stb: 'stb-s',    units: 4 };
        if (mass < 16)  return { stb: 'stb-m',    units: 8 };
        if (mass < 32)  return { stb: 'stb-l',    units: 16 };
        if (mass < 64)  return { stb: 'stb-xl',   units: 32 };
        if (mass < 128) return { stb: 'stb-xxl',  units: 64 };
        return { stb: 'stb-tab', units: 128 };
    }
    var forgeBodyExpanded = false;

    // Terminal Mylar — passive event log of Runeboard internals.
    // logEvent() is called from transitionTo, variant switches, click
    // and hover handlers; the terminal renders newest-first.
    var eventLog = [];
    var EVENT_LOG_MAX = 60;
    // Portal text view transcript — accumulating terminal scrollback for
    // commands typed into the composer. Login / daemon-token output lands
    // here so it stays visible (NOT truncated into the eventLog noise log).
    var portalTranscript = [];
    var PORTAL_TRANSCRIPT_MAX = 400;
    function portalEcho(line) {
        if (line == null) return;
        portalTranscript.push(String(line));
        if (portalTranscript.length > PORTAL_TRANSCRIPT_MAX) {
            portalTranscript.splice(0, portalTranscript.length - PORTAL_TRANSCRIPT_MAX);
        }
        if (currentSubject === 'portal' && currentView === 'text') {
            var el = document.getElementById('rb2-term-portal');
            if (el) { el.textContent = portalTranscript.join('\n'); el.scrollTop = el.scrollHeight; }
        }
    }
    function logEvent(line) {
        eventLog.unshift({ t: Date.now(), line: line });
        if (eventLog.length > EVENT_LOG_MAX) eventLog.length = EVENT_LOG_MAX;
        // Terminal is now the universal Text fallback — refresh the
        // pane whenever the current view is text-on-anything.
        if (currentView === 'text') rerenderIfActive(currentSubject);
    }

    // Pull Mylar — counter + last-pulled timestamp. The Pull button
    // re-runs /api/things/recent and updates the values. Hex-style
    // "pull" = fetch the freshest Things, refresh the count.
    var pullState = { count: '—', at: null, busy: false };
    var feedCache = null;
    function doPull() {
        if (pullState.busy) return;
        pullState.busy = true;
        rerenderIfActive('slab');
        fetch('/api/things/recent?limit=20')
            .then(function (r) { return r.ok ? r.json() : null; })
            .then(function (j) {
                pullState.busy = false;
                if (!j) return;
                pullState.count = j.count != null ? j.count : (j.things ? j.things.length : '?');
                pullState.at = Date.now();
                logEvent('pull · ' + pullState.count + ' recent');
                rerenderIfActive('slab');
            })
            .catch(function () { pullState.busy = false; });
    }

    // Terminal = the universal Text fallback. Subjects with their own
    // Text rendering use that; everything else lands here in text view.
    // Subject → Portal command for the TXT view stream
    var SUBJECT_CMD = {
        subuglass: '△ subu',
        pulse:     '△ pulse',
        forge:     '△ forge',
        grimoire:  '△ grimoire',
        slab:      '△ balance',
        hexcube:   '△ hexcube',
        portal:    '△ status',
        spiral:    '△ spiral'
    };
    // Override for the slab terminal — a Thing Box click lands the Thing
    // on the Slab (where interaction happens): △ gaze <id> parks here so
    // the slab text view shows the Thing's data instead of the default
    // △ balance. Sticky until the next click.
    var slabTermCmd = null;

    // Resolve a post we didn't ingest and render its real content — author,
    // text, images — into the container. Prefers Portal's ingest-on-the-fly
    // endpoint (which CACHES the post as a Thing), and falls back to Bluesky's
    // public AppView directly if Portal doesn't have the route yet.
    function renderSource(s, containerId) {
        var el = document.getElementById(containerId);
        if (!el) return;
        if (!s) { el.textContent = 'source unavailable'; return; }
        var html = '<div class="rb2-rt-author">@' + escapeHtml(s.handle || '') +
            (s.displayName ? ' · ' + escapeHtml(s.displayName) : '') + '</div>';
        if (s.text) html += '<div class="rb2-rt-text">' + escapeHtml(s.text) + '</div>';
        (s.images || []).forEach(function (i) {
            var src = i.thumb || i.fullsize;
            if (src) html += '<img class="rb2-rt-img" src="' + escapeHtml(src) + '" alt="' + escapeHtml(i.alt || '') + '">';
        });
        el.innerHTML = html;
    }
    function hydrateAtUri(uri, containerId) {
        // 1) Portal (server-side, ingests + caches).
        fetch('/api/atproto/post?uri=' + encodeURIComponent(uri))
            .then(function (r) { return r.ok ? r.json() : null; })
            .then(function (p) {
                if (p && !p.error && (p.text || (p.images && p.images.length))) {
                    renderSource(p, containerId);
                    return;
                }
                throw new Error('portal miss');
            })
            .catch(function () {
                // 2) Fallback — Bluesky public AppView (CORS-open).
                fetch('https://public.api.bsky.app/xrpc/app.bsky.feed.getPosts?uris=' + encodeURIComponent(uri))
                    .then(function (r) { return r.ok ? r.json() : null; })
                    .then(function (d) {
                        var p = d && d.posts && d.posts[0];
                        if (!p) { renderSource(null, containerId); return; }
                        var em = p.embed || {};
                        renderSource({
                            handle: (p.author || {}).handle,
                            displayName: (p.author || {}).displayName,
                            text: (p.record || {}).text,
                            images: em.images || (em.media && em.media.images) || [],
                        }, containerId);
                    })
                    .catch(function () { renderSource(null, containerId); });
            });
    }

    // Resolve a followed DID into a profile card (the "source" of a follow,
    // which has no post URI). Public AppView is CORS-open; fall back to the DID.
    function hydrateDidProfile(did, containerId) {
        fetch('https://public.api.bsky.app/xrpc/app.bsky.actor.getProfile?actor=' + encodeURIComponent(did))
            .then(function (r) { return r.ok ? r.json() : null; })
            .then(function (p) {
                var el = document.getElementById(containerId);
                if (!el) return;
                if (p && p.handle) {
                    el.innerHTML = '<div class="rb2-rt-profile">' +
                        (p.avatar ? '<img class="rb2-rt-avatar" src="' + escapeHtml(p.avatar) + '" alt="">' : '') +
                        '<div class="rb2-rt-pmeta">' +
                            '<div class="rb2-rt-name">' + escapeHtml(p.displayName || p.handle) + '</div>' +
                            '<div class="rb2-rt-handle">@' + escapeHtml(p.handle) + '</div>' +
                            (p.description ? '<div class="rb2-rt-bio">' + escapeHtml(p.description) + '</div>' : '') +
                        '</div>' +
                    '</div>';
                } else {
                    el.textContent = did;
                }
            })
            .catch(function () { var el = document.getElementById(containerId); if (el) el.textContent = did; });
    }

    // Hydrate an internal source Thing (diamond.target) — the "source" of a
    // Portal-native relational event (moon). Renders the target's kind + title
    // + a body snippet; falls back to the raw id.
    function hydrateThing(thingId, containerId) {
        fetch('/api/things/' + encodeURIComponent(thingId))
            .then(function (r) { return r.ok ? r.json() : null; })
            .then(function (d) {
                var el = document.getElementById(containerId);
                if (!el) return;
                var t = d && (d.data || d.thing || d);
                if (!t || (!t.gem_values && !t.document_id)) { el.textContent = 'source: ' + thingId; return; }
                var gv = t.gem_values || {};
                var body = gv.turquoise || gv.pearl || {};
                var title = t.display_title || gv.morganite || gv.onyx || (body && body.title) || thingId;
                var kind = gv.sapphire || t.type || '';
                var snippet = (body && typeof body.body === 'string') ? body.body : '';
                el.innerHTML = '<div class="rb2-rt-srcthing"' +
                        (t.document_id ? ' data-doc="' + escapeHtml(t.document_id) + '"' : '') + '>' +
                    (kind ? '<span class="rb2-rt-kind">' + escapeHtml(kind) + '</span> ' : '') +
                    '<span class="rb2-rt-title">' + escapeHtml(title) + '</span>' +
                    (snippet ? '<div class="rb2-rt-body">' + escapeHtml(snippet.slice(0, 280)) + '</div>' : '') +
                '</div>';
            })
            .catch(function () { var el = document.getElementById(containerId); if (el) el.textContent = 'source: ' + thingId; });
    }

    function terminalText(subject) {
        // Portal text view is the live transcript of composer commands — once
        // something's been run, show that scrollback instead of a one-shot snapshot.
        if (subject === 'portal') {
            // Fold the ?dev overlay into the Portal text view (no click-stealing
            // popup) — the dev-overlay chip paints into #rb2-dev-slot when present.
            var devOn = window.__lmnl2d || /(?:^|[?&])dev(?:[=&]|$)/.test(location.search);
            var devSlot = devOn
                ? '<div id="rb2-dev-slot" style="font:11px/1.4 monospace;border-bottom:var(--border-thin, 1px) solid var(--swatch-grey-4, #333);padding-bottom:var(--space-1-5, 6px);margin-bottom:var(--space-1-5, 6px);user-select:text"></div>'
                : '';
            if (devOn) setTimeout(function () { if (window.__devRepaint) window.__devRepaint(); }, 0);
            if (portalTranscript.length) {
                setTimeout(function () {
                    var pel = document.getElementById('rb2-term-portal');
                    if (pel) { pel.textContent = portalTranscript.join('\n'); pel.scrollTop = pel.scrollHeight; }
                }, 0);
                return devSlot + '<pre class="rb2-term-stream" id="rb2-term-portal">' +
                    escapeHtml(portalTranscript.join('\n')) + '</pre>';
            }
            if (devOn) return devSlot;  // dev folded in even before any command runs
        }
        // Relational focused Thing (repost/like/follow) — `△ gaze` just dumps
        // DIDs. Render a self-contained Thing view: a banner + the SOURCE post
        // hydrated live (no being-profile dependency, so it never comes up blank).
        if ((subject === 'slab' || subject === 'forge') && focusedThing) {
            var fgv = focusedThing.gem_values || {};
            var fsap = focusedThing.type || fgv.sapphire || '';
            var subjUri = (fgv.ruby && fgv.ruby.subject_uri) || '';
            // Follows target a DID (the account followed), not a post URI.
            var subjDid = (fgv.ruby && fgv.ruby.subject_did) || '';
            // Portal-native events (moons: updated/gaze/deploy/…) point at their
            // source Thing by document_id in diamond.target — hydrate that.
            var subjTarget = (fgv.diamond && fgv.diamond.target) || '';
            var isRelT = /repost|like|follow/.test(fsap) || subjUri || subjDid || subjTarget;
            if (isRelT) {
                var relWho = (fgv.ruby && (fgv.ruby.liker_handle || fgv.ruby.author_handle)) ||
                    (fgv.diamond && fgv.diamond.atproto_did) || '';
                var relVerb = /repost/.test(fsap) ? '↻ reposted' : /like/.test(fsap) ? '♥ liked'
                    : /follow/.test(fsap) ? '+ followed' : (fsap ? '◇ ' + fsap : 'related');
                var rtid = 'rb2-rt-' + String(focusedThing.document_id || Math.random()).replace(/[^a-z0-9]/gi, '');
                if (subjUri) setTimeout(function () { hydrateAtUri(subjUri, rtid); }, 0);
                else if (subjDid) setTimeout(function () { hydrateDidProfile(subjDid, rtid); }, 0);
                else if (subjTarget) setTimeout(function () { hydrateThing(subjTarget, rtid); }, 0);
                return '<div class="rb2-rt-wrap">' +
                    '<div class="rb2-rt-banner">' + escapeHtml(relVerb) +
                        (relWho ? ' · ' + escapeHtml(relWho) : '') + '</div>' +
                    ((subjUri || subjDid || subjTarget)
                        ? '<div class="rb2-rt-source" id="' + rtid + '">loading source…</div>'
                        : '<div class="rb2-rt-source">' + escapeHtml(focusedThing.display_title || 'no source') + '</div>') +
                '</div>';
            }
            // Normal Thing — its polished content, styled like the feed (not code).
            return renderContentView(focusedThing);
        }
        var cmd = (subject === 'slab' && slabTermCmd)
            ? slabTermCmd
            : (SUBJECT_CMD[subject] || '△ pulse');
        var containerId = 'rb2-term-' + subject;
        setTimeout(function() {
            var el = document.getElementById(containerId);
            if (!el) return;
            hxRun(cmd).then(function(output) {
                var el2 = document.getElementById(containerId);
                if (el2) el2.textContent = output;
            }).catch(function() {
                var el2 = document.getElementById(containerId);
                if (el2) el2.textContent = 'Portal not connected';
            });
        }, 0);
        return '<div class="rb2-term-prompt">' + escapeHtml(cmd) + '</div>' +
               '<pre class="rb2-term-stream" id="' + containerId + '">…</pre>';
    }
    function placeholder(subject, view) {
        return '<div class="rb2-mylar-title">' + escapeHtml(subject) + ' · ' + view + '</div>' +
            '<div class="rb2-mylar-loading">— rendering not yet implemented —</div>';
    }

    // buildMylar dispatches by subject, then by view. The 3D view is
    // handled in renderMylarPane (canvas preserved); we never reach
    // here with view === '3d' unless the subject has a non-canvas
    // 3D fallback, which currently none do — placeholder it.
    function timeAgo(iso) {
        var diff = (Date.now() - new Date(iso).getTime()) / 1000;
        if (diff < 60) return 'just now';
        if (diff < 3600) return Math.floor(diff / 60) + 'm ago';
        if (diff < 86400) return Math.floor(diff / 3600) + 'h ago';
        return Math.floor(diff / 86400) + 'd ago';
    }

    // The content lens — the focused Thing rendered like a single feed card
    // (kind · title · full body · when), not code and not a jsonb blob.
    // Colors show themselves (Day 00561, Hex): a color Thing is its hex, a swatch
    // its linked color (the page's live --color-/--swatch- vars), a palette the
    // strip of its swatches. Body text alone left a color Thing blank.
    function colorViewHtml(kind, gv) {
        var cssName = function (n) { return String(n).replace(/\./g, '-'); };
        var chip = function (bg, label, big) {
            return '<div style="display:flex;align-items:center;gap:var(--space-2,8px);margin:var(--space-1,4px) 0">' +
                '<span style="display:inline-block;flex:0 0 auto;width:' + (big ? '100%' : '2.2em') + ';height:' + (big ? '6em' : '2.2em') +
                ';border-radius:var(--radius-md,6px);border:var(--border-thin,1px) solid color-mix(in srgb,var(--swatch-grey-9,#c3c3c3) 25%,transparent);background:' + bg + '"></span>' +
                (label ? '<span class="rb2-feed-meta" style="font-variant-numeric:tabular-nums">' + escapeHtml(label) + '</span>' : '') + '</div>';
        };
        var data = gv.topaz || gv.data || {}, mark = gv.ruby || gv.mark || {};
        var name = gv.morganite || gv.onyx || '';
        if (kind === 'color') {
            var hex = data.hex || (name ? 'var(--color-' + cssName(name) + ')' : '');
            if (!hex) return '';
            var bits = [];
            if (data.hex) bits.push(data.hex);
            if (Array.isArray(data.lch)) bits.push('oklch ' + data.lch.join(' '));
            if (Array.isArray(data.rgb)) bits.push('rgb ' + data.rgb.join(' '));
            if (mark.in_srgb_gamut === false) bits.push('out of sRGB gamut');
            return chip(hex, '', true) + '<div class="rb2-feed-meta">' + escapeHtml(bits.join(' · ')) + '</div>';
        }
        if (kind === 'swatch') {
            var bg = name ? 'var(--swatch-' + cssName(name) + (mark.linked_color ? ', var(--color-' + cssName(mark.linked_color) + '))' : ')') : '';
            if (!bg) return '';
            return chip(bg, '', true) + '<div class="rb2-feed-meta">' + escapeHtml('--swatch-' + cssName(name) + (mark.linked_color ? ' · ' + mark.linked_color : '')) + '</div>';
        }
        if (kind === 'palette' && Array.isArray(mark.swatches) && mark.swatches.length) {
            return mark.swatches.map(function (s) { return chip('var(--swatch-' + cssName(s) + ')', s, false); }).join('');
        }
        return '';
    }
    function renderContentView(thing) {
        if (!thing) return '<div class="rb2-mylar-loading">focus a Thing</div>';
        var gv = thing.gem_values || {};
        var bodyGem = (typeof gv.turquoise === 'object' && gv.turquoise) ||
                      (typeof gv.pearl === 'object' && gv.pearl) || {};
        var kind = thing.type || gv.sapphire || '';
        var title = thing.display_title || bodyGem.title || gv.morganite || '';
        var body = bodyGem.body || '';
        var when = thing.created_at ? timeAgo(thing.created_at) : '';
        var bodyHtml = body
            ? ((window.ThingFeedShared && window.ThingFeedShared.mdToHtml)
                ? window.ThingFeedShared.mdToHtml(body)
                : escapeHtml(body).replace(/\n/g, '<br>'))
            : '';
        var colorHtml = (kind === 'color' || kind === 'swatch' || kind === 'palette') ? colorViewHtml(kind, gv) : '';
        return '<div class="bp-scope rb2-feed-card">' +
            (kind ? '<div class="rb2-feed-kind">' + escapeHtml(kind) + '</div>' : '') +
            (title ? '<div class="rb2-feed-title">' + escapeHtml(title) + '</div>' : '') +
            colorHtml +
            (bodyHtml ? '<div class="bp-scroll-html rb2-feed-body">' + bodyHtml + '</div>' : '') +
            (when ? '<div class="rb2-feed-meta">' + escapeHtml(when) + '</div>' : '') +
        '</div>';
    }

    function renderFeedCards(things) {
        if (!things || !things.length) return '<div class="rb2-feed-empty">no Things yet</div>';
        return things.map(function (t) {
            var kind = escapeHtml(t.type || t.sapphire || '');
            var title = escapeHtml(t.title || t.display_title || '');
            var body = t.body ? escapeHtml(t.body.slice(0, 120)) + (t.body.length > 120 ? '…' : '') : '';
            var when = t.created_at ? timeAgo(t.created_at) : '';
            return '<div class="rb2-feed-card">' +
                (kind ? '<div class="rb2-feed-kind">' + kind + '</div>' : '') +
                (title ? '<div class="rb2-feed-title">' + title + '</div>' : '') +
                (body  ? '<div class="rb2-feed-body">'  + body  + '</div>' : '') +
                (when  ? '<div class="rb2-feed-meta">'  + when  + '</div>' : '') +
            '</div>';
        }).join('');
    }

    // ── HexCube 2D ──────────────────────────────────────────────────────────

    var HC_LEVELS = ['Array', 'HexCube', 'Cube', 'Cluster', 'Set', 'Node'];
    var HC_LEVEL_COLORS = {
        Array:    swatch('grey-8'),
        HexCube:  swatch('grey-6'),
        Cube:     swatch('grey-8'),
        Cluster:  swatch('chrome-success'),
        Set:      swatch('page-accent'),
        Node:     swatch('page-link'),
    };

    function hcGlyph(v) { return v === -1 ? '▼' : v === 1 ? '▲' : '△'; }

    function hcParseNav(str) {
        if (!str) return null;
        var segs = [];
        var curState = 0;
        var parts = str.split('/');
        for (var i = 0; i < parts.length; i++) {
            var p = parts[i];
            var ci = p.indexOf(':');
            if (ci >= 0) {
                var sg = p.charAt(0);
                curState = sg === '▼' ? -1 : sg === '▲' ? 1 : 0;
                p = p.slice(ci + 1);
            }
            if (p.length >= 2) {
                var xc = p.charAt(0), yc = p.charAt(1);
                segs.push({
                    state: curState,
                    pos: {
                        x: xc === '▼' ? -1 : xc === '▲' ? 1 : 0,
                        y: yc === '▼' ? -1 : yc === '▲' ? 1 : 0,
                    }
                });
            }
        }
        if (!segs.length) return null;
        return { hc_state: segs[0].state, hc_pos: segs[0].pos, path: segs.slice(1) };
    }

    function hcBuildPath(nav) {
        var segs = [{ state: nav.hc_state, pos: nav.hc_pos }].concat(nav.path);
        var out = '', cur = null;
        for (var i = 0; i < segs.length; i++) {
            var s = segs[i];
            if (s.state !== cur) {
                if (out) out += '/';
                out += hcGlyph(s.state) + ':';
                cur = s.state;
            } else {
                out += '/';
            }
            out += hcGlyph(s.pos.x) + hcGlyph(s.pos.y);
        }
        return out;
    }

    function hcCurrentLevel(nav) {
        return HC_LEVELS[Math.min(nav.path.length + 1, HC_LEVELS.length - 1)];
    }

    function hcCurrentPos(nav) {
        return nav.path.length ? nav.path[nav.path.length - 1].pos : nav.hc_pos;
    }

    function hcFetchNav(cb) {
        if (hexcubeNavFetching) return;
        hexcubeNavFetching = true;
        fetch('/api/nav/state')
            .then(function(r) { return r.ok ? r.json() : null; })
            .then(function(j) {
                hexcubeNavFetching = false;
                if (j && j.path) hexcubeNav = hcParseNav(j.path);
                // No nav state (unauthed / fresh) — start at the root so
                // the dial always renders.
                if (!hexcubeNav) hexcubeNav = { hc_state: 0, hc_pos: { x: 0, y: 0 }, path: [] };
                hcRefreshCells();
                if (cb) cb(hexcubeNav);
            })
            .catch(function() {
                hexcubeNavFetching = false;
                if (!hexcubeNav) hexcubeNav = { hc_state: 0, hc_pos: { x: 0, y: 0 }, path: [] };
                hcRefreshCells();
                if (cb) cb(hexcubeNav);
            });
    }

    function hcPostNav(nav, cb) {
        var path = hcBuildPath(nav);
        fetch('/api/nav/state', {
            method: 'POST',
            headers: { 'Content-Type': 'application/json' },
            body: JSON.stringify({ path: path })
        })
            .then(function(r) { return r.ok ? r.json() : null; })
            .then(function(j) {
                if (!j || !j.path) return;
                hexcubeNav = hcParseNav(j.path);
                if (cb) cb(hexcubeNav);
            })
            .catch(function() {});
    }

    // lastDrilled = the position pressed to arrive at the current depth (for grid highlight).
    var hcLastDrilled = null;

    function hcRerender() {
        hcRefreshCells();
        if (currentSubject !== 'hexcube' || currentView !== '2d') return;
        var rb = document.getElementById('rb2');
        if (!rb) return;
        var pane = rb.querySelector('.rb2-pane-mylar');
        if (pane) renderMylarPane(pane, 'hexcube', '2d');
    }

    // Navigate: drill into (x,y) at the current level (press a coord key).
    function hcDrillInto(x, y) {
        if (!hexcubeNav) return;
        var nav = hexcubeNav;
        if (nav.atArray) {
            // Enter a hexcube from the shelf.
            hexcubeNav = { hc_state: hcLevelState(), hc_pos: { x: x, y: y }, path: [], mode: nav.mode };
            hcLastDrilled = null;
            hcPostNav(hexcubeNav, hcRerender);
            hcRerender();
            return;
        }
        if (nav.path.length >= 4) return; // already at max drillable depth
        hcLastDrilled = { x: x, y: y };
        var newPath = nav.path.concat([{ state: hcLevelState(), pos: { x: x, y: y } }]);
        hcPostNav({ hc_state: nav.hc_state, hc_pos: nav.hc_pos, path: newPath }, hcRerender);
        // Optimistic local update so pane feels instant
        hexcubeNav = { hc_state: nav.hc_state, hc_pos: nav.hc_pos, path: newPath, mode: nav.mode };
        hcRerender();
    }

    // Back: pop the last drilled level.
    function hcGoBack() {
        if (!hexcubeNav) return;
        var nav = hexcubeNav;
        if (!nav.path.length) {
            // Top of a hexcube — up to the shelf, where the drill picks a hexcube.
            if (!nav.atArray) { hexcubeNav = { hc_state: nav.hc_state, hc_pos: nav.hc_pos, path: [], atArray: true, mode: nav.mode }; hcRerender(); }
            return;
        }
        hcLastDrilled = nav.path.length >= 2 ? nav.path[nav.path.length - 2].pos : null;
        var newPath = nav.path.slice(0, -1);
        hcPostNav({ hc_state: nav.hc_state, hc_pos: nav.hc_pos, path: newPath }, hcRerender);
        hexcubeNav = { hc_state: nav.hc_state, hc_pos: nav.hc_pos, path: newPath, mode: nav.mode };
        hcRerender();
    }

    // ── Things in the hexcube ────────────────────────────────────────────────
    // A Thing lives at Loc.hc — position segments joined by '/', two trits
    // each (x then y): '△△/▼△/▼▼'. A cell holds one Thing, so a level is at
    // most nine. /api/things?hc=<address> returns one level inside it.
    // HC_CELLS[address] = { 'xy': { '-1': thing, '0': thing, '1': thing } } — the
    // level inside an address, by position and STATE (▼ sealed, △ active, ▲
    // potential). 9 places × 3 states = 27 per level; a cell holds one Thing.
    var HC_CELLS = {};
    var HC_PENDING = {};
    function hcSeg(i) { return hcGlyph(i % 3 - 1) + hcGlyph(Math.floor(i / 3) - 1); }
    // An address starts at the ARRAY — this shelf (one per database) — then the
    // hexcube, then cube › cluster › set › node: up to six levels, each a
    // position in a state, the state inherited down the path.
    var HC_ARRAY = '△△';
    function hcLevels(nav) {
        var lv = [{ s: 0, x: 0, y: 0 }];
        if (nav.atArray) return lv;
        lv.push({ s: nav.hc_state || 0, x: nav.hc_pos.x, y: nav.hc_pos.y });
        nav.path.forEach(function (p) { lv.push({ s: p.state || 0, x: p.pos.x, y: p.pos.y }); });
        return lv;
    }
    // Canonical: a state marker (s:) only where the state changes; the root starts △.
    function hcCanon(lv) {
        var prev = 0;
        return lv.map(function (l) {
            var pair = hcGlyph(l.x) + hcGlyph(l.y), seg = l.s !== prev ? hcGlyph(l.s) + ':' + pair : pair;
            prev = l.s; return seg;
        }).join('/');
    }
    // Parse an address back into levels with their effective states.
    function hcParse(addr) {
        var st = 0, T = { '▼': -1, '△': 0, '▲': 1 };
        return String(addr || '').split('/').filter(Boolean).map(function (seg) {
            if (seg.charAt(1) === ':') { st = T[seg.charAt(0)] || 0; seg = seg.slice(2); }
            return { s: st, x: T[seg.charAt(0)] || 0, y: T[seg.charAt(1)] || 0 };
        });
    }
    function hcSegs(nav) { return hcLevels(nav).map(function (l) { return hcGlyph(l.x) + hcGlyph(l.y); }); }
    // hcAddr(nav, 0) = where you are; (nav, -1) = the level you're on ('.' at the root).
    function hcAddr(nav, up) { var lv = hcLevels(nav); lv = lv.slice(0, lv.length + (up || 0)); return lv.length ? hcCanon(lv) : '.'; }
    // The state layer you're in — the current level's state.
    function hcLayer(nav) { var lv = hcLevels(nav); return lv[lv.length - 1].s; }
    // The Thing in a level's cell (position pair) in a state, if any.
    function hcCell(addr, pair, st) { var c = (HC_CELLS[addr] || {})[pair]; return c ? c[String(st)] || null : null; }
    function hcCellStates(addr, pair) { var c = (HC_CELLS[addr] || {})[pair]; return c ? Object.keys(c).map(Number) : []; }
    function hcTitle(t) { var g = t.gem_values || {}; return String(g.morganite || g.onyx || t.title || '').replace(/^wand-/, ''); }
    function hcLabel(t) {
        var g = t.gem_values || {}, kd = g.sapphire, b = g.turquoise || g.pearl || {};
        if (kd === 'key' && b.title) return renderGlyphSpec(b.title);
        return escapeHtml(hcTitle(t));
    }
    function hcLoad(addr, cb) {
        if (HC_CELLS[addr] || HC_PENDING[addr]) { if (HC_CELLS[addr] && cb) cb(); return; }
        HC_PENDING[addr] = true;
        fetch('/api/things?hc=' + encodeURIComponent(addr) + '&limit=30')
            .then(function (r) { return r.ok ? r.json() : null; })
            .then(function (d) {
                var m = {};
                ((d && d.things) || []).forEach(function (t) {
                    var lv = hcParse(((t.gem_values || {}).citrine || {}).hc || ''), last = lv[lv.length - 1];
                    if (!last) return;
                    var pair = hcGlyph(last.x) + hcGlyph(last.y);
                    m[pair] = m[pair] || {};
                    if (!m[pair][String(last.s)]) m[pair][String(last.s)] = t;
                });
                HC_CELLS[addr] = m; delete HC_PENDING[addr];
                if (cb) cb();
            })
            .catch(function () { delete HC_PENDING[addr]; });
    }
    // Load every level along the path (for the names) and the one inside
    // (for the drill wand), then repaint the wand and the bar.
    function hcRefreshCells() {
        if (!hexcubeNav) return;
        var n = hcSegs(hexcubeNav).length;
        var again = function () { hcPaintDrill(); hcBarSettle(); hcPaint3D(); };
        for (var up = -n; up <= 0; up++) hcLoad(hcAddr(hexcubeNav, up), again);
        hcPaintDrill(); hcBarSettle(); hcPaint3D();
    }
    // The Thing at the address you're on, and the names down the path.
    function hcPathNames() {
        if (!hexcubeNav) return [];
        var lv = hcLevels(hexcubeNav), out = [];
        for (var i = 1; i < lv.length; i++) {
            var t = hcCell(hcCanon(lv.slice(0, i)), hcGlyph(lv[i].x) + hcGlyph(lv[i].y), lv[i].s);
            if (t) out.push(hcTitle(t));
        }
        return out;
    }
    // The bar is the Runeboard's HUD: in the hexcube it names where you are.
    function hcBarText() {
        if (hexcubeNav && hexcubeNav.atArray) return 'ARRAY';
        var names = hcPathNames();
        if (!names.length) return null;
        return names.slice(-2).join(' \u203a ').toUpperCase();
    }
    var hcBarLast = '';
    function hcBarSettle() {
        if (currentSubject !== 'hexcube' || !barFx || hcPeeking) return;
        var t = hcBarText() || 'HEXCUBE';
        if (t !== hcBarLast) { hcBarLast = t; barFx.settle(); }
    }
    // Hovering a drill key previews, on the bar, what it opens.
    var hcPeeking = false;
    document.addEventListener('pointerover', function (e) {
        var k = e.target.closest && e.target.closest('#rb2 .rb2-pane-morganite .rb2-key:not(.mod)');
        var child = null;
        if (k && hexcubeNav) {
            var row = k.closest('.rb2-row'), rows = row && row.parentNode ? row.parentNode.querySelectorAll('.rb2-row') : [];
            var r = Array.prototype.indexOf.call(rows, row), ks = row ? row.querySelectorAll('.rb2-key:not(.mod)') : [];
            var ci = Array.prototype.indexOf.call(ks, k), w = Math.floor(ci / 3), c = ci % 3;
            if (r >= 0 && r <= 2 && wandRole(w) === 'drill') child = hcCell(hcAddr(hexcubeNav, 0), hcSeg(r * 3 + c), hcLevelState());
        }
        if (child && barFx) {
            hcPeeking = true;
            barFx.announce(hcTitle(child).toUpperCase(), SUBJECT_DOT_COLORS.hexcube || swatch('terminal-cursor'));
        } else if (hcPeeking) {
            hcPeeking = false; hcBarLast = ''; hcBarSettle();
        }
    });

    // ── The hexcube in 3D: position as light, never text ─────────────────────
    // The bake carries one `cell` part and seven level rings (ring_0 outermost
    // … ring_6). The vessel assembles a level's 3×3 from the part inside the
    // hole; the address lights it: your cell bright, cells holding a Thing
    // glowing, empty cells faint; the rings light down to your depth.
    var hc3d = null;
    function hcAssemble(g) {
        var tpl = g.getObjectByName('cell');
        if (!tpl || !tpl.parent) { hc3d = null; return; }
        g.updateMatrixWorld(true);
        var size = new THREE.Box3().setFromObject(tpl).getSize(new THREE.Vector3());
        var pitch = Math.max(size.x, size.z) * 1.25;
        var origin = tpl.getWorldPosition(new THREE.Vector3());
        var cells = {}, rings = [];
        for (var i = 0; i < 9; i++) {
            var x = i % 3 - 1, y = Math.floor(i / 3) - 1;
            var c = tpl.clone();
            c.material = Array.isArray(tpl.material) ? tpl.material.map(function (m) { return m.clone(); }) : tpl.material.clone();
            c.visible = true;
            c.name = 'cell_' + hcSeg(i);
            tpl.parent.add(c);
            var wp = origin.clone().add(new THREE.Vector3(x * pitch, 0, y * pitch));
            c.position.copy(tpl.parent.worldToLocal(wp));
            cells[hcSeg(i)] = c;
        }
        for (var k = 0; k < 7; k++) { var r = g.getObjectByName('ring_' + k); if (r) rings.push(r); }
        hc3d = { cells: cells, rings: rings };
        hcPaint3D();
    }
    function hcLight(mesh, glow, opacity) {
        (Array.isArray(mesh.material) ? mesh.material : [mesh.material]).forEach(function (m) {
            if (!m) return;
            if (m.emissive && m.color) { m.emissive.copy(m.color); m.emissiveIntensity = glow; }
            m.transparent = opacity < 1; m.opacity = opacity; m.depthWrite = opacity >= 1;
            m.needsUpdate = true;
        });
    }
    function hcPaint3D() {
        if (!hc3d) return;
        var nav = hexcubeNav || { hc_state: 0, hc_pos: { x: 0, y: 0 }, path: [] };
        var segs = hcSegs(nav), here = segs[segs.length - 1], layer = hcLayer(nav);
        var lvl = hcAddr(nav, -1);
        // At the array you stand above the shelf: show its hexcubes, none yours yet.
        if (nav.atArray) { lvl = hcAddr(nav, 0); here = null; }
        var HERE_GLOW = { '-1': 0.9, '0': 1.6, '1': 2.4 };   // sealed · active · potential
        Object.keys(hc3d.cells).forEach(function (sg) {
            var on = sg === here, occ = !!hcCell(lvl, sg, layer), other = !occ && hcCellStates(lvl, sg).length > 0;
            hcLight(hc3d.cells[sg], on ? HERE_GLOW[String(hcLevelState())] : occ ? 0.5 : other ? 0.15 : 0.04, on || occ ? 1 : other ? 0.45 : 0.25);
            hc3d.cells[sg].scale.setScalar(on ? 1.08 : 1);
        });
        // Depth: ring_0 is the whole; your level's ring burns brightest.
        var depth = segs.length;
        hc3d.rings.forEach(function (r, k) { hcLight(r, k === depth ? 1.2 : k < depth ? 0.45 : 0.06, 1); });
    }

    // The drill wand shows the next 3×3 — what each key opens.
    function hcPaintDrill() {
        var rb = document.getElementById('rb2');
        if (!rb || !hexcubeNav) return;
        var here = hcAddr(hexcubeNav, 0), layer = hcLevelState();
        var rows = rb.querySelectorAll('.rb2-pane-morganite .rb2-row');
        for (var w = 0; w < rb2WandCount; w++) {
            if (wandRole(w) !== 'drill') continue;
            for (var r = 0; r < 3 && r < rows.length; r++) {
                var ks = rows[r].querySelectorAll('.rb2-key:not(.mod)');
                for (var c = 0; c < 3; c++) {
                    var k = ks[w * 3 + c], sg = hcSeg(r * 3 + c), t = hcCell(here, sg, layer);
                    if (!k) continue;
                    var others = t ? [] : hcCellStates(here, sg);
                    k.innerHTML = t ? '<span class="rb2-ck">' + hcLabel(t) + '</span>'
                        : others.length ? '<span class="rb2-ck">' + others.sort().map(hcGlyph).join('') + '</span>'
                        : wandCellLabel(wandLayers[w] || currentLayer, w, c, r);
                    k.style.opacity = t ? '' : '0.35';
                    k.title = t ? hcTitle(t) : others.length ? 'in another state: ' + others.sort().map(hcGlyph).join(' ') : '';
                }
            }
        }
    }
    // A drill wand on the board needs the hexcube position — load it if it isn't.
    document.addEventListener('rb2-layer-changed', function () {
        setTimeout(function () {
            var drill = false;
            for (var w = 0; w < rb2WandCount; w++) if (wandRole(w) === 'drill') drill = true;
            if (hexcubeNav) hcRefreshCells();
            else if (drill) hcFetchNav(function () { hcRefreshCells(); });
        }, 0);
    });

    function renderHexcube2D(nav) {
        var depth = nav.path.length; // 0 = at HC level, 1 = Cube, 2 = Cluster, 3 = Set, 4 = Node
        var levelName = HC_LEVELS[Math.min(depth + 1, HC_LEVELS.length - 1)];
        var color = HC_LEVEL_COLORS[levelName] || swatch('grey-6');
        var maxDepth = HC_LEVELS.length - 2; // 4 = we can drill 4 times from HC

        // Path breadcrumb — state glyph + each drilled position
        var pathParts = [hcGlyph(nav.hc_state) + ' ' + hcGlyph(nav.hc_pos.x) + hcGlyph(nav.hc_pos.y)];
        for (var pi = 0; pi < nav.path.length; pi++) {
            var p = nav.path[pi];
            pathParts.push(hcGlyph(p.pos.x) + hcGlyph(p.pos.y));
        }
        var pathHtml = pathParts.map(function(seg, i) {
            var segColor = HC_LEVEL_COLORS[HC_LEVELS[Math.min(i + 1, HC_LEVELS.length - 1)]] || '#aaa';
            return (i > 0 ? '<span class="rb2-hc-sep">›</span>' : '') +
                '<span class="rb2-hc-seg" style="color:' + segColor + '">' + escapeHtml(seg) + '</span>';
        }).join('');

        var header = '<div class="rb2-hc-header">' +
            '<span class="rb2-hc-level" style="color:' + color + '">' + levelName + '</span>' +
            '<span class="rb2-hc-depth">' + (depth + 1) + ' / ' + HC_LEVELS.length + '</span>' +
            '</div>' +
            '<div class="rb2-hc-crumb">' + pathHtml + '</div>';

        if (depth >= maxDepth) {
            return '<div class="rb2-hc">' + header +
                '<div class="rb2-hc-max">Node · press back to ascend</div></div>';
        }

        // Where we are at this level — the lit cell.
        var pos = depth > 0 ? nav.path[depth - 1].pos : nav.hc_pos;
        var nextColor = HC_LEVEL_COLORS[HC_LEVELS[Math.min(depth + 2, HC_LEVELS.length - 1)]] || swatch('terminal-cursor');

        // 5 concentric rings — the radial depth gauge. Outermost ring is
        // HexCube, innermost Node: drilling carries the light inward.
        var rings = '<svg class="rb2-hc-rings" viewBox="0 0 100 100">';
        for (var k = 1; k <= 5; k++) {
            var lvlC = HC_LEVEL_COLORS[HC_LEVELS[k]] || '#888';
            var lit = (depth + 1) >= k;
            var rr = 48 - (k - 1) * 3.6;
            rings += '<circle cx="50" cy="50" r="' + rr + '" fill="none" stroke="' + lvlC +
                '" stroke-width="2.1" opacity="' + (lit ? '0.92' : '0.15') + '"/>';
        }
        rings += '</svg>';

        // 3×3 inside a 3×3 — display only; the coords wand navigates.
        // The lit cell is our position; its pulsing center is the next
        // level waiting inside.
        var grid = '<div class="rb2-hc-grid9" style="--hc-level-color:' + color + ';--hc-next-color:' + nextColor + '">';
        for (var y = -1; y <= 1; y++) {
            for (var x = -1; x <= 1; x++) {
                var here = pos && pos.x === x && pos.y === y;
                grid += '<div class="rb2-hc-c9' + (here ? ' hc-here' : '') + '">';
                for (var d9 = 0; d9 < 9; d9++) {
                    grid += '<span class="rb2-hc-dot' + (here && d9 === 4 ? ' hc-dot-next' : '') + '"></span>';
                }
                grid += '</div>';
            }
        }
        grid += '</div>';

        return '<div class="rb2-hc">' + header +
            '<div class="rb2-hc-dial"><div class="rb2-hc-disc">' + rings + grid + '</div></div></div>';
    }

    function buildHexcube2D() {
        if (hexcubeNav) return renderHexcube2D(hexcubeNav);
        hcFetchNav(function() { hcRerender(); });
        return '<div class="rb2-mylar-loading">loading nav state…</div>';
    }

    // ────────────────────────────────────────────────────────────────────────

    // The gems lens — the focused Thing rendered as nothing but its gems.
    // Renders the slot-flat palette (renderGemsPalette); when the open came
    // from a gem data-point click, that slot arrives lit via focusedGemsWant.
    function renderGemsView(thing) {
        if (!thing || !thing.gem_values) return '<div class="rb2-mylar-loading">focus a Thing to see its gems</div>';
        return renderGemsPalette(thing, focusedGemsWant);
    }

    function buildMylar(subject, view) {
        if (view === '3d' && !SLAB_SUBJECTS[subject]) return placeholder(subject, '3d');
        if (view === 'gems') return renderGemsView(focusedThing);

        // ── Portal ── text = manifest, 2D = spectraglyph feed (audio wisps)
        // 2D is mounted directly by renderMylarPane (Three.js scene); this
        // branch only runs for text view or as the metrics fallback.
        if (subject === 'portal') {
            if (view === '2d') {
                // Spectraglyph metrics fallback (no scene mounted yet)
                var streamSrc2 = (document.body && document.body.getAttribute('data-stream'))
                    || new URLSearchParams(location.search).get('stream') || '';
                var rows2 = [];
                var ar2 = window.AudioReactor;
                if (ar2 && ar2.active) {
                    var gemNames2 = ['Obsidian','Sapphire','Pearl','Onyx','Ruby','Amethyst','Topaz','Citrine','Emerald'];
                    for (var gi2 = 0; gi2 < gemNames2.length; gi2++) {
                        var e2 = (ar2.getBandEnergy && ar2.getBandEnergy(gi2, 9)) || 0;
                        rows2.push([gemNames2[gi2], (e2 * 100).toFixed(1) + '%']);
                    }
                    rows2.push(['total', (ar2.getTotalEnergy() * 100).toFixed(1) + '%']);
                } else {
                    rows2.push(['audio', 'inactive — click page to open mic']);
                }
                rows2.push(['chip', window.SpectraGlyph ? 'loaded' : 'not on page']);
                if (streamSrc2) rows2.push(['stream', streamSrc2]);
                return '<div class="rb2-mylar-title">portal · feed</div>' + rowsHtml(rows2);
            }
            return terminalText('portal');
        }

        // ── SubuGlass ── 2D = full dashboard, text = clock readout
        if (subject === 'subuglass') {
            if (view === '2d') {
                if (!livePulse) refreshLivePulse();  // Portal-authoritative cycles
                var day = (livePulse && livePulse.day != null) ? livePulse.day : sacredDay();
                var PLANETS = [
                    { sym: '☽', name: 'Moon',    period: 29,   color: swatch('grey-8') },
                    { sym: '☿', name: 'Mercury', period: 88,   color: swatch('grey-8') },
                    { sym: '♀', name: 'Venus',   period: 225,  color: swatch('grey-9') },
                    { sym: '♂', name: 'Mars',    period: 687,  color: swatch('grey-7') },
                    { sym: '♃', name: 'Jupiter', period: 4333, color: swatch('grey-9') },
                    { sym: '♄', name: 'Saturn',  period: 10000,color: swatch('068_88-0_078-270_0') }
                ];
                // When Portal has answered, its cycle table is the source of
                // truth (canonical periods incl. Moon=29.5); look up by name.
                function liveCycle(name) {
                    if (!livePulse || !livePulse.cycles) return null;
                    for (var i = 0; i < livePulse.cycles.length; i++) {
                        if (livePulse.cycles[i].name === name) return livePulse.cycles[i];
                    }
                    return null;
                }

                // Counter
                var html = '<div class="rb2-subu-2d">';
                html += '<div class="rb2-subu-counter">' +
                    '<span class="rb2-subu-counter-n">' + day + '</span>' +
                    '<span class="rb2-subu-counter-label">Sacred Day</span>' +
                '</div>';
                // GEMS dice — same data the 3D tank holds (world Thing
                // topaz.past/present.dice): past left, today center, present
                // right, each die's area ∝ its face count. Filled async.
                html += '<div class="rb2-subu-dice" id="rb2-subu-dice"></div>';
                setTimeout(function () {
                    fetch('/api/things?sapphire=world&limit=50')
                        .then(function (r) { return r.ok ? r.json() : null; })
                        .then(function (j) {
                            var el = document.getElementById('rb2-subu-dice');
                            if (!el) return;
                            var w = null;
                            ((j && j.things) || []).forEach(function (t) {
                                var g = t.gem_values || {};
                                if ((g.morganite || g.onyx) === 'subuglass') w = g;
                            });
                            var tz = (w && w.topaz) || {};
                            var pastD = (tz.past && tz.past.dice) || [];
                            var presD = (tz.present && tz.present.dice) || [];
                            if (!pastD.length && !presD.length) return;
                            function dot(face, color) {
                                var r = 5 + face * 0.45;
                                return '<span title="d' + face + '" style="display:inline-block;width:' + (r * 2) + 'px;height:' + (r * 2) + 'px;border-radius:var(--radius-circle, 50%);background:' + color + ';opacity:0.85;vertical-align:middle;margin:0 var(--space-0-5, 3px);"></span>';
                            }
                            var s = '<div style="display:flex;align-items:center;justify-content:center;gap:var(--space-2-5, 10px);padding:var(--space-1, 4px) 0;">';
                            s += '<span>' + pastD.map(function (f) { return dot(f, '#8b8b8b'); }).join('') + '</span>';
                            s += dot(8, '#ffffff');
                            s += '<span>' + presD.map(function (f) { return dot(f, '#e1e1e1'); }).join('') + '</span>';
                            s += '</div>';
                            el.innerHTML = s;
                        })
                        .catch(function () {});
                }, 0);

                // Timeline track + cycle markers
                if (window.__bpTimeline) {
                    var tw = window.__bpTimeline.window();
                    var trackHtml = window.__bpTimeline.track();
                    // Inject cycle markers into the track
                    var markers = '';
                    PLANETS.forEach(function(p) {
                        var frac = function(d) { return Math.max(0, Math.min(1, (d - tw.start) / tw.width)); };
                        var firstMark = Math.ceil(tw.start / p.period) * p.period;
                        for (var d = firstMark; d <= tw.end; d += p.period) {
                            var pct = (frac(d) * 100).toFixed(2) + '%';
                            markers += '<div class="rb2-cycle-marker" style="left:' + pct + ';background:' + p.color + '" title="' + p.sym + ' cycle ' + Math.floor(d / p.period) + '"></div>';
                        }
                    });
                    // Inject markers into the track before closing </div>
                    trackHtml = trackHtml.replace('</div>\n<div class="bp-tl-ruler">', markers + '</div>\n<div class="bp-tl-ruler">');
                    html += '<div class="rb2-subu-timeline" id="rb2-subu-tl">' + trackHtml + '</div>';
                } else {
                    html += '<div class="rb2-mylar-loading">timeline — open being page first</div>';
                }

                // Cycles grid
                html += '<div class="rb2-subu-cycles">';
                PLANETS.forEach(function(p) {
                    var lc = liveCycle(p.name);
                    var period = lc ? lc.period : p.period;
                    var cd = lc ? Math.floor(lc.position) : (day % p.period);
                    var cn = lc ? lc.cycle : (Math.floor(day / p.period) + 1);
                    var pct = lc ? (lc.fraction * 100).toFixed(1) : (cd / p.period * 100).toFixed(1);
                    html += '<div class="rb2-cycle-row">' +
                        '<span class="rb2-cycle-sym" style="color:' + p.color + '">' + p.sym + '</span>' +
                        '<div class="rb2-cycle-bar"><div class="rb2-cycle-fill" style="width:' + pct + '%;background:' + p.color + '"></div></div>' +
                        '<span class="rb2-cycle-info">' + cd + '/' + period + ' · ' + cn + '</span>' +
                    '</div>';
                });
                html += '</div></div>';

                // Load density bars async after render
                if (window.__bpTimeline) {
                    setTimeout(function() {
                        var densEl = document.querySelector('#rb2-subu-tl .bp-tl-density');
                        if (densEl) window.__bpTimeline.loadDensityInto(densEl);
                    }, 0);
                }
                return html;
            }
            if (view === 'text') return terminalText('subuglass');
            var d = subuDigits();
            return '<div class="rb2-mylar-title">subuglass</div>' +
                '<div class="rb2-sg-stack">' +
                    '<div class="rb2-sg-row">' +
                        '<span class="rb2-sg-label">day</span>' +
                        '<span class="rb2-sg-led rb2-sg-day">' + d.day + '</span>' +
                    '</div>' +
                    '<div class="rb2-sg-row">' +
                        '<span class="rb2-sg-label">time</span>' +
                        '<span class="rb2-sg-led rb2-sg-time">' + d.time +
                            '<span class="rb2-sg-secs">·' + d.seconds + '</span></span>' +
                    '</div>' +
                    '<div class="rb2-sg-row rb2-sg-cycle">' +
                        '<span class="rb2-sg-label">cycles</span>' +
                        '<span class="rb2-sg-placeholder">— TBD —</span>' +
                    '</div>' +
                    '<div class="rb2-sg-row">' +
                        '<span class="rb2-sg-label">zero days</span>' +
                        '<span class="rb2-sg-placeholder">— TBD —</span>' +
                    '</div>' +
                '</div>';
        }

        // ── Slab ── coin / card / dice unified
        if (subject === 'slab') {
            if (view === 'text') return terminalText('slab');
            // 3D = live world canvas (handled by renderMylarPane)
            // 2D = dice roll surface + pull card
            var slabHtml = '';
            // Dice rolls
            if (diceLandings.length > 0) {
                var latest = diceLandings[0];
                var face = String(latest.face != null ? latest.face : '?');
                var fnum = parseInt(face, 10);
                var faces = '';
                for (var f = 1; f <= 9; f++) {
                    faces += '<span class="rb2-roll-face' +
                        (Number.isFinite(fnum) && (fnum + 1) === f ? ' lit' : '') +
                        '">' + f + '</span>';
                }
                slabHtml += '<div class="rb2-mylar-section">dice</div>' +
                    '<div class="rb2-roll-faces">' + faces + '</div>';
                var history = diceLandings.slice(0, 4).map(function (r, i) {
                    var ts = new Date(r.t).toLocaleTimeString();
                    return [i === 0 ? 'last' : '−' + i, (r.title ? r.title + ' · ' : '') + 'f' + r.face + '  ' + ts];
                });
                slabHtml += rowsHtml(history);
            } else {
                slabHtml += '<div class="rb2-mylar-section">dice</div>' +
                    '<div class="rb2-mylar-loading">no rolls yet</div>';
            }
            // Coin verso (focused Thing gem values)
            if (focusedThing) {
                var fg = focusedThing.gem_values || {};
                var fkeys = Object.keys(fg).sort(function (a, b) { return b.localeCompare(a); });
                slabHtml += '<div class="rb2-mylar-section">coin · verso</div>' +
                    rowsHtml(fkeys.slice(0, 4).map(function (k) {
                        var v = fg[k];
                        return [k, typeof v === 'object' ? JSON.stringify(v) : String(v)];
                    }));
            }
            // Card pull
            var when = pullState.at ? new Date(pullState.at).toLocaleTimeString() : '—';
            slabHtml += '<div class="rb2-mylar-section">card</div>' +
                rowsHtml([['last pull', when], ['count', pullState.count]]) +
                '<button class="rb2-pull-btn" data-action="pull">▼ pull recent</button>';
            return slabHtml;
        }

        // ── Forge ── Thing detail in 2D, gem facets in text
        if (subject === 'forge') {
            if (!focusedThing) { kickFocusedThingFetch();
                return '<div class="rb2-mylar-loading">fetching focused Thing…</div>'; }
            var g = focusedThing.gem_values || {};
            if (view === 'text') return terminalText('forge');
            // 2D: video Things get an inline player; images render inline;
            // everything else → bp-scope card.
            var ftType = focusedThing.type || g.sapphire || '';
            var ftPath = (g.citrine && (g.citrine.path || g.citrine.poster_path)) || g.onyx || '';
            var ftMime = (g.ruby && g.ruby.mime) || ((g.turquoise || g.pearl || {}).mime) || '';
            var isImage = ftType === 'image'
                || (typeof ftMime === 'string' && ftMime.indexOf('image/') === 0)
                || /\.(png|jpe?g|gif|webp|avif)$/i.test(ftPath);
            if (isImage) {
                var imgSrc = '/api/things/' + focusedThing.document_id + '/content';
                var iw = g.topaz && g.topaz.width, ih = g.topaz && g.topaz.height;
                var iar = (iw && ih) ? 'aspect-ratio:' + iw + '/' + ih + ';' : '';
                var ititle = escapeHtml(focusedThing.display_title || g.onyx || 'image');
                return '<div class="rb2-image-view">' +
                    '<div class="rb2-mylar-head"><span class="rb2-mylar-title">' + ititle + '</span></div>' +
                    '<img alt="' + ititle + '" loading="lazy" ' +
                        'style="' + iar + 'width:100%;max-height:100%;object-fit:contain;background:var(--swatch-grey-0, #000);border-radius: var(--radius-md, 6px)" ' +
                        'src="' + escapeHtml(imgSrc) + '">' +
                '</div>';
            }
            if (ftType === 'video') {
                var vidSrc = '/video/' + focusedThing.document_id;
                var vw = g.topaz && g.topaz.width;
                var vh = g.topaz && g.topaz.height;
                var arAttr = (vw && vh) ? ' style="aspect-ratio:' + vw + '/' + vh + ';width:100%;background:var(--swatch-grey-0, #000);border-radius: var(--radius-md, 6px)"'
                                        : ' style="aspect-ratio:16/9;width:100%;background:var(--swatch-grey-0, #000);border-radius: var(--radius-md, 6px)"';
                var vtitle = escapeHtml(focusedThing.display_title || g.onyx || 'video');
                return '<div class="rb2-video-player">' +
                    '<div class="rb2-mylar-head"><span class="rb2-mylar-title">' + vtitle + '</span></div>' +
                    '<video controls autoplay' + arAttr + ' src="' + escapeHtml(vidSrc) + '"></video>' +
                '</div>';
            }
            // Relational Things (reposts/likes/follows) carry no content of
            // their own — resolve to the SOURCE post (or a bsky.app link) so the
            // pane shows the post, not a dump of raw DIDs/CIDs.
            var relRuby = g.ruby || {}, relDia = g.diamond || {};
            var isRel = /repost|like|follow/.test(ftType) || relRuby.subject_uri || relDia.target;
            if (isRel && window.__bpRenderGaze) {
                var gazeHtml = window.__bpRenderGaze(focusedThing);
                // If the source post wasn't ingested locally, fetch it live from
                // Bluesky's public AppView (CORS-open) and fill in the real content
                // — author, text, images — instead of leaving just a DID/link.
                var subjUri = relRuby.subject_uri;
                if (subjUri) {
                    var rtid = 'rb2-rt-' + String(focusedThing.document_id || Math.random()).replace(/[^a-z0-9]/gi, '');
                    gazeHtml += '<div class="rb2-rt-source" id="' + rtid + '">loading source…</div>';
                    setTimeout(function () { hydrateAtUri(subjUri, rtid); }, 0);
                }
                return '<div class="bp-scope rb2-forge-thing-wrap">' + gazeHtml + '</div>';
            }
            // A gem data-point was clicked on the feed card — open the
            // GEMS palette (focused on that slot) instead of the Thing view.
            // (Normally already handled in terminalText before we get here;
            // kept for direct forge-2D entry.)
            if (focusedGemsWant) {
                if (window.__bp2dSetTab) window.__bp2dSetTab('gems');
                return renderGemsPalette(focusedThing, focusedGemsWant);
            }
            if (window.__bpRenderForge2D) {
                return '<div class="bp-scope rb2-forge-thing-wrap">' +
                    window.__bpRenderForge2D(focusedThing) +
                '</div>';
            }
            // Self-sufficient Thing card (world pages don't load
            // being-profile): the Thing's feed-box equivalent, just showing
            // more — full markdown body via the shared renderer, type, day.
            var title = escapeHtml(focusedThing.display_title || g.morganite || g.onyx || 'untitled');
            var type  = escapeHtml(g.sapphire || focusedThing.type || '—');
            var tBody = focusedThing.body || ((g.turquoise || g.pearl || {}).body) ||
                (typeof (g.turquoise || g.pearl) === 'string' ? (g.turquoise || g.pearl) : '') || '';
            var tHtml = (window.ThingFeedShared && window.ThingFeedShared.mdToHtml)
                ? window.ThingFeedShared.mdToHtml(tBody)
                : escapeHtml(tBody).replace(/\n/g, '<br>');
            var tDay = (g.emerald && (g.emerald['sacred-day'] != null)) ? 'Day ' + String(g.emerald['sacred-day']).padStart(5, '0') : '';
            var tUuid = focusedThing.document_id ? String(focusedThing.document_id).slice(0, 8) : '';
            return '<div class="bp-scope rb2-forge-thing-wrap"><div class="rb2-thing-card">' +
                '<div class="rb2-thing-head">' +
                    '<span class="rb2-thing-type">' + type + '</span>' +
                    (tUuid ? '<span class="rb2-thing-uuid">' + tUuid + '</span>' : '') +
                    (tDay ? '<span class="rb2-thing-day">' + tDay + '</span>' : '') +
                '</div>' +
                '<div class="rb2-thing-title">' + title + '</div>' +
                (tHtml ? '<div class="bp-scroll-html rb2-thing-body">' + tHtml + '</div>' : '') +
            '</div></div>';
        }

        // Grimoire — text view → terminal fallback; 2D → placeholder.
        // Hexcube — text → terminal; 2D → 3×3 balanced-ternary nav grid.
        if (subject === 'hexcube' && view === '2d') return buildHexcube2D();
        if (view === 'text') return terminalText(subject);
        return placeholder(subject, view);
    }

    // The GEM's Mylar — every gem slot flat, the clicked slot lit. Self-
    // sufficient (works on world pages without being-profile loaded).
    function renderGemsPalette(t, gemsWant) {
        var g = (t && t.gem_values) || {};
        var gRows = '';
        Object.keys(g).forEach(function (slot) {
            var v = g[slot];
            var hit = (slot === gemsWant) ? ' rb2-gem-hit' : '';
            if (v && typeof v === 'object' && !Array.isArray(v)) {
                Object.keys(v).forEach(function (sub) {
                    gRows += '<div class="rb2-gem-row' + hit + '"><span class="rb2-gem-k">' + escapeHtml(slot + '.' + sub) + '</span><span class="rb2-gem-v">' + escapeHtml(typeof v[sub] === 'object' ? JSON.stringify(v[sub]) : String(v[sub]).slice(0, 200)) + '</span></div>';
                });
            } else {
                gRows += '<div class="rb2-gem-row' + hit + '"><span class="rb2-gem-k">' + escapeHtml(slot) + '</span><span class="rb2-gem-v">' + escapeHtml(String(v).slice(0, 200)) + '</span></div>';
            }
        });
        gRows += '<div class="rb2-gem-row' + (gemsWant === 'diamond' && !g.diamond ? ' rb2-gem-hit' : '') + '"><span class="rb2-gem-k">diamond.uuid</span><span class="rb2-gem-v">' + escapeHtml(t.document_id || '') + '</span></div>';
        return '<div class="bp-scope rb2-forge-thing-wrap"><div class="rb2-thing-card">' +
            '<div class="rb2-thing-head"><span class="rb2-thing-type">gems</span>' +
            '<span class="rb2-thing-uuid">' + escapeHtml((t.document_id || '').slice(0, 8)) + '</span></div>' +
            '<div class="rb2-gems">' + gRows + '</div>' +
        '</div></div>';
    }

    function kickFocusedThingFetch() {
        if (focusedThing || focusedThingFetching) return;
        focusedThingFetching = true;
        fetch('/api/things/list?limit=1')
            .then(function (r) { return r.ok ? r.json() : null; })
            .then(function (j) {
                focusedThingFetching = false;
                var t = j && (j.things && j.things[0]);
                if (!t) return;
                focusedThing = t;
                // Re-render if a focused-thing-dependent subject is active.
                var rb = document.getElementById('rb2');
                if (rb && rb.classList.contains('has-mylar') &&
                    (currentSubject === 'forge' || currentSubject === 'slab')) {
                    var pane = rb.querySelector('.rb2-pane-mylar');
                    renderMylarPane(pane, currentSubject, currentView);
                }
            })
            .catch(function () { focusedThingFetching = false; });
    }

    // Per-key content swap for morganite-only glyph cycling. Skips the
    // mod row (last row) — only the 4×9 main grid rotates.
    // Center of the 4×9 main grid — the charge key (row 2, col 4). The
    // ripple radiates from here when a layer is swapped.
    var KEY_CENTER_R = 1, KEY_CENTER_C = 4;

    // ── Mesh retint — the knobs reach the meshes ────────────────────────
    // Materials tagged with userData.hxAnchor adopt their anchor's hue +
    // saturation over their OWN lightness — the grey ramp keeps its depth,
    // hue arrives the moment a knob turns.
    // ROOT CAUSE (Day 398, 4th visit): getComputedStyle PRESERVES oklch()
    // in computed color values, and THREE r128 predates oklch — Color
    // parsed it to black (sat 0), so the retint math correctly painted
    // nothing. The canvas rasterizer is the one translator that must
    // resolve ANY css color to real sRGB pixels — read those.
    var _cprobeCtx = null;
    function cssProbe(css) {
        try {
            if (!_cprobeCtx) {
                var cv = document.createElement('canvas');
                cv.width = cv.height = 1;
                _cprobeCtx = cv.getContext('2d', { willReadFrequently: true });
            }
            _cprobeCtx.fillStyle = '#000';   // a literal on purpose: the probe's own reset
            _cprobeCtx.fillRect(0, 0, 1, 1);
            _cprobeCtx.fillStyle = css;
            _cprobeCtx.fillRect(0, 0, 1, 1);
            var d = _cprobeCtx.getImageData(0, 0, 1, 1).data;
            return 'rgb(' + d[0] + ',' + d[1] + ',' + d[2] + ')';
        } catch (e) { return css; }
    }
    function retintScenes() {
        // HXColor is chip-local — guarding on window.HXColor made this a
        // permanent no-op (the reason knobs never reached the meshes).
        if (!window.THREE || typeof HXColor === 'undefined' || !HXColor) return;
        var map = {};
        var rootCS = getComputedStyle(document.documentElement);
        HXColor.ANCHORS.forEach(function (a) {
            // Read the LIVE CSS variable first — the exact value the knobs
            // set and the 2D page shows; family machinery only as fallback.
            var v = rootCS.getPropertyValue('--swatch-' + a.replace(/\./g, '-')).trim();
            var css = v || HXColor.currentCss(a);
            if (css) { try { map[a] = new THREE.Color(cssProbe(css)); } catch (e) {} }
        });
        function walk(scene) {
            if (!scene) return;
            scene.traverse(function (o) {
                if (!o.isMesh) return;
                (Array.isArray(o.material) ? o.material : [o.material]).forEach(function (m) {
                    if (!m || !m.userData || !m.userData.hxAnchor) return;
                    var ac = map[m.userData.hxAnchor];
                    if (!ac) return;
                    var ah = { h: 0, s: 0, l: 0 }; ac.getHSL(ah);
                    var cur = { h: 0, s: 0, l: 0 }; m.color.getHSL(cur);
                    // Hue can't show on near-white/near-black — when the
                    // anchor actually carries color, pull lightness into the
                    // visible band (greys keep their exact ramp).
                    var lc = cur.l;
                    if (ah.s > 0.05) lc = Math.min(0.82, Math.max(0.2, lc));
                    m.color.setHSL(ah.h, ah.s, lc);
                    if (m.emissive) {
                        var eh = { h: 0, s: 0, l: 0 }; m.emissive.getHSL(eh);
                        var le = eh.l;
                        // Don't wake a dark emissive — only shift ones that glow.
                        if (ah.s > 0.05 && eh.l > 0.05) le = Math.min(0.82, Math.max(0.2, le));
                        m.emissive.setHSL(ah.h, ah.s, le);
                    }
                });
            });
        }
        walk(threedState && threedState.scene);
        walk(worldTotem && worldTotem.scene);
    }
    document.addEventListener('hx-color-changed', retintScenes);

    // ── Scene layer actions — CAMERA drives the live mylar 3D scene ────
    function sceneOrbit(dTheta, dPhi, zoomK) {
        if (!threedState || !threedState.camera || !threedState.controls) return;
        var cam = threedState.camera, c = threedState.controls;
        var off = new THREE.Vector3().subVectors(cam.position, c.target);
        var sph = new THREE.Spherical().setFromVector3(off);
        sph.theta += dTheta;
        sph.phi = Math.max(0.03, Math.min(Math.PI - 0.03, sph.phi + dPhi));
        if (c.maxPolarAngle < 0.1) sph.phi = Math.min(sph.phi, c.maxPolarAngle || 0.02);
        if (zoomK) sph.radius = Math.max(0.6, Math.min(30, sph.radius * zoomK));
        off.setFromSpherical(sph);
        cam.position.copy(c.target).add(off);
        c.update();
    }
    // Fluid: every camera press eases over ~16 frames instead of jumping.
    function tweenOrbit(dTheta, dPhi, zoomK) {
        var n = 16, i = 0, zk = zoomK ? Math.pow(zoomK, 1 / n) : 0;
        (function step() {
            if (i++ >= n) return;
            // easeOut — front-load the motion, settle gently
            var w = (n - i + 1) * 2 / (n + 1);
            sceneOrbit((dTheta || 0) * w / n, (dPhi || 0) * w / n, zk || 0);
            requestAnimationFrame(step);
        })();
    }
    // Ease the totem's flat blend toward a stance (0 orbit · 1 top-down).
    function totemStance(target) {
        if (!worldTotem) return;
        var n = 20, i = 0, from = worldTotem.flat || 0;
        (function step() {
            if (i++ >= n || !worldTotem) return;
            var t = i / n;
            t = 1 - Math.pow(1 - t, 3);
            worldTotem.flat = from + (target - from) * t;
            requestAnimationFrame(step);
        })();
    }
    function totemTween(dy, dx, zoomK) {
        if (!worldTotem || !worldTotem.eul) return;
        var n = 16, i = 0;
        (function step() {
            if (i++ >= n || !worldTotem) return;
            worldTotem.eul.y += (dy || 0) / n;
            worldTotem.eul.x = Math.max(-1.2, Math.min(1.2, worldTotem.eul.x + (dx || 0) / n));
            if (zoomK && worldTotem.dolly) worldTotem.dolly(Math.pow(zoomK, 1 / n));
            requestAnimationFrame(step);
        })();
    }
    function sceneCameraKey(wr, wc) {
        // Inside the dice world the camera wand moves ITS camera.
        if (diceWorldOpen) {
            if (wr === 0) { if (wc === 0) diceOrbit(-0.5, 0); else if (wc === 1) diceOrbit(0, -0.25); else diceOrbit(0.5, 0); }
            else if (wr === 1) { if (wc === 0) diceOrbit(0, 0, 1.25); else if (wc === 2) diceOrbit(0, 0, 1 / 1.25); else diceCamReset(); }
            else if (wc === 1) diceOrbit(0, 0.25);
            return;
        }
        // Only the keys showing? Then the keys drive the WORLD — fullscreen
        // totem takes the wand whenever it's up.
        if (worldTotem) {
            if (wr === 0) {
                if (wc === 0) totemTween(-0.5, 0);
                else if (wc === 1) totemTween(0, -0.3);
                else totemTween(0.5, 0);
            } else if (wr === 1) {
                if (wc === 0) totemTween(0, 0, 1.22);
                else if (wc === 2) totemTween(0, 0, 1 / 1.22);
                else if (worldTotem.resetCam) worldTotem.resetCam();
            } else {
                if (wc === 1) totemTween(0, 0.3);   // tilt down — corners are free
            }
            return;
        }
        if (!threedState) return;
        if (wr === 0) {
            if (wc === 0) tweenOrbit(-0.45, 0);
            else if (wc === 1) tweenOrbit(0, -0.26);
            else tweenOrbit(0.45, 0);
        } else if (wr === 1) {
            if (wc === 0) tweenOrbit(0, 0, 1.22);
            else if (wc === 2) tweenOrbit(0, 0, 1 / 1.22);
            else {
                var flat = !!threedState.lensFlat;
                if (threedState.controls && threedState.camera) {
                    threedState.controls.target.set(0, flat ? 0.15 : 0.5, 0);
                    threedState.camera.position.set(0, flat ? 3.95 : 1.1, flat ? 0.001 : 3.2);
                    threedState.controls.update();
                }
            }
        } else {
            if (wc === 1) tweenOrbit(0, 0.26);   // tilt down — stance moved to WORLD
        }
    }
    // Switch the Mylar lens — shared by the PILL wand and anything else
    // that selects views by key. Respects each subject's available lenses.
    function sceneSetView(v) {
        // A lens key with the Mylar closed opens it first (Day 00562).
        if (current !== 'mylar' && current !== 'mylar_input' && current !== 'mylar_solo') transitionTo('mylar');
        var pane = document.querySelector('#rb2 .rb2-pane-mylar');
        if (viewsFor(currentSubject).indexOf(v) < 0) return;
        focusedGemsWant = null;   // manual lens pick — no slot highlight
        currentView = v;
        if (pane) renderMylarPane(pane, currentSubject, v);
        updateRb2Bar();
    }
    // PILL wand — the view pill as keys.
    //   row 0: DNA | Gems | Card    row 1: 2D | Code | 3D    row 2: — | Dice world | —
    function scenePillKey(wr, wc) {
        if (wr === 2) return;
        if (wr === 0) {
            if (wc === 0) sceneSetView('text');
            else if (wc === 1) sceneSetView('gems');
            else sceneSetView('card');
        } else if (wr === 1) {
            if (wc === 0) { sceneSetView('2d'); if (worldTotem) totemStance(1); }
            else if (wc === 1) sceneSetView('text');
            else { sceneSetView('3d'); if (worldTotem) totemStance(0); }
        }
    }
    // WORLD wand — pure verbs.
    //   row 0: prev | refresh | next    row 1: — | FS | —
    //   row 2: enter | roll | smash
    function sceneWorldKey(wr, wc) {
        var pane = document.querySelector('#rb2 .rb2-pane-mylar');
        if (wr === 2) return worldVerb(wc === 0 ? 'enter' : wc === 1 ? 'roll' : 'smash');
        if (diceWorldOpen) {
            // ◀ back up a level · ◉ home · ▶ through the landed door · fs leaves the dice world
            if (wr === 0) {
                if (wc === 0) diceKey('KeyE');
                else if (wc === 1) { if (window.DC && window.DC.enterHomePhase) window.DC.enterHomePhase(); }
                else worldVerb('enter');
            } else if (wr === 1 && wc === 1) exitDiceWorld();
            return;
        }
        if (wr === 0) {
            if (wc === 1) { if (pane) renderMylarPane(pane, currentSubject, currentView); return; }
            var idx = MYLAR_SUBJECTS.indexOf(currentSubject);
            var nsub = MYLAR_SUBJECTS[(idx + (wc === 2 ? 1 : MYLAR_SUBJECTS.length - 1)) % MYLAR_SUBJECTS.length];
            var keepView = currentView;   // walking subjects keeps the lens
            setSubject(nsub);
            currentView = keepView;
            updateRb2Bar();
            if (pane) renderMylarPane(pane, nsub, keepView);
        } else if (wr === 1) {
            if (wc === 1) {
                var fsb = document.querySelector('.rb2-dot-fs');
                if (fsb) fsb.click();
            }
        } else {
            worldVerb(wc === 0 ? 'enter' : wc === 1 ? 'roll' : 'smash');
        }
    }

    // Key text vs painted background — pick dark/light ink by the actual
    // luminance of whatever the key now wears, so labels stay legible on
    // super-light and super-dark tints alike.
    function contrastText(css) {
        if (!css) return '';
        var rgb = cssProbe(css);
        var mm = String(rgb).match(/(\d+)[,\s]+(\d+)[,\s]+(\d+)/);
        if (!mm) return '';
        var lum = 0.2126 * (+mm[1]) + 0.7152 * (+mm[2]) + 0.0722 * (+mm[3]);
        return lum > 140 ? '#151515' : '#f2f2f2';
    }

    // Paint the color layer: armed anchor lit, preview keys tinted by the
    // armed family's CURRENT swatches (the keyboard IS the palette), value
    // keys carry the live deltas.
    function paintColorLayer() {
        var rb = document.getElementById('rb2');
        if (!rb) return;
        // Per-wand: paint any column whose face is a color wand — the color
        // set may be pip'd onto a single wand while the rest hold others.
        // Only the targeting wand (colorsel: bg/accent/link/…) and the LCH
        // knob wand (coloradj) wear color — the preview face stays plain.
        var anyColor = false;
        for (var cw = 0; cw < wandLayers.length; cw++) {
            var cn = wandNameAt(cw);
            if (cn === 'colorsel' || cn === 'colorsel2' || cn === 'colorsel3' || cn === 'coloradj' || cn === 'colorchain') { anyColor = true; break; }
        }
        if (!anyColor) return;
        var rows = rb.querySelectorAll('.rb2-pane-morganite .rb2-row');
        var fams = HXColor.families();
        var fam = (fams && colorSel && fams[colorSel]) || [];
        var d = HXColor.delta(colorSel || '');
        for (var r = 0; r < 3; r++) {
            if (!rows[r]) continue;
            var keys = rows[r].querySelectorAll('.rb2-key:not(.mod)');
            for (var c = 0; c < keys.length; c++) {
                var wand = Math.floor(c / 3), wc = c % 3, wr = r;
                var el = keys[c];
                var wn = wandNameAt(wand);
                if (wn === 'colorchain') {
                    var ck = el.querySelector('[data-ca]'), ca = ck ? ck.getAttribute('data-ca') : null;
                    var whole = colorSel && colorSel.indexOf('pal:') === 0;
                    var on = ca && ((ca === 'sw:' + colorSel) || (whole && ca.indexOf('sw:') === 0) || colorChain.path().indexOf(ca) >= 0);
                    el.style.outline = on ? (ca.indexOf('sw:') === 0 ? '2px solid #e1e1e1' : '1px solid #e1e1e1') : '';
                    el.style.outlineOffset = on ? '-2px' : '';
                    continue;
                }
                if (wn !== 'colorsel' && wn !== 'colorsel2' && wn !== 'colorsel3' && wn !== 'coloradj') continue;
                if (wn === 'colorsel' || wn === 'colorsel2' || wn === 'colorsel3') {
                    var ai = (wn === 'colorsel3' ? 18 : wn === 'colorsel2' ? 9 : 0) + wr * 3 + wc;
                    var an = HXColor.ANCHORS[ai] || null;
                    el.style.outline = (an && an === colorSel) ? '2px solid #e1e1e1' : '';
                    var csA = an ? (HXColor.currentCss(an) || '') : '';
                    el.style.background = csA;
                    el.style.color = contrastText(csA);
                } else if (wn === 'colorpreview') {
                    var fi = wr * 3 + wc;
                    var sw = fam[fi];
                    el.style.background = sw ? HXColor.currentCss(sw.name) : '';
                    el.title = sw ? sw.name : '';
                } else {
                    // Each knob key WEARS the color it would produce —
                    // press-to-become, same language as the preview wand.
                    var chn2 = ['L', 'C', 'H'][wr];
                    var dir2 = wc === 0 ? -1 : (wc === 2 ? 1 : 0);
                    var csC = HXColor.wouldBe(colorSel, chn2, dir2) || '';
                    el.style.background = csC;
                    el.style.color = contrastText(csC);
                    var vEl = el.querySelector('[data-cv]');
                    if (vEl) {
                        var ch = vEl.getAttribute('data-cv');
                        vEl.textContent = ch === 'L' ? (d.dL > 0 ? '+' : '') + (d.dL || 0)
                            : ch === 'C' ? (d.dC > 0 ? '+' : '') + (d.dC || 0)
                            : (d.dH > 0 ? '+' : '') + (d.dH || 0) + '\u00b0';
                    }
                }
            }
        }
    }

    // One cell's label for (layer, wand, key-col, row) — works for any wand
    // count: wands past the composed three repeat the arrangement (mod 3).
    // fr = face row (0..2) — the board is pure 3×3 wands, no number row.
    function wandCellLabel(layerName, wandIdx, k, fr) {
        var fname = wandFaceName(layerName, wandIdx);
        var face = fname ? WANDS[fname] : null;
        if (face) return face[fr * 3 + k] || '';
        var layer = LAYERS[layerName] || LAYERS.keyboard;
        return layer[(fr + 1) * 9 + wandFacePos(wandIdx) * 3 + k] || '';
    }

    function applyLayer(name, animate) {
        var rb = document.getElementById('rb2');
        if (!rb) return;
        // Whole-board layer swap re-bases every wand — keeps per-wand
        // dispatch (wandNameAt) truthful after global layer changes.
        for (var wi = 0; wi < wandLayers.length; wi++) wandLayers[wi] = name;
        var rows = rb.querySelectorAll('.rb2-pane-morganite .rb2-row');
        var cells = [];
        for (var r = 0; r < 3 && r < rows.length; r++) {
            var rowCells = rows[r].querySelectorAll('.rb2-key');
            for (var c = 0; c < rowCells.length; c++) {
                rowCells[c].innerHTML = wandCellLabel(name, Math.floor(c / 3), c % 3, r);
                rowCells[c].style.background = '';
                rowCells[c].style.outline = '';
                rowCells[c].style.color = '';
                rowCells[c].removeAttribute('title');
                cells.push({ el: rowCells[c], r: r, c: c });
            }
        }
        // Hide the modifier row (ctrl/opt/cmd/…) for non-keyboard layers.
        var modRow = rows[rows.length - 1];
        if (modRow) modRow.style.display = (name === 'keyboard') ? '' : 'none';
        if (name === 'color') setTimeout(paintColorLayer, 0);

        // Organic ripple — each key blooms back in, delayed by its distance
        // from the center key. The swap reads as a wave spreading outward.
        if (animate && window.anime) {
            var els = cells.map(function (k) { return k.el; });
            anime.remove(els);
            cells.forEach(function (k) {
                var dx = k.c - KEY_CENTER_C, dy = k.r - KEY_CENTER_R;
                var dist = Math.sqrt(dx * dx + dy * dy);
                k.el.style.opacity = '0';
                k.el.style.transform = 'scale(0.5)';
                anime({
                    targets: k.el,
                    opacity: [0, 1],
                    scale: [0.5, 1],
                    delay: dist * 42,
                    duration: 300,
                    easing: 'easeOutBack'
                });
            });
        } else {
            // Settle — clear any leftover inline ripple styles.
            if (window.anime) anime.remove(cells.map(function (k) { return k.el; }));
            cells.forEach(function (k) { k.el.style.opacity = ''; k.el.style.transform = ''; });
        }
        document.dispatchEvent(new CustomEvent('rb2-layer-changed'));
    }

    // Apply a layer to only one wand column (0=left, 1=center, 2=right)
    // LAYERS is flat: index = r*9 + c, where c = wandIdx*3 + keyInWand
    function applyWandLayer(wandIdx, layerName) {
        var rb = document.getElementById('rb2');
        if (!rb) return;
        var rows = rb.querySelectorAll('.rb2-pane-morganite .rb2-row');
        var cells = [];
        for (var r = 0; r < 3 && r < rows.length; r++) {
            var wands = rows[r].querySelectorAll('.rb2-wand');
            var wand = wands[wandIdx];
            if (!wand) continue;
            var keys = wand.querySelectorAll('.rb2-key');
            for (var k = 0; k < keys.length; k++) {
                keys[k].innerHTML = wandCellLabel(layerName, wandIdx, k, r);
                // Clear any color-layer inline paint so tints never bleed
                // onto the face that replaces it.
                keys[k].style.background = '';
                keys[k].style.outline = '';
                keys[k].style.color = '';
                keys[k].removeAttribute('title');
                cells.push({ el: keys[k], c: k });
            }
        }
        if (window.anime) {
            cells.forEach(function(k) {
                anime.remove(k.el);
                k.el.style.opacity = '0';
                k.el.style.transform = 'scale(0.5)';
                anime({ targets: k.el, opacity: [0, 1], scale: [0.5, 1],
                    delay: k.c * 42, duration: 300, easing: 'easeOutBack' });
            });
        } else {
            cells.forEach(function(k) { k.el.style.opacity = ''; k.el.style.transform = ''; });
        }
    }

    // Wand ↔ Cosmostack color sync. Each wand inherits the puck core
    // of its kin division (PUCK_DEFS via the SUBJECT_WAND kinship):
    // grimoire→move, forge→charge, hexcube→coords, slab→transport,
    // subuglass→subu. Spectraglyph reads as the SubuGlass rim; the
    // symbol wands borrow their nearest kin.
    var WAND_COLORS = {
        move:         swatch('089_30-0_107-098_3'),  // Grimoire core
        charge:       swatch('067_82-0_212-033_2'),  // Forge core
        coords:       swatch('061_84-0_205-269_0'),  // HexCube core
        transport:    swatch('068_88-0_078-270_0'),  // Slab core
        spectraglyph: swatch('072_92-0_104-214_7'),  // SubuGlass rim (portal lens)
        subu:         swatch('080_43-0_146-219_5'),  // SubuGlass core
        sym_portal:   swatch('rb-fire'),  // Portal citrine
        sym_astro:    swatch('080_43-0_146-219_5'),  // SubuGlass kin — planet symbols
        sym_text:     swatch('089_30-0_107-098_3')   // Grimoire kin — typography
    };
    // Which wand occupies each column of a composed layer — keeps the
    // column tint honest about WHAT is on the keys, not just which layer.
    var LAYER_WAND_MAP = {
        wands:   ['move', 'elemental', 'coords'],
        daw:     ['transport', 'spectraglyph', 'transport'],
        symbols: ['sym_portal', 'sym_astro', 'sym_text'],
        subu:    ['transport', 'subu', 'transport'],
        color:   ['colorchain', 'coloradj', 'colorpreview'],
        // Pill leads so 2 wands (mobile) = pill | world; camera arrives third.
        scene:   ['pill', 'camera', 'world3d']
    };

    // Morganite Switcher icon — a coord-style 2-triangle pair tinted
    // by layer so the icon reads as "which layer is on the keys".
    var LAYER_COLORS = {
        wands:     swatch('rb-fire'),  // citrine — canonical default (mixed)
        coords:    swatch('076_65-0_139-091_1'),  // gold — pure coords
        daw:       swatch('page-accent'),  // accent orange — transport + spectraglyph
        subu:      swatch('rb-emerald'),  // emerald — transport + subu controls
        cycles:    swatch('rb-emerald'),  // emerald — Subu cycle planets
        keyboard:  swatch('grey-9'),  // light grey — was grey-2 ("ink"), which since the monochrome reset is the board's own black: the keys set's LEDs vanished (Day 00561)
        elemental: swatch('073_53-0_141-144_0'),  // green — elemental glyphs
        arrows:    swatch('078_11-0_092-219_2'),  // sky — nav arrows
        binary:    swatch('062_11-0_188-316_0'),  // amethyst — binary count
        color:     swatch('page-accent'), // color knobs — wears the accent it tunes
        scene:     swatch('072_92-0_104-214_7')    // camera/world — scene-glass blue
    };
    function morganiteIcon(layer) {
        var color = LAYER_COLORS[layer] || swatch('rb-fire');
        return '<svg viewBox="0 0 24 16" aria-hidden="true">' +
            '<polygon points="2,12 11,12 6.5,4" fill="' + color + '"/>' +
            '<polygon points="13,4 22,4 17.5,12" fill="' + color + '"/>' +
        '</svg>';
    }
    function advanceLayer() {
        var idx = LAYER_ORDER.indexOf(currentLayer);
        var next = LAYER_ORDER[(idx + 1) % LAYER_ORDER.length];
        var prev = currentLayer;
        currentLayer = next;
        applyLayer(currentLayer, true);
        var btn = document.getElementById('rb2-morganite-toggle');
        if (btn) btn.innerHTML = morganiteIcon(currentLayer);
        logEvent('layer · ' + prev + ' → ' + currentLayer);
    }

    var glyphCycleTimer = null;
    var glyphCycleIndex = 0;
    function startGlyphCycle() {
        stopGlyphCycle();
        glyphCycleIndex = 0;
        applyLayer(LAYER_ORDER[0]);
        glyphCycleTimer = setInterval(function () {
            glyphCycleIndex = (glyphCycleIndex + 1) % LAYER_ORDER.length;
            var pane = document.querySelector('#rb2 .rb2-pane-morganite');
            if (!pane) { stopGlyphCycle(); return; }
            // Organic swap — keys bloom out from the center key.
            applyLayer(LAYER_ORDER[glyphCycleIndex], true);
        }, 2800);
    }
    function stopGlyphCycle() {
        if (glyphCycleTimer) { clearInterval(glyphCycleTimer); glyphCycleTimer = null; }
        applyLayer(currentLayer);
    }

    // Placeholder typewriter — types each message char-by-char, holds,
    // fades, rotates. Only runs while expanded AND the composer is empty.
    var PLACEHOLDERS = [
        'Write some glyphs...',
        'Try /help for commands',
        'Click runes or type directly',
        'Enter sends, Esc cancels',
        '/login to authenticate'
    ];
    var phTimer = null;
    var phIndex = 0;
    function typewriter(msg, i) {
        var c = document.querySelector('#rb2 .rb2-composer');
        if (!c || c.textContent || current !== 'expanded') return;
        if (i <= msg.length) {
            c.setAttribute('data-placeholder', msg.substring(0, i));
            phTimer = setTimeout(function () { typewriter(msg, i + 1); }, 35);
        } else {
            phTimer = setTimeout(function () {
                c.classList.add('placeholder-fade');
                phTimer = setTimeout(function () {
                    phIndex = (phIndex + 1) % PLACEHOLDERS.length;
                    c.setAttribute('data-placeholder', '');
                    c.classList.remove('placeholder-fade');
                    phTimer = setTimeout(function () { typewriter(PLACEHOLDERS[phIndex], 0); }, 120);
                }, 400);
            }, 2800);
        }
    }
    function startPlaceholder() {
        stopPlaceholder();
        var c = document.querySelector('#rb2 .rb2-composer');
        if (!c || current !== 'expanded') return;
        typewriter(PLACEHOLDERS[phIndex], 0);
    }
    function stopPlaceholder() {
        if (phTimer) { clearTimeout(phTimer); phTimer = null; }
        var c = document.querySelector('#rb2 .rb2-composer');
        if (c) {
            c.classList.remove('placeholder-fade');
            c.setAttribute('data-placeholder', 'input');
        }
    }

    function transitionTo(name) {
        var s = STATES[name];
        if (!s) return;
        var prev = current;
        current = name;
        lastTransitionAt = Date.now();
        var rb = document.getElementById('rb2');
        var body = document.getElementById('rb2-body');
        if (!rb || !body) return;
        // Refurl — leaving the mylar states returns the board to its
        // natural width.
        if (name !== 'mylar' && name !== 'mylar_solo') {
            rb.style.removeProperty('--rb2-w');
            // Re-base key/wand geometry to the natural width too.
            if (rb2ApplyWidth) rb2ApplyWidth(RB2_WIDTH);
        }

        var morganite = rb.querySelector('.rb2-pane-morganite');
        var composer = rb.querySelector('.rb2-composer');

        rb.classList.toggle('expanded', s.expanded);
        rb.classList.toggle('has-mylar', !!s.mylar);
        rb.classList.toggle('has-input', !!s.input);
        rb.classList.toggle('morganite', name === 'morganite');
        updateRb2Bar();
        // Stamp the correct resting label: 'RUNEBOARD' when compressed (nothing selected),
        // current subject when in any expanded state.
        (function() {
            if (barFx && barFx.settle) { barFx.settle(); return; }
            var lbl = document.getElementById('rb2-bar-label');
            if (!lbl) return;
            var light = document.documentElement.classList.contains('bp-palette-light');
            var lt = name === 'compressed' ? 'RUNEBOARD' : currentSubject.toUpperCase();
            var lc = name === 'compressed' ? (light ? '#555' : '#666') : (light ? swatch('grey-2') : swatch('terminal-cursor'));
            var h = '';
            for (var i = 0; i < lt.length; i++) h += '<span style="color:' + lc + '">' + lt[i] + '</span>';
            lbl.innerHTML = '<span class="rb2-noise-l"></span><span class="rb2-noise-t">' + h + '</span><span class="rb2-noise-r"></span>';
        })();
        animateBarState();
        document.body.classList.toggle('rb2-open', !!s.mylar);
        morganite.style.display = s.showMorganite ? 'flex' : 'none';
        // The composer (#rb2-body) shows whenever the state wants input — that's
        // the input-only `expanded` AND the new mylar+input working state.
        body.style.display = s.input ? 'block' : 'none';
        body.style.opacity = s.input ? '1' : '0';
        // (glyph pill host removed — controls live in Mylar head bar)

        // Populate the Mylar pane when this state shows output.
        if (s.mylar) {
            var mylarPane = rb.querySelector('.rb2-pane-mylar');
            renderMylarPane(mylarPane, currentSubject, currentView);
        }

        // Keep orderIdx aligned with state when transitionTo is called
        // from outside advance() (collapse, toggleStateButton, etc.).
        if (ORDER[orderIdx] !== name) {
            var foundIdx = ORDER.indexOf(name);
            // mylar_solo lives outside the cycle (box-click only) — park
            // it just before mylar so the next advance adds the keyboard.
            if (foundIdx < 0 && name === 'mylar_solo') foundIdx = ORDER.indexOf('mylar') - 1;
            orderIdx = foundIdx >= 0 ? foundIdx : 0;
        }

        // State button: contract-only when collapsing to air, expand-only
        // when opening from air, classic squish-pop between other states.
        var toggleBtn = rb.querySelector('#rb2-toggle');
        if (toggleBtn) {
            anime.remove(toggleBtn);
            var goingToAir   = (name === 'compressed');
            var leavingAir   = (prev === 'compressed' && name !== 'compressed');
            var scaleKeys;
            var swapAt = 35;
            if (goingToAir) {
                // Just contract; never re-expand. The Air glyph appears
                // at the contracted apex and rides the shrink in.
                scaleKeys = [
                    { value: 0.2, duration: 220, easing: 'easeInQuad' },
                    { value: 1,   duration: 180, easing: 'easeOutQuad' }
                ];
                swapAt = 50;
            } else if (leavingAir) {
                // Just expand; start from a contracted point and bloom
                // out to the remembered state's glyph.
                toggleBtn.style.transform = 'scale(0.2)';
                scaleKeys = [
                    { value: 0.2, duration: 1,   easing: 'linear' },
                    { value: 1,   duration: 340, easing: 'easeOutBack' }
                ];
                swapAt = 0;
            } else {
                scaleKeys = [
                    { value: 0.2, duration: 140, easing: 'easeInQuad' },
                    { value: 1,   duration: 240, easing: 'easeOutBack' }
                ];
            }
            anime({
                targets: toggleBtn,
                scale: scaleKeys,
                update: function (a) {
                    if (a.progress >= swapAt && toggleBtn.dataset.iconState !== name) {
                        toggleBtn.dataset.iconState = name;
                        toggleBtn.innerHTML = iconForState(name);
                    }
                }
            });
        }

        // Morganite auto-cycles the layers; Mylar locks the center wand to
        // the active subject; other states settle to the current layer.
        // Once you've chosen wands (a set, a pip), they stay: no auto-cycle,
        // and Mylar doesn't swap the center wand for the subject's.
        if (name === 'mylar' || name === 'mylar_solo') {
            stopGlyphCycle();
            if (wandsHeld()) applyLayer(currentLayer); else applyMylarWand(true);
        } else if (name === 'morganite' && !window.BEING_NAME && !wandPrefPinned) {
            startGlyphCycle();
        } else {
            stopGlyphCycle();
            applyLayer(currentLayer);
        }

        // Expanded state runs the typewriter placeholder rotation.
        if (name === 'expanded') startPlaceholder();
        else stopPlaceholder();

        // Mobile-friendly: state heights are desktop numbers — never let
        // the board outgrow the viewport (16px top + breathing room).
        var maxH = Math.max(220, window.innerHeight - 32);
        anime({
            targets: '#rb2',
            height: Math.min(s.height, maxH),
            borderRadius: s.radius,
            duration: 480,
            easing: 'easeOutQuart'
        });

        anime({
            targets: '#rb2-body',
            opacity: name === 'compressed' ? 0 : 1,
            duration: 320,
            easing: 'easeOutQuad'
        });

        if (prev !== name) logEvent('state · ' + prev + ' → ' + name);
        console.log('[RuneboardII] ' + prev + ' → ' + name);
    }

    // The State Button is a memory toggle:
    //   in air      → expand to the last non-air state visited
    //   anywhere else → collapse back to air, remember current
    // First press from air (no memory) advances to the next state in
    // ORDER as a sensible default.
    var rememberedState = null;
    function toggleStateButton() {
        if (current === 'compressed') {
            var target = rememberedState;
            if (!target || target === 'compressed') {
                var idx = ORDER.indexOf(current);
                target = ORDER[(idx + 1) % ORDER.length];
            }
            transitionTo(target);
        } else {
            rememberedState = current;
            transitionTo('compressed');
        }
    }

    // Advance — walks ORDER until landing in Mylar, then cycles the
    // Mylar variants in place. After the last variant, the next press
    // wraps to Air (compressed). orderIdx is canonical because the
    // mylar variant cycle happens *inside* the same orderIdx slot.
    function advance() {
        // Mode Switcher now only walks main ORDER. Subject cycling lives
        // on the dedicated Mylar Switcher button.
        orderIdx = (orderIdx + 1) % ORDER.length;
        transitionTo(ORDER[orderIdx]);
    }

    function collapse() {
        transitionTo('compressed');
    }

    return {
        mount: mount,
        transitionTo: transitionTo,
        advance: advance,
        collapse: collapse,
        get state() { return current; }
    };

})();

if (document.readyState === 'loading') {
    document.addEventListener('DOMContentLoaded', RuneboardII.mount);
} else {
    RuneboardII.mount();
}

// Stubs for terminal-client.js which expects the old runeboard.js API
window.WAND_GLYPHS = window.WAND_GLYPHS || {
    'Numpad8': '▲', '8': '▲', 'Numpad4': '○', '4': '○',
    'Numpad5': '△', '5': '△', 'Numpad6': '●', '6': '●',
    'Numpad1': '!', '1': '!', 'Numpad2': '▼', '2': '▼', 'Numpad3': '/', '3': '/'
};
window.renderRunes = window.renderRunes || function() {};

console.log('[RuneboardII] runeboard_II.js loaded');
```
