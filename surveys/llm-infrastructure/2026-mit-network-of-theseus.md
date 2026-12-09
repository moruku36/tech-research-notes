**English** | [日本語](2026-mit-network-of-theseus.ja.md)

# Network of Theseus: architecture conversion and the limits of the efficiency evidence

## Overview

- Network of Theseus (NoT) replaces layers or blocks of a guide network in stages. It trains the replacements to match intermediate representations using measures such as centered kernel alignment (CKA), then trains the resulting target on the task. The guide architecture need not be used at inference.
- In Table 1, ResNet-18 → MLP with CKA scored 62.12% ImageNet top-1 accuracy, versus 40.01% for the target trained directly under the paper’s compute-matched setup and 69.66% for the original guide (five seeds for the target runs). That example explains the reported “about 22%” as **22.11 percentage points over the target baseline**, not a general accuracy increase or parity with the guide.
- Appendix J times one forward pass on one image, averaged over ten runs per GPU. DINOv2 → Patch-MLP reduced mean latency from 0.69 to 0.61 ms on H100 and from 1.03 to 0.87 ms on RTX 3090. It is a guide-versus-target comparison, not an equal-accuracy comparison. The paper does not report peak inference memory or device-level power or energy measurements.

## Six practical points

- Choose a target architecture for a specific device and workload. Separate the task-quality threshold from the resource budget.
- Compare the same target trained directly, with distillation, and with staged alignment. Keep the guide’s score as a reference rather than as the only baseline.
- Report accuracy and perplexity separately, with task, sequence length, and variation across training runs.
- Compare trained and randomly initialized guides. Both variants still train the target, and a random guide does not help every setting.
- Measure latency, peak memory, and energy per inference on the intended hardware at representative batch or sequence sizes.
- Account for guide preparation, alignment, per-stage tuning, and final task training before claiming end-to-end savings.

## Sources and verification scope

- Vighnesh Subramaniam, Colin Conwell, Boris Katz, Andrei Barbu, and Brian Cheung. *Network of Theseus (Like the ship)*, [arXiv:2512.04198 v2](https://arxiv.org/html/2512.04198v2), revised 2026-11-25, NeurIPS 2026.
- Compared [Adam Zewe’s MIT News article, 2026-12-09](https://news.mit.edu/2026/designing-deep-learning-models-require-less-memory-power-when-deployed-1209) with the paper’s method, Tables 1–3, and Appendix J on 2026-12-09 JST. The [authors’ linked repository](https://github.com/vsubramaniam851/net-convert) contained only a README at the time. No models were trained or profiled for this note.

## What the evidence supports

The evidence is for improving how an alternative architecture trains and for a narrow GPU latency result. The GPT-2 → RNN language experiment uses 128-token sequences on Wikitext-103, not a modern long-context assistant. An untrained guide sometimes helps, but this does not eliminate alignment or task training. The paper also notes that progressive conversion can be expensive in memory and runtime. Edge-device deployment, including the ingestible-monitor example in the article, is proposed, not demonstrated.
