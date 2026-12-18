---
Name: cs-constants
Kind: chip
Body:
  title: Cosmostack constants — platonic solid catalog, colors, axis config, view modes
Mark:
  content_type: application/javascript
  status: active
Data:
  load_order: 100
Loc:
  realm: membrane
  world:
  - cosmostack
Time:
  edited: 1797204871
Access:
  visibility: public
---

# cs-constants

The exact body served at `/init/chips/cs-constants.js`.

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

// cs-constants.js — Cosmostack shared constants (ca-001 POC)
// Sub-chip: pure data, no deps, no side effects during load.
// Exports to window.CS namespace; init-cosmostack aliases locally.
//
// Export contract:
//   window.CS.SOLIDS        — array[5] of platonic solid descriptors {name,p,q,faces,glyph,label}
//   window.CS.SOLID_COLORS  — array[5] of hex color numbers
//   window.CS.AXIS_COLORS   — object {x,y,z} with {pos,neg,label,name} per axis
//   window.CS.VIEW_MODES    — array[6] of fold/view mode strings
(function() {
  window.CS = window.CS || {};

  window.CS.SOLIDS = [
    { name: 'Tetrahedron', p: 3, q: 3, faces: 4, glyph: '\u25B3', label: '\u25B34' },
    { name: 'Cube', p: 4, q: 3, faces: 6, glyph: '\u25A1', label: '\u25A16' },
    { name: 'Octahedron', p: 3, q: 4, faces: 8, glyph: '\u25B3', label: '\u25B38' },
    { name: 'Dodecahedron', p: 5, q: 3, faces: 12, glyph: '\u2B20', label: '\u2B2012' },
    { name: 'Icosahedron', p: 3, q: 5, faces: 20, glyph: '\u25B3', label: '\u25B320' }
  ];

  window.CS.SOLID_COLORS = [HXC.num('grey-7', 0x8B8B8B), HXC.num('grey-8', 0xA7A7A7), HXC.num('grey-7', 0x8B8B8B), HXC.num('grey-8', 0xA7A7A7), HXC.num('grey-6', 0x707070)];

  // Axis colors: positive / negative per axis
  window.CS.AXIS_COLORS = {
    x: { pos: HXC.num('grey-8', 0xA7A7A7), neg: HXC.num('grey-6', 0x707070), label: '#A7A7A7', name: 'X' },
    y: { pos: HXC.num('grey-10', 0xE1E1E1), neg: HXC.num('grey-8', 0xA7A7A7), label: '#E1E1E1', name: 'Y' },
    z: { pos: HXC.num('grey-7', 0x8B8B8B), neg: HXC.num('grey-6', 0x707070), label: '#8B8B8B', name: 'Z' }
  };

  window.CS.VIEW_MODES = ['closed', 'fold', 'exploded', 'flat', 'flat-hinges', 'stack'];

  console.log('\u25c7 cs-constants loaded');
})();
```
