---
Name: wisp-wisp
Kind: chip
Body:
  title: Core wisp entity class
Mark:
  category: wisp
  complexity_level: module
  content_type: application/javascript
  injection_target: head
  is_active: true
  load_order: 1
  type: vanilla_js
Data:
  load_order: 41
Loc:
  realm: portal
  world:
  - portal
  - cosmostack
Time:
  edited: 1797204877
Access:
  tags:
  - portal
  - init
  - wisp
  - wisp
  - visibility: public
  visibility: public
Link:
  summoner: portal
---

# wisp-wisp

The exact body served at `/init/chips/wisp-wisp.js`.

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

/**
 * Wisp - Living navigation indicator
 *
 * A visual entity with core (soul) + shell (expression) architecture.
 * Animates between positions, morphs shapes, flies in/out of frame.
 *
 * @genesis Day 00187
 * @requires FlightPath, FlightEasing, THREE
 */

const WispRole = {
    CURSOR: 'cursor',
    RUNEBOARD: 'runeboard',
    DIRECTORY: 'directory'
};

const ShapeType = {
    SPHERE: 'sphere',
    CUBE: 'cube',
    DODECA: 'dodeca',
    ICOSA: 'icosa',
    FLAME: 'flame',
    TETRA: 'tetra',
    OCTA: 'octa'
};

// Visual presets for each role
const WispPresets = {
    [WispRole.CURSOR]: {
        coreColor: HXC.num('grey-11', 0xffffff),
        shellColor: HXC.num('090_54-0_155-194_8', 0x00ffff),
        lightColor: HXC.num('090_54-0_155-194_8', 0x00ffff),
        lightIntensity: 0.8,
        coreScale: 0.03,
        shellScale: 0.08
    },
    [WispRole.RUNEBOARD]: {
        coreColor: HXC.num('080_16-0_171-073_3', 0xffaa00),
        shellColor: HXC.num('086_52-0_177-090_4', 0xffcc00),
        lightColor: HXC.num('090_09-0_165-096_1', 0xffdd44),
        lightIntensity: 1.0,
        coreScale: 0.04,
        shellScale: 0.1
    },
    [WispRole.DIRECTORY]: {
        coreColor: HXC.num('065_93-0_230-035_2', 0xff4400),
        shellColor: HXC.num('063_70-0_249-030_9', 0xff2200),
        lightColor: HXC.num('069_58-0_204-043_5', 0xff6600),
        lightIntensity: 1.2,
        coreScale: 0.05,
        shellScale: 0.12
    }
};

class Wisp {
    constructor(role, scene, options = {}) {
        this.role = role;
        this.scene = scene;
        this.id = `wisp-${role}`;

        // Merge preset with options
        const preset = WispPresets[role] || WispPresets[WispRole.CURSOR];
        this.config = { ...preset, ...options };

        // State
        this.position = new THREE.Vector3();
        this.targetPosition = null;
        this.isFlying = false;
        this.isVisible = false;
        this.currentShape = ShapeType.SPHERE;
        this.targetShape = null;
        this.morphProgress = 1;

        // Flight state
        this.flightPath = null;
        this.flightProgress = 0;
        this.flightDuration = 0;
        this.flightStartTime = 0;
        this.flightEasing = FlightEasing.easeInOutQuad;
        this.onArriveCallback = null;

        // Morph state
        this.isMorphing = false;
        this.morphStartTime = 0;
        this.morphDuration = 300;

        // Idle animation state
        this.idleTime = Math.random() * 1000; // Offset for variety
        this.idleConfig = {
            float: { speed: 0.5 + Math.random() * 0.3, amount: 0.03 },
            pulse: { speed: 0.3 + Math.random() * 0.2, amount: 0.15 },
            rotate: { speed: 0.2 + Math.random() * 0.1 }
        };

        // Create 3D objects
        this._createGeometries();
        this._createMeshes();
        this._createLight();
        this._createGroup();

        // Initially hidden
        this.group.visible = false;
    }

    // ========================================
    // Initialization
    // ========================================

    _createGeometries() {
        // Pre-create all shape geometries
        this.geometries = {
            [ShapeType.SPHERE]: new THREE.IcosahedronGeometry(1, 2),
            [ShapeType.CUBE]: new THREE.BoxGeometry(1, 1, 1),
            [ShapeType.DODECA]: new THREE.DodecahedronGeometry(1, 0),
            [ShapeType.ICOSA]: new THREE.IcosahedronGeometry(1, 0),
            [ShapeType.FLAME]: new THREE.ConeGeometry(0.7, 1.5, 8),
            [ShapeType.TETRA]: new THREE.TetrahedronGeometry(1, 0),
            [ShapeType.OCTA]: new THREE.OctahedronGeometry(1, 0)
        };
    }

    _createMeshes() {
        // Core - constant small shape (the soul)
        const coreMaterial = new THREE.MeshStandardMaterial({
            color: this.config.coreColor,
            emissive: this.config.coreColor,
            emissiveIntensity: 0.8,
            metalness: 0.3,
            roughness: 0.4
        });

        this.core = new THREE.Mesh(
            this.geometries[ShapeType.ICOSA].clone(),
            coreMaterial
        );
        this.core.scale.setScalar(this.config.coreScale);

        // Shell - context-appropriate shape (the expression)
        const shellMaterial = new THREE.MeshStandardMaterial({
            color: this.config.shellColor,
            emissive: this.config.shellColor,
            emissiveIntensity: 0.4,
            metalness: 0.2,
            roughness: 0.5,
            transparent: true,
            opacity: 0.6
        });

        this.shell = new THREE.Mesh(
            this.geometries[ShapeType.SPHERE].clone(),
            shellMaterial
        );
        this.shell.scale.setScalar(this.config.shellScale);

        // Store materials for animation
        this.coreMaterial = coreMaterial;
        this.shellMaterial = shellMaterial;
    }

    _createLight() {
        this.light = new THREE.PointLight(
            this.config.lightColor,
            this.config.lightIntensity,
            3,  // distance
            2   // decay
        );
    }

    _createGroup() {
        this.group = new THREE.Group();
        this.group.add(this.core);
        this.group.add(this.shell);
        this.group.add(this.light);
        this.group.name = this.id;

        this.scene.add(this.group);
    }

    // ========================================
    // Flight API
    // ========================================

    /**
     * Fly to a target position
     * @param {THREE.Vector3} target - Destination position
     * @param {Object} options - Flight options
     */
    flyTo(target, options = {}) {
        const {
            pathType = 'arc',
            duration = 600,
            easing = 'easeInOutQuad',
            height = null,
            onArrive = null,
            morphTo = null
        } = options;

        // Store current position as start
        const start = this.position.clone();

        // Create flight path
        const pathOptions = { pathType };
        if (height !== null) pathOptions.height = height;

        this.flightPath = new FlightPath(start, target, pathOptions);
        this.targetPosition = target.clone();

        // Flight timing
        this.flightDuration = duration;
        this.flightStartTime = Date.now();
        this.flightProgress = 0;
        this.flightEasing = typeof easing === 'function'
            ? easing
            : (FlightEasing[easing] || FlightEasing.easeInOutQuad);

        this.onArriveCallback = onArrive;
        this.isFlying = true;

        // Optional shape morph during flight
        if (morphTo) {
            this.morphTo(morphTo, duration * 0.8);
        }

        // Ensure visible
        if (!this.isVisible) {
            this.show();
        }
    }

    /**
     * Enter scene from off-screen direction
     * @param {Object} options - Entry options
     */
    enter(options = {}) {
        const {
            from = 'top',
            to = null,
            duration = 400,
            offset = 5 // Distance off-screen
        } = options;

        // Calculate off-screen start position
        const startPos = this._getOffscreenPosition(from, offset);
        const endPos = to ? to.clone() : this.position.clone();

        // Set position to off-screen
        this.position.copy(startPos);
        this.group.position.copy(startPos);

        // Show and fly in
        this.show();
        this.flyTo(endPos, { duration, pathType: 'arc' });
    }

    /**
     * Exit scene to off-screen direction
     * @param {Object} options - Exit options
     */
    exit(options = {}) {
        const {
            to = 'bottom',
            duration = 300,
            offset = 5,
            onComplete = null
        } = options;

        const endPos = this._getOffscreenPosition(to, offset);

        this.flyTo(endPos, {
            duration,
            pathType: 'arc',
            onArrive: () => {
                this.hide();
                if (onComplete) onComplete();
            }
        });
    }

    _getOffscreenPosition(direction, offset) {
        const pos = this.position.clone();

        switch (direction) {
            case 'top':
                pos.y += offset;
                break;
            case 'bottom':
                pos.y -= offset;
                break;
            case 'left':
                pos.x -= offset;
                break;
            case 'right':
                pos.x += offset;
                break;
            case 'top-left':
                pos.x -= offset * 0.707;
                pos.y += offset * 0.707;
                break;
            case 'top-right':
                pos.x += offset * 0.707;
                pos.y += offset * 0.707;
                break;
            case 'bottom-left':
                pos.x -= offset * 0.707;
                pos.y -= offset * 0.707;
                break;
            case 'bottom-right':
                pos.x += offset * 0.707;
                pos.y -= offset * 0.707;
                break;
        }

        return pos;
    }

    // ========================================
    // Shape Morphing
    // ========================================

    /**
     * Morph shell to a new shape
     * @param {string} shape - Target shape type
     * @param {number} duration - Morph duration in ms
     */
    morphTo(shape, duration = 300) {
        if (shape === this.currentShape) return;
        if (!this.geometries[shape]) {
            console.warn(`Unknown shape: ${shape}`);
            return;
        }

        this.targetShape = shape;
        this.morphDuration = duration;
        this.morphStartTime = Date.now();
        this.morphProgress = 0;
        this.isMorphing = true;
    }

    _updateMorph(deltaTime) {
        if (!this.isMorphing) return;

        const elapsed = Date.now() - this.morphStartTime;
        this.morphProgress = Math.min(1, elapsed / this.morphDuration);

        // Eased progress
        const t = FlightEasing.easeInOutQuad(this.morphProgress);

        if (t < 0.5) {
            // Phase 1: Fade out old shape, pulse core
            const fadeOut = 1 - (t * 2);
            this.shellMaterial.opacity = 0.6 * fadeOut;
            this.coreMaterial.emissiveIntensity = 0.8 + (t * 0.4);
        } else {
            // Phase 2: Swap geometry at midpoint, fade in new shape
            if (this.shell.geometry !== this.geometries[this.targetShape]) {
                this.shell.geometry.dispose();
                this.shell.geometry = this.geometries[this.targetShape].clone();
                this.shell.geometry.scale(
                    this.config.shellScale,
                    this.config.shellScale,
                    this.config.shellScale
                );
            }

            const fadeIn = (t - 0.5) * 2;
            this.shellMaterial.opacity = 0.6 * fadeIn;
            this.coreMaterial.emissiveIntensity = 1.0 - (fadeIn * 0.2);
        }

        // Complete morph
        if (this.morphProgress >= 1) {
            this.currentShape = this.targetShape;
            this.targetShape = null;
            this.isMorphing = false;
            this.shellMaterial.opacity = 0.6;
            this.coreMaterial.emissiveIntensity = 0.8;
        }
    }

    // ========================================
    // Visibility
    // ========================================

    show() {
        this.group.visible = true;
        this.isVisible = true;
    }

    hide() {
        this.group.visible = false;
        this.isVisible = false;
    }

    setPosition(pos) {
        this.position.copy(pos);
        this.group.position.copy(pos);
    }

    // ========================================
    // Animation Update (call every frame)
    // ========================================

    update(deltaTime) {
        if (!this.isVisible) return;

        const time = Date.now() * 0.001;

        // Update flight
        this._updateFlight(deltaTime);

        // Update morph
        this._updateMorph(deltaTime);

        // Idle animations (only when not flying)
        if (!this.isFlying) {
            this._updateIdleAnimations(time);
        }
    }

    _updateFlight(deltaTime) {
        if (!this.isFlying || !this.flightPath) return;

        const elapsed = Date.now() - this.flightStartTime;
        const rawProgress = Math.min(1, elapsed / this.flightDuration);

        // Apply easing
        this.flightProgress = this.flightEasing(rawProgress);

        // Get position along path
        const newPos = this.flightPath.getPoint(this.flightProgress);
        this.position.copy(newPos);
        this.group.position.copy(newPos);

        // Optional: Orient wisp along path
        // const tangent = this.flightPath.getTangent(this.flightProgress);
        // this.group.lookAt(this.position.clone().add(tangent));

        // Check if arrived
        if (rawProgress >= 1) {
            this.isFlying = false;
            this.flightPath = null;
            this.position.copy(this.targetPosition);
            this.group.position.copy(this.targetPosition);

            if (this.onArriveCallback) {
                this.onArriveCallback();
                this.onArriveCallback = null;
            }
        }
    }

    _updateIdleAnimations(time) {
        const localTime = time + this.idleTime;

        // Float - gentle Y oscillation
        const floatOffset = Math.sin(localTime * this.idleConfig.float.speed)
            * this.idleConfig.float.amount;
        this.group.position.y = this.position.y + floatOffset;

        // Pulse - core emissive intensity
        const pulseValue = 0.6 + Math.sin(localTime * this.idleConfig.pulse.speed)
            * this.idleConfig.pulse.amount;
        this.coreMaterial.emissiveIntensity = pulseValue;

        // Rotate - gentle spin
        this.shell.rotation.y += this.idleConfig.rotate.speed * 0.016; // ~60fps
        this.core.rotation.y -= this.idleConfig.rotate.speed * 0.5 * 0.016;
    }

    // ========================================
    // Cleanup
    // ========================================

    dispose() {
        // Remove from scene
        this.scene.remove(this.group);

        // Dispose geometries
        this.core.geometry.dispose();
        this.shell.geometry.dispose();

        // Dispose materials
        this.coreMaterial.dispose();
        this.shellMaterial.dispose();

        // Dispose stored geometries
        Object.values(this.geometries).forEach(g => g.dispose());
    }
}

// Export
if (typeof module !== 'undefined' && module.exports) {
    module.exports = { Wisp, WispRole, ShapeType, WispPresets };
} else {
    window.Wisp = Wisp;
    window.WispRole = WispRole;
    window.ShapeType = ShapeType;
    window.WispPresets = WispPresets;
}
```
