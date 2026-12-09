# Memory model

The reference build has one 16 GB GPU, 64 GB of system RAM and an integrated GPU, and models that together need several times the card. This document is how that memory is shared, what goes wrong when it isn't, and the rules the design follows as a result. The numbers are the reference build's ([`reference-build.md`](reference-build.md)); the mechanics apply to any card.

## What a model server holds

A llama.cpp server's memory is more than its weights. Read each part from the server's own load log at high verbosity (`-lv 4` prints the fit plan, the KV cache and every buffer); estimates are not good enough. For a dense 27B model, the estimate before measuring said 16–32k tokens of context would fit; the measured answer was 49k, because the token embedding stays in host memory and the compute buffer was smaller than assumed.

| Part | Grows with | Reference figures |
| --- | --- | --- |
| Weights | The quantisation | On the GPU, in RAM, or split |
| KV cache | Context length × cache type | Hybrid models keep it only in their attention layers: Qwen3.6 20 KiB per token at f16 in 10 of its 40 layers; Qwen3.8-27B 34 KiB per token at q8_0 in 16 of its 64 |
| Recurrent state | Fixed | Qwen3.6 251 MiB, Qwen3.8-27B (dense) 150 MiB |
| Draft model's cache (speculative decoding) | Context length | Qwen3.6's MTP draft: 2 KiB per token in 1 layer. It ignores the main cache's type flags (`-ctk`/`-ctv`) and takes its own (`-ctkd`/`-ctvd`), but for Qwen4-35B-A3B's draft at q8_0 the compute buffer grew by more than the caches shrank, so they stay f16 |
| Compute buffers | Context and batch size | Qwen3.8-27B: 340 MiB at 48k, 740 MiB at 128k |
| Vision projector | Fixed, plus a worst-case reserve (below) | Qwen3.6's estimate: 1,130.63 MiB |
| Pinned host buffers | What sits in RAM | Qwen3.6's RAM-held experts: 10.4–12.5 GB |

## Mixture-of-experts models and RAM

A mixture-of-experts model uses only a few experts per token, so experts that don't fit on the card can run from system RAM at a cost that is tolerable. llama.cpp's automatic fit puts as much as fits in VRAM and leaves the rest of the experts in RAM. Qwen3.6 at 192k keeps the experts of 23 of its layers in RAM, about 10.5 GB.

- One layer's experts are about 474 MiB, so every ~474 MiB of extra cache moves one more layer's experts to RAM.
- Each layer moved costs speed. With 27 layers' experts in RAM Qwen3.6 read 501 and wrote 33.6 tokens/s; with 23, it read 570 and wrote 40.2.
- **More context costs more than its cache.** The compute buffers grow with the context too, and the fit takes the whole cost from the weights on the GPU: more experts move to RAM, while the card's total and the shared memory stay level. So the cost of a longer context shows only as speed, and only a benchmark at each context shows it.
- **A smaller micro-batch trades reading for writing.** Halving `-ub` roughly halves the compute buffers, which the fit gives back to the weights, so writing gets a little faster while prompt reading gets much slower. Whether it pays depends on how much a job writes per new prompt token (its time is the new prompt tokens over the reading speed plus the output over the writing speed), which differs from job to job; read it from the agent's report of real jobs ([`../3-capabilities/coding-agent.md`](../3-capabilities/coding-agent.md), "Watching the agent work").
- A dense model has no experts to move: it fits whole or it doesn't. Run it with the fit off and every layer on the GPU, so an oversized context shows up as memory moved out of VRAM (below) instead of as a quiet change of placement.
- **The fit and tensor overrides don't mix.** llama.cpp's automatic fit aborts when tensor overrides (`-ot`) are set, so a model card's override advice is left out where the fit places the model. The alternative is the fit off, every layer on the GPU and `--n-cpu-moe` for the experts.
- **A table read from the drive.** Qwen4-35B-A3B keeps an n-gram table (11.5 GB) in a second file that llama.cpp reads lazily, so the table can stay on the drive. That needs `-lm mmap --lazy-mode on`. Where a profile's shared server flags turn both off, give the model its own flags: repeating `--lazy-mode` after the shared ones works, but is deprecated. With mmap loading and the fit, llama.cpp warns that tensor overrides to the CPU are used with mmap enabled and suggests turning mmap off: expected here, since the table needs it.
- **An engine with its own placement.** Basalt doesn't use llama.cpp's fit. It keeps an expert cache on the card, pre-filled from a profile of how often each expert is routed to, computes the other experts on the CPU, and streams experts over PCIe for long prompts; a fixed VRAM reserve (`--vram-reserve-mib`) plays the fit target's part. Set the reserve explicitly: by default it may lower itself, below what keeps the card under the spill point. Its elastic KV cache lends the cells a session doesn't use to the expert cache, so a long prompt shrinks the expert cache: a long context costs speed there too, and only real long jobs show how much.

## The silent spill

On Windows, the GPU driver doesn't fail an allocation when the card is full. It moves part of the GPU's memory to system RAM ("shared GPU memory"), and the program carries on, slower, without an error. On the reference card this starts once the card's total passes ~16,000 of its 16,311 MiB. Check what your platform does instead (no other platform has been tried: [`../5-other-platforms/`](../5-other-platforms/)); the design assumes nothing tells you.

- **The cost is large.** Chat sharing the card with the voice model fell from ~45 to ~7 tokens/s. Qwen3.6 loaded beside the resident embedding model had 495 MiB moved and read its prompt at 164 tokens/s instead of 483; writing barely changed.
- **The fit can't see it coming.** llama.cpp's fit doesn't count memory that other processes hold. It planned Qwen3.6 the same with the embedding model resident (2,176 MiB) as without.
- **How much moves depends on history.** The same command, after different earlier runs since the start, has run at very different speeds. A measurement means something only from a known state.
- **To see it:** per-process GPU memory, dedicated and shared ([`../4-windows/implementation.md`](../4-windows/implementation.md) has where Windows reports it). Pinned host buffers count as shared memory too: Basalt pins a full RAM copy of the experts, so its Qwen4-35B-A3B shows about 20 GB of shared memory with nothing moved. Subtract them and compare with the same model's figure from a clean start; anything above that is memory the driver moved.

## Staying below the cliff

- **Headroom in the fit target.** llama.cpp's fit keeps a margin free (its target). The mixture-of-experts coders run with `--fit-target 512`, which puts the card at ~15,365 MiB with Qwen3.6 and leaves ~635 MiB below the spill point for everything else. A browser renders on the card too: 120–330 MiB seen.
- **The projector's reserve.** llama.cpp (b12377) adds the vision projector's estimated worst case to the fit target: for Qwen3.6 2,129 MiB instead of 1,024. With the projector on the CPU (`--no-mmproj-offload`), the target falls back to 1,024 and three more layers' experts fit on the GPU. The cost: images sent to Qwen3.6 are encoded on the CPU.
- **The display on another GPU.** Connect the monitor to the integrated GPU's output, so the discrete card's VRAM stays free for models.

## One large model at a time

The chat or the coding model stays loaded; anything else that needs the GPU unloads it first.

- **The router swaps.** The chat model and the coder candidates share one swap group: one at a time, a switch reloading in ~20–50 s.
- **Other GPU users unload it first.** Photo indexing and voice generation ask the router to unload its models before they start. Voice runs each job in a worker process that exits afterwards: a first version that released the model inside its server process kept 3.5 GB, and chat came back at 6.2 tokens/s; with the worker, GPU memory returned to 0 and chat to 44.3.
- **The embedding model loads on demand.** The first embeddings request loads it (~1.3 s docked), and the router unloads it after 600 idle seconds. The coding launcher unloads every model at start, so the coder loads alone. One rule is the owner's to keep, not enforced: no document collections while the coding agent runs.
- **Video takes the whole card.** LTX-2.5's distilled transformer alone (NVFP4, 17.44 GiB) is larger than the card. ComfyUI uses 15.3–15.9 GB of VRAM plus 5.6–7.8 GB of shared memory, held until it stops. Its launcher unloads the router's models and refuses to start while other processes hold GPU memory; chat isn't used while it renders, and it is stopped when done.

## System RAM

RAM holds what the card can't: the loaded model's RAM-held experts and pinned buffers, the video models' spill, the operating system, the services and the file cache, which keeps a model's next load fast. On the reference build 64 GB held all of this; less was not tried ([`sizing-your-own.md`](sizing-your-own.md)).

## The integrated GPU

Undocked, the reference build runs on the Intel Arc integrated GPU through llama.cpp's Vulkan build, with each model whole in the integrated GPU's shared memory (system RAM; Vulkan reported 37,096 MiB).

- **Speed:** chat ~13 tokens/s, Qwen3.6 17–23 writing. It reads new prompt tokens at roughly the speed it writes, so a long prompt or a compaction costs minutes. Contexts stay at 32k.
- **Against the alternatives:** Vulkan ran at about twice the CPU build's speed and wrote faster than SYCL, whose first load took five minutes (kernel compilation).
- **Kernels that don't run:** llama.cpp's kernels for Intel's Xe GPUs (decode since b12110, prefill flash attention since b12377) need the Vulkan extension `VK_KHR_cooperative_matrix`, which the reference build's iGPU driver doesn't offer. `vulkaninfo` shows whether yours does.

## Hardware states

When the GPU can come and go (a dock, an external enclosure), the state is fixed at boot if the hardware doesn't support hot-plugging, as with the reference dock. The launcher detects the GPU at start and picks a profile: the same role names (`chat`, `coder`, `embed`) mapped to models, builds and contexts that suit the hardware present ([`../2-architecture/overview.md`](../2-architecture/overview.md)).
