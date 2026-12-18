---
Name: cs-dice
Kind: chip
Body:
  title: cs-dice sub-chip
Data:
  load_order: 146
Loc:
  world:
  - cosmostack
Time:
  edited: 1796176095
Access:
  visibility: public
---

# cs-dice

The exact body served at `/init/chips/cs-dice.js`.

```javascript
// init-cs-dice.js — Cosmostack die view transitions
// Exports: window.CS.dice
// Deps: THREE (CDN), window.CS (cs-constants)
// load_order: 146

(function() {
  if (typeof THREE === 'undefined') { console.warn('cs-dice: THREE not loaded'); return; }
  if (!window.CS || !window.CS.SOLIDS) { console.warn('cs-dice: cs-constants not loaded'); return; }

  window.CS = window.CS || {};

  // ── Callback injection ──
  var _getBehindCamera = null;
  var _updateAuraBox = null;

  function init(deps) {
    _getBehindCamera = deps.getBehindCamera;
    _updateAuraBox = deps.updateAuraBox;
  }

  // ── View mode helpers ──

  var STACK_RADIUS = 1.0;   // match glyph label size (scale 2 = diameter 2 = radius 1)
  var STACK_SPACING = 0.04; // tight gap between stacked faces

  function getCurrentSpatial(mode) {
    if (!mode) return 'fold';
    if (mode === 'closed') return 'closed';
    if (mode === 'flat') return 'flat';
    if (mode === 'flat-hinges') return 'flat-hinges';
    if (mode === 'fold') return 'fold';
    if (mode === 'stack') return 'stack';
    if (mode === 'exploded') return 'exploded';
    // Legacy compat
    if (mode.startsWith('flat')) return 'flat';
    if (mode.startsWith('fold')) return 'fold';
    if (mode.startsWith('stack')) return 'stack';
    return 'fold';
  }

  // ── Solid geometry transforms ──

  function computeSolidTransforms(solid, layout) {
    var faces = solid.face_indices;
    var verts = solid.vertices;
    var nFaces = faces.length;
    var transforms = new Array(nFaces);
    var _zAxis = new THREE.Vector3(0, 0, 1);

    // Compute grid bounds so we can position the solid beside it
    var gMinX = Infinity, gMaxX = -Infinity, gMinY = Infinity, gMaxY = -Infinity;
    for (var gi = 0; gi < nFaces; gi++) {
      var gp = layout.positions[gi];
      if (!gp) continue;
      if (gp.center[0] < gMinX) gMinX = gp.center[0];
      if (gp.center[0] > gMaxX) gMaxX = gp.center[0];
      if (gp.center[1] < gMinY) gMinY = gp.center[1];
      if (gp.center[1] > gMaxY) gMaxY = gp.center[1];
    }
    var gridCenterY = (gMinY + gMaxY) / 2;
    var gridWidth = gMaxX - gMinX;

    // Compute API edge length vs layout edge length
    var fv0 = faces[0];
    var apiV0 = verts[fv0[0]], apiV1 = verts[fv0[1]];
    var apiEdge = Math.sqrt(
      Math.pow(apiV1[0]-apiV0[0],2) + Math.pow(apiV1[1]-apiV0[1],2) + Math.pow(apiV1[2]-apiV0[2],2)
    );
    var layoutEdge = layout.polyRadius * 2 * Math.sin(Math.PI / solid.face_sides);
    // Scale solid so its edge length matches the layout face edge length
    var solidScale = layoutEdge / (apiEdge || 1);

    console.log('◇ solidTransforms: apiEdge=' + apiEdge.toFixed(3) +
      ' layoutEdge=' + layoutEdge.toFixed(3) + ' solidScale=' + solidScale.toFixed(3) +
      ' polyRadius=' + layout.polyRadius.toFixed(3));

    // Position solid at the CENTER of the grid (center of Thing Box)
    var gridCenterX = (gMinX + gMaxX) / 2;
    var solidOffsetX = gridCenterX;
    var solidOffsetY = gridCenterY;
    var solidOffsetZ = 0;

    for (var fi = 0; fi < nFaces; fi++) {
      var fv = faces[fi];
      // 3D face center (scaled + offset)
      var cx = 0, cy = 0, cz = 0;
      for (var vi = 0; vi < fv.length; vi++) {
        cx += verts[fv[vi]][0]; cy += verts[fv[vi]][1]; cz += verts[fv[vi]][2];
      }
      // Face center relative to solid origin (for normal orientation)
      var rawCx = cx / fv.length * solidScale;
      var rawCy = cy / fv.length * solidScale;
      var rawCz = cz / fv.length * solidScale;
      // Final world position with offset
      cx = rawCx + solidOffsetX;
      cy = rawCy + solidOffsetY;
      cz = rawCz + solidOffsetZ;

      // 3D face normal (cross product of first two edges — scale doesn't affect normal direction)
      var v0 = verts[fv[0]], v1 = verts[fv[1]], v2 = verts[fv[2]];
      var e1x = v1[0]-v0[0], e1y = v1[1]-v0[1], e1z = v1[2]-v0[2];
      var e2x = v2[0]-v0[0], e2y = v2[1]-v0[1], e2z = v2[2]-v0[2];
      var nx = e1y*e2z - e1z*e2y;
      var ny = e1z*e2x - e1x*e2z;
      var nz = e1x*e2y - e1y*e2x;
      var nl = Math.sqrt(nx*nx + ny*ny + nz*nz);
      nx /= nl; ny /= nl; nz /= nl;
      // Outward-facing normal (away from solid center/origin — use UN-OFFSET center)
      if (nx*rawCx + ny*rawCy + nz*rawCz < 0) { nx = -nx; ny = -ny; nz = -nz; }

      var normal = new THREE.Vector3(nx, ny, nz);

      // Rotation from Z axis to face normal
      var qNorm = new THREE.Quaternion().setFromUnitVectors(_zAxis, normal);

      // Twist alignment: use a known solid vertex to pin the rotation.
      var pos = layout.positions[fi];
      if (pos && pos.verts) {
        var sides = solid.face_sides;

        // Solid vertex 0 position relative to face center
        var sv0 = new THREE.Vector3(
          verts[fv[0]][0] * solidScale - rawCx,
          verts[fv[0]][1] * solidScale - rawCy,
          verts[fv[0]][2] * solidScale - rawCz
        );

        // Layout vertex 0 position relative to face center, rotated to 3D by qNorm
        var lv0 = new THREE.Vector3(
          pos.verts[0][0] - pos.center[0],
          pos.verts[0][1] - pos.center[1], 0
        ).applyQuaternion(qNorm);

        // Both are in the plane perpendicular to the face normal.
        var cross = new THREE.Vector3().crossVectors(lv0, sv0);
        var dot = lv0.dot(sv0);
        var twistAngle = Math.atan2(cross.dot(normal), dot);

        if (Math.abs(twistAngle) > 0.001) {
          var qTwist = new THREE.Quaternion().setFromAxisAngle(normal, twistAngle);
          qNorm.premultiply(qTwist);
        }
      }

      // 2D layout center for this face
      var cx2d = pos ? pos.center[0] : 0;
      var cy2d = pos ? pos.center[1] : 0;

      transforms[fi] = {
        gridCenter: new THREE.Vector3(cx2d, cy2d, 0),
        solidCenter: new THREE.Vector3(cx, cy, cz),
        rotation: qNorm
      };
    }
    return transforms;
  }

  // ── Stack positions ──

  function computeStackPositions(piece) {
    if (!piece.faceMeshes.length || !piece.netBounds || !piece.layoutData) return;
    var nFaces = piece.faceMeshes.length;
    var nb = piece.netBounds;
    var cx = (nb.minX + nb.maxX) / 2;
    var cy = (nb.minY + nb.maxY) / 2;
    var totalHeight = (nFaces - 1) * STACK_SPACING;
    // Scale factor: shrink from polyRadius to STACK_RADIUS
    var polyR = piece.layoutData.polyRadius;
    piece._stackScale = polyR > 0.001 ? STACK_RADIUS / polyR : 1;
    var transforms = [];
    for (var i = 0; i < nFaces; i++) {
      var fi = piece.faceMeshes[i].userData.faceIdx;
      var gridPos = piece.layoutData.positions[fi];
      if (!gridPos) continue;
      // Compute correction quaternion: undo the net layout rotation
      var correctionQuat = new THREE.Quaternion();
      if (gridPos.rotation !== undefined && Math.abs(gridPos.rotation) > 0.001) {
        correctionQuat.setFromAxisAngle(new THREE.Vector3(0, 0, 1), -gridPos.rotation);
      }
      // Also undo face 0's rotation so all faces share the same base orientation
      var face0Pos = piece.layoutData.positions[0];
      if (face0Pos && face0Pos.rotation !== undefined && Math.abs(face0Pos.rotation) > 0.001) {
        var face0Quat = new THREE.Quaternion().setFromAxisAngle(
          new THREE.Vector3(0, 0, 1), face0Pos.rotation);
        correctionQuat.multiply(face0Quat);
      }
      transforms[fi] = {
        gridCenter: new THREE.Vector3(gridPos.center[0], gridPos.center[1], 0),
        stackCenter: new THREE.Vector3(cx, cy, -totalHeight / 2 + i * STACK_SPACING),
        rotation: correctionQuat
      };
    }
    piece._stackTransforms = transforms;
  }

  // ── applyStack — animate faces into a tight z-stack ──

  function applyStack(piece, t) {
    var p = piece || null;
    if (!p || !p.layoutData || !p.currentSolid) return;

    var isFlat = t < 0.001;
    p.mylarGroup.visible = isFlat;
    p.incircleGroup.visible = isFlat;
    if (p._hingeLines) {
      for (var hli = 0; hli < p._hingeLines.length; hli++) {
        p._hingeLines[hli].visible = isFlat;
      }
    }

    // Wisp fly-away when stacking (same pattern as fold)
    if (!isFlat && !p._stackWispsFlewAway) {
      p._stackWispsFlewAway = true;
      var bc = _getBehindCamera ? _getBehindCamera() : new THREE.Vector3(0, 0, -100);
      for (var mhi = 0; mhi < p.mylarHandles.length; mhi++) {
        var mh = p.mylarHandles[mhi];
        mh._flyAway = true;
        mh._flyTarget = bc;
        mh.arrived = false;
        mh.flyDelay = mhi * 30;
        mh.flyStart = null;
        mh.group.visible = true;
      }
      for (var bhi = 0; bhi < p.auraBoxHandles.length; bhi++) {
        var bh = p.auraBoxHandles[bhi];
        bh._flyAway = true;
        bh._flyTarget = bc;
        bh.arrived = false;
        bh.flyDelay = bhi * 40;
        bh.flyStart = null;
        bh.group.visible = true;
      }
    } else if (isFlat && p._stackWispsFlewAway) {
      p._stackWispsFlewAway = false;
      for (var mhi2 = 0; mhi2 < p.mylarHandles.length; mhi2++) {
        var mh2 = p.mylarHandles[mhi2];
        mh2._flyAway = false;
        mh2.arrived = false;
        mh2.flyDelay = mhi2 * 20;
        mh2.flyStart = null;
        mh2.group.visible = true;
      }
      for (var bhi2 = 0; bhi2 < p.auraBoxHandles.length; bhi2++) {
        var bh2 = p.auraBoxHandles[bhi2];
        bh2._flyAway = false;
        bh2.arrived = false;
        bh2.flyDelay = bhi2 * 30;
        bh2.flyStart = null;
        bh2.group.visible = true;
      }
    }

    if (!p._stackTransforms) computeStackPositions(p);
    if (!p._stackTransforms) return;

    var nFaces = p.faceMeshes.length;
    var ss = p._stackScale || 1;
    // Scale lerp: 1 → stackScale
    var curScale = 1 + (ss - 1) * t;

    for (var mi = 0; mi < nFaces; mi++) {
      var mesh = p.faceMeshes[mi];
      var fi = mesh.userData.faceIdx;
      if (fi === undefined || !p._stackTransforms[fi]) continue;
      var xf = p._stackTransforms[fi];

      // Sequential face animation
      var faceT = Math.max(0, Math.min(1, t * nFaces - mi));
      var obj = mesh;
      // Per-face scale lerp
      var fScale = 1 + (ss - 1) * faceT;

      // Slerp rotation: identity at t=0, correction quaternion at t=1
      var identityQ = new THREE.Quaternion();
      var targetQ = xf.rotation || identityQ;

      if (faceT < 0.001) {
        obj.position.set(0, 0, 0);
        obj.quaternion.set(0, 0, 0, 1);
        obj.scale.set(1, 1, 1);
      } else if (faceT > 0.999) {
        obj.position.set(
          xf.stackCenter.x - xf.gridCenter.x * ss,
          xf.stackCenter.y - xf.gridCenter.y * ss,
          xf.stackCenter.z
        );
        obj.quaternion.copy(targetQ);
        obj.scale.set(ss, ss, 1);
      } else {
        // Lerp position: from grid origin to scaled stack center
        var tx = (xf.stackCenter.x - xf.gridCenter.x * fScale) * faceT;
        var ty = (xf.stackCenter.y - xf.gridCenter.y * fScale) * faceT;
        obj.position.set(tx, ty, xf.stackCenter.z * faceT);
        obj.quaternion.copy(identityQ).slerp(targetQ, faceT);
        obj.scale.set(fScale, fScale, 1);
      }
    }

    if (!p.auraLocked && _updateAuraBox) _updateAuraBox(p);

    // Show glyph label on top of stack when fully stacked (only for idle box pieces)
    if (p.labelSprite) {
      if (t > 0.95) {
        p.labelSprite.visible = (p.renderTier === 'box');
        if (p.nameSprite) p.nameSprite.visible = (p.renderTier === 'box');
        var nb = p.netBounds;
        var scx = nb ? (nb.minX + nb.maxX) / 2 : 0;
        var scy = nb ? (nb.minY + nb.maxY) / 2 : 0;
        var topZ = ((nFaces - 1) * STACK_SPACING) / 2 + 0.15;
        p.labelSprite.position.set(scx, scy, topZ);
        p.labelSprite.scale.set(STACK_RADIUS * 2, STACK_RADIUS * 2, 1);
      } else if (t < 0.05) {
        p.labelSprite.visible = (p.renderTier === 'box');
        if (p.nameSprite) p.nameSprite.visible = (p.renderTier === 'box');
        // Reset label position for flat/fold views
        var nb2 = p.netBounds;
        p.labelSprite.position.set(
          nb2 ? (nb2.minX + nb2.maxX) / 2 : 0,
          nb2 ? (nb2.minY + nb2.maxY) / 2 : 0,
          0.1
        );
        p.labelSprite.scale.set(2, 2, 1);
      }
    }
  }

  // ── applyFold — animate faces from net layout → folded solid ──

  function applyFold(piece, t) {
    var p = piece || null;
    if (!p || !p.layoutData || !p.currentSolid) return;

    // Hide mylar/incircles/hinges when not fully flat
    var isFlat = t < 0.001;
    p.mylarGroup.visible = isFlat;
    p.incircleGroup.visible = isFlat;

    // Mylar wisps: fly away when folding, fly back when unfolding
    if (!isFlat && !p._mylarWispsFlewAway) {
      p._mylarWispsFlewAway = true;
      var bc = _getBehindCamera ? _getBehindCamera() : new THREE.Vector3(0, 0, -100);
      for (var mhi = 0; mhi < p.mylarHandles.length; mhi++) {
        var mh = p.mylarHandles[mhi];
        mh._flyAway = true;
        mh._flyTarget = bc;
        mh.arrived = false;
        mh.flyDelay = mhi * 30;
        mh.flyStart = null;
        mh.group.visible = true;
      }
    } else if (isFlat && p._mylarWispsFlewAway) {
      p._mylarWispsFlewAway = false;
      for (var mhi2 = 0; mhi2 < p.mylarHandles.length; mhi2++) {
        var mh2 = p.mylarHandles[mhi2];
        mh2._flyAway = false;
        mh2.arrived = false;
        mh2.flyDelay = mhi2 * 60;
        mh2.flyStart = null;
        mh2.group.visible = true;
      }
    }

    // Box handle wisps: fly away when folding, fly back when unfolding
    if (!isFlat && !p._boxWispsFlewAway) {
      p._boxWispsFlewAway = true;
      var bc2 = _getBehindCamera ? _getBehindCamera() : new THREE.Vector3(0, 0, -100);
      for (var bhi = 0; bhi < p.auraBoxHandles.length; bhi++) {
        var bh = p.auraBoxHandles[bhi];
        bh._flyAway = true;
        bh._flyTarget = bc2;
        bh.arrived = false;
        bh.flyDelay = bhi * 40;
        bh.flyStart = null;
        bh.group.visible = true;
      }
    } else if (isFlat && p._boxWispsFlewAway) {
      p._boxWispsFlewAway = false;
      for (var bhi2 = 0; bhi2 < p.auraBoxHandles.length; bhi2++) {
        var bh2 = p.auraBoxHandles[bhi2];
        bh2._flyAway = false;
        bh2.arrived = false;
        bh2.flyDelay = bhi2 * 50;
        bh2.flyStart = null;
        bh2.group.visible = true;
      }
    }
    if (p._hingeLines) {
      for (var hli = 0; hli < p._hingeLines.length; hli++) {
        p._hingeLines[hli].visible = isFlat;
      }
    }

    // Dynamic aura box — shrinks as fold progresses
    if (!p.auraLocked && _updateAuraBox) _updateAuraBox(p);

    var nFaces = p.currentSolid.face_indices.length;

    // Cache solid transforms on piece
    if (!p._solidTransforms) {
      p._solidTransforms = computeSolidTransforms(p.currentSolid, p.layoutData);
    }

    var flatQuat = new THREE.Quaternion(); // identity

    // Reset scale (may have been changed by stack mode)
    for (var sci = 0; sci < p.faceMeshes.length; sci++) {
      p.faceMeshes[sci].scale.set(1, 1, 1);
    }

    for (var mi = 0; mi < p.faceMeshes.length; mi++) {
      var mesh = p.faceMeshes[mi];
      var fi = mesh.userData.faceIdx;
      if (fi === undefined || !p._solidTransforms[fi]) continue;

      var xf = p._solidTransforms[fi];

      // Sequential: each face transitions based on its index
      var faceT = Math.max(0, Math.min(1, t * nFaces - fi));

      // Position: at t=0 offset is (0,0,0), at t=1 offset is (solidCenter - gridCenter)
      var dx = xf.solidCenter.x - xf.gridCenter.x;
      var dy = xf.solidCenter.y - xf.gridCenter.y;
      var dz = xf.solidCenter.z - xf.gridCenter.z;

      var targets = [mesh];
      if (p.incircleFaceGroups[fi]) targets.push(p.incircleFaceGroups[fi]);

      for (var ti = 0; ti < targets.length; ti++) {
        var obj = targets[ti];
        obj.matrixAutoUpdate = true;

        if (faceT < 0.001) {
          // Grid position: no transform
          obj.position.set(0, 0, 0);
          obj.quaternion.copy(flatQuat);
        } else if (faceT > 0.999) {
          // Solid position: full transform
          var pivotOffset = xf.gridCenter.clone().applyQuaternion(xf.rotation);
          obj.position.set(
            xf.solidCenter.x - pivotOffset.x,
            xf.solidCenter.y - pivotOffset.y,
            xf.solidCenter.z - pivotOffset.z
          );
          obj.quaternion.copy(xf.rotation);
        } else {
          // Lerp between grid and solid
          var curQuat = flatQuat.clone().slerp(xf.rotation, faceT);
          var pivotOffset2 = xf.gridCenter.clone().applyQuaternion(curQuat);
          var targetPos = xf.gridCenter.clone().lerp(xf.solidCenter, faceT);
          obj.position.set(
            targetPos.x - pivotOffset2.x,
            targetPos.y - pivotOffset2.y,
            targetPos.z - pivotOffset2.z
          );
          obj.quaternion.copy(curQuat);
        }
      }
    }
  }

  window.CS.dice = {
    init: init,
    getCurrentSpatial: getCurrentSpatial,
    computeSolidTransforms: computeSolidTransforms,
    computeStackPositions: computeStackPositions,
    applyStack: applyStack,
    applyFold: applyFold
  };

  console.log('◇ cs-dice loaded');
})();
```
