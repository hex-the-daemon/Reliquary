---
Name: "runeboard"
Kind: "chip"
Mark:
  type: "vanilla_js"
  category: "init"
  content_type: "application/javascript"
  complexity_level: "module"
Data:
  load_order: 120
Access:
  tags:
    - "portal"
    - "init"
    - "runeboard"
    - "ui"
    -
      visibility: "public"
  visibility: "public"
Link:
  amulet:
    - "0b67eea6-7b9d-4cfa-8dda-7e80a4332b30"
  summoner: "portal"
Loc:
  world:
    - "portal"
    - "cosmostack"
---

# runeboard

Floppy extracted from hexlet's live chip (5b578398-3f13-495a-ab67-13e56050b1e5) on 2026-12-02 -- the exact body
hexlet serves at `/init/chips/runeboard.js`. Source title: Runeboard UI rendering, grid navigation, tap detection

```javascript
 /* init-runeboard.js - Runeboard UI rendering and navigation
  * Extracted from init-shell monolith - Day 00192
  * Requires: init-state.js (hexcube, SETS, placementMode, etc.)
  * Provides: renderBothGrids, updateAddressIndicator, etc.
  */

 // =============================================
 // HEADER RENDERING
 // =============================================

 function getModeGlyph(mode) {
     if (mode === "web-vessel") {
         if (currentToken) return "🜂";
         if (currentState !== "GHOST") return "🜁";
         return "🜄";
     } else {
         if (currentState === "PRESENCE") return "🜂";
         if (currentState === "THRESHOLD") return "🜃";
         if (currentState === "VOID") return "🜁";
         return "🜄";
     }
 }

 function getModeState(mode) {
     if (mode === "web-vessel") {
         if (currentToken) return "presence";
         if (currentState !== "GHOST") return "void";
         return "ghost";
     } else {
         if (currentState === "PRESENCE") return "presence";
         if (currentState === "THRESHOLD") return "threshold";
         if (currentState === "VOID") return "void";
         return "ghost";
     }
 }

 function renderHeaderSegments() {
     // Status indicators moved to wand bottom diagonals
     // Header segments now empty (or can be used for other UI)
     var headerSegments = document.getElementById("header-segments");
     if (headerSegments) { headerSegments.innerHTML = '<span class="runeboard-title">HexOS Portal</span>'; }
 }

 // =============================================
 // GLYPH INPUT
 // =============================================

 function insertGlyph(glyph) {
     var composeInput = document.getElementById("compose-input");
     if (!composeInput) return;
     var start = composeInput.selectionStart;
     var end = composeInput.selectionEnd;
     var text = composeInput.value;
     composeInput.value = text.substring(0, start) + glyph + text.substring(end);
     composeInput.selectionStart = composeInput.selectionEnd = start + glyph.length;
     composeInput.focus();
     composeInput.dispatchEvent(new Event("input", { bubbles: true }));
 }

 // =============================================
 // WAND RUNES
 // =============================================

 var WAND_RUNES = [
     { glyph: "□", name: "state", action: "toggle-state" },
     { glyph: "▲", name: "fire", sacred: true, wandGlyph: true },
     { glyph: "△", name: "mode", action: "toggle-mode" },
     { glyph: "○", name: "bin0", sacred: true, wandGlyph: true },
     { glyph: "△", name: "air", sacred: true, wandGlyph: true },
     { glyph: "●", name: "bin1", sacred: true, wandGlyph: true },
     { glyph: "!", name: "web", sacred: true, wandGlyph: true },
     { glyph: "▼", name: "earth", sacred: true, wandGlyph: true },
     { glyph: "/", name: "portal", sacred: true, wandGlyph: true }
 ];

 // =============================================
 // DUAL GRID RENDERING
 // =============================================

 function renderBothGrids() {
     renderWandGrid();
     renderHexcubeGrid();
     updateGridFocus();
     updateAddressIndicator();
     updateRuneBoardPlate();
 }

 function renderWandGrid() {
     var html = "";
     WAND_RUNES.forEach(function(rune, index) {
  var swatch = window.swatch || function (n) { return getComputedStyle(document.documentElement).getPropertyValue('--swatch-' + n).trim(); };
         html += renderWandRune(rune, index);
     });
     document.getElementById("wand-grid").innerHTML = html;
     bindWandClicks();
 }

 function renderWand() { renderWandGrid(); }

 function renderHexcubeGrid() {
     var level = hexcubeZoom.level;
     var levelOrder = ['array', 'hc', 'cube', 'cluster', 'set', 'node'];
     var currentIdx = levelOrder.indexOf(level);
     var hasParent = currentIdx > 0;
     var parentLevel = hasParent ? levelOrder[currentIdx - 1] : null;
     var parentPos = parentLevel ? hexcube[parentLevel] : [0, 0];

     if (level === 'node') {
         var html = '<div class="hexcube-grid" id="hexcube-grid">';
         var set = getCurrentSet();
         var runes = set.runes || [];
         runes.forEach(function(rune, index) {
             html += renderHexcubeRune(rune, index);
         });
         html += '</div>';
         document.getElementById("rune-viewport").innerHTML = html;
         bindHexcubeClicks();
         return;
     }

     if (level === 'array') {
         var html = '<div class="hexcube-grid" id="hexcube-grid">';
         var currentPos = hexcube[level];
         var levelColorClass = 'nav-cube';

         for (var y = 1; y >= -1; y--) {
             for (var x = -1; x <= 1; x++) {
                 var isSelected = placementMode.active && (x === currentPos[0] && y === currentPos[1]);
                 var elemAddr = ELEM[String(x)] + ELEM[String(y)];
                 var classes = 'rune rune-nav ' + levelColorClass + (isSelected ? ' rune-selected' : '');
                 html += '<div class="' + classes + '" data-nav-x="' + x + '" data-nav-y="' + y + '" data-level="' + level + '">';
                 html += '<span class="nav-glyph">' + elemAddr + '</span>';
                 html += '</div>';
             }
         }
         html += '</div>';
         document.getElementById("rune-viewport").innerHTML = html;
         bindHexcubeClicks();
         return;
     }

     var grandchildLevel = {
         'array': 'cube', 'hc': 'cluster', 'cube': 'set', 'cluster': 'node', 'set': 'node'
     }[level];

     var levelColorClass = {
         'hc': 'nav-hexcube', 'cube': 'nav-cube', 'cluster': 'nav-cluster',
         'set': 'nav-set', 'node': 'nav-node'
     }[grandchildLevel] || '';

     var currentPos = hexcube[level];

     var html = '<div class="hexcube-mega-grid" id="hexcube-mega-grid">';

     for (var py = 1; py >= -1; py--) {
         for (var px = -1; px <= 1; px++) {
             var isCurrent = (px === parentPos[0] && py === parentPos[1]);
             var sectionClass = 'hexcube-section' + (isCurrent ? ' current-section' : '');
             html += '<div class="' + sectionClass + '" data-section-x="' + px + '" data-section-y="' + py + '">';

             for (var y = 1; y >= -1; y--) {
                 for (var x = -1; x <= 1; x++) {
                     var isSelected = placementMode.active && isCurrent && (x === currentPos[0] && y === currentPos[1]);
                     var elemAddr = ELEM[String(x)] + ELEM[String(y)];
                     var classes = 'rune rune-nav ' + levelColorClass + (isSelected ? ' rune-selected' : '');

                     html += '<div class="' + classes + '" data-nav-x="' + x + '" data-nav-y="' + y + '" data-level="' + level + '" data-section-x="' + px + '" data-section-y="' + py + '">';
                     html += '<span class="nav-glyph">' + elemAddr + '</span>';
                     html += '</div>';
                 }
             }

             html += '</div>';
         }
     }

     html += '</div>';
     document.getElementById("rune-viewport").innerHTML = html;

     positionMegaGrid(parentPos[0], parentPos[1], false);
     bindHexcubeClicks();
 }

 function positionMegaGrid(px, py, animate) {
     var megaGrid = document.getElementById("hexcube-mega-grid");
     if (!megaGrid) return;

     var translateX = ((px + 1) / 3) * -100;
     var translateY = ((1 - py) / 3) * -100;

     if (!animate) {
         megaGrid.style.transition = 'none';
     } else {
         megaGrid.style.transition = 'transform 0.25s ease-out';
     }

     megaGrid.style.transform = 'translate(' + translateX + '%, ' + translateY + '%)';

     var sections = megaGrid.querySelectorAll('.hexcube-section');
     sections.forEach(function(section) {
         var sx = parseInt(section.dataset.sectionX);
         var sy = parseInt(section.dataset.sectionY);
         section.classList.toggle('current-section', sx === px && sy === py);
     });

     if (!animate) {
         megaGrid.offsetHeight;
         megaGrid.style.transition = '';
     }
 }

 function updateGridFocus() {
     var wandGrid = document.getElementById("wand-grid");
     var runeCube = document.getElementById("rune-cube");
     var dualRow = document.getElementById("dual-grid-row");

     if (wandGrid) wandGrid.classList.toggle("focused", gridFocus === "wand");
     if (runeCube) runeCube.classList.toggle("focused", gridFocus === "hexcube");
     if (dualRow) dualRow.classList.toggle("swapped", gridSwapped);
 }

 function toggleGridFocus() {
     gridFocus = gridFocus === "wand" ? "hexcube" : "wand";
     updateGridFocus();
 }

 function swapGridPositions() {
     gridSwapped = !gridSwapped;
     updateGridFocus();
 }

 function renderRuneGrid() { renderBothGrids(); }
 function renderRunes() { renderRuneGrid(); }

 // =============================================
 // RUNE RENDERING
 // =============================================

 function getRuneValue(rune, prop) {
     var val = rune[prop];
     return typeof val === "function" ? val() : val;
 }

 function renderWandRune(rune, index) {
     var glyph = rune.glyph;
     var classes = "rune rune-sacred";

     // Bottom diagonals (index 6 = web, index 8 = portal)
     // Fire mode: show ! and / for input (inserts glyph)
     // Air mode: show status indicators (connection state)
     // Earth mode: show status indicators + clickable to open Portal Rune drawers
     if (index === 6) {
         if (boardMode === 1) {
             glyph = "!";
         } else {
             // Air & Earth mode: Show web-vessel status glyph
             glyph = getModeGlyph("web-vessel");
             classes += " status-indicator " + getModeState("web-vessel");
             if (boardMode === -1) {
                 // Earth mode: Also make it a portal rune launcher
                 classes += " portal-rune portal-web";
             }
         }
     } else if (index === 8) {
         if (boardMode === 1) {
             glyph = "/";
         } else {
             // Air & Earth mode: Show portal status glyph
             glyph = getModeGlyph("portal");
             classes += " status-indicator " + getModeState("portal");
             if (boardMode === -1) {
                 // Earth mode: Also make it a portal rune launcher
                 classes += " portal-rune portal-terminal";
             }
         }
     }

     if (rune.disabled) classes += " rune-disabled";
     if (rune.action) {
         classes += " rune-action";
         if (rune.action === "toggle-state") {
             var stateGlyphs = { "-1": "▼", "0": "△", "1": "▲" };
             var stateClasses = { "-1": "state-sealed", "0": "state-active", "1": "state-potential" };
             glyph = stateGlyphs[String(hexcube.state)] || "△";
             classes += " " + (stateClasses[String(hexcube.state)] || "state-active");
             if (hexcube.state !== 0) classes += " active";
         }
         if (rune.action === "toggle-mode") {
             var modeGlyphs = { "-1": "▼", "0": "△", "1": "▲" };
             var modeClasses = { "-1": "mode-earth", "0": "mode-air", "1": "mode-fire" };
             glyph = modeGlyphs[String(boardMode)] || "△";
             classes += " " + (modeClasses[String(boardMode)] || "mode-air");
             if (boardMode !== 0) classes += " active";
         }
     }

     var isDpad = [1, 3, 5, 7].indexOf(index) !== -1;
     var isAir = index === 4;

     if (rune.wandGlyph && (isDpad || isAir)) {
         var level = hexcubeZoom.level;

         if (isDpad) {
             var childLevel = { 'array': 'hc', 'hc': 'cube', 'cube': 'cluster', 'cluster': 'set', 'set': 'node' }[level];
             var wandColorClass = { 'hc': 'nav-hexcube', 'cube': 'nav-cube', 'cluster': 'nav-cluster', 'set': 'nav-set', 'node': 'nav-node' }[childLevel] || '';
             if (wandColorClass) classes += ' ' + wandColorClass;
         } else if (isAir) {
             var parentLevel = { 'array': 'array', 'hc': 'array', 'cube': 'hc', 'cluster': 'cube', 'set': 'cluster', 'node': 'set' }[level];
             var airColorClass = { 'array': 'nav-array', 'hc': 'nav-hexcube', 'cube': 'nav-cube', 'cluster': 'nav-cluster', 'set': 'nav-set' }[parentLevel] || '';
             if (airColorClass) classes += ' ' + airColorClass;
         }
     }

     var dataAttrs = 'data-index="' + index + '"';
     dataAttrs += ' data-name="' + (rune.name || glyph) + '"';
     if (rune.action) dataAttrs += ' data-action="' + rune.action + '"';
     if (rune.wandGlyph) dataAttrs += ' data-glyph="' + glyph + '"';

     var glyphIds = {
         "□": "wand-state", "▲": "wand-fire", "·": "wand-reserved",
         "○": "wand-bin0", "△": "wand-air", "●": "wand-bin1",
         "!": "wand-bang", "▼": "wand-earth", "/": "wand-slash"
     };
     var idAttr = glyphIds[glyph] ? ' id="' + glyphIds[glyph] + '"' : "";

     return '<div class="' + classes + '"' + idAttr + ' ' + dataAttrs + '><span class="glyph">' + glyph + '</span></div>';
 }

 function renderHexcubeRune(rune, index) {
     var name = getRuneValue(rune, "name");
     var text = getRuneValue(rune, "text") || "";
     var input = getRuneValue(rune, "input");
     var immediate = input === null || (!input && rune.immediate);
     var glyph = rune.glyph;

     var classes = "rune";

     if (rune.nav) classes += " rune-nav";
     else if (rune.sacred) classes += " rune-sacred";
     if (rune.disabled) classes += " rune-disabled";
     if (rune.action) {
         classes += " rune-action";
         if (rune.action === "toggle-state" && hexcube.state !== 0) classes += " active";
     }
     if (!rune.sacred && !rune.nav && !rune.disabled && !rune.action) {
         if (immediate) classes += " rune-fire";
         else if (input) classes += " rune-chip";
     }

     var dataAttrs = 'data-index="' + index + '"';
     dataAttrs += ' data-name="' + escapeHtml(name) + '"';
     if (rune.action) dataAttrs += ' data-action="' + rune.action + '"';
     if (text) dataAttrs += ' data-text="' + escapeHtml(text) + '"';
     if (immediate) dataAttrs += ' data-immediate="true"';
     if (input) dataAttrs += ' data-input="' + input + '"';
     if (rune.nav) dataAttrs += ' data-nav="' + rune.nav + '"';

     return '<div class="' + classes + '" ' + dataAttrs + '><span class="glyph">' + glyph + '</span></div>';
 }

 function escapeHtml(text) {
     var div = document.createElement("div");
     div.textContent = text;
     return div.innerHTML;
 }

 // =============================================
 // RUNE NAME DISPLAY
 // =============================================

 function showRuneName(name) {
     var addrRune = document.getElementById("addr-rune");
     if (addrRune) addrRune.textContent = name;
 }

 function hideRuneName() {
     var addrRune = document.getElementById("addr-rune");
     if (addrRune) addrRune.textContent = "";
 }

 function bindRuneHover(el) {
     var name = el.dataset.name || el.dataset.glyph || "";
     if (!name) return;

     el.addEventListener("mouseenter", function() { showRuneName(name); });
     el.addEventListener("mouseleave", function() { hideRuneName(); });
 }

 // =============================================
 // CLICK HANDLERS
 // =============================================

 // Wand position to hexcube coordinate mapping (3x3 grid)
 // Index: [0][1][2]  →  Coords: [-1,+1][0,+1][+1,+1]
 //        [3][4][5]              [-1, 0][0, 0][+1, 0]
 //        [6][7][8]              [-1,-1][0,-1][+1,-1]
 var WAND_TO_HEXCUBE = [
     [-1, 1],  [0, 1],  [1, 1],
     [-1, 0],  [0, 0],  [1, 0],
     [-1, -1], [0, -1], [1, -1]
 ];

 function bindWandClicks() {
     document.querySelectorAll("#wand-grid .rune").forEach(function(el, index) {
         bindRuneHover(el);

         el.addEventListener("click", function() {
             if (el.classList.contains("rune-disabled")) return;

             gridFocus = "wand";
             updateGridFocus();

             // Actions always work regardless of mode
             if (el.dataset.action) {
                 if (el.dataset.action === "toggle-state") toggleState();
                 if (el.dataset.action === "toggle-mode") toggleBoardMode();
                 return;
             }

             // Bottom diagonals (index 6 = !, index 8 = /)
             // Fire mode: fall through to input handling
             // Air mode: toggle between web-vessel and portal connection states
             // Earth mode: open Portal Rune drawers (! = web commands, / = terminal commands)
             var runeIndex = parseInt(el.dataset.index);
             if ((runeIndex === 6 || runeIndex === 8) && boardMode !== 1) {
                 if (boardMode === -1) {
                     // Earth mode: Open Portal Rune drawer
                     var drawerType = runeIndex === 6 ? "portal-web" : "portal-terminal";
                     if (typeof openDrawer === 'function') {
                         openDrawer(drawerType);
                     }
                 } else {
                     // Air mode: Toggle connection mode
                     var targetMode = runeIndex === 6 ? "web-vessel" : "portal";
                     if (currentMode !== targetMode) {
                         currentMode = targetMode;
                         if (typeof vesselLine === 'function') {
                             vesselLine("🔄 Mode: " + targetMode);
                         }
                     }
                 }
                 return;
             }

             // Earth mode (-1): D-pad moves box lids, center zooms out
             if (boardMode === -1 && el.dataset.glyph) {
                 var glyph = el.dataset.glyph;
                 var levelOrder = ['node', 'set', 'cluster', 'cube', 'hc', 'array'];
                 var currentIdx = levelOrder.indexOf(hexcubeZoom.level);
                 var parentLevel = (currentIdx < levelOrder.length - 1) ? levelOrder[currentIdx + 1] : levelOrder[currentIdx];

                 // Center (△) = zoom out one level
                 if (glyph === "△") {
                     if (typeof viewZoomOut === 'function') {
                         viewZoomOut();
                     }
                     return;
                 }

                 // D-pad movement for lids
                 var dx = 0, dy = 0;
                 if (glyph === "▲") dy = 1;       // Up
                 else if (glyph === "▼") dy = -1; // Down
                 else if (glyph === "○") dx = -1; // Left
                 else if (glyph === "●") dx = 1;  // Right
                 else return; // Not a d-pad button, fall through

                 var pair = hexcube[parentLevel];
                 var oldX = pair[0], oldY = pair[1];
                 pair[0] = Math.max(-1, Math.min(1, pair[0] + dx));
                 pair[1] = Math.max(-1, Math.min(1, pair[1] + dy));

                 if (pair[0] !== oldX || pair[1] !== oldY) {
                     renderBothGrids();
                     if (typeof startAddressTypewriter === 'function') startAddressTypewriter();
                     if (worldState.active && typeof updateHexcubeGeometry === 'function') {
                         updateHexcubeGeometry();
                     }
                     if (typeof vesselLine === 'function' && typeof buildAddressPath === 'function') {
                         vesselLine(buildAddressPath(true));
                     }
                 }
                 return;
             }

             if (el.dataset.glyph) {
                 handleWandTap(el.dataset.glyph, el);
             }
         });
     });
 }

 function bindHexcubeClicks() {
     document.querySelectorAll("#hexcube-grid .rune, #hexcube-mega-grid .rune").forEach(function(el) {
         bindRuneHover(el);

         if (el.dataset.navX !== undefined && el.dataset.navY !== undefined) {
             el.addEventListener("mouseenter", function() {
                 var level = el.dataset.level;
                 var x = parseInt(el.dataset.navX);
                 var y = parseInt(el.dataset.navY);
                 showAddressPreview(level, x, y);
             });
             el.addEventListener("mouseleave", function() {
                 hideAddressPreview();
             });
         }

         function selectPosition(el) {
             var level = el.dataset.level;
             var x = parseInt(el.dataset.navX);
             var y = parseInt(el.dataset.navY);

             if (el.dataset.sectionX !== undefined && el.dataset.sectionY !== undefined) {
                 var sectionX = parseInt(el.dataset.sectionX);
                 var sectionY = parseInt(el.dataset.sectionY);
                 var levelOrder = ['array', 'hc', 'cube', 'cluster', 'set', 'node'];
                 var currentIdx = levelOrder.indexOf(level);
                 if (currentIdx > 0) {
                     var parentLevel = levelOrder[currentIdx - 1];
                     var currentSection = hexcube[parentLevel];
                     if (sectionX !== currentSection[0] || sectionY !== currentSection[1]) {
                         hexcube[parentLevel] = [sectionX, sectionY];
                         positionMegaGrid(sectionX, sectionY, true);
                     }
                 }
             }

             hexcube[level] = [x, y];
             updateMegaGridSelection();
             startAddressTypewriter();
             if (worldState.active && typeof renderHexcubeWorld === 'function') {
                 renderHexcubeWorld();
             }

             return { level: level, x: x, y: y };
         }

         el.addEventListener("click", function() {
             if (el.classList.contains("rune-disabled")) return;
             if (el.dataset.longPressed === "true") return;

             gridFocus = "hexcube";
             updateGridFocus();

             if (el.dataset.navX !== undefined && el.dataset.navY !== undefined) {
                 // Get position data without navigating yet
                 var level = el.dataset.level;
                 var x = parseInt(el.dataset.navX);
                 var y = parseInt(el.dataset.navY);
                 var glyphPair = ELEM[String(x)] + ELEM[String(y)];

                 var levelNames = {
                     'set': '📍 Set', 'cluster': '🧊 Cluster', 'cube': '🜃 Cube',
                     'hc': '⬡ HexCube', 'array': '🌌 Array'
                 };

                 // Fire mode (1): Input ONLY - type elemental glyphs, no navigation
                 if (boardMode === 1) {
                     insertGlyph(glyphPair);
                     return;
                 }

                 // Earth mode (-1): Select position and drill down (open box lid)
                 if (boardMode === -1) {
                     selectPosition(el);  // Select this position
                     // Drill down one level (viewZoomIn handles 3D world and outputs path)
                     if (typeof viewZoomIn === 'function') {
                         viewZoomIn();
                     }
                     return;
                 }

                 // Air mode (0): Navigate - move through 3D world
                 selectPosition(el);  // Full navigation
                 if (typeof sync3DToHexcube === 'function') sync3DToHexcube();
                 if (typeof vesselLine === 'function' && typeof buildAddressPath === 'function') {
                     vesselLine(buildAddressPath(true));
                 }
                 return;
             }

             if (el.dataset.nav) {
                 var nav = el.dataset.nav;
                 switch (nav) {
                     case "up": shiftSurface(0, 1); break;
                     case "down": shiftSurface(0, -1); break;
                     case "left": shiftSurface(-1, 0); break;
                     case "right": shiftSurface(1, 0); break;
                     case "center": hexcube.set = [0, 0]; renderBothGrids(); break;
                 }
                 return;
             }

             if (el.dataset.action) {
                 if (el.dataset.action === "toggle-state") toggleState();
                 return;
             }

             var text = el.dataset.text || "";
             var isImmediate = el.dataset.immediate === "true";
             var inputType = el.dataset.input;

             console.log("🎯 Rune click:", { text: text, immediate: isImmediate, input: inputType });

             if (isImmediate && text) {
                 if (text.startsWith("!")) {
                     if (typeof routeCommand === 'function') routeCommand(text);
                 } else if (text.startsWith("open ")) {
                     window.open(text.substring(5), "_blank");
                 } else {
                     if (typeof sendToTerminal === 'function') sendToTerminal(text);
                 }
             } else if (inputType && text) {
                 if (typeof stopTyping === 'function') stopTyping();
                 if (typeof insertWithChip === 'function') insertWithChip(text, inputType, !text.startsWith("!"));
             } else if (text) {
                 if (typeof insertAtCursor === 'function') insertAtCursor(text);
             }
         });
     });
 }

 function bindContainerClicks() { }

 function updateMegaGridSelection() {
     var megaGrid = document.getElementById("hexcube-mega-grid");
     if (!megaGrid) return;

     var level = hexcubeZoom.level;
     var currentPos = hexcube[level];

     var oldSelected = megaGrid.querySelector('.rune-selected');
     if (oldSelected) oldSelected.classList.remove('rune-selected');

     if (!placementMode.active) return;

     var currentSection = megaGrid.querySelector('.current-section');
     if (currentSection) {
         var runes = currentSection.querySelectorAll('.rune-nav');
         runes.forEach(function(rune) {
             var rx = parseInt(rune.dataset.navX);
             var ry = parseInt(rune.dataset.navY);
             if (rx === currentPos[0] && ry === currentPos[1]) {
                 rune.classList.add('rune-selected');
             }
         });
     }
 }

 // =============================================
 // NAVIGATION FUNCTIONS
 // =============================================

 function clamp(val, min, max) {
     return Math.max(min, Math.min(max, val));
 }

 function toggleState() {
     // Calculate new state in cycle: Air(0) → Fire(1) → Earth(-1) → Air(0)
     var newState;
     if (hexcube.state === 0) newState = 1;
     else if (hexcube.state === 1) newState = -1;
     else newState = 0;

     // Use transitionState to handle segmentation logic
     // - At first zoom level or same state: just changes state
     // - At deeper levels: seals current segment, creates new segment
     hexcube.transitionState(newState);

     updateStateButton();
     renderBothGrids();
     updateAddressIndicator();

     // Output state-path format
     var stateNames = { "-1": "▼ Earth", "0": "△ Air", "1": "▲ Fire" };
     if (typeof vesselLine === 'function') {
         var statePath = typeof toStatePath === 'function' ? toStatePath() : '';
         if (hexcube.segments.length > 1) {
             // Multi-segment path - show full state-path
             vesselLine("🜃 " + stateNames[String(hexcube.state)] + " → " + statePath);
         } else {
             // Single segment - show simpler output
             vesselLine("🜃 State: " + stateNames[String(hexcube.state)]);
         }
     }
 }

 function toggleBoardMode() {
     if (boardMode === 0) boardMode = 1;
     else if (boardMode === 1) boardMode = -1;
     else boardMode = 0;
     renderWand();
     updateRuneBoardPlate();
     var modeNames = { "-1": "▼ Earth", "0": "△ Air", "1": "▲ Fire" };
     var modeActions = { "-1": "box lids", "0": "navigate", "1": "input" };
     if (typeof vesselLine === 'function') {
         vesselLine("🎯 Mode: " + modeNames[String(boardMode)] + " — " + modeActions[String(boardMode)]);
     }
 }

 function updateRuneBoardPlate() {
     var dualRow = document.getElementById("dual-grid-row");
     if (!dualRow) return;

     // Apply state class directly to dual-grid-row (background is the plate)
     dualRow.classList.remove("rb-state-fire", "rb-state-air", "rb-state-earth");
     if (boardMode === 1) {
         dualRow.classList.add("rb-state-fire");
     } else if (boardMode === -1) {
         dualRow.classList.add("rb-state-earth");
     } else {
         dualRow.classList.add("rb-state-air");
     }
 }

 function shiftSet(dx, dy) {
     var old = hexcube.set.slice();
     hexcube.set[0] = clamp(hexcube.set[0] + dx, -1, 1);
     hexcube.set[1] = clamp(hexcube.set[1] + dy, -1, 1);
     if (hexcube.set[0] !== old[0] || hexcube.set[1] !== old[1]) {
         renderBothGrids();
         updateAddressIndicator();
         if (typeof sync3DToHexcube === 'function') sync3DToHexcube();
         var setName = getCurrentSet().name;
         if (typeof vesselLine === 'function') {
             vesselLine("📍 Set: " + setName + " (" + getCurrentSetKey() + ")");
         }
     }
 }

 function shiftCluster(dx, dy) {
     var old = hexcube.cluster.slice();
     hexcube.cluster[0] = clamp(hexcube.cluster[0] + dx, -1, 1);
     hexcube.cluster[1] = clamp(hexcube.cluster[1] + dy, -1, 1);
     if (hexcube.cluster[0] !== old[0] || hexcube.cluster[1] !== old[1]) {
         renderBothGrids();
         updateAddressIndicator();
         if (typeof sync3DToHexcube === 'function') sync3DToHexcube();
         var planeGlyph = ELEM[String(hexcube.cluster[1])];
         var planeName = { '▼': 'Earth', '△': 'Air', '▲': 'Fire' }[planeGlyph];
         if (typeof vesselLine === 'function') {
             vesselLine("🔮 Cluster: " + pairToElem(hexcube.cluster) + " (" + planeName + " plane)");
         }
     }
 }

 function shiftCube(dx, dy) {
     var old = hexcube.cube.slice();
     hexcube.cube[0] = clamp(hexcube.cube[0] + dx, -1, 1);
     hexcube.cube[1] = clamp(hexcube.cube[1] + dy, -1, 1);
     if (hexcube.cube[0] !== old[0] || hexcube.cube[1] !== old[1]) {
         renderBothGrids();
         updateAddressIndicator();
         if (typeof vesselLine === 'function') {
             vesselLine("🜃 Cube: " + pairToElem(hexcube.cube));
         }
     }
 }

 function shiftSurface(dx, dy) { shiftSet(dx, dy); }
 function shiftPlane(dz) { shiftCluster(0, dz); }

 function updateStateButton() {
     var btn = document.getElementById("wand-state");
     if (!btn) return;
     var stateGlyphs = { "-1": "▼", "0": "△", "1": "▲" };
     var stateClasses = { "-1": "state-sealed", "0": "state-active", "1": "state-potential" };

     var glyphEl = btn.querySelector('.glyph');
     if (glyphEl) {
         glyphEl.textContent = stateGlyphs[String(hexcube.state)] || "△";
     } else {
         btn.textContent = stateGlyphs[String(hexcube.state)] || "△";
     }

     btn.classList.remove("state-sealed", "state-active", "state-potential");
     btn.classList.add(stateClasses[String(hexcube.state)] || "state-active");
     btn.classList.toggle("active", hexcube.state !== 0);
 }

 // =============================================
 // ADDRESS INDICATOR
 // =============================================

 var LEVEL_LABELS = ['State', 'Array', 'HexCube', 'Cube', 'Cluster', 'Set', 'Node'];
 var LEVEL_COLORS = [swatch('ui-f1c40f'), swatch('terminal-cursor'), swatch('ui-9b59b6'), swatch('ui-27ae60'), swatch('ache-identity'), swatch('ui-e74c3c'), swatch('ui-3498db')];
 // State colors match RuneBoard mode colors: Earth=blue, Air=white, Fire=orange
 var STATE_COLORS = { "▼": swatch('ui-6495ed'), "△": swatch('terminal-cursor'), "▲": swatch('ui-ff8c00'), "T": swatch('ui-6495ed'), "0": swatch('terminal-cursor'), "1": swatch('ui-ff8c00') };

 var addressTypewriter = {
     isTypingGlyph: true,
     timer: null,
     hovering: false
 };

 function updateAddressIndicator() {
     // Immediately update border color and re-render grid
     updateSurfaceIndicatorBorder();
     renderAddressGrid(addressTypewriter.isTypingGlyph);
 }

 function updatePlaneIndicator() { updateAddressIndicator(); }

 function buildAddressPath(useGlyph, previewLevel, previewPos) {
     function toGlyph(v) { return { "-1": "▼", "0": "△", "1": "▲" }[String(v)] || "△"; }
     function toDecimal(v) { return { "-1": "T", "0": "0", "1": "1" }[String(v)] || "0"; }
     function formatPair(pair, asGlyph) {
         if (asGlyph) return toGlyph(pair[0]) + toGlyph(pair[1]);
         return toDecimal(pair[0]) + toDecimal(pair[1]);
     }

     var levelOrder = ['array', 'hc', 'cube', 'cluster', 'set', 'node'];
     var currentLevel = hexcubeZoom.level;
     var currentIdx = levelOrder.indexOf(currentLevel);

     var stateStr = useGlyph ? toGlyph(hexcube.state) : toDecimal(hexcube.state);
     var arrayStr = formatPair(hexcube.array, useGlyph);
     var parts = [stateStr, arrayStr];

     for (var i = 1; i <= currentIdx; i++) {
         var lvl = levelOrder[i];
         var pos = hexcube[lvl];
         if (previewLevel && lvl === previewLevel && previewPos) pos = previewPos;
         if (pos) parts.push(formatPair(pos, useGlyph));
     }

     return parts.join(" › ");
 }

 function buildAddressData(useGlyph) {
     function toGlyph(v) { return { "-1": "▼", "0": "△", "1": "▲" }[String(v)] || "△"; }
     function toDecimal(v) { return { "-1": "T", "0": "0", "1": "1" }[String(v)] || "0"; }
     function formatPair(pair, asGlyph) {
         if (asGlyph) return toGlyph(pair[0]) + toGlyph(pair[1]);
         return toDecimal(pair[0]) + toDecimal(pair[1]);
     }

     var levelOrder = ['array', 'hc', 'cube', 'cluster', 'set', 'node'];
     var currentLevel = hexcubeZoom.level;
     var currentIdx = levelOrder.indexOf(currentLevel);

     var data = [];

     // State - always show
     var stateStr = useGlyph ? toGlyph(hexcube.state) : toDecimal(hexcube.state);
     data.push({ path: stateStr, label: LEVEL_LABELS[0], color: STATE_COLORS[stateStr] || LEVEL_COLORS[0] });

     // Array - always show
     data.push({ path: formatPair(hexcube.array, useGlyph), label: LEVEL_LABELS[1], color: LEVEL_COLORS[1] });

     // All other levels - show glyph only if at or past that level
     for (var i = 1; i < levelOrder.length; i++) {
         var lvl = levelOrder[i];
         var pos = hexcube[lvl];
         var hasValue = i <= currentIdx && pos;
         var pathStr = hasValue ? formatPair(pos, useGlyph) : '';
         data.push({ path: pathStr, label: LEVEL_LABELS[i + 1], color: LEVEL_COLORS[i + 1] });
     }

     return data;
 }

 function renderAddressGrid(useGlyph) {
     var grid = document.getElementById("addr-grid");
     if (!grid) return;

     // Check if we have multiple segments (state-path)
     if (typeof _hexcubeSegments !== 'undefined' && _hexcubeSegments.length > 1) {
         // Multi-segment: use stacked state-path format
         renderStatePathStacked(grid);
     } else {
         // Single segment: use grid column format
         var data = buildAddressData(useGlyph);
         var html = '';

         data.forEach(function(col, i) {
             html += '<div class="addr-col">';
             html += '<span class="addr-path" style="color:' + col.color + '">' + col.path + '</span>';
             html += '<span class="addr-label" style="color:' + col.color + '">' + col.label + '</span>';
             html += '</div>';
         });

         grid.innerHTML = html;
         grid.className = 'addr-grid';
     }

     // Update surface indicator border based on state
     updateSurfaceIndicatorBorder();
 }

 function renderStatePathStacked(grid) {
     // Get stacked format lines from toStatePathStacked()
     var lines = typeof toStatePathStacked === 'function' ? toStatePathStacked() : [];
     if (lines.length === 0) return;

     var stateClasses = { '▼': 'state-earth', '△': 'state-air', '▲': 'state-fire' };
     var html = '';

     lines.forEach(function(line, i) {
         // Parse line format: "△:   path" or "▲:      path"
         var colonIdx = line.indexOf(':');
         if (colonIdx === -1) return;

         var stateGlyph = line.charAt(0);
         var rest = line.substring(colonIdx + 1); // Everything after the colon
         var stateClass = stateClasses[stateGlyph] || 'state-air';

         html += '<div class="state-path-row ' + stateClass + '">';
         html += '<span class="state-path-state">' + stateGlyph + ':</span>';
         html += '<span class="state-path-path">' + rest + '</span>';
         html += '</div>';
     });

     grid.innerHTML = html;
     grid.className = 'state-path-stacked';
 }

 function updateSurfaceIndicatorBorder() {
     var indicator = document.querySelector(".surface-indicator");
     if (!indicator) return;

     var stateGlyph = { "-1": "▼", "0": "△", "1": "▲" }[String(hexcube.state)] || "△";
     var stateColor = STATE_COLORS[stateGlyph] || swatch('ui-f1c40f');
     indicator.style.setProperty("--surface-state-color", stateColor);
 }

 function startAddressTypewriter() {
     if (addressTypewriter.timer) clearTimeout(addressTypewriter.timer);
     addressTypewriter.isTypingGlyph = true;
     renderAddressGrid(true);

     addressTypewriter.timer = setTimeout(function cycleDisplay() {
         addressTypewriter.isTypingGlyph = !addressTypewriter.isTypingGlyph;
         renderAddressGrid(addressTypewriter.isTypingGlyph);
         addressTypewriter.timer = setTimeout(cycleDisplay, 3000);
     }, 3000);
 }

 function showAddressPreview(level, x, y) {
     addressTypewriter.hovering = true;
     if (addressTypewriter.timer) {
         clearTimeout(addressTypewriter.timer);
         addressTypewriter.timer = null;
     }
     renderAddressGridPreview(true, level, [x, y]);
 }

 function hideAddressPreview() {
     addressTypewriter.hovering = false;
     startAddressTypewriter();
 }

 function renderAddressGridPreview(useGlyph, previewLevel, previewPos) {
     var grid = document.getElementById("addr-grid");
     if (!grid) return;

     var data = buildAddressDataPreview(useGlyph, previewLevel, previewPos);
     var html = '';

     data.forEach(function(col, i) {
         html += '<div class="addr-col">';
         html += '<span class="addr-path" style="color:' + col.color + '">' + col.path + '</span>';
         html += '<span class="addr-label" style="color:' + col.color + '">' + col.label + '</span>';
         html += '</div>';
     });

     grid.innerHTML = html;

     // Update surface indicator border based on state
     updateSurfaceIndicatorBorder();
 }

 function buildAddressDataPreview(useGlyph, previewLevel, previewPos) {
     function toGlyph(v) { return { "-1": "▼", "0": "△", "1": "▲" }[String(v)] || "△"; }
     function toDecimal(v) { return { "-1": "T", "0": "0", "1": "1" }[String(v)] || "0"; }
     function formatPair(pair, asGlyph) {
         if (asGlyph) return toGlyph(pair[0]) + toGlyph(pair[1]);
         return toDecimal(pair[0]) + toDecimal(pair[1]);
     }

     var levelOrder = ['array', 'hc', 'cube', 'cluster', 'set', 'node'];
     var currentLevel = hexcubeZoom.level;
     var currentIdx = levelOrder.indexOf(currentLevel);

     var data = [];

     // State - always show
     var stateStr = useGlyph ? toGlyph(hexcube.state) : toDecimal(hexcube.state);
     data.push({ path: stateStr, label: LEVEL_LABELS[0], color: STATE_COLORS[stateStr] || LEVEL_COLORS[0] });

     // Array - always show
     var arrayPos = (previewLevel === 'array' && previewPos) ? previewPos : hexcube.array;
     data.push({ path: formatPair(arrayPos, useGlyph), label: LEVEL_LABELS[1], color: LEVEL_COLORS[1] });

     // All other levels - show glyph only if at or past that level
     for (var i = 1; i < levelOrder.length; i++) {
         var lvl = levelOrder[i];
         var pos = (previewLevel === lvl && previewPos) ? previewPos : hexcube[lvl];
         var hasValue = i <= currentIdx && pos;
         var pathStr = hasValue ? formatPair(pos, useGlyph) : '';
         data.push({ path: pathStr, label: LEVEL_LABELS[i + 1], color: LEVEL_COLORS[i + 1] });
     }

     return data;
 }

 // =============================================
 // TAP DETECTION
 // =============================================

 function resetTapState(glyph) {
     tapState.tapCount[glyph] = 0;
     var btnId = { "▲": "wand-fire", "△": "wand-air", "▼": "wand-earth", "○": "wand-bin0", "●": "wand-bin1" }[glyph];
     if (btnId) {
         var btn = document.getElementById(btnId);
         if (btn) btn.classList.remove("primed", "triple-primed");
     }
 }

 function resetAllTapStates() {
     ["▲", "△", "▼", "○", "●"].forEach(resetTapState);
 }

 function handleWandTap(glyph, btn) {
     var crossGlyphs = ["▲", "△", "▼", "○", "●"];
     var isCrossGlyph = crossGlyphs.indexOf(glyph) !== -1;

     // Fire mode (1): ALL input goes to compose, no tap detection
     if (boardMode === 1) {
         resetAllTapStates();
         if (typeof insertGlyph === 'function') insertGlyph(glyph);
         return;
     }

     // Air mode (0): Execute single-tap action immediately, no double-tap
     if (boardMode === 0) {
         resetAllTapStates();
         if (!isCrossGlyph) {
             if (typeof insertGlyph === 'function') insertGlyph(glyph);
         } else {
             // Single-tap actions for Air mode
             if (glyph === "△") {
                 if (typeof centerView === 'function') centerView();
             } else {
                 if (typeof insertGlyph === 'function') insertGlyph(glyph);
             }
         }
         return;
     }

     // Earth mode (-1): Should be handled by bindWandClicks, but fallback to insert
     if (boardMode === -1) {
         resetAllTapStates();
         if (typeof insertGlyph === 'function') insertGlyph(glyph);
         return;
     }

     // Fallback: insert non-cross glyphs immediately
     if (!isCrossGlyph) {
         resetAllTapStates();
         if (typeof insertGlyph === 'function') insertGlyph(glyph);
         return;
     }
 }

 function navigateToAdjacent(dx, dy) {
     var levelOrder = ['array', 'hc', 'cube', 'cluster', 'set', 'node'];
     var currentIdx = levelOrder.indexOf(hexcubeZoom.level);

     if (currentIdx === 0) {
         var pair = hexcube.array;
         var oldX = pair[0], oldY = pair[1];
         pair[0] = Math.max(-1, Math.min(1, pair[0] + dx));
         pair[1] = Math.max(-1, Math.min(1, pair[1] + dy));

         if (pair[0] !== oldX || pair[1] !== oldY) {
             renderHexcubeGrid();
             startAddressTypewriter();
             if (worldState.active && typeof renderHexcubeWorld === 'function') {
                 renderHexcubeWorld();
             }
             if (typeof vesselLine === 'function') vesselLine("⇥ " + buildAddressPath(true));
         }
         return;
     }

     var parentLevel = levelOrder[currentIdx - 1];
     var pair = hexcube[parentLevel];
     var oldX = pair[0], oldY = pair[1];
     pair[0] = Math.max(-1, Math.min(1, pair[0] + dx));
     pair[1] = Math.max(-1, Math.min(1, pair[1] + dy));

     if (pair[0] !== oldX || pair[1] !== oldY) {
         if (typeof snapWorldOrientation === 'function') snapWorldOrientation();
         positionMegaGrid(pair[0], pair[1], true);
         updateMegaGridSelection();
         renderWandGrid();
         startAddressTypewriter();
         if (worldState.active && typeof renderHexcubeWorld === 'function') {
             renderHexcubeWorld();
         }
         if (typeof vesselLine === 'function') vesselLine("⇥ " + buildAddressPath(true));
     }
 }

 function executeTapAction(glyph, count) {
     if (glyph === "△") {
         if (count === 1) {
             if (typeof centerView === 'function') centerView();
         } else if (count >= 2) {
             if (typeof viewZoomOut === 'function') viewZoomOut();
         }
     } else if (count === 1) {
         if (typeof insertGlyph === 'function') insertGlyph(glyph);
     } else if (count >= 2) {
         switch (glyph) {
             case "▲": navigateToAdjacent(0, 1); break;
             case "▼": navigateToAdjacent(0, -1); break;
             case "○": navigateToAdjacent(-1, 0); break;
             case "●": navigateToAdjacent(1, 0); break;
         }
     }
 }

 // =============================================
 // NUMPAD GLYPH INTERFACE
 // =============================================

 var WAND_GLYPHS = {
     "Numpad8": "▲", "8": "▲",
     "Numpad4": "○", "4": "○",
     "Numpad5": "△", "5": "△",
     "Numpad6": "●", "6": "●",
     "Numpad1": "!", "1": "!",
     "Numpad2": "▼", "2": "▼",
     "Numpad3": "/", "3": "/"
 };

 // =============================================
 // DOM RESTRUCTURING
 // =============================================

 function moveSurfaceIndicatorToBottom() {
     var indicator = document.querySelector(".surface-indicator");
     var dualRow = document.getElementById("dual-grid-row");

     if (indicator && dualRow && indicator.nextElementSibling !== dualRow) {
         dualRow.parentNode.insertBefore(indicator, dualRow);
         console.log("📍 Surface indicator moved above dual-grid-row");
     }
 }

 // Run on load
 if (document.readyState === "loading") {
     document.addEventListener("DOMContentLoaded", moveSurfaceIndicatorToBottom);
 } else {
     moveSurfaceIndicatorToBottom();
 }

 console.log("🎯 init-runeboard.js loaded");
 
```
