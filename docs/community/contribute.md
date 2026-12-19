# Share a result

A result report is the most useful thing you can send. It can be a success, a
partial success, or a failure with a clear symptom.

[Open a result report](https://github.com/jcwtw/private-intelligence/issues/new?template=result-report.yml){ .md-button .md-button--primary }

## What to include

| Item | Example |
|---|---|
| Chip | MT6991 (Dimensity 9400) |
| Device and Android version | any phone or board; Android 16 |
| Toolchain and versions | `ai-edge-litert` 2.4.0, LiteRT-LM 0.20.2 |
| Device NPU runtime version, if you know it | Neuron 8.2.26 |
| Model | Gemma 4 E2B, 4-bit |
| Compile flags | the full list |
| Outcome | works, wrong output, crash, fell back to CPU |
| Speed | prompt length, tokens out, prefill and decode tok/s |
| Anything odd | log lines, error text |

## Please do not include

- Files or text from a vendor SDK that is under NDA.
- Model weights you don't have the right to share.
- Personal data: serial numbers, account names, location.

## What happens next

Reports are checked where possible and then added to the
[benchmarks](../benchmarks.md), with your name or handle if you wish and a link back to
your report. The site is run by a volunteer, so replies are best effort.
