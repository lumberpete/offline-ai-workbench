# Sizing your own

How to map the design to hardware other than the reference build. The mechanics are in [`memory-model.md`](memory-model.md); the reference numbers below are anchors, measured on one machine ([`reference-build.md`](reference-build.md)). Where this page goes beyond what was measured, it says so. Whatever you choose, settle it with the model benchmark ([`../2-architecture/verification.md`](../2-architecture/verification.md)), not with an estimate.

## Start from the card

1. **Take the display off it.** Drive the monitor from another GPU (an integrated one), so the card's VRAM is all for models.
2. **Find the spill point.** On Windows, an over-full card doesn't fail; it moves memory to system RAM and slows down. The reference card started at ~16,000 of its 16,311 MiB. Measure yours: load a model with a growing context and watch its shared memory.
3. **Keep a margin below it** for whatever else draws on the card: a browser took 120–330 MiB on the reference build, which keeps ~635 MiB free below the spill point.
4. **Budget each model** from its load log: weights on the GPU, KV cache (per token × context), recurrent state, the draft model's cache, compute buffers, and the vision projector's reserve if it runs on the GPU.

## Choosing models

**Mixture-of-experts models suit a mid-sized card with plenty of RAM.** With few active parameters per token, the experts that don't fit run from RAM at a tolerable cost. On the reference build, a 26B-A4B chat model writes ~45 tokens/s and Qwen3.6 35B-A3B ~40 with the experts of 23 layers in RAM. Every layer's experts that move to RAM cost speed: Qwen3.6 with 27 layers' experts in RAM read 501 and wrote 33.6 tokens/s, against 570 and 40.2 with 23.

**Dense models fit whole or not at all.** The quantisation then trades fidelity against context. Qwen3.8-27B in UD-IQ4_XS (14.35 GB) leaves room for 49,152 tokens of context on a 16 GB card; in UD-IQ3_XXS (10.93 GB), for 131,072. A third-party measurement gave IQ4_XS a KL divergence of 0.019. Run dense models with every layer on the GPU and the fit off, so a context that is too large shows as memory moved. A context past VRAM still runs, from shared memory and slower, which can suit long jobs where a slow result is acceptable.

**Speculative decoding** with a model's MTP head made Qwen3.6 ~17% faster; its draft needs its own cache and compute buffers, which is VRAM the main model doesn't get.

**Vision for chat.** Gemma 4's images are capped at 512 of its 1,120 image tokens when the micro-batch (`-ub`) is 512, because it needs non-causal attention over the whole image; llama.cpp warns about it in the load log.

## Context for the coding agent

The coding agent needs context more than chat does, and its read budget is derived from it ([`../3-capabilities/coding-agent.md`](../3-capabilities/coding-agent.md)):

- The agent's own prompt is about 7,000 tokens before any project content: 4% of 192k, more than a fifth of 32k.
- The read budget is a third of the context unless the profile sets one for the model: 65,536 tokens at 192k, 10,922 at 32k. The reference coder runs at 262k with its budget pinned at 65,536: the extra context holds reasoning and tool output rather than more reads, and the budget stays the same across a switch of the coder.
- At 32k, the prompt (~7–12k), an inventory of a mid-sized scope (~7k) and the budget leave ~3–7k for answers and edits, so only small scopes fit.
- **The cache type is the cheapest lever.** A q8_0 KV cache halves its size: at 64k it cost nothing in speed. At 192k with q8_0 Qwen3.6 read 11% slower and wrote 19% slower than at 64k with f16; at 192k with f16, 25% and 30%.

## Less VRAM

Not measured. What follows from the memory model:

- More experts in RAM, so slower reading and writing; or a smaller model. Keep one large model at a time.
- A shorter context for the coder means a smaller read budget, so smaller scopes per session.
- Video: LTX-2.5's transformer alone is 17.44 GiB, and on 16 GB ComfyUI already spilled 5.6–7.8 GB into shared memory. On a smaller card it spills more; whether that stays usable is untested.

## More VRAM

Not measured either:

- Fewer experts in RAM, so faster; or longer contexts.
- Two large models resident at once (chat and coder) only with the spill point measured and a margin left: that departs from the rule of one large model at a time, so record it as a decision.

## No discrete GPU

The reference build's undocked state is this case: an integrated GPU through llama.cpp's Vulkan build, models in its shared memory. Chat ran at ~13 tokens/s and Qwen3.6, the coder there, wrote 17–23, reading prompts at about the same speed, so each compaction costs minutes. Good enough for chat and for coding jobs on small scopes that nobody watches; not for video.

## System RAM

64 GB held Qwen3.6's RAM-held experts (its pinned buffers were 10.4–12.5 GB) or the Basalt candidate's full pinned copy of its experts, the video models' spill, the operating system, the services and a useful file cache. Less was not tried. With less, expect to give up concurrent pipelines first, then context.

## GPU generation and drivers

- **RTX 50-series (Blackwell) needs CUDA 12.8 or newer.** On the reference build: PyTorch's CUDA 13.2 build for the Python modules, and llama.cpp's Windows CUDA 13.5 build, since its other Windows CUDA build (12.4) predates Blackwell. The driver supported CUDA up to 13.4 and ran the 13.5 build through CUDA's minor-version compatibility.
- **NVFP4** (LTX-2.5's transformer) suits Blackwell. On an older card, check which builds of the model it runs.
- **A dock or external GPU** may have a power budget below the card's default: see [`reference-build.md`](reference-build.md), "Lessons from this hardware".

## Disk

- **A file system with real permissions** (NTFS on Windows, not FAT or exFAT): the confinement depends on it.
- **An internal drive.** A USB enclosure that drops out takes the workbench with it.
- **Sizes on the reference build:** English Wikipedia with pictures 127.4 GB; the chat model 17.0 GB plus a 1.2 GB projector; Qwen3.6 22.8 GB plus 0.9 GB; Inkling 2 Mini 15.7 GB; Qwen4-35B-A3B 32.0 GB with its n-gram table, its Basalt pack 34.4 GB; LTX-2.5 37.19 GB; the workbench in all ~284 GB plus the coder candidates.
- **Keep the package cache on the same volume as the environments.** uv hardlinks packages from its cache there, so environments sharing PyTorch store it once (its 507 MB CUDA library existed once, linked into four environments).
