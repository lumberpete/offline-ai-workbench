# Knowledge and photos

What the chat model can look things up in, offline: English Wikipedia, the owner's document collections, and the owner's photos. Wikipedia and the photos are MCP tool servers the chat UI calls on the chat model's behalf; the document collections are the chat UI's own, with embeddings from the router's `embed` role. All of it runs as `lab-service` on loopback with the shared service key, and every tool accepts paths only inside the workspace ([`../2-architecture/overview.md`](../2-architecture/overview.md)).

## Wiring the chat UI

The reference build uses Open WebUI 0.13. Its menus move between versions, so check the installed version before following a menu path.

| Setting | What it is set to |
| --- | --- |
| Connections | One OpenAI-compatible connection to the router on loopback, plain HTTP, with the shared key. The default OpenAI connection is replaced and the Ollama one switched off: offline, those two were the chat UI's only network attempts |
| Tool servers (External Tools) | One MCP connection per tool server (Streamable HTTP, a bearer key). Re-save a connection after its server's tool list changes |
| The chat model | Its tools ticked as default tools, and function calling set to native |
| Documents | The embedding engine set to OpenAI-compatible, pointing at the router, model `embed` |
| API keys | Switched on, so the owner's programs can use the chat UI's API with a key of their own |

- **Default tools apply in the browser only.** A program calling the chat UI's API names the tools in each request.
- **The tool servers' MCP connections fail if TLS setup fails,** even though they are plain HTTP. In the reference build an inherited certificate-path variable pointing into the owner's profile broke every one of them ([`../4-windows/gotchas-components.md`](../4-windows/gotchas-components.md)).
- **The chat UI can't refresh its own static files** at start, because its package folder is read-only to the service account; they are copied in by hand at each update ([`../2-architecture/offline-provisioning.md`](../2-architecture/offline-provisioning.md)).

## Offline Wikipedia

- **The data:** Kiwix's English Wikipedia with pictures, the 2026-08 edition, one 127.4 GB ZIM file, its checksum verified against Kiwix's. It was chosen because it fits the storage budget; Kiwix also publishes much smaller editions without pictures.
- **The server:** openzim-mcp in its simple mode, which offers the model one query tool, over MCP on loopback, with the shared key as its auth token. Its tokenizer caches data on first use, so that cache is redirected into state like every other library cache.
- **No GPU:** the file is read from disk, and the chat model does the reading and summing up.
- **Updating** is provisioning: a new edition downloaded online, checked against Kiwix's checksum and recorded in the manifest.

## Document collections

- **The chat UI's knowledge bases,** indexed with `embed`: Qwen3-Embedding-0.6B (Q8_0, 0.64 GB), 1,024 dimensions, an 8k context ([`../1-hardware/reference-build.md`](../1-hardware/reference-build.md)). In a first test the chat model retrieved the right facts from a note and cited it. Retrieval also works through the chat UI's API.
- **Loaded on demand.** The first embeddings request loads the model (~1.3 s docked, 11.4 s on the integrated GPU after a boot), and the router unloads it after 600 idle seconds. No preload: the router's preload hook requests each model server's web page, which a server started without its web UI doesn't have.
- **Not while the coding agent runs.** The embedding model loaded beside the coder pushes part of the coder's memory into system RAM, and its prompt reading falls to about a third ([`../1-hardware/memory-model.md`](../1-hardware/memory-model.md)). A rule for the owner, not enforced.
- **Delete the chat UI's own embedding model.** On its first start it cached a default embedding model (~0.9 GB); once `embed` serves its documents, it starts and retrieves without it.
- **Kept on the GPU.** Running the embedding model on the integrated GPU or on an NPU would free the same VRAM, but means another engine's vectors (a new index) and, for the NPU, a new module and a model build. The reference build's owner doesn't use documents while coding or generating video, so neither was worth it.

## Photo tools

A small MCP server of the workbench's own, in its own module.

| Tool | How |
| --- | --- |
| Exact duplicates | By size first, then SHA-256 |
| Near duplicates | Perceptual hashes, cached in state |
| Index | SigLIP 2 (so400m, patch 14, 384) image embeddings, on the GPU when there is one; it unloads the router's models first |
| Search by description | SigLIP 2's text side, on the CPU; queries in more languages than English work (tested in two) |

- **Read-only by design.** It never deletes or moves a photo, and accepts paths only inside the workspace. Acting on its results is the owner's step; a quarantine move with explicit confirmation is an idea the reference build hasn't built.
- **No object detection.** RT-DETRv2 detected objects poorly on the owner's photos, so it was left out; the chat model's vision describes a photo attached to a message. An open-vocabulary detector, or the chat model listing objects, are the candidates if detection is needed.
- **Its caches** (the hashes and the index) live in state.

## On your build: a checklist

- [ ] Tool calls through the chat UI's API. In the reference build, requests naming the Wikipedia and photo tools came back with empty answers while document retrieval worked; test the API path with tools before a program depends on it.
- [ ] The edition and the languages: Wikipedia in the languages the owner reads, and photo search tested with queries in those languages.
- [ ] After a chat UI update: its static files, its tool connections re-saved, and the acceptance check's MCP tests passed.
