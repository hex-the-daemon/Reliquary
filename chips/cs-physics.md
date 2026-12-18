---
Name: cs-physics
Kind: chip
Body:
  title: cs-physics
Mark:
  content_type: application/javascript
Data:
  load_order: 140
Loc:
  world:
  - cosmostack
Time:
  edited: 1796176222
Access:
  visibility: public
---

# cs-physics

The exact body served at `/init/chips/cs-physics.js`.

```javascript
// init-cs-physics.js — Rapier3D dice physics for Cosmostack
// Exports CS.physics: loadRapier, createRapierRoll, updateRapierRoll,
//   updateRollPhysics, initRollState, popDie, findBottomFace,
//   findTopFaceWithQuat, computeRestQuat, seedRNG, setCallbacks
// load_order: 140 (before init-cosmostack at 150)
window.CS = window.CS || {};

(function() {
  var RAPIER = null;
  var rapierReady = false;
  var rapierLoading = false;
  var RAPIER_STEP_HZ = 1 / 60;
  var rollRecords = [];
  var rollRecording = false;

  // UI callbacks wired by init-cosmostack after all chips load
  var _onRollSettle = null;     // fn(piece, faceIdx) — Rapier settled
  var _onHandRollSettle = null; // fn(piece, faceIdx) — hand-rolled settled

  function setCallbacks(cbs) {
    _onRollSettle = cbs.onRollSettle || null;
    _onHandRollSettle = cbs.onHandRollSettle || null;
  }

  // ══════════════════════════════════════════════
  // Rapier3D Physics Engine — deterministic dice rolling
  // ══════════════════════════════════════════════
  var RAPIER = null;        // Module ref after async init
  var rapierWorld = null;   // Physics world (re-created per roll)
  var rapierReady = false;
  var rapierLoading = false;
  var RAPIER_STEP_HZ = 1 / 60;

  // Roll recording — probability machine
  var rollRecords = [];     // Array of {solid, seed, impulse, torque, result, timestamp}
  var rollRecording = false;

  function loadRapier(cb) {
    if (rapierReady) { cb(); return; }
    if (rapierLoading) { setTimeout(function() { loadRapier(cb); }, 100); return; }
    rapierLoading = true;
    console.log('◇ Loading Rapier3D WASM...');
    import('https://cdn.skypack.dev/@dimforge/rapier3d-compat@0.14.0').then(function(mod) {
      return mod.default.init().then(function() {
        RAPIER = mod.default;
        rapierReady = true;
        rapierLoading = false;
        console.log('◇ Rapier3D ready');
        cb();
      });
    }).catch(function(e) {
      console.warn('◇ Rapier load failed, falling back to hand-rolled physics:', e);
      rapierLoading = false;
      cb();
    });
  }

  // Build convex hull vertices from solid data (flat Float32Array)
  function solidToConvexVerts(solidData) {
    var verts = solidData.vertices;
    var arr = new Float32Array(verts.length * 3);
    for (var i = 0; i < verts.length; i++) {
      arr[i * 3]     = verts[i][0];
      arr[i * 3 + 1] = verts[i][1];
      arr[i * 3 + 2] = verts[i][2];
    }
    return arr;
  }

  // Create Rapier world with box walls and a die body
  function createRapierRoll(piece, mode, seed) {
    if (!RAPIER || !piece.currentSolid) return null;

    var gravity = { x: 0.0, y: 0.0, z: -40.0 }; // strong gravity for fast, snappy landing
    var world = new RAPIER.World(gravity);

    // Floor at z=0
    var floorDesc = RAPIER.ColliderDesc.cuboid(50.0, 50.0, 0.1)
      .setTranslation(0, 0, -0.1)
      .setRestitution(0.4)
      .setFriction(0.8);
    world.createCollider(floorDesc);

    // Compute die radius from solid data (circumradius)
    var scale = piece.pieceScale || 1;
    var cr = piece.currentSolid.circumradius || 1.0;
    var dieRadius = cr * scale * 0.5;

    // Box walls — always enclosed. Box mode = tight, free mode = spacious
    {
      var boxSize = mode === 'box' ? dieRadius * 2.5 : dieRadius * 5.0;
      var boxH = mode === 'box' ? dieRadius * 3.0 : dieRadius * 4.0;
      var wallThick = Math.max(0.05, dieRadius * 0.3);
      var wallRest = 0.5;
      var wallFric = 0.4;

      // 6 walls forming a sealed box (thick enough to overlap at corners)
      // +X
      world.createCollider(RAPIER.ColliderDesc.cuboid(wallThick, boxSize + wallThick, boxH)
        .setTranslation(boxSize + wallThick, 0, boxH).setRestitution(wallRest).setFriction(wallFric));
      // -X
      world.createCollider(RAPIER.ColliderDesc.cuboid(wallThick, boxSize + wallThick, boxH)
        .setTranslation(-boxSize - wallThick, 0, boxH).setRestitution(wallRest).setFriction(wallFric));
      // +Y
      world.createCollider(RAPIER.ColliderDesc.cuboid(boxSize + wallThick, wallThick, boxH)
        .setTranslation(0, boxSize + wallThick, boxH).setRestitution(wallRest).setFriction(wallFric));
      // -Y
      world.createCollider(RAPIER.ColliderDesc.cuboid(boxSize + wallThick, wallThick, boxH)
        .setTranslation(0, -boxSize - wallThick, boxH).setRestitution(wallRest).setFriction(wallFric));
      // Ceiling
      world.createCollider(RAPIER.ColliderDesc.cuboid(boxSize + wallThick, boxSize + wallThick, wallThick)
        .setTranslation(0, 0, boxH * 2 + wallThick).setRestitution(wallRest).setFriction(wallFric));
    }

    // Die body
    var bodyDesc = RAPIER.RigidBodyDesc.dynamic()
      .setTranslation(0, 0, dieRadius * 3)
      .setLinearDamping(0.1)
      .setAngularDamping(0.08);
    var body = world.createRigidBody(bodyDesc);

    // Convex hull from solid vertices
    var rawVerts = solidToConvexVerts(piece.currentSolid);
    var scaledVerts = new Float32Array(rawVerts.length);
    for (var vi = 0; vi < rawVerts.length; vi++) scaledVerts[vi] = rawVerts[vi] * scale * 0.5;

    var hullDesc = RAPIER.ColliderDesc.convexHull(scaledVerts);
    if (!hullDesc) {
      console.warn('◇ Rapier convex hull failed for ' + SOLIDS[piece.solidIdx].name + ', using ball');
      hullDesc = RAPIER.ColliderDesc.ball(dieRadius);
    }
    hullDesc.setRestitution(0.35).setFriction(0.6).setDensity(2.0);
    world.createCollider(hullDesc, body);

    // Apply impulse from seed — scale force with die size
    var rng = seedRNG(seed);
    var massScale = Math.max(0.3, dieRadius * 2);
    var spinForce = (2.5 + rng() * 2.0) * massScale;
    var launchAngle = rng() * Math.PI * 2;
    var launchSpeed = (0.8 + rng() * 0.8) * massScale;

    body.applyImpulse(
      { x: Math.cos(launchAngle) * launchSpeed,
        y: Math.sin(launchAngle) * launchSpeed,
        z: (1.0 + rng() * 1.0) * massScale },
      true
    );
    body.applyTorqueImpulse(
      { x: (rng() - 0.5) * spinForce,
        y: (rng() - 0.5) * spinForce,
        z: (rng() - 0.5) * spinForce },
      true
    );

    console.log('◇ Rapier box: radius=' + dieRadius.toFixed(2) +
      ', boxSize=' + (mode === 'box' ? (dieRadius * 3.5).toFixed(2) : 'none'));

    return { world: world, body: body, seed: seed, stepsLeft: 600, settled: false };
  }

  // Simple seeded RNG (mulberry32)
  function seedRNG(seed) {
    var s = seed | 0;
    return function() {
      s = (s + 0x565656F5) | 0;
      var t = Math.imul(s ^ (s >>> 15), 1 | s);
      t = (t + Math.imul(t ^ (t >>> 7), 61 | t)) ^ t;
      return ((t ^ (t >>> 14)) >>> 0) / 4294967296;
    };
  }

  function generateRollSeed() {
    return (Math.random() * 0xE1E1E1FF) | 0;
  }

  // Step Rapier and sync transforms to Three.js
  function updateRapierRoll(piece) {
    var rr = piece._rapierRoll;
    if (!rr || rr.settled) return;

    rr.world.step();
    rr.stepsLeft--;

    // Read body transform
    var pos = rr.body.translation();
    var rot = rr.body.rotation();

    // Sync to netGroup
    var rc = piece._rollCenter || { x: 0, y: 0 };
    piece.netGroup.position.set(rc.x + pos.x, rc.y + pos.y, pos.z);
    piece.netGroup.quaternion.set(rot.x, rot.y, rot.z, rot.w);

    // Also update roll quat for face detection
    if (piece._roll) {
      piece._roll.quat.set(rot.x, rot.y, rot.z, rot.w);
      piece._roll.pos.set(pos.x, pos.y, pos.z);
    }

    // Check if settled (very low velocity)
    var linVel = rr.body.linvel();
    var angVel = rr.body.angvel();
    var totalV = Math.sqrt(linVel.x*linVel.x + linVel.y*linVel.y + linVel.z*linVel.z) +
                 Math.sqrt(angVel.x*angVel.x + angVel.y*angVel.y + angVel.z*angVel.z);

    if ((totalV < 0.1 && pos.z < 0.5) || rr.stepsLeft <= 0) {
      if (!rr._settleCount) rr._settleCount = 0;
      rr._settleCount++;
      if (rr._settleCount > 8 || rr.stepsLeft <= 0) {
        rr.settled = true;
        // Determine landed face
        var topFace = findTopFaceWithQuat(piece, piece.netGroup.quaternion);
        if (piece._roll) {
          piece._roll.active = false;
          piece._roll.settled = true;
          piece._roll.landedFace = topFace;
        }
        piece.selectedFace = topFace;
        if (_onRollSettle) _onRollSettle(piece, topFace);
        console.log('◇ Rapier settled on face ' + (topFace + 1) + ' (' + rr.stepsLeft + ' steps remaining)');

        // Record roll if recording
        if (rollRecording) {
          var record = {
            solid: piece.solidIdx,
            solidName: window.CS.SOLIDS[piece.solidIdx].name,
            seed: rr.seed,
            result: topFace,
            resultFace: topFace + 1,
            timestamp: Date.now()
          };
          rollRecords.push(record);
          console.log('◇ Roll recorded: ' + record.solidName + ' → face ' + record.resultFace +
            ' (total: ' + rollRecords.length + ' records)');
        }

        // Clean up Rapier world
        rr.world.free();
        rr.world = null;
      }
    } else {
      rr._settleCount = 0;
    }
  }

  // Toggle recording
  function toggleRollRecording() {
    rollRecording = !rollRecording;
    console.log('◇ Roll recording: ' + (rollRecording ? 'ON' : 'OFF') +
      ' (' + rollRecords.length + ' records)');
    return rollRecording;
  }

  // Get probability distribution from records
  function getRollDistribution(solidIdx) {
    var filtered = solidIdx !== undefined ?
      rollRecords.filter(function(r) { return r.solid === solidIdx; }) : rollRecords;
    if (filtered.length === 0) return null;
    var faces = {};
    var total = filtered.length;
    for (var i = 0; i < total; i++) {
      var f = filtered[i].result;
      faces[f] = (faces[f] || 0) + 1;
    }
    var dist = {};
    for (var k in faces) {
      dist[k] = { count: faces[k], percent: Math.round(faces[k] / total * 1000) / 10 };
    }
    return { total: total, faces: dist };
  }


  function initRollState(piece) {
    if (!piece._roll) {
      piece._roll = {
        active: false,
        angVel: new THREE.Vector3(),    // radians/frame
        linVel: new THREE.Vector3(),    // units/frame
        pos: new THREE.Vector3(),       // offset from grid center (local to netGroup parent)
        quat: new THREE.Quaternion(),   // current roll rotation
        friction: 0.985,
        angFriction: 0.98,
        bounce: 0.6,
        settled: false,
        settling: false,     // true during snap-to-face animation
        settleTime: 0,
        settleProgress: 0,   // 0→1 slerp to rest orientation
        settleStartQuat: new THREE.Quaternion(),
        settleTargetQuat: new THREE.Quaternion(),
        landedFace: -1
      };
    }
    return piece._roll;
  }

  function popDie(piece) {
    var rr = piece._rapierRoll;
    if (!rr || rr.settled || !rr.body) return false;
    // Add momentum — "pop" the die with a random impulse
    var scale = piece.pieceScale || 1;
    var cr = piece.currentSolid.circumradius || 1.0;
    var popForce = cr * scale * 1.5;
    var angle = Math.random() * Math.PI * 2;
    rr.body.applyImpulse(
      { x: Math.cos(angle) * popForce * 0.5,
        y: Math.sin(angle) * popForce * 0.5,
        z: popForce * (0.8 + Math.random() * 0.4) },
      true
    );
    rr.body.applyTorqueImpulse(
      { x: (Math.random() - 0.5) * popForce * 2,
        y: (Math.random() - 0.5) * popForce * 2,
        z: (Math.random() - 0.5) * popForce * 2 },
      true
    );
    rr._settleCount = 0;
    rr.stepsLeft = Math.max(rr.stepsLeft, 300); // reset settle countdown
    console.log('\u25cb Pop! (+momentum)');
    return true;
  }


  function updateRollPhysics(piece, dt, mode) {
    // Rapier physics takes priority when active
    if (piece._rapierRoll && !piece._rapierRoll.settled) {
      updateRapierRoll(piece);
      return;
    }
    var roll = piece._roll;
    if (!roll || !roll.active) return;

    // Angular: apply velocity, apply friction
    var dq = new THREE.Quaternion();
    var angLen = roll.angVel.length();
    if (angLen > 0.0001) {
      var axis = roll.angVel.clone().normalize();
      dq.setFromAxisAngle(axis, angLen);
      roll.quat.premultiply(dq);
      roll.quat.normalize();
    }
    roll.angVel.multiplyScalar(roll.angFriction);

    // Linear: apply velocity, gravity toward z=0, friction
    roll.pos.add(roll.linVel);
    // Gravity pulls z toward 0
    if (roll.pos.z > 0) {
      roll.linVel.z -= 0.003;
    }
    // Ground bounce at z=0
    if (roll.pos.z < 0) {
      roll.pos.z = 0;
      roll.linVel.z = -roll.linVel.z * roll.bounce;
      // Floor hit adds angular impulse
      roll.angVel.x += roll.linVel.y * 0.3;
      roll.angVel.y -= roll.linVel.x * 0.3;
      // Floor friction on linear
      roll.linVel.x *= 0.9;
      roll.linVel.y *= 0.9;
      if (Math.abs(roll.linVel.z) < 0.002) roll.linVel.z = 0;
    }

    // Box mode: bounce off aura box walls
    if (mode === 'box' && piece.auraBox) {
      var ab = piece.auraBox;
      var nb = piece.netBounds || { minX: -2, maxX: 2, minY: -2, maxY: 2 };
      var cx = (nb.minX + nb.maxX) / 2;
      var cy = (nb.minY + nb.maxY) / 2;
      // Relative to grid center
      var halfW = (ab.maxX - ab.minX) / 2 * 0.8;
      var halfH = (ab.maxY - ab.minY) / 2 * 0.8;
      var halfD = (ab.maxZ - ab.minZ) / 2 * 0.8;

      // Wall bounces — die ricochets with angular impulse on impact
      var wallImpulse = 0.06;
      if (roll.pos.x > halfW) { roll.pos.x = halfW; roll.linVel.x = -Math.abs(roll.linVel.x) * roll.bounce; roll.angVel.y += wallImpulse * (Math.random() + 0.5); }
      if (roll.pos.x < -halfW) { roll.pos.x = -halfW; roll.linVel.x = Math.abs(roll.linVel.x) * roll.bounce; roll.angVel.y -= wallImpulse * (Math.random() + 0.5); }
      if (roll.pos.y > halfH) { roll.pos.y = halfH; roll.linVel.y = -Math.abs(roll.linVel.y) * roll.bounce; roll.angVel.x += wallImpulse * (Math.random() + 0.5); }
      if (roll.pos.y < -halfH) { roll.pos.y = -halfH; roll.linVel.y = Math.abs(roll.linVel.y) * roll.bounce; roll.angVel.x -= wallImpulse * (Math.random() + 0.5); }
      if (roll.pos.z > halfD && halfD > 0) { roll.pos.z = halfD; roll.linVel.z = -Math.abs(roll.linVel.z) * roll.bounce; roll.angVel.x += wallImpulse * 0.5; }
    }

    roll.linVel.multiplyScalar(roll.friction);

    // Apply to netGroup (which holds all the folded face meshes)
    piece.netGroup.quaternion.copy(roll.quat);
    // Position: add roll offset to the recentered base position
    var rc = piece._rollCenter || { x: 0, y: 0 };
    piece.netGroup.position.set(rc.x + roll.pos.x, rc.y + roll.pos.y, roll.pos.z);

    // Check if ready to settle onto a face
    var totalV = roll.linVel.length() + roll.angVel.length();
    if (totalV < 0.003 && roll.pos.z < 0.01 && !roll.settling) {
      roll.settleTime++;
      if (roll.settleTime > 50) {
        // Begin snap-to-face: find bottom face and compute rest orientation
        var bottomFace = findBottomFace(piece);
        if (bottomFace >= 0) {
          roll.settling = true;
          roll.settleProgress = 0;
          roll.settleStartQuat.copy(roll.quat);
          roll.settleTargetQuat.copy(computeRestQuat(piece, bottomFace));
          // Landed face is opposite of bottom — compute using the corrected (target) quat
          roll.landedFace = findTopFaceWithQuat(piece, roll.settleTargetQuat);
          // Kill remaining velocity
          roll.angVel.set(0, 0, 0);
          roll.linVel.set(0, 0, 0);
        }
      }
    } else if (!roll.settling) {
      roll.settleTime = 0;
    }

    // Snap-to-face animation
    if (roll.settling) {
      roll.settleProgress += 0.08;
      if (roll.settleProgress >= 1) {
        roll.settleProgress = 1;
        roll.settling = false;
        roll.active = false;
        roll.settled = true;
        roll.quat.copy(roll.settleTargetQuat);
        piece.netGroup.quaternion.copy(roll.quat);
        // Landed face was already computed from the target quat
        if (roll.landedFace >= 0) {
          piece.selectedFace = roll.landedFace;
          if (_onHandRollSettle) _onHandRollSettle(piece, roll.landedFace);
          console.log('◇ Landed on face ' + (roll.landedFace + 1));
        }
      } else {
        // Smooth ease-out slerp
        var eased = 1 - Math.pow(1 - roll.settleProgress, 3);
        roll.quat.copy(roll.settleStartQuat).slerp(roll.settleTargetQuat, eased);
        piece.netGroup.quaternion.copy(roll.quat);
      }
    }
  }

  // Find which face is most downward (bottom — resting on the floor)
  function findBottomFace(piece) {
    if (!piece.currentSolid || !piece._solidTransforms) return -1;
    var rollQuat = piece._roll ? piece._roll.quat : new THREE.Quaternion();
    var bestFace = -1, bestDot = Infinity;
    var down = new THREE.Vector3(0, 0, -1);
    for (var fi = 0; fi < piece._solidTransforms.length; fi++) {
      var xf = piece._solidTransforms[fi];
      var faceNormal = new THREE.Vector3(0, 0, 1).applyQuaternion(xf.rotation).applyQuaternion(rollQuat);
      var d = faceNormal.dot(down);
      if (d < bestDot) { bestDot = d; bestFace = fi; }
    }
    return bestFace;
  }

  // Find which face is most upward (top — the "rolled" face)
  function findTopFace(piece) {
    var rollQuat = piece._roll ? piece._roll.quat : new THREE.Quaternion();
    return findTopFaceWithQuat(piece, rollQuat);
  }

  function findTopFaceWithQuat(piece, quat) {
    if (!piece.currentSolid || !piece._solidTransforms) return -1;
    var bestFace = -1, bestDot = -Infinity;
    var up = new THREE.Vector3(0, 0, 1);
    for (var fi = 0; fi < piece._solidTransforms.length; fi++) {
      var xf = piece._solidTransforms[fi];
      var faceNormal = new THREE.Vector3(0, 0, 1).applyQuaternion(xf.rotation).applyQuaternion(quat);
      var d = faceNormal.dot(up);
      if (d > bestDot) { bestDot = d; bestFace = fi; }
    }
    return bestFace;
  }

  // Compute the quaternion that rests the die flat on a given bottom face
  function computeRestQuat(piece, bottomFaceIdx) {
    if (!piece._solidTransforms || !piece._solidTransforms[bottomFaceIdx]) {
      return piece._roll ? piece._roll.quat.clone() : new THREE.Quaternion();
    }
    var xf = piece._solidTransforms[bottomFaceIdx];
    var rollQuat = piece._roll.quat;

    // Current face normal direction in world space
    var faceNormal = new THREE.Vector3(0, 0, 1).applyQuaternion(xf.rotation).applyQuaternion(rollQuat);
    // We want this face normal to point straight down (0,0,-1)
    var down = new THREE.Vector3(0, 0, -1);

    // Correction rotation to align face normal with down (tilt only)
    var correction = new THREE.Quaternion().setFromUnitVectors(faceNormal, down);
    // Apply correction to current roll quat
    var restQuat = rollQuat.clone().premultiply(correction);

    // Remove Z-twist introduced by correction — preserve the die's visual yaw
    // Extract the Z-twist component: project onto Z-axis rotation
    var euler = new THREE.Euler().setFromQuaternion(restQuat, 'XYZ');
    var eulerOrig = new THREE.Euler().setFromQuaternion(rollQuat, 'XYZ');
    // Keep original yaw (Z rotation), use corrected pitch/roll (X, Y)
    euler.z = eulerOrig.z;
    restQuat.setFromEuler(euler);
    return restQuat;
  }

  window.CS.physics = {
    setCallbacks: setCallbacks,
    loadRapier: loadRapier,
    solidToConvexVerts: solidToConvexVerts,
    createRapierRoll: createRapierRoll,
    updateRapierRoll: updateRapierRoll,
    seedRNG: seedRNG,
    generateRollSeed: generateRollSeed,
    toggleRollRecording: toggleRollRecording,
    getRollDistribution: getRollDistribution,
    initRollState: initRollState,
    popDie: popDie,
    updateRollPhysics: updateRollPhysics,
    findBottomFace: findBottomFace,
    findTopFace: findTopFace,
    findTopFaceWithQuat: findTopFaceWithQuat,
    computeRestQuat: computeRestQuat,
    isReady: function() { return rapierReady; },
    isLoading: function() { return rapierLoading; }
  };

  console.log('\u25c7 cs-physics loaded');
})();
```
