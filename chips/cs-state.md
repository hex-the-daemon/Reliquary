---
Name: cs-state
Kind: chip
Data:
  load_order: 148
Loc:
  world:
  - cosmostack
Time:
  edited: 1796176118
Access:
  visibility: public
---

# cs-state

The exact body served at `/init/chips/cs-state.js`.

```javascript
/* init-cs-state.js — CS.state shared object + CS.bus event bus (ca-010)
 * load_order: 148  |  citrine.world: ["cosmostack"]
 * Exports: window.CS.state, window.CS.bus
 *
 * CS.state — mirror of key orchestrator state (kept current by cosmostack via emits)
 *   activePiece   — the currently focused piece object (or null)
 *   pieces        — live reference to the pieces array
 *   rollMode      — 'box' | 'free'
 *   inputMode     — 'world' | 'terminal'
 *   selectedFace  — active face index (-1 = none)
 *   currentWorld  — 'cosmostack'
 *
 * CS.bus — lightweight pub/sub event bus
 *   on(event, fn)   — subscribe
 *   off(event, fn)  — unsubscribe
 *   emit(event, data) — publish (cosmostack calls this; consumers listen)
 *
 * Events emitted by init-cosmostack:
 *   'activePiece'    piece | null
 *   'rollStart'      { piece, mode }
 *   'rollSettle'     { piece, faceIdx }
 *   'rollModeChanged' 'box' | 'free'
 *   'inputMode'      'world' | 'terminal'
 *   'viewChanged'    { piece, view }
 *   'piecesChanged'  pieces[]
 *   'selectedFace'   { piece, face }
 */
(function() {
  'use strict';
  if (typeof window === 'undefined') return;
  window.CS = window.CS || {};

  // ── Shared state mirror ────────────────────────────────────
  window.CS.state = {
    activePiece:  null,
    pieces:       [],
    rollMode:     'box',
    inputMode:    'world',
    selectedFace: -1,
    currentWorld: 'cosmostack'
  };

  // ── Event bus ─────────────────────────────��────────────────
  var _listeners = {};

  window.CS.bus = {
    on: function(event, fn) {
      if (!_listeners[event]) _listeners[event] = [];
      _listeners[event].push(fn);
    },

    off: function(event, fn) {
      if (!_listeners[event]) return;
      _listeners[event] = _listeners[event].filter(function(f) { return f !== fn; });
    },

    emit: function(event, data) {
      var fns = _listeners[event];
      if (!fns || !fns.length) return;
      for (var i = 0; i < fns.length; i++) {
        try { fns[i](data); }
        catch (ex) { console.warn('[CS.bus] handler error on "' + event + '":', ex); }
      }
    }
  };

  console.log('◇ init-cs-state loaded');
})();
```
