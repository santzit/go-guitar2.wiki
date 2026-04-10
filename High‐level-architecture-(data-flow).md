# High-level architecture (data flow)

## 1) Backing track (Rocksmith music) path

PSARC assets → vgmstream decode → PCM → Rust mixer

    vgmstream decodes .wem (and other supported formats) into PCM frames
    Rust streams PCM, handles seek/loop/speed (if you implement time-stretch later)

## 2) Live guitar path

Audio input → Carla-hosted Guitarix plugin → processed PCM → Rust mixer

    Rust captures DI (mono)
    Feeds DI blocks into Carla host
    Carla runs the Guitarix amp/pedalboard plugin
    Output is processed guitar audio (mono/stereo depending on plugin)

## 3) Detection path

Tap DI (pre-amp) → q (cycfi/q) → events → Godot

    Separate analysis thread
    Outputs pitch/confidence/technique events with timestamps aligned to the audio clock

## 4) Final output

Rust mixer → audio device output

    Mix: backing track + processed guitar (+ UI SFX if you want)
    Rust owns the authoritative song_time_samples

## 5) Godot

    Renders + gameplay
    Controls parameters (volumes, tone changes, plugin params)
    Polls song_time and detection events


## Practical mapping (Linux / Windows / Mac)

    Linux “pro audio”: JACK / PipeWire-JACK
    Windows “pro audio”: ASIO
    macOS “pro audio”: CoreAudio is already very good; often no extra backend is needed
