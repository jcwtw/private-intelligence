# Performance benchmarks

Measured speeds for real models on real devices, grouped by chip and then by
model. Speeds are in tokens per second (tok/s). All figures are the author's
own, each with its main conditions. The settings behind the numbers are on
[Compile flags that work](recipes/aot-flags.md).

Unless noted, models are 4-bit, compiled ahead of time with the public LiteRT
2.4.0 packages and run through LiteRT-LM, with no vendor SDK. Where Google
publishes no ready-made bundle for a model on a chip, the build is compiled
from Google's checkpoint.

## MT6989 (Dimensity 9300+)

### NVIDIA Nemotron Labs Dory 2.0 4B { #dory-2-0-4b }

**Why it matters.** A 4-billion-parameter model that NVIDIA reports at 93.4 on AIME 2026 with 4
loops, where Google's card gives Gemma 4 12B 77.5. Its looped design is not the usual shape for a
phone NPU, and here the whole model runs on one, loops included, with contexts of 16,384 tokens
and more.

The model can run its middle block 1 to 4 times per request ("loops"). This build is ours: 8-bit,
text, with no retraining. It does not follow the defaults stated at the top of this page. Each cell
gives 1 / 2 / 4 loops.

| Context | Prefill | Decode |
|---|---|---|
| 16,384 tokens | 106 / 62 / 37 | 8.1 / 4.0 / 2.4 |
| 4,096 tokens | | 10.9 / 6.0 / 3.8 |

On a 16 GB phone, with 7.3 to 8.6 GB of memory taken once loaded. Decode uses lookup drafts.

97.3 to 98.9% of next tokens match the full-precision model over a 16,000-token text. A 32,768-token
context runs too and recalls 79 of 80 planted facts, the same as the full-precision model.

Against the CPU: on a cool phone 4 CPU threads read at 36.6 / 25.4 / 15.4 and write at
10.7 / 7.9 / 4.9 without drafts, so the NPU reads 2.4 to 2.9 times as fast and writes at 0.75 to 1.0
times the speed. The CPU throttles: over 10 minutes of generation its decode falls by 24 to 30% as
the context grows and the phone warms. The NPU's reading speed did not change over runs of up to
7 minutes.

### Gemma 4 12B { #gemma-4-12b }

**Why it matters.** Google presents the 12B as a model for laptops with a 16 GB GPU and publishes
no build of it for a phone NPU. Here it runs on a 16 GB phone's NPU with no retraining, at contexts
up to 32,768 tokens, and agrees with Google's model on 97.0% of tokens.

This build is ours and takes text. It does not follow the defaults stated at the top of this page.

| Context | Prefill | Decode | With multi-token prediction | Memory left free |
|---|---|---|---|---|
| 4,096 tokens | 103 | 2.9 | 12.6 | 3.3 to 3.5 GB |
| 8,192 tokens | 86 | 2.5 | 11.3 | 3.4 GB |
| 32,768 tokens | 54 | 1.7 | 7.8 | 2.4 GB |

On a 16 GB phone. Multi-token prediction is measured on translation replies; less predictable text
gains less.

The agreement is with Google's QAT model as shipped, and it holds at all three context sizes.
Caching a repeated prompt prefix cut a turn from 49.9 s to 18.2 s, with identical replies.

### Gemma 4 E4B { #gemma-4-e4b }

**Why it matters.** Google's benchmark page lists E4B on CPU and GPU only. On this NPU it runs with
a 16,384-token cache, and multi-token prediction lifts decode 2.1 times, to 20.5 tok/s, with the
output quality check passed.

| Mode | Prefill | Decode | With multi-token prediction |
|---|---|---|---|
| NPU, 16,384-token cache | 187 | 9.6 | 20.5 |

Built from Google's E4B QAT checkpoint.

### Gemma 4 E2B { #gemma-4-e2b }

**Why it matters.** On this chip a build with chunked prefill can get any prompt over 128 tokens,
or any second turn, wrong ([the matmul fault](findings/int8-matmul-prefill-fault.md)). This build
has the fix: long multi-turn prompts come out right and are read at 1,613 tok/s.

| Mode | Prefill | Decode | First token |
|---|---|---|---|
| NPU | 1,613 | 21.7 | 1.7 s |

Measured on long prompts. The gain from each compile flag is on
[Compile flags that work](recipes/aot-flags.md).

## MT8189 (Genio 720 board)

### Gemma 4 E2B { #mt8189-gemma-4-e2b }

**Why it matters.** The Genio 720 is a chip for boards and edge devices, not a phone flagship, and
its NPU still gives the quickest replies of the three backends: first token in 0.43 s against 1.2 to
1.8 s on the CPU, and prefill 3 to 5 times the CPU's.

| Mode | Prefill | Decode | First token |
|---|---|---|---|
| NPU (MDLA 5.3) | 71 | 12.4 | 0.43 s |

25-token prompt, 256 tokens out. The NPU also decodes fastest: the CPU decodes at 10.1 to 11.1
and the GPU at 6.4 to 6.6 on the same prompt.

## Reading these numbers

- **Prefill** is how fast the model reads your prompt. **Decode** is how fast
  it writes the reply. **First token** is the wait before the reply starts.
- Speeds depend on prompt length, cache size, compile flags and the device's
  state. Compare rows only when the conditions match.
- Later toolchain versions may change the numbers.

## Need a model on your device?

We bring models to phone and edge NPUs where no ready-made build exists.
[Work with us](work-with-us.md).

## Add yours

Measured something on a MediaTek NPU or any other? [Share a result](community/contribute.md)
and it can be added here, with your name if you wish.
