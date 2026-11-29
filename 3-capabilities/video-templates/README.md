# Video templates

The reference build's two LTX-2.5 workflows in ComfyUI's API format: made from ComfyUI's own LTX-2.5 templates, then marked for the batch runner. How the runner uses them, and why, is in [`../video-pipeline.md`](../video-pipeline.md).

| File | Becomes | Filled in by the runner |
| --- | --- | --- |
| [`ltx25-i2v.json`](ltx25-i2v.json) | The workflow `ltx25-i2v`: image to video, 8 steps at half size, latent ×2 upscale, 3 steps | `@first`, `@prompt`, `@width`, `@height`, `@duration`, every seed, the output's file name |
| [`ltx25-flf2v.json`](ltx25-flf2v.json) | The workflow `ltx25-flf2v`: first and last frame, one stage of 8 steps, both frames as guides at strength 0.7 | `@first`, `@last`, `@prompt`, `@width`, `@height`, `@duration`, every seed, the output's file name |

- **Names.** A workflow is one file in the workflows folder of the workspace's video area, and its file name without `.json` is its name: in a job file's `workflows` line and in every clip's name. A renamed file is a new workflow to the runner, so its earlier clips no longer count as done on a rerun.
- **Changed from ComfyUI's templates** (`video_ltx2_5_i2v`, `video_ltx2_5_flf2v`): the NVFP4 distilled transformer instead of the int8 one; the prompt enhancer off, with its loader pointed at the text encoder's file, since every linked loader is validated; marker titles on the nodes the runner sets; exported with the UI's export for the API. Each node's metadata is its title only.
- **The values in them are the templates' own examples:** the images (not included here), the prompts and the negative prompts. The runner replaces the marked ones from the job; at CFG 1 the negative prompts have no effect.
- **Model files.** Both name the transformer `ltx-2.5-22b-distilled-transformer-nvfp4.safetensors`, the text encoder `gemma4-12b-with-proj-ltx-2.5-comfy-int8-convrot.safetensors` (in two loaders), and the VAEs `ltx-2.5-video-vae-bf16.safetensors` and `ltx-2.5-audio-vae-bf16.safetensors`; image to video also the upscaler `ltx-2.5-latent-spatial-upscaler-x2-bf16-1.0.safetensors`. NVFP4 was chosen for the reference build's Blackwell GPU; ComfyUI's templates name an int8 transformer instead. Name your own files in the loaders.
- **Size.** Set by the job: the reference build's jobs always give `width` and `height`. What the size nodes hold (1280×720 in `ltx25-flf2v`, a resolution node's output in `ltx25-i2v`) is the templates' own and plays no part.
- **Adapt before use.** The API format names each node's class, and these use recent core nodes (the prompt generator, math expressions, a switch). If your ComfyUI refuses one, make the workflow again from your version's LTX-2.5 template and add the markers.
- **Licence.** Made from ComfyUI's workflow templates, under the MIT licence ([`COMFYUI-TEMPLATES-LICENSE.txt`](COMFYUI-TEMPLATES-LICENSE.txt)).
