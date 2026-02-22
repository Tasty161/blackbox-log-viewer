# Motor Noise Playback Feature Notes

## Purpose
Adds a simulated motor-audio layer while reviewing blackbox logs so playback gives audible feedback tied to logged motor output.

## What was added
- New playback toolbar toggle: `.log-motor-noise`.
- Web Audio motor synthesizer using:
  - Sawtooth oscillator for tonal rotor whine.
  - Procedural white-noise buffer routed through a band-pass filter for prop/air texture.
- Runtime mapping from averaged normalized `motor[n]` values to sound parameters (pitch, gain, filter frequency).
- Play/pause and log-state integration so sound only runs when appropriate.

## Safety/cleanup refinements
- Feature now checks runtime support (`AudioContext`/`webkitAudioContext`) and disables the UI control when unsupported.
- Audio context is created lazily (only when needed), not eagerly during startup.
- Handles resume failures safely (no uncaught promise noise if autoplay policies block audio).
- Guards against missing `motorOutput` metadata by falling back to sane defaults.
- Disposes the audio context on window unload.

## Follow-up ideas
- Persist toggle state in preferences.
- Add optional volume control and/or tone profile presets.
- Add per-motor spatialization (stereo/3D) for richer diagnostics.
