**English** | [日本語](2026-cale-specialists.ja.md)

# How Cale selects different specialists at the same model size

## Overview

[ParkingSoman’s Cale](https://github.com/ParkingSoman/Cale_Experimentation) explores extracting smaller models from Qwen4-35B-A3B without further gradient training. The [early 3B checkpoint](2026-cale-3b-core.md), a 5.90B reasoning model and 5.97B specialists with a shared backbone are distinct prototypes.

### What changes at a fixed size?

The [specialist comparison](https://github.com/ParkingSoman/Cale_Experimentation/tree/a2c0a5f1e4fbc1ad5eaf836d8ae57fe6aa14ee4d/prototypes/smorgasbord-6b-specialists) fixes the 1.94B backbone and general refit data. One to sixteen execution traces rank which 12.5% of routed neurons to keep.

With one math trace, the specialist passed 16 of 24 math tasks versus five for the same-size baseline and 23 for the 35B parent. A specialist built from 16 regex/SQL traces raised passes on that suite from eight to 17 of 24 but passed zero math tasks. Strict scoring requires a clean end of sequence and a closed reasoning tag. The math specialist had 20 raw successes but only 16 strict passes.

The roughly 4.8 GB download covers one specialist. The first installation also needs a shared 2.58 GB backbone and a 12.80 GB embedding table on SSD.

## Six practical steps

1. Choose target tasks and other capabilities to preserve.
2. Check for overlap between selection traces and evaluation items.
3. Include the parent and a same-size baseline.
4. Report raw successes and cleanly terminated successes separately.
5. Measure shared storage and incremental weights separately.
6. Include switching time in latency measurements.

## Sources and scope

Added 2026-12-28 JST. Reviewed the [pinned prototypes](https://github.com/ParkingSoman/Cale_Experimentation/tree/a2c0a5f1e4fbc1ad5eaf836d8ae57fe6aa14ee4d/prototypes) and their READMEs. Figures are author-reported. I did not repeat the overlap audit or evaluate a separate task set.

[Topic index](README.md)
