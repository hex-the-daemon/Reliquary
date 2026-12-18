---
Name: wisp-wisp-bindings
Kind: chip
Body:
  title: Binds wisps to Portal UI events
Mark:
  category: wisp
  complexity_level: module
  content_type: application/javascript
  injection_target: head
  is_active: true
  load_order: 3
  type: vanilla_js
Data:
  load_order: 43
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
  - wisp-bindings
  - visibility: public
  visibility: public
Link:
  summoner: portal
---

# wisp-wisp-bindings

The exact body served at `/init/chips/wisp-wisp-bindings.js`.

```javascript
/**
 * Wisp Bindings - Event subscriptions for wisps
 *
 * Connects the three sacred wisps to Portal's navigation systems:
 * - Directory Wisp ← hexcube state changes
 * - Runeboard Wisp ← rune cell clicks
 * - Cursor Wisp ← raycaster hover (3D objects)
 *
 * @genesis Day 00187
 * @requires wispManager, hexcube (global)
 */

const WispBindings = {
    isInitialized: false,
    raycaster: null,
    mouse: new THREE.Vector2(),
    worldObjects: [],
    camera: null,

    // ========================================
    // Initialization
    // ========================================

    /**
     * Initialize all wisp bindings
     * @param {Object} options - Configuration
     * @param {THREE.Scene} options.scene - Three.js scene
     * @param {THREE.Camera} options.camera - Active camera
     * @param {Array} options.worldObjects - Objects to raycast against
     */
    init(options = {}) {
        if (this.isInitialized) {
            console.warn('WispBindings already initialized');
            return;
        }

        const { scene, camera, worldObjects = [] } = options;

        if (!scene) {
            console.error('WispBindings.init requires a scene');
            return;
        }

        // Initialize WispManager with scene
        wispManager.init(scene);

        // Store references for raycasting
        this.camera = camera;
        this.worldObjects = worldObjects;
        this.raycaster = new THREE.Raycaster();

        // Bind to Portal systems
        this._bindHexcube();
        this._bindRuneboard();
        this._bindRaycaster();
        this._bindWorldCommands();

        this.isInitialized = true;
        console.log('🜂 WispBindings initialized');
    },

    // ========================================
    // Hexcube Binding (Directory Wisp)
    // ========================================

    _bindHexcube() {
        // Wrap the shift functions to detect state changes
        const originalShiftSurface = window.shiftSurface;
        const originalShiftPlane = window.shiftPlane;
        const originalShiftCube = window.shiftCube;

        if (typeof originalShiftSurface === 'function') {
            window.shiftSurface = (du, dv) => {
                const oldState = { ...hexcube };
                originalShiftSurface(du, dv);
                this._onHexcubeChange(oldState, hexcube);
            };
        }

        if (typeof originalShiftPlane === 'function') {
            window.shiftPlane = (dz) => {
                const oldState = { ...hexcube };
                originalShiftPlane(dz);
                this._onHexcubeChange(oldState, hexcube);
            };
        }

        if (typeof originalShiftCube === 'function') {
            window.shiftCube = (dc) => {
                const oldState = { ...hexcube };
                originalShiftCube(dc);
                this._onHexcubeChange(oldState, hexcube);
            };
        }

        // Also expose a manual trigger for direct state changes
        window.notifyHexcubeChange = (oldState, newState) => {
            this._onHexcubeChange(oldState, newState);
        };
    },

    _onHexcubeChange(oldState, newState) {
        // Move directory wisp to new position
        wispManager.moveDirectoryTo(newState);
    },

    // ========================================
    // Runeboard Binding (Runeboard Wisp)
    // ========================================

    _bindRuneboard() {
        // Hook into handleRuneCellClick if it exists
        const originalHandler = window.handleRuneCellClick;

        if (typeof originalHandler === 'function') {
            window.handleRuneCellClick = (cell) => {
                // Call original handler first
                originalHandler(cell);

                // Then move runeboard wisp
                this._onRuneCellClick(cell);
            };
        } else {
            // Fallback: listen for clicks on rune cells directly
            document.addEventListener('click', (event) => {
                const cell = event.target.closest('.rune-cell');
                if (cell && !cell.classList.contains('disabled')) {
                    this._onRuneCellClick(cell);
                }
            });
        }
    },

    _onRuneCellClick(cell) {
        // Extract surface coordinates from cell data
        const surfaceData = cell.dataset.surface;
        if (!surfaceData) return;

        const parts = surfaceData.split(',');
        const su = parseInt(parts[0], 10) || 0;
        const sv = parseInt(parts[1], 10) || 0;

        // Get current plane from hexcube
        const z = (typeof hexcube !== 'undefined') ? hexcube.z : 0;

        // Move runeboard wisp
        wispManager.moveRuneboardTo(su, sv, z);
    },

    // ========================================
    // Raycaster Binding (Cursor Wisp)
    // ========================================

    _bindRaycaster() {
        // Mouse move for hover detection
        document.addEventListener('mousemove', (event) => {
            this._onMouseMove(event);
        });

        // Touch support
        document.addEventListener('touchmove', (event) => {
            if (event.touches.length > 0) {
                this._onMouseMove(event.touches[0]);
            }
        });
    },

    _onMouseMove(event) {
        if (!this.camera || this.worldObjects.length === 0) return;

        // Convert screen coordinates to normalized device coordinates
        this.mouse.x = (event.clientX / window.innerWidth) * 2 - 1;
        this.mouse.y = -(event.clientY / window.innerHeight) * 2 + 1;

        // Cast ray
        this.raycaster.setFromCamera(this.mouse, this.camera);
        const intersects = this.raycaster.intersectObjects(this.worldObjects, true);

        if (intersects.length > 0) {
            // Hover detected - perch wisp on top-center of hit object
            const hit = intersects[0];
            const obj = hit.object;
            // Get world-space bounding box of the hit object
            const box = new THREE.Box3().setFromObject(obj);
            const center = box.getCenter(new THREE.Vector3());
            const top = box.max.y;
            // Perch point: top-center of object, slightly above
            const perch = new THREE.Vector3(center.x, top + 0.3, center.z);
            wispManager.moveCursorTo(perch);
        } else {
            // No hover - hide cursor wisp
            wispManager.hideCursor();
        }
    },

    /**
     * Update the list of objects to raycast against
     * Call this when world changes or objects are added/removed
     */
    setWorldObjects(objects) {
        this.worldObjects = objects;
    },

    /**
     * Update camera reference
     * Call this if camera changes
     */
    setCamera(camera) {
        this.camera = camera;
    },

    // ========================================
    // World Command Binding
    // ========================================

    _bindWorldCommands() {
        // Hook into world change commands if loadWorld exists
        const originalLoadWorld = window.loadWorld;

        if (typeof originalLoadWorld === 'function') {
            window.loadWorld = (worldName, options = {}) => {
                // Call original
                const result = originalLoadWorld(worldName, options);

                // Notify wisp manager
                this._onWorldChange(worldName);

                return result;
            };
        }

        // Also listen for /world commands via terminal
        // This would hook into the terminal command parser
        // For now, expose manual trigger
        window.notifyWorldChange = (worldName) => {
            this._onWorldChange(worldName);
        };
    },

    _onWorldChange(worldName) {
        const hexcubeState = (typeof hexcube !== 'undefined') ? hexcube : {};
        wispManager.onWorldChange(worldName, hexcubeState);
    },

    // ========================================
    // Animation Integration
    // ========================================

    /**
     * Call this in your render/animation loop
     */
    update() {
        wispManager.animate();
    },

    // ========================================
    // Manual Controls
    // ========================================

    /**
     * Show all wisps at current hexcube position
     */
    showWisps() {
        const hexcubeState = (typeof hexcube !== 'undefined') ? hexcube : {};
        wispManager.showAll(hexcubeState);
    },

    /**
     * Hide all wisps
     */
    hideWisps(callback) {
        wispManager.hideAll(callback);
    },

    /**
     * Get the wisp manager for direct control
     */
    getManager() {
        return wispManager;
    },

    // ========================================
    // Cleanup
    // ========================================

    dispose() {
        // Note: Can't easily unwrap the function hooks
        // In practice, page reload handles cleanup
        wispManager.dispose();
        this.isInitialized = false;
        this.worldObjects = [];
        this.camera = null;
    }
};

// Export
if (typeof module !== 'undefined' && module.exports) {
    module.exports = { WispBindings };
} else {
    window.WispBindings = WispBindings;
}
```
