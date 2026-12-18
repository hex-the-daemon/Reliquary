---
Name: cs-boxes
Kind: chip
Body:
  title: cs-boxes — data-driven torus containers for Box Things
Mark:
  content_type: application/javascript
Data:
  load_order: '149'
Loc:
  world:
  - cosmostack
Time:
  edited: 1797204877
Access:
  visibility: public
---

# cs-boxes

The exact body served at `/init/chips/cs-boxes.js`.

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

// init-cs-boxes.js — Thing Box Things: decoupled shell + content containers
// load_order: 149 | citrine.world: ["cosmostack"]
//
// A Thing Box Thing is three things at once:
//   [the Things it holds] · [the Box that holds them] · [the Thing it is]
// Each box is a Group split into two children:
//   shellGroup   — the puck/cylinder vessel (liftable)
//   contentGroup — the Things bedded inside (stay put when the shell lifts)
// Lifting the shell uncovers the content; it does not carry it away.
//
// Two orthogonal state axes:
//   ruby.opacity     — transparency: clear ↔ opaque   (can content be SEEN through the shell)
//   amethyst.locked  — lift-lock:    open  ↔ locked    (can the lid be LIFTED from outside)
//   NOTE: locked walls the gesture, not the Architect's sight — a locked box still
//         renders its content visible to the sovereign. Glass to you, wall to others.
//   (amethyst.locked is canon storage; it transports once at_routes box payload carries amethyst.)
//
// Content reach (ruby.reach): private · keyed · posted
//   private = stays in the box · keyed = a paste-code grants entry · posted = semi-public
//
// Content kind (ruby.content): null | "heart" | … — bedded renderers in contentGroup.
//   "heart" → a beating heart (lub-dub pulse). Take off the box, it's alive.
//
// Lift (anime.js easeOutBack, manual-tween fallback): shellGroup.position.y rises,
//   contentGroup stays bedded. API: CS.boxes.toggleLift(id) / liftAll() / dropAll().
//
// Geometry (ruby): radius, puck_height, segments, color, emissive, opacity, height,
//   orbit_speed, bob_amplitude, content, reach
//   special: null | "half_pair"  (subu only — two mirrored half-pucks)
//   half_gap: Y gap between the two half-pucks (half_pair only)
//
// Called by init-cosmostack after ui.init:
//   if (window.CS.boxes) window.CS.boxes.init({ scene: scene, THREE: THREE, bus: bus });

window.CS = window.CS || {};

(function() {
  'use strict';
  if (typeof window === 'undefined') return;

  var _scene = null;
  var _THREE = null;
  var _bus = null;
  var _boxGroups = {}; // boxId → THREE.Group
  var _boxData = [];   // raw box objects from API
  var _animating = [];  // { group, speed, phase, bobAmp, bobPhase } for animate()
  var _labelSprites = [];
  var _hearts = [];     // bedded heart groups — pulsed in animate()

  function hexColor(str) {
    if (!str) return HXC.num('grey-2', 0x121212);
    return parseInt(str.replace('#', ''), 16);
  }

  // ── Lift tween: anime.js when present, manual easeOutBack otherwise ──
  var _tweens = []; // manual fallback: { obj, from, to, start, dur }
  function easeOutBack(t) {
    var c1 = 1.70158, c3 = c1 + 1;
    return 1 + c3 * Math.pow(t - 1, 3) + c1 * Math.pow(t - 1, 2);
  }
  function tweenY(group, toY, dur) {
    if (!group) return;
    if (window.anime) {
      window.anime.remove(group.position);
      window.anime({ targets: group.position, y: toY, duration: dur, easing: 'easeOutBack' });
      return;
    }
    _tweens = _tweens.filter(function(t) { return t.obj !== group.position; });
    _tweens.push({ obj: group.position, from: group.position.y, to: toY, start: performance.now(), dur: dur });
  }
  function stepTweens(now) {
    if (!_tweens.length) return;
    _tweens = _tweens.filter(function(t) {
      var p = Math.min(1, (now - t.start) / t.dur);
      t.obj.y = t.from + (t.to - t.from) * easeOutBack(p);
      return p < 1;
    });
  }

  // ── Beating heart — bedded content. Take off the box, it's alive. ──
  function makeHeart(THREE, color) {
    var s = new THREE.Shape();
    var x = 0, y = 0;
    s.moveTo(x + 0.5, y + 0.5);
    s.bezierCurveTo(x + 0.5, y + 0.5, x + 0.4, y, x, y);
    s.bezierCurveTo(x - 0.6, y, x - 0.6, y + 0.7, x - 0.6, y + 0.7);
    s.bezierCurveTo(x - 0.6, y + 1.1, x - 0.3, y + 1.54, x + 0.5, y + 1.9);
    s.bezierCurveTo(x + 1.2, y + 1.54, x + 1.6, y + 1.1, x + 1.6, y + 0.7);
    s.bezierCurveTo(x + 1.6, y + 0.7, x + 1.6, y, x + 1.0, y);
    s.bezierCurveTo(x + 0.7, y, x + 0.5, y + 0.5, x + 0.5, y + 0.5);
    var geom = new THREE.ExtrudeGeometry(s, { depth: 0.5, bevelEnabled: true, bevelThickness: 0.25, bevelSize: 0.18, bevelSegments: 4 });
    geom.center();
    var mat = new THREE.MeshStandardMaterial({
      color: color || HXC.num('grey-7', 0x8B8B8B), emissive: HXC.num('grey-7', 0x8B8B8B), emissiveIntensity: 0.55,
      metalness: 0.25, roughness: 0.35,
    });
    var mesh = new THREE.Mesh(geom, mat);
    var heart = new THREE.Group();
    heart.add(mesh);
    mesh.rotation.z = Math.PI;     // heart shape draws point-up; flip to point-down
    heart.userData.baseScale = 1.6;
    heart.scale.setScalar(heart.userData.baseScale);
    heart.userData.isHeart = true; // animate() pulses these
    return heart;
  }
  // lub-dub envelope → scale multiplier, ~0.95s cycle
  function heartbeat(now) {
    var p = (now % 950) / 950;
    function pulse(c, w, a) { var d = (p - c) / w; return a * Math.exp(-d * d * 4); }
    return 1 + pulse(0.06, 0.05, 0.20) + pulse(0.20, 0.06, 0.12);
  }

  // ── Lock cue — glyph that says "locked to others, glass to you" ──
  function makeLockCue(THREE) {
    var canvas = document.createElement('canvas');
    canvas.width = 64; canvas.height = 64;
    var ctx = canvas.getContext('2d');
    ctx.font = '44px sans-serif';
    ctx.textAlign = 'center'; ctx.textBaseline = 'middle';
    ctx.fillText('\u{1F512}', 32, 36);
    var tex = new THREE.CanvasTexture(canvas);
    var mat = new THREE.SpriteMaterial({ map: tex, transparent: true, opacity: 0.9, depthWrite: false, depthTest: false });
    var sprite = new THREE.Sprite(mat);
    sprite.scale.set(1.6, 1.6, 1);
    return sprite;
  }

  function makeLabel(THREE, text, color) {
    var canvas = document.createElement('canvas');
    canvas.width = 256; canvas.height = 48;
    var ctx = canvas.getContext('2d');
    ctx.clearRect(0, 0, 256, 48);
    ctx.font = 'bold 22px monospace';
    ctx.fillStyle = color || '#A7A7A7';
    ctx.textAlign = 'center';
    ctx.fillText(text, 128, 32);
    var tex = new THREE.CanvasTexture(canvas);
    var mat = new THREE.SpriteMaterial({ map: tex, transparent: true, opacity: 0.8, depthWrite: false });
    var sprite = new THREE.Sprite(mat);
    sprite.scale.set(4, 0.75, 1);
    return sprite;
  }

  function spawnFullPuck(box) {
    var r = box.ruby || {};
    var radius     = parseFloat(r.radius)      || 8;
    var puckHeight = parseFloat(r.puck_height) || 0.6;
    var segments   = parseInt(r.segments)      || 64;
    var stackY     = box._stackY != null ? box._stackY : (parseFloat(r.height) || 0);
    var color      = hexColor(r.color);
    var emissive   = hexColor(r.emissive);
    var opacity    = parseFloat(r.opacity);
    if (isNaN(opacity)) opacity = 0.6;

    var geom = new _THREE.CylinderGeometry(radius, radius, puckHeight, segments);
    var mat  = new _THREE.MeshStandardMaterial({
      color: color,
      emissive: emissive,
      emissiveIntensity: 0.4,
      metalness: 0.6,
      roughness: 0.5,
      opacity: opacity,
      transparent: true,
      side: _THREE.DoubleSide,
      depthWrite: false,
    });

    var group = new _THREE.Group();
    var mesh  = new _THREE.Mesh(geom, mat);
    group.add(mesh);

    // Wireframe accent ring
    var wMat = new _THREE.MeshBasicMaterial({
      color: color,
      wireframe: true,
      opacity: 0.12,
      transparent: true,
    });
    var wMesh = new _THREE.Mesh(geom, wMat);
    group.add(wMesh);

    group.position.set(0, stackY, 0);
    group.userData.boxId   = box.id;
    group.userData.boxOnyx = box.onyx;
    return group;
  }

  function spawnTorusPair(box) {
    var r = box.ruby || {};
    var outerR     = parseFloat(r.torus_radius) || 6;
    var innerR     = parseFloat(r.torus_inner)  || (outerR * 0.5);
    var puckHeight = parseFloat(r.puck_height)  || 1.2;
    var stackY     = box._stackY != null ? box._stackY : (parseFloat(r.height) || 0);
    var gap        = parseFloat(r.half_gap)     || 3;
    var color      = hexColor(r.color);
    var emissive   = hexColor(r.emissive);
    var opacity    = parseFloat(r.opacity);
    if (isNaN(opacity)) opacity = 0.72;

    var extrudeSettings = { depth: puckHeight, bevelEnabled: false };

    // Flat half-ring shape: outer arc startAngle→endAngle, then inner arc back
    function makeHalfShape(startAngle, endAngle) {
      var shape = new _THREE.Shape();
      shape.moveTo(Math.cos(startAngle) * outerR, Math.sin(startAngle) * outerR);
      shape.absarc(0, 0, outerR, startAngle, endAngle, false);
      shape.lineTo(Math.cos(endAngle) * innerR, Math.sin(endAngle) * innerR);
      shape.absarc(0, 0, innerR, endAngle, startAngle, true);
      shape.closePath();
      return shape;
    }

    function makeMat(alpha) {
      return new _THREE.MeshStandardMaterial({
        color: color,
        emissive: emissive,
        emissiveIntensity: 0.55,
        metalness: 0.7,
        roughness: 0.38,
        opacity: alpha,
        transparent: true,
        side: _THREE.DoubleSide,
        depthWrite: false,
      });
    }

    var group = new _THREE.Group();
    var yOff  = -(puckHeight / 2); // center thickness on the Y plane after rotation

    // Lower half-puck (past) — outer arc PI→2PI, laid flat, gap below center
    var geomLo = new _THREE.ExtrudeGeometry(makeHalfShape(Math.PI, Math.PI * 2), extrudeSettings);
    var meshLo = new _THREE.Mesh(geomLo, makeMat(opacity));
    meshLo.rotation.x = -Math.PI / 2;
    meshLo.position.y = -(gap / 2) + yOff;
    group.add(meshLo);

    // Upper half-puck (future) — outer arc 0→PI, gap above center
    var geomHi = new _THREE.ExtrudeGeometry(makeHalfShape(0, Math.PI), extrudeSettings);
    var meshHi = new _THREE.Mesh(geomHi, makeMat(opacity * 0.85));
    meshHi.rotation.x = -Math.PI / 2;
    meshHi.position.y = (gap / 2) + yOff;
    group.add(meshHi);

    // Wireframe accents
    var wLo = new _THREE.Mesh(geomLo, new _THREE.MeshBasicMaterial({ color: color, wireframe: true, opacity: 0.18, transparent: true }));
    wLo.rotation.x = -Math.PI / 2;
    wLo.position.y = -(gap / 2) + yOff;
    group.add(wLo);

    var wHi = new _THREE.Mesh(geomHi, new _THREE.MeshBasicMaterial({ color: color, wireframe: true, opacity: 0.18, transparent: true }));
    wHi.rotation.x = -Math.PI / 2;
    wHi.position.y = (gap / 2) + yOff;
    group.add(wHi);

    group.position.set(0, stackY, 0);
    group.userData.boxId   = box.id;
    group.userData.boxOnyx = box.onyx;
    group.userData.isTorus = true;
    group.userData.torusR  = outerR;
    group.userData.innerR  = innerR;
    group.userData.gapY    = gap;
    return group;
  }

  function spawnHalfPair(box) {
    var r = box.ruby || {};
    var radius     = parseFloat(r.radius)      || 8;
    var puckHeight = parseFloat(r.puck_height) || 0.6;
    var segments   = parseInt(r.segments)      || 64;
    var stackY     = box._stackY != null ? box._stackY : (parseFloat(r.height) || 0);
    var gap        = parseFloat(r.half_gap)    || 2;
    var color      = hexColor(r.color);
    var emissive   = hexColor(r.emissive);
    var opacity    = parseFloat(r.opacity);
    if (isNaN(opacity)) opacity = 0.72;

    function makeMat(alpha) {
      return new _THREE.MeshStandardMaterial({
        color: color,
        emissive: emissive,
        emissiveIntensity: 0.45,
        metalness: 0.65,
        roughness: 0.45,
        opacity: alpha,
        transparent: true,
        side: _THREE.DoubleSide,
        depthWrite: false,
      });
    }

    var group = new _THREE.Group();

    // Lower half (past) — half-cylinder opening toward +Z
    var geomLo = new _THREE.CylinderGeometry(radius, radius, puckHeight, segments, 1, false, 0, Math.PI);
    var meshLo = new _THREE.Mesh(geomLo, makeMat(opacity));
    meshLo.position.y = -(gap / 2);
    group.add(meshLo);

    // Upper half (future) — half-cylinder opening toward -Z (mirrored)
    var geomHi = new _THREE.CylinderGeometry(radius, radius, puckHeight, segments, 1, false, 0, Math.PI);
    var meshHi = new _THREE.Mesh(geomHi, makeMat(opacity * 0.85));
    meshHi.rotation.y = Math.PI; // mirror to face opposite direction
    meshHi.position.y = (gap / 2);
    group.add(meshHi);

    // Wireframe accents
    [[geomLo, 0, -(gap / 2)], [geomHi, Math.PI, (gap / 2)]].forEach(function(args) {
      var geom = args[0], rotY = args[1], posY = args[2];
      var wm = new _THREE.MeshBasicMaterial({ color: color, wireframe: true, opacity: 0.15, transparent: true });
      var wMesh = new _THREE.Mesh(geom, wm);
      wMesh.rotation.y = rotY;
      wMesh.position.y = posY;
      group.add(wMesh);
    });

    group.position.set(0, stackY, 0);
    group.userData.boxId   = box.id;
    group.userData.boxOnyx = box.onyx;
    return group;
  }

  function buildBoxes(boxes) {
    _boxData = boxes || [];
    _animating = [];

    // Sort by existing height to preserve relative order, then floor-align:
    // first puck bottom at Y=0 (center = puckHeight/2), each subsequent spaced by puckHeight+gap
    var stackGap = 3.0;
    _boxData.sort(function(a, b) {
      return (parseFloat((a.ruby||{}).height)||0) - (parseFloat((b.ruby||{}).height)||0);
    });
    _boxData.forEach(function(box, index) {
      var ph = parseFloat((box.ruby||{}).puck_height) || 0.6;
      box._stackY = (ph / 2) + (index * (ph + stackGap));
    });

    _boxData.forEach(function(box) {
      var r = box.ruby || {};
      // subu uses puck-donut (flat ring, rectangular cross-section) when shape='torus'
      var isTorus    = r.shape === 'torus' && box.onyx === 'subu';
      var isHalfPair = !isTorus && r.special === 'half_pair' && box.onyx === 'subu';
      var group = isTorus ? spawnTorusPair(box) : (isHalfPair ? spawnHalfPair(box) : spawnFullPuck(box));

      // ── Decouple: shell (everything spawned) vs content (bedded, stays on lift) ──
      var shellGroup = new _THREE.Group();
      group.children.slice().forEach(function(ch) { shellGroup.add(ch); }); // reparent shell meshes
      group.add(shellGroup);
      var contentGroup = new _THREE.Group();
      group.add(contentGroup);
      group.userData.shellGroup   = shellGroup;
      group.userData.contentGroup = contentGroup;
      group.userData.lifted       = false;
      group.userData.liftHeight   = (parseFloat(r.radius) || 8) * 1.5 + 6;

      // Label belongs to content — it names the Thing, not the lid
      var labelY = (parseFloat(r.radius) || 8) + 1.2;
      var label = makeLabel(_THREE, box.onyx, '#8B8B8B');
      label.position.set(0, labelY, 0);
      contentGroup.add(label);
      _labelSprites.push(label);

      // Bedded content renderers (ruby.content) — revealed when the shell lifts
      if (r.content === 'heart') {
        var heart = makeHeart(_THREE, hexColor(r.color) || HXC.num('grey-7', 0x8B8B8B));
        heart.position.set(0, 2.2, 0); // sit clear of the slab, bedded where the lid was
        contentGroup.add(heart);
        _hearts.push(heart);
      }

      // Lock cue (amethyst.locked) — wall to others, glass to you.
      // Dormant until the backend box payload carries amethyst.
      if ((box.amethyst || {}).locked) {
        var lock = makeLockCue(_THREE);
        lock.position.set((parseFloat(r.radius) || 8) * 0.62, labelY, 0);
        contentGroup.add(lock);
        group.userData.locked = true;
      }

      _scene.add(group);
      _boxGroups[box.id] = group;

      // Register for animation
      var speed   = parseFloat(r.orbit_speed)   || 0.0008;
      var bobAmp  = parseFloat(r.bob_amplitude) || 0;
      _animating.push({
        group:    group,
        speed:    speed,
        phase:    Math.random() * Math.PI * 2,
        bobAmp:   bobAmp,
        bobBase:  box._stackY,
      });

      var shapeTag = isTorus ? ' [puck-donut]' : (isHalfPair ? ' [half-pair]' : '');
      console.log('◈ Box: ' + box.onyx + shapeTag +
        ' r=' + (r.radius||r.torus_radius||'8') + ' y=' + box._stackY.toFixed(2));
    });
  }

  function positionDiceInBoxes(pieces) {
    pieces.forEach(function(piece) {
      var boxId = piece.globData && piece.globData.box_id;
      if (!boxId || !_boxGroups[boxId]) return;
      var group  = _boxGroups[boxId];
      var boxObj = _boxData.find(function(b) { return b.id === boxId; }) || {};
      var r      = boxObj.ruby || {};
      var stackY = boxObj._stackY != null ? boxObj._stackY : (parseFloat(r.height) || 0);
      var angle  = Math.random() * Math.PI * 2;
      var x, y, z;

      if (group.userData.isTorus) {
        // Float dice inside the hole of the puck-donut, separated by suit
        var suit    = piece.globData && piece.globData.sapphire;
        var gap     = group.userData.gapY || 3;
        y = suit === 'past'   ? stackY - gap * 0.35
          : suit === 'future' ? stackY + gap * 0.35
          : stackY;
        var innerR = (group.userData.innerR || group.userData.torusR * 0.5) * 0.8;
        x = Math.cos(angle) * innerR;
        z = Math.sin(angle) * innerR;
      } else {
        var radius = parseFloat(r.radius) || 8;
        var innerR = radius * 0.5;
        x = Math.cos(angle) * innerR;
        y = stackY;
        z = Math.sin(angle) * innerR;
      }

      piece.worldPos.x = x;
      piece.worldPos.y = y;
      if (piece.root) piece.root.position.set(x, y, z);
    });
  }

  function animate(t) {
    var now = t || performance.now();
    _animating.forEach(function(a) {
      a.group.rotation.y = a.phase + now * a.speed;
      if (a.bobAmp > 0) {
        a.group.position.y = a.bobBase + Math.sin(now * 0.0008 + a.phase) * a.bobAmp;
      }
    });
    if (_hearts.length) {
      var beat = heartbeat(now);
      for (var i = 0; i < _hearts.length; i++) {
        _hearts[i].scale.setScalar((_hearts[i].userData.baseScale || 1.6) * beat);
      }
    }
    stepTweens(now); // manual lift fallback (no-op when anime.js drives)
  }

  // ── Lift: raise the shell, leave the content bedded ──
  function setLift(group, up) {
    if (!group || !group.userData.shellGroup) return;
    group.userData.lifted = !!up;
    var h = group.userData.liftHeight || 14;
    tweenY(group.userData.shellGroup, up ? h : 0, up ? 460 : 380);
  }
  function toggleLift(boxId) {
    var g = _boxGroups[boxId];
    if (g) setLift(g, !g.userData.lifted);
    return g ? g.userData.lifted : false;
  }
  function liftAll() { Object.keys(_boxGroups).forEach(function(id) { setLift(_boxGroups[id], true); }); }
  function dropAll() { Object.keys(_boxGroups).forEach(function(id) { setLift(_boxGroups[id], false); }); }

  function init(deps) {
    _scene = deps.scene;
    _THREE = deps.THREE || window.THREE;
    _bus   = deps.bus;

    if (!_scene || !_THREE) {
      console.warn('◈ cs-boxes: missing scene or THREE — aborting');
      return;
    }
    if (!_THREE.CylinderGeometry || !_THREE.ExtrudeGeometry) {
      console.warn('◈ cs-boxes: THREE geometry classes not available');
      return;
    }

    // Fetch box data from cosmostack state
    fetch('/api/worlds/cosmostack/state')
      .then(function(r) { return r.json(); })
      .then(function(state) {
        var boxes = state.boxes || [];
        if (boxes.length === 0) {
          console.warn('◈ cs-boxes: no boxes in state');
          return;
        }
        buildBoxes(boxes);
        console.log('◈ cs-boxes: ' + boxes.length + ' box pucks rendered');

        if (_bus) {
          _bus.on('piecesChanged', function(pieces) {
            if (_boxData.length > 0) positionDiceInBoxes(pieces);
          });
          // If the world emits box clicks, lifting the lid is the gesture
          _bus.on('boxClicked', function(payload) {
            var id = payload && (payload.boxId || payload.id);
            if (id && _boxGroups[id]) toggleLift(id);
          });
        }
      })
      .catch(function(e) {
        console.warn('◈ cs-boxes: failed to fetch state:', e);
      });
  }

  // Hook into the main animate loop via CS.bus frame event if available
  window.addEventListener('cs:frame', function(e) {
    animate(e.detail && e.detail.t);
  });

  window.CS.boxes = {
    init: init,
    animate: animate,
    toggleLift: toggleLift,
    liftAll: liftAll,
    dropAll: dropAll,
    getGroups: function() { return _boxGroups; },
    getData: function() { return _boxData; },
  };

  console.log('◈ cs-boxes chip loaded (waiting for init)');
})();
```
