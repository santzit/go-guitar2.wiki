# Architecture Rust GDExtension + Rust Audio Core

This is best if you want Rust as the primary implementation language (you do).

## 1) Godot ↔ Rust (GDExtension boundary)

    You write the Godot extension in Rust.
    Godot calls a Rust API like:
        audio_start(song_path)
        audio_set_music_gain(db)
        audio_set_guitar_gain(db)
        audio_get_song_time()
        analysis_poll_events(max_n)

When to use Rust FFI + GDExtension here

Use Rust GDExtension for:

    Exposing the native audio engine into Godot
    Passing parameters and polling events
    Owning the audio threads and buffers


## 2) Rust Audio Core internals

### Backing track (Wwise) path

    Rust calls `vgmstream` through a small C wrapper:
```
vgmstream_open(path)
vgmstream_read_f32(frames, out_interleaved)
vgmstream_seek(sample)
vgmstream_close()
```

    vgmstream is C; Rust will call it via a stable C ABI wrapper.

### Live guitar path

    Input capture (Rust)
    DSP chain (Rust, later amp sim + cab IR)
    Output (Rust)

### Analysis path

    Rust analysis thread calls cycfi/q via a C++ → C ABI wrapper
    Rust receives pitch/features and converts to gameplay events

## 3) Output strategy (best for latency)

    Rust writes to the audio device directly (recommended for lowest latency)
    Godot is just visuals + gameplay logic driven by the “audio clock”
