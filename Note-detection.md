
## Arquitecture

Audio input
   ↓
- ✔ hz_audio_to_midi → pitch estimation (https://github.com/cycfi/hz_audio_to_midi)
- ✔ Q library → filtering + smoothing (https://github.com/cycfi/q)
- ✔ Game logic → validation + scoring (`GDScript ??`)


## Pipeline
```
Audio input
   ↓
Band-pass filter per string(Q library) 
   ↓
hz_audio_to_midi
   ↓
Get detected pitch (Hz or MIDI)
   ↓
Compare with expected note
```

## Band-pass filter per string
**Example:**
```
Low E string → 70–120 Hz
A string     → 100–180 Hz
```

## Handling chords

detect chords by:
- Running detection per band ✔ 
- Matching expected notes ✔ 
- Accumulating hits ✔ 


## Timing logic

For a chord at time t:

`Window = [t - 50ms, t + 100ms]`

During that window, collect detected notes, then compare against expected chord notes.

**Example**

Detected:
`[G, D]`

Expected:
`[G, B, D]`

Score:
`2/3 → GOOD hit`