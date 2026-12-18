---
Name: audioreactor
Kind: chip
Body:
  title: Decoupled audio energy provider — mic capture + frequency analysis
Mark:
  category: audio
  subcategory: input
Data:
  load_order: 45
Loc:
  world:
  - all
Time:
  edited: 1796176085
Access:
  visibility: public
Link:
  summoner: lumen
---

# audioreactor

The exact body served at `/init/chips/audioreactor.js`.

```javascript
// init-audioreactor.js — Decoupled audio energy provider
// citrine.world: ["all"] — any world can use it
// topaz.load_order: 45 (after wisps, before state)
//
// Provides window.AudioReactor for any chip to consume.
// Mic activation is explicit — call AudioReactor.start()
// or dispatch 'audioreactor:start' event.

(function() {
  'use strict';

  var audioCtx = null;
  var analyser = null;
  var dataArray = null;
  var freqArray = null;
  var micStream = null;
  var FFT_SIZE = 256;
  var _active = false;

  var AudioReactor = {

    // ── State ──
    get active() { return _active; },

    // ── Start mic capture ──
    start: async function() {
      if (_active) return true;
      try {
        audioCtx = new (window.AudioContext || window.webkitAudioContext)();
        if (audioCtx.state === 'suspended') await audioCtx.resume();

        analyser = audioCtx.createAnalyser();
        analyser.fftSize = FFT_SIZE;
        analyser.smoothingTimeConstant = 0.8;

        dataArray = new Uint8Array(analyser.frequencyBinCount);
        freqArray = new Uint8Array(analyser.frequencyBinCount);

        micStream = await navigator.mediaDevices.getUserMedia({
          audio: { echoCancellation: false, noiseSuppression: false, autoGainControl: false }
        });
        audioCtx.createMediaStreamSource(micStream).connect(analyser);

        _active = true;
        window.dispatchEvent(new CustomEvent('audioreactor:active'));
        console.log('🎤 AudioReactor active');
        return true;
      } catch (err) {
        console.warn('🎤 AudioReactor failed:', err.message || err.name);
        return false;
      }
    },

    // ── Stop mic ──
    stop: function() {
      if (micStream) {
        micStream.getTracks().forEach(function(t) { t.stop(); });
        micStream = null;
      }
      if (audioCtx) {
        audioCtx.close();
        audioCtx = null;
      }
      analyser = null;
      dataArray = null;
      freqArray = null;
      _active = false;
      window.dispatchEvent(new CustomEvent('audioreactor:inactive'));
    },

    // ── Read audio data (call once per frame) ──
    sample: function() {
      if (!analyser) return;
      analyser.getByteFrequencyData(freqArray);
      analyser.getByteTimeDomainData(dataArray);
    },

    // ── Get energy for a frequency band (0-1) ──
    // bandIndex: which band (0 to totalBands-1)
    // totalBands: how many bands to divide spectrum into
    getEnergy: function(bandIndex, totalBands) {
      if (!freqArray) return 0;
      var bins = freqArray.length;
      var bandSize = Math.floor(bins / totalBands);
      var sum = 0;
      var start = bandIndex * bandSize;
      for (var i = start; i < start + bandSize && i < bins; i++) {
        sum += freqArray[i];
      }
      return (sum / bandSize) / 255;
    },

    // ── Get waveform sample (-1 to 1) ──
    getWaveform: function(index, totalBands) {
      if (!dataArray) return 0;
      var i = Math.floor((index / totalBands) * dataArray.length);
      return (dataArray[i] - 128) / 128;
    },

    // ── Get total average energy (0-1) ──
    getTotalEnergy: function() {
      if (!freqArray) return 0;
      var sum = 0;
      for (var i = 0; i < freqArray.length; i++) sum += freqArray[i];
      return (sum / freqArray.length) / 255;
    },

    // ── Get raw arrays for custom analysis ──
    getRawFrequency: function() { return freqArray; },
    getRawWaveform: function() { return dataArray; },
  };

  // Expose globally
  window.AudioReactor = AudioReactor;

  // Listen for start event (e.g. from a die smash or UI action)
  window.addEventListener('audioreactor:start', function() {
    AudioReactor.start();
  });

  console.log('🎤 AudioReactor chip loaded (inactive — call AudioReactor.start())');

})();
```
