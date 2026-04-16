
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
(Optional) band-pass filter (Q library)
   ↓
hz_audio_to_midi
   ↓
Get detected pitch (Hz or MIDI)
   ↓
Compare with expected note
```

