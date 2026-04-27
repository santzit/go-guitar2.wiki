

## Estrutura Sugerida no Mixer do Godot(Rustortion):
- Input (Microfone/Guitarra)
  - ➡️ AudioEffectGate: Para limpar o chiado inicial.
  - ➡️ AudioEffectCapture: Para você medir o volume e calibrar a interface.
  - ➡️ AudioEffectRustortion (Seu efeito GDExtension): Onde o som é modelado.
  - ➡️ AudioEffectLimiter: Para evitar picos de volume na saída final.

## Como medir o volume no GDScript (Exemplo rápido):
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