---
Name: "cycle-daw"
Kind: "chip"
Mark:
  type: "vanilla_js"
  category: "general"
  is_active: true
  content_type: "application/javascript"
Data:
  load_order: 201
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

# cycle-daw

Floppy extracted from hexlet's live chip (a0fd6320-24d8-482b-a777-5279500b4a0b) on 2026-12-02 -- the exact body
hexlet serves at `/init/chips/cycle-daw.js`. Source title: init-cycle-daw

```javascript
/* init-cycle-daw — Planetary Cycle Timeline (SubuGlass-reactive)
 * Injects planet lanes into .bp-timeline and re-injects on every SubuGlass
 * reload (zoom/shift/now) by observing the parent for .bp-timeline replacement.
 * Reads the exact window from .bp-tl-tick marks so lanes share the same axis.
 * Moves .bp-tl-ruler above all tracks so rows flow contiguously.
 */
(function () {
  'use strict';

  var CHIP_ID = 'cycle-daw';

  // Self-contained swatch resolver — uses window.swatch if present, else reads the
  // server-emitted --swatch-<name> :root var directly. No load-order dependency.
  var swatch = window.swatch || function (n) {
    return getComputedStyle(document.documentElement).getPropertyValue('--swatch-' + n).trim();
  };

  // Planet order: Saturn (foundation / 10K scale) → Moon → Mercury → Venus → Mars → Jupiter
  // Colors are NOT hardcoded — each planet resolves from its cycle.<name> swatch
  // via the server-emitted --swatch-cycle-* var (see window.swatch). Tuning the
  // cycle.* swatch Thing cascades here. (rgba() math needs a real hex, so we read
  // the resolved var in JS rather than using var() in CSS.)
  var PLANETS = [
    { name: 'Saturn',  symbol: '♄' },
    { name: 'Moon',    symbol: '☽' },
    { name: 'Mercury', symbol: '☿' },
    { name: 'Venus',   symbol: '♀' },
    { name: 'Mars',    symbol: '♂' },
    { name: 'Jupiter', symbol: '♃' },
  ];

  function rgba(hex, a) {
    var r = parseInt(hex.slice(1,3),16), g = parseInt(hex.slice(3,5),16), b = parseInt(hex.slice(5,7),16);
    return 'rgba('+r+','+g+','+b+','+a+')';
  }

  // Derive {start, end, width} in journey-days from SubuGlass .bp-tl-tick marks.
  function readWindow(tlEl) {
    var ticks = tlEl.querySelectorAll('.bp-tl-tick');
    if (ticks.length < 2) return null;
    var t0 = ticks[0], t1 = ticks[ticks.length - 1];
    var s0 = t0.querySelector('span'), s1 = t1.querySelector('span');
    if (!s0 || !s1) return null;
    var p0 = parseFloat(t0.style.left) / 100;
    var p1 = parseFloat(t1.style.left) / 100;
    var d0 = parseFloat(s0.textContent) * 1000;
    var d1 = parseFloat(s1.textContent) * 1000;
    if (isNaN(d0) || isNaN(d1) || p1 <= p0) return null;
    var width = (d1 - d0) / (p1 - p0);
    return { start: d0 - p0 * width, end: d0 - p0 * width + width, width: width };
  }

  function buildLanes(tlEl, data) {
    // Guard: don't double-inject
    if (tlEl.querySelector('.' + CHIP_ID + '-lane')) return;

    // Move ruler above all track rows so tracks flow contiguously below it
    var ruler = tlEl.querySelector('.bp-tl-ruler');
    var firstTrack = tlEl.querySelector('.bp-tl-track');
    if (ruler && firstTrack) { tlEl.insertBefore(ruler, firstTrack); ruler.style.zIndex = '1'; }

    var win = readWindow(tlEl);
    if (!win) {
      var today = data.current_day;
      win = { start: today - 2500, end: today + 2500, width: 5000 };
    }

    var byName = {};
    (data.cycles || []).forEach(function (c) { byName[c.name] = c; });

    PLANETS.forEach(function (planet) {
      var c = byName[planet.name];
      if (!c) return;

      // Resolved planet color from the cycle.<name> swatch (--swatch-cycle-*).
      var pc = swatch('cycle-' + planet.name.toLowerCase());

      var track = document.createElement('div');
      track.className = 'bp-tl-track ' + CHIP_ID + '-lane';
      track.id = CHIP_ID + '-' + planet.name.toLowerCase();

      var firstCycle = Math.ceil(win.start / c.period); // extends into Primordial (negative days)
      var lastCycle  = Math.ceil(win.end / c.period);

      for (var i = firstCycle; i <= lastCycle; i++) {
        var cStart = (i - 1) * c.period;
        var cEnd   = i * c.period;
        var isCurrent = (i === c.current_cycle);
        var isPast    = (i < c.current_cycle);

        var visL = Math.max(0, (cStart - win.start) / win.width);
        var visR = Math.min(1, (cEnd   - win.start) / win.width);
        if (visR <= visL) continue;

        var block = document.createElement('div');
        var s = [
          'position:absolute',
          'top:1px', 'bottom:1px',
          'left:'  + (visL * 100).toFixed(3) + '%',
          'width:' + ((visR - visL) * 100).toFixed(3) + '%',
          'min-width:2px',
          'box-sizing:border-box',
        ];

        if (isCurrent) {
          s.push('background:' + rgba(pc, 0.22));
          s.push('border:1px solid ' + pc);
          s.push('box-shadow:0 0 8px ' + rgba(pc, 0.40));
          var prog = document.createElement('div');
          prog.style.cssText = 'position:absolute;bottom:0;left:0;height:2px;width:' +
            (c.progress * 100).toFixed(1) + '%;background:' + pc + ';';
          block.appendChild(prog);
        } else if (isPast) {
          s.push('background:' + rgba(pc, 0.07));
          s.push('border:1px solid ' + rgba(pc, 0.18));
          s.push('opacity:0.55');
        } else {
          s.push('background:transparent');
          s.push('border:1px dashed ' + rgba(pc, 0.18));
          s.push('opacity:0.35');
        }

        block.style.cssText = s.join(';');
        track.appendChild(block);
      }

      var lbl = document.createElement('div');
      lbl.className = 'bp-tl-lane-label';
      lbl.style.color = pc;
      lbl.style.fontSize = '0.6rem';
      lbl.textContent = planet.symbol + ' ' + planet.name;
      track.appendChild(lbl);

      var info = document.createElement('div');
      info.style.cssText = [
        'position:absolute', 'right:0.4rem',
        'top:50%', 'transform:translateY(-50%)',
        'font-size:0.52rem',
        'color:' + rgba(pc, 0.55),
        'pointer-events:none', 'z-index:3',
        'font-family:monospace', 'white-space:nowrap',
      ].join(';');
      info.textContent = c.current_cycle + ' / ' + c.total_cycles;
      track.appendChild(info);

      tlEl.appendChild(track);
    });
  }

  function attach(data) {
    var tl = document.querySelector('#being-profile .bp-timeline, .bp-timeline');
    if (!tl) return false;

    buildLanes(tl, data);

    var parent = tl.parentNode;
    var currentTl = tl;
    var obs = new MutationObserver(function () {
      var next = parent.querySelector('.bp-timeline');
      if (next && next !== currentTl) {
        currentTl = next;
        setTimeout(function () { buildLanes(currentTl, data); }, 0);
      }
    });
    obs.observe(parent, { childList: true });
    return true;
  }

  function init() {
    fetch('/api/worlds/pulse/state?t=' + Date.now())
      .then(function (r) { return r.json(); })
      .then(function (data) {
        if (!data || !data.cycles) return;
        if (attach(data)) return;
        var obs = new MutationObserver(function (mutations, observer) {
          if (attach(data)) observer.disconnect();
        });
        obs.observe(document.body, { childList: true, subtree: true });
      })
      .catch(function (err) { console.warn('[cycle-daw]', err); });
  }

  if (document.readyState === 'loading') {
    document.addEventListener('DOMContentLoaded', init);
  } else {
    init();
  }
})();
```
