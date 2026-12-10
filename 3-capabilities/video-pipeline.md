# The video pipeline

Image-to-video generation with ComfyUI and LTX-2.5, run on demand and driven by a batch runner over ComfyUI's API: a job file names the reference frames, the prompt variants, the models and the number of takes, and the runner renders every combination unattended. The owner picks the good takes by eye afterwards. ComfyUI's place in the confinement, without a key, is in [`../2-architecture/isolation.md`](../2-architecture/isolation.md); its memory use in [`../1-hardware/memory-model.md`](../1-hardware/memory-model.md); the measured times in [`../1-hardware/reference-build.md`](../1-hardware/reference-build.md).

## The method: settle small, then render many takes

A distilled model renders fast and varies from take to take: LTX-2.5 moves well, and some of its clips show obvious glitches. So the pipeline trades model weight for chances: many takes of a prompt that is known to work, rather than one expensive attempt.

1. **Write the job.** The first frame, and any of a middle, late and last frame, the prompt variants, the models, a few takes.
2. **Settle the prompts and the frames at 320p.** Run the job with its shorter side scaled to 320, few takes, into a scratch folder that each run replaces. These clips come back in under a minute each (~42–49 s for a 5-second keyframe clip on the reference build). Compare the variants, change the prompts or the frames, keep alternatives switched off in the job file, run again.
3. **Render at 720p once a prompt reliably does what it should.** The same job, more takes, unattended, into the job's own folder. On the reference build a 5-second clip takes ~75 s for image to video and ~111 s for keyframes with a last frame at 720p (~53 s and ~65 s at 896×512; the keyframe figures measured with the last frame alone, before the middle and late guides were added); the first clip after a start adds ~10–40 s for loading. A 15-second take with a first and a last frame at 720p took 312–339 s.
4. **Pick by eye.** Keep, delete, move or rename the clips: each carries the record that reproduces it.

A rerun of a job resumes it, and raising its takes adds takes, so a batch can be stopped and extended at will.

## Workflows and models

- **ComfyUI's own templates, exported in its API format** (the UI's export for the API), one file per workflow in the video area's workflows folder, tracked in the root's repository; the file name without `.json` is the workflow's name, and a clip's name carries it. The reference build has two LTX-2.5 workflows, in [`video-templates/`](video-templates/):

  | Workflow | Settings | Output |
  | --- | --- | --- |
  | `ltx25-i2v`: image to video, the first frame written into the latent | 8 steps at half size, latent ×2 upscale, 3 steps; CFG 1 | 24 fps, 121 frames (5 s) |
  | `ltx25-kf`: keyframes, the first frame and any of a middle, late and last one | one stage, 8 steps; each frame after the first as a guide at strength 0.7 | 24 fps, 121 frames (5 s) |

  Both use the NVFP4 distilled transformer with the prompt enhancer off. At CFG 1, negative prompts have no effect.
- **A job names models, not workflows.** A data file beside the workflows, tracked with them, maps each model alias to its workflows; in the reference build `ltx` runs `ltx25-kf`, for every combination of frames, and `ltx-ff` runs `ltx25-i2v`, for the first frame alone: two passes at ~75 s per 5-second clip at 720p against ~111 s for the one-pass keyframe graph. Adding a workflow touches that folder alone, with no code change.
- **Marked by node titles,** so the runner knows what to set: `@first` (the first frame's image), `@prompt` (the positive text), `@width` and `@height` are required, since the size is part of a clip's name; `@middle`, `@late`, `@last`, their guides' markers (below), `@negative` and `@duration` are optional, and one title may hold several (`@width @height`). Every seed input gets the take's seed, and the first video-save node is the output.
- **Required and optional frames.** A workflow takes the frames it has an image marker for. A frame with only that marker is required; one whose guide node is marked too (`@middle-guide`, `@late-guide`, `@last-guide`, each on an `LTXVAddGuide`) is optional. For a job without it, the runner bypasses that guide: whatever reads the guide's positive, negative or latent output reads the guide's own input instead, and the node goes. The image chain left behind feeds no output, so ComfyUI neither runs nor validates it (Gotchas, below). Which output passes on which input is one line of data in the runner, per bypassable node type.
- **Positions computed in the graph.** The runner doesn't know a clip's frame count: the workflow computes the length from `@duration` and the frame rate (`a * b + 1`: 121 frames at 5 s and 24 fps), so it computes the positions there too: the middle frame at half the duration (`a * b / 2`), the late one at 90% (`a * b * 0.9`), the last one the final frame (−1). The runner only sets the duration.
- **Refused before anything starts:** a workflow the runner can't use (no first-frame or prompt marker, no video-save node, a guide marker without its frame's or on a node it can't bypass), and one whose size is unknown: the job sets none and its size nodes hold no number, as in `ltx25-i2v`, so a job using it gives `width` and `height`.

## Job files

A job is a folder. Its hidden configuration folder holds one job file and the images it names, apart from the clips, which land in the job folder itself.

```markdown
# Harbour at dawn

- models: ltx, ltx-ff
- first: harbour-first.jpg
- middle: harbour-mid.jpg
- _late: harbour-late.jpg
- last: harbour-last.jpg
- _last: harbour-last-wide.jpg
- width: 1280
- height: 720
- takes: 6

## slow-pan
### positive
The camera pans slowly along the quay as the first light reaches the water.

## gulls
### positive
Gulls lift off the moored boats; the camera holds still.
```

- **The setup** is everything above the first `## <name>`: one `- <label>: <value>` line per setting. `models` (comma-separated aliases), `first` and `takes` are required; `middle`, `late`, `last`, `width`, `height` and `duration` (seconds, decimals allowed) are optional; images are relative to the configuration folder; a value may be in backticks.
- **The frames,** in time order, with the tag each has in clip names: `first` (`f`), `middle` (at half the duration, `m`), `late` (at 90%, `9c`), `last` (the final frame, `l`). A job sets the first and any of the others; the example renders `ltx25-kf` with the first, middle and last frames, and `ltx25-i2v` with the first alone.
- **`_` switches a line off:** `- _<label>: …` is ignored as if it weren't there, so a setting or a frame can be disabled, or an alternative kept beside the active one, and the choice of workflow follows. Other text (a title, notes) is ignored too.
- **Strict where it matters:** an unknown label, an active label set twice, a missing required one, an unknown model, and the old `workflows` label (with a hint to use `models`) fail the whole call before anything starts, naming the file and line.
- **The prompts:** one `## <name>` per prompt, with a `### positive` block and an optional `### negative` one.

**Options for every job of a call:**

| Option | Effect |
| --- | --- |
| Resolution: 320p, 480p or 720p | The shorter side scaled to 320, 480 or 720 (portrait jobs too), the other side keeping the ratio, rounded to a multiple of 16: 1280×720 at 480p is 848×480. LTX-2.5 rounds further down itself (below): 720 renders as 704, 480 as 448, 320 as 320 |
| Takes | Replaces the job's own count |
| Output folder | Takes every job's clips instead of their job folders, inside the workspace's video area: every clip rendered and a same-named one replaced (no resume); jobs of one call whose folders share a name are refused |

320p, not 360p, is the smallest size because LTX-2.5 would render 360 as 320.

## The runner

- **Reads every job file first,** and picks each model's workflow: the job's frames that none of the model's workflows takes are ignored and listed (`ltx-ff: ignores middle, last`), so a model for the first frame alone can check a prompt on a full job; then exactly one workflow must fit the rest, every frame it requires set and every frame left one it takes, or the call fails. With one workflow per model in the reference build, exactly one fits or none does.
- **Renders model by model,** every prompt and take with a random seed, at the job's size or else the workflow's own, the guides of the optional frames the job doesn't set bypassed, through ComfyUI's HTTP API. It fails if any clip failed.
- **Starts ComfyUI if it isn't running,** with the launcher's checks (below), and stops it at the end, also after a failure or an interrupt; a ComfyUI that was already running keeps running.
- **Clip names:** `<job folder>_<prompt>_<workflow>_<take>_<shorter side>.mp4`, the take in two digits, the shorter side as requested (`harbour_gulls_ltx25-i2v_03_720.mp4`). A workflow with optional frames adds the tags of the frames it renders to its name (`harbour_gulls_ltx25-kf-fml_03_720.mp4`), so a resume never takes another frame set's clip as done. The job folder keeps several jobs' clips apart in one output folder; the requested size means a rerun at another size doesn't take the existing clips as done; the workflow's name rather than its position in the list means a reordered list can't either.
- **Resume:** existing clips are skipped.
- **Frames in, frames out:** the runner copies the job's frames its workflows take into ComfyUI's input folder under the job folder's name, and removes them once the job's clips are done, also after a failure or an interrupt.
- **Only complete clips arrive.** The clip with its record is written beside its place in the job folder, under a temporary name, and renamed once complete: made there rather than moved there, it takes the job folder's permissions ([`../2-architecture/isolation.md`](../2-architecture/isolation.md), "The service account writes only where it has to"). An interrupt at that moment can leave the partial file beside the clips, and ComfyUI's own in its output folder; a rerun makes that clip again and replaces it.

## The clip record

- **What:** the workflow and its SHA-256, the model, the frames it rendered (`f>m>l`) and each frame's image, the prompt's name and texts, the take, the seed, the size sent, the duration, the render time, ComfyUI's version and the date, as indented JSON.
- **Where:** in the MP4's standard comment tag, which Windows Explorer shows under Properties → Details → Comments. No file beside the clip, so a clip deleted, kept, moved or renamed carries its record with it.
- **How:** a small Python helper, run with ComfyUI's own Python and its video library, copies the video and audio streams without re-encoding into a new MP4 whose comment is the record, reads the comment back and compares packet counts; on failure it leaves no target. The runner checks the library's version before rendering.
- **The trade:** an MP4 holds either standard tags or custom ones, not both (FFmpeg's MP4 muxer). ComfyUI's video-save node writes custom ones, holding its API graph, and its UI restores a graph from a clip dropped on it only from those. So a clip of the runner's brings no graph into ComfyUI; its record holds what reproduces it.

## ComfyUI's setup

- **On demand, as `lab-service`, offline, on loopback,** started and stopped by its launcher. The firewall turns any download a node attempts at runtime into a visible failure.
- **The launcher's checks before a start:** it refuses while the coding agent's server runs, unloads the router's models, refuses while other processes hold 512 MiB or more of GPU memory (listing each), and warns when the GPU's power limit reads higher than the one set ([`../1-hardware/reference-build.md`](../1-hardware/reference-build.md): long heavy renders at full power dropped the reference dock's GPU off the bus). While it runs, the chat model isn't used; stop it when done ([`../1-hardware/memory-model.md`](../1-hardware/memory-model.md)).
- **Native nodes only:** no custom nodes and no node manager. A custom node comes in only when a job needs one: pinned to a commit, reviewed for network calls, downloads, subprocesses and `eval`, and kept inside the module. ComfyUI has supported LTX-2.5 natively since v0.32.0, so there was nothing third-party to review.
- **ComfyUI's built-in attention** (its `--use-ck-attention` switch), with no SageAttention and no Triton: it gives that class of speed without custom Windows wheels.
- **Its folders:** input and output in the workspace's video area; its user folder, database, temp files and compiler caches in state. Its default database lives in its source folder, which is read-only to the service account, so a command-line option points it into state.
- **Browser access:** type its loopback address into the address bar. It refuses browser requests marked as cross-site, so a link to it clicked on another site gets an error; kept on purpose, as the stand-in for the key it doesn't have.
- **The model:** LTX-2.5 is a gated repository under the LTX-2.x Community Licence (free under $10M revenue), so provisioning needs a read token for gated repositories ([`../2-architecture/isolation.md`](../2-architecture/isolation.md), "Keys and secrets").

## Gotchas

- **Every linked loader node is validated,** even on a branch a switch leaves unused, so each loader must name a file that exists. The reference workflows' prompt-enhancer loader points at the text encoder's file, with the enhancer off.
- **A node no output depends on is neither run nor validated:** ComfyUI works back from the output nodes, so a chain left unlinked, as a bypassed guide's image chain is, needs no valid file. That is why one graph can hold optional frames without a switch, whose unused branch would stay linked and be validated.
- **The LTX-2.5 template names files you may not have** (an int8 transformer, a small prompt-enhancer model); the reference build uses the NVFP4 transformer and no enhancer. The `api_` LTX-2.5 templates call Lightricks' paid cloud API, which an offline build can't use.
- **Half size, then ×2:** LTX-2.5 renders at half size and upscales, so both halves of the size must be multiples of 32; 1280×720 becomes 1280×704.
- **A traceback after every run:** on Windows, ComfyUI logs a connection-reset error from its event loop after each finished run. No run has failed from it; presumably a dropped browser connection (not verified).

## The video test job

The check for this pipeline ([`../2-architecture/verification.md`](../2-architecture/verification.md)): a short job with one take of every model at a small size, with every frame set; after a change to a workflow with optional frames, a job per combination of them. The runner starts ComfyUI, unloading the router's models first, renders and stops it.

**Passes when** every workflow renders a clip with its record, each set frame where it should be, ComfyUI's start and stop succeed, and the GPU's memory is free again afterwards. Run it by hand after a change to ComfyUI, the workflows or the runner; the acceptance check doesn't cover ComfyUI.

## The templates

[`video-templates/`](video-templates/) holds the reference build's two workflows, `ltx25-i2v` and `ltx25-kf`, with what was changed from ComfyUI's templates, the model files they name and what the runner fills in ([`video-templates/README.md`](video-templates/README.md)).
