# CONTINUUM — Ambient Synthesizer

**Six controls. Three primary colours. One continuous ambient engine.**

**Continuum** is a free, minimalist 8-voice polyphonic ambient synthesizer (Windows VST3) built with JUCE and C++. Inspired by Bauhaus design principles—*form following function*—it strips away sub-menus and clutter in favour of a crisp, resolution-independent vector interface designed for slow movement, harmonic warmth, and space.

---

## Controls & Architecture

The interface is organized into three primary colour columns, plus a master output trim:

### Red — Timbre
* **SHAPE:** Smoothly morphs the oscillator waveform from a pure **Sine** (`0%`), through **Triangle** (`50%`), to a soft **Sawtooth** (`100%`).
* **TONE:** Sweeps a musical, resonant low-pass filter (`120 Hz` – `12 kHz`) across the oscillator harmonics.

### Blue — Envelope
* **ATTACK:** Shapes the fade-in time from crisp swells (`10 ms`) to slow, evolving entrances (`4.0 s`).
* **RELEASE:** Controls the decay tail from short holds (`100 ms`) up to vast, overlapping fades (`8.0 s`).

### Yellow — Motion & Space
* **DRIFT:** Introduces a slow `0.35 Hz` LFO that gently modulates both pitch (subtle tape-style instability) and filter cutoff.
* **SPACE:** Controls a global stereo reverb engine, scaling room size and wet/dry balance simultaneously.

### Master
* **OUT:** Master output level trim with built-in polyphonic headroom scaling.

---

## Factory Presets

Continuum ships with 5 built-in ambient presets accessible from the top header dropdown:

1. **Init Pad** — Clean, balanced sine pad starting point.
2. **Warm Tape** — Softly filtered harmonics with generous pitch drift.
3. **Deep Horizon** — Dark, slow-blooming sub-ambient wash.
4. **Glass Shimmer** — Bright, crystalline saw/triangle overtones in a wide stereo space.
5. **Drifting Mist** — Maximum drift and space for evolving, beatless textures.

---

## Installation (Windows 64-bit VST3)

1. Download the latest release `.zip` from the **Releases** page and extract it.
2. Copy the **`ContinuumAmbSynth.vst3`** folder into your system's VST3 directory:
   ```text
   C:\Program Files\Common Files\VST3\
   ```
3. Restart your DAW (Studio One, Ableton Live, Reaper, FL Studio, etc.) or run a plugin rescan.
4. Load **Continuum** onto an Instrument track.

### System Requirements
* **OS:** Windows 10 / 11 (64-bit)
* **Format:** VST3
* **Runtime:** Statically linked (no additional Visual C++ redistributables required)

### Music & Support
Continuum v1.0 is completely free. You can hear the full demo track *Space Drift*—created entirely with Continuum—on Bandcamp:

* **Space Drift (Bandcamp):** https://rodentsconquernewyork.bandcamp.com/track/space-drift-continuum-ambient-synth-demo
* **Web:** https://plus-one.uk

---

## License

Continuum is free to download and use in both personal and commercial music projects.
