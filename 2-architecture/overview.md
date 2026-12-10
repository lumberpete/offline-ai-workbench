# Overview

The components, how they connect, and where their files live. Components are named as tested in the reference build; each sits behind an interface, so another can take its place ([`principles.md`](principles.md), principle 1).

## How the parts connect

```
owner's browser ──┐
owner's scripts ──┴─> chat UI (orchestrator) ──┬─> model router ──> model servers
                                               ├─> Wikipedia tool   (MCP)
                                               ├─> photo tools      (MCP)
                                               └─> voice tool       (MCP, optional)

owner's agent client ──> coding agent server ──> model router   (the agent's own key)

owner's browser or batch runner ──> ComfyUI   (on demand, video generation)
```

Everything listens on the loopback address only. The chat UI calls the model router and the tool servers with the shared service key; the coding agent reaches only the model router, with a key no other service accepts; the owner's own scripts use the chat UI's API with its key, or the router directly.

## Components

| Function | As tested | Interface | Runs as | Pipeline |
| --- | --- | --- | --- | --- |
| Model router | llama-swap | OpenAI-compatible HTTP; role names; swap groups; idle unload | `lab-service` | general, coding |
| Model servers | llama.cpp: the CUDA build docked, the Vulkan build on the integrated GPU; Basalt for one coder candidate docked | Started and stopped by the router, one per loaded model | `lab-service` | — |
| Chat UI and orchestrator | Open WebUI | Browser UI; its own API, with a key; MCP client for the tools; document collections with embeddings from `embed` | `lab-service` | general |
| Offline Wikipedia | openzim-mcp on a Kiwix ZIM file | MCP over HTTP | `lab-service` | general |
| Photo tools | Its own small MCP server: exact and near duplicates (hashes), search by description (SigLIP 2 embeddings) | MCP over HTTP; paths inside the workspace only; never deletes or moves | `lab-service` | general |
| Voice generation (optional) | Its own server around Chatterbox Multilingual, a worker process per GPU job | OpenAI-compatible speech endpoint and MCP | `lab-service` | general |
| Coding agent | OpenCode: its server, and its terminal client as the owner's view | The server's HTTP API, with a new password per run | server `lab-agent`; client the owner | coding |
| Video generation | ComfyUI, native nodes only, driven by a batch runner over its API | ComfyUI's HTTP API and websocket; no key (a recorded exception) | `lab-service`; the runner the owner | video |

The capability documents describe each in use: [`../3-capabilities/coding-agent.md`](../3-capabilities/coding-agent.md), [`../3-capabilities/video-pipeline.md`](../3-capabilities/video-pipeline.md), [`../3-capabilities/knowledge-and-photos.md`](../3-capabilities/knowledge-and-photos.md).

## Pipelines

| Pipeline | Starts | Used for |
| --- | --- | --- |
| General | Model router, tool servers, chat UI | Chat, tools, documents, voice |
| Coding | Model router, then the agent server for one project and session | The coding agent |
| Video | ComfyUI | Its UI and the batch runner |

- Each launcher starts its pipeline from a stopped workbench, reusing what another pipeline already runs. A stop keeps the services another running pipeline still uses and says which.
- The coding and video pipelines refuse each other: both need the whole card. The general pipeline runs beside either, but nothing stops its router from loading a model while ComfyUI renders, so chat isn't used then (a rule for the owner, not enforced).
- Details of the launchers: [`launchers.md`](launchers.md).

## Roles and profiles

The router maps role names to models, one profile per hardware state, chosen at start by detecting the GPU:

| | Discrete GPU present | Integrated GPU only |
| --- | --- | --- |
| Build | llama.cpp CUDA; another engine for a candidate where it serves the same API | llama.cpp Vulkan, pinned to the integrated GPU |
| `chat` | Vision model, long context | The same model, shorter context |
| `coder` | One of the profile's coder candidates, long context, compact cache | A candidate that runs there, short context |
| `embed` | Small embedding model, on demand | The same |
| Coder candidates | Marked in the profile; the coding launcher moves `coder` among them | The same, fewer |

The large models share one swap group, so only one is loaded at a time; the embedding model sits outside it, loaded on the first request and unloaded when idle. A profile change takes effect at the router's next start. Which models, sizes and contexts: [`../1-hardware/reference-build.md`](../1-hardware/reference-build.md).

## Where files live

Everything is under one root folder on a drive with real permissions. It is described here by area; your agent chooses the names.

| Area | Holds | Service account | Agent account |
| --- | --- | --- | --- |
| Launcher | Entry points, their library, the scripts the scheduled actions run, the data files (services, tasks, permissions) | read and execute | none |
| Runtimes and binaries | uv, the Python builds, a portable shell for the accounts' tasks, llama.cpp builds, another engine's release, the router, the agent program and its search tool | read and execute | read and execute on the agent program, its search tool and the portable shell only |
| Module environments | One folder per module and version: its project file, lockfile, environment and, for the workbench's own servers, its code | read and execute | none |
| Models and knowledge | Model folders and the Wikipedia file, each folder with a checksum file | read and execute | none |
| Profiles | The router's configuration per hardware state | read and execute | none |
| Manifest | Every artefact with version, source and checksum | read | none |
| State | The services' databases, indexes, caches, temp, logs and process records; keys and passwords | write; read on the keys and the caches it only reads | none |
| Owner tree | Inside state: the owner's processes' temp, application data and caches; the scripts' own logs and results | none | none |
| Online secrets | Secrets used only while provisioning (a download token) | none | none |
| Workspace | Inputs, outputs, photos, voice references, video jobs and workflows | write on the outputs and the video tool's folder; read on the rest | none |
| Code copies | One folder per project the agent works on | none | write on one project while its server runs |
| Agent state | The agent's task scripts, written per run; per project, the agent's config (read-only to it) and data | none | read and execute its task scripts; read the config and write the data while its server runs |
| Backups | Snapshots of the workbench's own data and configuration | write | none |
| Change tracking | The repository's metadata and the editor's settings | none | none |

The rules behind each cell are in [`isolation.md`](isolation.md).

## Change tracking

The whole root is one git repository, managed from the owner's account.

- **It tracks what defines the workbench:** the launcher, the profiles, the manifest, the modules' own files (not their environments), the editor settings, the code copies and the video workflows. Models, state, secrets, outputs and backups stay out, through a whitelist kept inside the repository's own metadata, where it shares the metadata's protection.
- **Byte for byte.** No line-ending conversion, so a diff shows exactly what gets copied out.
- **Commit after every change.** After the services have run, `git status` must show nothing new; anything that does is something writing where it shouldn't.
- **The owner's editor and git see every change** the agent makes in a code copy, which is how its work is reviewed ([`../3-capabilities/coding-agent.md`](../3-capabilities/coding-agent.md)).

## Snapshots

Each stop of the general pipeline zips the workbench's own data and configuration into the backups area, keeping the newest seven: state without temp files, logs, process records and the GPU kernel cache; the profiles, the launcher and the manifest; the modules' own files. Left out: models and environments (re-creatable from the manifest and the lockfiles), the agent's state, the owner tree and the online secrets (closed to the service account that takes the snapshot). Snapshots share the drive, so copy them elsewhere now and then.
