# INT8 matmul fault in prefill (MT6989)

!!! info "Status"
    Reported upstream as [LiteRT #12804](https://github.com/google-ai-edge/LiteRT/issues/12804)
    and still open when this was written. A workaround is below.

## How it looks

On an MT6989 with a model compiled for chunked prefill:

- The first prefill chunk is fine.
- Every later chunk is wrong, so the **second turn of a conversation** returns
  an empty or ignorant reply, and a **prompt over 128 tokens ignores its end**.
- Decode over the same cache is correct.

This matches the symptom reported by others on
[LiteRT-LM #4256](https://github.com/google-ai-edge/LiteRT-LM/issues/4256).

## What is happening

In the prefill graph, one `BATCH_MATMUL` multiplies the attention
probabilities by the cached values. In the graph measured here its left input is INT8 with
zero point -128 (softmax output, scale 1/256), its right input is INT8 with
zero point 0, and the shapes are `[1,1,1024,4096] x [1,1,4096,256]`.

The NPU gets most rows of that product wrong: 928 of 1,024 rows were close to
`(p+256)·V` instead of `(p+128)·V`. The same op with 8 rows (single-token decode) or
with a 128-wide right operand is correct. Chunk 0 looks fine only because the
cache is empty.

Tested with LiteRT 2.4.0 and with nightly 2.5.0.dev20261203, device Neuron
runtime 8.2.26.

## Workaround

Rewrite that matmul before compiling so that **both inputs have zero point
0**, and add the zero-point correction as a second matmul:
`P·V = BMM(A, V) − BMM(r, V)`.

| Test | Minimum cosine against x86, chunk 1 / chunk 20 |
|---|---|
| Original graph | 0.206 / 0.211 |
| INT8 rewrite above | 0.960 / 0.945 |
| INT16 rewrite | 0.972 / 0.158 |

An INT16 version looks fine at chunk 1 but goes wrong once thousands of cache
slots are live, so don't use it.

## Check your own bundle

Unpack the `.litertlm`, list the `BATCH_MATMUL` operations in the prefill
signature, and look for an INT8 left operand with zero point -128 against a
long cache axis. If you see one, you may have the same fault.

!!! note "Scope"
    The fault was traced on a Gemma 4 E2B export. Other bundles, such as
    Google's Gemma3-1B for the MT6989, may or may not contain the same
    operation, so check as above.
