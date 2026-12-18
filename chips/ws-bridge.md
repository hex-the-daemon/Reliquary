---
Name: ws-bridge
Kind: chip
Data:
  load_order: 160
Loc:
  world:
  - cosmostack
Time:
  edited: 1796176152
Access:
  visibility: public
---

# ws-bridge

The exact body served at `/init/chips/ws-bridge.js`.

```javascript
/* init-ws-bridge.js — CS.bus → Portal /hx WebSocket bridge (ca-016)
 * load_order: 160  |  citrine.world: ["cosmostack"]
 *
 * Subscribes to CS.bus events emitted by init-cosmostack (load_order 150)
 * and forwards them to Portal via the EXISTING /hx WebSocket connection
 * (the `socket` global from init-terminal, load_order ~120).
 *
 * Portal receives these as WsVesselMessage::WorldStateEvent — handled silently
 * in handle_websocket_hx (no terminal output). Emitted to SSE WorldEvent::Command
 * for any Portal SSE subscribers (e.g. other vessels, dashboard integrations).
 *
 * Wire protocol: raw JSON, NOT the HxRequest format (no id/cmd/context).
 * { "type": "world_state_event", "event": "<name>", "piece_id"?, "face_idx"?, "value"? }
 *
 * Events forwarded:
 *   activePiece    → piece_id = piece.id (or null)
 *   rollStart      → piece_id + value = mode
 *   rollSettle     → piece_id + face_idx
 *   rollModeChanged → value = 'box'|'free'
 *   inputMode      → value = 'world'|'terminal'
 *   viewChanged    → piece_id + value = view name
 */
(function() {
  'use strict';
  if (typeof window === 'undefined') return;

  // Guard: cs-state (bus) must be loaded before this chip (148 < 160)
  if (!window.CS || !window.CS.bus) {
    console.warn('init-ws-bridge: CS.bus not available — events will not forward to Portal');
    return;
  }

  var bus = window.CS.bus;

  // Access the /hx socket (global `socket` from init-terminal)
  function _hxSocket() {
    return (typeof socket !== 'undefined' &&
            socket !== null &&
            socket.readyState === WebSocket.OPEN) ? socket : null;
  }

  // Send a world_state_event to Portal on the /hx socket
  function _fwd(event, piece_id, face_idx, value) {
    var s = _hxSocket();
    if (!s) return; // Silent if WS not ready — events are best-effort
    var msg = { type: 'world_state_event', event: event };
    if (piece_id !== undefined && piece_id !== null) msg.piece_id = String(piece_id);
    if (face_idx !== undefined && face_idx !== null) msg.face_idx = face_idx | 0;
    if (value   !== undefined && value   !== null) msg.value   = String(value);
    try { s.send(JSON.stringify(msg)); } catch (_) {}
  }

  // ── Subscriptions ────────────────────────────────────────

  bus.on('activePiece', function(piece) {
    _fwd('activePiece', piece ? piece.id : null);
  });

  bus.on('rollStart', function(d) {
    _fwd('rollStart', d && d.piece ? d.piece.id : null, null, d ? d.mode : null);
  });

  bus.on('rollSettle', function(d) {
    _fwd('rollSettle', d && d.piece ? d.piece.id : null, d ? d.faceIdx : null);
  });

  bus.on('rollModeChanged', function(mode) {
    _fwd('rollModeChanged', null, null, mode);
  });

  bus.on('inputMode', function(mode) {
    _fwd('inputMode', null, null, mode);
  });

  bus.on('viewChanged', function(d) {
    _fwd('viewChanged', d && d.piece ? d.piece.id : null, null, d ? d.view : null);
  });

  console.log('◇ init-ws-bridge loaded — CS.bus → Portal /hx bridge active');
})();
```
