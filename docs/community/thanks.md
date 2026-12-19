# Thanks and prior art

This work stands on other people's. Here are some of the findings and tools
this site builds on, with credit.

- **`timmyy123`** worked out the float16 overflow in normalisation layers on
  MediaTek NPUs and published scale-by-a-power-of-two fixes with NPU builds of
  speech, image and video models. See
  [LiteRT-LM #4748](https://github.com/google-ai-edge/LiteRT-LM/issues/4748)
  and [#4930](https://github.com/google-ai-edge/LiteRT-LM/issues/4930).
- **`DenisovAV`** narrowed the empty-second-turn bug to prefill chunks that
  start after step 0, and wrote MediaTek NPU support for Flutter. See
  [LiteRT-LM #4256](https://github.com/google-ai-edge/LiteRT-LM/issues/4256).
- **`taowen`** reported that public AOT output carried too few compiler flags,
  which led to the flag support now in LiteRT 2.4.x. See
  [LiteRT #6462](https://github.com/google-ai-edge/LiteRT/issues/6462).
- **The LiteRT and LiteRT-LM maintainers at Google** for the public MediaTek
  compile path that makes any of this possible without a vendor SDK.

## Contributors

Everyone who shares a confirmed result can be listed here. [Share one](contribute.md) and be the first.
