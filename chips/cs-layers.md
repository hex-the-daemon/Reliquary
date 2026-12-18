---
Name: cs-layers
Kind: chip
Body:
  title: cs-layers sub-chip
Mark:
  content_type: application/javascript
Data:
  load_order: 145
Loc:
  world:
  - cosmostack
Time:
  edited: 1797204872
Access:
  visibility: public
---

# cs-layers

The exact body served at `/init/chips/cs-layers.js`.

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

// init-cs-layers.js — Ring-aware piece layout for Cosmostack
// Exports CS.layers: reflowPieces, reflowByRing, buildRingLookup,
//   resolveRingPath, expandDeckStack, collapseDeckStack, updateRingLines
// load_order: 145 (before init-cosmostack at 150)
window.CS = window.CS || {};

(function() {
  var PHI = (1 + Math.sqrt(5)) / 2;

  // ── Dependencies — wired by init-cosmostack via CS.layers.init() ──
  var _scene = null;
  var _pieces = null;
  var _createPiece = null;  // fn() → piece (handles nextPieceId++)
  var _setPieceScale = null;

  function init(deps) {
    _scene = deps.scene;
    _pieces = deps.pieces;
    _createPiece = deps.createPiece;
    _setPieceScale = deps.setPieceScale;
  }

  var GRID_PAD = 1.0; // padding between boxes
  var GRID_MAX_ROW_W = 48; // max row width before wrapping

  // ── Ring hierarchy state ──
  var ringTree = []; // from API: [{id, onyx, children:[{id,onyx,children?}]}]
  var ringLookup = {}; // ringId → {onyx, parentId, path:[onyx,...]}
  var ringLabels = []; // THREE.Sprite labels for ring rows
  var ringParentPieces = {}; // topOnyx → piece (parent die for each ring)
  var ringLines = []; // THREE.Line connecting parent dice to children

  // ── sc-001: Container rings — real interactable dice that hold children inside ──
  // Grimoire and Play become full dice; children are hidden until smashed.
  // Subu stays as temporal observer (ring parent header, not interactable).
  var CONTAINER_RINGS = ['grimoire', 'play'];
  function isContainerRing(onyx) {
    return CONTAINER_RINGS.indexOf((onyx || '').toLowerCase()) >= 0;
  }

  function updateRingLines() {
    for (var li = 0; li < ringLines.length; li++) {
      var line = ringLines[li];
      var pp = line.userData.parentPiece;
      var cp = line.userData.childPiece;
      if (!pp || !cp) continue;
      var p0 = pp.root.position;
      var p1 = cp.root.position;
      var positions = line.geometry.attributes.position;
      positions.setXYZ(0, p0.x, p0.y, p0.z);
      positions.setXYZ(1, p1.x, p1.y, p1.z);
      positions.needsUpdate = true;
    }
    // Dynamic smash lines
    for (var pi = 0; pi < _pieces.length; pi++) {
      var p = _pieces[pi];
      if (!p._smashLines || !p._smashChildren) continue;
      for (var si = 0; si < p._smashLines.length; si++) {
        var sline = p._smashLines[si];
        var sch = p._smashChildren[si];
        if (!sline || !sch) continue;
        var sp0 = p.root.position;
        var sp1 = sch.root.position;
        var spos = sline.geometry.attributes.position;
        spos.setXYZ(0, sp0.x, sp0.y, sp0.z);
        spos.setXYZ(1, sp1.x, sp1.y, sp1.z);
        spos.needsUpdate = true;
      }
    }
  }

  function buildRingLookup(tree) {
    ringLookup = {};
    function walk(nodes, parentPath) {
      for (var i = 0; i < nodes.length; i++) {
        var n = nodes[i];
        var path = parentPath.concat([n.onyx]);
        ringLookup[n.id] = { onyx: n.onyx, path: path, parentId: parentPath.length > 0 ? null : null };
        if (n.children) walk(n.children, path);
      }
    }
    walk(tree, []);
  }

  // Resolve ring path for a piece: returns [topRing, subRing, ...] or null
  function resolveRingPath(piece) {
    if (piece.ringId && ringLookup[piece.ringId]) return ringLookup[piece.ringId].path.slice();
    if (piece.globType === 'Today' || piece.globType === 'Subu' || (piece.globType && piece.globType.indexOf('Subu') >= 0)) return ['temporal', 'subuglass'];
    if (piece.globType === 'Cycle') return ['temporal', 'cycles'];
    return null;
  }

  // Get layout dimensions for a piece — uses cage bounds for closed boxes
  function getPieceLayoutSize(p) {
    if (p.viewMode === 'closed' && p.auraBox) {
      var ab = p.auraBox;
      var bw = (ab.maxX - ab.minX) * (p.pieceScale || 1);
      var bh = (ab.maxY - ab.minY) * (p.pieceScale || 1);
      // Cage is centered, so width/height is the box span (minimum 1.5 for small dice)
      return { w: Math.max(bw, 1.5), h: Math.max(bh, 1.5), isCage: true };
    }
    var nb = p.netBounds;
    if (nb) {
      return {
        w: (nb.maxX - nb.minX) * (p.pieceScale || 1),
        h: (nb.maxY - nb.minY) * (p.pieceScale || 1),
        isCage: false
      };
    }
    return { w: 2, h: 2, isCage: false };
  }

  // Get layout offset for a piece — cage-mode pieces need centering
  function getPieceLayoutOffset(p, sz) {
    if (sz.isCage && p.auraBox) {
      // Cage is built at auraBox center, relative to netBounds
      // For layout, offset so the cage left/bottom edge aligns with curX/curY
      var ab = p.auraBox;
      var cx = (ab.minX + ab.maxX) / 2;
      var cy = (ab.minY + ab.maxY) / 2;
      return { x: -cx * (p.pieceScale || 1), y: -cy * (p.pieceScale || 1) };
    }
    var nb = p.netBounds;
    return {
      x: nb ? -nb.minX * (p.pieceScale || 1) : 0,
      y: nb ? -nb.maxY * (p.pieceScale || 1) : 0
    };
  }

  // Reflow all pieces — pack in rows based on actual bounds (flat mode, no ring grouping)
  function reflowPieces() {
    if (ringTree.length > 0) { reflowByRing(); return; }
    var curX = 0, curY = 0, rowH = 0;
    for (var i = 0; i < _pieces.length; i++) {
      var p = _pieces[i];
      var _sz = getPieceLayoutSize(p);
      var pw = _sz.w, ph = _sz.h;
      // Wrap to next row if too wide
      if (curX > 0 && curX + pw > GRID_MAX_ROW_W) {
        curX = 0;
        curY -= rowH + GRID_PAD;
        rowH = 0;
      }
      var _off = getPieceLayoutOffset(p, _sz);
      var offX = _off.x;
      var offY = _off.y;
      p.worldPos.x = curX + offX;
      p.worldPos.y = curY + offY;
      p.root.position.set(p.worldPos.x, p.worldPos.y, 0);
      curX += pw + GRID_PAD;
      if (ph > rowH) rowH = ph;
    }
  }

  // ── Ring-aware hierarchical layout ──
  // Top-level rings → separate Y rows with label
  // Sub-rings → X sections within the row
  // Same-deck multi-dice → stacked together
  // Spawn a ring parent die - small cube as category header
  function spawnRingParent(topOnyx, childCount) {
    var piece = _createPiece();
    piece.label = topOnyx.toUpperCase();
    piece.globType = 'RingParent';
    piece.globData = { onyx: topOnyx };
    piece.isRingParent = true;
    piece.renderTier = 'box';
    piece.viewMode = 'closed';
    piece.faceCards = [];
    piece.loaded = true;
    _scene.add(piece.root);
    _pieces.push(piece);
    _setPieceScale(piece, 0.6);

    // Shape from child count — same packing logic as content dice
    var n = childCount || 4;
    var solidIdx = window.CS.geometry.bestSolidForFaces(n);
    var PARENT_GEOS = [
      new THREE.TetrahedronGeometry(0.5, 0),
      new THREE.BoxGeometry(0.7, 0.7, 0.7),
      new THREE.OctahedronGeometry(0.5, 0),
      new THREE.DodecahedronGeometry(0.5, 0),
      new THREE.IcosahedronGeometry(0.5, 0)
    ];
    var rpGeo = PARENT_GEOS[solidIdx];
    var rpColor = window.CS.SOLID_COLORS[solidIdx] || HXC.num('grey-8', 0xA7A7A7);

    var rpMat = new THREE.MeshBasicMaterial({
      color: rpColor, transparent: true, opacity: 0.25, side: THREE.DoubleSide, depthTest: false
    });
    var rpMesh = new THREE.Mesh(rpGeo, rpMat);
    rpMesh.renderOrder = 5;
    piece.root.add(rpMesh);

    var rpWire = new THREE.LineSegments(
      new THREE.EdgesGeometry(rpGeo),
      new THREE.LineBasicMaterial({ color: rpColor, transparent: true, opacity: 0.5, depthTest: false })
    );
    rpWire.renderOrder = 6;
    piece.root.add(rpWire);

    // Label with name + child count
    var rpLabelCanvas = document.createElement('canvas');
    rpLabelCanvas.width = 256; rpLabelCanvas.height = 48;
    var rpLctx = rpLabelCanvas.getContext('2d');
    rpLctx.clearRect(0, 0, 256, 48);
    var hexColor = '#' + rpColor.toString(16).padStart(6, '0');
    rpLctx.fillStyle = hexColor;
    rpLctx.font = 'bold 16px monospace';
    rpLctx.textAlign = 'center';
    rpLctx.fillText(topOnyx.toUpperCase(), 128, 22);
    rpLctx.fillStyle = HXC.rgba('grey-11', 0.5, [255,255,255]);
    rpLctx.font = '11px monospace';
    rpLctx.fillText(n + ' dice', 128, 40);
    var rpLabelTex = new THREE.CanvasTexture(rpLabelCanvas);
    var rpLabel = new THREE.Sprite(new THREE.SpriteMaterial({ map: rpLabelTex, transparent: true, depthTest: false }));
    rpLabel.scale.set(1.5, 0.35, 1);
    rpLabel.position.set(0, 0.8, 0);
    rpLabel.renderOrder = 7;
    piece.root.add(rpLabel);

    // Store for animation
    piece._rpMesh = rpMesh;
    piece._rpWire = rpWire;

    return piece;
  }

  function reflowByRing() {
    // Clear old ring labels and lines
    for (var li = 0; li < ringLabels.length; li++) _scene.remove(ringLabels[li]);
    ringLabels = [];
    for (var lj = 0; lj < ringLines.length; lj++) _scene.remove(ringLines[lj]);
    ringLines = [];

    var GOLDEN_ANGLE = 2.3998277; // 2pi / phi^2
    var LINK_COLOR = HXC.num('grey-5', 0x565656);

    // ── Group pieces by ring category ──
    var grouped = {};     // topOnyx → [pieces]
    var ungrouped = [];   // pieces with no ring
    for (var i = 0; i < _pieces.length; i++) {
      var p = _pieces[i];
      if (p.isRingParent || p.isSmashChild || p.isGemGaze) continue;
      var rp = resolveRingPath(p);
      if (rp && rp.length > 0) {
        var top = rp[0];
        if (!grouped[top]) grouped[top] = [];
        grouped[top].push(p);
      } else {
        ungrouped.push(p);
      }
    }

    // Build category list — ring tree order first, then ungrouped
    var categories = [];
    for (var ri = 0; ri < ringTree.length; ri++) {
      var onyx = ringTree[ri].onyx;
      if (grouped[onyx] && grouped[onyx].length > 0) {
        categories.push({ onyx: onyx, pieces: grouped[onyx] });
      }
    }
    // Any grouped keys not in ringTree
    for (var gk in grouped) {
      var found = false;
      for (var rti = 0; rti < ringTree.length; rti++) { if (ringTree[rti].onyx === gk) { found = true; break; } }
      if (!found && grouped[gk].length > 0) categories.push({ onyx: gk, pieces: grouped[gk] });
    }
    if (ungrouped.length > 0) categories.push({ onyx: '_ungrouped', pieces: ungrouped });

    // ── Outer spiral: ring parent dice float upward in golden chain ──
    // Tight golden spiral for thing boxes on the ground plane
    // Ring parent dice rise above in a vertical chain, spaced by PHI
    var CAT_SPACING = 4.0; // base spacing between category centers
    var CAT_CHILD_FACTOR = 1.5; // extra radius per child in the previous category
    var PARENT_BASE_Y = 2.5; // starting height — closer to slab
    var PARENT_Y_STEP = PHI * 0.8; // tighter vertical spacing between parents

    for (var ci = 0; ci < categories.length; ci++) {
      var cat = categories[ci];
      var catAngle = ci * GOLDEN_ANGLE;
      // Radius grows by base + previous category's child count (bigger groups push further out)
      var prevChildren = (ci > 0 && categories[ci - 1]) ? categories[ci - 1].pieces.length : 0;
      var catRadius = Math.sqrt(ci + 1) * CAT_SPACING + prevChildren * CAT_CHILD_FACTOR;
      var catX = Math.cos(catAngle) * catRadius;
      var catZ = Math.sin(catAngle) * catRadius;

      // Get or create ring parent die — floats upward in golden chain
      var parentPiece = null;
      var parentY = PARENT_BASE_Y + ci * PARENT_Y_STEP;
      var isContainer = isContainerRing(cat.onyx);
      if (cat.onyx !== '_ungrouped') {
        parentPiece = ringParentPieces[cat.onyx];
        if (!parentPiece) {
          parentPiece = spawnRingParent(cat.onyx, cat.pieces.length);
          ringParentPieces[cat.onyx] = parentPiece;
        }
        if (isContainer) {
          // sc-001: Container die — real, interactable, on the slab (not floating header)
          parentPiece.isRingParent = false;  // make it interactable
          if (parentPiece._rpMesh) { parentPiece._rpMesh.material.opacity = 0.85; }
          if (parentPiece._rpWire) { parentPiece._rpWire.material.opacity = 0.9; }
          // Place on slab (y=0) near its children's cluster center
          parentPiece.worldPos.x = catX * 0.5;
          parentPiece.worldPos.y = 0;
          parentPiece.root.position.set(catX * 0.5, 0, catZ * 0.5);
          // Store children inside — hide them until smashed
          parentPiece._smashChildren = cat.pieces.slice();
          parentPiece._smashLines = [];
          cat.pieces.forEach(function(ch) {
            ch.root.visible = false;
            ch._containerParent = parentPiece;
          });
        } else {
          // Normal ring parent — floats above its children
          parentPiece.worldPos.x = catX * 0.3;
          parentPiece.worldPos.y = parentY;
          parentPiece.root.position.set(parentPiece.worldPos.x, parentY, catZ * 0.3);
        }
      }

      // ── Inner spiral: children with bounding-aware spacing ──
      // Each piece's radius in the spiral accounts for its actual size
      var childPieces = cat.pieces;
      var CHILD_PAD = 0.5; // minimum gap between boxes
      var SUBU_MID_Y = 6; // subu floats above — temporal observers

      // Compute bounding radius for each piece
      var childRadii = [];
      for (var cri = 0; cri < childPieces.length; cri++) {
        var sz = getPieceLayoutSize(childPieces[cri]);
        childRadii.push(Math.max(sz.w, sz.h || sz.w) * 0.5 + CHILD_PAD);
      }

      // Accumulate radial distance: each piece placed beyond the previous one's edge
      var accumR = childRadii[0] || 1.5; // first piece at its own radius from center
      for (var si = 0; si < childPieces.length; si++) {
        var sp = childPieces[si];
        var childAngle = si * GOLDEN_ANGLE;
        var myRadius = childRadii[si] || 1.5;

        // Check for saved position in citrine.cosmostack
        var savedPos = (sp.thingCitrine && sp.thingCitrine.cosmostack) ||
                       (sp.globData && sp.globData.citrine && sp.globData.citrine.cosmostack);
        var isSubu = (sp.globType && sp.globType.indexOf('Subu') >= 0) || sp.globType === 'Today';
        if (savedPos && savedPos.x !== undefined && !isSubu) {
          sp.worldPos.x = savedPos.x;
          sp.worldPos.y = savedPos.y || 0;
          sp.root.position.set(savedPos.x, sp.worldPos.y, savedPos.z || 0);
        } else {
          sp.worldPos.x = catX + Math.cos(childAngle) * accumR;
          sp.worldPos.y = 0;
          sp.root.position.set(sp.worldPos.x, 0, catZ + Math.sin(childAngle) * accumR);
        }

        // Next piece starts beyond this one's edge
        var nextRadius = childRadii[si + 1] || 1.5;
        accumR += myRadius * 0.6 + nextRadius * 0.6; // overlap slightly for golden density
      }

      // Connecting lines — only for non-container ring parents
      if (parentPiece && !isContainer) {
        var parentCenter = new THREE.Vector3(parentPiece.worldPos.x, parentY, catZ * 0.3);
        for (var cl = 0; cl < childPieces.length; cl++) {
          var child = childPieces[cl];
          var childCenter = new THREE.Vector3(child.root.position.x, child.root.position.y, child.root.position.z);
          var lineGeo = new THREE.BufferGeometry().setFromPoints([parentCenter, childCenter]);
          var lineMat = new THREE.LineBasicMaterial({
            color: LINK_COLOR, transparent: true, opacity: 0.12, depthTest: false
          });
          var line = new THREE.Line(lineGeo, lineMat);
          line.renderOrder = 1;
          line.userData.parentPiece = parentPiece;
          line.userData.childPiece = child;
          _scene.add(line);
          ringLines.push(line);
        }
      }
    }

    // ── Post-layout: reposition subu pieces into Past / Today / Future clusters ──
    var subuPieces = { past: [], today: [], future: [] };
    for (var spi = 0; spi < _pieces.length; spi++) {
      var sp2 = _pieces[spi];
      if (!sp2.globType) continue;
      if (sp2.globType === 'Today') subuPieces.today.push(sp2);
      else if (sp2.globType.indexOf('Future') >= 0) subuPieces.future.push(sp2);
      else if (sp2.globType.indexOf('Subu') >= 0) subuPieces.past.push(sp2);
    }
    // Find scene center from all non-subu pieces
    var sceneCX = 0, sceneCZ = 0, sceneCount = 0;
    for (var sci = 0; sci < _pieces.length; sci++) {
      var scp = _pieces[sci];
      if (scp.globType && (scp.globType.indexOf('Subu') >= 0 || scp.globType === 'Today')) continue;
      sceneCX += scp.root.position.x;
      sceneCZ += scp.root.position.z;
      sceneCount++;
    }
    if (sceneCount > 0) { sceneCX /= sceneCount; sceneCZ /= sceneCount; }
    var SUBU_Y = 15;
    var groups = [
      { pieces: subuPieces.past, offsetX: -12, label: 'PAST' },
      { pieces: subuPieces.today, offsetX: 0, label: 'TODAY' },
      { pieces: subuPieces.future, offsetX: 12, label: 'FUTURE' }
    ];
    for (var gi = 0; gi < groups.length; gi++) {
      var grp = groups[gi];
      for (var gpi = 0; gpi < grp.pieces.length; gpi++) {
        var gp = grp.pieces[gpi];
        var col = gpi % 4, row = Math.floor(gpi / 4);
        var gx = sceneCX + grp.offsetX + (col - 1.5) * 2.5;
        var gz = sceneCZ + (row - 1) * 2.5;
        gp.worldPos.x = gx;
        gp.worldPos.y = SUBU_Y;
        gp.root.position.set(gx, SUBU_Y, gz);
      }
      if (grp.pieces.length > 0) console.log('◇ Subu ' + grp.label + ': ' + grp.pieces.length + ' pieces at (' + sceneCX.toFixed(1) + '+' + grp.offsetX + ', ' + SUBU_Y + ')');
    }
  }

      // ── Stack expand/collapse ──
  var expandedDeckId = null; // deck id of currently expanded stack
  var expandedPieces = []; // pieces in expanded stack

  function expandDeckStack(piece) {
    if (!piece || !piece.globData || !piece.globData.id) return;
    var deckId = piece.globData.id;
    if (expandedDeckId === deckId) return; // already expanded

    // Collapse any previous expansion
    collapseDeckStack();

    // Find all pieces in this deck group
    expandedDeckId = deckId;
    expandedPieces = _pieces.filter(function(p) {
      return p.globData && p.globData.id === deckId;
    });
    if (expandedPieces.length <= 1) { expandedDeckId = null; expandedPieces = []; return; }

    // Fan out: offset each piece in X from the base position
    var base = expandedPieces[0];
    var fanSpacing = 3.0;
    for (var i = 0; i < expandedPieces.length; i++) {
      var ep = expandedPieces[i];
      ep.root.position.x = base.worldPos.x + i * fanSpacing;
      ep.root.position.z = 0; // flatten Z stack
      ep._expandedOffset = i * fanSpacing;
    }
    console.log('◇ Expanded deck stack: ' + deckId + ' (' + expandedPieces.length + ' dice)');
  }

  function collapseDeckStack() {
    if (!expandedDeckId) return;
    // Restore stacked positions
    for (var i = 0; i < expandedPieces.length; i++) {
      var ep = expandedPieces[i];
      ep.root.position.x = ep.worldPos.x;
      ep.root.position.z = (ep._deckStackIdx || 0) * 0.5;
      ep._expandedOffset = 0;
    }
    console.log('◇ Collapsed deck stack: ' + expandedDeckId);
    expandedDeckId = null;
    expandedPieces = [];
  }


  window.CS.layers = {
    init: init,
    updateRingLines: updateRingLines,
    buildRingLookup: buildRingLookup,
    resolveRingPath: resolveRingPath,
    getPieceLayoutSize: getPieceLayoutSize,
    getPieceLayoutOffset: getPieceLayoutOffset,
    reflowPieces: reflowPieces,
    spawnRingParent: spawnRingParent,
    reflowByRing: reflowByRing,
    expandDeckStack: expandDeckStack,
    collapseDeckStack: collapseDeckStack,
    getRingTree: function() { return ringTree; },
    setRingTree: function(tree) { ringTree = tree; },
    getRingLookup: function() { return ringLookup; },
    getExpandedPieces: function() { return expandedPieces; }
  };

  console.log('\u25c7 cs-layers loaded');
})();
```
