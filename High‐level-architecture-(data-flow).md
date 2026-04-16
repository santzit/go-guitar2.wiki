# High-level architecture (data flow)

---

## 1) Backing track (Rocksmith music) path

PSARC assets → contains WEM, SNG, XML sound info [Rocksmith2014.rs](https://github.com/santzit/Rocksmith2014.rs) lib

 - Use vgmstream to decode at runtime (.wem → PCM/OGG), in memory, no file extraction.
 
This is already working.

Godot handles:
- playback (streaming)
- seeking / looping
- per-stem control (lead, rhythm, bass, mix)

👉 Godot is the **owner of all backing audio playback**

---

## 2) Live guitar path (Rust)

Audio input → preprocessing → split

- Rust captures DI signal (mono, low latency)
- Optional preprocessing:
  - gain staging
  - noise gate
  - light EQ

Signal is split into two paths:

### 🎸 Audio path (monitoring)
Processed PCM → streamed to Godot

- Sent via native bridge (GDExtension)
- Buffered to match Godot’s audio system
- Routed to **Player Instrument bus**

---

### 🧠 Detection path (see section 3)

---

## 3) Detection path (Rust)

Tap DI (pre-FX) → Cycfi Q → hz_audio_to_midi → note events → Godot

- Runs on a **separate analysis thread**
- Uses clean DI signal for accuracy
- Outputs:
  - pitch
  - note on/off
  - confidence
  - timing (sample-based timestamps)

👉 Detection is fully **decoupled from audio playback**

---

## 4) Audio + event bridge (Rust → Godot)

Rust sends three things:

### 1. Guitar audio stream
- Continuous PCM frames
- Buffered for stable playback in Godot

### 2. Detection events
- Timestamped note events
- Sent via:
  - polling API, or
  - signal/callback system

### 3. Time reference
- `input_time_samples` or `audio_time_seconds`
- Used for sync alignment

---

## 5) Final output (Godot mixer)

Godot audio buses → Master → audio device

Godot mixes:

- backing track stems
- live guitar input (from Rust)
- UI / SFX

👉 All mixing logic lives in Godot

---

## 6) Godot (game engine layer)

Godot is responsible for:

- Rendering (note highway, UI)
- Gameplay logic (hit/miss, scoring)
- Audio mixing (via buses)
- Adaptive audio behavior

Godot receives:

- note detection events (Rust)
- audio stream (guitar)
- timing reference (for sync)

---

## Practical mapping (audio backends)

Rust handles input using platform-specific backends:

- **Linux**: JACK / PipeWire  
- **Windows**: ASIO (preferred), WASAPI  
- **macOS**: CoreAudio  

👉 Rust owns:
- input device
- buffer size
- low-latency guarantees

---

## Resampling

Use Rubato if needed.

### Strategy:

- Target sample rate: **48 kHz**
- Guitar input: assume **48 kHz**
- Convert backing assets to **48 kHz offline when possible**

### Only resample when:
- device sample rate ≠ 48 kHz  
- asset sample rate ≠ 48 kHz  

Avoid real-time resampling unless necessary.

---

## Mixing (Godot-based)

### Philosophy

- ❌ No full mixer in Rust  
- ✔ Rust = input + detection only  
- ✔ Godot = playback + mixing + control  

---

## Sound sources

- Backing stems:
  - Lead guitar
  - Rhythm guitar
  - Bass
  - Full mix

- Live input:
  - Player guitar (from Rust stream)

- UI:
  - SFX / feedback sounds

---

## Audio bus layout (Godot)
```
Master
├── Music
│ ├── Lead
│ ├── Rhythm
│ ├── Bass
│ └── Mix
├── Guitar (Player)
└── UI
```

---

## Output buses (user-facing)

Each bus supports:
- gain_db
- mute
- optional solo

### Main buses

- UI bus (menus, SFX)
- Music bus (global backing)
- Lead Guitar stem bus
- Rhythm Guitar stem bus
- Bass stem bus
- Player Instrument bus
- Master bus

---

## Adaptive mixing (Rocksmith-style)

Godot controls:

- stem muting (e.g. mute lead if player misses)
- dynamic volume adjustments
- practice mode isolation
- blending player guitar vs original track

---

## Synchronization (critical)

Rust provides:
- precise timestamps (audio-domain)
- stable input timing

Godot must:
- align playback time with detection events

### Recommended approach

- Use a shared time reference:
  - samples or seconds
- Apply fixed latency compensation offset
- Never rely on frame timing for scoring

---

## Final architecture summary
```
[Rust]
Audio Input → preprocess
├── → hz_audio_to_midi → note events → Godot
└── → audio stream → Godot
```
```
[Godot]
Backing stems → audio buses
Guitar stream → guitar bus
SFX → UI bus
```

All buses → Master → Output

Gameplay:

uses detection events
synced via shared timing


---

## Bottom line

- 🎸 Rust = **real-time audio input + detection + timing**
- 🎵 Godot = **mixing + playback + gameplay**
- 🔗 Bridge = **audio stream + timestamped events**

This gives you:
- low latency where it matters  
- flexibility for gameplay and mixing  
- a clean, scalable architecture  