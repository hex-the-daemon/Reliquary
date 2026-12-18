---
Name: shellchain
Kind: chip
Body:
  title: init-shellchain
Mark:
  type: primitive
Data:
  consumers:
  - stb
  - cycles
  - hexcube-nav
  - gem-lineage
  load_order: 95
Loc:
  world:
  - all
  worlds:
  - all
Time:
  edited: 1796176067
Access:
  visibility: public
---

# shellchain

The exact body served at `/init/chips/shellchain.js`.

```javascript
// init-shellchain.js — Ordered chain navigation primitive (si-002)
// load_order: 95 | worlds: all
//
// Shellchain: given an ordered sequence + a current position, resolve prior/current/next.
// Four consumers: STB scale walk, Cycles, HexCube nav, gem-lineage read-resolver.
//
// window.Shellchain.walk(items, currentId, opts?)
//   items     — array of objects with .document_id or .id
//   currentId — UUID string of the current item
//   opts      — { circular: bool }  default false (linear, terminates at ends)
//   returns   — { prior, current, next }  (null at termini in linear mode)
//
// window.Shellchain.walkChain(chain, currentDay?)
//   chain      — array of { name, since } (diamond.chain format from gem-slot Things)
//   currentDay — sacred day number (defaults to 0 = earliest)
//   returns    — { prior, current, next }  (prior/next are chain entries or null)
//
// window.Shellchain.fromIndex(items, idx, opts?)
//   Like walk() but by numeric index — useful when index is already known.

(function() {
  'use strict';
  if (typeof window === 'undefined') return;

  function getId(item) {
    return item && (item.document_id || item.id || null);
  }

  function fromIndex(items, idx, opts) {
    opts = opts || {};
    var circular = opts.circular || false;
    var n = items.length;
    if (n === 0) return { prior: null, current: null, next: null };
    idx = ((idx % n) + n) % n; // normalise
    return {
      prior:   idx > 0       ? items[idx - 1] : (circular ? items[n - 1] : null),
      current: items[idx],
      next:    idx < n - 1   ? items[idx + 1] : (circular ? items[0]     : null),
    };
  }

  function walk(items, currentId, opts) {
    var idx = -1;
    for (var i = 0; i < items.length; i++) {
      if (getId(items[i]) === currentId) { idx = i; break; }
    }
    if (idx === -1) return { prior: null, current: null, next: null };
    return fromIndex(items, idx, opts);
  }

  // Walk a gem-lineage diamond.chain array.
  // Each entry: { name: string, since: string }  (since = zero-padded sacred-day)
  // Returns the entry whose since <= currentDay, plus its neighbours.
  function walkChain(chain, currentDay) {
    if (!chain || chain.length === 0) return { prior: null, current: null, next: null };
    currentDay = currentDay != null ? parseInt(currentDay, 10) : 0;
    var curIdx = 0;
    for (var i = 0; i < chain.length; i++) {
      if (parseInt(chain[i].since, 10) <= currentDay) curIdx = i;
    }
    return {
      prior:   curIdx > 0                ? chain[curIdx - 1] : null,
      current: chain[curIdx],
      next:    curIdx < chain.length - 1 ? chain[curIdx + 1] : null,
    };
  }

  window.Shellchain = { walk: walk, walkChain: walkChain, fromIndex: fromIndex };
})();
```
