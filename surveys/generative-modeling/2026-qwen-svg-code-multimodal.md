**English** | [日本語](2026-qwen-svg-code-multimodal.ja.md)

# Qwen-SVG: editable multimodal scenes and what was released

## Overview

- The Qwen-Image Team proposes code as a common output for images, motion, text, and sound. CodeImage uses paths, gradients, and object groups. CodeVideo describes timed motion with transforms or keyframes. CodeLanguage can retain text as characters or turn it into drawn letterforms.
- CodeAudio encodes overlapping windows as quantized cosine coefficients in an MDCT-based representation, with gain and noise-band data. Custom elements and a JavaScript decoder synthesize a waveform in the browser. This is not native SVG audio playback, and editing a coefficient is not the same as editing a word in a subtitle. A single demo file combines visual elements, animation, subtitles, and encoded audio.
- The technical report shows examples for nine tasks, including image-to-vector conversion and image-conditioned audiovisual generation. The results are qualitative, with no comparative benchmark scores. The checked GitHub revision contains two READMEs and the report, with links to samples, but no model weights, inference implementation, or license file in that revision.

## Six practical points

- Use editable code-based output where object-level changes or timing control matter. Test separately for photorealistic detail and complex motion.
- Inspect source groups and layers before calling a result editable, and check whether text remains text or was converted to outlines.
- Treat the audio decoder as a runtime dependency. Check playback, fonts, and timing in the intended browser or export path.
- Test edits to one track at a time, such as subtitle wording or animation timing, and check for unintended changes in the others.
- Compare on the same prompts and references. Measure render failures, editing time, visual quality, speech intelligibility, and audiovisual synchronization before choosing a tool.
- Separate inspecting or replaying provided assets from generating new ones. Verify weight, inference, and license availability before planning deployment.

## Sources and verification scope

- Qwen-Image Team, *Qwen-SVG: Unified Vision-Language-Audio Generation via Pure Code Representation*, December 2026. [Technical report](https://github.com/QwenLM/Qwen-SVG/blob/1ea5ea7f398d319db6cc0fb7b5c27039849f77bf/Qwen-SVG-tech-report.pdf), [pinned README](https://github.com/QwenLM/Qwen-SVG/blob/1ea5ea7f398d319db6cc0fb7b5c27039849f77bf/README.md), and [project repository](https://github.com/QwenLM/Qwen-SVG).
- Reviewed on 2026-12-11 JST. Read the report’s representation and examples (§§3–5), checked the repository tree at `1ea5ea7`, and inspected the linked tea-scene SVG as text. It contains paths, text, CSS keyframes, audio coefficients, and a script using Web Audio. Did not render the file, listen to the audio, or run model inference.

## What the evidence supports

The demos establish a concrete, inspectable representation for combining media, not measured improvements in fidelity or editing effort. The examples do not show how often the model generates valid files on unseen inputs, or how well the approach scales to long or photorealistic scenes.
