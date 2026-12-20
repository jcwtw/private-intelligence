# Private Intelligence

**AI that runs on your own device. Everything about running AI on pocket-sized NPUs.**

When a model runs on the device in your hand, what you say to it stays with
you, and it works with no connection at all. Neural processing units (NPUs)
make that practical: fast, frugal with the battery, and already in most new
phones and many small boards.

This site is about making it work, and making it work well. Each result says
how it was measured, so you can reproduce it or tell me where yours differs.

I'm [jcwtw](https://github.com/jcwtw), an AI enthusiast and a fan of what
MediaTek has built. MediaTek NPUs are where the first measured results are, and
the ideas apply well beyond them.

## What it covers

<div class="grid cards" markdown>

- **Models**

    Language models first, then speech, vision, image and video: what fits in
    a pocket, what runs well and what to expect.

- **Making models fit**

    Quantisation, sharding, cache sizes, compilers and the numerics that go
    wrong on the way.

- **Speed, battery and heat**

    Tokens per second, time to first token, memory, power and thermals, measured
    on real devices.

- **Apps that keep your data private**

    Assistants and tools that work in airplane mode, and how to build them.

</div>

## Start here

<div class="grid cards" markdown>

- **[Performance benchmarks](benchmarks.md)**

    Measured speeds by chip and model, with the conditions for each.

- **[Compile flags that work](recipes/aot-flags.md)**

    The settings behind each result, with the gain from each flag.

- **[Findings](findings/index.md)**

    Faults and quirks met on the way, how to spot them and how to get around them.

- **[Work with us](work-with-us.md)**

    Need a model on your device's NPU? We build it and measure it.

- **[Join in](community/index.md)**

    Share a result from your own device, answer an open question, or ask one.

</div>
