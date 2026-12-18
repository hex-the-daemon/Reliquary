---
Name: cs-geometry
Kind: chip
Body:
  title: cs-geometry
Data:
  load_order: 110
Loc:
  world:
  - cosmostack
Time:
  edited: 1796176107
Access:
  visibility: public
---

# cs-geometry

The exact body served at `/init/chips/cs-geometry.js`.

```javascript
// init-cs-geometry.js — Platonic net layout math for Cosmostack
// Pure geometry: polygonVerts, BFS net layout, subdivision collectors, pack utils
// load_order: 110 (after cs-constants at 100, before init-cosmostack at 150)
window.CS = window.CS || {};

(function() {

  var _segments = [];
  var _points = [];

  function polygonVerts(sides, radius, cx, cy, rotation) {
    var pts = [];
    for (var i = 0; i < sides; i++) {
      var angle = rotation + (i / sides) * Math.PI * 2;
      pts.push([cx + Math.cos(angle) * radius, cy + Math.sin(angle) * radius]);
    }
    return pts;
  }

  // ══════════════════════════════════════════════
  // Subdivision collectors — work in XY, z used for stacking
  // ══════════════════════════════════════════════

  var _segments = [];
  var _points = [];

  function collectLine(ax, ay, bx, by) {
    _segments.push(ax, ay, bx, by);
  }

  function collectTriSub(v0, v1, v2, n) {
    function pt(i, j) {
      var w0 = (n - i - j) / n, w1 = i / n, w2 = j / n;
      return [v0[0] * w0 + v1[0] * w1 + v2[0] * w2, v0[1] * w0 + v1[1] * w1 + v2[1] * w2];
    }
    for (var i = 0; i <= n; i++) {
      for (var j = 0; j <= n - i; j++) {
        var p = pt(i, j);
        _points.push(p[0], p[1]);
        if (i < n - j) { var p2 = pt(i + 1, j); collectLine(p[0], p[1], p2[0], p2[1]); }
        if (j < n - i) { var p3 = pt(i, j + 1); collectLine(p[0], p[1], p3[0], p3[1]); }
        if (i > 0 && j < n - i + 1) { var p4 = pt(i - 1, j + 1); collectLine(p[0], p[1], p4[0], p4[1]); }
      }
    }
  }

  function collectQuadSub(v0, v1, v2, v3, n) {
    function pt(i, j) {
      var u = i / n, w = j / n;
      return [
        v0[0] * (1 - u) * (1 - w) + v1[0] * u * (1 - w) + v2[0] * u * w + v3[0] * (1 - u) * w,
        v0[1] * (1 - u) * (1 - w) + v1[1] * u * (1 - w) + v2[1] * u * w + v3[1] * (1 - u) * w
      ];
    }
    for (var i = 0; i <= n; i++) {
      for (var j = 0; j <= n; j++) {
        var p = pt(i, j);
        _points.push(p[0], p[1]);
        if (i < n) { var pr = pt(i + 1, j); collectLine(p[0], p[1], pr[0], pr[1]); }
        if (j < n) { var pu = pt(i, j + 1); collectLine(p[0], p[1], pu[0], pu[1]); }
      }
    }
  }

  function collectPentSub(verts, n) {
    var cx = 0, cy = 0;
    for (var i = 0; i < verts.length; i++) { cx += verts[i][0]; cy += verts[i][1]; }
    cx /= verts.length; cy /= verts.length;
    var center = [cx, cy];
    for (var i = 0; i < 5; i++) {
      collectTriSub(center, verts[i], verts[(i + 1) % 5], n);
    }
  }

  // ══════════════════════════════════════════════
  // BFS net layout — unfolds faces in XY plane
  // Face 0 placed at origin [0,0], net centered so face 0 stays at origin
  // ══════════════════════════════════════════════

  // Point-in-convex-polygon test (2D)
  function pointInConvexPoly(px, py, verts) {
    var n = verts.length;
    for (var i = 0; i < n; i++) {
      var j = (i + 1) % n;
      var ex = verts[j][0] - verts[i][0];
      var ey = verts[j][1] - verts[i][1];
      var tx = px - verts[i][0];
      var ty = py - verts[i][1];
      if (ex * ty - ey * tx < 0) return false; // outside this edge
    }
    return true;
  }

  // Proper segment-segment intersection with epsilon tolerance
  // Only detects proper crossings, not endpoint touches (shared vertices)
  function segmentsCross(ax, ay, bx, by, cx, cy, dx, dy) {
    var EPS = 1e-8;
    var d1 = (dx - cx) * (ay - cy) - (dy - cy) * (ax - cx);
    var d2 = (dx - cx) * (by - cy) - (dy - cy) * (bx - cx);
    var d3 = (bx - ax) * (cy - ay) - (by - ay) * (cx - ax);
    var d4 = (bx - ax) * (dy - ay) - (by - ay) * (dx - ax);
    if (((d1 > EPS && d2 < -EPS) || (d1 < -EPS && d2 > EPS)) &&
        ((d3 > EPS && d4 < -EPS) || (d3 < -EPS && d4 > EPS))) return true;
    return false;
  }

  // Check if polygon A overlaps polygon B via edge crossing
  function polygonsOverlap(vertsA, vertsB, margin) {
    for (var i = 0; i < vertsA.length; i++) {
      var j = (i + 1) % vertsA.length;
      for (var k = 0; k < vertsB.length; k++) {
        var l = (k + 1) % vertsB.length;
        if (segmentsCross(
          vertsA[i][0], vertsA[i][1], vertsA[j][0], vertsA[j][1],
          vertsB[k][0], vertsB[k][1], vertsB[l][0], vertsB[l][1]
        )) return true;
      }
    }
    return false;
  }

  function layoutNet(solid) {
    var faces = solid.face_indices;
    var adj = solid.face_adjacency;
    var sides = solid.face_sides;
    var nFaces = faces.length;

    var v0 = solid.vertices[faces[0][0]];
    var v1 = solid.vertices[faces[0][1]];
    var edgeLen3D = Math.sqrt(
      Math.pow(v1[0] - v0[0], 2) + Math.pow(v1[1] - v0[1], 2) + Math.pow(v1[2] - v0[2], 2)
    );
    var polyRadius = edgeLen3D / (2 * Math.sin(Math.PI / sides));
    var overlapShrink = edgeLen3D * 0.45;

    // Compute where face ni would go if unfolded from face fi via adjacency ai
    function computeNewFace(fi, ai, facePos) {
      var ni = adj[fi][ai].neighbor;
      var sharedEdge = adj[fi][ai].shared_edge;
      var myVerts = facePos[fi].verts;

      var localA = -1, localB = -1;
      for (var li = 0; li < faces[fi].length; li++) {
        if (faces[fi][li] === sharedEdge[0]) localA = li;
        if (faces[fi][li] === sharedEdge[1]) localB = li;
      }
      if (localA < 0 || localB < 0) return null;

      var edgeA = myVerts[localA];
      var edgeB = myVerts[localB];
      var edgeMid = [(edgeA[0] + edgeB[0]) / 2, (edgeA[1] + edgeB[1]) / 2];

      var edgeDx = edgeB[0] - edgeA[0];
      var edgeDy = edgeB[1] - edgeA[1];
      var edgeL = Math.sqrt(edgeDx * edgeDx + edgeDy * edgeDy);
      var perpX = -edgeDy / edgeL;
      var perpY = edgeDx / edgeL;

      var toCx = facePos[fi].center[0] - edgeMid[0];
      var toCy = facePos[fi].center[1] - edgeMid[1];
      if (perpX * toCx + perpY * toCy > 0) {
        perpX = -perpX; perpY = -perpY;
      }

      var apothem = polyRadius * Math.cos(Math.PI / sides);
      var newCx = edgeMid[0] + perpX * apothem;
      var newCy = edgeMid[1] + perpY * apothem;

      var nLocalA = -1;
      for (var nli = 0; nli < faces[ni].length; nli++) {
        if (faces[ni][nli] === sharedEdge[0]) nLocalA = nli;
      }

      var angleToEdgeB = Math.atan2(edgeB[1] - newCy, edgeB[0] - newCx);
      var newRot = angleToEdgeB - (nLocalA / sides) * Math.PI * 2;
      var newVerts = polygonVerts(sides, polyRadius, newCx, newCy, newRot);

      var distCheck = Math.hypot(newVerts[nLocalA][0] - edgeB[0], newVerts[nLocalA][1] - edgeB[1]);
      if (distCheck > 0.01) {
        var angleToEdgeA = Math.atan2(edgeA[1] - newCy, edgeA[0] - newCx);
        newRot = angleToEdgeA - (nLocalA / sides) * Math.PI * 2;
        newVerts = polygonVerts(sides, polyRadius, newCx, newCy, newRot);
      }

      return { ni: ni, fi: fi, center: [newCx, newCy], rotation: newRot, verts: newVerts,
               edgeA: edgeA, edgeB: edgeB, midpoint: edgeMid };
    }

    function hasOverlap(ni, newVerts, facePos) {
      var niNeighbors = {};
      for (var nai = 0; nai < adj[ni].length; nai++) niNeighbors[adj[ni][nai].neighbor] = true;
      for (var pi = 0; pi < facePos.length; pi++) {
        if (!facePos[pi]) continue;
        if (niNeighbors[pi]) continue;
        if (pi === ni) continue;
        if (polygonsOverlap(newVerts, facePos[pi].verts, overlapShrink)) return true;
      }
      return false;
    }

    // Vertex angle tracking — the key pruning constraint
    // Interior angle of regular p-gon: (p-2)*180/p degrees
    var interiorAngle = (sides - 2) * 180 / sides;
    // Max faces at any 2D vertex before angle exceeds 360° (allow exact 360° = flat)
    var maxFacesAtVertex = Math.floor(360 / interiorAngle);
    // Hash grid for vertex positions
    var gridRes = edgeLen3D / 100;
    var vertexGrid = {};

    function vtxKey(x, y) {
      return Math.round(x / gridRes) + ',' + Math.round(y / gridRes);
    }

    function canPlaceVerts(verts) {
      for (var i = 0; i < verts.length; i++) {
        var k = vtxKey(verts[i][0], verts[i][1]);
        if ((vertexGrid[k] || 0) >= maxFacesAtVertex) return false;
      }
      return true;
    }

    function markVerts(verts, delta) {
      for (var i = 0; i < verts.length; i++) {
        var k = vtxKey(verts[i][0], verts[i][1]);
        vertexGrid[k] = (vertexGrid[k] || 0) + delta;
      }
    }

    // Two-phase layout: greedy BFS first, backtracking only if stuck
    var solvedPos = null, solvedHinges = null;

    // Phase 1: Greedy BFS — place faces in BFS order, first valid slot wins
    function greedyBFS(startFace) {
      var facePos = new Array(nFaces);
      var placed = new Array(nFaces).fill(false);
      var hinges = [];
      var vGrid = {};

      function vk(x, y) { return Math.round(x / gridRes) + ',' + Math.round(y / gridRes); }
      function mv(verts, d) { for (var i = 0; i < verts.length; i++) { var k = vk(verts[i][0], verts[i][1]); vGrid[k] = (vGrid[k] || 0) + d; } }
      function cv(verts) { for (var i = 0; i < verts.length; i++) { var k = vk(verts[i][0], verts[i][1]); if ((vGrid[k] || 0) >= maxFacesAtVertex) return false; } return true; }

      var seedVerts = polygonVerts(sides, polyRadius, 0, 0, Math.PI / 2);
      facePos[startFace] = { center: [0, 0], rotation: Math.PI / 2, verts: seedVerts, parentFace: -1 };
      placed[startFace] = true;
      mv(seedVerts, +1);

      var queue = [startFace];
      var placedCount = 1;

      while (queue.length > 0 && placedCount < nFaces) {
        var fi = queue.shift();
        for (var ai = 0; ai < adj[fi].length; ai++) {
          var ni = adj[fi][ai].neighbor;
          if (placed[ni]) continue;
          var result = computeNewFace(fi, ai, facePos);
          if (!result) continue;
          if (!cv(result.verts)) continue;
          if (hasOverlap(result.ni, result.verts, facePos)) continue;

          facePos[ni] = { center: result.center, rotation: result.rotation, verts: result.verts, parentFace: fi };
          placed[ni] = true;
          mv(result.verts, +1);
          hinges.push({ faceA: fi, faceB: ni, edgeA: result.edgeA, edgeB: result.edgeB, midpoint: result.midpoint });
          placedCount++;
          queue.push(ni);
        }
      }

      if (placedCount === nFaces) return { pos: facePos, hinges: hinges };

      // Phase 2: if greedy missed some faces, try harder — find any valid placement
      // by checking all placed faces' unplaced neighbors
      var improved = true;
      while (improved && placedCount < nFaces) {
        improved = false;
        for (var fi2 = 0; fi2 < nFaces; fi2++) {
          if (!placed[fi2]) continue;
          for (var ai3 = 0; ai3 < adj[fi2].length; ai3++) {
            var ni2 = adj[fi2][ai3].neighbor;
            if (placed[ni2]) continue;
            var r2 = computeNewFace(fi2, ai3, facePos);
            if (!r2) continue;
            if (!cv(r2.verts)) continue;
            if (hasOverlap(r2.ni, r2.verts, facePos)) continue;
            facePos[ni2] = { center: r2.center, rotation: r2.rotation, verts: r2.verts, parentFace: fi2 };
            placed[ni2] = true;
            mv(r2.verts, +1);
            hinges.push({ faceA: fi2, faceB: ni2, edgeA: r2.edgeA, edgeB: r2.edgeB, midpoint: r2.midpoint });
            placedCount++;
            improved = true;
          }
        }
      }

      if (placedCount === nFaces) return { pos: facePos, hinges: hinges };
      return null;
    }

    // Try each face as BFS root — different start faces produce different tree shapes
    for (var startFace = 0; startFace < nFaces; startFace++) {
      if (solvedPos) break;
      var result = greedyBFS(startFace);
      if (result) {
        solvedPos = result.pos;
        solvedHinges = result.hinges;
        console.log('◇ layoutNet: all ' + nFaces + ' faces placed (greedy BFS, start=' + startFace + ')');
      }
    }

    // Phase 3: full backtracking as last resort (with tighter limit for triangles)
    if (!solvedPos) {
      var btNodes = 0;
      var BT_LIMIT = sides === 3 ? 500000 : 5000000; // triangles explode, limit harder

      function backtrack(facePos, placed, hinges, placedCount) {
        if (solvedPos || btNodes > BT_LIMIT) return;
        btNodes++;
        if (placedCount === nFaces) {
          solvedPos = [];
          solvedHinges = hinges.slice();
          for (var i = 0; i < nFaces; i++) solvedPos[i] = facePos[i];
          return;
        }
        var unplacedOptions = {};
        for (var fi = 0; fi < nFaces; fi++) {
          if (!placed[fi]) continue;
          for (var ai = 0; ai < adj[fi].length; ai++) {
            var ni = adj[fi][ai].neighbor;
            if (placed[ni]) continue;
            if (!unplacedOptions[ni]) unplacedOptions[ni] = [];
            unplacedOptions[ni].push({ fi: fi, ai: ai });
          }
        }
        var faceKeys = Object.keys(unplacedOptions);
        if (faceKeys.length === 0) return;
        faceKeys.sort(function(a, b) { return unplacedOptions[a].length - unplacedOptions[b].length; });
        var targetFace = parseInt(faceKeys[0]);
        var options = unplacedOptions[targetFace];
        for (var oi = 0; oi < options.length; oi++) {
          if (solvedPos || btNodes > BT_LIMIT) return;
          var opt = options[oi];
          var r = computeNewFace(opt.fi, opt.ai, facePos);
          if (!r) continue;
          if (!canPlaceVerts(r.verts)) continue;
          if (hasOverlap(r.ni, r.verts, facePos)) continue;
          facePos[targetFace] = { center: r.center, rotation: r.rotation, verts: r.verts, parentFace: opt.fi };
          placed[targetFace] = true;
          markVerts(r.verts, +1);
          hinges.push({ faceA: opt.fi, faceB: targetFace, edgeA: r.edgeA, edgeB: r.edgeB, midpoint: r.midpoint });
          backtrack(facePos, placed, hinges, placedCount + 1);
          if (solvedPos) return;
          facePos[targetFace] = undefined;
          placed[targetFace] = false;
          markVerts(r.verts, -1);
          hinges.pop();
        }
      }

      for (var sf2 = 0; sf2 < nFaces; sf2++) {
        if (solvedPos) break;
        btNodes = 0;
        vertexGrid = {};
        var fp = new Array(nFaces);
        var pl = new Array(nFaces).fill(false);
        var hn = [];
        var sv = polygonVerts(sides, polyRadius, 0, 0, Math.PI / 2);
        fp[sf2] = { center: [0, 0], rotation: Math.PI / 2, verts: sv, parentFace: -1 };
        pl[sf2] = true;
        markVerts(sv, +1);
        backtrack(fp, pl, hn, 1);
        if (solvedPos) console.log('◇ layoutNet: all ' + nFaces + ' faces placed (backtrack, start=' + sf2 + ', nodes=' + btNodes + ')');
      }
    }

    if (solvedPos) {
      return { positions: solvedPos, hinges: solvedHinges, polyRadius: polyRadius };
    }

    // Fallback: simple grid — every face gets its own slot, guaranteed no overlap
    console.warn('◇ layoutNet: backtracking failed, using grid layout (' + nFaces + ' faces)');
    return layoutGrid(nFaces, sides, polyRadius);
  }

  // Grid layout — places each face independently in a row/column grid
  // No adjacency, no unfolding, no overlap. Just shows every face.
  function layoutGrid(nFaces, sides, polyRadius) {
    var spacing = polyRadius * 2.5;
    var cols = Math.ceil(Math.sqrt(nFaces));
    var facePos = new Array(nFaces);
    var hinges = [];

    for (var fi = 0; fi < nFaces; fi++) {
      var col = fi % cols;
      var row = Math.floor(fi / cols);
      var cx = col * spacing;
      var cy = -row * spacing;
      var verts = polygonVerts(sides, polyRadius, cx, cy, Math.PI / 2);
      facePos[fi] = { center: [cx, cy], rotation: Math.PI / 2, verts: verts, parentFace: fi === 0 ? -1 : 0 };
    }

    console.log('◇ layoutGrid: ' + nFaces + ' faces in ' + cols + '×' + Math.ceil(nFaces / cols) + ' grid');
    return { positions: facePos, hinges: hinges, polyRadius: polyRadius };
  }

  var PACK_SOLIDS = [
    { faces: 20, idx: 4 }, { faces: 12, idx: 3 }, { faces: 8, idx: 2 },
    { faces: 6, idx: 1 }, { faces: 4, idx: 0 }
  ];
  function packFaces(n) {
    if (n <= 0) return [];
    for (var i = 0; i < PACK_SOLIDS.length; i++) {
      if (n === PACK_SOLIDS[i].faces) return [PACK_SOLIDS[i].idx];
    }
    var remaining = n, result = [];
    for (var j = 0; j < PACK_SOLIDS.length; j++) {
      while (remaining >= PACK_SOLIDS[j].faces) {
        result.push(PACK_SOLIDS[j].idx);
        remaining -= PACK_SOLIDS[j].faces;
      }
    }
    if (remaining > 0) {
      for (var k = PACK_SOLIDS.length - 1; k >= 0; k--) {
        if (PACK_SOLIDS[k].faces >= remaining) { result.push(PACK_SOLIDS[k].idx); break; }
      }
    }
    return result;
  }

  function bestSolidForFaces(n) {
    if (n <= 4) return 0;   // Tetrahedron (4 faces)
    if (n <= 6) return 1;   // Cube (6)
    if (n <= 8) return 2;   // Octahedron (8)
    if (n <= 12) return 3;  // Dodecahedron (12)
    return 4;               // Icosahedron (20) — largest single die
  }

  window.CS.geometry = {
    polygonVerts: polygonVerts,
    collectLine: collectLine,
    collectTriSub: collectTriSub,
    collectQuadSub: collectQuadSub,
    collectPentSub: collectPentSub,
    resetCollectors: function() { _segments = []; _points = []; },
    getSegments: function() { return _segments; },
    getPoints: function() { return _points; },
    pointInConvexPoly: pointInConvexPoly,
    segmentsCross: segmentsCross,
    polygonsOverlap: polygonsOverlap,
    layoutNet: layoutNet,
    layoutGrid: layoutGrid,
    PACK_SOLIDS: PACK_SOLIDS,
    packFaces: packFaces,
    bestSolidForFaces: bestSolidForFaces
  };

  console.log('\u25c7 cs-geometry loaded');
})();
```
