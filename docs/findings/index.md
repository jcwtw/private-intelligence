# Findings

Faults and quirks met while getting models onto MediaTek NPUs. Each page
says how to recognise the problem, what is happening, and what worked.

- [INT8 matmul fault in prefill](int8-matmul-prefill-fault.md): why the second
  turn of a conversation, or any prompt over 128 tokens, can come out wrong on
  the MT6989.
- [MDLA behaviours that bite](mdla-behaviours.md): float16 overflow, the EDPA
  target, and the 2 GiB limit per compiled file.

Seen something similar on your chip? [Share it](../community/contribute.md).
