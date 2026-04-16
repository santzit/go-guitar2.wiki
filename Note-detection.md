
## Arquitecture

Audio input
   ↓
1. Preprocessing (Q / filters)
   ↓
2. Spectral analysis (FFT)
   ↓
3. Note activation scoring
   ↓
Game logic (matching expected notes)

## Preprocessing layer (use cycfi/q)
This layer is NOT for pitch detection.

Use it for:

✅ What Q is good at here:
noise filtering
envelope tracking (attack detection)
smoothing signal
stability detection
Why it matters:

Guitar signals are messy:

pick attack spikes
harmonic distortion
pickup noise

👉 Q gives you a cleaner signal for FFT

## FFT spectral layer (core of your system)
This is where note detection happens.

Step 1 — frame audio
1024 samples (good starting point)
overlap: 75% (important for responsiveness)
Step 2 — windowing
Hann window
Step 3 — FFT

You get:

frequency bins → energy values
Step 4 — map bins → frequency

Each bin =:

f = bin_index * sample_rate / FFT_size
Step 5 — convert to note grid

Instead of trusting peaks alone, you do:

For each musical note:
E2, A2, D3, G3, B3, E4

Compute:

energy(note) = sum of nearby FFT bins

So you are NOT detecting peaks first.

You are doing:

“energy at known guitar note frequencies”

This is MUCH more stable.

## Note activation scoring (most important step)

This is your real “detector”.

For each expected note:

** Step A  — define frequency band **

Example E2:
- 82 Hz ± tolerance window (±20–40 cents)

** Step B — sum energy **
```
E2_energy = Σ FFT_bins around 82 Hz
```

** Step C — normalize **
```
activation = energy / local_noise_floor
```

** Step D — smoothing **

Apply temporal smoothing:

- exponential moving average (EMA)

** Final output: **
```
E2: 0.85
B2: 0.70
G#3: 0.20
```

👉 This is your “which notes are currently present” signal.