# Compile flags that work

Settings for compiling a model ahead of time for a MediaTek NPU with Google's
public LiteRT 2.4.x packages. Measured on an MT6989 with Gemma 4 E2B,
20-token prompt, 64 tokens out.

| Flags | Prefill (tok/s) | Decode (tok/s) | Note |
|---|---|---|---|
| Wrapper defaults | 163 | 16.8 | Output head (4 ops) runs on the CPU |
| `--mediatek_enable_l1_cache_optimizations=true`<br>`--mediatek_performance_mode_type=turbo_boost`<br>`--mediatek_optimization_hint=low_latency` | 234 | 22.6 | |
| The three above plus `--mediatek_enable_gemma_compiler_optimizations=true` | 348 | 22.0 | The whole decode, head included, is one NPU call |

The three tuning flags give the decode gain. The Gemma setting adds prefill
speed and moves the output head onto the NPU.

## Things that did not help

- **Two NPU cores** (`--num-mdla 2`): no gain on this model.
- Two further variants tried (a pair of per-stage Gemma bundles, and input and
  output suppression) failed on the device. They are listed so you can skip them.

## MT8189 (Genio 720 board)

The `mt8189` compiler target adds an EDPA target that this NPU does not have,
so the compile needs `--disable-edpa`, passed through
`--mediatek_aot_compilation_options`. The architecture string that worked was
`--arch=mdla5.3,edma3.6 --num-mdla=1`. Details are on
[MDLA behaviours that bite](../findings/mdla-behaviours.md).
