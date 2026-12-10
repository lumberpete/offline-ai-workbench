# Reference build

The one machine this design was built and tested on, what it ran and what it measured. Use the numbers as anchors for your own sizing ([`sizing-your-own.md`](sizing-your-own.md)), not as targets: your models, builds and drivers will differ.

## The machine

| Part | Detail |
| --- | --- |
| Computer | Khadas Mind 2: Intel Core Ultra 7 155H with an Intel Arc integrated GPU, 64 GB LPDDR5X |
| GPU dock | Khadas Mind Graphics 2: GeForce RTX 5060 Ti with 16 GB (16,311 MiB), over Mind Link, PCIe 4.0 ×8. Power limit range 150–190 W, default 180 W; run at 150 W (below) |
| Operating system | Windows 11 Pro |
| Drive | A replaceable 2 TB SSD in the Mind 2's extra SSD slot, not the built-in system drive; NTFS. The workbench takes ~284 GB, plus the coder candidates' files (below) |

**Two hardware states.** Docked, the `gpu` profile runs on the RTX through llama.cpp's CUDA build, and one coder candidate through Basalt, an engine for Blackwell GPUs. Undocked, the `cpu` profile runs on the Arc through the Vulkan build. The Mind 2 doesn't support hot-plugging the dock, so shut down before docking or undocking; the launcher picks the profile at start. Undocked, `nvidia-smi` prints a misleading "insufficient permissions" error instead of saying there is no GPU; detecting the RTX by name in its output still works.

**Display.** With the monitor on the Mind 2's own USB-C port (alt mode), the dock's card has 424 MiB in use at idle, about 15.5 GB free for models.

**Drive.** The first build ran from an NVMe drive in a 10 Gbps USB enclosure (793 MB/s sequential read). The enclosure kept dropping out, so the workbench moved to the SSD in the extra slot, and its Python environments, which record absolute paths, were rebuilt offline from their lockfiles. Put the root on an internal drive.

## What it runs

| Role | Model | Files | Context, docked / undocked | Placement, docked |
| --- | --- | --- | --- | --- |
| `chat` | Gemma 4 26B-A4B, Unsloth UD-Q4_K_XL, with its vision projector | 17.0 GB, projector 1.2 GB | 64k / 32k | llama.cpp's automatic fit |
| `coder` (docked only), on trial | Qwen4-35B-A3B in a community Basalt pack, served by Basalt: one file with NVFP4 experts, int8 dense layers, the n-gram table, MTP and DFlash 2 drafters and a vision tower (unused) | 34.4 GB | 262k with an int8 cache, the read budget pinned at 64k / — | Basalt's own: an expert cache on the card, pre-filled by routing frequency, the other experts computed on the CPU, a full copy of the experts pinned in RAM; a fixed VRAM reserve in place of a fit target ([`memory-model.md`](memory-model.md)). The llama.cpp candidate's settings where Basalt has them, so the engine is the difference; the pack's default drafter, no vision. First-guess settings; it holds the role while the owner judges it in more real work |
| Coder candidate, `coder` before the trial | Qwen4-35B-A3B, Unsloth UD-IQ4_XS, a mixture of experts with ~3B active: the weights with an MTP head, and an n-gram table in a second file | 20.5 GB, table 11.5 GB | 262k with a q8_0 cache, the read budget pinned at 64k ([`sizing-your-own.md`](sizing-your-own.md)) / — | llama.cpp's automatic fit, fit target 512 MiB; the table read lazily from the drive, with the model's own server flags; MTP speculative decoding; the workbench's copy of its chat template ([`../3-capabilities/coding-agent.md`](../3-capabilities/coding-agent.md), "Prompts and configuration"). Needs llama.cpp b12969 or later. Its context and the draft's caches chosen by measurement ([`memory-model.md`](memory-model.md)); its other settings a first guess, judged in real work |
| Coder candidate | Inkling 2 Mini, Unsloth UD-IQ4_XS (the mainline llama.cpp files), a looped mixture of experts | 15.73 GB | 192k with a q8_0 cache / — | llama.cpp's automatic fit, fit target 512 MiB; the model card's sampling in its command. First-guess settings, sufficient for real work |
| Coder candidate; `coder` undocked | Qwen3.6 35B-A3B MTP build, UD-Q4_K_XL, with its vision projector; MTP speculative decoding | 22.8 GB, projector 0.9 GB | 192k with a q8_0 cache / 32k with f16 | Experts of 23 layers in RAM (~10.5 GB); projector on the CPU; fit target 512 MiB |
| `embed` | Qwen3-Embedding-0.6B, Q8_0; 8k context, 1,024 dimensions | 0.64 GB | the same | Loaded on demand |
| Voice generation and cloning | Chatterbox Multilingual V3; built-in voice or cloned from a reference clip | 13.87 GB, the repository's English-only weights included | — | GPU, in a worker process per job that exits afterwards; the router's models unload first |
| Transcription | Whisper large-v3, converted for CTranslate2 (faster-whisper); int8_float16 docked, int8 on the CPU undocked | 3.09 GB | — | GPU, ~1.5–2 GB; loaded on the first request, released after 10 idle minutes |
| Video | LTX-2.5: distilled transformer NVFP4 (17.44 GiB), Gemma 4 12B int8 text encoder (14.32 GiB), VAEs and upscalers | 37.19 GB | — | Larger than the card; spills into shared memory |
| Knowledge | English Wikipedia with pictures (ZIM, 2026-08) | 127.4 GB | — | Read from disk |

## What it measures

Language models, tokens per second:

| Model | Docked: reading / writing | Undocked: writing |
| --- | --- | --- |
| `chat` | — / ~45 | ~13 |
| Qwen3.6, fixed test (a ~14,250-token prompt, then 2,000 tokens written) | ~570 / ~40 | 17–23, prompt reading at a similar speed |
| Qwen3.6 in the coding agent's calls | — / ~25–60 | — |

- MTP speculative decoding makes Qwen3.6's generation ~17% faster, and works with its vision projector and on Vulkan too (76% of drafts accepted undocked).
- Switching between large models reloads in ~20–50 s.
- Qwen4-35B-A3B on Basalt wrote several times faster than on llama.cpp in its first real job, and read its prompts faster too. One short job is no measurement, so the table has no figures for it yet; the model benchmark doesn't run it ([`../2-architecture/verification.md`](../2-architecture/verification.md)).
- **How far to trust a number:** identical chat requests vary by ±6–10%; a fixed 2,000-token write repeats within ~0.5% in one session and ~4% across sessions. A later run of the benchmark, after the benchmark itself changed, read Qwen3.6's prompt at ~317 tokens/s and wrote ~35; the cause was not investigated. Treat the table as the best seen.

Video, LTX-2.5, per 5-second clip (24 fps, 121 frames):

| Workflow | Smaller size | ~720p |
| --- | --- | --- |
| Image to video | 896×512: ~53 s | 1280×704: ~75 s |
| Keyframes, first and last frame | ~65 s | ~111 s |
| Keyframes, any combination of frames | 576×320: ~42–49 s | not measured |

- The first-and-last-frame times were measured on the keyframe graph's predecessor: the same graph with the last frame alone.
- The first clip after a start or a model switch adds ~10–40 s for loading.
- LTX-2.5 renders at half size and upscales ×2, so both halves of the size must be multiples of 32: 1280×720 becomes 1280×704.
- Memory: 15.3–15.9 GB of VRAM plus 5.6–7.8 GB of shared memory, held until ComfyUI stops.
- These times were measured at the default 180 W. At 150 W, long first-and-last-frame takes at 720p ran as fast as at 180 W, judged by eye.

## Lessons from this hardware

### The dock's GPU dropped off the bus under long, heavy load

- **Symptom:** mid-render, `nvidia-smi` says `GPU is lost. Reboot the system to recover this GPU`, the card's dedicated memory reads 0 and the dock's fans run at full, while Windows still lists the device as working and logs no hardware or PCIe error. The render process dies with it. Only a reboot recovers.
- **When:** long, heavy renders at the default power, drawing 165–182 W with the GPU at 72–85 °C, after a few minutes of load, sooner in a warmer spot.
- **Ruled out:** the batch runner (ComfyUI's own queue dropped too), ComfyUI's state (a drop on the first take after a fresh start), the driver (two driver versions both dropped).
- **Fix:** the power limit at 150 W, the card's minimum. Three 15-second 720p takes then ran ~16 minutes at 149–151 W and 72–79 °C without a drop. The limit resets at every boot, so a startup task sets it ([`../4-windows/implementation.md`](../4-windows/implementation.md)), and the video launcher warns when the limit reads higher. Confirmed on one long batch so far.
- **Context:** Khadas' brochure rates the dock's power "for 165W GPU". Khadas' forum has the same drops with the Graphics 2 under load; on the Mind Pro a BIOS update fixed PCIe link stability. For the Mind 2, 1.07 was the newest BIOS at the time of writing.

### Watching the link

- **Link errors:** `nvidia-smi -q` reports "Replays Since Reset" (counted since the driver loaded): 0 at idle, about 1 a minute under heavy load on the driver kept, about 3 a minute on a newer Studio driver. At 150 W the replays continue, without a drop. (`nvidia-smi -q -d PCIE` prints nothing: it isn't a section `-d` accepts.)
- **Link width:** `nvidia-smi --query-gpu=pcie.link.gen.current,pcie.link.width.current --format=csv` shows Gen 4 ×8 under load; Gen 1 at idle is power saving. Once the link ran at ×4: LTX's full-size stage stalled with the GPU at 100% utilisation, 0% memory traffic and ~33 W. A cold boot didn't change it; reseating the computer in the dock restored ×8.
- **Working or waiting:** `nvidia-smi`'s `utilization.gpu`, `utilization.memory` and `power.draw` tell them apart: a render runs at ~100%, ~50% and 150–180 W; a GPU waiting on something shows 100%, 0% and ~33 W. Windows' Task Manager shows CUDA work only in bursts in its 3D graph, so it is no guide.
