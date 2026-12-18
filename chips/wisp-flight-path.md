---
Name: wisp-flight-path
Kind: chip
Body:
  title: Reusable path calculator for wisp movement
Mark:
  category: wisp
  complexity_level: module
  content_type: application/javascript
  injection_target: head
  is_active: true
  load_order: 0
  type: vanilla_js
Data:
  load_order: 40
Loc:
  realm: portal
  world:
  - portal
  - cosmostack
Time:
  edited: 1773560537
Access:
  tags:
  - portal
  - init
  - wisp
  - flight-path
  - visibility: public
  visibility: public
Link:
  summoner: portal
---

# wisp-flight-path

The exact body served at `/init/chips/wisp-flight-path.js`.

```javascript
/**
 * FlightPath - Reusable path calculator for wisp movement
 *
 * Provides various path types for animating travel between positions.
 * All paths return Vector3 positions for a given t (0-1).
 *
 * @genesis Day 00187
 */

class FlightPath {
    constructor(start, end, options = {}) {
        this.start = start.clone();
        this.end = end.clone();
        this.options = options;
        this.pathType = options.pathType || 'arc';

        // Pre-calculate path-specific data
        this._initPath();
    }

    _initPath() {
        switch (this.pathType) {
            case 'arc':
                this._initArc();
                break;
            case 'bezier':
                this._initBezier();
                break;
            case 'spiral':
                this._initSpiral();
                break;
            case 'linear':
            default:
                // No pre-calculation needed
                break;
        }
    }

    // ========================================
    // Arc Path - Parabolic flight (default)
    // ========================================

    _initArc() {
        // Calculate midpoint and lift it up
        this.midpoint = new THREE.Vector3()
            .addVectors(this.start, this.end)
            .multiplyScalar(0.5);

        // Height of arc - defaults to 1/4 of distance, configurable
        const distance = this.start.distanceTo(this.end);
        this.arcHeight = this.options.height ?? Math.max(0.5, distance * 0.25);

        // Lift midpoint up (Y axis)
        this.midpoint.y += this.arcHeight;
    }

    _getArcPoint(t) {
        // Quadratic bezier through start, lifted midpoint, end
        const oneMinusT = 1 - t;
        const oneMinusTSq = oneMinusT * oneMinusT;
        const tSq = t * t;

        return new THREE.Vector3(
            oneMinusTSq * this.start.x + 2 * oneMinusT * t * this.midpoint.x + tSq * this.end.x,
            oneMinusTSq * this.start.y + 2 * oneMinusT * t * this.midpoint.y + tSq * this.end.y,
            oneMinusTSq * this.start.z + 2 * oneMinusT * t * this.midpoint.z + tSq * this.end.z
        );
    }

    // ========================================
    // Bezier Path - Smooth curve with controls
    // ========================================

    _initBezier() {
        // Control points - can be provided or auto-generated
        if (this.options.controls && this.options.controls.length >= 1) {
            this.controls = this.options.controls.map(c => c.clone());
        } else {
            // Auto-generate: offset perpendicular to path
            const direction = new THREE.Vector3().subVectors(this.end, this.start);
            const perpendicular = new THREE.Vector3(-direction.z, 0, direction.x).normalize();

            const offset = this.options.curveAmount ?? 1.0;
            const midpoint = new THREE.Vector3().addVectors(this.start, this.end).multiplyScalar(0.5);

            this.controls = [
                midpoint.clone().add(perpendicular.clone().multiplyScalar(offset))
            ];
        }

        // Create Three.js curve for easy interpolation
        if (this.controls.length === 1) {
            this.curve = new THREE.QuadraticBezierCurve3(
                this.start,
                this.controls[0],
                this.end
            );
        } else {
            this.curve = new THREE.CubicBezierCurve3(
                this.start,
                this.controls[0],
                this.controls[1] || this.controls[0],
                this.end
            );
        }
    }

    _getBezierPoint(t) {
        return this.curve.getPoint(t);
    }

    // ========================================
    // Linear Path - Direct line
    // ========================================

    _getLinearPoint(t) {
        return new THREE.Vector3().lerpVectors(this.start, this.end, t);
    }

    // ========================================
    // Spiral Path - Corkscrew motion
    // ========================================

    _initSpiral() {
        this.turns = this.options.turns ?? 1;
        this.radius = this.options.radius ?? 0.5;

        // Direction vector for spiral axis
        this.direction = new THREE.Vector3().subVectors(this.end, this.start).normalize();

        // Find perpendicular vectors for spiral plane
        this.perpA = new THREE.Vector3();
        this.perpB = new THREE.Vector3();

        // Get a vector not parallel to direction
        const notParallel = Math.abs(this.direction.y) < 0.9
            ? new THREE.Vector3(0, 1, 0)
            : new THREE.Vector3(1, 0, 0);

        this.perpA.crossVectors(this.direction, notParallel).normalize();
        this.perpB.crossVectors(this.direction, this.perpA).normalize();
    }

    _getSpiralPoint(t) {
        // Linear interpolation along main axis
        const basePoint = new THREE.Vector3().lerpVectors(this.start, this.end, t);

        // Spiral offset
        const angle = t * this.turns * Math.PI * 2;
        const spiralRadius = this.radius * Math.sin(t * Math.PI); // Taper at ends

        const offsetA = this.perpA.clone().multiplyScalar(Math.cos(angle) * spiralRadius);
        const offsetB = this.perpB.clone().multiplyScalar(Math.sin(angle) * spiralRadius);

        return basePoint.add(offsetA).add(offsetB);
    }

    // ========================================
    // Main API
    // ========================================

    /**
     * Get position at time t (0-1)
     * @param {number} t - Progress along path (0 = start, 1 = end)
     * @returns {THREE.Vector3} Position at t
     */
    getPoint(t) {
        // Clamp t to valid range
        t = Math.max(0, Math.min(1, t));

        switch (this.pathType) {
            case 'arc':
                return this._getArcPoint(t);
            case 'bezier':
                return this._getBezierPoint(t);
            case 'spiral':
                return this._getSpiralPoint(t);
            case 'linear':
            default:
                return this._getLinearPoint(t);
        }
    }

    /**
     * Get tangent direction at time t (useful for orienting wisp)
     * @param {number} t - Progress along path
     * @returns {THREE.Vector3} Normalized tangent direction
     */
    getTangent(t) {
        const epsilon = 0.001;
        const t1 = Math.max(0, t - epsilon);
        const t2 = Math.min(1, t + epsilon);

        const p1 = this.getPoint(t1);
        const p2 = this.getPoint(t2);

        return new THREE.Vector3().subVectors(p2, p1).normalize();
    }

    /**
     * Get total arc length of path (approximated)
     * @param {number} segments - Number of segments for approximation
     * @returns {number} Total length
     */
    getLength(segments = 20) {
        let length = 0;
        let prevPoint = this.getPoint(0);

        for (let i = 1; i <= segments; i++) {
            const t = i / segments;
            const point = this.getPoint(t);
            length += prevPoint.distanceTo(point);
            prevPoint = point;
        }

        return length;
    }

    // ========================================
    // Static Factory Methods
    // ========================================

    /**
     * Create arc path (parabolic flight)
     */
    static arc(start, end, height) {
        return new FlightPath(start, end, { pathType: 'arc', height });
    }

    /**
     * Create bezier path with control points
     */
    static bezier(start, end, controls) {
        return new FlightPath(start, end, { pathType: 'bezier', controls });
    }

    /**
     * Create linear path (direct line)
     */
    static linear(start, end) {
        return new FlightPath(start, end, { pathType: 'linear' });
    }

    /**
     * Create spiral path (corkscrew)
     */
    static spiral(start, end, turns = 1, radius = 0.5) {
        return new FlightPath(start, end, { pathType: 'spiral', turns, radius });
    }
}

// ========================================
// Easing Functions
// ========================================

const FlightEasing = {
    linear: t => t,

    easeInQuad: t => t * t,
    easeOutQuad: t => t * (2 - t),
    easeInOutQuad: t => t < 0.5 ? 2 * t * t : -1 + (4 - 2 * t) * t,

    easeInCubic: t => t * t * t,
    easeOutCubic: t => (--t) * t * t + 1,
    easeInOutCubic: t => t < 0.5 ? 4 * t * t * t : (t - 1) * (2 * t - 2) * (2 * t - 2) + 1,

    easeInElastic: t => {
        if (t === 0 || t === 1) return t;
        return -Math.pow(2, 10 * (t - 1)) * Math.sin((t - 1.1) * 5 * Math.PI);
    },

    easeOutElastic: t => {
        if (t === 0 || t === 1) return t;
        return Math.pow(2, -10 * t) * Math.sin((t - 0.1) * 5 * Math.PI) + 1;
    },

    easeOutBounce: t => {
        if (t < 1 / 2.75) {
            return 7.5625 * t * t;
        } else if (t < 2 / 2.75) {
            return 7.5625 * (t -= 1.5 / 2.75) * t + 0.75;
        } else if (t < 2.5 / 2.75) {
            return 7.5625 * (t -= 2.25 / 2.75) * t + 0.9375;
        } else {
            return 7.5625 * (t -= 2.625 / 2.75) * t + 0.984375;
        }
    },

    // Sacred easing - starts slow, peaks at 0.618 (golden ratio), ends slow
    sacredGolden: t => {
        const phi = 0.618;
        if (t < phi) {
            return 0.5 * Math.pow(t / phi, 2);
        } else {
            return 0.5 + 0.5 * (1 - Math.pow((1 - t) / (1 - phi), 2));
        }
    }
};

// Export for module systems, attach to window for script tags
if (typeof module !== 'undefined' && module.exports) {
    module.exports = { FlightPath, FlightEasing };
} else {
    window.FlightPath = FlightPath;
    window.FlightEasing = FlightEasing;
}
```
