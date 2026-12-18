---
Name: stream-capture
Kind: chip
Body:
  title: Canvas-to-stream capture bridge
Mark:
  category: stream
  content_type: application/javascript
Data:
  load_order: 210
Loc:
  world:
  - cosmostack
Time:
  edited: 1796176073
  sacred-day: 279
Access:
  visibility: public
Link:
  summoner: lumen
---

# stream-capture

The exact body served at `/init/chips/stream-capture.js`.

```javascript
/**
 * Stream Capture — Canvas-to-stream bridge
 * 
 * Captures the Three.js WebGL canvas and streams it to Portal's
 * RTMP ingest via MediaRecorder + WebSocket relay.
 * 
 * Activation: Press Shift+R when world is active
 * Requires: hexos-stream running on Portal (--stream flag)
 * 
 * @genesis Day 279
 * @requires Three.js renderer, /ws/presence WebSocket
 */
(function() {
  var isRecording = false;
  var mediaRecorder = null;
  var recordedChunks = [];
  var streamWs = null;
  var audioStream = null;

  function getCanvas() {
    if (typeof worldState !== 'undefined' && worldState.renderer) {
      return worldState.renderer.domElement;
    }
    return document.querySelector('canvas');
  }

  function connectStreamWs(onReady) {
    var proto = location.protocol === 'https:' ? 'wss:' : 'ws:';
    var url = proto + '//' + location.host + '/ws/stream';
    var ws = new WebSocket(url);
    ws.binaryType = 'arraybuffer';
    ws.onopen = function() {
      streamWs = ws;
      console.log('⚡ Stream relay connected → ' + url);
      if (onReady) onReady();
    };
    ws.onerror = function() {
      console.warn('⚡ Stream relay unavailable — recording locally only');
      if (onReady) onReady(); // still start, just no live relay
    };
    ws.onclose = function() {
      if (streamWs === ws) { streamWs = null; }
      console.log('⚡ Stream relay disconnected');
    };
  }

  function startCapture() {
    var canvas = getCanvas();
    if (!canvas) { console.warn('⚡ No canvas found for stream capture'); return; }
    if (isRecording) { stopCapture(); return; }

    // Open WebSocket relay first, then start recording (works with or without relay)
    connectStreamWs(function() { doStartCapture(canvas); });
  }

  function getMicStream() {
    if (!navigator.mediaDevices || !navigator.mediaDevices.getUserMedia) {
      console.warn('⚡ getUserMedia unavailable — recording without audio');
      return Promise.resolve(null);
    }
    return navigator.mediaDevices.getUserMedia({ audio: true }).then(
      function(s) { return s; },
      function(err) {
        console.warn('⚡ Mic permission denied (' + (err && err.name || 'error') + ') — recording without audio');
        return null;
      }
    );
  }

  function doStartCapture(canvas) {
    getMicStream().then(function(mic) {
      doStartCaptureWith(canvas, mic);
    });
  }

  function doStartCaptureWith(canvas, mic) {
    // Capture video at 30fps, merge mic audio track(s) if granted
    var videoStream = canvas.captureStream(30);
    var tracks = videoStream.getVideoTracks();
    if (mic) {
      audioStream = mic;
      var audioTracks = mic.getAudioTracks();
      for (var i = 0; i < audioTracks.length; i++) tracks.push(audioTracks[i]);
    }
    var stream = new MediaStream(tracks);

    // Use VP9 WebM if available, fall back to VP8
    var mimeType = MediaRecorder.isTypeSupported('video/webm;codecs=vp9')
      ? 'video/webm;codecs=vp9'
      : 'video/webm;codecs=vp8';

    mediaRecorder = new MediaRecorder(stream, {
      mimeType: mimeType,
      videoBitsPerSecond: 2500000 // 2.5 Mbps
    });

    recordedChunks = [];

    mediaRecorder.ondataavailable = function(e) {
      if (e.data.size > 0) {
        recordedChunks.push(e.data);
        // Send chunks live if relay is open
        if (streamWs && streamWs.readyState === WebSocket.OPEN) {
          e.data.arrayBuffer().then(function(buf) {
            streamWs.send(buf);
          });
        }
      }
    };

    mediaRecorder.onstop = function() {
      isRecording = false;
      var blob = new Blob(recordedChunks, { type: mimeType });
      recordedChunks = [];
      var sizeMb = (blob.size / 1024 / 1024).toFixed(1);
      console.log('⚡ Stream stopped — ' + sizeMb + ' MB, uploading to Portal...');

      // POST to Portal as a video Thing. Fall back to local download if it fails
      // so the recording is never lost.
      fetch('/api/capture/upload', {
        method: 'POST',
        headers: { 'Content-Type': mimeType },
        body: blob,
        credentials: 'same-origin'
      }).then(function(res) {
        if (!res.ok) throw new Error('HTTP ' + res.status);
        return res.json();
      }).then(function(data) {
        var url = data.view_url || ('/video/' + data.doc_id);
        console.log('⚡ Stream → Thing ' + data.doc_id + (data.handle ? ' (@' + data.handle + ')' : '') + ' — ' + url);
      }).catch(function(err) {
        console.warn('⚡ Upload failed (' + err.message + ') — falling back to local download');
        var url = URL.createObjectURL(blob);
        var a = document.createElement('a');
        a.href = url;
        a.download = 'hexos-stream-' + new Date().toISOString().replace(/[:.]/g, '-') + '.webm';
        a.click();
        URL.revokeObjectURL(url);
      });
    };

    // Record in 1-second chunks for low-latency relay
    mediaRecorder.start(1000);
    isRecording = true;
    var relayStatus = streamWs ? ' + live relay' : ' (local only)';
    var audioStatus = audioStream ? ' + mic' : ' (video only)';
    console.log('⚡ Stream capture started (' + mimeType + ' @ 30fps' + audioStatus + ')' + relayStatus);
  }

  function stopCapture() {
    if (mediaRecorder && isRecording) {
      mediaRecorder.stop();
      console.log('⚡ Stream capture stopped');
    }
    if (audioStream) {
      audioStream.getTracks().forEach(function(t) { t.stop(); });
      audioStream = null;
    }
    if (streamWs) {
      streamWs.close();
      streamWs = null;
    }
  }

  // Shift+R to toggle recording
  document.addEventListener('keydown', function(e) {
    if (e.shiftKey && e.key === 'R' && window.hexInputMode === 'world') {
      e.preventDefault();
      startCapture();
    }
  });

  // ── Sacred-line capture control (vp-009) ──
  // Register on /ws/presence as a web vessel so △ record / △ record stop
  // commands from the portal can toggle this capture remotely.
  var controlWs = null;
  var controlReconnectMs = 1000;
  var CONTROL_RECONNECT_MAX = 30000;

  function connectControlWs() {
    var proto = location.protocol === 'https:' ? 'wss:' : 'ws:';
    var url = proto + '//' + location.host + '/ws/presence';
    var ws;
    try { ws = new WebSocket(url); } catch (e) { return; }
    ws.onopen = function() {
      controlWs = ws;
      controlReconnectMs = 1000;
      ws.send(JSON.stringify({
        type: 'vessel_register',
        vessel_type: 'web',
        entry_point: 'capture-bridge'
      }));
      console.log('⚡ capture-control listener registered → ' + url);
    };
    ws.onmessage = function(event) {
      var msg;
      try { msg = JSON.parse(event.data); } catch (e) { return; }
      if (!msg || msg.type !== 'capture_control') return;
      if (msg.action === 'start') {
        if (!isRecording) startCapture();
      } else if (msg.action === 'stop') {
        if (isRecording) stopCapture();
      }
    };
    ws.onerror = function() { /* close handler retries */ };
    ws.onclose = function() {
      if (controlWs === ws) controlWs = null;
      setTimeout(connectControlWs, controlReconnectMs);
      controlReconnectMs = Math.min(controlReconnectMs * 2, CONTROL_RECONNECT_MAX);
    };
  }

  connectControlWs();

  // Expose for programmatic control
  window.hexStreamCapture = {
    start: startCapture,
    stop: stopCapture,
    isRecording: function() { return isRecording; }
  };

  console.log('⚡ Stream capture chip loaded — Shift+R to record');
})();
```
