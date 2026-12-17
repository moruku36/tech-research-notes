**English** | [日本語](2026-linux-program-loading.ja.md)

# Faster Program Loading on Linux and the scope of its startup benchmark

## Overview

Rui Ueyama and Takahiro Shinagawa’s December 15, 2026 preprint changes how the build-time linker, the dynamic loader and the Linux kernel share startup work. On Fedora 45, the authors report that twelve programs with substantial shared-library dependencies reached `main` 2.7–11× faster. FFmpeg went from 104 ms to 20 ms. The prototype retains address-space layout randomization (ASLR) and eager symbol binding. [arXiv v1](https://arxiv.org/html/2612.23814v1)

## Six practical points

1. Break startup down into library mapping, symbol resolution, relocation and initializers. Symbol resolution took the largest share in nine of the twelve baseline programs. Relocation took the largest share in Clang, rustc and Wireshark. Measure the stages before choosing what to optimize.
2. A two-level namespace lets the build-time linker record the library expected to provide each import. That shortens searches at load time and changes which definitions take precedence. The prototype makes interposition explicit through mechanisms such as `LD_PRELOAD` or `-z interpose`. The evaluation needed the latter for TBB’s allocator. Test allocator overrides, plug-ins and other dependencies on symbol binding. [glibc guidance](https://www.sourceware.org/glibc/manual/latest/html_node/Dynamic-Linker-Hardening.html)
3. Page-in linking uses relocation metadata that lets the patched kernel apply fixups on first page access. Table 5 reports 26–76% less memory attributed to the program at exit after it returns immediately from `main`, comparing private dirty pages and including the prototype’s kernel metadata in its total. Measure first real work and steady-state memory separately.
4. Parallel mapping and symbol resolution benefit different dependency profiles. The one-feature-at-a-time ablation found little mapping benefit for Clang, rustc and Node.js, each with roughly a dozen libraries. FFmpeg and mpv, each with over 300, benefited much more. Test on the CPU allocation the service will actually have.
5. Measure application readiness or job completion alongside time to `main`. The paper’s eleven short jobs showed 2–60% lower end-to-end elapsed time. Small tools with few libraries such as bash, git and gcc took an extra 12–21 µs to load in the authors’ tests. [arXiv v1, §5 and Table 4](https://arxiv.org/html/2612.23814v1)
6. Separate file compatibility from deployment requirements. The paper reports that the rebuilt ELF files ran with Fedora’s unmodified loader. The measured acceleration uses a coordinated kernel, glibc loader and mold prototype, and the authors evaluated only x86-64. Check the target toolchain and distro before drawing deployment conclusions.

## Sources and verification scope

- Read the [arXiv record](https://arxiv.org/abs/2612.23814) and [v1 full text](https://arxiv.org/html/2612.23814v1) on December 17, 2026 JST. Checked the startup decomposition and design in §§2–4, the benchmark and ablations in §5, and the compatibility discussion in §7.
- Both benchmark setups used the authors’ patched Linux 7.2.11 kernel. The prototype modified the glibc 2.44 loader and mold 3.0.0. The baseline used the same source packages and compiler options, and the same linker. Its builds omitted the experimental link options and startup files and ran with Fedora’s stock glibc. The startup comparison used eight physical cores on a Threadripper 7980X with boost disabled, medians of 200 runs and exclusion of the first run after each page-cache clear.
- The benchmarks were not independently reproduced. Cold-cache behavior, readiness under concurrent starts, sustained memory use and distribution-wide compatibility remain unverified here.

The authors’ [companion preprint on decoupling the Unix dynamic linker from libc](https://arxiv.org/abs/2612.23815) examines how to make custom loaders easier to deploy. The [PlanetScale Go and Rust note](2026-planetscale-go-vs-rust.md) covers separating build-time and runtime measurements.

[Theme index](README.md)
