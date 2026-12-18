---
Name: cosmostack
Kind: chip
Body:
  title: Cosmostack World
Mark:
  category: world
  content_type: application/javascript
  is_active: true
  type: web-component
Data:
  load_order: 150
Loc:
  world:
  - cosmostack
  - portal
Time:
  edited: 1797204877
Access:
  tags:
  - system
  - init
  - world
  visibility: public
Link:
  summoner: portal
---

# cosmostack

The exact body served at `/init/chips/cosmostack.js`.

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

// init-cosmostack.js — Cosmostack World
// Face 0 at origin. Grid floor at z=0. Mylar sheets stack ±Z (both directions).
// Centroid + in-circle layer. All geometry in XY plane.

(function() {
  document.title = 'HexOS Portal';
  if (typeof THREE === 'undefined') { console.warn('init-cosmostack: THREE.js not loaded'); return; }

  // ── Sub-chip deps — cs-constants (100) + cs-geometry (110) must load before this chip (150) ──
  if (!window.CS || !window.CS.SOLIDS) { console.warn('init-cosmostack: cs-constants not loaded'); return; }
  if (!window.CS.geometry) { console.warn('init-cosmostack: cs-geometry not loaded'); return; }
  if (!window.CS.colors) { console.warn('init-cosmostack: cs-materials not loaded'); return; }
  if (!window.CS.lighting) { console.warn('init-cosmostack: cs-lighting not loaded'); return; }
  if (!window.CS.physics) { console.warn('init-cosmostack: cs-physics not loaded'); return; }
  if (!window.CS.layers) { console.warn('init-cosmostack: cs-layers not loaded'); return; }
  if (!window.CS.dice) { console.warn('init-cosmostack: cs-dice not loaded'); return; }
  if (!window.CS.ui) { console.warn('init-cosmostack: cs-ui not loaded'); return; }
  if (!window.CS.bus) { console.warn('init-cosmostack: cs-state not loaded'); return; }
  var bus = window.CS.bus;
  var csState = window.CS.state;
  var SOLIDS = window.CS.SOLIDS;
  var SOLID_COLORS = window.CS.SOLID_COLORS;
  var AXIS_COLORS = window.CS.AXIS_COLORS;
  var VIEW_MODES = window.CS.VIEW_MODES;
  var geo = window.CS.geometry;
  var polygonVerts = geo.polygonVerts;
  var collectLine = geo.collectLine;
  var collectTriSub = geo.collectTriSub;
  var collectQuadSub = geo.collectQuadSub;
  var collectPentSub = geo.collectPentSub;
  var pointInConvexPoly = geo.pointInConvexPoly;
  var segmentsCross = geo.segmentsCross;
  var polygonsOverlap = geo.polygonsOverlap;
  var layoutNet = geo.layoutNet;
  var layoutGrid = geo.layoutGrid;
  var PACK_SOLIDS = geo.PACK_SOLIDS;
  var packFaces = geo.packFaces;
  var bestSolidForFaces = geo.bestSolidForFaces;
  var hexToRgb = window.CS.colors.hexToRgb;
  var colorParts = window.CS.colors.colorParts;
  var GLOB_COLORS = window.CS.colors.GLOB_COLORS;
  var getPieceColor = window.CS.colors.getPieceColor;
  var phys = window.CS.physics;
  var loadRapier = phys.loadRapier;
  var solidToConvexVerts = phys.solidToConvexVerts;
  var createRapierRoll = phys.createRapierRoll;
  var updateRapierRoll = phys.updateRapierRoll;
  var seedRNG = phys.seedRNG;
  var generateRollSeed = phys.generateRollSeed;
  var toggleRollRecording = phys.toggleRollRecording;
  var getRollDistribution = phys.getRollDistribution;
  var initRollState = phys.initRollState;
  var popDie = phys.popDie;
  var updateRollPhysics = phys.updateRollPhysics;
  var findBottomFace = phys.findBottomFace;
  var findTopFace = phys.findTopFace;
  var findTopFaceWithQuat = phys.findTopFaceWithQuat;
  var computeRestQuat = phys.computeRestQuat;
  var layers = window.CS.layers;
  var updateRingLines = layers.updateRingLines;
  var buildRingLookup = layers.buildRingLookup;
  var resolveRingPath = layers.resolveRingPath;
  var getPieceLayoutSize = layers.getPieceLayoutSize;
  var getPieceLayoutOffset = layers.getPieceLayoutOffset;
  var reflowPieces = layers.reflowPieces;
  var spawnRingParent = layers.spawnRingParent;
  var reflowByRing = layers.reflowByRing;
  var expandDeckStack = layers.expandDeckStack;
  var collapseDeckStack = layers.collapseDeckStack;
  var dice = window.CS.dice;
  var getCurrentSpatial = dice.getCurrentSpatial;
  var computeSolidTransforms = dice.computeSolidTransforms;
  var computeStackPositions = dice.computeStackPositions;
  var applyStack = dice.applyStack;
  var applyFold = dice.applyFold;
  phys.setCallbacks({
    onRollSettle: function(piece, faceIdx) {
      highlightSelectedFace(piece);
      if (piece === activePiece) startWispEmerge(piece, faceIdx);
      bus.emit('rollSettle', { piece: piece, faceIdx: faceIdx });
    },
    onHandRollSettle: function(piece, faceIdx) {
      highlightSelectedFace(piece);
      if (piece === activePiece) startWispEmerge(piece, faceIdx);
      bus.emit('rollSettle', { piece: piece, faceIdx: faceIdx });
    }
  });
  var currentIdx = 0;
  var solidCache = {};

  // ── Piece system — each piece is an independent solid on the grid ──

  var pieces = [];
  var activePiece = null;
  var nextPieceId = 1;

  function createPiece(id) {
    var p = {
      id: id,
      thingId: null,
      solidIdx: null,
      label: '',
      worldPos: { x: 0, y: 0 },
      root: new THREE.Group(),
      netGroup: new THREE.Group(),
      mylarGroup: new THREE.Group(),
      auraBoxGroup: new THREE.Group(),
      incircleGroup: new THREE.Group(),
      placeholderGroup: new THREE.Group(),
      currentSolid: null,
      layoutData: null,
      netBounds: null,
      netOffset: [0, 0],
      faceMeshes: [],
      incircleFaceGroups: [],
      showMylar: true,
      showIncircle: true,
      subdivLevel: 1,
      mylarGridSides: 0,
      auraAxes: { x: true, y: true, z: true },
      mylarLayer: { active: true, name: '', axes: { x: true, y: true, z: true } },
      auraLocked: false,
      auraBox: { minX: 0, maxX: 0, minY: 0, maxY: 0, minZ: 0, maxZ: 0 },
      auraPadding: { px: 0, nx: 0, py: 0, ny: 0, pz: 0, nz: 0 },
      auraBoxHandles: [],
      mylarHandles: [],
      foldProgress: 1,
      folding: false,
      foldDir: -1,
      foldInside: false,
      viewMode: 'closed',
      viewIdx: 0,
      foldTarget: 1,
      stackProgress: 0,
      stacking: false,
      stackDir: 0,
      _stackTransforms: null,
      _pendingStack: false,
      _pendingFold: false,
      _pendingClose: false,
      _viewClosed: false,
      netRotation: { x: 0, y: 0, z: 0 },
      pieceScale: 1,
      _floatHeight: 0,
      _floatTarget: 0,
      _floatPhase: Math.random() * Math.PI * 2,
      _floatSaved: 0,
      labelSprite: null,
      nameSprite: null,
      renderTier: 'box',
      loaded: false,
      selectedFace: -1,
      faceCards: null // array of {title, body, ruby} per face from deck content
    };
    p.root.add(p.netGroup);
    p.root.add(p.mylarGroup);
    p.root.add(p.auraBoxGroup);
    p.root.add(p.incircleGroup);
    p.root.add(p.placeholderGroup);
    return p;
  }

  // ── Global shared state ──
  var gridFloorGroup = new THREE.Group();
  gridFloorGroup.rotation.x = -Math.PI / 2; // rotate from XY wall to XZ floor
  var showGridFloor = true;
  var currentIdx = 0; // last-loaded solid index (for colors)

  // ── Scene ──
  var container = document.getElementById('world-canvas');
  if (!container) {
    container = document.createElement('div');
    container.id = 'world-canvas';
    container.style.cssText = 'position:fixed;top:0;left:0;width:100%;height:100%;z-index:0;';
    document.body.insertBefore(container, document.body.firstChild);
  }
  container.style.display = 'block';

  var scene = HXC.track(new THREE.Scene());
  scene.background = new THREE.Color(HXC.num('grey-2', 0x121212));

  var camera = new THREE.PerspectiveCamera(50, window.innerWidth / window.innerHeight, 0.1, 200);
  camera.position.set(0, 0, 10);
  camera.lookAt(0, 0, 0);
  window.__cosmoCamera = camera; // exposed for cross-chip access (SpectraGlyph camera mode)

  var renderer = new THREE.WebGLRenderer({ antialias: true });
  renderer.setSize(window.innerWidth, window.innerHeight);
  renderer.setPixelRatio(Math.min(window.devicePixelRatio, 2));
  container.innerHTML = '';
  container.appendChild(renderer.domElement);

  var controls = null;
  if (THREE.OrbitControls) {
    controls = new THREE.OrbitControls(camera, renderer.domElement);
    controls.enableDamping = true;
    controls.dampingFactor = 0.08;
    controls.target.set(0, 0, 0);
  }

  // ── HUD Diorama — 16:9 looking glass ──
  var hudGroup = new THREE.Group();
  hudGroup.position.set(0, 0, -3); // 3 units in front of camera
  camera.add(hudGroup);
  scene.add(camera); // required for camera children to render

  // HUD Thing Box — defines the diorama volume (16:9 aspect)
  var HUD_BOX = {
    width: 3.2,    // x span (16:9 → height * 16/9)
    height: 1.8,   // y span
    depth: 1.5,    // z depth INTO the diorama
    z: -3.0        // front face (matches hudGroup.position.z)
  };
  var HUD_TILT_FACTOR = 0.05;
  var hudBoxLine = null;
  var hudChargeMesh = null;
  try {
    var _hbGeo = new THREE.BoxGeometry(HUD_BOX.width, HUD_BOX.height, HUD_BOX.depth);
    var _hbEdges = new THREE.EdgesGeometry(_hbGeo);
    hudBoxLine = new THREE.LineSegments(_hbEdges, new THREE.LineBasicMaterial({
      color: HXC.num('grey-8', 0xA7A7A7), transparent: true, opacity: 0.08, depthTest: false
    }));
    hudBoxLine.position.set(0, 0, -HUD_BOX.depth / 2);
    hudBoxLine.renderOrder = 55;
    hudGroup.add(hudBoxLine);
    hudChargeMesh = new THREE.Mesh(
      new THREE.BoxGeometry(HUD_BOX.width - 0.02, HUD_BOX.height - 0.02, HUD_BOX.depth - 0.02),
      new THREE.MeshBasicMaterial({
        color: HXC.num('grey-0', 0x000000), transparent: true, opacity: 0.0,
        depthTest: false, side: THREE.BackSide
      })
    );
    hudChargeMesh.position.set(0, 0, -HUD_BOX.depth / 2);
    hudChargeMesh.renderOrder = 54;
    hudGroup.add(hudChargeMesh);
  } catch(e) { console.warn('HUD box init error:', e); }

  // Card sizing: fit within HUD 16:9 looking glass
  // A full card (512x640 = 4:5) should fit within HUD_BOX height
  var HUD_CARD_HEIGHT = HUD_BOX.height * 0.85;  // 85% of HUD height
  var HUD_CARD_WIDTH = HUD_CARD_HEIGHT * (512 / 640); // maintain 4:5 aspect
  var HUD_CARD_SPACING = HUD_CARD_WIDTH * 1.15;  // slight gap between cards

  var PHI = (1 + Math.sqrt(5)) / 2; // golden ratio 1.618...

  var handSlots = [];       // face tiles in your hand
  var HAND_MAX = 12;
  var HAND_TILE_SCALE = 0.12;
  var HAND_Y_OFFSET = -1.6;
  var HAND_SPACING = 0.35;
  var hoveredHudSlot = -1;  // keep name for hover detection compat

  // Deck die
  var deckPiece = null;
  var deckHudClone = null;
  var DECK_GEOS = [
    new THREE.TetrahedronGeometry(0.2, 0),
    new THREE.BoxGeometry(0.26, 0.26, 0.26),
    new THREE.OctahedronGeometry(0.2, 0),
    new THREE.DodecahedronGeometry(0.2, 0),
    new THREE.IcosahedronGeometry(0.2, 0)
  ];

  function handSlotX(idx) {
    var total = handSlots.length;
    var deckOffset = deckHudClone ? 0.3 : 0; // shift left if deck present
    var totalWidth = (total - 1) * HAND_SPACING;
    return -totalWidth / 2 - deckOffset + idx * HAND_SPACING;
  }

  function reflowHand() {
    for (var i = 0; i < handSlots.length; i++) {
      handSlots[i].tileGroup.position.x = handSlotX(i);
      handSlots[i].tileGroup.position.y = HAND_Y_OFFSET;
      handSlots[i].tileGroup.position.z = 0;
    }
    // Deck goes to the right
    if (deckHudClone) {
      var rightEdge = handSlots.length > 0 ? handSlotX(handSlots.length - 1) + HAND_SPACING + 0.2 : 0.5;
      deckHudClone.position.set(rightEdge, HAND_Y_OFFSET, 0);
    }
  }

  // ── Key Wisps — single-canvas runeboard in HUD ──
  // One sprite, one texture, one draw call. Redrawn each frame.
  // 3×3×3 grid + rune row (3 groups of 3)

  var KW_CANVAS_W = 280;
  var KW_CANVAS_H = 160;
  var KW_CELL = 14;       // pixels per wisp cell
  var KW_GAP = 6;         // pixels between grid groups
  var KW_WAND_DROP = 4;   // middle grid ergonomic drop (px)
  var KW_ROW_TILT = 1.2;  // perspective: rows get slightly wider spacing toward bottom

  // Rune Row bottom keys: z x c v b n m , . → also trigger 1-9
  var BOTTOM_TO_RUNE = { z:'1', x:'2', c:'3', v:'4', b:'5', n:'6', m:'7', ',':'8', '.':'9' };

  var keyWisps = {};  // key → { px, py, flash, chargeGlow, charging, baseColor, gridName }

  // Elemental color mapping: Air=white-blue, Fire=red-orange, Earth=warm-brown
  var KEY_WISP_COLORS = {
    nav:   '#8B8B8B', wand: '#8B8B8B', runes: '#A7A7A7', rune_row: '#C3C3C3'
  };

  var WAND_GLYPHS = {
    r: '□', t: '▲', y: '△', f: '⟳', g: '⬡', h: '◇', v: '▽', b: '▼', n: '/'
  };

  // Canvas removed Day 279 — Key Wisps now render as 3D polyhedra only
  var kwCanvas = document.createElement('canvas');
  kwCanvas.width = KW_CANVAS_W;
  kwCanvas.height = KW_CANVAS_H;
  var kwCtx = kwCanvas.getContext('2d');
  var kwTexture = null; // no longer rendered as sprite

  // Charge color override for canvas drawing
  var _kwChargeColor = null;

  // ── Key Wisp Polyhedra — 3D octahedra mirroring keyboard grids ──
  // Three octahedra (8 faces each) + center poles. Each face = a key.
  // Face order: [NW, N, NE, W, E, SW, S, SE] = 8 triangles of octahedron
  var kwPolyGroup = new THREE.Group();
  kwPolyGroup.renderOrder = 55;
  hudGroup.add(kwPolyGroup);

  var KWP_SIZE = 0.025; // octahedron radius (tiny)
  var KWP_SPACING = 0.1; // minimal gap between dice
  var KWP_Y = -HUD_BOX.height / 2 + 0.04; // flush with HUD bottom edge

  // Key→face index mapping: octahedron faces [0-7] match directional positions
  var KWP_FACE_MAP = {
    nav:   { keys: ['q','w','e','a','d','z','x','c'], center: 's' },
    wand:  { keys: ['r','t','y','f','h','v','b','n'], center: 'g' },
    runes: { keys: ['u','i','o','j','l','m',',','.'], center: 'k' },
    nums:  { keys: ['1','2','3','4','5','6','7','8','9','0','-','='], center: null }
  };

  var kwPolyDice = {}; // grid → { mesh, faceMats[], centerLight }

  function buildPolyDie(gridName, geo, faceCount, baseColor, position) {
    var faceMats = [];
    for (var fi = 0; fi < faceCount; fi++) {
      faceMats.push(new THREE.MeshBasicMaterial({
        color: baseColor, transparent: true, opacity: 0.15,
        side: THREE.DoubleSide, depthTest: false
      }));
    }

    var matGeo = geo.clone();
    matGeo.clearGroups();
    var posAttr = matGeo.getAttribute('position');
    var actualFaces = posAttr.count / 3;
    for (var fgi = 0; fgi < actualFaces; fgi++) {
      matGeo.addGroup(fgi * 3, 3, fgi % faceCount);
    }

    var mesh = new THREE.Mesh(matGeo, faceMats);
    mesh.position.copy(position);
    mesh.renderOrder = 56;
    kwPolyGroup.add(mesh);

    var centerMat = null;
    var centerMesh = null;
    if (KWP_FACE_MAP[gridName].center) {
      var centerGeo = new THREE.SphereGeometry(KWP_SIZE * 0.2, 6, 4);
      centerMat = new THREE.MeshBasicMaterial({
        color: HXC.num('grey-11', 0xffffff), transparent: true, opacity: 0.1, depthTest: false
      });
      centerMesh = new THREE.Mesh(centerGeo, centerMat);
      centerMesh.position.copy(position);
      centerMesh.renderOrder = 57;
      kwPolyGroup.add(centerMesh);
    }

    var wire = new THREE.LineSegments(
      new THREE.EdgesGeometry(geo),
      new THREE.LineBasicMaterial({ color: baseColor, transparent: true, opacity: 0.2, depthTest: false })
    );
    wire.position.copy(position);
    wire.renderOrder = 58;
    kwPolyGroup.add(wire);

    kwPolyDice[gridName] = { mesh: mesh, faceMats: faceMats, centerMat: centerMat, wire: wire };
  }

  (function buildKeyWispPolyhedra() {
    // Three hand octahedra (8 faces each)
    var grids = ['nav', 'wand', 'runes'];
    var colors = [HXC.num('grey-7', 0x8B8B8B), HXC.num('grey-7', 0x8B8B8B), HXC.num('grey-8', 0xA7A7A7)];
    var xPositions = [-KWP_SPACING, 0, KWP_SPACING];

    for (var gi = 0; gi < 3; gi++) {
      var geo = new THREE.OctahedronGeometry(KWP_SIZE, 0);
      buildPolyDie(grids[gi], geo, 8, colors[gi],
        new THREE.Vector3(xPositions[gi], KWP_Y, -0.2));
    }

    // Number die: dodecahedron (12 faces) floating above the three hands
    var numGeo = new THREE.DodecahedronGeometry(KWP_SIZE * 1.2, 0);
    buildPolyDie('nums', numGeo, 12, HXC.num('grey-9', 0xC3C3C3),
      new THREE.Vector3(0, KWP_Y + KWP_SPACING * 0.8, -0.15));
  })();

  // Update polyhedra face materials based on keyWisp state
  function updateKeyWispPolyhedra(time) {
    var grids = ['nav', 'wand', 'runes'];
    for (var gi = 0; gi < grids.length; gi++) {
      var gridName = grids[gi];
      var map = KWP_FACE_MAP[gridName];
      var die = kwPolyDice[gridName];
      if (!die || !map) continue;

      // Slow idle rotation
      die.mesh.rotation.y = time * 0.0003 + gi * 2.1;
      die.mesh.rotation.x = Math.sin(time * 0.0002 + gi) * 0.1;
      if (die.wire) {
        die.wire.rotation.copy(die.mesh.rotation);
      }

      // Update each face material based on key state
      for (var fi = 0; fi < map.keys.length && fi < die.faceMats.length; fi++) {
        var key = map.keys[fi];
        var kw = keyWisps[key];
        var mat = die.faceMats[fi];
        if (!kw || !mat) continue;

        var brightness = kw.flash * 0.9 + kw.chargeGlow * 0.7;
        mat.opacity = 0.08 + brightness * 0.7;

        if (kw.chargeGlow > 0.3 && _kwChargeColor) {
          mat.color.setHex(_kwChargeColor);
        } else if (brightness > 0.2) {
          mat.color.setHex(HXC.num('grey-11', 0xffffff));
        } else {
          mat.color.setHex([HXC.num('grey-7', 0x8B8B8B), HXC.num('grey-7', 0x8B8B8B), HXC.num('grey-8', 0xA7A7A7)][gi]);
        }
      }

      // Center key (S/G/K)
      var centerKw = keyWisps[map.center];
      if (centerKw && die.centerMat) {
        var cb = centerKw.flash * 0.8 + centerKw.chargeGlow * 0.9 + (centerKw.charging > 0 ? 0.5 : 0);
        die.centerMat.opacity = 0.05 + cb * 0.8;
        // S center shows element color when charged
        // S-charge element tints ALL three dice + center
        if (_sElement && S_ELEMENT_COLORS[_sElement]) {
          var elColor = S_ELEMENT_COLORS[_sElement];
          die.centerMat.color.setHex(elColor);
          die.centerMat.opacity = 0.5;
          if (die.wire) die.wire.material.color.setHex(elColor);
          if (die.wire) die.wire.material.opacity = 0.4;
        } else {
          die.centerMat.color.setHex(cb > 0.3 ? HXC.num('grey-11', 0xffffff) : HXC.num('grey-8', 0xaaaaaa));
          if (die.wire) die.wire.material.color.setHex([HXC.num('grey-7', 0x8B8B8B), HXC.num('grey-7', 0x8B8B8B), HXC.num('grey-8', 0xA7A7A7), HXC.num('grey-9', 0xC3C3C3)][gi]);
          if (die.wire) die.wire.material.opacity = 0.2;
        }
      }
    }
  }

  (function buildKeyWispData() {
    var _NAV  = [['q','w','e'],['a','s','d'],['z','x','c']];
    var _WAND = [['r','t','y'],['f','g','h'],['v','b','n']];
    var _RUNE = [['u','i','o'],['j','k','l'],['m',',','.']];
    var grids = [
      { name: 'nav',   keys: _NAV,  color: KEY_WISP_COLORS.nav,   drop: 0 },
      { name: 'wand',  keys: _WAND, color: KEY_WISP_COLORS.wand,  drop: KW_WAND_DROP },
      { name: 'runes', keys: _RUNE, color: KEY_WISP_COLORS.runes, drop: 0 }
    ];

    var gridPxW = 3 * KW_CELL;
    var totalPxW = 3 * gridPxW + 2 * KW_GAP;
    var startX = Math.floor((KW_CANVAS_W - totalPxW) / 2);

    // Number die keys: 0-9 + - = (d12)
    var runeRowY = 10;
    var numDieKeys = ['1','2','3','4','5','6','7','8','9','0','-','='];
    for (var ri = 0; ri < numDieKeys.length; ri++) {
      var rgi = Math.floor(ri / 3);
      var rci = ri % 3;
      var rx = startX + rgi * (gridPxW + KW_GAP) + rci * KW_CELL + KW_CELL / 2;
      keyWisps[numDieKeys[ri]] = {
        px: rx, py: runeRowY,
        flash: 0, chargeGlow: 0, charging: 0,
        baseColor: KEY_WISP_COLORS.rune_row, gridName: 'nums'
      };
    }

    // 3×3 grids below rune row, with perspective tilt (rows spread further apart toward bottom)
    var gridsStartY = runeRowY + KW_CELL + 4;
    for (var gi = 0; gi < grids.length; gi++) {
      var gd = grids[gi];
      var gx = startX + gi * (gridPxW + KW_GAP);
      for (var row = 0; row < 3; row++) {
        // Perspective: each row slightly more spaced than the last
        var rowY = gridsStartY + gd.drop + row * (KW_CELL + row * KW_ROW_TILT);
        for (var col = 0; col < 3; col++) {
          var key = gd.keys[row][col];
          keyWisps[key] = {
            px: gx + col * KW_CELL + KW_CELL / 2,
            py: rowY,
            flash: 0, chargeGlow: 0, charging: 0,
            baseColor: gd.color, gridName: gd.name
          };
        }
      }
    }
  })();

  function flashKeyWisp(key) {
    var kw = keyWisps[key];
    if (kw) kw.flash = 1.0;
    if (BOTTOM_TO_RUNE[key]) {
      var rkw = keyWisps[BOTTOM_TO_RUNE[key]];
      if (rkw) rkw.flash = 1.0;
    }
  }

  function flashAllKeyWisps() {
    for (var k in keyWisps) keyWisps[k].flash = 1.0;
  }

  function setChargeGlow(chargeKey) {
    for (var k in keyWisps) {
      var kw = keyWisps[k];
      if (chargeKey && k === chargeKey) {
        kw.chargeGlow = 1.0;
      } else if (kw.gridName === 'wand' || kw.gridName === 'nav') {
        kw.chargeGlow = 0;
      }
    }
    if (chargeKey && CHARGE_MODES[chargeKey]) {
      _kwChargeColor = CHARGE_MODES[chargeKey].color;
      var navGridKeys = ['q','w','e','a','s','d','z','x','c'];
      for (var ni = 0; ni < navGridKeys.length; ni++) {
        var nkw = keyWisps[navGridKeys[ni]];
        if (nkw) nkw.chargeGlow = 0.4;
      }
      // HUD box charge glow
      if (hudChargeMesh) {
        hudChargeMesh.material.color.setHex(CHARGE_MODES[chargeKey].color);
        hudChargeMesh.material.opacity = 0.04;
      }
      if (hudBoxLine) {
        hudBoxLine.material.color.setHex(CHARGE_MODES[chargeKey].color);
        hudBoxLine.material.opacity = 0.15;
      }
    } else {
      _kwChargeColor = null;
      if (hudChargeMesh) hudChargeMesh.material.opacity = 0;
      if (hudBoxLine) {
        hudBoxLine.material.color.setHex(HXC.num('grey-8', 0xA7A7A7));
        hudBoxLine.material.opacity = 0.08;
      }
    }
  }

  var NAV_DIR_TO_KEY = { nw:'q', n:'w', ne:'e', w:'a', center:'s', e:'d', sw:'z', s:'x', se:'c' };

  function updateKeyWisps(time) {
    // Sustain glow on held nav keys
    for (var dir in NAV_DIR_TO_KEY) {
      var nk = NAV_DIR_TO_KEY[dir];
      if (navKeys[dir] && keyWisps[nk]) {
        keyWisps[nk].flash = Math.max(keyWisps[nk].flash, 0.6);
      }
    }

    // S-charge stack visualization: persistent glow on stacked wand wisps
    if (_sCharged || _sCharging) {
      // S center glows while charging/charged
      if (keyWisps['s']) keyWisps['s'].chargeGlow = Math.max(keyWisps['s'].chargeGlow, _sCharged ? 0.8 : 0.4);
      // Stacked modes keep their wand wisps glowing with layered intensity
      for (var sci = 0; sci < _sChargeStack.length; sci++) {
        for (var ck in CHARGE_MODES) {
          if (CHARGE_MODES[ck].name === _sChargeStack[sci] && keyWisps[ck]) {
            // Layered rings: each stacked mode gets slightly different intensity
            keyWisps[ck].chargeGlow = Math.max(keyWisps[ck].chargeGlow, 0.5 + sci * 0.1);
          }
        }
      }
    }

    kwCtx.clearRect(0, 0, KW_CANVAS_W, KW_CANVAS_H);

    // ── Background: rune row box + 3 grid boxes ──
    var firstRune = keyWisps['1'], lastRune = keyWisps['9'];
    if (firstRune && lastRune) {
      // Rune row background
      kwCtx.fillStyle = HXC.rgba('grey-2', 0.12, [18,18,18]);
      kwCtx.fillRect(firstRune.px - KW_CELL / 2 - 2, firstRune.py - KW_CELL / 2,
        lastRune.px - firstRune.px + KW_CELL + 4, KW_CELL);
    }

    // Grid section backgrounds with separators
    var navQ = keyWisps['q'], runesDot = keyWisps['.'];
    if (navQ && runesDot) {
      var gTop = navQ.py - KW_CELL / 2 - 2;
      var gBot = runesDot.py + KW_CELL / 2 + 2;
      var gridPxW = 3 * KW_CELL;
      var sx = navQ.px - KW_CELL / 2 - 2;
      // Outer box
      kwCtx.strokeStyle = HXC.rgba('grey-5', 0.25, [86,86,86]);
      kwCtx.lineWidth = 0.5;
      kwCtx.strokeRect(sx, gTop, runesDot.px - navQ.px + KW_CELL + 4, gBot - gTop);
      // Grid separators
      for (var si = 1; si < 3; si++) {
        var sepX = sx + si * (gridPxW + KW_GAP) - KW_GAP / 2 + 2;
        kwCtx.beginPath();
        kwCtx.moveTo(sepX, gTop + 2);
        kwCtx.lineTo(sepX, gBot - 2);
        kwCtx.strokeStyle = HXC.rgba('grey-5', 0.15, [86,86,86]);
        kwCtx.stroke();
      }
    }

    // ── Draw each wisp ──
    for (var k in keyWisps) {
      var kw = keyWisps[k];

      // Decay flash
      if (kw.flash > 0) {
        kw.flash *= 0.92;
        if (kw.flash < 0.02) kw.flash = 0;
      }

      var idle = 0.1 + Math.sin(time * 0.003 + kw.px * 0.1) * 0.05;
      var brightness = idle + kw.flash * 0.88 + kw.chargeGlow * 0.6;
      brightness = Math.min(brightness, 1.0);

      // Draw position (may oscillate during charging)
      var drawX = kw.px;
      var drawY = kw.py;

      // Determine color
      var color = kw.baseColor;
      if (kw.chargeGlow > 0.3 && _kwChargeColor) {
        var cc = hexToRgb(_kwChargeColor);
        color = 'rgb(' + cc[0] + ',' + cc[1] + ',' + cc[2] + ')';
      }

      var cp = colorParts(color);

      // ── CHARGING state: growing + oscillating ──
      if (kw.charging > 0) {
        var chgT = time * 0.012;
        // Oscillate position along X axis (fly back and forth)
        drawX += Math.sin(chgT) * 3;
        drawY += Math.cos(chgT * 1.7) * 1.5;
        // Growing glow
        var chgR = 6 + Math.sin(chgT * 2) * 3;
        var chgBright = 0.5 + Math.sin(chgT * 3) * 0.3;
        var cg = kwCtx.createRadialGradient(drawX, drawY, 0, drawX, drawY, chgR);
        cg.addColorStop(0, 'rgba(' + cp[0] + ',' + cp[1] + ',' + cp[2] + ',' + chgBright + ')');
        cg.addColorStop(0.5, 'rgba(' + cp[0] + ',' + cp[1] + ',' + cp[2] + ',' + (chgBright * 0.4) + ')');
        cg.addColorStop(1, 'rgba(' + cp[0] + ',' + cp[1] + ',' + cp[2] + ',0)');
        kwCtx.fillStyle = cg;
        kwCtx.fillRect(drawX - chgR, drawY - chgR, chgR * 2, chgR * 2);
        // Core
        kwCtx.beginPath();
        kwCtx.arc(drawX, drawY, 2.5, 0, Math.PI * 2);
        kwCtx.fillStyle = HXC.rgba('grey-11', chgBright, [255,255,255]);
        kwCtx.fill();
        continue; // skip normal draw
      }

      // ── CHARGED state: steady lit with charge color ──
      if (kw.chargeGlow > 0.5) {
        var chgdR = 7 + Math.sin(time * 0.005) * 1;
        var chgdA = 0.6 + Math.sin(time * 0.004) * 0.1;
        var cg2 = kwCtx.createRadialGradient(drawX, drawY, 0, drawX, drawY, chgdR);
        cg2.addColorStop(0, 'rgba(' + cp[0] + ',' + cp[1] + ',' + cp[2] + ',' + chgdA + ')');
        cg2.addColorStop(0.3, 'rgba(' + cp[0] + ',' + cp[1] + ',' + cp[2] + ',' + (chgdA * 0.5) + ')');
        cg2.addColorStop(1, 'rgba(' + cp[0] + ',' + cp[1] + ',' + cp[2] + ',0)');
        kwCtx.fillStyle = cg2;
        kwCtx.fillRect(drawX - chgdR, drawY - chgdR, chgdR * 2, chgdR * 2);
        // Bright steady core
        kwCtx.beginPath();
        kwCtx.arc(drawX, drawY, 2, 0, Math.PI * 2);
        kwCtx.fillStyle = HXC.rgba('grey-11', 0.9, [255,255,255]);
        kwCtx.fill();
        // Glyph
        if (WAND_GLYPHS[k]) {
          kwCtx.fillStyle = HXC.rgba('grey-11', 0.6, [255,255,255]);
          kwCtx.font = '7px monospace';
          kwCtx.textAlign = 'center';
          kwCtx.textBaseline = 'middle';
          kwCtx.fillText(WAND_GLYPHS[k], drawX, drawY + 0.5);
        }
        continue;
      }

      // ── TAP / IDLE state: flash + gentle breathing ──
      var glowR = 4 + kw.flash * 5 + kw.chargeGlow * 2;
      var grad = kwCtx.createRadialGradient(drawX, drawY, 0, drawX, drawY, glowR);
      grad.addColorStop(0, 'rgba(' + cp[0] + ',' + cp[1] + ',' + cp[2] + ',' + (brightness * 0.7) + ')');
      grad.addColorStop(0.4, 'rgba(' + cp[0] + ',' + cp[1] + ',' + cp[2] + ',' + (brightness * 0.25) + ')');
      grad.addColorStop(1, 'rgba(' + cp[0] + ',' + cp[1] + ',' + cp[2] + ',0)');
      kwCtx.fillStyle = grad;
      kwCtx.fillRect(drawX - glowR, drawY - glowR, glowR * 2, glowR * 2);

      // Core dot
      var coreR = 1.2 + kw.flash * 2;
      kwCtx.beginPath();
      kwCtx.arc(drawX, drawY, coreR, 0, Math.PI * 2);
      kwCtx.fillStyle = HXC.rgba('grey-11', (0.15 + brightness * 0.85), [255,255,255]);
      kwCtx.fill();

      // Glyph (wand keys only, visible on flash)
      if (WAND_GLYPHS[k] && brightness > 0.3) {
        kwCtx.fillStyle = HXC.rgba('grey-11', (brightness * 0.35), [255,255,255]);
        kwCtx.font = '6px monospace';
        kwCtx.textAlign = 'center';
        kwCtx.textBaseline = 'middle';
        kwCtx.fillText(WAND_GLYPHS[k], drawX, drawY + 0.5);
      }

      // Number labels on rune row
      if (kw.gridName === 'rune_row' && brightness > 0.15) {
        kwCtx.fillStyle = HXC.rgba('grey-11', (brightness * 0.3), [255,255,255]);
        kwCtx.font = '5px monospace';
        kwCtx.textAlign = 'center';
        kwCtx.textBaseline = 'middle';
        kwCtx.fillText(k, drawX, drawY + 0.5);
      }
    }

    if (kwTexture) kwTexture.needsUpdate = true;
  }

  function buildHandLabel(text, color) {
    var c = document.createElement('canvas');
    c.width = 256; c.height = 32;
    var ctx = c.getContext('2d');
    ctx.fillStyle = color || '#A7A7A7';
    ctx.font = '12px "hanken-grotesk",sans-serif';
    ctx.textAlign = 'center';
    ctx.textBaseline = 'middle';
    var display = text.length > 18 ? text.substring(0, 16) + '..' : text;
    ctx.fillText(display, 128, 16);
    var tex = new THREE.CanvasTexture(c);
    var mat = new THREE.SpriteMaterial({ map: tex, transparent: true, opacity: 0.75, depthTest: false });
    var sprite = new THREE.Sprite(mat);
    sprite.scale.set(0.5, 0.06, 1);
    sprite.renderOrder = 52;
    return sprite;
  }

  function createHandTile(piece, faceIdx) {
    var group = new THREE.Group();
    var color = getPieceColor(piece);
    var sides = piece.currentSolid ? piece.currentSolid.face_sides : 3;

    // Build polygon shape for the face tile
    var r = HAND_TILE_SCALE;
    var shape = new THREE.Shape();
    for (var i = 0; i <= sides; i++) {
      var angle = (i / sides) * Math.PI * 2 - Math.PI / 2;
      var px = Math.cos(angle) * r;
      var py = Math.sin(angle) * r;
      if (i === 0) shape.moveTo(px, py); else shape.lineTo(px, py);
    }
    shape.closePath();

    // Filled tile
    var geo = new THREE.ShapeGeometry(shape);
    var mat = new THREE.MeshBasicMaterial({
      color: color, transparent: true, opacity: 0.7,
      side: THREE.DoubleSide, depthTest: false
    });
    var tile = new THREE.Mesh(geo, mat);
    tile.renderOrder = 50;
    group.add(tile);

    // Wireframe edge
    var edgeMat = new THREE.MeshBasicMaterial({
      color: HXC.num('grey-11', 0xffffff), transparent: true, opacity: 0.4,
      wireframe: true, depthTest: false
    });
    var edge = new THREE.Mesh(geo, edgeMat);
    edge.renderOrder = 51;
    group.add(edge);

    // Face number badge
    var bc = document.createElement('canvas');
    bc.width = 48; bc.height = 48;
    var bctx = bc.getContext('2d');
    bctx.fillStyle = HXC.rgba('grey-11', 1, [255,255,255]);
    bctx.font = 'bold 28px "hanken-grotesk",sans-serif';
    bctx.textAlign = 'center';
    bctx.textBaseline = 'middle';
    bctx.fillText(String(faceIdx + 1), 24, 24);
    var btex = new THREE.CanvasTexture(bc);
    var bmat = new THREE.SpriteMaterial({ map: btex, transparent: true, opacity: 0.9, depthTest: false });
    var badge = new THREE.Sprite(bmat);
    badge.scale.set(0.1, 0.1, 1);
    badge.position.z = 0.01;
    badge.renderOrder = 53;
    group.add(badge);

    // Label below tile
    var fc = piece.faceCards ? piece.faceCards[faceIdx] : null;
    var labelText = fc ? (fc.title || 'Face ' + (faceIdx + 1)) : 'Face ' + (faceIdx + 1);
    var label = buildHandLabel(labelText);
    label.position.y = -HAND_TILE_SCALE - 0.06;
    group.add(label);

    // Glow
    var glow = new THREE.PointLight(color, 0.2, 1.0, 2);
    group.add(glow);

    // Hitbox
    var hitGeo = new THREE.SphereGeometry(HAND_TILE_SCALE * 1.5, 8, 6);
    var hitMat = new THREE.MeshBasicMaterial({ visible: false });
    var hitbox = new THREE.Mesh(hitGeo, hitMat);
    hitbox.userData.isHudHit = true;
    group.add(hitbox);

    group.userData.tile = tile;
    group.userData.edge = edge;
    group.userData.glow = glow;
    group.userData.hitbox = hitbox;
    group.userData.badge = badge;

    return group;
  }

  function holdFace(piece, faceIdx) {
    if (!piece || faceIdx < 0) return;
    if (handSlots.length >= HAND_MAX) {
      console.log('\u25c7 Hand full (' + HAND_MAX + ' tiles)');
      return;
    }
    // Check for duplicate
    for (var i = 0; i < handSlots.length; i++) {
      if (handSlots[i].sourcePiece === piece && handSlots[i].faceIdx === faceIdx) {
        console.log('\u25c7 Already in hand');
        return;
      }
    }
    var tileGroup = createHandTile(piece, faceIdx);
    hudGroup.add(tileGroup);
    var fc = piece.faceCards ? piece.faceCards[faceIdx] : null;
    handSlots.push({
      sourcePiece: piece,
      faceIdx: faceIdx,
      faceCard: fc ? { title: fc.title, body: fc.body, ruby: fc.ruby } : null,
      tileGroup: tileGroup,
      revealed: false,
      cardSprite: null,
      phase: Math.random() * Math.PI * 2
    });
    reflowHand();
    console.log('\u270b Hand: +' + (fc ? fc.title : 'Face ' + (faceIdx + 1)) + ' (' + handSlots.length + ' cards)');
    updateThingWindow();
  }

  function removeFromHand(idx) {
    if (idx < 0 || idx >= handSlots.length) return;
    var slot = handSlots[idx];
    if (slot.cardSprite) { hudGroup.remove(slot.cardSprite); }
    hudGroup.remove(slot.tileGroup);
    slot.tileGroup.traverse(function(obj) {
      if (obj.geometry) obj.geometry.dispose();
      if (obj.material) { if (obj.material.map) obj.material.map.dispose(); obj.material.dispose(); }
    });
    handSlots.splice(idx, 1);
    reflowHand();
    console.log('\u270b Hand: removed (now ' + handSlots.length + ' cards)');
    updateThingWindow();
  }

  function toggleHudPin(piece) {
    // H key: hold the selected face of active piece
    if (!piece) return;
    var fIdx = piece.selectedFace >= 0 ? piece.selectedFace : 0;
    holdFace(piece, fIdx);
  }

  function isHudPinned(piece) {
    for (var i = 0; i < handSlots.length; i++) {
      if (handSlots[i].sourcePiece === piece) return true;
    }
    return false;
  }

  // Deck system — a die in HUD you draw from
  function createDeckClone(piece) {
    var clone = new THREE.Group();
    var solidIdx = piece.solidIdx !== undefined ? piece.solidIdx : 0;
    var geo = DECK_GEOS[solidIdx % DECK_GEOS.length];
    var color = getPieceColor(piece);
    var wireMat = new THREE.MeshBasicMaterial({ color: color, transparent: true, opacity: 0.3, wireframe: true, depthTest: false });
    var wire = new THREE.Mesh(geo, wireMat);
    wire.renderOrder = 50;
    clone.add(wire);
    var coreMat = new THREE.MeshBasicMaterial({ color: color, transparent: true, opacity: 0.6, depthTest: false });
    var core = new THREE.Mesh(geo, coreMat);
    core.scale.set(0.7, 0.7, 0.7);
    core.renderOrder = 51;
    clone.add(core);
    var glow = new THREE.PointLight(HXC.num('grey-10', 0xE1E1E1), 0.4, 1.5, 2); // gold glow for deck
    clone.add(glow);
    var label = buildHandLabel('\u2660 DECK');
    label.position.y = -0.28;
    clone.add(label);
    var hitGeo = new THREE.SphereGeometry(0.25, 8, 6);
    var hitMat = new THREE.MeshBasicMaterial({ visible: false });
    var hitbox = new THREE.Mesh(hitGeo, hitMat);
    hitbox.userData.isHudHit = true;
    hitbox.userData.isDeck = true;
    clone.add(hitbox);
    clone.userData.wire = wire;
    clone.userData.core = core;
    clone.userData.glow = glow;
    clone.userData.hitbox = hitbox;
    return clone;
  }

  function setDeck(piece) {
    if (deckHudClone) { hudGroup.remove(deckHudClone); deckHudClone = null; }
    if (deckPiece === piece) { deckPiece.isDeck = false; deckPiece = null; reflowHand(); updateThingWindow(); return; }
    deckPiece = piece;
    piece.isDeck = true;
    deckHudClone = createDeckClone(piece);
    hudGroup.add(deckHudClone);
    reflowHand();
    console.log('\u2660 Deck set: ' + (piece.label || 'Die #' + piece.id));
    updateThingWindow();
  }

  function drawFromDeck() {
    if (!deckPiece) return;
    startRoll(deckPiece, 'box');
    deckPiece._autoHold = true;
  }

  function updateHudSlots(time) {
    // Hand tile animations
    for (var i = 0; i < handSlots.length; i++) {
      var slot = handSlots[i];
      var tg = slot.tileGroup;

      // Idle float
      var floatY = Math.sin(time * 0.001 + slot.phase) * 0.008;
      var floatR = Math.sin(time * 0.0007 + slot.phase) * 0.05;
      tg.position.y = HAND_Y_OFFSET + floatY;
      tg.rotation.z = floatR;

      // Hover scale
      var target = (i === hoveredHudSlot) ? 1.4 : 1.0;
      var cur = tg.scale.x;
      tg.scale.setScalar(cur + (target - cur) * 0.12);

      // Hover glow
      tg.userData.glow.intensity = (i === hoveredHudSlot) ? 0.6 : 0.2;
      tg.userData.tile.material.opacity = (i === hoveredHudSlot) ? 0.9 : 0.7;
    }
    // Deck idle rotation
    if (deckHudClone) {
      deckHudClone.userData.wire.rotation.y = time * 0.001;
      deckHudClone.userData.wire.rotation.x = Math.sin(time * 0.0007) * 0.2;
      deckHudClone.userData.core.rotation.y = -time * 0.0007;
    }
  }

  window.CS.lighting.setup(scene);

  scene.add(gridFloorGroup);
  // Piece groups added via piece.root when pieces are created

  window.addEventListener('resize', function() {
    camera.aspect = window.innerWidth / window.innerHeight;
    camera.updateProjectionMatrix();
    renderer.setSize(window.innerWidth, window.innerHeight);
  });

  // ══════════════════════════════════════════════
  // Helpers
  // ══════════════════════════════════════════════

  function clearGroup(group) {
    group.traverse(function(obj) {
      if (obj.geometry) obj.geometry.dispose();
      if (obj.material) obj.material.dispose();
    });
    while (group.children.length > 0) group.remove(group.children[0]);
  }

  function clearNet(piece) {
    var p = piece || activePiece;
    if (!p) return;
    clearGroup(p.netGroup);
    clearGroup(p.mylarGroup);
    clearGroup(p.incircleGroup);
    p.faceMeshes = [];
    p.incircleFaceGroups = [];
    p.layoutData = null;
  }

  // ══════════════════════════════════════════════
  // Render net faces — flat XY, z = 0
  // No bounding-box centering offset — face 0 IS the origin
  // ══════════════════════════════════════════════


  function renderNet(piece, solid, layout) {
    clearNet(piece);
    piece.layoutData = layout;

    var sides = solid.face_sides;
    var baseColor = getPieceColor(piece);

    piece.netOffset = [0, 0];

    // Face meshes at z = 0
    // Determine how many faces are "filled" (have content packed in)
    var totalFaces = layout.positions.length;
    var filledCount = totalFaces; // default: all filled
    if (piece.globData) {
      if (piece.globData.subu_count !== undefined) {
        filledCount = Math.min(piece.globData.subu_count, totalFaces);
      } else if (piece.globData.packed_faces !== undefined) {
        filledCount = Math.min(piece.globData.packed_faces, totalFaces);
      }
    }

    for (var fi = 0; fi < layout.positions.length; fi++) {
      var pos = layout.positions[fi];
      if (!pos) continue;
      var verts = pos.verts;

      var shape = new THREE.Shape();
      shape.moveTo(verts[0][0], verts[0][1]);
      for (var vi = 1; vi < verts.length; vi++) {
        shape.lineTo(verts[vi][0], verts[vi][1]);
      }
      shape.closePath();

      var geo = new THREE.ShapeGeometry(shape);
      var isFilled = fi < filledCount;
      var t = layout.positions.length > 1 ? fi / (layout.positions.length - 1) : 0.5;
      var faceColor = new THREE.Color(baseColor);
      faceColor.offsetHSL(0, 0, (t - 0.5) * 0.15);

      var mat = new THREE.MeshStandardMaterial({
        color: faceColor,
        emissive: isFilled ? faceColor : new THREE.Color(HXC.num('grey-0', 0x000000)),
        emissiveIntensity: isFilled ? 0.25 : 0.0,
        metalness: isFilled ? 0.1 : 0.0,
        roughness: isFilled ? 0.4 : 0.8,
        transparent: true,
        opacity: isFilled ? 0.85 : 0.15,
        side: THREE.DoubleSide
      });

      var mesh = new THREE.Mesh(geo, mat);
      mesh.userData.faceIdx = fi;
      mesh.userData.piece = piece;
      mesh.userData.filled = isFilled;
      if (piece.renderTier === 'box') mat.opacity = 0.3;
      piece.netGroup.add(mesh);
      piece.faceMeshes.push(mesh);
    }

    // Hinge lines — only visible when flat (hidden during fold/3D)
    piece._hingeLines = [];
    var layoutHinges = layout.hinges || [];
    for (var hi = 0; hi < layoutHinges.length; hi++) {
      var h = layout.hinges[hi];
      var pts = [
        new THREE.Vector3(h.edgeA[0], h.edgeA[1], 0.001),
        new THREE.Vector3(h.edgeB[0], h.edgeB[1], 0.001)
      ];
      var hGeo = new THREE.BufferGeometry().setFromPoints(pts);
      var hLine = new THREE.Line(hGeo,
        new THREE.LineBasicMaterial({ color: HXC.num('grey-11', 0xffffff), transparent: true, opacity: 0.6 }));
      piece.netGroup.add(hLine);
      piece._hingeLines.push(hLine);
    }

    // Compute bounds
    var minX = Infinity, maxX = -Infinity, minY = Infinity, maxY = -Infinity;
    for (var i = 0; i < layout.positions.length; i++) {
      if (!layout.positions[i]) continue;
      var fv = layout.positions[i].verts;
      for (var v = 0; v < fv.length; v++) {
        if (fv[v][0] < minX) minX = fv[v][0];
        if (fv[v][0] > maxX) maxX = fv[v][0];
        if (fv[v][1] < minY) minY = fv[v][1];
        if (fv[v][1] > maxY) maxY = fv[v][1];
      }
    }
    piece.netBounds = { minX: minX, maxX: maxX, minY: minY, maxY: maxY };

    // Build optional layers (only at full tier)
    if (piece.renderTier === 'full') {
      if (piece.showMylar) { buildMylarSheets(piece, solid, layout); buildMylarHandles(piece, solid, layout); }
      if (piece.showIncircle) buildIncircles(piece, solid, layout);
    }
    updateAuraBox(piece);
    if (showGridFloor) buildGridFloor(solid, layout);
    buildPieceLabel(piece);

    console.log('◇ Cosmostack: ' + solid.solid + ' net — ' + layout.positions.length + ' faces, piece #' + piece.id);
  }

  var cameraLock = 'free'; // 'free', 'locked-piece', 'locked-all'
  var lastLPress = 0;

  function focusCameraOn(piece) {
    var nb = piece.netBounds;
    if (!nb || !piece.layoutData) return;
    var ox = piece.worldPos.x;
    var oy = piece.worldPos.y;
    var spanX = nb.maxX - nb.minX + piece.layoutData.polyRadius * 2;
    var spanY = nb.maxY - nb.minY + piece.layoutData.polyRadius * 2;
    var span = Math.max(spanX, spanY);
    var dist = span / (2 * Math.tan(camera.fov * Math.PI / 360));
    var camCx = (nb.minX + nb.maxX) / 2 + ox;
    var camCy = (nb.minY + nb.maxY) / 2 + oy;
    camera.position.set(camCx, camCy, dist * 0.8);
    camera.lookAt(camCx, camCy, 0);
    if (controls) controls.target.set(camCx, camCy, 0);
  }

  function focusCameraAll() {
    if (pieces.length === 0) return;
    var minX = Infinity, maxX = -Infinity, minY = Infinity, maxY = -Infinity;
    for (var pi = 0; pi < pieces.length; pi++) {
      var p = pieces[pi];
      var nb = p.netBounds;
      if (!nb) continue;
      var ox = p.worldPos.x, oy = p.worldPos.y;
      if (nb.minX + ox < minX) minX = nb.minX + ox;
      if (nb.maxX + ox > maxX) maxX = nb.maxX + ox;
      if (nb.minY + oy < minY) minY = nb.minY + oy;
      if (nb.maxY + oy > maxY) maxY = nb.maxY + oy;
    }
    var pad = (pieces[0] && pieces[0].layoutData) ? pieces[0].layoutData.polyRadius * 2 : 2;
    var spanX = maxX - minX + pad;
    var spanY = maxY - minY + pad;
    var span = Math.max(spanX, spanY);
    var dist = span / (2 * Math.tan(camera.fov * Math.PI / 360));
    var cx = (minX + maxX) / 2;
    var cy = (minY + maxY) / 2;
    camera.position.set(cx, cy, dist * 0.8);
    camera.lookAt(cx, cy, 0);
    if (controls) controls.target.set(cx, cy, 0);
  }

  // ══════════════════════════════════════════════
  // Mylar sheets — stacked BOTH directions from z=0
  // +Z = above net (toward viewer), -Z = below net (negative space)
  // Each level duplicated as mirror pair
  // ══════════════════════════════════════════════

  function buildMylarSheets(piece, solid, layout) {
    clearGroup(piece.mylarGroup);
    if (!layout || !layout.positions) return;

    var axes = ['x', 'y', 'z'];
    var layerAxes = piece.mylarLayer ? piece.mylarLayer.axes : piece.auraAxes;
    for (var ai = 0; ai < axes.length; ai++) {
      if (layerAxes[axes[ai]]) {
        buildAxisSheets(piece, solid, layout, axes[ai]);
      }
    }
  }

  function buildAxisSheets(piece, solid, layout, axis) {
    var sides = solid.face_sides;
    var radius = layout.polyRadius;
    var gridColor = SOLID_COLORS[piece.solidIdx || 0];
    var axisColor = AXIS_COLORS[axis];

    var tileRadius = radius / piece.subdivLevel;
    var tileApothem = tileRadius * Math.cos(Math.PI / sides);
    var sheetGap = tileApothem * 2.5;

    // Rotation to orient sheets in the correct plane
    // Z-axis sheets: XY plane (no rotation) — offset along Z
    // Y-axis sheets: XZ plane (rotate -90° around X) — offset along Y
    // X-axis sheets: YZ plane (rotate 90° around Y) — offset along X
    var axisGroup = new THREE.Group();
    if (axis === 'y') axisGroup.rotation.x = -Math.PI / 2;
    else if (axis === 'x') axisGroup.rotation.y = Math.PI / 2;

    // Build single bounding-box sheet shape for the whole Thing Box
    var nb = piece.netBounds;
    if (!nb) return;
    var pad = radius * 0.5;
    var boxShape = new THREE.Shape();
    boxShape.moveTo(nb.minX - pad, nb.minY - pad);
    boxShape.lineTo(nb.maxX + pad, nb.minY - pad);
    boxShape.lineTo(nb.maxX + pad, nb.maxY + pad);
    boxShape.lineTo(nb.minX - pad, nb.maxY + pad);
    boxShape.closePath();

    // Build subdivision lines per level, mirrored ±
    for (var level = 1; level <= piece.subdivLevel; level++) {
      geo.resetCollectors();
      for (var fi = 0; fi < layout.positions.length; fi++) {
        var pos = layout.positions[fi];
        if (!pos) continue;
        var verts = pos.verts;
        var ov = [];
        for (var vi = 0; vi < verts.length; vi++) ov.push([verts[vi][0], verts[vi][1]]);
        var gridSides = piece.mylarGridSides || sides;
        if (gridSides === 3) collectTriSub(ov[0], ov[1], ov[2], level);
        else if (gridSides === 4) collectQuadSub(ov[0], ov[1], ov[2], ov[3], level);
        else if (gridSides === 5) collectPentSub(ov, level);
      }

      var lineOpacity = 0.12 + (level / piece.subdivLevel) * 0.15;
      var directions = [1, -1];

      for (var di = 0; di < directions.length; di++) {
        var dir = directions[di];
        var offset = dir * level * sheetGap;
        var prevOffset = dir * (level - 1) * sheetGap;
        if (level === 1) prevOffset = 0;

        var color = dir > 0 ? axisColor.pos : axisColor.neg;

        // Single sheet silhouette spanning the whole Thing Box
        var sheetGeo = new THREE.ShapeGeometry(boxShape);
        var sheetMat = new THREE.MeshBasicMaterial({
          color: color, transparent: true,
          opacity: dir > 0 ? 0.035 : 0.02,
          side: THREE.DoubleSide, depthWrite: false
        });
        var sheetMesh = new THREE.Mesh(sheetGeo, sheetMat);
        sheetMesh.position.z = offset;
        sheetMesh.userData = { mylarLevel: level, mylarDir: dir, mylarAxis: axis, baseOffset: offset };
        axisGroup.add(sheetMesh);

        // Subdivision grid lines
        var _segs = geo.getSegments();
        var lineArr = new Float32Array(_segs.length / 4 * 6);
        for (var li = 0; li < _segs.length; li += 4) {
          var base = (li / 4) * 6;
          lineArr[base] = _segs[li];
          lineArr[base + 1] = _segs[li + 1];
          lineArr[base + 2] = offset;
          lineArr[base + 3] = _segs[li + 2];
          lineArr[base + 4] = _segs[li + 3];
          lineArr[base + 5] = offset;
        }
        var lineGeo = new THREE.BufferGeometry();
        lineGeo.setAttribute('position', new THREE.BufferAttribute(lineArr, 3));
        var lineSegs = new THREE.LineSegments(lineGeo, new THREE.LineBasicMaterial({
          color: color, transparent: true,
          opacity: dir > 0 ? lineOpacity : lineOpacity * 0.7,
          depthWrite: false
        }));
        lineSegs.userData = { mylarLevel: level, mylarDir: dir, mylarAxis: axis, baseOffset: offset };
        axisGroup.add(lineSegs);

        // Vertical columns connecting levels
        var _pts = geo.getPoints();
        var vertEdges = [];
        for (var pi = 0; pi < _pts.length; pi += 2) {
          vertEdges.push(_pts[pi], _pts[pi + 1], prevOffset, _pts[pi], _pts[pi + 1], offset);
        }
        if (vertEdges.length > 0) {
          var vertGeo = new THREE.BufferGeometry();
          vertGeo.setAttribute('position', new THREE.BufferAttribute(new Float32Array(vertEdges), 3));
          var vertSegs = new THREE.LineSegments(vertGeo,
            new THREE.LineBasicMaterial({
              color: color, transparent: true,
              opacity: dir > 0 ? 0.05 : 0.03,
              depthWrite: false
            }));
          vertSegs.userData = { mylarLevel: level, mylarDir: dir, mylarAxis: axis, baseOffset: offset, isVertical: true };
          axisGroup.add(vertSegs);
        }

        // Coordinate label in WORLD space — near its cage wall edge
        if (piece.netBounds) {
          var lc = document.createElement('canvas');
          lc.width = 128; lc.height = 64;
          var lctx = lc.getContext('2d');
          lctx.fillStyle = axisColor.label;
          lctx.globalAlpha = dir > 0 ? 1.0 : 0.6;
          lctx.font = 'bold 36px "hanken-grotesk",sans-serif';
          lctx.textAlign = 'center';
          lctx.textBaseline = 'middle';
          var posVal = Math.abs(offset);
          var posStr = posVal < 1 ? posVal.toFixed(2) : posVal < 10 ? posVal.toFixed(1) : Math.round(posVal).toString();
          var layerName = piece.mylarLayer ? piece.mylarLayer.name : '';
          var labelText = layerName
            ? layerName + '-' + axisColor.name + (dir > 0 ? '+' : '-') + posStr
            : axisColor.name + '-' + posStr;
          lctx.fillText(labelText, 64, 32);
          var lspr = new THREE.Sprite(new THREE.SpriteMaterial({
            map: new THREE.CanvasTexture(lc), transparent: true, opacity: 0.6, depthTest: false
          }));
          // Position at edge of cage wall in world coords
          var edgeX = piece.netBounds.maxX + radius * 0.25;
          var edgeY = piece.netBounds.maxY + radius * 0.25;
          var cX = (piece.netBounds.minX + piece.netBounds.maxX) / 2;
          var cY = (piece.netBounds.minY + piece.netBounds.maxY) / 2;
          if (axis === 'z') lspr.position.set(edgeX, cY + level * radius * 0.3 * dir, offset);
          else if (axis === 'y') lspr.position.set(cX + level * radius * 0.3 * dir, offset, edgeX);
          else if (axis === 'x') lspr.position.set(offset, cY + level * radius * 0.3 * dir, edgeX);
          lspr.userData = { mylarLevel: level, mylarDir: dir, mylarAxis: axis, baseOffset: offset };
          lspr.scale.set(radius * 0.35, radius * 0.18, 1);
          lspr.renderOrder = 5;
          piece.mylarGroup.add(lspr); // world space, not axisGroup
        }
      }
      geo.resetCollectors();
    }
    piece.mylarGroup.add(axisGroup);
  }

  // ══════════════════════════════════════════════
  // Grid floor — tiled polygon pattern at z = 0 (the reference plane)
  // ══════════════════════════════════════════════

  function buildGridFloor(solid, layout) {
    clearGroup(gridFloorGroup);
    if (!layout) return;

    var sides = solid.face_sides;
    var radius = layout.polyRadius;
    var matBg = new THREE.LineBasicMaterial({ color: HXC.num('grey-8', 0xA7A7A7), transparent: true, opacity: 0.06 });
    var extent = 10;
    var apothem = radius * Math.cos(Math.PI / sides);

    function addPolyFloor(nSides, r, cx, cy, rot) {
      var pts = polygonVerts(nSides, r, cx, cy, rot);
      var points = [];
      for (var i = 0; i <= pts.length; i++) {
        var p = pts[i % pts.length];
        points.push(new THREE.Vector3(p[0], p[1], -0.001));
      }
      var geo = new THREE.BufferGeometry().setFromPoints(points);
      gridFloorGroup.add(new THREE.Line(geo, matBg));
    }

    if (sides === 3) {
      var edgeLen = 2 * radius * Math.sin(Math.PI / 3);
      var b1x = edgeLen, b1y = 0;
      var b2x = edgeLen / 2, b2y = 3 * apothem;
      for (var i = -extent; i <= extent; i++) {
        for (var j = -extent; j <= extent; j++) {
          var cx = i * b1x + j * b2x;
          var cy = i * b1y + j * b2y;
          if (Math.abs(cx) > 20 || Math.abs(cy) > 20) continue;
          addPolyFloor(3, radius, cx, cy, Math.PI / 2);
          addPolyFloor(3, radius, cx + edgeLen / 2, cy + apothem, -Math.PI / 2);
        }
      }
    } else if (sides === 4) {
      for (var i = -extent; i <= extent; i++) {
        for (var j = -extent; j <= extent; j++) {
          var cx = (i + j) * radius;
          var cy = (j - i) * radius;
          if (Math.abs(cx) > 20 || Math.abs(cy) > 20) continue;
          addPolyFloor(4, radius, cx, cy, Math.PI / 4);
        }
      }
    } else if (sides === 5) {
      var spacing = radius * 2.2;
      for (var i = -extent; i <= extent; i++) {
        for (var j = -extent; j <= extent; j++) {
          var cx = i * spacing + (j % 2 ? spacing * 0.5 : 0);
          var cy = j * spacing * 0.88;
          if (Math.abs(cx) > 20 || Math.abs(cy) > 20) continue;
          var rot = (i + j) % 2 ? Math.PI / 2 : Math.PI / 2 + Math.PI / 5;
          addPolyFloor(5, radius * 0.75, cx, cy, rot);
        }
      }
    }
  }

  // ══════════════════════════════════════════════
  // Centroid + In-circle layer
  // For regular polygons: in-circle radius = apothem = R * cos(π/n)
  // Centroid = face center. In-circle touches each edge at its midpoint.
  // ══════════════════════════════════════════════

  function buildIncircles(piece, solid, layout) {
    clearGroup(piece.incircleGroup);
    piece.incircleFaceGroups = [];
    if (!layout || !layout.positions) return;

    var sides = solid.face_sides;
    var radius = layout.polyRadius;
    var inRadius = radius * Math.cos(Math.PI / sides); // apothem = in-circle radius
    var circleColor = HXC.num('grey-10', 0xE1E1E1);
    var circleSegments = 48;

    var zUp = 0.05; // float above face meshes

    for (var fi = 0; fi < layout.positions.length; fi++) {
      var pos = layout.positions[fi];
      if (!pos) continue;
      var cx = pos.center[0];
      var cy = pos.center[1];

      // Per-face group so fold transforms can be applied
      var faceGroup = new THREE.Group();
      faceGroup.userData.faceIdx = fi;

      // Centroid dot
      var dotGeo = new THREE.SphereGeometry(inRadius * 0.06, 8, 8);
      var dotMat = new THREE.MeshBasicMaterial({ color: circleColor, depthTest: false });
      var dot = new THREE.Mesh(dotGeo, dotMat);
      dot.position.set(cx, cy, zUp);
      dot.renderOrder = 10;
      faceGroup.add(dot);

      // In-circle ring
      var circPts = [];
      for (var ci = 0; ci <= circleSegments; ci++) {
        var angle = (ci / circleSegments) * Math.PI * 2;
        circPts.push(new THREE.Vector3(
          cx + Math.cos(angle) * inRadius,
          cy + Math.sin(angle) * inRadius,
          zUp
        ));
      }
      var circGeo = new THREE.BufferGeometry().setFromPoints(circPts);
      var circMat = new THREE.LineBasicMaterial({ color: circleColor, transparent: true, opacity: 0.5, depthTest: false });
      var circLine = new THREE.Line(circGeo, circMat);
      circLine.renderOrder = 10;
      faceGroup.add(circLine);

      // Radial lines — centroid to each vertex
      for (var vi = 0; vi < pos.verts.length; vi++) {
        var vx = pos.verts[vi][0];
        var vy = pos.verts[vi][1];
        var radPts = [
          new THREE.Vector3(cx, cy, zUp),
          new THREE.Vector3(vx, vy, zUp)
        ];
        var radGeo = new THREE.BufferGeometry().setFromPoints(radPts);
        var radMat = new THREE.LineBasicMaterial({ color: circleColor, transparent: true, opacity: 0.2, depthTest: false });
        var radLine = new THREE.Line(radGeo, radMat);
        radLine.renderOrder = 10;
        faceGroup.add(radLine);
      }

      // Face index label — canvas sprite
      var labelCanvas = document.createElement('canvas');
      labelCanvas.width = 128; labelCanvas.height = 128;
      var ctx = labelCanvas.getContext('2d');
      ctx.fillStyle = HXC.rgba('grey-10', 1, [225,225,225]);
      ctx.font = 'bold 80px "hanken-grotesk",sans-serif';
      ctx.textAlign = 'center';
      ctx.textBaseline = 'middle';
      ctx.fillText(String(fi), 64, 64);
      var labelTex = new THREE.CanvasTexture(labelCanvas);
      var labelMat = new THREE.SpriteMaterial({ map: labelTex, transparent: true, opacity: 0.8, depthTest: false });
      var label = new THREE.Sprite(labelMat);
      label.position.set(cx, cy, zUp + 0.01);
      label.scale.set(inRadius * 0.6, inRadius * 0.6, 1);
      label.renderOrder = 11;
      faceGroup.add(label);

      piece.incircleGroup.add(faceGroup);
      piece.incircleFaceGroups[fi] = faceGroup;
    }
  }

  // ══════════════════════════════════════════════
  // Fetch + load
  // ══════════════════════════════════════════════

  var solidPending = {}; // callbacks waiting for in-flight fetches
  function fetchSolid(p, q, cb) {
    var key = p + ',' + q;
    if (solidCache[key]) { cb(solidCache[key]); return; }
    // Coalesce: if already fetching this solid, queue callback
    if (solidPending[key]) { solidPending[key].push(cb); return; }
    solidPending[key] = [cb];
    fetch('/api/platonic/solid/' + p + '/' + q)
      .then(function(r) { return r.json(); })
      .then(function(data) {
        if (!data.error) solidCache[key] = data;
        var cbs = solidPending[key] || [];
        delete solidPending[key];
        for (var i = 0; i < cbs.length; i++) { try { cbs[i](data); } catch(e) { console.warn("Piece cb:", e); } }
      })
      .catch(function(e) {
        console.warn('Fetch solid failed:', e);
        var cbs = solidPending[key] || [];
        delete solidPending[key];
        for (var i = 0; i < cbs.length; i++) cbs[i]({ error: true });
      });
  }

  function loadPieceContent(piece, idx) {
    piece.solidIdx = idx;
    currentIdx = idx;
    piece.foldProgress = 1; piece.folding = false; piece.foldDir = -1;
    piece.netRotation = { x: 0, y: 0, z: 0 };
    applyNetRotation(piece);
    var s = SOLIDS[idx];
    fetchSolid(s.p, s.q, function(data) {
      if (data.error) return;
      piece.currentSolid = data;
      piece.loaded = true;
      piece.layoutData = layoutNet(data);
      piece._solidTransforms = null;
      // _solidDecomp removed — transforms are now simple objects
      clearGroup(piece.placeholderGroup);
      // Only render full net if this piece is active; otherwise just show cage
      if (piece === activePiece) {
        renderNet(piece, data, piece.layoutData);
        // Start folded (as 3D die)
        if (piece.foldProgress > 0) applyFold(piece, piece.foldProgress);
        // Apply stack if piece defaults to stacked view
        if (piece.stackProgress > 0) {
          computeStackPositions(piece);
          applyStack(piece, piece.stackProgress);
        }
        // Build aura box + handles now that netBounds exist
        updateAuraBox(piece);
      } else {
        piece.renderTier = 'box';
        buildIdleCage(piece);
      }
      // Reflow after each piece loads so boxes don't overlap
      reflowPieces();
    });
  }

  // ── Persist piece state to Portal ──

  var saveTimers = {};
  function savePieceState(piece) {
    if (!piece || !piece.thingId) return;
    var id = piece.thingId;
    if (saveTimers[id]) clearTimeout(saveTimers[id]);
    saveTimers[id] = setTimeout(function() {
      var pos = piece.root.position;
      var state = {
        citrine: {
          cosmostack: {
            x: +pos.x.toFixed(2),
            y: +pos.y.toFixed(2),
            z: +pos.z.toFixed(2)
          }
        },
        emerald: {
          cosmostack: {
            solidIdx: piece.solidIdx,
            worldPos: piece.worldPos,
            viewMode: piece.viewMode,
            foldProgress: Math.round(piece.foldProgress * 1000) / 1000,
            stackProgress: Math.round(piece.stackProgress * 1000) / 1000,
            foldInside: piece.foldInside,
            auraPadding: piece.auraPadding,
            auraLocked: piece.auraLocked,
            netRotation: piece.netRotation,
            showMylar: piece.showMylar,
            showIncircle: piece.showIncircle,
            subdivLevel: piece.subdivLevel,
            mylarLayerName: piece.mylarLayer ? piece.mylarLayer.name || '' : '',
            mylarAxes: piece.mylarLayer ? piece.mylarLayer.axes : { x: true, y: true, z: true }
          }
        }
      };
      fetch('/api/things/' + id + '/gems', {
        method: 'PATCH',
        headers: { 'Content-Type': 'application/json' },
        body: JSON.stringify({ gem_values: state })
      }).then(function(r) {
        if (r.ok) console.log('◇ Saved piece state [' + id.substring(0, 8) + ']');
        else console.warn('◇ Save failed:', r.status);
      }).catch(function(e) { console.warn('◇ Save error:', e); });
    }, 1000); // 1s debounce
  }

  // ══════════════════════════════════════════════
  // Keyboard
  // ══════════════════════════════════════════════

  // ── Tiered rendering: activate / deactivate pieces ──

  // Build die glyph label — number inside shape symbol, centered on the box
  function buildPieceLabel(piece) {
    if (piece.labelSprite) {
      piece.root.remove(piece.labelSprite);
      if (piece.labelSprite.material.map) piece.labelSprite.material.map.dispose();
      piece.labelSprite.material.dispose();
      piece.labelSprite = null;
    }
    if (piece.solidIdx === null || piece.solidIdx === undefined) return;
    var s = SOLIDS[piece.solidIdx];
    var sz = 128;
    var canvas = document.createElement('canvas');
    canvas.width = sz; canvas.height = sz;
    var ctx = canvas.getContext('2d');
    var color = getPieceColor(piece);
    var cr = (color >> 16) & 0xff, cg = (color >> 8) & 0xff, cb = color & 0xff;
    var cx = sz / 2, cy = sz / 2, r = sz * 0.42;
    // Draw glyph shape outline
    ctx.strokeStyle = 'rgba(' + cr + ',' + cg + ',' + cb + ',0.7)';
    ctx.lineWidth = 3;
    ctx.beginPath();
    var sides = s.p; // face polygon sides: 3=tri, 4=quad, 5=pent
    for (var i = 0; i <= sides; i++) {
      var angle = (i / sides) * Math.PI * 2 - Math.PI / 2;
      var px = cx + r * Math.cos(angle);
      var py = cy + r * Math.sin(angle);
      if (i === 0) ctx.moveTo(px, py); else ctx.lineTo(px, py);
    }
    ctx.closePath();
    ctx.stroke();
    // Number inside glyph
    ctx.fillStyle = 'rgba(' + cr + ',' + cg + ',' + cb + ',0.9)';
    ctx.font = 'bold ' + (s.faces >= 10 ? 44 : 52) + 'px "hanken-grotesk",sans-serif';
    ctx.textAlign = 'center';
    ctx.textBaseline = 'middle';
    ctx.fillText(String(s.faces), cx, cy + 2);
    var tex = new THREE.CanvasTexture(canvas);
    var mat = new THREE.SpriteMaterial({ map: tex, transparent: true, opacity: 0.85, depthTest: false });
    var sprite = new THREE.Sprite(mat);
    // Center on the box
    var nb = piece.netBounds;
    var lx = nb ? (nb.minX + nb.maxX) / 2 : 0;
    var ly = nb ? (nb.minY + nb.maxY) / 2 : 0;
    sprite.position.set(lx, ly, 0.1);
    sprite.scale.set(2, 2, 1);
    sprite.renderOrder = 15;
    piece.root.add(sprite);
    piece.labelSprite = sprite;

    // Name label below glyph — onyx name + piece number
    if (piece.nameSprite) {
      piece.root.remove(piece.nameSprite);
      if (piece.nameSprite.material.map) piece.nameSprite.material.map.dispose();
      piece.nameSprite.material.dispose();
    }
    var diceName = piece.label || 'Piece';
    var boxLabel = diceName + ' Box #' + piece.id;
    var nw = 512, nh = 48;
    var nc = document.createElement('canvas');
    nc.width = nw; nc.height = nh;
    var nctx = nc.getContext('2d');
    nctx.fillStyle = 'rgba(' + cr + ',' + cg + ',' + cb + ',0.75)';
    nctx.font = '14px "hanken-grotesk",sans-serif';
    nctx.textAlign = 'center';
    nctx.textBaseline = 'middle';
    // Truncate long names
    var displayLabel = boxLabel.length > 40 ? boxLabel.substring(0, 38) + '..' : boxLabel;
    nctx.fillText(displayLabel, nw / 2, nh / 2);
    var ntex = new THREE.CanvasTexture(nc);
    var nmat = new THREE.SpriteMaterial({ map: ntex, transparent: true, opacity: 0.7, depthTest: false });
    var nsprite = new THREE.Sprite(nmat);
    nsprite.position.set(lx, ly - 1.3, 0.1);
    nsprite.scale.set(3.5, 0.65, 1);
    nsprite.renderOrder = 15;
    piece.root.add(nsprite);
    piece.nameSprite = nsprite;
  }

  // Build color-tinted cage wireframe for idle display
  function buildIdleCage(piece) {
    clearGroup(piece.auraBoxGroup);
    if (!piece.loaded || !piece.currentSolid || !piece.layoutData) return;
    // Ensure netBounds exists (may not if renderNet was never called)
    if (!piece.netBounds) {
      var layout = piece.layoutData;
      var mnX = Infinity, mxX = -Infinity, mnY = Infinity, mxY = -Infinity;
      for (var i = 0; i < layout.positions.length; i++) {
        if (!layout.positions[i]) continue;
        var fv = layout.positions[i].verts;
        for (var v = 0; v < fv.length; v++) {
          if (fv[v][0] < mnX) mnX = fv[v][0];
          if (fv[v][0] > mxX) mxX = fv[v][0];
          if (fv[v][1] < mnY) mnY = fv[v][1];
          if (fv[v][1] > mxY) mxY = fv[v][1];
        }
      }
      piece.netBounds = { minX: mnX, maxX: mxX, minY: mnY, maxY: mxY };
    }
    var box = computeAuraBounds(piece);
    if (!box) return;
    piece.auraBox.minX = box.minX; piece.auraBox.maxX = box.maxX;
    piece.auraBox.minY = box.minY; piece.auraBox.maxY = box.maxY;
    piece.auraBox.minZ = box.minZ; piece.auraBox.maxZ = box.maxZ;
    var x0 = box.minX, x1 = box.maxX, y0 = box.minY, y1 = box.maxY, z0 = box.minZ, z1 = box.maxZ;
    var bw = x1 - x0, bh2 = y1 - y0, bd = z1 - z0;
    var cageColor = getPieceColor(piece);
    // Shiny solid box — visible AND clickable
    var boxGeo = new THREE.BoxGeometry(Math.max(bw, 0.5), Math.max(bh2, 0.5), Math.max(bd, 0.5));
    var boxMat = new THREE.MeshStandardMaterial({
      color: cageColor, emissive: cageColor, emissiveIntensity: 0.3,
      metalness: 0.6, roughness: 0.3,
      transparent: true, opacity: 0.35, side: THREE.DoubleSide,
      depthTest: false
    });
    var boxMesh = new THREE.Mesh(boxGeo, boxMat);
    boxMesh.position.set((x0 + x1) / 2, (y0 + y1) / 2, (z0 + z1) / 2);
    boxMesh.renderOrder = 3;
    boxMesh.userData.isAuraHit = true;
    boxMesh.userData.piece = piece;
    piece.auraBoxGroup.add(boxMesh);
    buildPieceLabel(piece);
  }

  function deactivatePiece(piece) {
    if (!piece || piece.renderTier === 'box') return;

    // Save position via savePieceState (includes citrine.cosmostack coordinates)
    if (piece.thingId) savePieceState(piece);

    // Clean up any fly cards + trace lines
    removeAllFlyCards(piece);
    piece.renderTier = 'box';
    // Return to closed view
    piece.viewMode = 'closed';
    piece.viewIdx = 0;
    piece._viewClosed = false;
    piece.foldProgress = 1;
    piece.stackProgress = 0;
    piece.folding = false;
    piece.stacking = false;
    piece._pendingStack = false;
    piece._pendingFold = false;
    piece._pendingClose = false;
    // Show label/glyph/name and Thing Box on idle boxes
    if (piece.labelSprite) piece.labelSprite.visible = true;
    if (piece.nameSprite) piece.nameSprite.visible = true;
    piece.auraBoxGroup.visible = true;
    // Dispose everything — cage only for idle pieces
    clearGroup(piece.mylarGroup);
    clearGroup(piece.incircleGroup);
    clearGroup(piece.netGroup);
    piece.faceMeshes = [];
    // Dispose mylar handles
    for (var i = 0; i < piece.mylarHandles.length; i++) {
      var h = piece.mylarHandles[i];
      h.group.traverse(function(obj) {
        if (obj.geometry) obj.geometry.dispose();
        if (obj.material) obj.material.dispose();
      });
      piece.root.remove(h.group);
    }
    piece.mylarHandles = [];
    // Dispose aura box handles
    for (var j = 0; j < piece.auraBoxHandles.length; j++) {
      var bh = piece.auraBoxHandles[j];
      bh.group.traverse(function(obj) {
        if (obj.geometry) obj.geometry.dispose();
        if (obj.material) obj.material.dispose();
      });
      piece.root.remove(bh.group);
    }
    piece.auraBoxHandles = [];
    buildIdleCage(piece);
  }

  function activatePiece(piece) {
    if (!piece || piece.renderTier === 'full') return;
    piece.renderTier = 'full';
    // Opening a closed box → set to fold view
    if (piece.viewMode === 'closed') {
      piece.viewMode = 'fold';
      piece.viewIdx = 1;
      piece._viewClosed = false;
    }
    // Thing Box stays visible when active — handles need their container
    piece.auraBoxGroup.visible = true;
    // Rebuild everything from cached solid data
    if (piece.loaded && piece.currentSolid && piece.layoutData) {
      // Re-render full net (face meshes) — this sets netBounds
      renderNet(piece, piece.currentSolid, piece.layoutData);
    }
    // Build aura box + handles AFTER renderNet (needs netBounds)
    updateAuraBox(piece);
    // Hide label/glyph AFTER renderNet (which rebuilds them)
    if (piece.labelSprite) piece.labelSprite.visible = false;
    if (piece.nameSprite) piece.nameSprite.visible = false;
    if (piece.loaded && piece.currentSolid && piece.layoutData) {
      // Apply current fold state
      if (piece.foldProgress > 0) applyFold(piece, piece.foldProgress);
      // Apply stack if in stack mode
      if (piece.stackProgress > 0) {
        computeStackPositions(piece);
        applyStack(piece, piece.stackProgress);
      }
      // Mylar + handles
      if (piece.showMylar) {
        buildMylarSheets(piece, piece.currentSolid, piece.layoutData);
        buildMylarHandles(piece, piece.currentSolid, piece.layoutData, true);
      }
      if (piece.showIncircle) {
        buildIncircles(piece, piece.currentSolid, piece.layoutData);
      }
      updateAuraBox(piece);
      // Snap box handles
      for (var bh = 0; bh < piece.auraBoxHandles.length; bh++) {
        piece.auraBoxHandles[bh].group.position.copy(piece.auraBoxHandles[bh].target);
        piece.auraBoxHandles[bh].arrived = true;
        piece.auraBoxHandles[bh].flyDelay = 0;
      }
    }
  }

  function switchActivePiece(newPiece) {
    if (newPiece === activePiece) return;
    hoveredHandleIdx = -1;
    hoveredBoxHandleIdx = -1;
    deactivatePiece(activePiece);
    activePiece = newPiece;
    activatePiece(activePiece);
    bus.emit('activePiece', newPiece);
    csState.activePiece = newPiece;
    // Refresh roll window for new piece
    if (ui.getThingWindowVisible()) updateThingWindow();
    if (activePiece && activePiece.selectedFace >= 0) highlightSelectedFace(activePiece);
    // Auto-focus camera only when locked to piece
    if (cameraLock === 'locked-piece' && newPiece) focusCameraOn(newPiece);
  }

  // ── Spawn piece ──

  function spawnPiece(solidIdx) {
    var pos = { x: 0, y: 0 };
    // Temporary position — reflow will fix it
    var n = pieces.length;
    pos.x = n * 10;
    pos.y = 0;
    var piece = createPiece(nextPieceId++);
    piece.worldPos = pos;
    piece.root.position.set(pos.x, pos.y, 0);
    scene.add(piece.root);
    pieces.push(piece);
    bus.emit('piecesChanged', pieces); csState.pieces = pieces;
    switchActivePiece(piece);

    if (solidIdx !== undefined) {
      loadPieceContent(piece, solidIdx);
    } else {
      // Build placeholder box
      buildPlaceholderBox(piece);
    }
    console.log('◇ Spawned piece #' + piece.id + (solidIdx !== undefined ? ' → ' + SOLIDS[solidIdx].name : ' (empty)'));
    return piece;
  }

  function buildPlaceholderBox(piece) {
    clearGroup(piece.placeholderGroup);
    // Size from content: more faces = bigger box
    var faceCount = piece.currentSolid ? piece.currentSolid.face_indices.length :
                    (piece.faceCards ? piece.faceCards.length : 4);
    var size = 1.2 + Math.sqrt(faceCount) * 0.3; // 4 faces → 1.8, 12 → 2.24, 20 → 2.54
    var edges = [];
    var h = size / 2;
    var corners = [
      [-h,-h,-h], [h,-h,-h], [h,h,-h], [-h,h,-h],
      [-h,-h,h], [h,-h,h], [h,h,h], [-h,h,h]
    ];
    var pairs = [[0,1],[1,2],[2,3],[3,0],[4,5],[5,6],[6,7],[7,4],[0,4],[1,5],[2,6],[3,7]];
    for (var i = 0; i < pairs.length; i++) {
      var a = corners[pairs[i][0]], b = corners[pairs[i][1]];
      edges.push(a[0],a[1],a[2], b[0],b[1],b[2]);
    }
    var geo = new THREE.BufferGeometry();
    geo.setAttribute('position', new THREE.BufferAttribute(new Float32Array(edges), 3));
    var mat = new THREE.LineBasicMaterial({ color: HXC.num('grey-5', 0x565656), transparent: true, opacity: 0.4, depthTest: false });
    var wireframe = new THREE.LineSegments(geo, mat);
    wireframe.renderOrder = 3;
    piece.placeholderGroup.add(wireframe);

    // Solid fill — subtle tinted glass so box feels physical, not just wireframe
    var fillGeo = new THREE.BoxGeometry(size, size, size);
    var fillMat = new THREE.MeshBasicMaterial({
      color: HXC.num('grey-3', 0x272727), transparent: true, opacity: 0.04,
      side: THREE.DoubleSide, depthWrite: true, depthTest: true
    });
    var fillMesh = new THREE.Mesh(fillGeo, fillMat);
    fillMesh.renderOrder = 2;
    piece.placeholderGroup.add(fillMesh);

    // Hit mesh for raycasting — solid, depth-tested so it occludes properly
    var hitGeo = new THREE.BoxGeometry(size, size, size);
    var hitMat = new THREE.MeshBasicMaterial({
      transparent: true, opacity: 0.0, side: THREE.DoubleSide,
      depthWrite: true, depthTest: true, colorWrite: false
    });
    var hitMesh = new THREE.Mesh(hitGeo, hitMat);
    hitMesh.userData.isPlaceholderHit = true;
    hitMesh.userData.piece = piece;
    piece.placeholderGroup.add(hitMesh);
  }

  // Visual mode indicator — listen for Shift toggle
  window.addEventListener('hexinputmode', function(e) {
    renderer.domElement.style.outline = e.detail === 'world' ? '1px solid rgba(225,225,225,0.3)' : 'none';
  });

  // Click canvas also enters world mode
  renderer.domElement.addEventListener('pointerdown', function() {
    if (window.hexInputMode !== 'world') {
      window.hexInputMode = 'world';
      renderer.domElement.style.outline = '1px solid rgba(225,225,225,0.3)';
      window.dispatchEvent(new CustomEvent('hexinputmode', { detail: 'world' }));
      bus.emit('inputMode', 'world'); csState.inputMode = 'world';
    }
  });

  // ══════════════════════════════════════════════
  // RUNEBOARD — 3-Grid Ritualized Keyboard System
  // ══════════════════════════════════════════════
  //
  //   1  2  3 │ 4  5  6 │ 7  8  9    ← Rune Row (numberline)
  //   Q  W  E │ R  T  Y │ U  I  O    ← Grid Row 1
  //   A  S  D │ F  G  H │ J  K  L    ← Grid Row 2
  //   Z  X  C │ V  B  N │ M  ,  .    ← Grid Row 3
  //   ─────── │ ─────── │ ───────
  //     NAV      WAND      RUNES
  //
  // Action Bar: Space, Tab, Escape, Enter, [ ] + -

  // Grid position maps: key → {grid, row, col}
  var GRID_MAP = {};
  var NAV_KEYS   = [['q','w','e'],['a','s','d'],['z','x','c']];
  var WAND_KEYS  = [['r','t','y'],['f','g','h'],['v','b','n']];
  var RUNE_KEYS  = [['u','i','o'],['j','k','l'],['m',',','.']];
  // Rune Row: 1-9 map to top row of each grid
  var RUNE_ROW = { '1':'q','2':'w','3':'e', '4':'r','5':'t','6':'y', '7':'u','8':'i','9':'o' };

  (function buildGridMap() {
    var grids = [['nav', NAV_KEYS], ['wand', WAND_KEYS], ['runes', RUNE_KEYS]];
    for (var gi = 0; gi < grids.length; gi++) {
      var gname = grids[gi][0], rows = grids[gi][1];
      for (var ri = 0; ri < 3; ri++) {
        for (var ci = 0; ci < 3; ci++) {
          GRID_MAP[rows[ri][ci]] = { grid: gname, row: ri, col: ci, pos: ri * 3 + ci };
        }
      }
    }
  })();

  function resolveKey(key) {
    var lk = key.length === 1 ? key.toLowerCase() : '';
    if (GRID_MAP[lk]) return GRID_MAP[lk];
    // Rune Row: number keys alias grid row 0
    if (RUNE_ROW[key]) return GRID_MAP[RUNE_ROW[key]];
    return null;
  }

  // Nav keys held state (replaces arrowKeys)
  var navKeys = {};

  // ── Charge system ──
  // Wand keys (T/F/G/H/V/B) are chargeable. Hold 400ms → enters charged mode.
  // While charged, Nav grid (WASD) becomes directional modifier.
  var CHARGE_TIME = 400;
  var chargedKey = null;
  var _chargeTimer = null;
  var _chargeCandidate = null;
  var _chargeConsumed = false;

  var CHARGE_MODES = {
    't': { name: 'speed',  color: HXC.num('grey-7', 0x8B8B8B), glyph: '▲' },
    'f': { name: 'rotate', color: HXC.num('grey-8', 0xA7A7A7), glyph: '⟳' },
    'g': { name: 'move',   color: HXC.num('grey-10', 0xE1E1E1), glyph: '⬡' },
    'h': { name: 'hud',    color: HXC.num('grey-7', 0x8B8B8B), glyph: '◇' },
    'v': { name: 'fold',   color: HXC.num('grey-7', 0x8B8B8B), glyph: '▽' },
    'b': { name: 'earth',  color: HXC.num('grey-8', 0xA7A7A7), glyph: '▼' }
  };

  // Speed multiplier — T charge cycles 1x→2x→3x→4x
  var navSpeedLevel = 0;  // 0=1x, 1=2x, 2=3x, 3=4x
  var NAV_SPEED_MULT = [1, 2, 3, 4];

  // Legacy alias for animate loop references
  var CHARGE_COLORS = {};
  for (var ck in CHARGE_MODES) CHARGE_COLORS[ck] = CHARGE_MODES[ck].color;

  var CHARGEABLE_KEYS = { t:1, f:1, g:1, h:1, v:1, b:1 };

  function startCharge(key) {
    var lk = key.toLowerCase();
    if (!CHARGEABLE_KEYS[lk]) return false;
    if (chargedKey === lk) { cancelCharge(); return true; }
    cancelCharge();
    _chargeCandidate = lk;
    _chargeConsumed = false;
    // Visual: start charging animation on wisp
    if (keyWisps[lk]) keyWisps[lk].charging = 1;
    _chargeTimer = setTimeout(function() {
      chargedKey = lk;
      _chargeCandidate = null;
      _chargeTimer = null;
      if (keyWisps[lk]) keyWisps[lk].charging = 0;
      // T (speed): cycle speed level on charge
      if (lk === 't') {
        navSpeedLevel = (navSpeedLevel + 1) % NAV_SPEED_MULT.length;
        console.log('◇ Speed: ' + NAV_SPEED_MULT[navSpeedLevel] + 'x');
        // Auto-release — speed is persistent, not held
        chargedKey = null;
        _chargeConsumed = true;
        setChargeGlow(null);
        return;
      }
      activateChargeWisp(lk);
      setChargeGlow(lk);
      var mode = CHARGE_MODES[lk];
      console.log('◇ Charged: ' + (mode ? mode.glyph + ' ' + mode.name : lk.toUpperCase()));
    }, CHARGE_TIME);
    return true;
  }

  function activateChargeWisp(lk) {
    if (faceWisp && activePiece) {
      var nb = activePiece.netBounds;
      if (nb) {
        var cx = (nb.minX + nb.maxX) / 2;
        var cy = (nb.minY + nb.maxY) / 2;
        setFaceWispTarget(new THREE.Vector3(cx, cy, 0.5));
      }
      var col = CHARGE_COLORS[lk] || HXC.num('grey-11', 0xFFFFFF);
      faceWisp.shell.material.color.setHex(col);
      faceWisp.light.color.setHex(col);
      faceWisp.engaged = true;
      faceWisp.engageType = 'charge';
    }
  }

  function cancelCharge() {
    if (_chargeTimer) { clearTimeout(_chargeTimer); _chargeTimer = null; }
    // Clear charging visual on candidate
    if (_chargeCandidate && keyWisps[_chargeCandidate]) keyWisps[_chargeCandidate].charging = 0;
    _chargeCandidate = null;
    if (chargedKey) {
      chargedKey = null;
      _chargeConsumed = false;
      setChargeGlow(null);
      if (faceWisp) {
        var icc = getFaceWispIdleColor();
        faceWisp.shell.material.color.setHex(icc);
        faceWisp.light.color.setHex(icc);
        if (faceWisp.engageType === 'charge') {
          faceWisp.engaged = false;
          faceWisp.engageType = null;
          setFaceWispTarget(behindCamera());
        }
      }
    }
  }

  // ── Grid Handlers ──

  function handleNav(binding, e) {
    var navDir = ['nw','n','ne','w','center','e','sw','s','se'][binding.pos];

    // S key = universal charge (center of nav grid)
    if (navDir === 'center') {
      e.preventDefault();
      if (e.repeat) return;
      // Start S-hold → cycle state after 300ms
      _sCharging = true;
      _sConsumed = false;
      if (keyWisps['s']) keyWisps['s'].charging = 1;
      _sChargeTimer = setTimeout(function() {
        _sCharged = true;
        _sCharging = false;
        _sChargeTimer = null;

        // Cycle: fire → earth → air → stateless → fire
        var curIdx = S_ELEMENTS.indexOf(_sElement);
        var nextIdx = (curIdx + 1) % S_ELEMENTS.length;
        _sElement = S_ELEMENTS[nextIdx];
        _sChargeStack = []; // clear stack on state change
        if (keyWisps['s']) keyWisps['s'].charging = 0;

        // Flash wisps with state color
        var stateColor = _sElement ? S_ELEMENT_COLORS[_sElement] : null;
        var allKeys = ['q','w','e','a','s','d','z','x','c','u','i','o','j','k','l','m',',','.'];
        for (var fi = 0; fi < allKeys.length; fi++) {
          if (keyWisps[allKeys[fi]]) keyWisps[allKeys[fi]].chargeGlow = _sElement ? 0.4 : 0;
        }

        // Update Head Wisp to reflect new element (sw-020)
        if (faceWisp) {
          var ewc = getFaceWispIdleColor();
          faceWisp.shell.material.color.setHex(ewc);
          faceWisp.core.material.color.setHex(ewc);
          faceWisp.light.color.setHex(ewc);
        }

        if (_sElement) {
          console.log('◇ State: ' + S_ELEMENT_GLYPHS[_sElement] + ' ' + _sElement);
        } else {
          console.log('◇ State: ○ stateless');
        }
      }, S_CHARGE_TIME);
      return;
    }

    // If S is charged, nav keys become directional modifiers
    if (_sCharged && navDir !== 'center') {
      // Dual Wand left hand: look direction while charged
      // The actual action depends on stacked charge contexts
      navKeys[navDir] = true;
      navKeys._charged = true;
      navKeys._chargeStack = _sChargeStack.slice();
      e.preventDefault();
      return;
    }

    // Normal nav: held for continuous camera orbit
    navKeys[navDir] = true;
    navKeys._shift = e.shiftKey;
    e.preventDefault();
  }

  // S keyup: handle tap vs charge release
  function handleSRelease() {
    if (_sChargeTimer) { clearTimeout(_sChargeTimer); _sChargeTimer = null; }
    if (keyWisps['s']) keyWisps['s'].charging = 0;

    if (_sCharging && !_sCharged) {
      // S was tapped (released before 300ms) → quick action
      _sCharging = false;
      var ap = activePiece;
      if (ap && ap.selectedFace >= 0 && faceWisp) {
        startWispEmerge(ap, ap.selectedFace);
        showWispMenu();
        console.log('◇ S: engage face ' + (ap.selectedFace + 1));
      } else if (ap) {
        toggleThingWindow();
      }
    }

    // On release: clear charge state but KEEP element
    // Next S-press will re-enter charge at current element (or cycle)
    _sCharging = false;
    _sCharged = false;
    _kCharged = false;
    _sConsumed = false;
    navKeys._charged = false;
    // _sElement persists — next S-hold re-enters at same element
    // _sChargeStack persists — wand stacks carry across charges
  }

  // Cancel S-charge explicitly (e.g., Escape, or second S-tap while armed)
  function cancelSCharge() {
    _sCharged = false;
    _sCharging = false;
    _kCharged = false;
    _sConsumed = false;
    _sChargeStack = [];
    _sElement = null;
    if (_sChargeTimer) { clearTimeout(_sChargeTimer); _sChargeTimer = null; }
    if (keyWisps['s']) { keyWisps['s'].charging = 0; keyWisps['s'].chargeGlow = 0; }
    navKeys._charged = false;
    navKeys._chargeStack = [];
  }

  function handleWand(binding, e) {
    var ap = activePiece;
    var lk = WAND_KEYS[binding.row][binding.col];
    if (e.repeat) return;

    if (keyWisps[lk]) keyWisps[lk].flash = 0.8;
    // Stateless (null) = wand keys dead, pure nav/walk only
    if (_sElement === null) return;
    var element = _sElement || 'air'; // undefined = first boot, default air

    // State charged (S held) → stack contexts for nav modifier
    if (_sCharged) {
      if (CHARGE_MODES[lk]) {
        if (_chordTimer) clearTimeout(_chordTimer);
        _chordKeys.push(lk);
        _chordTimer = setTimeout(function() {
          for (var ci = 0; ci < _chordKeys.length; ci++) {
            var ck = _chordKeys[ci];
            var cn = CHARGE_MODES[ck].name;
            var cidx = _sChargeStack.indexOf(cn);
            if (cidx >= 0) _sChargeStack.splice(cidx, 1);
            else _sChargeStack.push(cn);
            if (keyWisps[ck]) keyWisps[ck].chargeGlow = 0.8;
          }
          console.log('\u25c7 State stack: [' + _sChargeStack.join('+') + ']');
          _chordKeys = []; _chordTimer = null;
        }, CHORD_WINDOW);
      }
      e.preventDefault();
      return;
    }

    // All wand actions routed through State element
    switch (lk) {
      case 'r':
        if (element === 'air') { rollMode = rollMode === 'box' ? 'free' : 'box'; console.log('\u25c7 Roll mode: ' + rollMode); bus.emit('rollModeChanged', rollMode); csState.rollMode = rollMode; }
        else if (element === 'fire' && ap) { startRoll(ap, rollMode); }
        else if (element === 'earth') { var isOn = toggleRollRecording(); console.log('\u25c7 Roll recording: ' + (isOn ? 'ON' : 'OFF')); }
        break;
      case 't':
        if (element === 'air') { navSpeedLevel = (navSpeedLevel + 1) % NAV_SPEED_MULT.length; console.log('\u25c7 Speed: ' + NAV_SPEED_MULT[navSpeedLevel] + 'x'); }
        else if (element === 'fire') { spawnPiece(0); console.log('\u25c7 Spawned'); }
        else if (element === 'earth' && ap) { savePieceState(ap); console.log('\u25c7 Saved'); }
        break;
      case 'y':
        if (!ap) return;
        if (element === 'air') { ap.viewIdx = (ap.viewIdx + 1) % VIEW_MODES.length; ap.viewMode = VIEW_MODES[ap.viewIdx]; transitionToView(ap); console.log('\u25c7 View: ' + ap.viewMode); bus.emit('viewChanged', { piece: ap, view: ap.viewMode }); }
        else if (element === 'fire') { smashDie(ap); }
        else if (element === 'earth') { console.log('\u25c7 Export: TODO'); }
        break;
      case 'f':
        if (!ap) return;
        if (element === 'air') { rollFace(-1); console.log('\u25c7 Face \u2190 ' + (ap.selectedFace + 1)); }
        else if (element === 'fire') { _sChargeStack = ['rotate']; console.log('\u25c7 Rotate armed'); }
        else if (element === 'earth') { console.log('\u25c7 Rotation lock: TODO'); }
        break;
      case 'g':
        if (!ap) return;
        if (element === 'air') { showGridFloor = !showGridFloor; if (showGridFloor && ap.currentSolid && ap.layoutData) buildGridFloor(ap.currentSolid, ap.layoutData); else clearGroup(gridFloorGroup); console.log('\u25c7 Grid: ' + (showGridFloor ? 'ON' : 'OFF')); }
        else if (element === 'fire') { _sChargeStack = ['move']; console.log('\u25c7 Move armed'); }
        else if (element === 'earth') { ap._positionLocked = !ap._positionLocked; console.log('\u25c7 Position: ' + (ap._positionLocked ? 'LOCKED' : 'unlocked')); }
        break;
      case 'h': // HUD — select and control the HUD Thing Box
        if (element === 'air') {
          // △ air + H = HUD select (toggle HUD wireframe visibility)
          if (hudBoxLine) { hudBoxLine.visible = !hudBoxLine.visible; console.log('\u25c7 HUD: ' + (hudBoxLine.visible ? 'visible' : 'hidden')); }
        } else if (element === 'fire') {
          // ▲ fire + H = HUD adjust (arm nav for HUD resize — N/S = height, E/W = width)
          _sChargeStack = ['hud'];
          console.log('\u25c7 HUD adjust armed — nav to resize');
        } else if (element === 'earth') {
          // ▼ earth + H = HUD lock (freeze HUD layout)
          console.log('\u25c7 HUD locked');
        }
        break;
      case 'v':
        if (!ap) return;
        if (element === 'air') { toggleThingWindow(); console.log('\u25c7 Window: ' + (ui.getThingWindowVisible() ? 'OPEN' : 'CLOSED')); }
        else if (element === 'fire') { if (!ap.folding) { ap.folding = true; ap.foldDir = ap.foldProgress > 0.5 ? -1 : 1; } else ap.foldDir = -ap.foldDir; console.log('\u25c7 Fold'); }
        else if (element === 'earth') { ap.foldInside = !ap.foldInside; if (ap.foldProgress > 0) applyFold(ap, ap.foldProgress); console.log('\u25c7 Fold: ' + (ap.foldInside ? 'INSIDE' : 'OUTSIDE')); }
        break;
      case 'b':
        if (!ap) return;
        if (element === 'air') { ap.showMylar = !ap.showMylar; if (ap.showMylar && ap.currentSolid && ap.layoutData) { buildMylarSheets(ap, ap.currentSolid, ap.layoutData); buildMylarHandles(ap, ap.currentSolid, ap.layoutData); } else { clearGroup(ap.mylarGroup); ap.mylarHandles.forEach(function(h) { ap.root.remove(h.group); }); ap.mylarHandles = []; } updateAuraBox(ap); console.log('\u25c7 Mylar: ' + (ap.showMylar ? 'ON' : 'OFF')); }
        else if (element === 'fire') { enterDie(ap); }
        else if (element === 'earth') { _sChargeStack = ['earth']; console.log('\u25c7 Tint armed'); }
        break;
      case 'n':
        if (element === 'fire' && ap) { gazeDie(ap); }
        else if (element === 'earth') { spawnNavDie(); }  // hc-001: earth+N spawns HexCube nav die
        else { spawnPiece(); console.log('\u25c7 Spawned empty'); }
        break;
    }
  }

  // ── S-Charge system: S is the universal charge key (center of nav grid) ──
  // Hold S → enters charge mode. While charging, tap wand keys (T/F/G/H/V/B) to stack contexts.
  // Release S → armed. Next nav or rune key fires with all stacked contexts.
  // Tap S (quick press) → fire stacked sequence / confirm / wisp engage.
  // Dual Wand: left hand (QWEASDZXC) = look/direction, right hand (UIO/JKL/M,.) = move/action
  var _sCharging = false;     // S is being held
  var _sCharged = false;      // S hold completed (board is charged)
  var _sChargeTimer = null;
  var _sConsumed = false;     // charged action was used
  var _sChargeStack = [];     // stacked charge contexts (e.g. ['move','rotate'])
  var S_CHARGE_TIME = 300;    // ms to charge

  // Elemental state cycle: S-tap while charged cycles Air→Fire→Earth→neutral
  // State cycle: fire → earth → air → stateless → fire (loops)
  // Air = default wand behavior. Stateless = wand dead, pure nav/walk only.
  var S_ELEMENTS = ['fire', 'earth', 'air', null]; // null = stateless
  var S_ELEMENT_COLORS = { fire: HXC.num('grey-7', 0x8B8B8B), earth: HXC.num('grey-8', 0xA7A7A7), air: HXC.num('grey-7', 0x8B8B8B) };
  var S_ELEMENT_GLYPHS = { fire: '▲', earth: '▼', air: '△' };
  var _sElement = null;       // current elemental state (null = neutral)

  // Returns the faceWisp idle/neutral color for the current element state
  function getFaceWispIdleColor() {
    return (_sElement && S_ELEMENT_COLORS[_sElement]) ? S_ELEMENT_COLORS[_sElement] : HXC.num('grey-10', 0xE1E1E1);
  }

  // Chord detection: simultaneous multi-key press within window
  var CHORD_WINDOW = 50;      // ms window for simultaneous keys
  var _chordKeys = [];         // keys pressed within current chord window
  var _chordTimer = null;

  // Legacy aliases for K-charge code paths
  var _kCharging = false;
  var _kCharged = false;
  var _kChargeTimer = null;
  var _kConsumed = false;
  var K_CHARGE_TIME = 300;

  // Dual Wand rune→direction mapping (mirrors nav grid positions)
  var RUNE_DUAL_DIR = {
    'u': 'nw', 'i': 'n',  'o': 'ne',
    'j': 'w',  'k': 'center', 'l': 'e',
    'm': 'sw', ',': 's',  '.': 'se'
  };

  function handleRunes(binding, e) {
    var ap = activePiece;
    if (!ap) return;
    var lk = RUNE_KEYS[binding.row][binding.col];

    // Dual Wand: when S-charged, right hand rune keys become spatial axes
    // Mirror nav positions: U=NW, I=N, O=NE, J=W, L=E, M=SW, ,=S, .=SE
    if (_sCharged && lk !== 'k' && RUNE_DUAL_DIR[lk]) {
      var dualDir = RUNE_DUAL_DIR[lk];
      navKeys[dualDir] = true;
      navKeys._charged = true;
      navKeys._dualWand = true; // flag: both hands active
      if (keyWisps[lk]) keyWisps[lk].flash = 0.8;
      e.preventDefault();
      return;
    }

    // L key: Lock — context depends on State element
    if (lk === 'l') {
      if (e.repeat && _sElement === null) { walkKeys['e'] = true; e.preventDefault(); return; }
      if (e.repeat) return;
      var ap = activePiece;

      if (_sElement === null) {
        // ○ stateless: walk east
        walkKeys['e'] = true;
      } else if (_sElement === 'air') {
        // △ air + L = lock-view (camera follows piece)
        if (ap) {
          if (cameraLock === 'locked-piece') { cameraLock = 'free'; console.log('◇ L: view FREE'); }
          else { cameraLock = 'locked-piece'; focusCameraOn(ap); console.log('◇ L: view LOCKED → ' + (ap.label || ap.id)); }
        }
      } else if (_sElement === 'fire') {
        // ▲ fire + L = lock-camera (freeze camera angle)
        if (controls) {
          controls.enabled = !controls.enabled;
          console.log('◇ L: camera ' + (controls.enabled ? 'FREE' : 'FROZEN'));
        }
      } else if (_sElement === 'earth') {
        // ▼ earth + L = lock-position (freeze piece + box)
        if (ap) {
          ap._positionLocked = !ap._positionLocked;
          ap.auraLocked = ap._positionLocked;
          updateAuraBox(ap);
          savePieceState(ap);
          console.log('◇ L: ' + (ap._positionLocked ? 'LOCKED ◆' : 'unlocked'));
        }
      }
      e.preventDefault();
      return;
    }

    // U = Pick-Up — State action on rune grid
    if (lk === 'u') {
      if (e.repeat && _sElement === null) { walkKeys['nw'] = true; e.preventDefault(); return; }
      if (e.repeat) return;
      var ap = activePiece;

      if (_sElement === null) {
        // ○ stateless: walk NW
        walkKeys['nw'] = true;
      } else if (_sElement === 'air') {
        // △ air + U = inspect (highlight piece under wisp, show info)
        if (ap) {
          if (ap.selectedFace >= 0 && faceWisp) {
            startWispEmerge(ap, ap.selectedFace);
            showWispMenu();
            console.log('◇ U: inspect face ' + (ap.selectedFace + 1));
          } else {
            toggleThingWindow();
            console.log('◇ U: inspect piece');
          }
        }
      } else if (_sElement === 'fire') {
        // ▲ fire + U = pick-up (grab piece, cycle with nav E/W, scale with N/S)
        _sChargeStack = ['pick'];
        console.log('◇ U: pick-up armed — nav E/W to cycle, N/S to scale');
      } else if (_sElement === 'earth') {
        // ▼ earth + U = put-down (anchor piece, save position)
        if (ap) {
          ap._positionLocked = true;
          savePieceState(ap);
          console.log('◇ U: put-down — ' + (ap.label || ap.id) + ' anchored');
        }
      }
      e.preventDefault();
      return;
    }

    // K key: context action key — act on what the wisp is perched on
    if (lk === 'k') {
      if (e.repeat) return;
      // K is now walk center (no movement) — action fires on release
      return;
    }

    // Normal rune actions (walk)
    handleRunesNormal(lk, ap, e);
  }

  // K keyup: if not charged yet, fire tap action
  // (wired in keyup handler below)
  // K context actions — what K does depends on what the wisp is perched on
  var _kActionIdx = 0; // cycles through available actions
  var K_ACTIONS_BOX = ['mylar', 'lock', 'grid', 'centroid']; // actions when wisp is on a box
  var K_ACTIONS_FACE = ['hold', 'emerge', 'fold']; // actions when wisp is on a face

  function handleKRelease() {
    var ap = activePiece;
    if (!ap) return;

    if (keyWisps['k']) keyWisps['k'].flash = 0.8;

    // Determine context from wisp state
    if (faceWisp && faceWisp.engaged) {
      if (faceWisp.engageType === 'face' || faceWisp.engageType === 'solid') {
        // Wisp on a face → face actions
        var fAction = K_ACTIONS_FACE[_kActionIdx % K_ACTIONS_FACE.length];
        _kActionIdx++;

        switch (fAction) {
          case 'hold':
            if (ap.selectedFace >= 0) holdFace(ap, ap.selectedFace);
            console.log('◇ K: hold face ' + (ap.selectedFace + 1));
            break;
          case 'emerge':
            if (ap.selectedFace >= 0) {
              startWispEmerge(ap, ap.selectedFace);
              showWispMenu();
            }
            console.log('◇ K: emerge face ' + (ap.selectedFace + 1));
            break;
          case 'fold':
            if (!ap.folding) { ap.folding = true; ap.foldDir = ap.foldProgress > 0.5 ? -1 : 1; }
            else { ap.foldDir = -ap.foldDir; }
            console.log('◇ K: fold toggle');
            break;
        }
      } else {
        // Wisp on a box → box actions
        var bAction = K_ACTIONS_BOX[_kActionIdx % K_ACTIONS_BOX.length];
        _kActionIdx++;

        switch (bAction) {
          case 'mylar':
            ap.showMylar = !ap.showMylar;
            if (ap.showMylar && ap.currentSolid && ap.layoutData) {
              buildMylarSheets(ap, ap.currentSolid, ap.layoutData);
              buildMylarHandles(ap, ap.currentSolid, ap.layoutData);
            } else {
              clearGroup(ap.mylarGroup);
              ap.mylarHandles.forEach(function(h) { ap.root.remove(h.group); });
              ap.mylarHandles = [];
            }
            console.log('◇ K: mylar ' + (ap.showMylar ? 'ON' : 'OFF'));
            break;
          case 'lock':
            ap.auraLocked = !ap.auraLocked;
            updateAuraBox(ap);
            savePieceState(ap);
            console.log('◇ K: box ' + (ap.auraLocked ? 'LOCKED' : 'unlocked'));
            break;
          case 'grid':
            showGridFloor = !showGridFloor;
            if (showGridFloor && ap.currentSolid && ap.layoutData) buildGridFloor(ap.currentSolid, ap.layoutData);
            else { if (gridFloorGroup) clearGroup(gridFloorGroup); }
            console.log('◇ K: grid ' + (showGridFloor ? 'ON' : 'OFF'));
            break;
          case 'centroid':
            ap.showIncircle = !ap.showIncircle;
            if (ap.showIncircle && ap.currentSolid && ap.layoutData) buildIncircles(ap, ap.currentSolid, ap.layoutData);
            else clearGroup(ap.incircleGroup);
            console.log('◇ K: centroid ' + (ap.showIncircle ? 'ON' : 'OFF'));
            break;
        }
      }
    } else {
      // Wisp not engaged → toggle wisp menu / thing window
      if (ui.isWispMenuVisible()) {
        hideWispMenu();
      } else if (ap.selectedFace >= 0 && faceWisp) {
        startWispEmerge(ap, ap.selectedFace);
        showWispMenu();
        console.log('◇ K: wisp menu');
      } else {
        toggleThingWindow();
        console.log('◇ K: thing window');
      }
      _kActionIdx = 0; // reset cycle
    }
  }

  // ── Normal rune actions (tap) ──
  //
  // ┌─────┬─────┬─────┐
  // │U cen│I ▲bk│O lok│
  // ├─────┼─────┼─────┤
  // │J ◀fc│K act│L fc▶│
  // ├─────┼─────┼─────┤
  // │M axX│, ▼fw│. axY│
  // └─────┴─────┴─────┘

  // Walk keys state — held for continuous movement (mirrors navKeys pattern)
  var walkKeys = {};

  // Momentum — smooth decay after key release (MIDI-like release envelope)
  var MOMENTUM_DECAY = 0.92;
  var MOMENTUM_MIN = 0.0005;
  var walkMomentum = { x: 0, y: 0, z: 0 };
  var orbitMomentum = { theta: 0, phi: 0 };

  function handleRunesNormal(lk, ap, e) {
    // Right wand = ALWAYS walk/fly — set held state, animation loop reads it
    if (RUNE_DUAL_DIR[lk]) {
      walkKeys[RUNE_DUAL_DIR[lk]] = true;
      e.preventDefault();
      return;
    }
  }

  // ── K-Charged rune actions (hold K then press key) ──
  //
  // ┌─────┬─────┬─────┐
  // │U ?  │I sb+│O cam│
  // ├─────┼─────┼─────┤
  // │J axX│K hld│L axY│
  // ├─────┼─────┼─────┤
  // │M axZ│, sb-│. ?  │
  // └─────┴─────┴─────┘

  function handleRunesCharged(lk, ap, e) {
    switch (lk) {
      case 'k': // K-charged K = hold face to hand
        if (ap.selectedFace >= 0) {
          holdFace(ap, ap.selectedFace);
          console.log('◇ K◆: hold face ' + (ap.selectedFace + 1));
        }
        break;
      case 'i': // subdiv up
        ap.subdivLevel = Math.min(ap.subdivLevel + 1, 12);
        if (ap.currentSolid && ap.layoutData) {
          if (ap.showMylar) { buildMylarSheets(ap, ap.currentSolid, ap.layoutData); buildMylarHandles(ap, ap.currentSolid, ap.layoutData); }
          if (showGridFloor) buildGridFloor(ap.currentSolid, ap.layoutData);
        }
        updateAuraBox(ap);
        console.log('◇ K◆ Subdivision: ' + ap.subdivLevel);
        break;
      case ',': // subdiv down
        ap.subdivLevel = Math.max(ap.subdivLevel - 1, 1);
        if (ap.currentSolid && ap.layoutData) {
          if (ap.showMylar) { buildMylarSheets(ap, ap.currentSolid, ap.layoutData); buildMylarHandles(ap, ap.currentSolid, ap.layoutData); }
          if (showGridFloor) buildGridFloor(ap.currentSolid, ap.layoutData);
        }
        updateAuraBox(ap);
        console.log('◇ K◆ Subdivision: ' + ap.subdivLevel);
        break;
      case 'j': // toggle X axis
        ap.auraAxes.x = !ap.auraAxes.x;
        if (ap.mylarLayer) ap.mylarLayer.axes.x = ap.auraAxes.x;
        if (ap.showMylar && ap.currentSolid && ap.layoutData) { buildMylarSheets(ap, ap.currentSolid, ap.layoutData); buildMylarHandles(ap, ap.currentSolid, ap.layoutData); }
        if (!ap.auraLocked) updateAuraBox(ap);
        console.log('◇ K◆ X-axis: ' + (ap.auraAxes.x ? 'ON' : 'OFF'));
        break;
      case 'l': // toggle Y axis
        ap.auraAxes.y = !ap.auraAxes.y;
        if (ap.mylarLayer) ap.mylarLayer.axes.y = ap.auraAxes.y;
        if (ap.showMylar && ap.currentSolid && ap.layoutData) { buildMylarSheets(ap, ap.currentSolid, ap.layoutData); buildMylarHandles(ap, ap.currentSolid, ap.layoutData); }
        if (!ap.auraLocked) updateAuraBox(ap);
        console.log('◇ K◆ Y-axis: ' + (ap.auraAxes.y ? 'ON' : 'OFF'));
        break;
      case 'm': // toggle Z axis
        ap.auraAxes.z = !ap.auraAxes.z;
        if (ap.mylarLayer) ap.mylarLayer.axes.z = ap.auraAxes.z;
        if (ap.showMylar && ap.currentSolid && ap.layoutData) { buildMylarSheets(ap, ap.currentSolid, ap.layoutData); buildMylarHandles(ap, ap.currentSolid, ap.layoutData); }
        if (!ap.auraLocked) updateAuraBox(ap);
        console.log('◇ K◆ Z-axis: ' + (ap.auraAxes.z ? 'ON' : 'OFF'));
        break;
      case 'o': // camera lock cycle
        var now = performance.now();
        if (now - lastLPress < 400) {
          if (cameraLock === 'free') { cameraLock = 'locked-piece'; if (ap) focusCameraOn(ap); }
          else if (cameraLock === 'locked-piece') { cameraLock = 'locked-all'; focusCameraAll(); }
          else { cameraLock = 'free'; }
          console.log('◇ K◆ Camera: ' + cameraLock);
        } else {
          if (ap) focusCameraOn(ap); else focusCameraAll();
          console.log('◇ K◆ Camera: focus');
        }
        lastLPress = now;
        break;
      case 'u': // reserved
        console.log('◇ K◆ U: reserved');
        break;
      case '.': // reserved
        console.log('◇ K◆ .: reserved');
        break;
    }
  }

  function handleActionBar(e) {
    var ap = activePiece;
    // Escape: return to terminal mode
    if (e.key === 'Escape') {
      if (faceWisp && faceWisp.emerge && faceWisp.emerge.state === 'conjured') {
        collapseWispCard();
        return;
      }
      if (chargedKey || _chargeCandidate) { cancelCharge(); return; }
      window.hexInputMode = 'terminal';
      renderer.domElement.style.outline = 'none';
      window.dispatchEvent(new CustomEvent('hexinputmode', { detail: 'terminal' }));
      bus.emit('inputMode', 'terminal'); csState.inputMode = 'terminal';
      hideHovercard();
      ui.closeThingWindow();
      return;
    }
    // Only handle keys in world mode
    if (window.hexInputMode !== 'world') return;

    // Space = dice roll / pop
    if (e.key === ' ') {
      e.preventDefault();
      if (e.shiftKey) {
        rollMode = rollMode === 'box' ? 'free' : 'box';
        console.log('◇ Roll mode: ' + (rollMode === 'box' ? 'THING BOX' : 'FREE SPACE'));
        bus.emit('rollModeChanged', rollMode); csState.rollMode = rollMode;
      } else {
        var _twp = ui.getThingWindowPieces(); var rollSet = _twp.length > 1 ? _twp : (ap ? [ap] : []);
        var rolled = 0;
        for (var rsi = 0; rsi < rollSet.length; rsi++) {
          if (rollSet[rsi].foldProgress >= 0.9) {
            startRoll(rollSet[rsi], rollMode);
            rolled++;
          }
        }
        if (rolled > 0) {
          if (!ui.getThingWindowVisible()) toggleThingWindow();
          else updateThingWindow();
          if (rolled > 1) console.log('◇ Rolling ' + rolled + ' dice');
        } else if (ap) {
          console.log('◇ Fold first before rolling');
        }
      }
      return;
    }
    // ] next face, [ prev face
    if (e.key === ']') {
      if (!ap) return;
      rollFace(1);
      if (!ui.getThingWindowVisible()) toggleThingWindow();
      console.log('◇ Face → ' + (ap.selectedFace + 1));
      return;
    }
    if (e.key === '[') {
      if (!ap) return;
      rollFace(-1);
      if (!ui.getThingWindowVisible()) toggleThingWindow();
      console.log('◇ Face ← ' + (ap.selectedFace + 1));
      return;
    }
    // - and + / = keys: d12 face 11 and 12 selectors (also scale bar state changers)
    // Shift+= and Shift+- retain subdivision control
    if (e.key === '=' || e.key === '+') {
      if (e.shiftKey && ap) {
        // Shift+= → subdivision up (legacy)
        ap.subdivLevel = Math.min(ap.subdivLevel + 1, 12);
        if (ap.currentSolid && ap.layoutData) {
          if (ap.showMylar) { buildMylarSheets(ap, ap.currentSolid, ap.layoutData); buildMylarHandles(ap, ap.currentSolid, ap.layoutData); }
          if (showGridFloor) buildGridFloor(ap.currentSolid, ap.layoutData);
        }
        updateAuraBox(ap);
        console.log('◇ Subdivision: ' + ap.subdivLevel);
      } else if (ap) {
        // = → select face 12
        var maxF = ap.currentSolid ? ap.currentSolid.face_indices.length : 20;
        if (maxF >= 12) {
          ap.selectedFace = 11;
          highlightSelectedFace(ap);
          if (ap.foldProgress > 0.9 && ap._solidTransforms) rotateFaceUp(ap, 11);
          console.log('◇ =: face 12 selected');
        }
      }
      return;
    }
    if (e.key === '-' || e.key === '_') {
      if (e.shiftKey && ap) {
        // Shift+- → subdivision down (legacy)
        ap.subdivLevel = Math.max(ap.subdivLevel - 1, 1);
        if (ap.currentSolid && ap.layoutData) {
          if (ap.showMylar) { buildMylarSheets(ap, ap.currentSolid, ap.layoutData); buildMylarHandles(ap, ap.currentSolid, ap.layoutData); }
          if (showGridFloor) buildGridFloor(ap.currentSolid, ap.layoutData);
        }
        updateAuraBox(ap);
        console.log('◇ Subdivision: ' + ap.subdivLevel);
      } else if (ap) {
        // - → select face 11
        var maxF2 = ap.currentSolid ? ap.currentSolid.face_indices.length : 20;
        if (maxF2 >= 11) {
          ap.selectedFace = 10;
          highlightSelectedFace(ap);
          if (ap.foldProgress > 0.9 && ap._solidTransforms) rotateFaceUp(ap, 10);
          console.log('◇ -: face 11 selected');
        }
      }
      return;
    }
    // Tab / Shift+Tab cycles pieces
    if (e.key === 'Tab' && pieces.length > 1) {
      e.preventDefault();
      var tabSet;
      if (layers.getExpandedPieces().length > 1) {
        tabSet = layers.getExpandedPieces();
      } else if (ui.getThingWindowPieces().length > 1) {
        tabSet = ui.getThingWindowPieces();
      } else {
        tabSet = pieces.filter(function(pp) { return !pp.isRingParent; });
      }
      var ci = tabSet.indexOf(activePiece);
      if (ci < 0) ci = 0;
      var ni = e.shiftKey ? (ci - 1 + tabSet.length) % tabSet.length : (ci + 1) % tabSet.length;
      switchActivePiece(tabSet[ni]);
      focusCameraOn(tabSet[ni]);
      console.log('◇ Active: piece #' + activePiece.id +
        (layers.getExpandedPieces().length > 1 ? ' (expanded stack)' :
         ui.getThingWindowPieces().length > 1 ? ' (' + ui.getThingWindowPieces().length + ' selected)' : ''));
      return;
    }
    // Enter = confirm charged action (currently unused, reserved)
    if (e.key === 'Enter') {
      return;
    }
    // Arrow keys — still supported as legacy, mapped to nav directions
    if (e.key === 'ArrowLeft' || e.key === 'ArrowRight' || e.key === 'ArrowUp' || e.key === 'ArrowDown') {
      e.preventDefault();
      var arrowNav = { ArrowUp: 'n', ArrowDown: 's', ArrowLeft: 'w', ArrowRight: 'e' };
      navKeys[arrowNav[e.key]] = true;
      navKeys._shift = e.shiftKey;
      return;
    }
  }

  // ── Main keydown dispatcher ──
  window.addEventListener('keydown', function(e) {
    if (e.target && (e.target.tagName === 'INPUT' || e.target.tagName === 'TEXTAREA')) return;

    // Escape always handled (even outside world mode)
    if (e.key === 'Escape') { handleActionBar(e); return; }

    // Auto-enter world mode when runeboard is collapsed (no terminal to type in)
    if (window.hexInputMode !== 'world') {
      var rb = document.getElementById('runeboard');
      // Also treat rb-title and rb-keys as "no input" modes — no compose visible
      var isCollapsed = rb && (rb.classList.contains('collapsed') || rb.classList.contains('fully-collapsed') ||
                                rb.classList.contains('rb-title') || rb.classList.contains('rb-keys'));
      if (isCollapsed) {
        window.hexInputMode = 'world';
        window.dispatchEvent(new CustomEvent('hexinputmode', { detail: 'world' }));
        bus.emit('inputMode', 'world'); csState.inputMode = 'world';
      } else {
        return;
      }
    }

    var lk = e.key.length === 1 ? e.key.toLowerCase() : '';
    var binding = resolveKey(e.key);

    // Flash key wisp on any grid key press
    if (lk && !e.repeat) flashKeyWisp(lk);
    if (e.key >= '0' && e.key <= '9' && !e.repeat) flashKeyWisp(e.key);
    if ((e.key === '-' || e.key === '=' || e.key === '+') && !e.repeat) flashKeyWisp(e.key === '+' ? '=' : e.key);

    // Spacebar: flash ALL wisps
    if (e.key === ' ' && !e.repeat) flashAllKeyWisps();

    // E key: exit entered die / cancel charge (special — never chargeable)
    if (lk === 'e') {
      if (chargedKey || _chargeCandidate) { cancelCharge(); return; }
      if (enteredDie) { exitEnteredDie(); return; }
      // Fall through to nav handler for camera orbit
      if (binding) { handleNav(binding, e); return; }
      return;
    }

    // Number keys: Rune Row — behavior depends on S-charge state
    if (lk >= '0' && lk <= '9') {
      var num = parseInt(lk);

      if (_sCharged) {
        // S-charged number keys: face/gem/magnitude selector (d10 die)
        var ap = activePiece;
        if (ap) {
          // Select face by number
          if (num > 0 && num <= (ap.currentSolid ? ap.currentSolid.face_indices.length : 20)) {
            ap.selectedFace = num - 1;
            highlightSelectedFace(ap);
            if (ap.foldProgress > 0.9 && ap._solidTransforms) rotateFaceUp(ap, num - 1);
            console.log('◇ S+' + num + ': face ' + num + ' selected');
          } else if (num === 0) {
            // 0 = deselect / reset
            ap.selectedFace = -1;
            highlightSelectedFace(ap);
            console.log('◇ S+0: face deselected');
          }
        }
        _sConsumed = true;
        return;
      }

      // Uncharged number keys: face selector on active die
      var ap2 = activePiece;
      if (ap2 && num > 0 && num <= (ap2.currentSolid ? ap2.currentSolid.face_indices.length : 20)) {
        ap2.selectedFace = num - 1;
        highlightSelectedFace(ap2);
        if (ap2.foldProgress > 0.9 && ap2._solidTransforms) rotateFaceUp(ap2, num - 1);
        console.log('◇ ' + num + ': face ' + num + ' selected');
      } else if (ap2 && num === 0) {
        ap2.selectedFace = -1;
        highlightSelectedFace(ap2);
        console.log('◇ 0: face deselected');
      }
      // Spawn only via N key (already handled elsewhere)
      return;
    }

    if (binding) {
      if (binding.grid === 'nav') handleNav(binding, e);
      else if (binding.grid === 'wand') handleWand(binding, e);
      else if (binding.grid === 'runes') handleRunes(binding, e);
    } else {
      handleActionBar(e);
    }
  });

  // ── Keyup handler ──
  window.addEventListener('keyup', function(e) {
    // Release nav keys
    var lk = e.key.length === 1 ? e.key.toLowerCase() : '';
    var binding = resolveKey(e.key);
    if (binding && binding.grid === 'nav') {
      var navDir = ['nw','n','ne','w','center','e','sw','s','se'][binding.pos];
      delete navKeys[navDir];
      // Clear combo diagonals when a cardinal releases
      if (navDir === 'n' || navDir === 'w') delete navKeys.nw;
      if (navDir === 'n' || navDir === 'e') delete navKeys.ne;
      if (navDir === 's' || navDir === 'w') delete navKeys.sw;
      if (navDir === 's' || navDir === 'e') delete navKeys.se;
    }
    if (e.key === 'Shift') navKeys._shift = false;
    // Legacy arrow release
    var arrowNav = { ArrowUp: 'n', ArrowDown: 's', ArrowLeft: 'w', ArrowRight: 'e' };
    if (arrowNav[e.key]) {
      delete navKeys[arrowNav[e.key]];
      // Clear combo diagonals for arrows too
      if (arrowNav[e.key] === 'n' || arrowNav[e.key] === 'w') delete navKeys.nw;
      if (arrowNav[e.key] === 'n' || arrowNav[e.key] === 'e') delete navKeys.ne;
      if (arrowNav[e.key] === 's' || arrowNav[e.key] === 'w') delete navKeys.sw;
      if (arrowNav[e.key] === 's' || arrowNav[e.key] === 'e') delete navKeys.se;
    }

    // Rune key release: clear walk direction + dual wand nav
    if (binding && binding.grid === 'runes' && RUNE_DUAL_DIR && RUNE_DUAL_DIR[lk]) {
      var dualDir = RUNE_DUAL_DIR[lk];
      delete navKeys[dualDir];
      delete walkKeys[dualDir];
    }

    // S release: universal charge release
    if (lk === 's') handleSRelease();
    // K release: fire tap or charged-K action (legacy, bridged from S)
    if (lk === 'k') handleKRelease();

    // Charged key release
    if (lk === _chargeCandidate) {
      clearTimeout(_chargeTimer);
      _chargeTimer = null;
      _chargeCandidate = null;
      var synth = new KeyboardEvent('keydown', {
        key: e.key, code: e.code, shiftKey: e.shiftKey,
        ctrlKey: e.ctrlKey, metaKey: e.metaKey, altKey: e.altKey,
        bubbles: true
      });
      synth._chargeBypass = true;
      window.dispatchEvent(synth);
    }

    // Undo nav centering when all nav released
    var hasNav = navKeys.n || navKeys.s || navKeys.w || navKeys.e ||
                 navKeys.nw || navKeys.ne || navKeys.sw || navKeys.se;
    if (!hasNav) {
      for (var upi = 0; upi < pieces.length; upi++) {
        var upp = pieces[upi];
        if (upp._arrowCentered && upp._arrowCenter) {
          upp._arrowCentered = false;
        }
      }
    }
  });
  window.addEventListener('blur', function() { navKeys = {}; cancelCharge(); });

  // ══════════════════════════════════════════════
  // Wisp system — mylar handles + face wisp
  // All wisps fly into/out of view, never just appear/disappear
  // ══════════════════════════════════════════════

  var faceWisp = null;
  var raycaster = new THREE.Raycaster();
  var mouse = new THREE.Vector2();
  var hoveredFace = -1;
  var WISP_FLIGHT_SPEED = 0.08; // lerp factor per frame
  var _wispPerchTimer = null;   // delay before fly-away — she stays perched
  var WISP_PERCH_DELAY = 600;   // ms to wait before disengaging
  // Retreat chain: card → face → box → away
  // Wisp follows this path home instead of flying away immediately
  var _wispLastFace = -1;       // face she was last engaged on
  var _wispLastPiece = null;    // piece she was last engaged with

  function initWisps() {
    if (typeof Wisp === 'undefined' || typeof wispManager === 'undefined') {
      console.log('◇ Wisp system not loaded, skipping');
      return;
    }
    if (!wispManager.isInitialized) wispManager.init(scene);
    wispManager.registerPositionMapper('cosmostack', function(c, z, s, u, v) {
      return new THREE.Vector3(u * 0.5, v * 0.5, z * 0.5);
    });
    if (typeof WispBindings !== 'undefined' && activePiece) {
      WispBindings.setWorldObjects(activePiece.faceMeshes);
      WispBindings.setCamera(camera);
    }
    console.log('◇ Wisps initialized');
  }

  // Get position behind camera (for flying out of view)
  var WISP_CAM_MIN_DIST = 3.0; // wisps stop this far from camera — no face-buzzing

  function behindCamera() {
    var dir = new THREE.Vector3();
    camera.getWorldDirection(dir);
    // Behind = opposite of camera direction, from camera position
    return camera.position.clone().add(dir.multiplyScalar(-3));
  }

  // Clamp a world position so wisps don't fly into the camera face
  function wispCameraClamp(pos) {
    var d = pos.distanceTo(camera.position);
    if (d < WISP_CAM_MIN_DIST) {
      // Push the target away from camera to the boundary
      var dir = pos.clone().sub(camera.position).normalize();
      return camera.position.clone().add(dir.multiplyScalar(WISP_CAM_MIN_DIST));
    }
    return pos;
  }

  // ── Mylar handle wisps — octahedrons in the margin ──

  function buildMylarHandles(piece, solid, layout, snap) {
    // Handle wisps removed for dice — clean up any existing and return
    for (var hi2 = 0; hi2 < piece.mylarHandles.length; hi2++) {
      var h2 = piece.mylarHandles[hi2];
      h2.group.traverse(function(obj) { if (obj.geometry) obj.geometry.dispose(); if (obj.material) obj.material.dispose(); });
      piece.root.remove(h2.group);
    }
    piece.mylarHandles = [];
    return;
    for (var hi = 0; hi < piece.mylarHandles.length; hi++) {
      var h = piece.mylarHandles[hi];
      h.group.traverse(function(obj) {
        if (obj.geometry) obj.geometry.dispose();
        if (obj.material) obj.material.dispose();
      });
      piece.root.remove(h.group);
    }
    piece.mylarHandles = [];

    if (!layout || !piece.showMylar || !piece.netBounds) return;

    var radius = layout.polyRadius;
    var sides = solid.face_sides;
    var tileRadius = radius / piece.subdivLevel;
    var tileApothem = tileRadius * Math.cos(Math.PI / sides);
    var sheetGap = tileApothem * 2.5;
    var handleSize = radius * 0.035;

    var nb = piece.netBounds;
    var centerX = (nb.minX + nb.maxX) / 2;
    var centerY = (nb.minY + nb.maxY) / 2;
    var margin = radius * 0.3;

    // Find least occupied side by checking distance to neighboring pieces
    // Sides: right (+x), left (-x), top (+y), bottom (-y)
    var sides_score = [
      { side: 'right',  edgeX: nb.maxX + margin, edgeY: centerY, dirX: 1,  dirY: 0, dist: Infinity },
      { side: 'left',   edgeX: nb.minX - margin, edgeY: centerY, dirX: -1, dirY: 0, dist: Infinity },
      { side: 'top',    edgeX: centerX, edgeY: nb.maxY + margin, dirX: 0,  dirY: 1, dist: Infinity },
      { side: 'bottom', edgeX: centerX, edgeY: nb.minY - margin, dirX: 0,  dirY: -1, dist: Infinity }
    ];
    var wx = piece.worldPos.x, wy = piece.worldPos.y;
    for (var si = 0; si < sides_score.length; si++) {
      var ss = sides_score[si];
      var worldEdgeX = ss.edgeX + wx;
      var worldEdgeY = ss.edgeY + wy;
      for (var pi = 0; pi < pieces.length; pi++) {
        if (pieces[pi] === piece) continue;
        var ox = pieces[pi].worldPos.x, oy = pieces[pi].worldPos.y;
        var d = Math.sqrt((worldEdgeX - ox) * (worldEdgeX - ox) + (worldEdgeY - oy) * (worldEdgeY - oy));
        if (d < ss.dist) ss.dist = d;
      }
    }
    // Sort by distance descending — most open side first
    sides_score.sort(function(a, b) { return b.dist - a.dist; });
    var bestSide = sides_score[0];

    // Control panel position: along the best side edge
    var panelX = bestSide.edgeX;
    var panelY = bestSide.edgeY;
    var isHorizontal = bestSide.dirY !== 0; // top/bottom → handles spread horizontally

    var axes = ['x', 'y', 'z'];
    var activeAxes = [];
    for (var ai = 0; ai < axes.length; ai++) {
      if (piece.auraAxes[axes[ai]]) activeAxes.push({ axis: axes[ai], ai: ai });
    }

    for (var aai = 0; aai < activeAxes.length; aai++) {
      var axis = activeAxes[aai].axis;
      var ai = activeAxes[aai].ai;
      var ac = AXIS_COLORS[axis];

      for (var level = 1; level <= piece.subdivLevel; level++) {
        var dirs = [1, -1];
        for (var di = 0; di < dirs.length; di++) {
          var dir = dirs[di];
          var sheetOffset = dir * level * sheetGap;
          var color = dir > 0 ? ac.pos : ac.neg;

          var group = new THREE.Group();
          var coreGeo = new THREE.OctahedronGeometry(handleSize, 0);
          var coreMat = new THREE.MeshBasicMaterial({
            color: color, transparent: true, opacity: 0.95, depthTest: false
          });
          var core = new THREE.Mesh(coreGeo, coreMat);
          core.renderOrder = 8;
          group.add(core);

          var shellGeo = new THREE.OctahedronGeometry(handleSize * 1.6, 0);
          var shellMat = new THREE.MeshBasicMaterial({
            color: color, transparent: true, opacity: 0.25, depthTest: false, wireframe: true
          });
          var shell = new THREE.Mesh(shellGeo, shellMat);
          shell.renderOrder = 7;
          group.add(shell);

          var light = new THREE.PointLight(color, 0.6, radius * 1.2, 2);
          group.add(light);

          // Target position — control panel on least occupied side
          var targetPos = new THREE.Vector3();
          var axisRow = (aai - (activeAxes.length - 1) / 2) * radius * 0.5;
          var col = (level - 1) * 2 + (dir > 0 ? 1 : 0);
          var colOffset = col * handleSize * 4;
          if (isHorizontal) {
            // Top/bottom: spread handles horizontally, stack axis rows along edge normal
            targetPos.set(panelX + colOffset - handleSize * 2, panelY + bestSide.dirY * (aai * radius * 0.4), sheetOffset);
          } else {
            // Left/right: spread handles vertically, stack axis rows along edge normal
            targetPos.set(panelX + bestSide.dirX * (colOffset), centerY + axisRow, sheetOffset);
          }

          // Start at target (snap) or behind camera (fly in)
          if (snap) {
            group.position.copy(targetPos);
          } else {
            group.position.copy(behindCamera());
          }

          piece.root.add(group);
          var handleIdx = piece.mylarHandles.length;
          piece.mylarHandles.push({
            group: group, core: core, shell: shell, light: light,
            target: targetPos,
            level: level, dir: dir, axis: axis,
            sheetZ: sheetOffset,
            color: color,
            phase: Math.random() * Math.PI * 2,
            arrived: !!snap,
            flyDelay: snap ? 0 : handleIdx * 60  // stagger by index
          });
        }
      }
    }
  }

  function updateMylarHandles(piece, time) {
    if (!piece) return;
    for (var i = 0; i < piece.mylarHandles.length; i++) {
      var h = piece.mylarHandles[i];
      var phase = h.phase;

      // Staggered fly: wait until delay elapsed
      if (!h.arrived && h.flyDelay > 0) {
        if (!h.flyStart) h.flyStart = time;
        if (time - h.flyStart < h.flyDelay) continue;
      }

      // Flying away (folding) — lerp toward behind-camera, hide when arrived
      if (h._flyAway) {
        if (!h.arrived) {
          h.group.position.lerp(h._flyTarget, WISP_FLIGHT_SPEED * 1.3);
          if (h.group.position.distanceTo(h._flyTarget) < 0.1) {
            h.arrived = true;
            h.group.visible = false;
          }
        }
        continue; // skip idle animations while flying away
      }

      // Ensure visible when flying back
      h.group.visible = true;

      // Fly toward home target
      if (!h.arrived) {
        h.group.position.lerp(h.target, WISP_FLIGHT_SPEED);
        if (h.group.position.distanceTo(h.target) < 0.01) h.arrived = true;
      }

      // Idle animations once arrived
      if (h.arrived) {
        h.group.position.y = h.target.y + Math.sin(time * 0.001 + phase) * 0.015;
        h.group.position.z = h.target.z + Math.sin(time * 0.0008 + phase) * 0.01;
      }
      h.core.rotation.y = time * 0.001 + phase;
      h.core.rotation.x = Math.sin(time * 0.0007 + phase) * 0.4;
      h.shell.rotation.y = -time * 0.0005 + phase;
      h.core.material.opacity = 0.85 + Math.sin(time * 0.002 + phase) * 0.15;
    }
  }

  // ── Aura box — wireframe showing cage bounds ──

  // Circumradius: max distance from net center to any vertex
  // This defines the minimum cage half-extent for clipping-free rotation
  function computeCircumradius(piece) {
    if (!piece.layoutData || !piece.layoutData.positions) return 0;
    var cx = (piece.netBounds.minX + piece.netBounds.maxX) / 2;
    var cy = (piece.netBounds.minY + piece.netBounds.maxY) / 2;
    var maxR = 0;
    for (var i = 0; i < piece.layoutData.positions.length; i++) {
      var pos = piece.layoutData.positions[i];
      if (!pos) continue;
      var verts = pos.verts;
      for (var v = 0; v < verts.length; v++) {
        var dx = verts[v][0] - cx;
        var dy = verts[v][1] - cy;
        var r = Math.sqrt(dx * dx + dy * dy);
        if (r > maxR) maxR = r;
      }
    }
    return maxR;
  }

  // Compute the 3D bounding box of the folded solid (compact cube around the die)
  function computeFoldedBounds(piece) {
    if (!piece.currentSolid) return null;
    var solid = piece.currentSolid;
    var verts = solid.vertices;
    var faces = solid.face_indices;
    var nb = piece.netBounds || { minX: 0, maxX: 0, minY: 0, maxY: 0 };
    var cx = (nb.minX + nb.maxX) / 2, cy = (nb.minY + nb.maxY) / 2;

    // Compute scale factor (same as computeSolidTransforms)
    var fv0 = faces[0], v0 = verts[fv0[0]], v1 = verts[fv0[1]];
    var apiEdge = Math.sqrt((v1[0]-v0[0])**2 + (v1[1]-v0[1])**2 + (v1[2]-v0[2])**2);
    var layoutEdge = piece.layoutData.polyRadius * 2 * Math.sin(Math.PI / solid.face_sides);
    var sc = layoutEdge / (apiEdge || 1);

    var minX = Infinity, maxX = -Infinity, minY = Infinity, maxY = -Infinity, minZ = Infinity, maxZ = -Infinity;
    for (var vi = 0; vi < verts.length; vi++) {
      var x = verts[vi][0] * sc + cx;
      var y = verts[vi][1] * sc + cy;
      var z = verts[vi][2] * sc;
      if (x < minX) minX = x; if (x > maxX) maxX = x;
      if (y < minY) minY = y; if (y > maxY) maxY = y;
      if (z < minZ) minZ = z; if (z > maxZ) maxZ = z;
    }
    var cr = (solid.circumradius || 1) * sc;
    var pad = Math.max(layoutEdge * 0.3, cr * 0.5); // handles need room outside the die
    return { minX: minX - pad, maxX: maxX + pad, minY: minY - pad, maxY: maxY + pad, minZ: minZ - pad, maxZ: maxZ + pad };
  }

  function computeAuraBounds(piece) {
    if (!piece.netBounds || !piece.layoutData) return null;
    var radius = piece.layoutData.polyRadius;
    var sides = piece.currentSolid ? piece.currentSolid.face_sides : 3;
    var tileRadius = radius / piece.subdivLevel;
    var tileApothem = tileRadius * Math.cos(Math.PI / sides);
    var sheetGap = tileApothem * 2.5;
    var maxOffset = piece.subdivLevel * sheetGap;

    // Base box flush to net bounds + per-face padding
    var cx = (piece.netBounds.minX + piece.netBounds.maxX) / 2;
    var cy = (piece.netBounds.minY + piece.netBounds.maxY) / 2;

    var flatBox = {
      minX: piece.netBounds.minX - piece.auraPadding.nx,
      maxX: piece.netBounds.maxX + piece.auraPadding.px,
      minY: piece.netBounds.minY - piece.auraPadding.ny,
      maxY: piece.netBounds.maxY + piece.auraPadding.py,
      minZ: -piece.auraPadding.nz,
      maxZ: piece.auraPadding.pz
    };

    // Expand per active axis to include outermost cage walls
    if (piece.auraAxes.z) {
      flatBox.minZ = Math.min(flatBox.minZ, -maxOffset);
      flatBox.maxZ = Math.max(flatBox.maxZ, maxOffset);
    }
    if (piece.auraAxes.x) {
      flatBox.minX = Math.min(flatBox.minX, cx - maxOffset);
      flatBox.maxX = Math.max(flatBox.maxX, cx + maxOffset);
    }
    if (piece.auraAxes.y) {
      flatBox.minY = Math.min(flatBox.minY, cy - maxOffset);
      flatBox.maxY = Math.max(flatBox.maxY, cy + maxOffset);
    }

    // Account for dragged handles (they may exceed default bounds)
    for (var i = 0; i < piece.mylarHandles.length; i++) {
      var h = piece.mylarHandles[i];
      var z = h.sheetZ;
      if (h.axis === 'z') {
        if (z < flatBox.minZ) flatBox.minZ = z;
        if (z > flatBox.maxZ) flatBox.maxZ = z;
      } else if (h.axis === 'y') {
        if (z < flatBox.minY) flatBox.minY = z;
        if (z > flatBox.maxY) flatBox.maxY = z;
      } else if (h.axis === 'x') {
        if (z < flatBox.minX) flatBox.minX = z;
        if (z > flatBox.maxX) flatBox.maxX = z;
      }
    }

    // Stack mode: tight bounds around glyph-sized face + stack depth
    var st = piece.stackProgress || 0;
    if (st > 0.001) {
      var r = STACK_RADIUS;
      var scx = (piece.netBounds.minX + piece.netBounds.maxX) / 2;
      var scy = (piece.netBounds.minY + piece.netBounds.maxY) / 2;
      var nf = piece.faceMeshes.length;
      var stackDepth = (nf - 1) * STACK_SPACING;
      var spad = r * 0.25;
      var stackBox = {
        minX: scx - r - spad, maxX: scx + r + spad,
        minY: scy - r - spad, maxY: scy + r + spad,
        minZ: -stackDepth / 2 - spad, maxZ: stackDepth / 2 + spad
      };
      if (st > 0.999) return stackBox;
      function mixS(a, b, tt) { return a + (b - a) * tt; }
      return {
        minX: mixS(flatBox.minX, stackBox.minX, st),
        maxX: mixS(flatBox.maxX, stackBox.maxX, st),
        minY: mixS(flatBox.minY, stackBox.minY, st),
        maxY: mixS(flatBox.maxY, stackBox.maxY, st),
        minZ: mixS(flatBox.minZ, stackBox.minZ, st),
        maxZ: mixS(flatBox.maxZ, stackBox.maxZ, st)
      };
    }

    // Dynamic: blend between flat net box and folded solid box based on foldProgress
    var t = piece.foldProgress || 0;
    if (t < 0.001) return flatBox;

    var foldedBox = computeFoldedBounds(piece);
    if (!foldedBox) return flatBox;
    if (t > 0.999) return foldedBox;

    // Lerp each bound
    function mix(a, b, t) { return a + (b - a) * t; }
    return {
      minX: mix(flatBox.minX, foldedBox.minX, t),
      maxX: mix(flatBox.maxX, foldedBox.maxX, t),
      minY: mix(flatBox.minY, foldedBox.minY, t),
      maxY: mix(flatBox.maxY, foldedBox.maxY, t),
      minZ: mix(flatBox.minZ, foldedBox.minZ, t),
      maxZ: mix(flatBox.maxZ, foldedBox.maxZ, t)
    };
  }

  function updateAuraBox(piece) {
    var p = piece || activePiece;
    if (!p) return;
    clearGroup(p.auraBoxGroup);
    // Aura box wireframe + handles always render on active piece
    // Mylar sheets (subdivision vis) are separate — toggled via M key
    if (p !== activePiece && !p.showMylar) return;

    var box;
    if (p.auraLocked) {
      box = p.auraBox; // frozen dimensions
    } else {
      box = computeAuraBounds(p);
      if (!box) return;
      // (standoff handled in computeFoldedBounds via cr*0.5 padding)
      p.auraBox.minX = box.minX; p.auraBox.maxX = box.maxX;
      p.auraBox.minY = box.minY; p.auraBox.maxY = box.maxY;
      p.auraBox.minZ = box.minZ; p.auraBox.maxZ = box.maxZ;
    }

    // 12 edges of a box — pairs of vertices
    var x0 = box.minX, x1 = box.maxX;
    var y0 = box.minY, y1 = box.maxY;
    var z0 = box.minZ, z1 = box.maxZ;

    var edges = [
      // Bottom face (z0)
      x0,y0,z0, x1,y0,z0,
      x1,y0,z0, x1,y1,z0,
      x1,y1,z0, x0,y1,z0,
      x0,y1,z0, x0,y0,z0,
      // Top face (z1)
      x0,y0,z1, x1,y0,z1,
      x1,y0,z1, x1,y1,z1,
      x1,y1,z1, x0,y1,z1,
      x0,y1,z1, x0,y0,z1,
      // Verticals
      x0,y0,z0, x0,y0,z1,
      x1,y0,z0, x1,y0,z1,
      x1,y1,z0, x1,y1,z1,
      x0,y1,z0, x0,y1,z1
    ];

    var geo = new THREE.BufferGeometry();
    geo.setAttribute('position', new THREE.BufferAttribute(new Float32Array(edges), 3));

    var color = p.auraLocked ? HXC.num('grey-10', 0xE1E1E1) : HXC.num('grey-8', 0xA7A7A7);
    var mat = new THREE.LineBasicMaterial({
      color: color, transparent: true,
      opacity: p.auraLocked ? 0.5 : 0.2,
      depthTest: false
    });
    var lines = new THREE.LineSegments(geo, mat);
    lines.renderOrder = 3;
    p.auraBoxGroup.add(lines);

    // Hit mesh for raycasting
    var hitMat = new THREE.MeshBasicMaterial({
      transparent: true, opacity: 0.0, side: THREE.DoubleSide,
      depthWrite: false, depthTest: false, colorWrite: false
    });
    var bw = x1 - x0, bh = y1 - y0, bd = z1 - z0;
    var cx = (x0 + x1) / 2, cy = (y0 + y1) / 2, cz = (z0 + z1) / 2;
    var hitGeo = new THREE.BoxGeometry(bw, bh, bd);
    var hitMesh = new THREE.Mesh(hitGeo, hitMat);
    hitMesh.position.set(cx, cy, cz);
    hitMesh.userData.isAuraHit = true;
    hitMesh.userData.piece = p;
    p.auraBoxGroup.add(hitMesh);

    // Corner dots at each vertex for locked state
    if (p.auraLocked) {
      var corners = [
        [x0,y0,z0], [x1,y0,z0], [x1,y1,z0], [x0,y1,z0],
        [x0,y0,z1], [x1,y0,z1], [x1,y1,z1], [x0,y1,z1]
      ];
      for (var ci = 0; ci < corners.length; ci++) {
        var dot = new THREE.Mesh(
          new THREE.OctahedronGeometry(0.02, 0),
          new THREE.MeshBasicMaterial({ color: HXC.num('grey-10', 0xE1E1E1), transparent: true, opacity: 0.7, depthTest: false })
        );
        dot.position.set(corners[ci][0], corners[ci][1], corners[ci][2]);
        dot.renderOrder = 4;
        p.auraBoxGroup.add(dot);
      }
    }

    // Rebuild box face handles to match new bounds (skip during drag — targets update in animate loop)
    if (!dragBoxHandle) buildAuraBoxHandles(p);
  }

  // ── Aura box handles — 6 wisps, one per box face, draggable to resize padding ──

  var AURA_FACE_DEFS = [
    { key: 'px', axis: 'x', dir: 1, color: HXC.num('grey-8', 0xA7A7A7), label: '+X' },
    { key: 'nx', axis: 'x', dir: -1, color: HXC.num('grey-6', 0x707070), label: '-X' },
    { key: 'py', axis: 'y', dir: 1, color: HXC.num('grey-10', 0xE1E1E1), label: '+Y' },
    { key: 'ny', axis: 'y', dir: -1, color: HXC.num('grey-8', 0xA7A7A7), label: '-Y' },
    { key: 'pz', axis: 'z', dir: 1, color: HXC.num('grey-7', 0x8B8B8B), label: '+Z' },
    { key: 'nz', axis: 'z', dir: -1, color: HXC.num('grey-6', 0x707070), label: '-Z' }
  ];

  function buildAuraBoxHandles(piece, snap) {
    var p = piece || activePiece;
    if (!p) return;
    // Clean up old handles
    for (var i = 0; i < p.auraBoxHandles.length; i++) {
      var h = p.auraBoxHandles[i];
      h.group.traverse(function(obj) {
        if (obj.geometry) obj.geometry.dispose();
        if (obj.material) obj.material.dispose();
      });
      p.root.remove(h.group);
    }
    p.auraBoxHandles = [];

    if (p.auraBox.minX === 0 && p.auraBox.maxX === 0) return;

    var handleSize = p.layoutData ? Math.max(p.layoutData.polyRadius * 0.06, 0.05) : 0.05;
    var b = p.auraBox;
    var cx = (b.minX + b.maxX) / 2, cy = (b.minY + b.maxY) / 2, cz = (b.minZ + b.maxZ) / 2;

    for (var fi = 0; fi < AURA_FACE_DEFS.length; fi++) {
      var def = AURA_FACE_DEFS[fi];
      var group = new THREE.Group();

      var coreGeo = new THREE.OctahedronGeometry(handleSize, 0);
      var coreMat = new THREE.MeshBasicMaterial({
        color: def.color, transparent: true, opacity: 0.9, depthTest: false
      });
      var core = new THREE.Mesh(coreGeo, coreMat);
      core.renderOrder = 8;
      group.add(core);

      var shellGeo = new THREE.OctahedronGeometry(handleSize * 1.8, 0);
      var shellMat = new THREE.MeshBasicMaterial({
        color: def.color, transparent: true, opacity: 0.2, depthTest: false, wireframe: true
      });
      var shell = new THREE.Mesh(shellGeo, shellMat);
      shell.renderOrder = 7;
      group.add(shell);

      var light = new THREE.PointLight(def.color, 0.4, 0.5, 2);
      group.add(light);

      // Target position: center of the corresponding box face
      var target = new THREE.Vector3();
      if (def.axis === 'x') target.set(def.dir > 0 ? b.maxX : b.minX, cy, cz);
      else if (def.axis === 'y') target.set(cx, def.dir > 0 ? b.maxY : b.minY, cz);
      else if (def.axis === 'z') target.set(cx, cy, def.dir > 0 ? b.maxZ : b.minZ);

      if (snap) {
        group.position.copy(target);
      } else {
        group.position.copy(behindCamera());
      }
      p.root.add(group);

      p.auraBoxHandles.push({
        group: group, core: core, shell: shell, light: light,
        target: target, def: def,
        phase: Math.random() * Math.PI * 2,
        arrived: !!snap,
        flyDelay: snap ? 0 : fi * 80  // stagger fly-in by index
      });
    }
  }

  function updateAuraBoxHandles(piece, time) {
    if (!piece) return;
    for (var i = 0; i < piece.auraBoxHandles.length; i++) {
      var h = piece.auraBoxHandles[i];

      // Update target from current box bounds (only when not flying away)
      if (!h._flyAway) {
        var b = piece.auraBox;
        var cx = (b.minX + b.maxX) / 2, cy = (b.minY + b.maxY) / 2, cz = (b.minZ + b.maxZ) / 2;
        if (h.def.axis === 'x') h.target.set(h.def.dir > 0 ? b.maxX : b.minX, cy, cz);
        else if (h.def.axis === 'y') h.target.set(cx, h.def.dir > 0 ? b.maxY : b.minY, cz);
        else if (h.def.axis === 'z') h.target.set(cx, cy, h.def.dir > 0 ? b.maxZ : b.minZ);
      }

      // Staggered fly
      if (!h.arrived && h.flyDelay > 0) {
        if (!h.flyStart) h.flyStart = time;
        if (time - h.flyStart < h.flyDelay) continue;
      }

      // Flying away (folding) — lerp toward behind-camera, hide when arrived
      if (h._flyAway) {
        if (!h.arrived) {
          h.group.position.lerp(h._flyTarget, WISP_FLIGHT_SPEED * 1.3);
          if (h.group.position.distanceTo(h._flyTarget) < 0.1) {
            h.arrived = true;
            h.group.visible = false;
          }
        }
        continue;
      }

      // Ensure visible when flying back
      h.group.visible = true;

      // Fly to target
      if (!h.arrived) {
        h.group.position.lerp(h.target, WISP_FLIGHT_SPEED);
        if (h.group.position.distanceTo(h.target) < 0.01) h.arrived = true;
      }

      // Idle float
      if (h.arrived) {
        h.group.position.x = h.target.x + Math.sin(time * 0.0008 + h.phase) * 0.008;
        h.group.position.y = h.target.y + Math.cos(time * 0.0009 + h.phase) * 0.008;
      }
      h.core.rotation.y = time * 0.001 + h.phase;
      h.core.rotation.x = Math.sin(time * 0.0007 + h.phase) * 0.3;
      h.shell.rotation.y = -time * 0.0005 + h.phase;
    }
  }

  function findNearestBoxHandle(mx, my) {
    if (!activePiece) return -1;
    if (activePiece.auraBoxHandles.length === 0) return -1;
    var bestIdx = -1, bestDist = 0.25;
    var _wpos = new THREE.Vector3();
    for (var i = 0; i < activePiece.auraBoxHandles.length; i++) {
      var hg = activePiece.auraBoxHandles[i].group;
      if (!hg.visible) continue;
      hg.getWorldPosition(_wpos);
      var s = toScreen(_wpos);
      var dx = s.x - mx, dy = s.y - my;
      var d = Math.sqrt(dx * dx + dy * dy);
      if (d < bestDist) { bestDist = d; bestIdx = i; }
    }
    return bestIdx;
  }

  // ── Face wisp — always exists, flies to centroid on hover, flies behind camera on unhover ──

  // ── Flight path variations for wisp travel ──

  var FLIGHT_PATHS = ['arc', 'spiral', 'bounce', 'drift'];

  function pickFlightPath() {
    return FLIGHT_PATHS[Math.floor(Math.random() * FLIGHT_PATHS.length)];
  }

  // Generate a mid-point for curved flight between two positions
  function flightMidpoint(from, to, style) {
    var mid = new THREE.Vector3().lerpVectors(from, to, 0.5);
    var dist = from.distanceTo(to);
    var perp = new THREE.Vector3().subVectors(to, from).normalize();
    // Random perpendicular offset
    var up = new THREE.Vector3(0, 0, 1);
    var side = new THREE.Vector3().crossVectors(perp, up).normalize();
    if (side.length() < 0.1) side.set(1, 0, 0);

    if (style === 'arc') {
      mid.addScaledVector(up, dist * 0.4);
    } else if (style === 'spiral') {
      mid.addScaledVector(side, dist * 0.5);
      mid.addScaledVector(up, dist * 0.3);
    } else if (style === 'bounce') {
      mid.addScaledVector(up, dist * -0.3);
    } else { // drift
      mid.addScaledVector(side, dist * 0.35 * (Math.random() > 0.5 ? 1 : -1));
    }
    return mid;
  }

  function createFaceWisp() {
    var size = 0.03;
    var group = new THREE.Group();

    // Dodecahedron core — the "head wisp"
    var coreGeo = new THREE.DodecahedronGeometry(size, 0);
    var coreMat = new THREE.MeshBasicMaterial({
      color: HXC.num('grey-11', 0xffffff), transparent: true, opacity: 0.95, depthTest: false
    });
    var core = new THREE.Mesh(coreGeo, coreMat);
    core.renderOrder = 15;
    group.add(core);

    var shellGeo = new THREE.DodecahedronGeometry(size * 1.8, 0);
    var shellMat = new THREE.MeshBasicMaterial({
      color: HXC.num('grey-10', 0xE1E1E1), transparent: true, opacity: 0.35, depthTest: false, wireframe: true
    });
    var shell = new THREE.Mesh(shellGeo, shellMat);
    shell.renderOrder = 14;
    group.add(shell);

    var light = new THREE.PointLight(HXC.num('grey-10', 0xE1E1E1), 0.8, 2, 2);
    group.add(light);

    // Click hitbox — larger sphere for easy clicking, transparent but not invisible
    // (THREE.js raycaster skips objects with visible:false)
    var hitGeo = new THREE.SphereGeometry(size * 8, 8, 6);
    var hitMat = new THREE.MeshBasicMaterial({
      transparent: true, opacity: 0.0, side: THREE.DoubleSide,
      depthWrite: false, depthTest: false
    });
    var hitbox = new THREE.Mesh(hitGeo, hitMat);
    hitbox.userData.isWispHitbox = true;
    group.add(hitbox);

    // Start behind camera
    group.position.copy(behindCamera());
    scene.add(group);

    faceWisp = {
      group: group, core: core, shell: shell, light: light, hitbox: hitbox,
      target: behindCamera(),
      mid: null,           // flight midpoint (null = straight lerp)
      flightT: 1,          // 0→1 progress through curved flight
      flightStyle: 'arc',
      engaged: false,
      // Emerge animation state
      emerge: null  // { state:'emerging'|'conjured'|'collapsing', t:0-1, startPos, endPos, faceIdx, piece }
    };
  }

  // Retreat chain: face → box → away
  // Instead of flying behind camera immediately, wisp retreats step by step
  function wispDisengage() {
    if (_wispPerchTimer) clearTimeout(_wispPerchTimer);
    _wispPerchTimer = setTimeout(function() {
      _wispPerchTimer = null;
      // Only retreat if still unhovered
      if (hoveredFace < 0 && !hoveredBox) {
        if (faceWisp) {
          // Retreat chain: if was on face, go to box first
          if (faceWisp.engageType === 'face' || faceWisp.engageType === 'solid' || faceWisp.engageType === 'charge') {
            _wispLastFace = hoveredFace;
            _wispLastPiece = activePiece;
            // Retreat to box top
            var retreatPiece = activePiece || _wispLastPiece;
            if (retreatPiece && retreatPiece.auraBox) {
              var ab = retreatPiece.auraBox;
              var boxTop = new THREE.Vector3(
                (ab.minX + ab.maxX) / 2 + retreatPiece.worldPos.x,
                (ab.maxY || 1) + retreatPiece.worldPos.y,
                (ab.minZ + ab.maxZ) / 2
              );
              boxTop.y += retreatPiece.layoutData ? retreatPiece.layoutData.polyRadius * 0.12 : 0.08;
              setFaceWispTarget(boxTop);
              faceWisp.engaged = true;
              faceWisp.engageType = 'box-retreat';
              faceWisp.shell.material.color.setHex(HXC.num('grey-8', 0xA7A7A7));
              // Second stage: fly away from box after another delay
              _wispPerchTimer = setTimeout(function() {
                _wispPerchTimer = null;
                if (hoveredFace < 0 && !hoveredBox) {
                  setFaceWispTarget(behindCamera());
                  faceWisp.engaged = false;
                  faceWisp.engageType = null;
                  faceWisp.shell.material.color.setHex(getFaceWispIdleColor());
                  hideWispMenu();
                }
              }, WISP_PERCH_DELAY);
              return;
            }
          }
          // Default: fly away
          setFaceWispTarget(behindCamera());
          faceWisp.engaged = false;
          faceWisp.engageType = null;
          faceWisp.shell.material.color.setHex(getFaceWispIdleColor());
        }
        hideWispMenu();
      }
    }, WISP_PERCH_DELAY);
  }

  // Cancel pending disengage (re-engaged before timeout)
  function wispCancelDisengage() {
    if (_wispPerchTimer) { clearTimeout(_wispPerchTimer); _wispPerchTimer = null; }
  }

  function setFaceWispTarget(pos) {
    if (!faceWisp) return;
    var from = faceWisp.group.position.clone();
    var clamped = wispCameraClamp(pos);
    faceWisp.target.copy(clamped);
    faceWisp.flightStyle = pickFlightPath();
    faceWisp.mid = flightMidpoint(from, pos, faceWisp.flightStyle);
    faceWisp.flightT = 0;
  }

  // Idle wisp dance state
  var _wispIdleTimer = 0;
  var _wispIdleDancing = false;
  var _wispIdleTarget = 0;   // index into nearby pieces
  var _wispIdlePieces = [];
  var WISP_IDLE_DELAY = 5000; // 5s before dance starts
  var WISP_IDLE_VISIT_TIME = 800; // ms per box visit

  function updateFaceWisp(time) {
    if (!faceWisp) return;
    var g = faceWisp.group;

    // Mirror faceWisp position to WispManager cursor (if initialized)
    if (typeof wispManager !== 'undefined' && wispManager.isInitialized && wispManager.cursor) {
      if (faceWisp.engaged || _wispIdleDancing) {
        wispManager.cursor.setPosition(g.position);
        if (!wispManager.cursor.isVisible) wispManager.cursor.show();
      } else if (wispManager.cursor.isVisible) {
        wispManager.cursor.hide();
      }
    }

    // Idle dance: after 5s of no engagement, wisp visits nearby boxes
    if (!faceWisp.engaged && !faceWisp.emerge && !_wispIdleDancing) {
      _wispIdleTimer += 16; // ~60fps frame time
      if (_wispIdleTimer > WISP_IDLE_DELAY && pieces.length > 1) {
        // Start dance — gather visible pieces sorted by distance from camera
        _wispIdleDancing = true;
        _wispIdleTarget = 0;
        _wispIdlePieces = pieces.filter(function(p) {
          return !p.isRingParent && !p.isSmashChild && !p.isGemGaze && p.loaded;
        }).slice(0, 8); // visit up to 8 nearby boxes
      }
    } else if (faceWisp.engaged || (faceWisp.emerge && faceWisp.emerge.state)) {
      _wispIdleTimer = 0;
      _wispIdleDancing = false;
    }

    if (_wispIdleDancing && _wispIdlePieces.length > 0) {
      var visitPiece = _wispIdlePieces[_wispIdleTarget];
      if (visitPiece) {
        var boxTop = new THREE.Vector3(
          visitPiece.root.position.x,
          visitPiece.root.position.y + 0.8,
          visitPiece.root.position.z
        );
        // Fly toward the box
        var dist = g.position.distanceTo(boxTop);
        if (dist < 0.15) {
          // Arrived — pulse the box, move to next
          if (visitPiece._placeholderFill) {
            visitPiece._placeholderFill.material.opacity = 0.1;
            setTimeout(function() {
              if (visitPiece._placeholderFill) visitPiece._placeholderFill.material.opacity = 0.04;
            }, 400);
          }
          _wispIdleTarget++;
          if (_wispIdleTarget >= _wispIdlePieces.length) {
            // Circuit complete — settle behind camera
            _wispIdleDancing = false;
            _wispIdleTimer = 0;
            setFaceWispTarget(behindCamera());
          }
        } else {
          // Fly toward box with arc
          if (!faceWisp.isFlying || faceWisp.flightT >= 1) {
            setFaceWispTarget(boxTop);
          }
        }
        // Show wisp during dance
        g.visible = true;
        faceWisp.core.material.opacity = 0.7;
        faceWisp.shell.material.opacity = 0.25;
      }
    }

    // Skip normal flight when emerge animation is active
    if (faceWisp.emerge && faceWisp.emerge.state !== null) {
      // Emerge handles its own positioning via tickWispEmerge
      // Still do spin + twinkle at bottom of function
      faceWisp.core.rotation.y = time * 0.002;
      faceWisp.shell.rotation.y = -time * 0.001;
      faceWisp.shell.rotation.x = Math.sin(time * 0.001) * 0.15;
      tickWispEmerge(time);
      return;
    }

    // Curved flight via quadratic bezier through midpoint
    if (faceWisp.flightT < 1 && faceWisp.mid) {
      faceWisp.flightT = Math.min(1, faceWisp.flightT + WISP_FLIGHT_SPEED * 0.8);
      var t = faceWisp.flightT;
      // Ease in-out
      t = t < 0.5 ? 2 * t * t : 1 - Math.pow(-2 * t + 2, 2) / 2;
      // Quadratic bezier: (1-t)²·start isn't stored, use current mid+target
      var one_t = 1 - t;
      var startPos = faceWisp.mid.clone().multiplyScalar(2).sub(faceWisp.target); // approximate start from mid
      // Simpler: just lerp through midpoint then target
      if (faceWisp.flightT < 0.5) {
        g.position.lerp(faceWisp.mid, WISP_FLIGHT_SPEED * 1.5);
      } else {
        g.position.lerp(faceWisp.target, WISP_FLIGHT_SPEED * 1.2);
      }
    } else {
      // Straight lerp fallback / final settle
      g.position.lerp(faceWisp.target, WISP_FLIGHT_SPEED);
    }

    // Scale based on layout
    if (activePiece && activePiece.layoutData) {
      var s = activePiece.layoutData.polyRadius * 0.1;
      faceWisp.core.scale.setScalar(s / 0.03);
      faceWisp.shell.scale.setScalar(s / 0.054);
    }

    // Camera boundary: if wisp drifted too close, nudge it out
    if (g.position.distanceTo(camera.position) < WISP_CAM_MIN_DIST) {
      var escape = g.position.clone().sub(camera.position).normalize();
      g.position.copy(camera.position).add(escape.multiplyScalar(WISP_CAM_MIN_DIST));
    }

    // Charged key pulse — shell breathes and core brightens
    if (chargedKey && faceWisp.engageType === 'charge') {
      var pulse = 0.5 + 0.5 * Math.sin(time * 0.006);
      var baseScale = (activePiece && activePiece.layoutData) ? activePiece.layoutData.polyRadius * 0.1 / 0.054 : 1;
      faceWisp.shell.scale.setScalar(baseScale * (1 + pulse * 0.3));
      faceWisp.shell.material.opacity = 0.35 + pulse * 0.25;
      faceWisp.core.material.opacity = 0.7 + pulse * 0.3;
      faceWisp.light.intensity = 0.8 + pulse * 0.6;
      // Orbit around target while charged
      var orbitR = (activePiece && activePiece.layoutData) ? activePiece.layoutData.polyRadius * 0.15 : 0.1;
      g.position.x = faceWisp.target.x + Math.sin(time * 0.003) * orbitR;
      g.position.y = faceWisp.target.y + Math.cos(time * 0.003) * orbitR * 0.7;
      g.position.z = faceWisp.target.z + Math.sin(time * 0.002) * orbitR * 0.4 + 0.2;
    }
    // Idle float when engaged (non-charge) — gentle wandering
    else if (faceWisp.engaged && g.position.distanceTo(faceWisp.target) < 0.05) {
      var r = (activePiece && activePiece.layoutData) ? activePiece.layoutData.polyRadius * 0.04 : 0.02;
      g.position.x = faceWisp.target.x + Math.sin(time * 0.0013) * r;
      g.position.y = faceWisp.target.y + Math.cos(time * 0.0011) * r * 0.7;
      g.position.z = faceWisp.target.z + Math.sin(time * 0.0009) * r * 0.5;
    }

    // Idle spin + pulse + twinkle
    faceWisp.core.rotation.y = time * 0.002;
    faceWisp.shell.rotation.y = -time * 0.001;
    faceWisp.shell.rotation.x = Math.sin(time * 0.001) * 0.15;
    // Twinkle: layered sine waves at different frequencies for organic sparkle
    var twinkle = Math.sin(time * 0.003) * 0.1
      + Math.sin(time * 0.013) * 0.15
      + Math.sin(time * 0.037) * 0.08
      + Math.pow(Math.max(0, Math.sin(time * 0.007)), 8) * 0.4; // occasional bright flash
    faceWisp.core.material.opacity = Math.min(1, 0.7 + twinkle);
    faceWisp.shell.material.opacity = 0.15 + twinkle * 0.5;
    faceWisp.light.intensity = 0.4 + twinkle * 1.5;

    // Emerge animation tick
    tickWispEmerge(time);
  }

  function getFaceWorldCenter(piece, faceIdx) {
    if (!piece || !piece.faceMeshes[faceIdx]) return null;
    var mesh = piece.faceMeshes[faceIdx];
    mesh.updateWorldMatrix(true, false);
    var pos = piece.layoutData.positions[faceIdx];
    if (!pos) return null;
    var local = new THREE.Vector3(pos.center[0], pos.center[1], 0);
    return local.applyMatrix4(mesh.matrixWorld);
  }

  function getFaceWorldNormal(piece, faceIdx) {
    if (!piece || !piece._solidTransforms || !piece._solidTransforms[faceIdx]) {
      return new THREE.Vector3(0, 0, 1); // default up in cosmostack
    }
    var xf = piece._solidTransforms[faceIdx];
    var normal = new THREE.Vector3(0, 0, 1).applyQuaternion(xf.rotation);
    if (piece.netGroup) {
      normal.applyQuaternion(piece.netGroup.quaternion);
    }
    return normal.normalize();
  }

  // ── 3D Face Card ──
  // Renders card content (title, body, ruby) as a canvas-textured sprite in 3D space

  function wrapText(ctx, text, x, y, maxWidth, lineHeight) {
    var words = text.split(' ');
    var line = '';
    var lines = 0;
    for (var i = 0; i < words.length; i++) {
      var test = line + words[i] + ' ';
      if (ctx.measureText(test).width > maxWidth && line.length > 0) {
        ctx.fillText(line.trim(), x, y);
        line = words[i] + ' ';
        y += lineHeight;
        lines++;
        if (lines >= 8) { ctx.fillText('...', x, y); return y + lineHeight; }
      } else {
        line = test;
      }
    }
    if (line.trim()) { ctx.fillText(line.trim(), x, y); y += lineHeight; }
    return y;
  }

  function buildFaceCardCanvas(piece, faceIdx) {
    var faceCard = piece.faceCards ? piece.faceCards[faceIdx] : null;
    if (!faceCard) faceCard = { title: 'Face ' + (faceIdx + 1), body: '', ruby: '' };
    var cw = 512, ch = 640;
    var canvas = document.createElement('canvas');
    canvas.width = cw; canvas.height = ch;
    var ctx = canvas.getContext('2d');
    ctx.fillStyle = HXC.rgba('grey-2', 0.85, [18,18,18]);
    ctx.beginPath(); ctx.roundRect(0, 0, cw, ch, 16); ctx.fill();
    var color = getPieceColor(piece);
    var cr2 = (color >> 16) & 0xff, cg2 = (color >> 8) & 0xff, cb2 = color & 0xff;
    ctx.strokeStyle = 'rgba(' + cr2 + ',' + cg2 + ',' + cb2 + ', 0.6)';
    ctx.lineWidth = 3;
    ctx.beginPath(); ctx.roundRect(4, 4, cw - 8, ch - 8, 14); ctx.stroke();
    ctx.fillStyle = 'rgba(' + cr2 + ',' + cg2 + ',' + cb2 + ', 0.15)';
    ctx.beginPath(); ctx.roundRect(16, 16, 48, 32, 8); ctx.fill();
    ctx.fillStyle = 'rgba(' + cr2 + ',' + cg2 + ',' + cb2 + ', 0.9)';
    ctx.font = 'bold 18px "hanken-grotesk", sans-serif'; ctx.textBaseline = 'middle';
    ctx.fillText(String(faceIdx + 1), 28, 32);
    ctx.fillStyle = 'rgba(' + cr2 + ',' + cg2 + ',' + cb2 + ', 1)';
    ctx.font = 'bold 28px "hanken-grotesk", sans-serif'; ctx.textBaseline = 'top';
    var title = (faceCard.title || '').substring(0, 26);
    ctx.fillText(title, 20, 64);
    ctx.strokeStyle = 'rgba(' + cr2 + ',' + cg2 + ',' + cb2 + ', 0.3)';
    ctx.lineWidth = 1; ctx.beginPath(); ctx.moveTo(20, 100); ctx.lineTo(cw - 20, 100); ctx.stroke();
    var bodyY = 120;
    if (faceCard.body) {
      ctx.fillStyle = HXC.rgba('grey-9', 0.9, [195,195,195]); ctx.font = '18px "hanken-grotesk", sans-serif';
      bodyY = wrapText(ctx, faceCard.body, 20, bodyY, cw - 40, 24);
    }
    if (faceCard.ruby) {
      ctx.fillStyle = HXC.rgba('grey-8', 0.8, [167,167,167]); ctx.font = '14px "hanken-grotesk", sans-serif';
      var rt = typeof faceCard.ruby === 'string' ? faceCard.ruby : JSON.stringify(faceCard.ruby);
      ctx.fillText('\u25c6 ' + rt.substring(0, 58), 20, Math.min(bodyY + 12, ch - 40));
    }
    return canvas;
  }

  function buildFaceCard3D(piece, faceIdx) {
    // Remove existing card
    removeFaceCard3D(piece);

    var faceCard = piece.faceCards ? piece.faceCards[faceIdx] : null;
    if (!faceCard) {
      faceCard = { title: 'Face ' + (faceIdx + 1), body: '', ruby: '' };
    }

    var cw = 512, ch = 640;
    var canvas = document.createElement('canvas');
    canvas.width = cw; canvas.height = ch;
    var ctx = canvas.getContext('2d');

    // Background — dark translucent card
    ctx.fillStyle = HXC.rgba('grey-2', 0.85, [18,18,18]);
    ctx.beginPath();
    ctx.roundRect(0, 0, cw, ch, 16);
    ctx.fill();

    // Border
    var color = getPieceColor(piece);
    var cr = (color >> 16) & 0xff, cg = (color >> 8) & 0xff, cb = color & 0xff;
    ctx.strokeStyle = 'rgba(' + cr + ',' + cg + ',' + cb + ', 0.6)';
    ctx.lineWidth = 3;
    ctx.beginPath();
    ctx.roundRect(4, 4, cw - 8, ch - 8, 14);
    ctx.stroke();

    // Face number badge
    ctx.fillStyle = 'rgba(' + cr + ',' + cg + ',' + cb + ', 0.15)';
    ctx.beginPath();
    ctx.roundRect(16, 16, 48, 32, 8);
    ctx.fill();
    ctx.fillStyle = 'rgba(' + cr + ',' + cg + ',' + cb + ', 0.9)';
    ctx.font = 'bold 18px "hanken-grotesk", sans-serif';
    ctx.textBaseline = 'middle';
    ctx.fillText(String(faceIdx + 1), 28, 32);

    // Title
    ctx.fillStyle = 'rgba(' + cr + ',' + cg + ',' + cb + ', 1)';
    ctx.font = 'bold 28px "hanken-grotesk", sans-serif';
    ctx.textBaseline = 'top';
    var title = faceCard.title || '';
    if (title.length > 28) title = title.substring(0, 26) + '..';
    ctx.fillText(title, 20, 64);

    // Divider
    ctx.strokeStyle = 'rgba(' + cr + ',' + cg + ',' + cb + ', 0.3)';
    ctx.lineWidth = 1;
    ctx.beginPath();
    ctx.moveTo(20, 100); ctx.lineTo(cw - 20, 100);
    ctx.stroke();

    // Body text
    var bodyY = 120;
    if (faceCard.body) {
      ctx.fillStyle = HXC.rgba('grey-9', 0.9, [195,195,195]);
      ctx.font = '18px "hanken-grotesk", sans-serif';
      bodyY = wrapText(ctx, faceCard.body, 20, bodyY, cw - 40, 24);
      bodyY += 12;
    }

    // Ruby
    if (faceCard.ruby) {
      ctx.fillStyle = HXC.rgba('grey-8', 0.8, [167,167,167]);
      ctx.font = '14px "hanken-grotesk", sans-serif';
      var rubyText = typeof faceCard.ruby === 'string' ? faceCard.ruby : JSON.stringify(faceCard.ruby);
      if (rubyText.length > 60) rubyText = rubyText.substring(0, 58) + '..';
      ctx.fillText('\u25c6 ' + rubyText, 20, Math.min(bodyY, ch - 40));
    }

    var tex = new THREE.CanvasTexture(canvas);
    tex.needsUpdate = true;
    var mat = new THREE.SpriteMaterial({
      map: tex, transparent: true, opacity: 0,
      depthTest: false, depthWrite: false
    });
    var sprite = new THREE.Sprite(mat);

    // ── Card flies to camera plane for readability ──
    // Count existing cards to offset horizontally
    if (!piece._flyCards) piece._flyCards = [];
    var cardIdx = piece._flyCards.length;

    // Card target: HUD back wall, sized to fit 16:9 looking glass
    var camDir = new THREE.Vector3(0, 0, -1).applyQuaternion(camera.quaternion);
    var camRight = new THREE.Vector3(1, 0, 0).applyQuaternion(camera.quaternion);
    var camUp = new THREE.Vector3(0, 1, 0).applyQuaternion(camera.quaternion);
    // Place on HUD back wall: camera + forward * (3 + 0.8) = 3.8 units in front
    var cardDist = 3.8;
    var cardPos = camera.position.clone().add(camDir.clone().multiplyScalar(cardDist));
    // Offset: center cards within HUD box width
    var totalCards = cardIdx + 1;
    var offsetX = (cardIdx - (totalCards - 1) / 2) * HUD_CARD_SPACING;
    cardPos.add(camRight.clone().multiplyScalar(offsetX));
    cardPos.add(camUp.clone().multiplyScalar(-0.1)); // slightly below center

    // Size card to fit within HUD Thing Box
    sprite.scale.set(HUD_CARD_WIDTH, HUD_CARD_HEIGHT, 1);
    sprite.renderOrder = 20;

    // Card starts at face, will animate to camera
    var faceOrigin = getFaceWorldCenter(piece, faceIdx);
    if (!faceOrigin) faceOrigin = piece.root.position.clone();
    sprite.position.copy(faceOrigin);
    scene.add(sprite); // add to scene (world space), not piece.root

    // Flight path wire — curved bezier from face to card
    var FLIGHT_SEGMENTS = 32;
    var lineMat = new THREE.LineBasicMaterial({
      color: getPieceColor(piece), transparent: true, opacity: 0.3, depthTest: false
    });
    var linePoints = [];
    for (var lpi = 0; lpi <= FLIGHT_SEGMENTS; lpi++) linePoints.push(faceOrigin.clone());
    var lineGeo = new THREE.BufferGeometry().setFromPoints(linePoints);
    var traceLine = new THREE.Line(lineGeo, lineMat);
    traceLine.renderOrder = 19;
    scene.add(traceLine);

    // Compute bezier control point — arc upward and outward
    var midPt = faceOrigin.clone().lerp(cardPos, 0.5);
    var arcHeight = faceOrigin.distanceTo(cardPos) * 0.4;
    var arcUp = new THREE.Vector3(0, 0, 1).applyQuaternion(camera.quaternion);
    var controlPt = midPt.clone().add(arcUp.multiplyScalar(arcHeight));

    var cardObj = {
      sprite: sprite,
      faceIdx: faceIdx,
      cardIdx: cardIdx,
      fadeIn: 0,
      flyT: 0,
      startPos: faceOrigin.clone(),
      targetPos: cardPos.clone(),
      controlPt: controlPt,
      traceLine: traceLine,
      flightSegments: FLIGHT_SEGMENTS,
      piece: piece
    };
    piece._flyCards.push(cardObj);
    piece._activeCard = cardObj;
  }

  function removeFaceCard3D(piece) {
    if (!piece) return;
    // Remove specific active card
    if (piece._activeCard) {
      var card = piece._activeCard;
      if (card.sprite) {
        if (card.sprite.material.map) card.sprite.material.map.dispose();
        card.sprite.material.dispose();
        scene.remove(card.sprite);
        piece.root.remove(card.sprite); // in case it was added to root
      }
      if (card.traceLine) {
        card.traceLine.geometry.dispose();
        card.traceLine.material.dispose();
        scene.remove(card.traceLine);
      }
      // Remove from flyCards array
      if (piece._flyCards) {
        var ci = piece._flyCards.indexOf(card);
        if (ci >= 0) piece._flyCards.splice(ci, 1);
      }
      piece._activeCard = null;
    }
  }

  function removeAllFlyCards(piece) {
    if (!piece || !piece._flyCards) return;
    for (var i = piece._flyCards.length - 1; i >= 0; i--) {
      var card = piece._flyCards[i];
      if (card.sprite) {
        if (card.sprite.material.map) card.sprite.material.map.dispose();
        card.sprite.material.dispose();
        scene.remove(card.sprite);
      }
      if (card.traceLine) {
        card.traceLine.geometry.dispose();
        card.traceLine.material.dispose();
        scene.remove(card.traceLine);
      }
    }
    piece._flyCards = [];
    piece._activeCard = null;
  }

  function startWispEmerge(piece, faceIdx) {
    if (!faceWisp) { console.log('⚡ startWispEmerge: no faceWisp'); return; }
    // If already conjured, collapse first
    if (faceWisp.emerge && faceWisp.emerge.state === 'conjured') {
      collapseWispCard();
      return;
    }
    if (faceWisp.emerge && faceWisp.emerge.state === 'emerging') return;

    var center = getFaceWorldCenter(piece, faceIdx);
    if (!center) {
      // Fallback: use wisp's current position as emerge origin
      console.log('⚡ getFaceWorldCenter returned null for face ' + faceIdx + ', using wisp position');
      center = faceWisp.group.position.clone();
    }
    var normal = getFaceWorldNormal(piece, faceIdx);
    var emergeDistance = (piece.layoutData ? piece.layoutData.polyRadius * 1.5 : 1.5);
    if (emergeDistance < 0.5) emergeDistance = 1.5;
    var target = center.clone().add(normal.clone().multiplyScalar(emergeDistance));
    // Offset wisp to bottom-left of card, slightly in front
    var wispTarget = target.clone();
    // Get camera-relative left/down directions
    var camRight = new THREE.Vector3(1, 0, 0).applyQuaternion(camera.quaternion);
    var camUp = new THREE.Vector3(0, 1, 0).applyQuaternion(camera.quaternion);
    wispTarget.add(camRight.multiplyScalar(-HUD_CARD_WIDTH * 0.4)); // left
    wispTarget.add(camUp.multiplyScalar(-HUD_CARD_HEIGHT * 0.4));   // down
    wispTarget.add(normal.clone().multiplyScalar(0.15));         // in front
    console.log('⚡ startWispEmerge: face=' + faceIdx + ' dist=' + emergeDistance.toFixed(2));

    faceWisp.group.position.copy(center);
    faceWisp.emerge = {
      state: 'emerging',
      t: 0,
      duration: 0.4,
      startPos: center.clone(),
      endPos: wispTarget,
      normal: normal,
      faceIdx: faceIdx,
      piece: piece
    };
  }

  function collapseWispCard() {
    if (!faceWisp || !faceWisp.emerge) return;
    var em = faceWisp.emerge;
    if (em.state !== 'conjured' && em.state !== 'emerging') return;

    // Hide context menu when collapsing
    hideWispMenu();

    // Remove 3D face card
    if (em.piece) removeFaceCard3D(em.piece);

    em.state = 'collapsing';
    em.t = 0;
    em.duration = 0.4;
  }

  function tickWispEmerge(time) {
    if (!faceWisp || !faceWisp.emerge) return;
    var em = faceWisp.emerge;
    var dt = 1 / 60; // approximate frame time

    em.t = Math.min(1, em.t + dt / em.duration);

    if (em.state === 'emerging') {
      var ease = 1 - Math.pow(1 - em.t, 3);
      faceWisp.group.position.lerpVectors(em.startPos, em.endPos, ease);
      // Intensify glow during emerge
      faceWisp.core.material.opacity = 0.7 + ease * 0.3;
      faceWisp.shell.material.opacity = 0.3 + ease * 0.4;
      faceWisp.light.intensity = 0.8 + ease * 1.2;
      faceWisp.core.rotation.y += dt * 8;

      if (em.t >= 1) {
        em.state = 'conjured';
        em.t = 0;
        // Show 3D face card above the face
        if (em.piece) {
          em.piece.selectedFace = em.faceIdx;
          highlightSelectedFace(em.piece);
          buildFaceCard3D(em.piece, em.faceIdx);
        }
      }
    } else if (em.state === 'conjured') {
      // Gentle orbit at emerge destination
      var r = (em.piece && em.piece.layoutData) ? em.piece.layoutData.polyRadius * 0.08 : 0.05;
      faceWisp.group.position.set(
        em.endPos.x + Math.sin(time * 0.002) * r,
        em.endPos.y + Math.cos(time * 0.002) * r * 0.7,
        em.endPos.z + Math.sin(time * 0.0015) * r * 0.5
      );
      // Animate card: fly along bezier to camera + fade in + update flight wire
      if (em.piece && em.piece._activeCard) {
        var ac = em.piece._activeCard;
        ac.fadeIn = Math.min(1, ac.fadeIn + 0.05);
        ac.sprite.material.opacity = ac.fadeIn;
        // Update target to track camera (HUD back wall)
        var _cd = new THREE.Vector3(0, 0, -1).applyQuaternion(camera.quaternion);
        var _cr = new THREE.Vector3(1, 0, 0).applyQuaternion(camera.quaternion);
        var _cu = new THREE.Vector3(0, 1, 0).applyQuaternion(camera.quaternion);
        var _ci = ac.cardIdx || 0;
        var _tc = (em.piece._flyCards ? em.piece._flyCards.length : 1);
        var _ox = (_ci - (_tc - 1) / 2) * HUD_CARD_SPACING;
        ac.targetPos.copy(camera.position).add(_cd.clone().multiplyScalar(3.8));
        ac.targetPos.add(_cr.clone().multiplyScalar(_ox));
        ac.targetPos.add(_cu.clone().multiplyScalar(-0.1));
        // Recompute control point
        var _mp = ac.startPos.clone().lerp(ac.targetPos, 0.5);
        var _ah = ac.startPos.distanceTo(ac.targetPos) * 0.4;
        ac.controlPt.copy(_mp).add(_cu.clone().multiplyScalar(_ah));
        // Fly card along quadratic bezier curve
        if (ac.flyT < 1) {
          ac.flyT = Math.min(1, ac.flyT + 0.025);
          var ft2 = 1 - Math.pow(1 - ac.flyT, 3); // ease-out
          var omt = 1 - ft2;
          ac.sprite.position.set(
            omt * omt * ac.startPos.x + 2 * omt * ft2 * ac.controlPt.x + ft2 * ft2 * ac.targetPos.x,
            omt * omt * ac.startPos.y + 2 * omt * ft2 * ac.controlPt.y + ft2 * ft2 * ac.targetPos.y,
            omt * omt * ac.startPos.z + 2 * omt * ft2 * ac.controlPt.z + ft2 * ft2 * ac.targetPos.z
          );
        } else {
          // Landed — track camera exactly
          ac.sprite.position.copy(ac.targetPos);
        }
        // Update flight path wire — curved bezier from face to card
        if (ac.traceLine && ac.flightSegments) {
          var tlPos = ac.traceLine.geometry.attributes.position;
          var faceNow = getFaceWorldCenter(em.piece, ac.faceIdx) || ac.startPos;
          var cardNow = ac.sprite.position;
          // Recompute control point relative to current face/card positions
          var curMid = faceNow.clone().lerp(cardNow, 0.5);
          var curArcH = faceNow.distanceTo(cardNow) * 0.35;
          var curArcUp = new THREE.Vector3(0, 1, 0).applyQuaternion(camera.quaternion);
          var curCtrl = curMid.clone().add(curArcUp.multiplyScalar(curArcH));
          for (var si = 0; si <= ac.flightSegments; si++) {
            var st = si / ac.flightSegments;
            var so = 1 - st;
            tlPos.setXYZ(si,
              so * so * faceNow.x + 2 * so * st * curCtrl.x + st * st * cardNow.x,
              so * so * faceNow.y + 2 * so * st * curCtrl.y + st * st * cardNow.y,
              so * so * faceNow.z + 2 * so * st * curCtrl.z + st * st * cardNow.z
            );
          }
          tlPos.needsUpdate = true;
          ac.traceLine.material.opacity = ac.fadeIn * 0.3;
        }
      }
    } else if (em.state === 'collapsing') {
      var ease2 = 1 - Math.pow(1 - em.t, 3);
      faceWisp.group.position.lerpVectors(em.endPos, em.startPos, ease2);
      faceWisp.core.material.opacity = 1 - ease2 * 0.3;
      faceWisp.shell.material.opacity = 0.7 - ease2 * 0.55;
      faceWisp.light.intensity = 2 - ease2 * 1.6;

      if (em.t >= 1) {
        var returnFace = em.faceIdx;
        var returnPiece = em.piece;
        faceWisp.emerge = null;
        // Return wisp to the face she emerged from (retreat chain start)
        if (faceWisp.engaged && hoveredFace >= 0) {
          setFaceWispTarget(wispTargetForFace(hoveredFace));
        } else if (returnPiece && returnFace >= 0 && returnPiece.layoutData) {
          // Fly back to the face she came from, not behind camera
          _wispLastFace = returnFace;
          _wispLastPiece = returnPiece;
          setFaceWispTarget(wispTargetForFace(returnFace));
          faceWisp.engaged = true;
          faceWisp.engageType = 'face';
          // Then normal retreat chain kicks in via wispDisengage
          wispDisengage();
        } else {
          setFaceWispTarget(behindCamera());
          faceWisp.engaged = false;
        }
      }
    }
  }

  // Compute wisp target based on fold state
  // 2D: center of face, slightly hovering above
  // 3D: top-center of assembled object
  function wispTargetForFace(faceIdx) {
    var ap = activePiece;
    if (!ap || !ap.layoutData || !ap.layoutData.positions[faceIdx]) return behindCamera();
    var ox = ap.worldPos.x, oy = ap.worldPos.y;

    if (ap.foldProgress < 0.01) {
      // Flat: hover at face center
      var pos = ap.layoutData.positions[faceIdx];
      return new THREE.Vector3(pos.center[0] + ox, pos.center[1] + oy, 0.08);
    } else if (ap.stackProgress > 0.5) {
      // Stacked: get actual world position of the specific face mesh
      var faceCenter = getFaceWorldCenter(ap, faceIdx);
      if (faceCenter) {
        faceCenter.z += ap.layoutData.polyRadius * 0.15;
        return faceCenter;
      }
      return get3DTopCenter();
    } else {
      // Folded: top of assembled solid
      return get3DTopCenter();
    }
  }

  function get3DTopCenter() {
    var ap = activePiece;
    if (!ap) return behindCamera();
    var topZ = -Infinity;
    var topPos = new THREE.Vector3();
    var _v = new THREE.Vector3();
    for (var i = 0; i < ap.faceMeshes.length; i++) {
      var mesh = ap.faceMeshes[i];
      var fi = mesh.userData.faceIdx;
      if (fi === undefined || !ap.layoutData.positions[fi]) continue;
      var c = ap.layoutData.positions[fi].center;
      _v.set(c[0], c[1], 0);
      mesh.updateWorldMatrix(true, false);
      _v.applyMatrix4(mesh.matrixWorld);
      if (_v.z > topZ) {
        topZ = _v.z;
        topPos.copy(_v);
      }
    }
    topPos.z += ap.layoutData ? ap.layoutData.polyRadius * 0.15 : 0.1;
    return topPos;
  }

  // ── Raycaster — face hover drives face wisp, handle hover hint, box hover ──

  var hoveredHandleIdx = -1;
  var hoveredBoxHandleIdx = -1;
  var hoveredBox = false; // is mouse near aura box edge?
  var hoveredBoxPiece = null; // which piece's box is hovered
  var lastCanvasPointerTime = 0; // last pointermove on canvas
  var lastDocPointerTime = 0;    // last pointermove anywhere on page

  // Box handle drag state
  var dragBoxHandle = null;    // which box handle is being dragged
  var dragBoxStartMouse = { x: 0, y: 0 };
  var dragBoxBasePad = 0;      // padding value at drag start

  // Piece drag state — move the whole piece on the grid
  var dragPiece = null;
  var dragPieceStart = { x: 0, y: 0 };   // mouse start
  var dragPieceOrigin = { x: 0, y: 0 };  // piece worldPos at drag start
  var dragPlane = new THREE.Plane(new THREE.Vector3(0, 0, 1), 0); // z=0 plane
  var dragPlaneIntersect = new THREE.Vector3();

  // Project 3D → screen coords for proximity check
  var _projVec = new THREE.Vector3();
  function toScreen(pos3d) {
    _projVec.copy(pos3d);
    _projVec.project(camera);
    return { x: _projVec.x, y: _projVec.y };
  }

  function findNearestHandle(mx, my) {
    if (!activePiece) return -1;
    var bestIdx = -1, bestDist = 0.08;
    var _wpos = new THREE.Vector3();
    for (var i = 0; i < activePiece.mylarHandles.length; i++) {
      activePiece.mylarHandles[i].group.getWorldPosition(_wpos);
      var s = toScreen(_wpos);
      var dx = s.x - mx, dy = s.y - my;
      var d = Math.sqrt(dx * dx + dy * dy);
      if (d < bestDist) { bestDist = d; bestIdx = i; }
    }
    return bestIdx;
  }

  function boxCenter() {
    if (!activePiece) return new THREE.Vector3();
    var ab = activePiece.auraBox;
    return new THREE.Vector3(
      (ab.minX + ab.maxX) / 2,
      (ab.minY + ab.maxY) / 2,
      (ab.minZ + ab.maxZ) / 2
    );
  }

  function onMouseMove(e) {
    mouse.x = (e.clientX / window.innerWidth) * 2 - 1;
    mouse.y = -(e.clientY / window.innerHeight) * 2 + 1;
    lastCanvasPointerTime = performance.now();

    // Skip hover detection while dragging
    if (dragHandle || dragBoxHandle) return;

    // Hand/Deck hover — raycast against hudGroup hitboxes
    var oldHudHover = hoveredHudSlot;
    hoveredHudSlot = -1;
    if (handSlots.length > 0 || deckHudClone) {
      raycaster.setFromCamera(mouse, camera);
      var hudTargets = [];
      for (var hi = 0; hi < handSlots.length; hi++) {
        hudTargets.push(handSlots[hi].tileGroup.userData.hitbox);
      }
      if (deckHudClone) hudTargets.push(deckHudClone.userData.hitbox);
      var hudHits = raycaster.intersectObjects(hudTargets, false);
      if (hudHits.length > 0) {
        for (var hhi = 0; hhi < handSlots.length; hhi++) {
          if (hudHits[0].object === handSlots[hhi].tileGroup.userData.hitbox) {
            hoveredHudSlot = hhi;
            break;
          }
        }
        // Deck hover uses special index -2
        if (hoveredHudSlot < 0 && deckHudClone && hudHits[0].object === deckHudClone.userData.hitbox) {
          hoveredHudSlot = -2;
        }
      }
    }
    if (hoveredHudSlot >= 0) {
      renderer.domElement.style.cursor = 'pointer';
      return; // HUD hover takes priority — skip world hover
    } else if (oldHudHover >= 0) {
      renderer.domElement.style.cursor = '';
    }

    // Mylar handle hover — screen-space proximity (active piece only)
    var ap = activePiece;
    var newHandleIdx = (ap && ap.mylarHandles.length > 0) ? findNearestHandle(mouse.x, mouse.y) : -1;
    if (newHandleIdx !== hoveredHandleIdx) {
      if (hoveredHandleIdx >= 0 && ap && ap.mylarHandles[hoveredHandleIdx]) {
        ap.mylarHandles[hoveredHandleIdx].core.material.color.setHex(ap.mylarHandles[hoveredHandleIdx].color);
        ap.mylarHandles[hoveredHandleIdx].shell.material.opacity = 0.25;
        ap.mylarHandles[hoveredHandleIdx].light.intensity = 0.6;
      }
      hoveredHandleIdx = newHandleIdx;
      if (hoveredHandleIdx >= 0 && ap && ap.mylarHandles[hoveredHandleIdx]) {
        ap.mylarHandles[hoveredHandleIdx].core.material.color.setHex(HXC.num('grey-11', 0xffffff));
        ap.mylarHandles[hoveredHandleIdx].shell.material.opacity = 0.5;
        ap.mylarHandles[hoveredHandleIdx].light.intensity = 1.2;
      }
    }

    // Box handle hover — screen-space proximity
    var newBoxHandleIdx = hoveredHandleIdx >= 0 ? -1 : findNearestBoxHandle(mouse.x, mouse.y);
    if (newBoxHandleIdx !== hoveredBoxHandleIdx) {
      if (hoveredBoxHandleIdx >= 0 && ap && ap.auraBoxHandles[hoveredBoxHandleIdx]) {
        ap.auraBoxHandles[hoveredBoxHandleIdx].core.material.color.setHex(ap.auraBoxHandles[hoveredBoxHandleIdx].def.color);
        ap.auraBoxHandles[hoveredBoxHandleIdx].shell.material.opacity = 0.2;
        ap.auraBoxHandles[hoveredBoxHandleIdx].light.intensity = 0.4;
      }
      hoveredBoxHandleIdx = newBoxHandleIdx;
      if (hoveredBoxHandleIdx >= 0 && ap && ap.auraBoxHandles[hoveredBoxHandleIdx]) {
        ap.auraBoxHandles[hoveredBoxHandleIdx].core.material.color.setHex(HXC.num('grey-11', 0xffffff));
        ap.auraBoxHandles[hoveredBoxHandleIdx].shell.material.opacity = 0.5;
        ap.auraBoxHandles[hoveredBoxHandleIdx].light.intensity = 1.0;
      }
    }
    renderer.domElement.style.cursor = (hoveredHandleIdx >= 0 || hoveredBoxHandleIdx >= 0) ? 'grab' : '';

    // Combined hover: raycast faces + aura box + placeholders across ALL pieces
    raycaster.setFromCamera(mouse, camera);

    // Build raycast targets from all pieces
    var allTargets = [];
    for (var pi = 0; pi < pieces.length; pi++) {
      var pp = pieces[pi];
      for (var fi = 0; fi < pp.faceMeshes.length; fi++) allTargets.push(pp.faceMeshes[fi]);
      pp.auraBoxGroup.traverse(function(obj) { if (obj.userData.isAuraHit) allTargets.push(obj); });
      pp.placeholderGroup.traverse(function(obj) { if (obj.userData.isPlaceholderHit) allTargets.push(obj); });
    }

    var hits = raycaster.intersectObjects(allTargets, false);
    var hitFace = null, hitBox = null, hitPlaceholder = null;
    var _camDir = new THREE.Vector3();
    camera.getWorldDirection(_camDir);
    for (var hi = 0; hi < hits.length; hi++) {
      var ud = hits[hi].object.userData;
      if (ud.faceIdx !== undefined && !hitFace) {
        // When folded (3D die), only accept front-facing faces
        // (face normal pointing toward camera, not away)
        var ownerPiece = ud.piece;
        if (ownerPiece && ownerPiece.foldProgress > 0.3) {
          var faceNormal = hits[hi].face ? hits[hi].face.normal.clone() : null;
          if (faceNormal) {
            faceNormal.transformDirection(hits[hi].object.matrixWorld);
            var dot = faceNormal.dot(_camDir);
            // dot < 0 means normal faces camera (front face); skip back-facing
            if (dot > 0.1) continue;
          }
        }
        hitFace = hits[hi];
      }
      else if (ud.isAuraHit && !hitBox) hitBox = hits[hi];
      else if (ud.isPlaceholderHit && !hitPlaceholder) hitPlaceholder = hits[hi];
    }

    // Check wisp hitbox hover for cursor
    var hoveringWisp = false;
    if (faceWisp && faceWisp.engaged && faceWisp.hitbox) {
      var wispHits = raycaster.intersectObject(faceWisp.hitbox, false);
      hoveringWisp = wispHits.length > 0;
    }

    // Face takes priority — hover highlights but does NOT switch active piece
    if (hitFace) {
      var hitPiece = hitFace.object.userData.piece;
      // Only interact with faces on the active piece
      if (hitPiece && hitPiece !== activePiece) {
        hitFace = null;
      }
    }
    if (hitFace) {
      var hitPiece = hitFace.object.userData.piece;
      var faceIdx = hitFace.object.userData.faceIdx;
      // In stack mode, resolve face by Z-height since faces overlap
      if (activePiece && activePiece.stackProgress > 0.5 && activePiece._stackTransforms) {
        var hitLocal = hitFace.point.clone();
        activePiece.root.updateWorldMatrix(true, false);
        var invMat = new THREE.Matrix4().copy(activePiece.root.matrixWorld).invert();
        hitLocal.applyMatrix4(invMat);
        var bestDist = Infinity;
        for (var sfi = 0; sfi < activePiece.faceMeshes.length; sfi++) {
          var sfIdx = activePiece.faceMeshes[sfi].userData.faceIdx;
          var sxf = activePiece._stackTransforms[sfIdx];
          if (!sxf) continue;
          var dz = Math.abs(hitLocal.z - sxf.stackCenter.z);
          if (dz < bestDist) { bestDist = dz; faceIdx = sfIdx; }
        }
      }
      if (faceIdx !== hoveredFace && activePiece && activePiece.layoutData) {
        hoveredFace = faceIdx;
        if (hoveredBox) { hoveredBox = false; if (faceWisp) faceWisp.shell.material.color.setHex(getFaceWispIdleColor()); }
        // Only engage wisp if this face has content
        var hasFaceContent = activePiece.faceCards && activePiece.faceCards[faceIdx] && activePiece.faceCards[faceIdx].title;
        if (faceWisp && hasFaceContent) {
          wispCancelDisengage(); // re-engaged, cancel pending fly-away
          setFaceWispTarget(wispTargetForFace(faceIdx));
          faceWisp.engaged = true;
          faceWisp.engageType = activePiece.foldProgress > 0.01 ? 'solid' : 'face';
        } else if (faceWisp && !hasFaceContent) {
          // No content — delayed disengage
          hoveredFace = -1;
          wispDisengage();
        }
      }
      if (hoveringWisp) renderer.domElement.style.cursor = 'pointer';
    } else if (hitBox || hitPlaceholder) {
      var hitPiece2 = (hitBox || hitPlaceholder).object.userData.piece;
      // Don't switch on hover — click only. But wisp flies to the HOVERED piece's box.
      var wispPiece = hitPiece2 || activePiece;
      if (!hoveredBox || hoveredBoxPiece !== wispPiece) {
        // Dim previous hovered box
        if (hoveredBoxPiece && hoveredBoxPiece._placeholderFill) {
          hoveredBoxPiece._placeholderFill.material.opacity = 0.04;
        }
        wispCancelDisengage();
        hoveredBox = true;
        hoveredBoxPiece = wispPiece;
        // Glow the hovered box
        if (wispPiece) {
          wispPiece.placeholderGroup.traverse(function(obj) {
            if (obj.isMesh && obj.material && obj.material.opacity !== undefined && !obj.userData.isPlaceholderHit) {
              wispPiece._placeholderFill = obj;
              obj.material.opacity = 0.12; // brighten fill
            }
          });
        }
        hoveredFace = -1;
        if (faceWisp && wispPiece) {
          var ab = wispPiece.auraBox;
          var bc = new THREE.Vector3(
            (ab.minX + ab.maxX) / 2 + wispPiece.worldPos.x,
            (ab.maxY || 1) + wispPiece.worldPos.y,
            (ab.minZ + ab.maxZ) / 2
          );
          bc.y += wispPiece.layoutData ? wispPiece.layoutData.polyRadius * 0.12 : 0.08;
          setFaceWispTarget(bc);
          faceWisp.engaged = true;
          faceWisp.engageType = 'box';
          faceWisp.shell.material.color.setHex(wispPiece.auraLocked ? HXC.num('grey-10', 0xE1E1E1) : HXC.num('grey-8', 0xA7A7A7));
        }
      }
      if (hoveredHandleIdx < 0) renderer.domElement.style.cursor = 'pointer';
    } else {
      if (hoveredBox || hoveredFace !== -1) {
        // Dim the previously hovered box
        if (hoveredBoxPiece && hoveredBoxPiece._placeholderFill) {
          hoveredBoxPiece._placeholderFill.material.opacity = 0.04;
        }
        hoveredBox = false;
        hoveredBoxPiece = null;
        hoveredFace = -1;
        wispDisengage();
      }
    }
  }

  // Use pointermove for ALL hover (consistent with pointer events)
  renderer.domElement.addEventListener('pointermove', onMouseMove);
  // Track pointer movement at document level to detect DOM overlays stealing events
  document.addEventListener('pointermove', function() {
    lastDocPointerTime = performance.now();
  });

  // ── Handle drag ──

  var dragHandle = null;
  var dragStartY = 0;
  var dragBaseZ = 0;

  function updateLabelTexture(sprite, axis, dir, offset) {
    var ac = AXIS_COLORS[axis];
    var lc = document.createElement('canvas');
    lc.width = 128; lc.height = 64;
    var lctx = lc.getContext('2d');
    lctx.fillStyle = ac.label;
    lctx.globalAlpha = dir > 0 ? 1.0 : 0.6;
    lctx.font = 'bold 36px "hanken-grotesk", sans-serif';
    lctx.textAlign = 'center';
    lctx.textBaseline = 'middle';
    var posVal = Math.abs(offset);
    var posStr = posVal < 1 ? posVal.toFixed(2) : posVal < 10 ? posVal.toFixed(1) : Math.round(posVal).toString();
    lctx.fillText(ac.name + (dir > 0 ? '+' : '-') + posStr, 64, 32);
    if (sprite.material.map) sprite.material.map.dispose();
    sprite.material.map = new THREE.CanvasTexture(lc);
    sprite.material.needsUpdate = true;
  }

  function moveMylarSheet(level, dir, axis, newOffset) {
    if (!activePiece) return;
    activePiece.mylarGroup.traverse(function(child) {
      if (child.userData && child.userData.mylarLevel === level &&
          child.userData.mylarDir === dir && child.userData.mylarAxis === axis) {
        if (child.isSprite) {
          // Label sprite — update position AND text
          if (axis === 'z') child.position.z = newOffset;
          else if (axis === 'y') child.position.y = newOffset;
          else if (axis === 'x') child.position.x = newOffset;
          updateLabelTexture(child, axis, dir, newOffset);
        } else if (child.isMesh) {
          child.position.z = newOffset; // z in local space (rotation handles world axis)
        } else {
          child.position.z = newOffset - child.userData.baseOffset;
        }
      }
    });
  }



  function applyNetRotation(piece) {
    var p = piece || activePiece;
    if (!p) return;
    var rx = p.netRotation.x * Math.PI / 180;
    var ry = p.netRotation.y * Math.PI / 180;
    var rz = p.netRotation.z * Math.PI / 180;
    p.netGroup.rotation.set(rx, ry, rz);
    p.incircleGroup.rotation.set(rx, ry, rz);
    p.mylarGroup.rotation.set(rx, ry, rz);
  }






  function rollFace(dir) {
    var ap = activePiece;
    if (!ap || !ap.currentSolid) return;
    var nFaces = ap.currentSolid.face_indices.length;
    if (ap.selectedFace < 0) {
      ap.selectedFace = 0;
    } else {
      ap.selectedFace = (ap.selectedFace + dir + nFaces) % nFaces;
    }
    highlightSelectedFace(ap);
    // Update 3D face card if active
    if (ap._activeCard) {
      buildFaceCard3D(ap, ap.selectedFace);
      if (ap._activeCard) ap._activeCard.fadeIn = 1; // instant show for cycling
    }
    if (ui.getThingWindowVisible()) updateThingWindow();
    // When folded, rotate the die so the selected face points up
    if (ap.foldProgress > 0.9 && ap._solidTransforms && ap._solidTransforms[ap.selectedFace]) {
      rotateFaceUp(ap, ap.selectedFace);
    }
  }

  // Smoothly rotate the folded die so a given face points upward (Z+)
  function rotateFaceUp(piece, faceIdx) {
    if (!piece._solidTransforms || !piece._solidTransforms[faceIdx]) return;
    var xf = piece._solidTransforms[faceIdx];
    // Current net rotation
    var currentQuat = piece.netGroup.quaternion.clone();
    // Face normal in current orientation
    var faceNormal = new THREE.Vector3(0, 0, 1).applyQuaternion(xf.rotation).applyQuaternion(currentQuat);
    var up = new THREE.Vector3(0, 0, 1);
    // Rotation to bring face normal to point up
    var correction = new THREE.Quaternion().setFromUnitVectors(faceNormal, up);
    var targetQuat = currentQuat.clone().premultiply(correction);
    // Animate the rotation
    piece._faceUpAnim = {
      startQuat: currentQuat,
      targetQuat: targetQuat,
      progress: 0
    };
  }

  function highlightSelectedFace(piece) {
    if (!piece || !piece.faceMeshes.length) return;
    var sf = piece.selectedFace;
    var solid = piece.currentSolid;
    var baseColor = getPieceColor(piece);
    var adj = solid ? solid.face_adjacency : null;
    // Build neighbor set
    var neighbors = {};
    if (sf >= 0 && adj && adj[sf]) {
      for (var ai = 0; ai < adj[sf].length; ai++) {
        var n = adj[sf][ai];
        neighbors[typeof n === 'object' ? n.neighbor : n] = true;
      }
    }

    for (var mi = 0; mi < piece.faceMeshes.length; mi++) {
      var mesh = piece.faceMeshes[mi];
      var fi = mesh.userData.faceIdx;
      var isFilled = mesh.userData.filled !== false;
      var t = piece.faceMeshes.length > 1 ? fi / (piece.faceMeshes.length - 1) : 0.5;
      var c = new THREE.Color(baseColor);
      c.offsetHSL(0, 0, (t - 0.5) * 0.15);

      if (sf < 0) {
        // No selection — default look
        mesh.material.emissive = isFilled ? c.clone() : new THREE.Color(HXC.num('grey-0', 0x000000));
        mesh.material.emissiveIntensity = isFilled ? 0.25 : 0.0;
        mesh.material.opacity = isFilled ? 0.85 : 0.15;
      } else if (fi === sf) {
        // Selected face: bright glow
        mesh.material.emissive = c.clone();
        mesh.material.emissiveIntensity = 0.7;
        mesh.material.opacity = 1.0;
      } else if (neighbors[fi]) {
        // Neighbor: subtle glow
        mesh.material.emissive = c.clone();
        mesh.material.emissiveIntensity = 0.2;
        mesh.material.opacity = 0.8;
      } else {
        // Unrelated: dim
        mesh.material.emissive = new THREE.Color(HXC.num('grey-0', 0x000000));
        mesh.material.emissiveIntensity = 0;
        mesh.material.opacity = isFilled ? 0.35 : 0.1;
      }
    }
  }

  // ── Smash: reveal sub-dice in place (explode a die into its face-children) ──
  function getSmashDepth(piece) {
    var depth = 0;
    var p = piece._smashParent;
    while (p) { depth++; p = p._smashParent; }
    return depth;
  }

  // ── hc-001/hc-002: NavigationLevel constants ──
  var NAV_LEVEL_ORDER  = ['array', 'hc', 'cube', 'cluster', 'set', 'node'];
  var NAV_LEVEL_COLORS = { array:HXC.num('grey-11', 0xFFFFFF), hc:HXC.num('grey-6', 0x707070), cube:HXC.num('grey-7', 0x8B8B8B), cluster:HXC.num('grey-8', 0xA7A7A7), set:HXC.num('grey-7', 0x8B8B8B), node:HXC.num('grey-7', 0x8B8B8B) };
  var NAV_LEVEL_NAMES  = { array:'Array', hc:'HexCube', cube:'Cube', cluster:'Cluster', set:'Set', node:'Node' };
  var CUBE_SOLID_IDX   = 1; // [Tetra(0), Cube(1), Octa(2), Dodeca(3), Icosa(4)]

  function smashHexcube(piece) {
    var curIdx   = NAV_LEVEL_ORDER.indexOf(piece.navLevel || 'array');
    var nextLevel = NAV_LEVEL_ORDER[Math.min(curIdx + 1, NAV_LEVEL_ORDER.length - 1)];
    var childColor = NAV_LEVEL_COLORS[nextLevel];
    var spacing    = (piece.pieceScale || 1) * 4.5;
    var childScale = (piece.pieceScale || 1) * 0.9;
    var parentPos  = piece.root.position.clone();
    var state = (typeof hexcube !== 'undefined') ? (hexcube.state || 0) : 0;
    piece._smashChildren = [];
    window.CS.colors.GLOB_COLORS['NavCube_' + nextLevel] = childColor;
    for (var dy = 1; dy >= -1; dy--) {
      for (var dx = -1; dx <= 1; dx++) {
        var child = createPiece(nextPieceId++);
        child.navLevel  = nextLevel;
        child.navPos    = [dx, dy];
        child.label     = NAV_LEVEL_NAMES[nextLevel] + (dx >= 0 ? '+' : '') + dx + ',' + (dy >= 0 ? '+' : '') + dy;
        child.globType  = 'NavCube_' + nextLevel;
        child.solidIdx  = CUBE_SOLID_IDX;
        child.renderTier = 'box';
        child.viewMode  = 'closed';
        child.isNavChild = true;
        child._navParent = piece;
        child.worldPos.x = parentPos.x + dx * spacing;
        child.worldPos.y = 0;
        child.root.position.set(child.worldPos.x, 0, parentPos.z + dy * spacing + state * spacing * 0.3);
        scene.add(child.root);
        pieces.push(child);
        bus.emit('piecesChanged', pieces); csState.pieces = pieces;
        setPieceScale(child, childScale);
        loadPieceContent(child, CUBE_SOLID_IDX);
        // Add level label
        var lc = document.createElement('canvas');
        lc.width = 128; lc.height = 32;
        var lctx = lc.getContext('2d');
        lctx.fillStyle = '#' + childColor.toString(16).padStart(6,'0');
        lctx.font = '10px monospace';
        lctx.textAlign = 'center';
        lctx.fillText(dx + ',' + dy, 64, 20);
        var ltex = new THREE.CanvasTexture(lc);
        var lsp = new THREE.Sprite(new THREE.SpriteMaterial({ map: ltex, transparent: true, depthTest: false }));
        lsp.scale.set(0.8, 0.2, 1);
        lsp.position.set(0, 0.8, 0);
        lsp.renderOrder = 7;
        child.root.add(lsp);
        piece._smashChildren.push(child);
      }
    }
    if (!piece._smashLines) piece._smashLines = [];
    piece._smashChildren.forEach(function(ch) {
      var lg = new THREE.BufferGeometry().setFromPoints([parentPos, ch.root.position.clone()]);
      var lm = new THREE.LineBasicMaterial({ color: childColor, transparent: true, opacity: 0.25, depthTest: false });
      var ln = new THREE.Line(lg, lm); ln.renderOrder = 1;
      scene.add(ln); piece._smashLines.push(ln);
    });
    piece._floatTarget = 3.0; piece._floatPhase = Math.random() * Math.PI * 2;
    console.log('◇ HexCube smash: ' + piece.navLevel + ' → ' + nextLevel + ' (9, state=' + state + ')');
    updateThingWindow();
  }

  function spawnNavDie(opts) {
    opts = opts || {};
    var nlevel = opts.level || 'array';
    window.CS.colors.GLOB_COLORS['NavCube_' + nlevel] = NAV_LEVEL_COLORS[nlevel];
    var piece = createPiece(nextPieceId++);
    piece.navLevel  = nlevel;
    piece.navPos    = opts.pos || [0,0];
    piece.label     = NAV_LEVEL_NAMES[nlevel] + ' Die';
    piece.globType  = 'NavCube_' + nlevel;
    piece.solidIdx  = CUBE_SOLID_IDX;
    piece.renderTier = 'box';
    piece.viewMode  = 'closed';
    piece.worldPos.x = opts.x || 0;
    piece.worldPos.y = 0;
    piece.root.position.set(piece.worldPos.x, 0, 0);
    scene.add(piece.root);
    pieces.push(piece);
    bus.emit('piecesChanged', pieces); csState.pieces = pieces;
    setPieceScale(piece, opts.scale || 1.0);
    loadPieceContent(piece, CUBE_SOLID_IDX);
    // Level label
    var lc = document.createElement('canvas');
    lc.width = 256; lc.height = 48;
    var lctx = lc.getContext('2d');
    var nlColor = '#' + NAV_LEVEL_COLORS[nlevel].toString(16).padStart(6,'0');
    lctx.fillStyle = nlColor; lctx.font = 'bold 14px monospace'; lctx.textAlign = 'center';
    lctx.fillText(NAV_LEVEL_NAMES[nlevel].toUpperCase() + ' DIE', 128, 22);
    lctx.fillStyle = HXC.rgba('grey-11', 0.5, [255,255,255]); lctx.font = '10px monospace';
    lctx.fillText('smash → 3×3 children', 128, 38);
    var ltex = new THREE.CanvasTexture(lc);
    var lsp = new THREE.Sprite(new THREE.SpriteMaterial({ map: ltex, transparent: true, depthTest: false }));
    lsp.scale.set(1.6, 0.35, 1); lsp.position.set(0, 1.2, 0); lsp.renderOrder = 7;
    piece.root.add(lsp);
    activePieceIdx = pieces.length - 1;
    console.log('◇ Spawned nav die: ' + nlevel);
    updateThingWindow();
    return piece;
  }

  function smashDie(piece) {
    if (!piece || !piece.currentSolid) return;
    // hc-001: HexCube nav pieces use recursive 3x3 grid smash
    if (piece.navLevel) { smashHexcube(piece); return; }
    // sc-001: Container dies (Grimoire, Play) reveal pre-stored hidden children
    if (piece._smashChildren && piece._smashChildren.length > 0 && !piece._containerSmashed) {
      piece._containerSmashed = true;
      var spacing = (piece.pieceScale || 1) * 3.5;
      var parentPos = piece.root.position.clone();
      piece._smashChildren.forEach(function(ch, i) {
        ch.root.visible = true;
        // Fan out children around parent using golden angle
        var angle = i * 2.3998277;
        var r = spacing * (1 + i * 0.15);
        ch.worldPos.x = parentPos.x + Math.cos(angle) * r;
        ch.worldPos.y = 0;
        ch.root.position.set(ch.worldPos.x, 0, parentPos.z + Math.sin(angle) * r);
        // Draw line from container to child
        var lineGeo = new THREE.BufferGeometry().setFromPoints([parentPos, ch.root.position.clone()]);
        var lineMat = new THREE.LineBasicMaterial({ color: HXC.num('grey-5', 0x565656), transparent: true, opacity: 0.25, depthTest: false });
        var line = new THREE.Line(lineGeo, lineMat);
        line.renderOrder = 1;
        scene.add(line);
        if (!piece._smashLines) piece._smashLines = [];
        piece._smashLines.push(line);
      });
      piece._floatTarget = 2.5;
      piece._floatPhase = Math.random() * Math.PI * 2;
      console.log('◇ Container smash: ' + piece.label + ' revealed ' + piece._smashChildren.length + ' children');
      updateThingWindow();
      return;
    }
    // Each face becomes a child die — spawn sub-dice around the parent
    var nFaces = piece.currentSolid.face_indices.length;
    var parentPos = piece.root.position.clone();
    var subScale = (piece.pieceScale || 1) * 0.5;
    var radius = (piece.currentSolid.circumradius || 1) * (piece.pieceScale || 1) * 2.5; // wider spacing for closed boxes

    piece._smashChildren = [];
    for (var fi = 0; fi < nFaces; fi++) {
      // Spawn a tetrahedron child for each face
      var angle = (fi / nFaces) * Math.PI * 2;
      var child = createPiece(nextPieceId++);
      child.label = (piece.label || 'Die') + ' F' + (fi + 1);
      child.globType = 'SmashChild';
      child.globData = { parentId: piece.id, faceIdx: fi };
      child.isSmashChild = true;
      child._smashParent = piece;
      child.renderTier = 'box';
      child.viewMode = 'closed';
      scene.add(child.root);
      pieces.push(child);
      bus.emit('piecesChanged', pieces); csState.pieces = pieces;
      setPieceScale(child, subScale);
      // Position around parent in a circle (children stay low)
      child.worldPos.x = parentPos.x + Math.cos(angle) * radius;
      child.worldPos.y = parentPos.y + Math.sin(angle) * radius;
      child.root.position.set(child.worldPos.x, child.worldPos.y, 0);
      // Copy face card if available
      if (piece.faceCards && piece.faceCards[fi]) {
        child.faceCards = [piece.faceCards[fi]];
      }
      loadPieceContent(child, 0); // tetrahedra as sub-dice
      piece._smashChildren.push(child);
    }

    // Draw lines from parent to each child
    if (!piece._smashLines) piece._smashLines = [];
    for (var li = 0; li < piece._smashChildren.length; li++) {
      var ch = piece._smashChildren[li];
      var lineGeo = new THREE.BufferGeometry().setFromPoints([parentPos, ch.root.position.clone()]);
      var lineMat = new THREE.LineBasicMaterial({ color: getPieceColor(piece), transparent: true, opacity: 0.3, depthTest: false });
      var line = new THREE.Line(lineGeo, lineMat);
      line.renderOrder = 1;
      scene.add(line);
      piece._smashLines.push(line);
    }

    // ── Antigravity: parent floats upward ──
    var depth = getSmashDepth(piece);
    piece._floatTarget = (depth + 1) * PHI * 2.0; // golden ratio height per depth
    piece._floatPhase = Math.random() * Math.PI * 2;

    console.log('\u25c9 Smashed ' + piece.label + ' into ' + nFaces + ' sub-dice (float: ' + piece._floatTarget.toFixed(1) + ')');
    updateThingWindow();
  }

  // Spawn a HexCube navigation die at Array level (hc-001 entry point)
  
  function enterDie(piece) {
    if (!piece) return;

    // If piece has smash children, enter them
    var children = piece._smashChildren || [];
    if (children.length === 0) {
      // Smash first, then enter
      smashDie(piece);
      children = piece._smashChildren || [];
    }

    // Hide all other pieces
    enteredDie = piece;
    enteredHiddenPieces = [];
    for (var pi = 0; pi < pieces.length; pi++) {
      var p = pieces[pi];
      if (p === piece || children.indexOf(p) >= 0) continue;
      if (p.root.visible) {
        p.root.visible = false;
        enteredHiddenPieces.push(p);
      }
    }

    // Focus on children
    if (children.length > 0) {
      ui.setThingWindowPieces(children.slice());
      switchActivePiece(children[0]);
    }

    console.log('\u25b6 Entered ' + piece.label + ' (' + children.length + ' sub-dice)');
    updateThingWindow();
  }

  // Exit entered die — restore hidden pieces
  function exitEnteredDie() {
    if (!enteredDie) return;
    for (var pi = 0; pi < enteredHiddenPieces.length; pi++) {
      enteredHiddenPieces[pi].root.visible = true;
    }
    switchActivePiece(enteredDie);
    ui.setThingWindowPieces([enteredDie]);
    console.log('\u25c0 Exited ' + enteredDie.label);
    enteredDie = null;
    enteredHiddenPieces = [];
    updateThingWindow();
  }

  // ── Gaze: show gem dice — a die whose faces represent the Thing's gem values ──
  function gazeDie(piece) {
    if (!piece || !piece.globData) {
      console.log('\u25c7 No gem data to gaze');
      return;
    }

    // Collect gem keys from globData
    var gems = [];
    var gd = piece.globData;
    var gemNames = ['onyx', 'ruby', 'sapphire', 'emerald', 'amethyst', 'citrine', 'topaz', 'pearl', 'obsidian', 'diamond'];
    for (var gi = 0; gi < gemNames.length; gi++) {
      var gn = gemNames[gi];
      if (gd[gn] !== undefined && gd[gn] !== null) {
        var val = typeof gd[gn] === 'object' ? JSON.stringify(gd[gn]).substring(0, 60) : String(gd[gn]);
        gems.push({ name: gn, value: val });
      }
    }
    if (gems.length === 0) {
      console.log('\u25c7 No gems found on this Thing');
      return;
    }

    // Find or create gem die for this piece
    if (piece._gemDie) {
      // Toggle — remove existing gem die
      scene.remove(piece._gemDie.root);
      var gIdx = pieces.indexOf(piece._gemDie);
      if (gIdx >= 0) { pieces.splice(gIdx, 1); bus.emit('piecesChanged', pieces); csState.pieces = pieces; }
      piece._gemDie = null;
      console.log('\u25c7 Gem gaze closed');
      updateThingWindow();
      return;
    }

    // Spawn gem die — solid chosen by gem count
    var solidIdx = bestSolidForFaces(gems.length);
    var gemPiece = createPiece(nextPieceId++);
    gemPiece.label = '\u25c7 ' + (piece.label || 'Die') + ' Gems';
    gemPiece.globType = 'GemGaze';
    gemPiece.globData = { parentId: piece.id };
    gemPiece.isGemGaze = true;
    gemPiece._gazeParent = piece;
    gemPiece.renderTier = 'box';
    gemPiece.viewMode = 'closed';
    scene.add(gemPiece.root);
    pieces.push(gemPiece);
    bus.emit('piecesChanged', pieces); csState.pieces = pieces;
    setPieceScale(gemPiece, (piece.pieceScale || 1) * 0.7);

    // Position next to parent
    gemPiece.worldPos.x = piece.root.position.x + 3;
    gemPiece.worldPos.y = piece.root.position.y;
    gemPiece.root.position.set(gemPiece.worldPos.x, gemPiece.worldPos.y, 0);

    // Face cards from gem values
    gemPiece.faceCards = [];
    for (var gfi = 0; gfi < gems.length; gfi++) {
      gemPiece.faceCards.push({
        title: gems[gfi].name,
        body: gems[gfi].value,
        ruby: ''
      });
    }

    loadPieceContent(gemPiece, solidIdx);
    piece._gemDie = gemPiece;
    console.log('\u25c7 Gem gaze: ' + gems.length + ' gems \u2192 ' + SOLIDS[solidIdx].name);
    updateThingWindow();
  }

  // ── Click — handle drag OR face click → hovercard ──
  // No stopPropagation / preventDefault — these kill pointer events in WebKit

  var clickTarget = null; // { type: 'face'|'handle'|'box', idx: number, shift: bool }
  var dragMoved = false;

  var dragScreenDir = { x: 0, y: 1 };
  var dragStartMouse = { x: 0, y: 0 };

  renderer.domElement.addEventListener('pointerdown', function(e) {
    if (e.button !== 0) return;
    dragMoved = false;
    var mx = (e.clientX / window.innerWidth) * 2 - 1;
    var my = -(e.clientY / window.innerHeight) * 2 + 1;

    // Hand tile click?
    if (hoveredHudSlot >= 0 && handSlots[hoveredHudSlot]) {
      var handSlot = handSlots[hoveredHudSlot];
      if (e.shiftKey) {
        // Shift+click = remove from hand
        removeFromHand(hoveredHudSlot);
      } else {
        // Click = toggle card reveal (or focus source die)
        handSlot.revealed = !handSlot.revealed;
        if (handSlot.revealed && handSlot.faceCard) {
          // Build card sprite above tile
          var cardCanvas = buildFaceCardCanvas(handSlot.sourcePiece, handSlot.faceIdx);
          if (cardCanvas) {
            var ctex = new THREE.CanvasTexture(cardCanvas);
            var cmat = new THREE.SpriteMaterial({ map: ctex, transparent: true, opacity: 0.95, depthTest: false });
            var csprite = new THREE.Sprite(cmat);
            var aspect = cardCanvas.width / cardCanvas.height;
            csprite.scale.set(0.6 * aspect, 0.6, 1);
            csprite.position.copy(handSlot.tileGroup.position);
            csprite.position.y += 0.55;
            csprite.renderOrder = 55;
            hudGroup.add(csprite);
            handSlot.cardSprite = csprite;
          }
        } else if (!handSlot.revealed && handSlot.cardSprite) {
          hudGroup.remove(handSlot.cardSprite);
          if (handSlot.cardSprite.material.map) handSlot.cardSprite.material.map.dispose();
          handSlot.cardSprite.material.dispose();
          handSlot.cardSprite = null;
        }
      }
      return;
    }
    // Deck click = draw
    if (hoveredHudSlot === -2 && deckPiece) {
      drawFromDeck();
      return;
    }

    // Mylar handle?
    var idx = findNearestHandle(mx, my);
    if (idx >= 0 && activePiece && activePiece.mylarHandles[idx]) {
      clickTarget = { type: 'handle', idx: idx };
      dragHandle = activePiece.mylarHandles[idx];
      dragBaseZ = dragHandle.sheetZ;
      dragStartMouse.x = e.clientX;
      dragStartMouse.y = e.clientY;

      // Project handle's axis onto screen for drag direction (world space)
      var wpos = new THREE.Vector3();
      dragHandle.group.getWorldPosition(wpos);
      var s0 = toScreen(wpos);
      var step = wpos.clone();
      if (dragHandle.axis === 'z') step.z += dragHandle.dir * 0.1;
      else if (dragHandle.axis === 'y') step.y += dragHandle.dir * 0.1;
      else if (dragHandle.axis === 'x') step.x += dragHandle.dir * 0.1;
      var s1 = toScreen(step);
      var dx = (s1.x - s0.x) * window.innerWidth * 0.5;
      var dy = (s1.y - s0.y) * window.innerHeight * 0.5;
      var len = Math.sqrt(dx * dx + dy * dy);
      dragScreenDir.x = len > 0.1 ? dx / len : 0;
      dragScreenDir.y = len > 0.1 ? dy / len : -1;

      if (controls) controls.enableRotate = false;
      if (controls) controls.enablePan = false;
      return;
    }

    // Box handle? (for padding drag)
    var bIdx = findNearestBoxHandle(mx, my);
    if (bIdx >= 0 && activePiece && activePiece.auraBoxHandles[bIdx]) {
      clickTarget = { type: 'boxhandle', idx: bIdx };
      dragBoxHandle = activePiece.auraBoxHandles[bIdx];
      dragBoxBasePad = activePiece.auraPadding[dragBoxHandle.def.key];
      dragBoxStartMouse.x = e.clientX;
      dragBoxStartMouse.y = e.clientY;

      // Project handle's axis onto screen for drag direction (world space)
      var bwpos = new THREE.Vector3();
      dragBoxHandle.group.getWorldPosition(bwpos);
      var bs0 = toScreen(bwpos);
      var bstep = bwpos.clone();
      if (dragBoxHandle.def.axis === 'x') bstep.x += dragBoxHandle.def.dir * 0.1;
      else if (dragBoxHandle.def.axis === 'y') bstep.y += dragBoxHandle.def.dir * 0.1;
      else if (dragBoxHandle.def.axis === 'z') bstep.z += dragBoxHandle.def.dir * 0.1;
      var bs1 = toScreen(bstep);
      var bdx = (bs1.x - bs0.x) * window.innerWidth * 0.5;
      var bdy = (bs1.y - bs0.y) * window.innerHeight * 0.5;
      var blen = Math.sqrt(bdx * bdx + bdy * bdy);
      dragScreenDir.x = blen > 0.1 ? bdx / blen : 0;
      dragScreenDir.y = blen > 0.1 ? bdy / blen : -1;

      if (controls) controls.enableRotate = false;
      if (controls) controls.enablePan = false;
      return;
    }

    // Wisp click check — raycast against wisp hitbox first
    // Works on face engage, box engage, AND box-retreat (she's still there, still clickable)
    if (faceWisp && faceWisp.engaged) {
      var wmx = (e.clientX / window.innerWidth) * 2 - 1;
      var wmy = -(e.clientY / window.innerHeight) * 2 + 1;
      raycaster.setFromCamera({ x: wmx, y: wmy }, camera);
      var wispHits = raycaster.intersectObject(faceWisp.hitbox, false);
      if (wispHits.length > 0) {
        var wispIdx = hoveredFace >= 0 ? hoveredFace : (activePiece ? activePiece.selectedFace : -1);
        console.log('⚡ Wisp hitbox hit on pointerdown, face=' + wispIdx + ' engageType=' + faceWisp.engageType);
        clickTarget = { type: 'wisp', idx: wispIdx, engageType: faceWisp.engageType, shift: e.shiftKey && window.hexInputMode === 'world' };
        wispCancelDisengage(); // She was clicked — stop retreating
        return;
      }
      if (hoveredFace >= 0) {
        clickTarget = { type: 'face', idx: hoveredFace, shift: e.shiftKey && window.hexInputMode === 'world' };
      }
    }
    if (!clickTarget && activePiece) {
      // Raycast to check if clicking on any piece surface (mylar, face, box, placeholder)
      var rmx = (e.clientX / window.innerWidth) * 2 - 1;
      var rmy = -(e.clientY / window.innerHeight) * 2 + 1;
      raycaster.setFromCamera({ x: rmx, y: rmy }, camera);
      var surfaceTargets = [];
      for (var si = 0; si < pieces.length; si++) {
        var sp = pieces[si];
        // Mylar sheets (only active piece has them)
        sp.mylarGroup.traverse(function(obj) { if (obj.isMesh) surfaceTargets.push(obj); });
        // Aura box / placeholder (NOT face meshes — those are interactive)
        sp.auraBoxGroup.traverse(function(obj) { if (obj.isMesh) surfaceTargets.push(obj); });
        sp.placeholderGroup.traverse(function(obj) { if (obj.isMesh) surfaceTargets.push(obj); });
      }
      var surfHits = raycaster.intersectObjects(surfaceTargets, false);
      if (surfHits.length > 0) {
        // Find which piece was hit
        var hitPiece = null;
        for (var sh = 0; sh < surfHits.length; sh++) {
          var ho = surfHits[sh].object;
          if (ho.userData && ho.userData.piece) { hitPiece = ho.userData.piece; break; }
          // Walk up to find piece root
          var par = ho.parent;
          while (par) {
            for (var pk = 0; pk < pieces.length; pk++) {
              if (par === pieces[pk].root || par === pieces[pk].mylarGroup ||
                  par === pieces[pk].netGroup || par === pieces[pk].auraBoxGroup ||
                  par === pieces[pk].placeholderGroup) {
                hitPiece = pieces[pk]; break;
              }
            }
            if (hitPiece) break;
            par = par.parent;
          }
          if (hitPiece) break;
        }
        if (hitPiece) {
          var isShiftSelect = e.shiftKey && window.hexInputMode === 'world';
          // Don't switch active piece on pointerdown — defer to pointerup
          // so dragging a box doesn't open it
          clickTarget = { type: 'box', idx: 0, shift: isShiftSelect, hitPiece: hitPiece };
          // Drag piece: available unless position-locked (fire+L)
          if (!hitPiece._positionLocked) {
            dragPiece = hitPiece;
            dragPieceStart.x = e.clientX;
            dragPieceStart.y = e.clientY;
            dragPieceOrigin.x = hitPiece.worldPos.x;
            dragPieceOrigin.y = hitPiece.worldPos.y;
          }
        }
      } else {
        clickTarget = null;
        collapseDeckStack();
      }
    } else {
      clickTarget = null;
      collapseDeckStack();
    }
  });

  renderer.domElement.addEventListener('pointermove', function(e) {
    // Mylar handle drag
    if (dragHandle) {
      var mdx = e.clientX - dragStartMouse.x;
      var mdy = e.clientY - dragStartMouse.y;
      var dist = Math.sqrt(mdx * mdx + mdy * mdy);
      if (dist < 4) return;

      dragMoved = true;
      renderer.domElement.style.cursor = 'grabbing';
      var projected = mdx * dragScreenDir.x - mdy * dragScreenDir.y;
      var zRange = (activePiece && activePiece.layoutData) ? activePiece.layoutData.polyRadius * 3 : 1;
      var newZ = dragBaseZ + (projected / Math.max(window.innerWidth, window.innerHeight)) * zRange;

      if (dragHandle.axis === 'z') dragHandle.target.z = newZ;
      else if (dragHandle.axis === 'y') dragHandle.target.y = newZ;
      else if (dragHandle.axis === 'x') dragHandle.target.x = newZ;
      dragHandle.sheetZ = newZ;
      dragHandle.arrived = false;

      moveMylarSheet(dragHandle.level, dragHandle.dir, dragHandle.axis, newZ);
      if (activePiece && !activePiece.auraLocked) updateAuraBox(activePiece);
      return;
    }

    // Box handle drag — adjust padding
    if (dragBoxHandle) {
      var bmdx = e.clientX - dragBoxStartMouse.x;
      var bmdy = e.clientY - dragBoxStartMouse.y;
      var bdist = Math.sqrt(bmdx * bmdx + bmdy * bmdy);
      if (bdist < 4) return;

      dragMoved = true;
      renderer.domElement.style.cursor = 'grabbing';
      var bprojected = bmdx * dragScreenDir.x - bmdy * dragScreenDir.y;
      var padRange = (activePiece && activePiece.layoutData) ? activePiece.layoutData.polyRadius * 2 : 1;
      var newPad = dragBoxBasePad + (bprojected / Math.max(window.innerWidth, window.innerHeight)) * padRange;
      newPad = Math.max(0, newPad); // padding can't go negative

      if (activePiece) activePiece.auraPadding[dragBoxHandle.def.key] = newPad;
      dragBoxHandle.arrived = false;
      updateAuraBox(activePiece);
      return;
    }

    // Piece drag — move on the grid via z=0 plane raycast
    if (dragPiece) {
      var pdx = e.clientX - dragPieceStart.x;
      var pdy = e.clientY - dragPieceStart.y;
      if (Math.sqrt(pdx * pdx + pdy * pdy) < 6) return;

      dragMoved = true;
      renderer.domElement.style.cursor = 'move';
      if (controls) { controls.enableRotate = false; controls.enablePan = false; }

      // Raycast to z=0 plane from current mouse
      var pmx = (e.clientX / window.innerWidth) * 2 - 1;
      var pmy = -(e.clientY / window.innerHeight) * 2 + 1;
      raycaster.setFromCamera({ x: pmx, y: pmy }, camera);
      if (raycaster.ray.intersectPlane(dragPlane, dragPlaneIntersect)) {
        // Also raycast from start mouse to get delta
        var smx = (dragPieceStart.x / window.innerWidth) * 2 - 1;
        var smy = -(dragPieceStart.y / window.innerHeight) * 2 + 1;
        var startRay = new THREE.Raycaster();
        startRay.setFromCamera({ x: smx, y: smy }, camera);
        var startIntersect = new THREE.Vector3();
        if (startRay.ray.intersectPlane(dragPlane, startIntersect)) {
          var dx = dragPlaneIntersect.x - startIntersect.x;
          var dy = dragPlaneIntersect.y - startIntersect.y;
          dragPiece.worldPos.x = dragPieceOrigin.x + dx;
          dragPiece.worldPos.y = dragPieceOrigin.y + dy;
          dragPiece.root.position.set(dragPiece.worldPos.x, dragPiece.worldPos.y, 0);
        }
      }
      return;
    }
  });

  renderer.domElement.addEventListener('pointerup', function(e) {
    if (dragHandle) {
      if (controls) controls.enableRotate = true;
      if (controls) controls.enablePan = true;
      renderer.domElement.style.cursor = hoveredHandleIdx >= 0 ? 'grab' : '';

      // Click (no drag) on handle → hovercard
      if (!dragMoved && clickTarget && clickTarget.type === 'handle') {
        showHandleCard(clickTarget.idx, e.clientX, e.clientY);
      }
      if (dragMoved && activePiece) savePieceState(activePiece);
      dragHandle = null;
      clickTarget = null;
      return;
    }

    if (dragBoxHandle) {
      if (controls) controls.enableRotate = true;
      if (controls) controls.enablePan = true;
      renderer.domElement.style.cursor = hoveredBoxHandleIdx >= 0 ? 'grab' : '';

      if (!dragMoved && clickTarget && clickTarget.type === 'boxhandle') {
        var bh = activePiece ? activePiece.auraBoxHandles[clickTarget.idx] : null;
        if (bh && activePiece) {
          console.log('◇ Box handle ' + bh.def.label + ': padding=' + activePiece.auraPadding[bh.def.key].toFixed(3));
        }
      } else if (dragMoved && activePiece) {
        var pad = activePiece.auraPadding;
        console.log('◇ Aura padding updated: ' + JSON.stringify({
          px: +pad.px.toFixed(3), nx: +pad.nx.toFixed(3),
          py: +pad.py.toFixed(3), ny: +pad.ny.toFixed(3),
          pz: +pad.pz.toFixed(3), nz: +pad.nz.toFixed(3)
        }));
        savePieceState(activePiece);
      }
      dragBoxHandle = null;
      clickTarget = null;
      return;
    }

    // Piece drag end
    if (dragPiece) {
      if (controls) { controls.enableRotate = true; controls.enablePan = true; }
      renderer.domElement.style.cursor = '';
      if (dragMoved) {
        console.log('◇ Piece #' + dragPiece.id + ' moved to (' +
          dragPiece.worldPos.x.toFixed(1) + ', ' + dragPiece.worldPos.y.toFixed(1) + ')');
        savePieceState(dragPiece);
      } else if (clickTarget && clickTarget.type === 'box') {
        // Click without drag → switch active piece, check for deck stack expand
        var boxPiece = clickTarget.hitPiece || dragPiece;
        if (boxPiece && !clickTarget.shift && boxPiece !== activePiece) {
          switchActivePiece(boxPiece);
          // Don't move camera on box open — user controls their own view
        }
        if (clickTarget.shift && dragPiece) {
          var _twShift = ui.getThingWindowPieces();
          var twIdx = _twShift.indexOf(dragPiece);
          if (twIdx >= 0) _twShift.splice(twIdx, 1);
          else _twShift.push(dragPiece);
          if (_twShift.length > 0) {
            if (!ui.getThingWindowVisible()) toggleThingWindow();
            else updateThingWindow();
          } else if (ui.getThingWindowVisible()) toggleThingWindow();
        } else if (dragPiece && dragPiece._deckStackTotal > 1) {
          // Stacked deck piece → expand the stack
          expandDeckStack(dragPiece);
        } else {
          showBoxCard(e.clientX, e.clientY);
        }
      }
      dragPiece = null;
      clickTarget = null;
      return;
    }

    // Wisp click → emerge + show wisp context menu (or toggle if already conjured)
    if (clickTarget && clickTarget.type === 'wisp') {
      var engType = clickTarget.engageType || (faceWisp ? faceWisp.engageType : null);
      console.log('⚡ Wisp clicked! face=' + clickTarget.idx + ' engage=' + engType + ' activePiece=' + (activePiece ? activePiece.id : 'none'));
      if (activePiece) {
        if (engType === 'box' || engType === 'box-retreat') {
          // Box-level click: show wisp menu in dice mode (dice-level commands)
          ui.setWispMenuMode('dice');
          if (ui.isWispMenuVisible()) {
            hideWispMenu();
          } else {
            showWispMenu();
          }
        } else if (faceWisp && faceWisp.emerge && faceWisp.emerge.state === 'conjured' && faceWisp.emerge.faceIdx === clickTarget.idx) {
          // Already conjured on same face — toggle menu visibility
          if (ui.isWispMenuVisible()) {
            hideWispMenu();
          } else {
            showWispMenu();
          }
        } else if (clickTarget.idx >= 0) {
          // Face-level click — emerge + show menu
          startWispEmerge(activePiece, clickTarget.idx);
          if (activePiece.foldProgress > 0.9 && activePiece._solidTransforms) {
            rotateFaceUp(activePiece, clickTarget.idx);
          }
          showWispMenu();
        } else {
          // No face selected — show dice mode menu
          ui.setWispMenuMode('dice');
          if (ui.isWispMenuVisible()) hideWispMenu();
          else showWispMenu();
        }
      }
    } else if (clickTarget && clickTarget.type === 'face') {
      // Face click → emerge wisp + show menu + rotate face up
      if (activePiece) {
        activePiece.selectedFace = clickTarget.idx;
        highlightSelectedFace(activePiece);
        startWispEmerge(activePiece, clickTarget.idx);
        showWispMenu();
        if (activePiece.foldProgress > 0.9 && activePiece._solidTransforms) {
          rotateFaceUp(activePiece, clickTarget.idx);
        }
      }
    } else if (clickTarget && clickTarget.type === 'box') {
      // Shift-click box → add/remove piece from Thing Window multi-select
      if (clickTarget.shift && activePiece) {
        var _twClick = ui.getThingWindowPieces();
        var twIdx2 = _twClick.indexOf(activePiece);
        if (twIdx2 >= 0) _twClick.splice(twIdx2, 1);
        else _twClick.push(activePiece);
        if (_twClick.length > 0) {
          if (!ui.getThingWindowVisible()) toggleThingWindow();
          else updateThingWindow();
        } else {
          if (ui.getThingWindowVisible()) toggleThingWindow();
        }
      } else {
        // Normal click box → open Thing Window for this piece
        if (activePiece) {
          ui.setThingWindowPieces([activePiece]);
          if (!ui.getThingWindowVisible()) toggleThingWindow();
          else updateThingWindow();
        }
      }
    } else {
      // Clicked nowhere — collapse wisp if conjured, hide menu, else deselect
      hideWispMenu();
      if (faceWisp && faceWisp.emerge && faceWisp.emerge.state === 'conjured') {
        collapseWispCard();
        clickTarget = null;
        return;
      }
      hideHovercard();
      if (activePiece && activePiece.selectedFace >= 0) {
        activePiece.selectedFace = -1;
        highlightSelectedFace(activePiece);
      }
      ui.closeThingWindow();
    }
    clickTarget = null;
  });

  // Global pointerup fallback — clear drag state if pointer released outside canvas
  window.addEventListener('pointerup', function() {
    if (dragPiece || dragHandle || dragBoxHandle) {
      if (controls) { controls.enableRotate = true; controls.enablePan = true; }
      renderer.domElement.style.cursor = '';
      if (dragPiece && dragMoved) savePieceState(dragPiece);
      dragPiece = null;
      dragHandle = null;
      dragBoxHandle = null;
      clickTarget = null;
    }
  });

  // ══════════════════════════════════════════════
  // Fold — rotate faces about hinge edges, accumulating down BFS tree
  // Map/Unmap — two arrangements of the same faces:
  //   t=0: GRID (flat array, every face visible)
  //   t=1: SOLID (3D polyhedron from API vertex data)
  // Each face lerps between its grid position and its solid position.
  // ══════════════════════════════════════════════

  // ══════════════════════════════════════════════
    var rollMode = 'box'; // 'box' or 'free'
  function startRoll(piece, mode) {
    if (!piece || !piece.currentSolid || piece.foldProgress < 0.9) return;
    bus.emit('rollStart', { piece: piece, mode: mode });

    // Clear the stage: wisp flies away, handles hide, menu closes
    if (faceWisp && faceWisp.engaged) {
      setFaceWispTarget(behindCamera());
      faceWisp.engaged = false;
      faceWisp.engageType = null;
    }
    hideWispMenu();
    hideHovercard();
    // Hide aura box handles (they'll rebuild when roll settles)
    if (piece.auraBoxHandles) {
      for (var rhi = 0; rhi < piece.auraBoxHandles.length; rhi++) {
        piece.auraBoxHandles[rhi].group.visible = false;
      }
    }
    // Hide mylar during roll
    if (piece.showMylar) {
      clearGroup(piece.mylarGroup);
    }

    // If already rolling — pop instead of restart
    if (piece._rapierRoll && !piece._rapierRoll.settled) {
      popDie(piece);
      return;
    }
    // Hand-rolled active? Pop — add velocity, don't reset position
    if (piece._roll && piece._roll.active && !piece._rapierRoll) {
      var hr = piece._roll;
      var popSpin = 0.12 + Math.random() * 0.1;
      hr.angVel.x += (Math.random() - 0.5) * popSpin;
      hr.angVel.y += (Math.random() - 0.5) * popSpin;
      hr.angVel.z += (Math.random() - 0.5) * popSpin;
      var popAngle = Math.random() * Math.PI * 2;
      hr.linVel.x += Math.cos(popAngle) * 0.08;
      hr.linVel.y += Math.sin(popAngle) * 0.08;
      hr.linVel.z += 0.06 + Math.random() * 0.04;
      hr.settleTime = 0;
      console.log('\u25cb Pop! (fallback +momentum)');
      return;
    }

    // Ensure fully folded first
    if (piece.foldProgress < 1) {
      piece.foldProgress = 1;
      piece.folding = false;
      applyFold(piece, 1);
    }

    // Try Rapier first — load lazily on first roll
    if (!phys.isReady() && !phys.isLoading()) {
      loadRapier(function() { startRoll(piece, mode); });
      return;
    }

    // Recenter face meshes: applyFold positions them at absolute world coords.
    // For rolling, they need to be relative to the solid center so netGroup
    // rotation spins the die in place, not orbiting around the origin.
    if (!piece._rollRecentered) {
      var nb = piece.netBounds || { minX: 0, maxX: 0, minY: 0, maxY: 0 };
      var solidCX = (nb.minX + nb.maxX) / 2;
      var solidCY = (nb.minY + nb.maxY) / 2;
      for (var ri = 0; ri < piece.faceMeshes.length; ri++) {
        var m = piece.faceMeshes[ri];
        m.position.x -= solidCX;
        m.position.y -= solidCY;
      }
      // Offset netGroup so visual position stays the same
      piece.netGroup.position.set(solidCX, solidCY, 0);
      piece._rollRecentered = true;
      piece._rollCenter = { x: solidCX, y: solidCY };
    }

    var roll = initRollState(piece);
    roll.active = true;
    roll.settled = false;
    roll.settleTime = 0;
    roll.landedFace = -1;

    // Random angular velocity — strong initial spin
    var spinForce = 0.15 + Math.random() * 0.15;
    roll.angVel.set(
      (Math.random() - 0.5) * spinForce,
      (Math.random() - 0.5) * spinForce,
      (Math.random() - 0.5) * spinForce
    );

    if (mode === 'box') {
      // Thing Box roll: die bounces around inside its aura box
      roll.pos.set(0, 0, 0);
      var boxLaunchAngle = Math.random() * Math.PI * 2;
      var boxLaunchSpeed = 0.15 + Math.random() * 0.12;
      roll.linVel.set(
        Math.cos(boxLaunchAngle) * boxLaunchSpeed,
        Math.sin(boxLaunchAngle) * boxLaunchSpeed,
        0.08 + Math.random() * 0.06
      );
      roll.friction = 0.988;
      roll.bounce = 0.65;
    } else {
      // Free roll: launch with more velocity
      var launchAngle = Math.random() * Math.PI * 2;
      var launchSpeed = 0.12 + Math.random() * 0.08;
      roll.pos.set(0, 0, 0);
      roll.linVel.set(
        Math.cos(launchAngle) * launchSpeed,
        Math.sin(launchAngle) * launchSpeed,
        0.06 + Math.random() * 0.04
      );
      roll.friction = 0.992;
      roll.bounce = 0.4;
    }

    // Copy current rotation as starting point
    roll.quat.copy(piece.netGroup.quaternion);

    // Show aura box during Thing Box roll so you see the walls
    if (mode === 'box' && piece.auraBoxGroup) {
      updateAuraBox(piece);
      piece.auraBoxGroup.visible = true;
    }

    // Use Rapier if loaded — deterministic physics replaces hand-rolled
    if (phys.isReady()) {
      var seed = generateRollSeed();
      piece._rapierRoll = createRapierRoll(piece, mode, seed);
      if (piece._rapierRoll) {
        console.log('◇ Rapier roll! seed=' + seed + ' (' + mode + ')');
        return;
      }
    }

    console.log('◇ Roll! (' + mode + ' fallback)');
  }

  // ══════════════════════════════════════════════
  // Animate
  // ══════════════════════════════════════════════

  function animate() {
    requestAnimationFrame(animate);
    var time = performance.now();
    if (controls) controls.update();
    // Fold animation + roll physics for all pieces
    for (var pi = 0; pi < pieces.length; pi++) {
      var p = pieces[pi];
      if (p.folding && p.layoutData && p.currentSolid) {
        // When unfolding starts, undo roll recentering so applyFold positions align
        if (p.foldDir < 0 && (p._rollRecentered || p._arrowCentered)) {
          var rc = p._rollCenter || p._arrowCenter || { x: 0, y: 0, z: 0 };
          for (var rri = 0; rri < p.faceMeshes.length; rri++) {
            p.faceMeshes[rri].position.x += rc.x;
            p.faceMeshes[rri].position.y += rc.y;
            p.faceMeshes[rri].position.z += (rc.z || 0);
          }
          p.netGroup.position.set(0, 0, 0);
          p.netGroup.quaternion.set(0, 0, 0, 1);
          p._rollRecentered = false;
          p._rollCenter = null;
          p._arrowCentered = false;
          p._arrowCenter = null;
          if (p._roll) { p._roll.active = false; p._roll.settled = true; }
        }
        p.foldProgress += p.foldDir * 0.01 * NAV_SPEED_MULT[navSpeedLevel];
        var ft = (p.foldTarget !== undefined) ? p.foldTarget : (p.foldDir > 0 ? 1 : 0);
        // Check if we've reached the target
        if (p.foldDir > 0 && p.foldProgress >= ft) {
          p.foldProgress = ft; p.folding = false; savePieceState(p);
          if (ft < 0.99 && p._pendingStack) { p._pendingStack = false; } // no chain if partial
          // Chain: close box after folding to 1
          if (ft > 0.99 && p._pendingClose) {
            p._pendingClose = false;
            deactivatePiece(p);
            activePiece = null;
          }
        }
        if (p.foldDir < 0 && p.foldProgress <= ft) {
          p.foldProgress = ft; p.folding = false; savePieceState(p);
          // Chain: start stacking after unfold completes (only if fully flat)
          if (ft < 0.01 && p._pendingStack) {
            p._pendingStack = false;
            p.stacking = true; p.stackDir = 1;
          }
        }
        // Hard limits
        if (p.foldProgress > 1) p.foldProgress = 1;
        if (p.foldProgress < 0) p.foldProgress = 0;
        applyFold(p, p.foldProgress);
      }
      // Stack animation (else if — only one spatial animation per frame)
      else if (p.stacking && p.layoutData && p.currentSolid) {
        p.stackProgress += p.stackDir * 0.015;
        if (p.stackProgress >= 1) { p.stackProgress = 1; p.stacking = false; savePieceState(p); }
        if (p.stackProgress <= 0) {
          p.stackProgress = 0; p.stacking = false; savePieceState(p);
          // Chain: start folding after unstack completes
          if (p._pendingFold) {
            p._pendingFold = false;
            var chainFt = p.foldTarget !== undefined ? p.foldTarget : 1;
            p.folding = true;
            p.foldDir = p.foldProgress < chainFt ? 1 : -1;
          }
        }
        applyStack(p, p.stackProgress);
      }
      // Roll physics (only when folded and rolling)
      if (p._roll && p._roll.active) {
        updateRollPhysics(p, 1, rollMode);
      }
      // Face-up rotation animation (from [/] selection)
      if (p._faceUpAnim) {
        p._faceUpAnim.progress += 0.06;
        if (p._faceUpAnim.progress >= 1) {
          p.netGroup.quaternion.copy(p._faceUpAnim.targetQuat);
          // Update roll state if it exists so further rolls start from here
          if (p._roll) p._roll.quat.copy(p._faceUpAnim.targetQuat);
          p._faceUpAnim = null;
        } else {
          var eased = 1 - Math.pow(1 - p._faceUpAnim.progress, 3);
          var q = p._faceUpAnim.startQuat.clone().slerp(p._faceUpAnim.targetQuat, eased);
          p.netGroup.quaternion.copy(q);
        }
      }
    }
    // Disengage wisp if pointer moved on document but canvas didn't see it
    if (faceWisp && faceWisp.engaged && lastDocPointerTime > lastCanvasPointerTime + 200) {
      hoveredFace = -1;
      hoveredBox = false;
      wispDisengage(); // delayed — she stays perched
    }
    // Update handle wisps — active piece always, others only if flying
    for (var hwi = 0; hwi < pieces.length; hwi++) {
      var hwp = pieces[hwi];
      if (hwp === activePiece || hwp._mylarWispsFlewAway || hwp._boxWispsFlewAway) {
        updateMylarHandles(hwp, time);
        updateAuraBoxHandles(hwp, time);
      }
    }
    updateFaceWisp(time);
    if (ui.isWispMenuVisible()) positionWispMenu();
    updateKeyWisps(time);
    updateKeyWispPolyhedra(time);
    if (typeof WispBindings !== 'undefined' && typeof WispBindings.update === 'function') {
      WispBindings.update();
    }
    // SpectraGlyph — Gem Wisps
    if (typeof SpectraGlyph !== 'undefined') {
      if (!SpectraGlyph._cosmostackInit) {
        SpectraGlyph.init(scene);
        SpectraGlyph._cosmostackInit = true;
        setTimeout(function() { SpectraGlyph.enter(camera); }, 600);
      }
      SpectraGlyph.update();
    }
    // Combo nav: holding two cardinal directions = diagonal
    if (navKeys.n && navKeys.w && !navKeys.nw) navKeys.nw = true;
    if (navKeys.n && navKeys.e && !navKeys.ne) navKeys.ne = true;
    if (navKeys.s && navKeys.w && !navKeys.sw) navKeys.sw = true;
    if (navKeys.s && navKeys.e && !navKeys.se) navKeys.se = true;

    // Nav keys: WASD/QEZXC (+ legacy arrows) — orbit, move, rotate based on charge
    var hasNav = navKeys.n || navKeys.s || navKeys.w || navKeys.e ||
                 navKeys.nw || navKeys.ne || navKeys.sw || navKeys.se;

    // Resolve active modes from stack + elemental state
    // Fire state: nav keys move piece (G implied). Earth: nav does tints (B implied).
    var _activeChargeModes = _sChargeStack.slice();
    if (_activeChargeModes.length === 0 && chargedKey && CHARGE_MODES[chargedKey]) {
      _activeChargeModes = [CHARGE_MODES[chargedKey].name];
    }
    // Elemental state implies default mode for nav keys
    if (_activeChargeModes.length === 0 && _sElement === 'fire' && activePiece) {
      _activeChargeModes = ['move']; // fire + nav = move piece
    }
    if (_activeChargeModes.length === 0 && _sElement === 'earth') {
      _activeChargeModes = ['earth']; // earth + nav = tint
    }
    var _hasMove   = _activeChargeModes.indexOf('move') >= 0;
    var _hasRotate = _activeChargeModes.indexOf('rotate') >= 0;
    var _hasPick   = _activeChargeModes.indexOf('pick') >= 0;
    var _hasFold   = _activeChargeModes.indexOf('fold') >= 0;
    var _hasEarth  = _activeChargeModes.indexOf('earth') >= 0;
    var _hasSpeed  = _activeChargeModes.indexOf('speed') >= 0;
    var _hasAnyCharge = _activeChargeModes.length > 0;

    // Apply ALL stacked transforms simultaneously
    if (hasNav && _hasMove) {
      var moveSpeed = 0.06 * NAV_SPEED_MULT[navSpeedLevel];
      var _twMove = ui.getThingWindowPieces(); var moveTargets = _twMove.length > 1 ? _twMove : (activePiece ? [activePiece] : []);
      for (var mti = 0; mti < moveTargets.length; mti++) {
        var mp = moveTargets[mti];
        if (navKeys.w || navKeys.nw || navKeys.sw) mp.root.position.x -= moveSpeed;
        if (navKeys.e || navKeys.ne || navKeys.se) mp.root.position.x += moveSpeed;
        if (navKeys.n || navKeys.nw || navKeys.ne) mp.root.position.y += moveSpeed;
        if (navKeys.s || navKeys.sw || navKeys.se) mp.root.position.y -= moveSpeed;
        mp.worldPos.x = mp.root.position.x;
        mp.worldPos.y = mp.root.position.y;
      }
      _chargeConsumed = true;
      _sConsumed = true;
    }
    if (hasNav && _hasRotate) {
      var rotSpeed = 0.025 * NAV_SPEED_MULT[navSpeedLevel];
      var _twRot = ui.getThingWindowPieces(); var rotTargets = _twRot.length > 1 ? _twRot : (activePiece ? [activePiece] : []);
      var camRight = new THREE.Vector3(1, 0, 0).applyQuaternion(camera.quaternion).normalize();
      var camUp = new THREE.Vector3(0, 1, 0).applyQuaternion(camera.quaternion).normalize();
      var dq = new THREE.Quaternion();
      if (navKeys.w || navKeys.nw || navKeys.sw) dq.multiply(new THREE.Quaternion().setFromAxisAngle(camUp, rotSpeed));
      if (navKeys.e || navKeys.ne || navKeys.se) dq.multiply(new THREE.Quaternion().setFromAxisAngle(camUp, -rotSpeed));
      if (navKeys.n || navKeys.nw || navKeys.ne) dq.multiply(new THREE.Quaternion().setFromAxisAngle(camRight, rotSpeed));
      if (navKeys.s || navKeys.sw || navKeys.se) dq.multiply(new THREE.Quaternion().setFromAxisAngle(camRight, -rotSpeed));
      for (var rti = 0; rti < rotTargets.length; rti++) {
        rotTargets[rti].root.quaternion.premultiply(dq);
      }
      _chargeConsumed = true;
      _sConsumed = true;
    }
    if (hasNav && _hasPick) {
      // Pick mode: N/S = scale picked piece, E/W = cycle through pieces (Tab equivalent)
      if ((navKeys.e || navKeys.ne || navKeys.se) && !navKeys._pickCooldown) {
        // Cycle forward through pieces
        var pickable = pieces.filter(function(p) { return !p.isRingParent && !p.isSmashChild && p.loaded; });
        if (pickable.length > 1) {
          var curIdx = pickable.indexOf(activePiece);
          var nextIdx = (curIdx + 1) % pickable.length;
          switchActivePiece(pickable[nextIdx]);
          if (pickable[nextIdx]) focusCameraOn(pickable[nextIdx]);
        }
        navKeys._pickCooldown = true;
        setTimeout(function() { navKeys._pickCooldown = false; }, 200);
      } else if ((navKeys.w || navKeys.nw || navKeys.sw) && !navKeys._pickCooldown) {
        // Cycle backward
        var pickable2 = pieces.filter(function(p) { return !p.isRingParent && !p.isSmashChild && p.loaded; });
        if (pickable2.length > 1) {
          var curIdx2 = pickable2.indexOf(activePiece);
          var prevIdx = (curIdx2 - 1 + pickable2.length) % pickable2.length;
          switchActivePiece(pickable2[prevIdx]);
          if (pickable2[prevIdx]) focusCameraOn(pickable2[prevIdx]);
        }
        navKeys._pickCooldown = true;
        setTimeout(function() { navKeys._pickCooldown = false; }, 200);
      }
      // N/S = scale the active piece
      if (activePiece && (navKeys.n || navKeys.s)) {
        var scaleSpeed = 0.005 * NAV_SPEED_MULT[navSpeedLevel];
        var ds = 0;
        if (navKeys.n) ds += scaleSpeed;
        if (navKeys.s) ds -= scaleSpeed;
        if (ds !== 0) {
          var ns = Math.max(0.1, activePiece.root.scale.x + ds);
          activePiece.root.scale.set(ns, ns, ns);
        }
      }
      _chargeConsumed = true;
      _sConsumed = true;
    }

    // Uncharged or no stacked mode: orbit camera with momentum
    var isOrbiting = hasNav && !_hasAnyCharge && (navKeys._shift || (!chargedKey && !navKeys.center));
    if (isOrbiting && controls && camera) {
      var camSpeed = 0.02 * NAV_SPEED_MULT[navSpeedLevel];
      if (navKeys.w || navKeys.nw || navKeys.sw) orbitMomentum.theta -= camSpeed;
      if (navKeys.e || navKeys.ne || navKeys.se) orbitMomentum.theta += camSpeed;
      if (navKeys.n || navKeys.nw || navKeys.ne) orbitMomentum.phi -= camSpeed;
      if (navKeys.s || navKeys.sw || navKeys.se) orbitMomentum.phi += camSpeed;
      // Dampen while held (prevents infinite acceleration)
      orbitMomentum.theta *= 0.7;
      orbitMomentum.phi *= 0.7;
      if (chargedKey) _chargeConsumed = true;
    }
    // Apply orbit momentum (runs even after keys release)
    var oMag = Math.abs(orbitMomentum.theta) + Math.abs(orbitMomentum.phi);
    if (oMag > MOMENTUM_MIN * 0.1 && controls && camera) {
      var offset = camera.position.clone().sub(controls.target);
      var radius = offset.length();
      var theta = Math.atan2(offset.x, offset.z) + orbitMomentum.theta;
      var phi = Math.acos(Math.min(1, Math.max(-1, offset.y / radius))) + orbitMomentum.phi;
      phi = Math.max(0.1, Math.min(Math.PI - 0.1, phi));
      offset.x = radius * Math.sin(phi) * Math.sin(theta);
      offset.y = radius * Math.cos(phi);
      offset.z = radius * Math.sin(phi) * Math.cos(theta);
      camera.position.copy(controls.target).add(offset);
      camera.lookAt(controls.target);
      controls.update();
      // Decay when not actively orbiting
      if (!isOrbiting) {
        orbitMomentum.theta *= MOMENTUM_DECAY;
        orbitMomentum.phi *= MOMENTUM_DECAY;
      }
    } else {
      orbitMomentum.theta = 0;
      orbitMomentum.phi = 0;
    }
    if (hasNav && (chargedKey === 'b' || _hasEarth)) {
      // Charged B (earth): context tints + toggles
      // Nav directions cycle HUD/box tint colors for visibility
      var HUD_TINTS = {
        n: { color: HXC.num('grey-9', 0xC3C3C3), name: 'ice', opacity: 0.06 },
        e: { color: HXC.num('grey-9', 0xC3C3C3), name: 'fire', opacity: 0.06 },
        s: { color: HXC.num('grey-10', 0xE1E1E1), name: 'forest', opacity: 0.06 },
        w: { color: HXC.num('grey-7', 0x8B8B8B), name: 'void', opacity: 0.06 },
        nw: { color: HXC.num('grey-7', 0x8B8B8B), name: 'blood', opacity: 0.06 },
        ne: { color: HXC.num('grey-11', 0xFFFFFF), name: 'gold', opacity: 0.06 },
        sw: { color: HXC.num('grey-8', 0xA7A7A7), name: 'rose', opacity: 0.06 },
        se: { color: HXC.num('grey-10', 0xE1E1E1), name: 'cyan', opacity: 0.06 }
      };

      var tintApplied = false;
      for (var td in HUD_TINTS) {
        if (navKeys[td]) {
          var tint = HUD_TINTS[td];
          // Tint the HUD box outline
          if (hudBoxLine && hudBoxLine.material) {
            hudBoxLine.material.color.setHex(tint.color);
            hudBoxLine.material.opacity = 0.15;
          }
          // Tint the charge mesh
          if (hudChargeMesh && hudChargeMesh.material) {
            hudChargeMesh.material.color.setHex(tint.color);
            hudChargeMesh.material.opacity = tint.opacity;
          }
          // Tint all placeholder boxes
          for (var tpi = 0; tpi < pieces.length; tpi++) {
            if (pieces[tpi]._placeholderFill) {
              pieces[tpi]._placeholderFill.material.color.setHex(tint.color);
              pieces[tpi]._placeholderFill.material.opacity = 0.06;
            }
          }
          console.log('◇ Earth tint: ' + tint.name);
          navKeys[td] = false;
          tintApplied = true;
          break;
        }
      }

      if (!tintApplied && activePiece && navKeys.center) {
        // S = toggle centroid (existing behavior)
        activePiece.showIncircle = !activePiece.showIncircle;
        if (activePiece.showIncircle && activePiece.currentSolid && activePiece.layoutData)
          buildIncircles(activePiece, activePiece.currentSolid, activePiece.layoutData);
        else clearGroup(activePiece.incircleGroup);
        console.log('◇ Centroid: ' + (activePiece.showIncircle ? 'ON' : 'OFF'));
        navKeys.center = false;
      }
      _chargeConsumed = true;
    } else if (hasNav && !_hasRotate && chargedKey === 'f') {
      // Legacy F-rotate (only if not already handled by S-charge stack)
      var rotSpeed = 0.025 * NAV_SPEED_MULT[navSpeedLevel];
      var _twRot = ui.getThingWindowPieces(); var rotTargets = _twRot.length > 1 ? _twRot : (activePiece ? [activePiece] : []);
      var camRight = new THREE.Vector3(1, 0, 0).applyQuaternion(camera.quaternion).normalize();
      var camUp = new THREE.Vector3(0, 1, 0).applyQuaternion(camera.quaternion).normalize();
      var dq = new THREE.Quaternion();
      if (navKeys.w || navKeys.nw || navKeys.sw) dq.multiply(new THREE.Quaternion().setFromAxisAngle(camUp, rotSpeed));
      if (navKeys.e || navKeys.ne || navKeys.se) dq.multiply(new THREE.Quaternion().setFromAxisAngle(camUp, -rotSpeed));
      if (navKeys.n || navKeys.nw || navKeys.ne) dq.multiply(new THREE.Quaternion().setFromAxisAngle(camRight, rotSpeed));
      if (navKeys.s || navKeys.sw || navKeys.se) dq.multiply(new THREE.Quaternion().setFromAxisAngle(camRight, -rotSpeed));
      _chargeConsumed = true;

      for (var rti = 0; rti < rotTargets.length; rti++) {
        var rtp = rotTargets[rti];
        if (!rtp._rollRecentered && !rtp._arrowCentered && rtp.faceMeshes.length > 0) {
          var acx = 0, acy = 0, acz = 0;
          for (var aci = 0; aci < rtp.faceMeshes.length; aci++) {
            acx += rtp.faceMeshes[aci].position.x;
            acy += rtp.faceMeshes[aci].position.y;
            acz += rtp.faceMeshes[aci].position.z;
          }
          acx /= rtp.faceMeshes.length;
          acy /= rtp.faceMeshes.length;
          acz /= rtp.faceMeshes.length;
          for (var aci2 = 0; aci2 < rtp.faceMeshes.length; aci2++) {
            rtp.faceMeshes[aci2].position.x -= acx;
            rtp.faceMeshes[aci2].position.y -= acy;
            rtp.faceMeshes[aci2].position.z -= acz;
          }
          if (rtp.incircleFaceGroups) {
            for (var igi = 0; igi < rtp.incircleFaceGroups.length; igi++) {
              if (rtp.incircleFaceGroups[igi]) {
                rtp.incircleFaceGroups[igi].position.x -= acx;
                rtp.incircleFaceGroups[igi].position.y -= acy;
                rtp.incircleFaceGroups[igi].position.z -= acz;
              }
            }
          }
          rtp.netGroup.position.set(acx, acy, acz);
          rtp._arrowCentered = true;
          rtp._arrowCenter = { x: acx, y: acy, z: acz };
        }
        rtp.netGroup.quaternion.premultiply(dq);
      }
    }
    // ── Walk keys: right wand continuous camera translation with momentum ──
    var hasWalk = walkKeys.n || walkKeys.s || walkKeys.w || walkKeys.e ||
                  walkKeys.nw || walkKeys.ne || walkKeys.sw || walkKeys.se;
    if (hasWalk && controls && camera) {
      var camDist = camera.position.distanceTo(controls.target);
      var wSpeed = 0.02 * camDist * NAV_SPEED_MULT[navSpeedLevel];
      var wRight = new THREE.Vector3(1, 0, 0).applyQuaternion(camera.quaternion).normalize();
      var wForward = new THREE.Vector3(0, 0, -1).applyQuaternion(camera.quaternion).normalize();
      if (walkKeys.w || walkKeys.nw || walkKeys.sw) { walkMomentum.x -= wSpeed * wRight.x; walkMomentum.y -= wSpeed * wRight.y; walkMomentum.z -= wSpeed * wRight.z; }
      if (walkKeys.e || walkKeys.ne || walkKeys.se) { walkMomentum.x += wSpeed * wRight.x; walkMomentum.y += wSpeed * wRight.y; walkMomentum.z += wSpeed * wRight.z; }
      if (walkKeys.n || walkKeys.nw || walkKeys.ne) { walkMomentum.x += wSpeed * wForward.x; walkMomentum.y += wSpeed * wForward.y; walkMomentum.z += wSpeed * wForward.z; }
      if (walkKeys.s || walkKeys.sw || walkKeys.se) { walkMomentum.x -= wSpeed * wForward.x; walkMomentum.y -= wSpeed * wForward.y; walkMomentum.z -= wSpeed * wForward.z; }
    }
    // Apply walk momentum + decay (runs even after keys release)
    var wMag = Math.sqrt(walkMomentum.x * walkMomentum.x + walkMomentum.y * walkMomentum.y + walkMomentum.z * walkMomentum.z);
    if (wMag > MOMENTUM_MIN && controls && camera) {
      camera.position.x += walkMomentum.x;
      camera.position.y += walkMomentum.y;
      camera.position.z += walkMomentum.z;
      controls.target.x += walkMomentum.x;
      controls.target.y += walkMomentum.y;
      controls.target.z += walkMomentum.z;
      controls.update();
      // Decay — keys held keep feeding momentum, release lets it coast
      if (!hasWalk) {
        walkMomentum.x *= MOMENTUM_DECAY;
        walkMomentum.y *= MOMENTUM_DECAY;
        walkMomentum.z *= MOMENTUM_DECAY;
      } else {
        // While keys held, apply lighter damping so it doesn't accelerate forever
        walkMomentum.x *= 0.7;
        walkMomentum.y *= 0.7;
        walkMomentum.z *= 0.7;
      }
    } else {
      walkMomentum.x = 0; walkMomentum.y = 0; walkMomentum.z = 0;
    }

    // ── HUD parallax tilt — subtle diorama depth cue ──
    if (hasNav && controls) {
      var camOff = camera.position.clone().sub(controls.target);
      var camTheta = Math.atan2(camOff.x, camOff.z);
      var camPhi = Math.acos(Math.min(1, Math.max(-1, camOff.y / camOff.length())));
      hudGroup.rotation.y = camTheta * HUD_TILT_FACTOR;
      hudGroup.rotation.x = (camPhi - Math.PI / 2) * HUD_TILT_FACTOR;
    } else {
      hudGroup.rotation.y *= 0.92;
      hudGroup.rotation.x *= 0.92;
      if (Math.abs(hudGroup.rotation.y) < 0.0005) hudGroup.rotation.y = 0;
      if (Math.abs(hudGroup.rotation.x) < 0.0005) hudGroup.rotation.x = 0;
    }

    typeof positionThingWindow==="function"&&positionThingWindow();
    // Antigravity float animation
    for (var fpi = 0; fpi < pieces.length; fpi++) {
      var fp = pieces[fpi];
      if (fp._floatTarget > 0 || fp._floatHeight > 0.01) {
        fp._floatHeight += (fp._floatTarget - fp._floatHeight) * 0.03;
        var bob = Math.sin(time * 0.001 + fp._floatPhase) * 0.08;
        fp.root.position.z = fp._floatHeight + bob;
      }
    }
    updateRingLines();
    updateHudSlots(time);
    renderer.render(scene, camera);
  }

  // ══════════════════════════════════════════════
  // Boot
  // ══════════════════════════════════════════════

  // Set world-active so CSS makes terminal transparent + pointer-events passthrough
  document.body.classList.add('world-active');
  if (typeof worldState !== 'undefined') worldState.active = true;

  createFaceWisp();

  // ── Load dice from Portal ──
  function setPieceScale(piece, s) {
    piece.pieceScale = s;
    piece.root.scale.set(s, s, s);
  }

  // Spawn piece with glob properties set BEFORE content loads (fixes color timing)
  function spawnGlobPiece(solidIdx, globType, globData, label, opts) {
    opts = opts || {};
    var piece = spawnPiece(); // empty placeholder
    piece.label = label || '';
    piece.globType = globType || null;
    piece.globData = globData || null;
    // Set thingId from glob data for position persistence
    if (globData && globData.id) piece.thingId = globData.id;
    if (globData && globData.document_id) piece.thingId = globData.document_id;
    // Store citrine for saved position lookup
    if (globData && globData.citrine) piece.thingCitrine = globData.citrine;
    if (opts.cycleColor) piece.cycleColor = opts.cycleColor;
    if (opts.scale) setPieceScale(piece, opts.scale);
    // Load face cards from globData if available (deck projections)
    if (globData && globData.faces && Array.isArray(globData.faces)) {
      piece.faceCards = globData.faces.map(function(f) {
        return {
          title: f.title || f.onyx || 'Face ' + (f.face_number || '?'),
          body: f.preview || f.body || '',
          ruby: f.ruby ? (typeof f.ruby === 'string' ? f.ruby : JSON.stringify(f.ruby)) : ''
        };
      });
    }
    // Now load content — renderNet will see globType
    if (solidIdx !== undefined) loadPieceContent(piece, solidIdx);
    return piece;
  }

  // Map cycle period to a solid shape
  function cycleSolid(cycle) {
    // Each cycle's total_cycles determines die type
    // Saturn(1) → tetra, Jupiter(2) → tetra, Mars(14) → icosa, Venus(44) → icosa,
    // Mercury(113) → icosa, Moon(339) → icosa
    // But we want visual variety — use days_into_cycle as faces
    var d = cycle.days_into_cycle || 1;
    return bestSolidForFaces(Math.max(d, 1));
  }

  function bootFromPortal() {
    // Fetch subu state and dice state in parallel
    var subuP = fetch('/api/worlds/subu/state').then(function(r) { return r.json(); });
    var diceP = fetch('/api/worlds/dice/state').then(function(r) { return r.json(); });

    Promise.all([subuP, diceP]).then(function(results) {
      var subuData = results[0] || {};
      var diceData = results[1] || {};

      // ── Parse ring hierarchy ──
      if (diceData.ring_tree && Array.isArray(diceData.ring_tree)) {
        layers.setRingTree(diceData.ring_tree);
        buildRingLookup(diceData.ring_tree);
        console.log('◇ Ring tree loaded: ' + layers.getRingTree().length + ' top-level rings, ' +
          Object.keys(layers.getRingLookup()).length + ' total rings');
      }

      // ── Cycle dice (Jupiter & Saturn only — the 2 long-cycle witnesses) ──
      var pulseData = diceData.pulse || {};
      var cycles = pulseData.cycles || [];
      var cycleDice = [];
      var cycleSlot = 0;
      var cyclePositions = [{x:-3,z:3},{x:3,z:3}];
      for (var cyi = 0; cyi < cycles.length; cyi++) {
        var cyc = cycles[cyi];
        if (cyc.name !== 'Jupiter' && cyc.name !== 'Saturn') continue;
        var cycSolidIdx = cyc.name === 'Saturn' ? 4 : 3;
        var cycColor = parseInt((cyc.color || '#888888').replace('#',''), 16);
        var slot = cyclePositions[cycleSlot % cyclePositions.length]; cycleSlot++;
        var cp = spawnGlobPiece(cycSolidIdx, 'Cycle', cyc,
          cyc.symbol + ' ' + cyc.name + ' (' + Math.round(cyc.progress * 100) + '%)',
          { cycleColor: cycColor, scale: 0.5 });
        cp.worldPos.x = slot.x; cp.root.position.set(slot.x, 0, slot.z);
        cycleDice.push(cp);
        console.log('  ◇ Cycle: ' + cyc.symbol + ' ' + cyc.name + ' (' + Math.round(cyc.progress*100) + '%)');
      }

      // ── Cube dice (individual cubes with face cards) ──
      var cubes = diceData.cubes || [];
      for (var ci2 = 0; ci2 < cubes.length; ci2++) {
        var cube = cubes[ci2];
        var cubeSchlafli = cube.schlafli || [4, 3];
        var cubeIdx = -1;
        for (var si2 = 0; si2 < SOLIDS.length; si2++) {
          if (SOLIDS[si2].p === cubeSchlafli[0] && SOLIDS[si2].q === cubeSchlafli[1]) { cubeIdx = si2; break; }
        }
        if (cubeIdx < 0) cubeIdx = bestSolidForFaces(cube.face_count || 6);
        var cubeLabel = cube.onyx || cube.title || ('Cube ' + (ci2 + 1));
        spawnGlobPiece(cubeIdx, 'Cube', cube, cubeLabel, { scale: 0.7 });
        console.log('  ◇ Cube: ' + cubeLabel + ' → ' + SOLIDS[cubeIdx].name +
          ' (' + (cube.face_count || '?') + ' faces)');
      }

      // ── Deck dice (grouped projections from pack algorithm) ──
      var deckProjections = diceData.decks || [];
      for (var di = 0; di < deckProjections.length; di++) {
        var proj = deckProjections[di];
        var schlafli = proj.schlafli || [4, 3];
        var pIdx = -1;
        for (var si = 0; si < SOLIDS.length; si++) {
          if (SOLIDS[si].p === schlafli[0] && SOLIDS[si].q === schlafli[1]) { pIdx = si; break; }
        }
        if (pIdx < 0) pIdx = bestSolidForFaces(proj.face_count || 6);
        var deckLabel = proj.onyx || proj.title || ('Deck ' + (di + 1));
        var deckPiece = spawnGlobPiece(pIdx, 'Deck', proj, deckLabel, { scale: 0.6 });
        if (proj.ring) deckPiece.ringId = proj.ring;
        console.log('  ◇ Deck: ' + deckLabel + ' → ' + SOLIDS[pIdx].name +
          ' (' + (proj.face_count || '?') + ' faces, ' + (proj.card_count || '?') + ' cards)');
      }

      // ── Subu dice ──
      var allGlobs = (subuData.future_globs || []).concat(subuData.sealed_globs || []);
      console.log('◇ Loading ' + allGlobs.length + ' subu dice + ' + cycleDice.length + ' cycle dice');

      for (var gi = 0; gi < allGlobs.length; gi++) {
        var glob = allGlobs[gi];
        var faces = glob.subu_count || 1;
        var solidIdx = bestSolidForFaces(faces);
        var globLabel = (glob.label || glob.id || ('Glob ' + gi)) +
          ' (' + (glob.glob_type || 'days') + ', ' + faces + 'd)';
        spawnGlobPiece(solidIdx, glob.glob_type || 'Subu', glob, globLabel);
        console.log('  ◇ ' + globLabel + ' → ' +
          SOLIDS[solidIdx].name + ' (' + faces + ' days)');
      }

      // ── Today's subu — pack content created today into gold dice ──
      if (subuData.today_subu && subuData.today_subu.day_number) {
        var dayNum = subuData.today_subu.day_number;
        fetch('/api/worlds/dice/subu/' + dayNum)
          .then(function(r) { return r.json(); })
          .then(function(dayData) {
            var count = dayData.count || 0;
            if (count === 0) count = 1;
            var todayDice = packFaces(count);
            for (var ti = 0; ti < todayDice.length; ti++) {
              var tp = spawnGlobPiece(todayDice[ti], 'Today',
                { fill_percent: 100 },
                'Day ' + dayNum + (todayDice.length > 1 ? '.' + (ti + 1) : ''));
              // Move to front
              pieces.splice(pieces.indexOf(tp), 1);
              pieces.unshift(tp);
            }
            bus.emit('piecesChanged', pieces); csState.pieces = pieces;
            console.log('  ◇ Today: Day ' + dayNum + ' → ' + count + ' items → ' + todayDice.length + ' dice ☀');
          })
          .catch(function() {
            var tp = spawnGlobPiece(0, 'Today', { fill_percent: 100 }, 'Day ' + dayNum);
            pieces.splice(pieces.indexOf(tp), 1);
            pieces.unshift(tp);
            bus.emit('piecesChanged', pieces); csState.pieces = pieces;
          });
      }

      console.log('◇ Spawned ' + pieces.length + ' dice total');
      // All pieces start as closed boxes — nothing selected
      // Wide camera to show all boxes
      if (pieces.length > 0) {
        camera.position.set(0, -5, 25);
        controls.target.set(0, 0, 0);
        controls.update();
      }
    })
    .catch(function(e) {
      console.warn('◇ Portal fetch failed, spawning default:', e);
      spawnPiece(0);
    });
  }

  layers.init({
    scene: scene,
    pieces: pieces,
    createPiece: function() { return createPiece(nextPieceId++); },
    setPieceScale: setPieceScale
  });
  dice.init({
    getBehindCamera: behindCamera,
    updateAuraBox: updateAuraBox
  });
  var ui = window.CS.ui;
  ui.init({
    getActivePiece:        function() { return activePiece; },
    getCamera:             function() { return camera; },
    getFaceWisp:           function() { return faceWisp; },
    smashDie:              smashDie,
    enterDie:              enterDie,
    exitEnteredDie:        exitEnteredDie,
    gazeDie:               gazeDie,
    holdFace:              holdFace,
    applyNetRotation:      applyNetRotation,
    updateAuraBox:         updateAuraBox,
    buildMylarSheets:      buildMylarSheets,
    buildMylarHandles:     buildMylarHandles,
    clearGroup:            clearGroup,
    switchActivePiece:     switchActivePiece,
    highlightSelectedFace: highlightSelectedFace,
    rotateFaceUp:          rotateFaceUp,
    setDeck:               setDeck
  });
  var updateThingWindow   = ui.updateThingWindow;
  var toggleThingWindow   = ui.toggleThingWindow;
  var hideHovercard       = ui.hideHovercard;
  var showFaceCard        = ui.showFaceCard;
  var showHandleCard      = ui.showHandleCard;
  var showBoxCard         = ui.showBoxCard;
  var hideWispMenu        = ui.hideWispMenu;
  var showWispMenu        = ui.showWispMenu;
  var positionWispMenu    = ui.positionWispMenu;
  var updateWispMenu      = ui.updateWispMenu;
  if (window.CS && window.CS.boxes) window.CS.boxes.init({ scene: scene, THREE: THREE, bus: bus });
  bootFromPortal();
  animate();

  setTimeout(initWisps, 100);

  // Auto-enter world mode on cosmostack boot (click canvas to re-enter if terminal steals focus)
  setTimeout(function() {
    if (!window.hexInputMode || window.hexInputMode !== 'terminal') {
      window.hexInputMode = 'world';
      renderer.domElement.style.outline = '1px solid rgba(225,225,225,0.3)';
      window.dispatchEvent(new CustomEvent('hexinputmode', { detail: 'world' }));
      bus.emit('inputMode', 'world'); csState.inputMode = 'world';
      console.log('◇ Auto-entered world mode');
    }
  }, 500);

  console.log('◇ Cosmostack — 1-5 solids, N spawn, Tab cycle, F fold, Space roll, Shift+Space mode, M mylar, X/Y/Z axes, L lock, G grid, C centroid, +/- subdivide, W window, [/] face, R record rolls, Shift+R distribution');
})();
```
