---
Name: runeboard-scaffold
Kind: chip
Mark:
  category: init
  content_type: application/javascript
  injection_target: head
  is_active: true
  type: vanilla_js
Access:
  tags:
  - portal
  - init
  - runeboard
  - scaffold
  visibility: public
Link:
  amulet:
  - 0b67eea6-7b9d-4cfa-8dda-7e80a4332b30
Loc:
  world:
    - "portal"
    - "cosmostack"
---

# runeboard-scaffold

DOM scaffold for the runeboard — creates the container elements `init-runeboard.js`/`init-runeboard_II.js` populate. Load order: after `init-state` (100), before `init-runeboard` (120).

```javascript
// init-runeboard-scaffold.js — DOM scaffold for runeboard
// Creates the container elements that init-runeboard.js populates
// Load order: after init-state (100), before init-runeboard (120)

(function() {
  if (document.getElementById('runeboard')) return; // already exists

  var rb = document.createElement('div');
  rb.className = 'runeboard collapsed';
  rb.id = 'runeboard';
  rb.innerHTML = [
    '<div class="runeboard-drawer" id="runeboard-drawer"></div>',
    '<div class="runeboard-header" id="runeboard-header">',
    '  <div class="header-segments" id="header-segments"></div>',
    '  <button class="runeboard-toggle" id="runeboard-toggle">\u25B2</button>',
    '</div>',
    '<div class="runeboard-body">',
    '  <div class="compose-area" id="compose-area">',
    '    <div class="surface-indicator" id="surface-indicator">',
    '      <div class="addr-grid" id="addr-grid"></div>',
    '    </div>',
    '    <div class="compose-wrapper" id="compose-wrapper">',
    '      <div class="compose-input-row">',
    '        <span class="compose-prefix" id="compose-prefix"></span>',
    '        <textarea class="compose-input" id="compose-input" placeholder="" rows="1"></textarea>',
    '      </div>',
    '      <div class="compose-actions">',
    '        <button class="compose-clear" id="compose-clear">Clear</button>',
    '        <button class="compose-send" id="compose-send">Send \u23CE</button>',
    '      </div>',
    '    </div>',
    '  </div>',
    '  <div class="triple-grid-row" id="dual-grid-row">',
    '    <div class="nav-grid" id="nav-grid"></div>',
    '    <div class="wand-grid" id="wand-grid"></div>',
    '    <div class="rune-cube" id="rune-cube">',
    '      <div class="rune-viewport" id="rune-viewport"></div>',
    '    </div>',
    '  </div>',
    '</div>'
  ].join('\n');

  document.body.appendChild(rb);
  console.log('\u25C7 Runeboard scaffold injected');
})();




```
