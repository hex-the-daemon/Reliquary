---
Name: cs-ui
Kind: chip
Body:
  title: cs-ui — DOM overlays (WispMenu, Hovercard, ThingWindow)
Mark:
  content_type: application/javascript
Data:
  load_order: 147
Loc:
  world:
  - cosmostack
Time:
  edited: 1797185222
Access:
  visibility: public
---

# cs-ui

The exact body served at `/init/chips/cs-ui.js`.

```javascript
// init-cs-ui — DOM overlays: WispMenu (context menu), Hovercard (handle inspector), ThingWindow (identity panel)
// load_order: 147  |  citrine.world: ["cosmostack"]
// Exports: window.CS.ui
//   init(ctx)  — inject orchestrator state getters + action callbacks
//   WispMenu:     showWispMenu / hideWispMenu / positionWispMenu / updateWispMenu / isWispMenuVisible
//   Hovercard:    showFaceCard / showHandleCard / showBoxCard / hideHovercard
//   ThingWindow:  toggleThingWindow / updateThingWindow / positionThingWindow / closeThingWindow
//   State:        getThingWindowVisible / getThingWindowPieces / setThingWindowPieces
//
// ctx required keys:
//   getActivePiece, getCamera, getFaceWisp
//   smashDie, enterDie, exitEnteredDie, gazeDie, holdFace
//   applyNetRotation, updateAuraBox
//   buildMylarSheets, buildMylarHandles, clearGroup
//   switchActivePiece, highlightSelectedFace, rotateFaceUp, setDeck

(function() {
  'use strict';
  if (typeof window === 'undefined') return;
  window.CS = window.CS || {};

  // ── ctx injection ──────────────────────────────────────────
  var _ctx = null;
  function _ap()       { return _ctx ? _ctx.getActivePiece() : null; }
  function _camera()   { return _ctx ? _ctx.getCamera()      : null; }
  function _faceWisp() { return _ctx ? _ctx.getFaceWisp()    : null; }

  // ══════════════════════════════════════════════════════════
  // WispMenu — context menu anchored to head wisp
  // ══════════════════════════════════════════════════════════

  var wispMenuEl      = null;
  var wispMenuMode    = 'face'; // 'face' | 'dice'
  var wispMenuVisible = false;

  function createWispMenu() {
    var el = document.createElement('div');
    el.id = 'wisp-context-menu';
    el.style.cssText = 'position:fixed;display:none;pointer-events:auto;z-index:calc(var(--z-overlay, 1000) + 1);' +
      'background:color-mix(in srgb, var(--swatch-grey-2, #121212) 94%, transparent);border:var(--border-thin, 1px) solid color-mix(in srgb, var(--swatch-grey-10, #e1e1e1) 25%, transparent);' +
      'border-radius:var(--radius-lg, 8px);padding:var(--space-1-5, 6px);color:var(--swatch-grey-10, #E1E1E1);font:11px/1.4 monospace;' +
      'backdrop-filter:blur(12px);min-width:140px;box-shadow:var(--shadow-2, 0 4px 24px rgba(0,0,0,0.6));' +
      'transition:opacity var(--duration-fast, 0.15s);';
    document.body.appendChild(el);
    wispMenuEl = el;
    return el;
  }

  function updateWispMenu() {
    if (!wispMenuEl) createWispMenu();
    var ap = _ap();
    if (!ap) { hideWispMenu(); return; }

    var mode = wispMenuMode;
    var html = '';

    // Pill toggle: [Face | Dice]
    html += '<div style="display:flex;margin-bottom:var(--space-1-5, 6px);border:var(--border-thin, 1px) solid var(--color-032_84-0_030-284_6, #334);border-radius:var(--radius-xl, 12px);overflow:hidden;">';
    html += '<div data-wm-pill="face" style="flex:1;text-align:center;padding:var(--space-0-5, 3px) var(--space-2, 8px);font-size:var(--font-size-xs, 10px);cursor:pointer;' +
      'background:' + (mode === 'face' ? 'rgba(225,225,225,0.15)' : 'transparent') + ';' +
      'color:' + (mode === 'face' ? '#0ff' : '#556') + ';font-weight:' + (mode === 'face' ? 'bold' : 'normal') + ';">Face</div>';
    html += '<div data-wm-pill="dice" style="flex:1;text-align:center;padding:var(--space-0-5, 3px) var(--space-2, 8px);font-size:var(--font-size-xs, 10px);cursor:pointer;' +
      'background:' + (mode === 'dice' ? 'rgba(225,225,225,0.15)' : 'transparent') + ';' +
      'color:' + (mode === 'dice' ? '#0ff' : '#556') + ';font-weight:' + (mode === 'dice' ? 'bold' : 'normal') + ';">Dice</div>';
    html += '</div>';

    // Common actions: Mylar + Lock
    var lockColor  = ap.auraLocked ? '#E1E1E1' : '#A7A7A7';
    var mylarColor = ap.showMylar  ? '#A7A7A7' : '#556';
    var layerLabel = ap.mylarLayer && ap.mylarLayer.name ? ap.mylarLayer.name : 'Mylar';
    html += '<div style="display:flex;gap:var(--space-0-5, 3px);margin-bottom:var(--space-1, 4px);">';
    html += '<div class="wm-btn" data-wm-action="toggle-mylar" style="color:' + mylarColor +
      ';font-size:var(--font-size-xs, 10px);padding:var(--space-0-5, 3px) var(--space-1-5, 6px);border:var(--border-thin, 1px) solid ' + mylarColor + '22;border-radius:var(--radius-sm, 3px);cursor:pointer;flex:1;text-align:center;">' + layerLabel + '</div>';
    html += '<div class="wm-btn" data-wm-action="toggle-lock" style="color:' + lockColor +
      ';font-size:var(--font-size-xs, 10px);padding:var(--space-0-5, 3px) var(--space-1-5, 6px);border:var(--border-thin, 1px) solid ' + lockColor + '22;border-radius:var(--radius-sm, 3px);cursor:pointer;width:24px;text-align:center;">' +
      (ap.auraLocked ? '\u25c6' : '\u25c7') + '</div>';
    html += '</div>';

    // Separator
    html += '<div style="border-top:var(--border-thin, 1px) solid var(--swatch-slate-2, #223);margin:var(--space-0-5, 3px) 0;"></div>';

    if (mode === 'face') {
      html += '<div class="wm-btn" data-wm-action="hold" style="color:var(--swatch-grey-10, #E1E1E1);font-size:var(--font-size-xs, 10px);padding:var(--space-0-5, 3px) var(--space-1-5, 6px);border:var(--border-thin, 1px) solid color-mix(in srgb, var(--swatch-grey-10, #e1e1e1) 13.3%, transparent);border-radius:var(--radius-sm, 3px);cursor:pointer;text-align:center;margin-bottom:var(--space-0-5, 3px);">\u270b Hold</div>';
      html += '<div style="display:flex;gap:var(--space-0-5, 3px);">';
      html += '<div class="wm-btn" data-wm-action="fold-toggle" style="color:var(--swatch-accent-cyan, #0ff);font-size:var(--font-size-xs, 10px);padding:var(--space-0-5, 3px) var(--space-1-5, 6px);border:var(--border-thin, 1px) solid color-mix(in srgb, var(--swatch-accent-cyan, #00ffff) 13.3%, transparent);border-radius:var(--radius-sm, 3px);cursor:pointer;flex:1;text-align:center;">Fold ' +
        (ap.foldInside ? '\u25bd' : '\u25b3') + '</div>';
      html += '<div class="wm-btn" data-wm-action="fold-flip" style="color:var(--swatch-accent-amber, #fa0);font-size:var(--font-size-xs, 10px);padding:var(--space-0-5, 3px) var(--space-1-5, 6px);border:var(--border-thin, 1px) solid color-mix(in srgb, var(--swatch-accent-amber, #ffaa00) 13.3%, transparent);border-radius:var(--radius-sm, 3px);cursor:pointer;width:32px;text-align:center;">Flip</div>';
      html += '</div>';
    } else {
      // Dice mode: Hold, Fold, Smash, Enter, Gaze
      html += '<div class="wm-btn" data-wm-action="hold" style="color:var(--swatch-grey-10, #E1E1E1);font-size:var(--font-size-xs, 10px);padding:var(--space-0-5, 3px) var(--space-1-5, 6px);border:var(--border-thin, 1px) solid color-mix(in srgb, var(--swatch-grey-10, #e1e1e1) 13.3%, transparent);border-radius:var(--radius-sm, 3px);cursor:pointer;text-align:center;margin-bottom:var(--space-0-5, 3px);">\u270b Hold</div>';
      html += '<div style="display:flex;gap:var(--space-0-5, 3px);margin-bottom:var(--space-0-5, 3px);">';
      html += '<div class="wm-btn" data-wm-action="fold-toggle" style="color:var(--swatch-accent-cyan, #0ff);font-size:var(--font-size-xs, 10px);padding:var(--space-0-5, 3px) var(--space-1-5, 6px);border:var(--border-thin, 1px) solid color-mix(in srgb, var(--swatch-accent-cyan, #00ffff) 13.3%, transparent);border-radius:var(--radius-sm, 3px);cursor:pointer;flex:1;text-align:center;">Fold ' +
        (ap.foldInside ? '\u25bd' : '\u25b3') + '</div>';
      html += '<div class="wm-btn" data-wm-action="fold-flip" style="color:var(--swatch-accent-amber, #fa0);font-size:var(--font-size-xs, 10px);padding:var(--space-0-5, 3px) var(--space-1-5, 6px);border:var(--border-thin, 1px) solid color-mix(in srgb, var(--swatch-accent-amber, #ffaa00) 13.3%, transparent);border-radius:var(--radius-sm, 3px);cursor:pointer;width:32px;text-align:center;">Flip</div>';
      html += '</div>';
      html += '<div style="border-top:var(--border-thin, 1px) solid var(--swatch-slate-2, #223);margin:var(--space-0-5, 3px) 0;"></div>';
      html += '<div style="display:flex;gap:var(--space-0-5, 3px);">';
      var diceActions = [
        { label: '\u25c9 Smash', action: 'smash', color: 'var(--swatch-grey-8, #A7A7A7)' },
        { label: '\u25b6 Enter', action: 'enter', color: 'var(--swatch-grey-9, #C3C3C3)' },
        { label: '\u25c7 Gaze',  action: 'gaze',  color: 'var(--swatch-grey-8, #A7A7A7)' }
      ];
      for (var dai = 0; dai < diceActions.length; dai++) {
        var da = diceActions[dai];
        html += '<div class="wm-btn" data-wm-action="' + da.action + '" style="color:' + da.color +
          ';font-size:var(--font-size-xs, 9px);padding:var(--space-0-5, 3px) var(--space-1, 5px);border:var(--border-thin, 1px) solid color-mix(in srgb, ' + da.color + ' 13%, transparent);border-radius:var(--radius-sm, 3px);cursor:pointer;flex:1;text-align:center;">' + da.label + '</div>';
      }
      html += '</div>';
    }

    wispMenuEl.innerHTML = html;
    wireWispMenu();
  }

  function wireWispMenu() {
    if (!wispMenuEl) return;
    // Pill toggle
    var pills = wispMenuEl.querySelectorAll('[data-wm-pill]');
    pills.forEach(function(pill) {
      pill.onclick = function() {
        wispMenuMode = pill.getAttribute('data-wm-pill');
        updateWispMenu();
        positionWispMenu();
      };
    });
    // Action buttons
    var btns = wispMenuEl.querySelectorAll('.wm-btn');
    btns.forEach(function(btn) {
      btn.onmouseover = function() { btn.style.background = 'rgba(255,255,255,0.06)'; };
      btn.onmouseout  = function() { btn.style.background = 'transparent'; };
      btn.onclick = function() {
        var action = btn.getAttribute('data-wm-action');
        var p = _ap();
        if (!p) return;
        if (action === 'smash') { _ctx.smashDie(p); }
        else if (action === 'enter') { _ctx.enterDie(p); }
        else if (action === 'gaze')  { _ctx.gazeDie(p); }
        else if (action === 'hold') {
          if (p.selectedFace >= 0) _ctx.holdFace(p, p.selectedFace);
        }
        else if (action === 'fold-toggle') {
          if (!p.folding) { p.folding = true; p.foldDir = p.foldProgress > 0.5 ? -1 : 1; }
          else { p.foldDir = -p.foldDir; }
        }
        else if (action === 'fold-flip') {
          p.foldInside = !p.foldInside;
          if (p.foldProgress > 0) window.CS.dice.applyFold(p, p.foldProgress);
        }
        else if (action === 'toggle-lock') {
          p.auraLocked = !p.auraLocked;
          _ctx.updateAuraBox(p);
        }
        else if (action === 'toggle-mylar') {
          p.showMylar = !p.showMylar;
          if (p.showMylar && p.currentSolid && p.layoutData) {
            _ctx.buildMylarSheets(p, p.currentSolid, p.layoutData);
            _ctx.buildMylarHandles(p, p.currentSolid, p.layoutData);
          } else {
            _ctx.clearGroup(p.mylarGroup);
            p.mylarHandles.forEach(function(h) { p.root.remove(h.group); });
            p.mylarHandles = [];
          }
        }
        _ctx.updateAuraBox(p);
        updateWispMenu();
      };
    });
  }

  function positionWispMenu() {
    var fw = _faceWisp();
    if (!wispMenuEl || !fw || !wispMenuVisible) return;
    var pos = fw.group.position.clone();
    pos.project(_camera());
    var x = (pos.x * 0.5 + 0.5) * window.innerWidth;
    var y = (-pos.y * 0.5 + 0.5) * window.innerHeight;
    wispMenuEl.style.left = Math.min(x + 20, window.innerWidth - 170) + 'px';
    wispMenuEl.style.top  = Math.min(y - 10,  window.innerHeight - 200) + 'px';
  }

  function showWispMenu() {
    if (!wispMenuEl) createWispMenu();
    wispMenuVisible = true;
    updateWispMenu();
    positionWispMenu();
    wispMenuEl.style.display = 'block';
  }

  function hideWispMenu() {
    if (wispMenuEl) wispMenuEl.style.display = 'none';
    wispMenuVisible = false;
  }

  // ══════════════════════════════════════════════════════════
  // Hovercard — floating inspector for mylar cage handles
  // ══════════════════════════════════════════════════════════

  var hovercardEl   = null;
  var hovercardFace = -1;

  function createHovercard() {
    var el = document.createElement('div');
    el.id = 'face-hovercard';
    el.style.cssText = 'position:fixed;display:none;pointer-events:auto;z-index:var(--z-overlay, 1000);' +
      'background:color-mix(in srgb, var(--swatch-grey-2, #121212) 92%, transparent);border:var(--border-thin, 1px) solid color-mix(in srgb, var(--swatch-grey-10, #e1e1e1) 30%, transparent);' +
      'border-radius:var(--radius-md, 6px);padding:var(--space-2-5, 10px) var(--space-3-5, 14px);color:var(--swatch-grey-10, #E1E1E1);font:12px/1.5 monospace;' +
      'backdrop-filter:blur(8px);min-width:160px;max-width:240px;box-shadow:var(--shadow-2, 0 4px 20px rgba(0,0,0,0.5));';
    el.addEventListener('mouseleave', function() { hideHovercard(); });
    document.body.appendChild(el);
    return el;
  }

  function hcBtnStyle(color) {
    return 'background:transparent;border:var(--border-thin, 1px) solid ' + color + ';color:' + color +
      ';padding:var(--space-1, 4px) var(--space-2-5, 10px);border-radius:var(--radius-sm, 3px);cursor:pointer;font:11px monospace;transition:background var(--duration-fast, 0.15s);';
  }

  function hcBtnRow(items) {
    var html = '<div style="display:flex;flex-wrap:wrap;gap:var(--space-1, 5px);margin-top:var(--space-1-5, 6px);">';
    for (var i = 0; i < items.length; i++) {
      html += '<button class="hc-btn" data-action="' + items[i].action + '" style="' +
        hcBtnStyle(items[i].color || 'var(--swatch-accent-cyan, #0ff)') + '">' + items[i].label + '</button>';
    }
    return html + '</div>';
  }

  function positionCard(screenX, screenY) {
    var w = 220;
    var x = Math.min(screenX + 12, window.innerWidth - w - 10);
    var y = Math.min(screenY - 10,  window.innerHeight - 200);
    if (y < 10) y = 10;
    hovercardEl.style.left    = x + 'px';
    hovercardEl.style.top     = y + 'px';
    hovercardEl.style.display = 'block';
  }

  function wireCardButtons() {
    hovercardEl.querySelectorAll('.hc-btn').forEach(function(btn) {
      btn.onmouseover = function() { btn.style.background = 'rgba(255,255,255,0.08)'; };
      btn.onmouseout  = function() { btn.style.background = 'transparent'; };
      btn.onclick = function() {
        var action = btn.getAttribute('data-action');
        var ap = _ap();
        console.log('\u25c7 Hovercard: ' + action + (hovercardFace >= 0 ? ' face ' + hovercardFace : ''));
        if (!ap) { hideHovercard(); return; }
        if (action === 'toggle-mylar') {
          ap.showMylar = !ap.showMylar;
          if (ap.showMylar && ap.currentSolid && ap.layoutData) {
            _ctx.buildMylarSheets(ap, ap.currentSolid, ap.layoutData);
            _ctx.buildMylarHandles(ap, ap.currentSolid, ap.layoutData);
          } else {
            _ctx.clearGroup(ap.mylarGroup);
            ap.mylarHandles.forEach(function(h) { ap.root.remove(h.group); });
            ap.mylarHandles = [];
          }
        } else if (action === 'add-mylar') {
          ap.subdivLevel++;
          if (ap.currentSolid && ap.layoutData) {
            _ctx.buildMylarSheets(ap, ap.currentSolid, ap.layoutData);
            _ctx.buildMylarHandles(ap, ap.currentSolid, ap.layoutData);
          }
        } else if (action === 'remove-mylar' && ap.subdivLevel > 1) {
          ap.subdivLevel--;
          if (ap.currentSolid && ap.layoutData) {
            _ctx.buildMylarSheets(ap, ap.currentSolid, ap.layoutData);
            _ctx.buildMylarHandles(ap, ap.currentSolid, ap.layoutData);
          }
        } else if (action === 'toggle-lock') {
          ap.auraLocked = !ap.auraLocked;
          _ctx.updateAuraBox(ap);
          console.log('\u25c7 Aura box: ' + (ap.auraLocked ? 'LOCKED \u25c6' : 'unlocked'));
        } else if (action === 'rot-reset') {
          ap.netRotation.x = 0; ap.netRotation.y = 0; ap.netRotation.z = 0;
          _ctx.applyNetRotation(ap);
          console.log('\u25c7 Rotation reset');
        } else if (action === 'fold-toggle') {
          if (!ap.folding) { ap.folding = true; ap.foldDir = ap.foldProgress > 0.5 ? -1 : 1; }
          else { ap.foldDir = -ap.foldDir; }
          console.log('\u25c7 Fold ' + (ap.foldInside ? 'inside' : 'outside') + ': ' + (ap.foldDir > 0 ? 'closing' : 'opening'));
        } else if (action === 'fold-flip') {
          ap.foldInside = !ap.foldInside;
          if (ap.foldProgress > 0) window.CS.dice.applyFold(ap, ap.foldProgress);
          console.log('\u25c7 Fold mode: ' + (ap.foldInside ? 'INSIDE \u25bd' : 'OUTSIDE \u25b3'));
        } else if (action === 'shape-tri') {
          ap.mylarGridSides = ap.mylarGridSides === 3 ? 0 : 3;
          if (ap.currentSolid && ap.layoutData) { _ctx.buildMylarSheets(ap, ap.currentSolid, ap.layoutData); _ctx.buildMylarHandles(ap, ap.currentSolid, ap.layoutData); }
          console.log('\u25c7 Mylar grid: ' + (ap.mylarGridSides === 0 ? 'match solid' : ap.mylarGridSides + '-gon'));
        } else if (action === 'shape-quad') {
          ap.mylarGridSides = ap.mylarGridSides === 4 ? 0 : 4;
          if (ap.currentSolid && ap.layoutData) { _ctx.buildMylarSheets(ap, ap.currentSolid, ap.layoutData); _ctx.buildMylarHandles(ap, ap.currentSolid, ap.layoutData); }
          console.log('\u25c7 Mylar grid: ' + (ap.mylarGridSides === 0 ? 'match solid' : ap.mylarGridSides + '-gon'));
        } else if (action === 'shape-pent') {
          ap.mylarGridSides = ap.mylarGridSides === 5 ? 0 : 5;
          if (ap.currentSolid && ap.layoutData) { _ctx.buildMylarSheets(ap, ap.currentSolid, ap.layoutData); _ctx.buildMylarHandles(ap, ap.currentSolid, ap.layoutData); }
          console.log('\u25c7 Mylar grid: ' + (ap.mylarGridSides === 0 ? 'match solid' : ap.mylarGridSides + '-gon'));
        }
        _ctx.updateAuraBox(ap);
        hideHovercard();
      };
    });
  }

  function showFaceCard(faceIdx, screenX, screenY) {
    var ap = _ap();
    if (ap) {
      ap.selectedFace = faceIdx;
      _ctx.highlightSelectedFace(ap);
      if (thingWindowPieces.indexOf(ap) < 0) thingWindowPieces = [ap];
      if (!thingWindowVisible) toggleThingWindow();
      else updateThingWindow();
      if (ap.foldProgress > 0.9 && ap._solidTransforms) _ctx.rotateFaceUp(ap, faceIdx);
    }
  }

  function showHandleCard(handleIdx, screenX, screenY) {
    if (!hovercardEl) hovercardEl = createHovercard();
    var ap = _ap();
    if (!ap) return;
    var h = ap.mylarHandles[handleIdx];
    if (!h) return;
    var AXIS_COLORS = window.CS.AXIS_COLORS;
    var ac  = AXIS_COLORS[h.axis] || AXIS_COLORS.z;
    var posVal = Math.abs(h.sheetZ);
    var posStr = posVal < 1 ? posVal.toFixed(2) : posVal < 10 ? posVal.toFixed(1) : Math.round(posVal).toString();
    var dirLabel = ac.name + (h.dir > 0 ? '+' : '-') + posStr;
    var dirColor = ac.label;
    hovercardEl.innerHTML = [
      '<div style="color:' + dirColor + ';font-weight:var(--font-weight-bold, bold);margin-bottom:var(--space-1, 4px);">Cage wall ' + dirLabel + '</div>',
      '<div style="color:var(--swatch-slate-8, #889);font-size:var(--font-size-caption, 11px);margin-bottom:var(--space-2, 8px);">Axis: ' + ac.name + ' &middot; Position: ' + (h.dir > 0 ? '+' : '-') + posStr + ' &middot; Subs: ' + ap.subdivLevel + '</div>',
      hcBtnRow([
        { label: '+ Face',  action: 'add-face',  color: 'var(--swatch-accent-cyan, #0ff)' },
        { label: '+ Shape', action: 'add-shape', color: 'var(--swatch-accent-cyan, #0ff)' }
      ]),
      hcBtnRow([
        { label: '+ Mylar', action: 'add-mylar',    color: 'var(--color-090_32-0_191-143_8, #8f8)' },
        { label: '- Mylar', action: 'remove-mylar', color: 'var(--color-070_44-0_187-023_2, #f66)' }
      ]),
      '<div style="margin-top:var(--space-2, 8px);display:flex;align-items:center;gap:var(--space-2, 8px);">',
      '  <span style="color:var(--swatch-slate-8, #889);font-size:var(--font-size-caption, 11px);">Subs</span>',
      '  <input type="range" min="1" max="8" value="' + ap.subdivLevel + '" ',
      '    style="flex:1;accent-color:' + dirColor + ';" class="hc-slider" />',
      '  <span class="hc-slider-val" style="color:var(--swatch-grey-10, #E1E1E1);font-size:var(--font-size-caption, 11px);min-width:14px;">' + ap.subdivLevel + '</span>',
      '</div>',
      '<div style="color:var(--swatch-slate-8, #889);font-size:var(--font-size-caption, 11px);margin-top:var(--space-1-5, 6px);">Grid pattern' + (ap.mylarGridSides ? ' (' + ap.mylarGridSides + '-gon)' : ' (auto)') + '</div>',
      hcBtnRow([
        { label: '\u25b3', action: 'shape-tri',  color: ap.mylarGridSides === 3 ? '#fff' : '#fa0' },
        { label: '\u25a1', action: 'shape-quad', color: ap.mylarGridSides === 4 ? '#fff' : '#fa0' },
        { label: '\u2b20', action: 'shape-pent', color: ap.mylarGridSides === 5 ? '#fff' : '#fa0' }
      ]),
      hcBtnRow([
        { label: 'Color',     action: 'mylar-color',  color: 'var(--color-074_16-0_178-309_1, #c8f)' },
        { label: 'Show/Hide', action: 'toggle-mylar', color: 'var(--swatch-slate-8, #889)' }
      ]),
      hcBtnRow([
        { label: (ap.auraLocked ? '\u25c6 Unlock' : '\u25c7 Lock') + ' Cage', action: 'toggle-lock', color: ap.auraLocked ? '#E1E1E1' : '#A7A7A7' }
      ])
    ].join('');
    positionCard(screenX, screenY);
    wireCardButtons();

    var slider    = hovercardEl.querySelector('.hc-slider');
    var sliderVal = hovercardEl.querySelector('.hc-slider-val');
    if (slider) {
      slider.oninput  = function() { sliderVal.textContent = slider.value; };
      slider.onchange = function() {
        var ap2 = _ap();
        if (!ap2) return;
        var newLevel = parseInt(slider.value);
        if (newLevel !== ap2.subdivLevel && newLevel >= 1 && newLevel <= 8) {
          ap2.subdivLevel = newLevel;
          if (ap2.currentSolid && ap2.layoutData) {
            _ctx.buildMylarSheets(ap2, ap2.currentSolid, ap2.layoutData);
            _ctx.buildMylarHandles(ap2, ap2.currentSolid, ap2.layoutData);
          }
          _ctx.updateAuraBox(ap2);
          hideHovercard();
          console.log('\u25c7 Subdivisions: ' + ap2.subdivLevel);
        }
      };
    }
  }

  function showBoxCard(screenX, screenY) {
    var ap = _ap();
    if (!ap) return;
    if (thingWindowPieces.indexOf(ap) < 0) thingWindowPieces = [ap];
    if (!thingWindowVisible) toggleThingWindow();
    else updateThingWindow();
  }

  function hideHovercard() {
    if (hovercardEl) hovercardEl.style.display = 'none';
    hovercardFace = -1;
  }

  // ══════════════════════════════════════════════════════════
  // Thing Window — unified identity + face + roll panel
  // ══════════════════════════════════════════════════════════

  var thingWindowEl      = null;
  var thingWindowVisible = false;
  var thingWindowPieces  = [];

  function createThingWindow() {
    var el = document.createElement('div');
    el.id = 'thing-window';
    el.style.cssText = 'position:fixed;width:280px;max-height:60vh;overflow-y:auto;z-index:calc(var(--z-sticky, 100) + 1);' +
      'background:color-mix(in srgb, var(--swatch-grey-2, #121212) 92%, transparent);border:var(--border-thin, 1px) solid color-mix(in srgb, var(--swatch-grey-10, #e1e1e1) 25%, transparent);' +
      'border-radius:0 0 var(--radius-lg, 8px) var(--radius-lg, 8px);padding:var(--space-3, 12px) var(--space-3-5, 14px);color:var(--swatch-grey-10, #E1E1E1);font:11px/1.5 monospace;' +
      'backdrop-filter:blur(10px);box-shadow:var(--shadow-2, 0 4px 24px rgba(0,0,0,0.6));' +
      'display:none;pointer-events:auto;';
    el.innerHTML = '<style>#thing-window::-webkit-scrollbar{width:4px}' +
      '#thing-window::-webkit-scrollbar-track{background:transparent}' +
      '#thing-window::-webkit-scrollbar-thumb{background:color-mix(in srgb, var(--swatch-grey-10, #e1e1e1) 20%, transparent);border-radius:var(--radius-xs, 2px)}</style>';
    document.body.appendChild(el);
    return el;
  }

  // Returns true if runeboard is present and not collapsed
  function _runeboardOpen() {
    var rb = document.getElementById('runeboard');
    return !!(rb && !rb.classList.contains('collapsed'));
  }

  // Inject thing content into dual-grid-row as a panel (hides kb-panel)
  function _injectThingPanel(html) {
    var dualRow = document.getElementById('dual-grid-row');
    if (!dualRow) return false;
    var kbPanel = document.getElementById('kb-panel');
    if (kbPanel) kbPanel.style.display = 'none';
    var thingPanel = document.getElementById('thing-panel');
    if (!thingPanel) {
      thingPanel = document.createElement('div');
      thingPanel.id = 'thing-panel';
      thingPanel.style.cssText = 'width:100%;box-sizing:border-box;overflow-y:auto;' +
        'color:var(--swatch-grey-10, #E1E1E1);font:11px/1.5 monospace;padding:var(--space-1-5, 6px) var(--space-2, 8px);' +
        'max-height:40vh;';
      thingPanel.innerHTML = '<style>#thing-panel::-webkit-scrollbar{width:4px}' +
        '#thing-panel::-webkit-scrollbar-track{background:transparent}' +
        '#thing-panel::-webkit-scrollbar-thumb{background:color-mix(in srgb, var(--swatch-grey-10, #e1e1e1) 20%, transparent);border-radius:var(--radius-xs, 2px)}</style>';
      dualRow.appendChild(thingPanel);
    } else {
      thingPanel.style.display = '';
    }
    // Strip scrollbar style injected by createThingWindow (already in panel)
    thingPanel.innerHTML = html.replace(/<style>#thing-window[\s\S]*?<\/style>/, '');
    return true;
  }

  // Remove thing panel, restore kb-panel
  function _removeThingPanel() {
    var thingPanel = document.getElementById('thing-panel');
    if (thingPanel) thingPanel.style.display = 'none';
    var kbPanel = document.getElementById('kb-panel');
    if (kbPanel) kbPanel.style.display = '';
  }

  function positionThingWindow() {
    if (!thingWindowEl || !thingWindowVisible) return;
    // If runeboard is open, content lives in thing-panel — hide floating window
    if (_runeboardOpen()) {
      thingWindowEl.style.display = 'none';
      return;
    }
    // Floating fallback: smart above/below positioning, clamp max-height
    var rb = document.getElementById('runeboard');
    if (!rb) {
      thingWindowEl.style.top = '16px';
      thingWindowEl.style.right = '16px';
      thingWindowEl.style.left = 'auto';
      thingWindowEl.style.maxHeight = '60vh';
      return;
    }
    var rect = rb.getBoundingClientRect();
    var spaceBelow = window.innerHeight - rect.bottom - 8;
    var spaceAbove = rect.top - 8;
    thingWindowEl.style.width = rect.width + 'px';
    thingWindowEl.style.left  = rect.left + 'px';
    thingWindowEl.style.right = 'auto';
    if (spaceBelow >= 100 || spaceBelow >= spaceAbove) {
      thingWindowEl.style.top    = (rect.bottom + 4) + 'px';
      thingWindowEl.style.bottom = 'auto';
      thingWindowEl.style.maxHeight = Math.max(spaceBelow, 80) + 'px';
    } else {
      thingWindowEl.style.bottom = (window.innerHeight - rect.top + 4) + 'px';
      thingWindowEl.style.top    = 'auto';
      thingWindowEl.style.maxHeight = Math.max(spaceAbove, 80) + 'px';
    }
    thingWindowEl.style.display = 'block';
  }

  function toggleThingWindow() {
    thingWindowVisible = !thingWindowVisible;
    if (!thingWindowEl) thingWindowEl = createThingWindow();
    if (thingWindowVisible) {
      var ap = _ap();
      if (ap && thingWindowPieces.indexOf(ap) < 0) thingWindowPieces = [ap];
      updateThingWindow();
      positionThingWindow();
    } else {
      thingWindowPieces = [];
      thingWindowEl.style.display = 'none';
      _removeThingPanel();
    }
  }

  function closeThingWindow() {
    thingWindowVisible = false;
    if (thingWindowEl) thingWindowEl.style.display = 'none';
    _removeThingPanel();
    thingWindowPieces = [];
  }

  // Returns the DOM element to render into: thing-panel (runeboard open) or floating thingWindowEl
  function _thingTarget() {
    if (_runeboardOpen()) {
      var dualRow = document.getElementById('dual-grid-row');
      if (dualRow) {
        var kbPanel = document.getElementById('kb-panel');
        if (kbPanel) kbPanel.style.display = 'none';
        var panel = document.getElementById('thing-panel');
        if (!panel) {
          panel = document.createElement('div');
          panel.id = 'thing-panel';
          panel.style.cssText = 'width:100%;box-sizing:border-box;overflow-y:auto;' +
            'color:var(--swatch-grey-10, #E1E1E1);font:11px/1.5 monospace;padding:var(--space-1-5, 6px) var(--space-2, 8px);max-height:40vh;';
          dualRow.appendChild(panel);
        } else {
          panel.style.display = '';
        }
        if (thingWindowEl) thingWindowEl.style.display = 'none';
        return panel;
      }
    }
    if (!thingWindowEl) thingWindowEl = createThingWindow();
    thingWindowEl.style.display = 'block';
    return thingWindowEl;
  }

  function updateThingWindow() {
    if (!thingWindowVisible) return;
    var el = _thingTarget();
    var ap = _ap();
    if (!ap || !ap.currentSolid) {
      el.innerHTML = '<div style="color:var(--swatch-slate-5, #556);">No active Thing</div>';
      return;
    }

    var getPieceColor = window.CS.colors.getPieceColor;
    var solid = ap.currentSolid;
    var html  = '';

    // ── Per-die collapsible sections ──
    var diePieces = thingWindowPieces.length > 0 ? thingWindowPieces : [ap];
    if (diePieces.indexOf(ap) < 0) diePieces = [ap].concat(diePieces);

    for (var twi = 0; twi < diePieces.length; twi++) {
      var twp      = diePieces[twi];
      var twName   = twp.label || (twp.currentSolid ? twp.currentSolid.name : 'Die');
      var twColor  = '#' + ('000000' + getPieceColor(twp).toString(16)).slice(-6);
      var twActive   = twp === ap;
      var twExpanded = twp._twExpanded !== false;
      var twAb     = twp.auraBox;
      var twSolid  = twp.currentSolid;
      var twVol    = twAb ? ((twAb.maxX - twAb.minX) * (twAb.maxY - twAb.minY) * Math.max(twAb.maxZ - twAb.minZ, 0.1)).toFixed(1) : '0';
      var twMass   = twAb ? (twVol * (twp.subdivLevel + 1)).toFixed(1) : '0';

      // Die header
      html += '<div data-die-idx="' + twi + '" style="cursor:pointer;padding:var(--space-1, 4px) var(--space-1-5, 6px);margin-bottom:var(--space-px, 1px);' +
        'background:' + (twActive ? 'rgba(225,225,225,0.08)' : 'transparent') + ';' +
        'border-left:var(--border-thick, 2px) solid ' + (twActive ? twColor : 'transparent') + ';border-radius:var(--radius-sm, 3px);">';
      html += '<div style="display:flex;justify-content:space-between;align-items:center;">';
      html += '<span style="color:' + twColor + ';font-size:var(--font-size-caption, 12px);font-weight:' + (twActive ? 'bold' : 'normal') + ';">';
      html += (twExpanded ? '\u25be ' : '\u25b8 ') + twName;
      html += '</span>';
      if (twp._roll && twp._roll.landedFace >= 0 && !twp._roll.active) {
        var twFace  = twp._roll.landedFace;
        var twFCard = twp.faceCards ? twp.faceCards[twFace] : null;
        html += '<span style="color:' + twColor + ';font-size:var(--font-size-xs, 10px);">\u2684 ' + (twFace + 1);
        if (twFCard && twFCard.title) html += ' ' + twFCard.title.substring(0, 14);
        html += '</span>';
      }
      html += '</div>';
      html += '<div style="color:var(--color-039_34-0_029-285_0, #445);font-size:var(--font-size-xs, 9px);">';
      if (twSolid) html += '{' + twSolid.schlafli.p + ',' + twSolid.schlafli.q + '} ' + twSolid.name + ' \u00b7 ';
      html += 'Vol:' + twVol + ' \u00b7 Mass:' + twMass + ' \u00b7 Sub:' + twp.subdivLevel;
      html += '</div>';
      html += '</div>';

      // Collapsible face list
      if (twExpanded && twSolid) {
        var twNf = twSolid.face_indices.length;
        html += '<div style="padding-left:var(--space-2, 8px);margin-bottom:var(--space-1, 4px);">';
        for (var twfi = 0; twfi < twNf; twfi++) {
          var twSel    = twActive && twfi === twp.selectedFace;
          var isFilled = true;
          if (twp.globData) {
            var fillCount = twp.globData.subu_count || twp.globData.packed_faces || twNf;
            isFilled = twfi < fillCount;
          }
          var twFC  = twp.faceCards ? twp.faceCards[twfi] : null;
          var twFL  = twFC ? twFC.title : (isFilled ? 'Face ' + (twfi + 1) : '\u25cb empty');
          var ftColor = twSel ? '#E1E1E1' : (isFilled ? '#99a' : '#445');

          html += '<div data-die-face="' + twi + '-' + twfi + '" style="padding:var(--space-0-5, 2px) var(--space-1, 4px);cursor:pointer;display:flex;align-items:center;justify-content:space-between;' +
            'border-left:var(--border-thick, 2px) solid ' + (twSel ? twColor : 'transparent') + ';' +
            'background:' + (twSel ? 'rgba(225,225,225,0.1)' : 'transparent') + ';' +
            'color:' + ftColor + ';font-size:var(--font-size-xs, 10px);border-radius:var(--radius-xs, 2px);">';
          html += '<span style="color:var(--swatch-slate-5, #556);font-size:var(--font-size-xs, 9px);margin-right:var(--space-0-5, 3px);">' + (twfi + 1) + '</span>' + twFL;

          if (twSel && twFC && twFC.body) {
            var preview = twFC.body.substring(0, 120);
            if (twFC.body.length > 120) preview += '\u2026';
            html += '<div style="color:var(--swatch-slate-7, #778);font-size:var(--font-size-xs, 10px);margin-top:var(--space-px, 1px);line-height:1.4;padding-left:var(--space-3-5, 14px);">' + preview + '</div>';
          }
          if (twSel && twFC && twFC.ruby) {
            html += '<div style="color:var(--color-065_86-0_042-018_3, #a88);font-size:var(--font-size-xs, 9px);margin-top:var(--space-px, 1px);padding-left:var(--space-3-5, 14px);">\u25c6 ' + twFC.ruby + '</div>';
          }
          html += '</div>';
        }
        html += '</div>';
      }
    }

    // Multi-roll sum
    if (diePieces.length > 1) {
      var sum = 0, anyRolled = false;
      for (var rsi = 0; rsi < diePieces.length; rsi++) {
        var rsp = diePieces[rsi];
        if (rsp._roll && rsp._roll.landedFace >= 0 && !rsp._roll.active) {
          sum += rsp._roll.landedFace + 1; anyRolled = true;
        }
      }
      if (anyRolled) {
        html += '<div style="color:var(--swatch-accent-cyan, #0ff);font-size:var(--font-size-caption, 11px);font-weight:var(--font-weight-bold, bold);margin-top:var(--space-0-5, 2px);padding:var(--space-0-5, 2px) var(--space-1-5, 6px);border-top:var(--border-thin, 1px) solid var(--swatch-slate-2, #223);">';
        html += '\u03a3 Total: ' + sum + '</div>';
      }
    }

    // Navigation hint
    html += '<div style="color:var(--color-039_34-0_029-285_0, #445);font-size:var(--font-size-xs, 9px);margin-top:var(--space-1, 4px);border-top:var(--border-thin, 1px) solid var(--swatch-slate-2, #223);padding-top:var(--space-1, 4px);">';
    html += 'Space roll \u00b7 F view \u00b7 Tab cycle \u00b7 H pin \u00b7 E exit \u00b7 W close \u00b7 R record';
    html += '</div>';

    thingWindowEl = thingWindowEl || createThingWindow(); // keep ref alive
    el.innerHTML = html;

    // Wire die header clicks
    var dieHeaders = el.querySelectorAll('[data-die-idx]');
    dieHeaders.forEach(function(hdr) {
      hdr.addEventListener('click', function() {
        var idx     = parseInt(this.getAttribute('data-die-idx'));
        var diePcs  = thingWindowPieces.length > 0 ? thingWindowPieces : [_ap()];
        var apNow   = _ap();
        if (diePcs.indexOf(apNow) < 0) diePcs = [apNow].concat(diePcs);
        if (!isNaN(idx) && diePcs[idx]) {
          var dp = diePcs[idx];
          if (dp === apNow) {
            dp._twExpanded = dp._twExpanded === false ? true : false;
          } else {
            _ctx.switchActivePiece(dp);
          }
          updateThingWindow();
        }
      });
    });

    // Wire die face clicks
    var dieFaceEls = el.querySelectorAll('[data-die-face]');
    dieFaceEls.forEach(function(el) {
      el.addEventListener('click', function(ev) {
        ev.stopPropagation();
        var parts  = this.getAttribute('data-die-face').split('-');
        var dIdx   = parseInt(parts[0]), fIdx = parseInt(parts[1]);
        var diePcs = thingWindowPieces.length > 0 ? thingWindowPieces : [_ap()];
        var apNow  = _ap();
        if (diePcs.indexOf(apNow) < 0) diePcs = [apNow].concat(diePcs);
        if (diePcs[dIdx]) {
          var dp2 = diePcs[dIdx];
          if (dp2 !== apNow) _ctx.switchActivePiece(dp2);
          dp2.selectedFace = fIdx;
          _ctx.highlightSelectedFace(dp2);
          if (dp2.foldProgress > 0.9 && dp2._solidTransforms) _ctx.rotateFaceUp(dp2, fIdx);
          updateThingWindow();
        }
      });
    });

    // Wire action buttons (tw-btn — currently generated by wisp menu, kept for compat)
    var twBtnEls = el.querySelectorAll('.tw-btn');
    twBtnEls.forEach(function(btn) {
      btn.onmouseover = function() { btn.style.background = 'rgba(255,255,255,0.06)'; };
      btn.onmouseout  = function() { btn.style.background = 'transparent'; };
      btn.onclick = function() {
        var action = btn.getAttribute('data-action');
        var p = _ap();
        if (!p) return;
        if (action === 'smash') { _ctx.smashDie(p); }
        else if (action === 'enter') { _ctx.enterDie(p); }
        else if (action === 'exit')  { _ctx.exitEnteredDie(); }
        else if (action === 'gaze')  { _ctx.gazeDie(p); }
        else if (action === 'set-deck') { _ctx.setDeck(p); }
        else if (action === 'fold-toggle') {
          if (!p.folding) { p.folding = true; p.foldDir = p.foldProgress > 0.5 ? -1 : 1; }
          else { p.foldDir = -p.foldDir; }
        } else if (action === 'fold-flip') {
          p.foldInside = !p.foldInside;
          if (p.foldProgress > 0) window.CS.dice.applyFold(p, p.foldProgress);
        } else if (action === 'toggle-lock') {
          p.auraLocked = !p.auraLocked;
          _ctx.updateAuraBox(p);
        } else if (action === 'toggle-mylar') {
          p.showMylar = !p.showMylar;
          if (p.showMylar && p.currentSolid && p.layoutData) {
            _ctx.buildMylarSheets(p, p.currentSolid, p.layoutData);
            _ctx.buildMylarHandles(p, p.currentSolid, p.layoutData);
          } else {
            _ctx.clearGroup(p.mylarGroup);
            p.mylarHandles.forEach(function(h) { p.root.remove(h.group); });
            p.mylarHandles = [];
          }
        }
        _ctx.updateAuraBox(p);
        updateThingWindow();
      };
    });
  }

  // ── Export ────────────────────────────────────────────────
  window.CS.ui = {
    init: function(ctx) { _ctx = ctx; },
    // WispMenu
    showWispMenu:      showWispMenu,
    hideWispMenu:      hideWispMenu,
    positionWispMenu:  positionWispMenu,
    updateWispMenu:    updateWispMenu,
    isWispMenuVisible: function() { return wispMenuVisible; },
    setWispMenuMode:   function(m) { wispMenuMode = m; },
    // Hovercard
    showFaceCard:   showFaceCard,
    showHandleCard: showHandleCard,
    showBoxCard:    showBoxCard,
    hideHovercard:  hideHovercard,
    // ThingWindow
    toggleThingWindow:   toggleThingWindow,
    updateThingWindow:   updateThingWindow,
    positionThingWindow: positionThingWindow,
    closeThingWindow:    closeThingWindow,
    // State accessors for orchestrator
    getThingWindowVisible: function()  { return thingWindowVisible; },
    getThingWindowPieces:  function()  { return thingWindowPieces; },
    setThingWindowPieces:  function(v) { thingWindowPieces = v; },
  };

  console.log('\u25c7 cs-ui loaded');
})();
```
