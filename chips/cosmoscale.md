---
Name: cosmoscale
Kind: chip
Mark:
  category: init
  content_type: application/javascript
  injection_target: head
  is_active: true
  type: vanilla_js
Data:
  load_order: 210
Access:
  tags:
  - portal
  - init
  - cosmoscale
  visibility: public
Link:
  amulet:
  - 0b67eea6-7b9d-4cfa-8dda-7e80a4332b30
Loc:
  world:
  - all
---

# cosmoscale

Extracted from hexlet, load_order 210, world "all" — real runtime
dependency of `runeboard_II.js`. Pulled to unblock the runeboard-only
test page.

```javascript
// init-cosmoscale.js — the mesh-descriptor generator + realizer, adjacent
// to runeboard_II.js by design (Day 425). Chamber JSON in, generic
// renderer-agnostic mesh descriptors out; Three.js realization is ONE
// consumer of that array, not the source of truth for it — Unreal/
// Forge.app would consume the same descriptor shape later without
// touching this file's Three.js code at all. Fill-state convention
// matches tonight's Grimoire fix: hue carries identity, white/lightness
// carries state (future = reserved white/off, not a random color).
(function () {
    'use strict';

    // ── Mesh descriptor generation — chamber JSON → generic array ──────
    // Renderer-agnostic: no THREE.js references at all in this section.
    // {type, tier, index, radiusInner, radiusOuter, angleStart, angleEnd,
    // fill, label}. This is the piece any renderer (web, Unreal, Forge.app)
    // would consume identically.
    function pulseCycleToMesh(json) {
        var total = json.total || 1;
        var insts = json.instances || [];
        var out = [];
        var RING_W = 0.0675;
        var CYCLE_R0 = 1.34, CYCLE_R1 = CYCLE_R0 + RING_W;
        var DAY_R0 = CYCLE_R1 + 0.015, DAY_R1 = DAY_R0 + RING_W;

        insts.forEach(function (inst, i) {
            out.push({
                type: 'arc',
                tier: 'cycle',
                index: inst.index,
                radiusInner: CYCLE_R0,
                radiusOuter: CYCLE_R1,
                angleStart: (i / total) * Math.PI * 2,
                angleEnd: ((i + 1) / total) * Math.PI * 2,
                fill: inst.fill, // 'past' | 'current' | 'future'
                label: json.name + ' ' + inst.index + '/' + total
            });
        });

        var days = json.current_days || [];
        var dTotal = days.length || 1;
        days.forEach(function (d, i) {
            out.push({
                type: 'arc',
                tier: 'day',
                index: d.index,
                radiusInner: DAY_R0,
                radiusOuter: DAY_R1,
                angleStart: (i / dTotal) * Math.PI * 2,
                angleEnd: ((i + 1) / dTotal) * Math.PI * 2,
                fill: d.fill,
                label: 'day ' + d.index
            });
        });

        return out;
    }

    // ── All-cycles: replaces the old one-smooth-arc-per-planet rings ───
    // One ring per body, at the EXACT same radii the original 6-ring
    // donut chart used (r0 = 0.82 + ci*0.0875, width 0.0675) — this is a
    // true swap, not an addition. Each ring's tick count is that body's
    // own total cycle count (Moon = 339 fine ticks, Saturn = 1 near-solid
    // arc) — the cycle-daw.js precedent for "many cycles vs few cycles,
    // normalized" applied to rings instead of a horizontal timeline.
    // hueSeed carries per-body identity (golden-angle rotation, same
    // convention as Grimoire's ring hues); fill still carries state
    // (white reserved for future).
    function pulseAllCyclesToMesh(json) {
        var out = [];
        var RING_W = 0.0675, RING_STEP = 0.0875, R_BASE = 0.82;
        (json.cycles || []).forEach(function (cyc, ci) {
            var r0 = R_BASE + ci * RING_STEP, r1 = r0 + RING_W;
            var total = cyc.total || 1;
            var hueSeed = (ci * 0.618034) % 1;
            (cyc.instances || []).forEach(function (inst, i) {
                out.push({
                    type: 'arc',
                    tier: 'cycle',
                    body: cyc.name,
                    index: inst.index,
                    radiusInner: r0,
                    radiusOuter: r1,
                    angleStart: (i / total) * Math.PI * 2,
                    angleEnd: ((i + 1) / total) * Math.PI * 2,
                    fill: inst.fill,
                    hueSeed: hueSeed,
                    label: cyc.name + ' ' + inst.index + '/' + total
                });
            });
        });
        return out;
    }

    // ── Three.js realization — ONE consumer of the descriptor array ────
    function fillHSL(fill, hueSeed) {
        // White reserved for future/off (tonight's Grimoire convention),
        // not a random/default color. hueSeed (per-body identity) is
        // ignored for future so "off" always reads the same regardless
        // of which ring it's in.
        var h = hueSeed != null ? hueSeed : 0.75;
        if (fill === 'future') return { h: 0, s: 0, l: 0.85 };
        if (fill === 'current') return { h: h, s: 0.6, l: 0.55 };
        return { h: h, s: 0.35, l: 0.35 }; // past
    }

    function arcGeo(THREE, rOuter, rInner, h, a0, a1) {
        var shape = new THREE.Shape();
        shape.moveTo(Math.cos(a0) * rOuter, Math.sin(a0) * rOuter);
        shape.absarc(0, 0, rOuter, a0, a1, false);
        shape.lineTo(Math.cos(a1) * rInner, Math.sin(a1) * rInner);
        shape.absarc(0, 0, rInner, a1, a0, true);
        shape.closePath();
        var g = new THREE.ExtrudeGeometry(shape, { depth: h, bevelEnabled: false, curveSegments: 24 });
        // Match washerGeo's convention (every other ring in this codebase):
        // built flat in XY, rotated to lie horizontal (Y-up), not left
        // standing upright facing the camera.
        g.rotateX(-Math.PI / 2);
        g.translate(0, -h / 2, 0);
        return g;
    }

    function realizeThreeJS(THREE, descriptors, group) {
        descriptors.forEach(function (d) {
            if (d.type !== 'arc') return;
            var c = fillHSL(d.fill, d.hueSeed);
            var col = new THREE.Color();
            col.setHSL(c.h, c.s, c.l);
            var mat = new THREE.MeshStandardMaterial({
                color: col, emissive: col, emissiveIntensity: 0.25,
                roughness: 0.4, metalness: 0.1
            });
            var mesh = new THREE.Mesh(
                arcGeo(THREE, d.radiusOuter, d.radiusInner, 0.08, d.angleStart, d.angleEnd),
                mat
            );
            mesh.userData.tip = { title: d.label, sub: d.tier + ' · ' + d.fill };
            mesh.frustumCulled = false;
            group.add(mesh);
        });
    }

    // ── Fetch + build — the one glue function for the web vessel ───────
    function buildPulseCycleTotem(THREE, cycleName, group) {
        return fetch('/api/pulse/cycle/' + encodeURIComponent(cycleName))
            .then(function (r) { return r.ok ? r.json() : null; })
            .then(function (json) {
                if (!json || json.error) return null;
                var descriptors = pulseCycleToMesh(json);
                realizeThreeJS(THREE, descriptors, group);
                return descriptors;
            })
            .catch(function () { return null; });
    }

    // Fetch all six cycles at once and realize all six rings — replaces
    // the old smooth-progress-arc geometry, doesn't add alongside it (the
    // caller in runeboard_II.js stops building the old arcs).
    function buildAllPulseCyclesTotem(THREE, group) {
        return fetch('/api/pulse/cycles')
            .then(function (r) { return r.ok ? r.json() : null; })
            .then(function (json) {
                if (!json || json.error) return null;
                var descriptors = pulseAllCyclesToMesh(json);
                realizeThreeJS(THREE, descriptors, group);
                return descriptors;
            })
            .catch(function () { return null; });
    }

    window.Cosmoscale = {
        pulseCycleToMesh: pulseCycleToMesh,
        pulseAllCyclesToMesh: pulseAllCyclesToMesh,
        realizeThreeJS: realizeThreeJS,
        buildPulseCycleTotem: buildPulseCycleTotem,
        buildAllPulseCyclesTotem: buildAllPulseCyclesTotem
    };
})();

```
