# MDLA behaviours that bite

Short notes on things that cost time. Each one says where it was observed.

## MDLA computes float graphs in float16

The largest finite float16 value is 65,504. A normalisation layer whose sum of
squares exceeds that overflows and gives infinities or NaNs. This was
worked out by others on image, video and speech models; see
[Thanks and prior art](../community/thanks.md). The fix that does not need
retraining is to scale the layer's input by a power of two before the norm,
which is exact because normalisation does not depend on scale.

The public compiler plugin applies a float32-to-float16 relaxation by default.

## The `mt8189` profile targets an EDPA the chip lacks

On the MT8189 board, the compile profile includes an EDPA target, and the
chip has no EDPA (`edpa_test64` finds none; EDMA 3.6 works). Compile with
`--disable-edpa` via `--mediatek_aot_compilation_options`.

## Each compiled file is limited to 2 GiB

A large model forces one signature (prefill, decode, verify) per file, and a
model such as Gemma 4 12B ends up in several shards of about 1 to 1.5 GB.
Plan the export around that from the start.

## The cost of verifying draft tokens differs by chip

For multi-token prediction, a four-row verify step costs about 1.1 times a
single-token decode on the MT6989, but about 1.9 times on the MT8189 with a
five-layer cut of E2B. That decides whether drafting pays off on a given chip,
so measure it early. The cut over-weights the output head, so the full model's
ratio is not known yet.
