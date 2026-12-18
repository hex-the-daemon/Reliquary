---
Name: cs-materials
Kind: chip
Body:
  title: cs-materials
Mark:
  content_type: application/javascript
Data:
  load_order: 120
Loc:
  world:
  - cosmostack
Time:
  edited: 1797204875
Access:
  visibility: public
---

# cs-materials

The exact body served at `/init/chips/cs-materials.js`.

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

// init-cs-materials.js — Color utilities and piece color palette for Cosmostack
// Pure: hexToRgb, colorParts, GLOB_COLORS, getPieceColor
// load_order: 120 (after cs-constants at 100, before init-cosmostack at 150)
window.CS = window.CS || {};

(function() {
  if (!window.CS.SOLID_COLORS) { console.warn('cs-materials: cs-constants not loaded'); return; }

  function hexToRgb(hex) {
    return [(hex >> 16) & 0xFF, (hex >> 8) & 0xFF, hex & 0xFF];
  }

  function colorParts(color) {
    if (color.charAt(0) === '#') {
      var h = parseInt(color.slice(1), 16);
      return [(h >> 16) & 0xFF, (h >> 8) & 0xFF, h & 0xFF];
    } else if (color.indexOf('rgb(') === 0) {
      return color.match(/\d+/g).map(Number);
    }
    return [255, 255, 255];
  }

  var GLOB_COLORS = {
    Today: HXC.num('grey-10', 0xE1E1E1),
    MegaSubu: HXC.num('grey-7', 0x8B8B8B), MajorSubu: HXC.num('grey-7', 0x8B8B8B), MinorSubu: HXC.num('grey-9', 0xC3C3C3), SingleSubu: HXC.num('grey-10', 0xE1E1E1),
    FutureMegaSubu: HXC.num('grey-8', 0xA7A7A7), FutureMajorSubu: HXC.num('grey-7', 0x8B8B8B), FutureMinorSubu: HXC.num('grey-8', 0xA7A7A7), FutureSingleSubu: HXC.num('grey-8', 0xA7A7A7),
    RingParent: HXC.num('grey-6', 0x707070)
  };

  function getPieceColor(piece) {
    if (piece.globType === 'Cycle' && piece.cycleColor) {
      var col = piece.cycleColor;
      if (piece.globData && piece.globData.progress !== undefined) {
        var c = new THREE.Color(col);
        c.multiplyScalar(0.3 + piece.globData.progress * 0.7);
        col = c.getHex();
      }
      return col;
    }
    if (piece.globType && GLOB_COLORS[piece.globType]) {
      var col = GLOB_COLORS[piece.globType];
      if (piece.globData) {
        var fill = piece.globData.fill_percent || 0;
        var c = new THREE.Color(col);
        c.multiplyScalar(0.5 + (fill / 100) * 0.5);
        col = c.getHex();
      }
      return col;
    }
    return window.CS.SOLID_COLORS[piece.solidIdx || 0];
  }

  window.CS.colors = {
    hexToRgb: hexToRgb,
    colorParts: colorParts,
    GLOB_COLORS: GLOB_COLORS,
    getPieceColor: getPieceColor
  };

  console.log('\u25c7 cs-materials loaded');
})();
```
