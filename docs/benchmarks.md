# Performance benchmarks

Measured speeds for real models on real devices, grouped by chip and then by
model. Speeds are in tokens per second (tok/s). All figures are the author's
own, and the conditions are given so you can reproduce them. The settings
behind the numbers are on [Compile flags that work](recipes/aot-flags.md).

Unless noted, models are 4-bit, compiled ahead of time with the public LiteRT
2.4.0 packages and run through LiteRT-LM, with no vendor SDK. Where Google
publishes no ready-made bundle for a model on a chip, the build is compiled
from Google's checkpoint.

## MT6989 (Dimensity 9300+)

### Gemma 4 E4B

| Backend | Prefill | Decode | Conditions |
|---|---|---|---|
| NPU, three shards, 16,384-token cache | 187 | 9.6 | Google's E4B QAT checkpoint. Smoke prompts and a 1,902-token prompt.<br><small>2026-12-10</small> |
| NPU with multi-token prediction | | 20.5 | 2.1 times plain decode, with the output quality check passed.<br><small>2026-12-10</small> |

Checking four draft tokens at once costs 1.095 times a single-token decode, so
multi-token prediction pays off well on this chip.

### Gemma 4 E2B

| Backend | Prefill | Decode | First token | Conditions |
|---|---|---|---|---|
| NPU, with the [matmul fix](findings/int8-matmul-prefill-fault.md) | 1,613 | 21.7 | 1.7 s | 40 labelled turns with long prompts; median turn 4.78 s.<br><small>2026-12-06</small> |
| NPU, all four flag groups | 348 | 22.0 | | 20-token prompt, 64 tokens out.<br><small>2026-11-25</small> |
| NPU, three tuning flags | 234 | 22.6 | | Same prompt.<br><small>2026-11-25</small> |
| NPU, wrapper defaults | 163 | 16.8 | | Same prompt; the output head runs on the CPU.<br><small>2026-11-25</small> |

## MT8189 (Genio 720 board)

### Gemma 4 E2B

| Backend | Prefill | Decode | First token | Conditions |
|---|---|---|---|---|
| NPU (MDLA 5.3) | 71 | 12.4 | 0.43 s | 25-token prompt, 256 tokens out, warm runs. Engine start 3.4 to 5.2 s.<br><small>2026-12-17</small> |
| CPU | 15 to 22 | 10.1 to 11.1 | 1.2 to 1.8 s | Same prompt. Google's bundle, 3 warm runs. Engine start 11 to 13 s.<br><small>2026-12-17</small> |
| GPU | 29 to 37 | 6.4 to 6.6 | 0.84 to 1.0 s | Same prompt and bundle. Engine start 11 to 13 s.<br><small>2026-12-17</small> |

On this board the NPU decodes fastest of the three backends.

Multi-token prediction timing, on a five-layer cut of the model: checking four
draft tokens costs 1.92 times a single-token decode (40.5 ms against 20.8 to
21.4 ms), and eight rows take 75.8 to 79.5 ms. The draft model runs in 7.6 ms a
step on the CPU. The cut over-weights the output head, so the full model's
ratio is not known yet.<br><small>2026-12-17</small>

## Reading these numbers

- **Prefill** is how fast the model reads your prompt. **Decode** is how fast
  it writes the reply. **First token** is the wait before the reply starts.
- Speeds depend on prompt length, cache size, compile flags and the device's
  state. Compare rows only when the conditions match.
- Small dates show when a result was recorded. Later toolchain versions may
  change the numbers.

## Add yours

Measured something on a MediaTek NPU or any other? [Share a result](community/contribute.md)
and it can be added here, with your name if you wish. A date is welcome but not
required.
