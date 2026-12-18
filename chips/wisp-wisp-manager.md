---
Name: wisp-wisp-manager
Kind: chip
Body:
  title: Manages wisp lifecycle and collections
Mark:
  category: wisp
  complexity_level: module
  content_type: application/javascript
  injection_target: head
  is_active: true
  load_order: 2
  type: vanilla_js
Data:
  load_order: 42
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
  - wisp-manager
  - visibility: public
  visibility: public
Link:
  summoner: portal
  synced_to:
  - hexperiment
  - hexlet
---

# wisp-wisp-manager

The exact body served at `/init/chips/wisp-wisp-manager.js`.

```javascript
/**
 * WispManager - Central controller for all wisps
 *
 * Manages the three sacred wisps (Cursor, Runeboard, Directory),
 * handles world transitions, and coordinates animations.
 *
 * @genesis Day 00187
 * @requires Wisp, WispRole, FlightPath, THREE
 */

class WispManager {
    constructor() {
        this.wisps = new Map();
        this.scene = null;
        this.currentWorld = null;
        this.isInitialized = false;

        // World position mappers - each world defines how coordinates map to 3D
        this.positionMappers = new Map();

        // Shape associations per world
        this.worldShapes = {
            'subu': ShapeType.DODECA,
            'hexcube': ShapeType.CUBE,
            'grimoire': ShapeType.SPHERE, // TBD
            'lattice': ShapeType.OCTA,
            'default': ShapeType.SPHERE
        };

        // Animation frame tracking
        this.lastFrameTime = 0;
    }

    // ========================================
    // Initialization
    // ========================================

    /**
     * Initialize WispManager with Three.js scene
     * @param {THREE.Scene} scene - The 3D scene
     * @param {Object} options - Configuration options
     */
    init(scene, options = {}) {
        this.scene = scene;

        // Create the three sacred wisps
        this._createWisps();

        // Register default position mappers
        this._registerDefaultMappers();

        this.isInitialized = true;

        console.log('🜂 WispManager initialized - three wisps ready');
    }

    _createWisps() {
        // Cursor Wisp - follows 3D hover
        const cursorWisp = new Wisp(WispRole.CURSOR, this.scene);
        this.wisps.set(WispRole.CURSOR, cursorWisp);

        // Runeboard Wisp - follows 2D selection
        const runeboardWisp = new Wisp(WispRole.RUNEBOARD, this.scene);
        this.wisps.set(WispRole.RUNEBOARD, runeboardWisp);

        // Directory Wisp - follows hexcube navigation
        const directoryWisp = new Wisp(WispRole.DIRECTORY, this.scene);
        this.wisps.set(WispRole.DIRECTORY, directoryWisp);
    }

    _registerDefaultMappers() {
        // HexCube world: direct ternary to 3D mapping
        this.registerPositionMapper('hexcube', (c, z, s, u, v) => {
            // Convert ternary (-1, 0, 1) to array index (0, 1, 2)
            const toIdx = (t) => t + 1;

            // Each cell is 1 unit, with small gaps
            const spacing = 1.1;

            return new THREE.Vector3(
                toIdx(u) * spacing - 1.1,  // X from u
                toIdx(z) * spacing - 1.1,  // Y from z (plane)
                toIdx(v) * spacing - 1.1   // Z from v
            );
        });

        // SubuGlass world: day-based radial positioning
        this.registerPositionMapper('subu', (c, z, s, u, v) => {
            // For now, a simple mapping - will be refined
            // when SubuGlass integration is complete
            const angle = (u + 1 + (v + 1) * 3) / 9 * Math.PI * 2;
            const radius = 1.5;
            const height = z * 0.5;

            return new THREE.Vector3(
                Math.cos(angle) * radius,
                height,
                Math.sin(angle) * radius
            );
        });

        // Lattice world: subdivision vertex positioning on mylar sheets
        this.registerPositionMapper('lattice', (faceIdx, level, pointIdx, x, z) => {
            // Map subdivision grid points to 3D positions on stacked sheets
            // x, z are the 2D layout coords; level determines Y (sheet height)
            const sheetGap = 0.8;
            return new THREE.Vector3(
                x || 0,
                (level || 0) * sheetGap,
                z || 0
            );
        });

        // Default/Grimoire: simple grid
        this.registerPositionMapper('default', (c, z, s, u, v) => {
            return new THREE.Vector3(u * 0.5, z * 0.5, v * 0.5);
        });
    }

    // ========================================
    // Position Mapping API
    // ========================================

    /**
     * Register a position mapper for a world
     * @param {string} worldName - World identifier
     * @param {Function} mapper - Function(c,z,s,u,v) => THREE.Vector3
     */
    registerPositionMapper(worldName, mapper) {
        this.positionMappers.set(worldName, mapper);
    }

    /**
     * Get 3D position for hexcube coordinates in current world
     */
    getPositionForAddress(c, z, s, u, v) {
        const mapper = this.positionMappers.get(this.currentWorld)
            || this.positionMappers.get('default');

        return mapper(c, z, s, u, v);
    }

    /**
     * Get 3D position for surface coordinates (used by runeboard)
     */
    getPositionForSurface(su, sv, z = 0) {
        // Surface coords are 0-8, convert to ternary u,v
        const u = (su % 3) - 1;
        const v = Math.floor(sv / 3) - 1;

        return this.getPositionForAddress(0, z, 0, u, v);
    }

    // ========================================
    // Wisp Access
    // ========================================

    /**
     * Get a wisp by role
     * @param {string} role - WispRole value
     * @returns {Wisp}
     */
    get(role) {
        return this.wisps.get(role);
    }

    /**
     * Get cursor wisp
     */
    get cursor() {
        return this.wisps.get(WispRole.CURSOR);
    }

    /**
     * Get runeboard wisp
     */
    get runeboard() {
        return this.wisps.get(WispRole.RUNEBOARD);
    }

    /**
     * Get directory wisp
     */
    get directory() {
        return this.wisps.get(WispRole.DIRECTORY);
    }

    // ========================================
    // World Change Handling
    // ========================================

    /**
     * Handle world transition - all wisps fly to new positions
     * @param {string} newWorld - New world name
     * @param {Object} hexcubeState - Current hexcube coordinates
     */
    onWorldChange(newWorld, hexcubeState = {}) {
        const prevWorld = this.currentWorld;
        this.currentWorld = newWorld;

        const targetShape = this.worldShapes[newWorld] || this.worldShapes.default;
        const { c = 0, z = 0, s = 0, u = 0, v = 0 } = hexcubeState;

        console.log(`🜂 World change: ${prevWorld} → ${newWorld}`);

        // Calculate new positions for each wisp
        const directoryPos = this.getPositionForAddress(c, z, s, u, v);

        // Directory wisp - fly to current navigation position
        this.directory.flyTo(directoryPos, {
            pathType: 'arc',
            duration: 800,
            height: 2.0,
            morphTo: targetShape
        });

        // Runeboard wisp - fly to same position initially
        // (will update when user clicks a cell)
        this.runeboard.flyTo(directoryPos.clone().add(new THREE.Vector3(0.3, 0, 0)), {
            pathType: 'arc',
            duration: 700,
            morphTo: targetShape
        });

        // Cursor wisp - hide if world doesn't support hover, else stay
        if (newWorld === 'hexcube') {
            // HexCube supports cursor hover
            this.cursor.morphTo(targetShape, 500);
        } else {
            // Other worlds - cursor wisp may not be applicable
            // Keep visible but could exit if desired
            this.cursor.morphTo(targetShape, 500);
        }
    }

    // ========================================
    // Bulk Operations
    // ========================================

    /**
     * Show all wisps (fly in from edges)
     */
    showAll(hexcubeState = {}) {
        const { c = 0, z = 0, s = 0, u = 0, v = 0 } = hexcubeState;
        const centerPos = this.getPositionForAddress(c, z, s, u, v);

        this.directory.enter({ from: 'top', to: centerPos, duration: 500 });
        this.runeboard.enter({ from: 'left', to: centerPos.clone().add(new THREE.Vector3(0.3, 0, 0)), duration: 450 });
        this.cursor.enter({ from: 'right', to: centerPos.clone().add(new THREE.Vector3(-0.3, 0, 0)), duration: 400 });
    }

    /**
     * Hide all wisps (fly out to edges)
     */
    hideAll(onComplete = null) {
        let completed = 0;
        const checkComplete = () => {
            completed++;
            if (completed >= 3 && onComplete) {
                onComplete();
            }
        };

        this.directory.exit({ to: 'top', duration: 400, onComplete: checkComplete });
        this.runeboard.exit({ to: 'left', duration: 350, onComplete: checkComplete });
        this.cursor.exit({ to: 'right', duration: 300, onComplete: checkComplete });
    }

    /**
     * Immediately hide all wisps (no animation)
     */
    hideAllImmediate() {
        this.wisps.forEach(wisp => wisp.hide());
    }

    /**
     * Immediately show all wisps at current positions
     */
    showAllImmediate() {
        this.wisps.forEach(wisp => wisp.show());
    }

    // ========================================
    // Frame Update
    // ========================================

    /**
     * Update all wisps - call this every frame
     * @param {number} deltaTime - Time since last frame (ms)
     */
    update(deltaTime) {
        if (!this.isInitialized) return;

        this.wisps.forEach(wisp => {
            wisp.update(deltaTime);
        });
    }

    /**
     * Integrate with requestAnimationFrame loop
     * Call this in your render loop
     */
    animate() {
        const now = Date.now();
        const deltaTime = now - this.lastFrameTime;
        this.lastFrameTime = now;

        this.update(deltaTime);
    }

    // ========================================
    // Direct Wisp Control
    // ========================================

    /**
     * Move cursor wisp to a 3D point (for raycaster hover)
     * @param {THREE.Vector3} point - Target position
     */
    moveCursorTo(point) {
        if (!this.cursor.isVisible) {
            this.cursor.setPosition(point);
            this.cursor.show();
        } else {
            this.cursor.flyTo(point, {
                pathType: 'linear',
                duration: 100  // Fast, responsive
            });
        }
    }

    /**
     * Move runeboard wisp to hexcube coordinates (for cell selection)
     * @param {number} su - Surface u (0-2)
     * @param {number} sv - Surface v (0-2)
     * @param {number} z - Plane (-1, 0, 1)
     */
    moveRuneboardTo(su, sv, z) {
        const pos = this.getPositionForSurface(su, sv, z);

        if (!this.runeboard.isVisible) {
            this.runeboard.setPosition(pos);
            this.runeboard.show();
        } else {
            this.runeboard.flyTo(pos, {
                pathType: 'arc',
                duration: 400,
                height: 0.5
            });
        }
    }

    /**
     * Move directory wisp to hexcube coordinates (for navigation)
     * @param {Object} hexcubeState - {c, z, s, u, v}
     */
    moveDirectoryTo(hexcubeState) {
        const { c = 0, z = 0, s = 0, u = 0, v = 0 } = hexcubeState;
        const pos = this.getPositionForAddress(c, z, s, u, v);

        if (!this.directory.isVisible) {
            this.directory.setPosition(pos);
            this.directory.show();
        } else {
            this.directory.flyTo(pos, {
                pathType: 'arc',
                duration: 600,
                height: 1.0
            });
        }
    }

    /**
     * Hide cursor wisp (when mouse leaves objects)
     */
    hideCursor() {
        if (this.cursor.isVisible && !this.cursor.isFlying) {
            this.cursor.exit({ to: 'right', duration: 200 });
        }
    }

    // ========================================
    // Cleanup
    // ========================================

    dispose() {
        this.wisps.forEach(wisp => wisp.dispose());
        this.wisps.clear();
        this.positionMappers.clear();
        this.isInitialized = false;
    }
}

// Singleton instance
const wispManager = new WispManager();

// Export
if (typeof module !== 'undefined' && module.exports) {
    module.exports = { WispManager, wispManager };
} else {
    window.WispManager = WispManager;
    window.wispManager = wispManager;
}
```
