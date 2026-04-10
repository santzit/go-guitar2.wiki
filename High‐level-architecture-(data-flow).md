# High-level architecture (data flow)

## 1) Backing track (Rocksmith music) path

PSARC assets → vgmstream decode → PCM → Rust mixer

    - vgmstream decodes .wem (and other supported formats) into PCM frames
    - Rust streams PCM, handles seek/loop/speed (if you implement time-stretch later)

## 2) Live guitar path

Audio input → Carla-hosted Guitarix plugin → processed PCM → Rust mixer

    - Rust captures DI (mono)
    - Feeds DI blocks into Carla host
    - Carla runs the Guitarix amp/pedalboard plugin
    - Output is processed guitar audio (mono/stereo depending on plugin)

## 3) Detection path

Tap DI (pre-amp) → q (cycfi/q) → events → Godot

    - Separate analysis thread
    - Outputs pitch/confidence/technique events with timestamps aligned to the audio clock

## 4) Final output

Rust mixer → audio device output

    - Mix: backing track + processed guitar (+ UI SFX if you want)
    - Rust owns the authoritative song_time_samples

## 5) Godot

    Renders + gameplay
    Controls parameters (volumes, tone changes, plugin params)
    Polls song_time and detection events


## Practical mapping (Linux / Windows / Mac)

    - Linux “pro audio”: JACK / PipeWire-JACK
    - Windows “pro audio”: ASIO
    - macOS “pro audio”: CoreAudio is already very good; often no extra backend is needed

## Resampling

Use [Rubato](https://github.com/HEnquist/rubato) for resampling Audio.

   - High-quality sample-rate conversion (good for music)
   - Slightly heavier CPU than linear interpolation
   - Typically works in block/chunk mode (which fits your engine blocks)

Use this for resampling decoded backing audio (44.1k ↔ 48k).

For First Editions we will  assume the Guitar Input will be 48k(Real tone cable or similar).

Resampling will be used for Music Audio (WEM/Wwise) and Output device. 
Resample only when necessary, WEM or Output device is not 48khz compatible


## Mixer

 (MVP, fastest to playable)

   - cpal full duplex
   - custom mixer with 3 buses: backing, guitar_wet, ui
   - vgmstream decode thread → ring buffer
   - guitar input → FX chain → ring buffer
   - mix in callback

Build own mixer (small fixed buses + stem ducking + meters)

### Sound sources:

    - WEM stem decoders → StemLead/StemRhythm/StemBass/Music
    - Live input FX output → Player
    - UI SFX generator → UI

### Output buses (what the user controls)

    - UI bus (menus, SFX)
    - Music bus (the backing mix; sometimes global music volume)
    - Lead Guitar stem bus
    - Rhythm Guitar stem bus
    - Bass stem bus
    - Player Instrument bus (live guitar/bass input after FX)
    - Master bus

You can also add:

    - Metronome/Count-in bus
    - Mic/Room bus (if you add it later)

Each bus has: gain_db, mute, maybe solo.

## VST Plugins

  Future (maybe)

  Use https://maolan.github.io/ as starting point for VST3 Hosting to Allow VST3 plugins tunes, eg.: Amplitune, Guitarix,etc

