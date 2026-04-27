## Q

The conversion was a leftover from the first design — AudioEffectCapture gives PackedVector2Array (f32), which was being encoded to i16 bytes in GDScript, passed through Rust, then decoded back to f32 in C++. That round-trip is unnecessary and lossy.

Fixed in faf737e. The pipeline is now direct f32 all the way:

   - AudioEffectCapture.get_buffer() → PackedVector2Array (Godot f32 stereo)
   - GDScript extracts L channel into a PackedFloat32Array (noise gate applied)
   - RtEngine.push_input_f32(f32_buf) — Rust receives the array and passes the raw pointer straight to C++
   - q_dsp_push_input_f32() — C++ writes directly into in_rb with no conversion
   - C++ DSP thread reads in_rb, applies dc_block + lowpass (cycfi/q)

Rust is still the GDExtension layer that bridges GDScript calls to C++ — GDScript has no native way to call a C/C++ function directly, so some intermediary is required. But Rust now does zero data transformation: it just forwards the pointer.

Link: https://github.com/santzit/go-guitar2/pull/56#issuecomment-4314957967

## Rustortion
### Estrutura Sugerida no Mixer do Godot(Rustortion):
- Input (Microfone/Guitarra)
  - ➡️ AudioEffectGate: Para limpar o chiado inicial.
  - ➡️ AudioEffectCapture: Para você medir o volume e calibrar a interface.
  - ➡️ AudioEffectRustortion (Seu efeito GDExtension): Onde o som é modelado.
  - ➡️ AudioEffectLimiter: Para evitar picos de volume na saída final.

### Como medir o volume no GDScript (Exemplo rápido):
Se você usar o AudioEffectCapture, pode fazer algo assim:

```
var capture = AudioServer.get_bus_effect_instance(bus_index, effect_index)
var buffer = capture.get_buffer(capture.get_frames_available())
if buffer.size() > 0:
    var max_amplitude = 0.0
    for sample in buffer:
        max_amplitude = max(max_amplitude, abs(sample.x)) # Pega o pico
    # Use max_amplitude para atualizar sua barra de volume (VU Meter)

```