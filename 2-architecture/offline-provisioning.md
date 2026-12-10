# Offline provisioning

How artefacts get in while the network stays out. The workbench has two modes: **running**, offline, with nothing downloading and the firewall closed to its accounts; and **provisioning**, a separate step the owner runs online to add or update something. Windows specifics are in [`../4-windows/implementation.md`](../4-windows/implementation.md) and [`../4-windows/gotchas-components.md`](../4-windows/gotchas-components.md).

## Running offline

- The environment block that every script loads switches the components' offline modes on (the model hub client, uv, the chat UI), turns telemetry and update checks off, and redirects caches into state (below).
- The firewall blocks both workbench accounts from everything but loopback ([`isolation.md`](isolation.md)), so a component that still tries to fetch something fails, visibly, instead of changing under you.

## Provisioning

Always under the **owner's** account: the workbench's accounts have no network, and the program folders are read-only to them.

1. Connect the network.
2. Run each provisioning step as a script that sets the environment block, with its online switch, in its own process; nothing is loaded into the terminal ([`launchers.md`](launchers.md), "Script pattern").
3. Add or update the artefact:
   - **Python packages:** rebuild the module's environment from its full dependency list, which rewrites its project file and lockfile. Read the module's current pins and overrides first. Restrict the resolver to the platform (uv's `environments` and `required-environments`), so a version without a wheel for your platform is rejected at resolve time instead of failing later.
   - **Models:** a pinned, resumable download, fixed to a repository commit and verified against the repository's checksums. For a gated repository, accept its licence, store a fine-grained read-only token once, encrypted to the owner, and pass it to the download tool on standard input, never on the command line. A repository may hold a fork's files at its root and the mainline llama.cpp files in a subfolder under another extension (`.gguf_file`, loading once renamed `.gguf`); its README names the build they need. When the download tool can't pin, pin through the URL: `resolve/<commit>/<path>`.
   - **Binaries:** download, check the SHA-256 against the publisher's own digest (the release's asset digest or checksum file), extract.
4. Record the artefact in the manifest (version, source, checksum) and write its folder's checksum file.
5. Disconnect. Restart through the launcher; run the acceptance check, which runs the confinement checks as parts ([`verification.md`](verification.md)).

## First-use downloads

Many components fetch something the first time they run. Find out what before going offline:

- **Run each module once online** and look at what it wrote. In the reference build: the chat UI cached a default embedding model (deleted once `embed` replaced it), a tokenizer cached its data, and a voice engine's text segmenter would have downloaded into the home folder unless its own environment variable pointed it elsewhere.
- **The coding agent** (OpenCode 1.19.5) fetched three things on first use: its model catalogue, ripgrep from GitHub when none was on the path, and a background package install into its config folder. Offline, it runs with its catalogue fetch, update check, sharing and language-server downloads switched off, only the workbench's provider enabled and its hosted provider disabled (which otherwise loads free models without a key), ripgrep from the runtimes on its path, and its config folder staged with those packages and read-only to it.
- **Its terminal client** downloads syntax-highlighting parsers at runtime, the first time it shows code in a language; the firewall rule on the agent's program file blocks that ([`isolation.md`](isolation.md)).
- **The offline probe** makes this a check: run the agent once on a scratch project online to see what a new version fetches, then with the network disconnected to show it fetches and attempts nothing. Rerun it after every update of the agent.

## Caches, temp and keys

- **Into state, or the owner tree for the owner's processes** ([`isolation.md`](isolation.md), "The owner's own tree"): temp, the application-data folders, the model hub's cache, PyTorch, the XDG folders, tokenizer data, plotting caches, the GPU kernel cache, the text segmenter, the JIT compiler's cache. Any library cache that defaults to a program folder must be redirected, or it fails or hangs for the service account.
- **Into the runtimes:** the package caches and the Python builds. They are only named there, not created, because the runtimes are read-only to the service account; uv and pip create them when the owner provisions.
- **Out of the environment:** variables the owner's shell sets that point into the owner's profile, such as certificate-path overrides. Inherited by a service, one broke TLS setup, and every MCP connection from the chat UI failed with "Permission denied", even to plain-HTTP servers ([`../4-windows/gotchas-components.md`](../4-windows/gotchas-components.md)).
- **Keys** are created by the environment block on its first load, under the owner's account: their folder is read-only to the service account, and a key missing there stops the service's environment with an error naming it.
- **A cache the services only read** (the model hub's, tokenizer data, the text segmenter's) is read-only to the service account: fill it under the owner's account with its state folder named, since the owner's environment points those caches into the owner tree.

## The manifest and checksums

- **The manifest** lists every artefact: its version, its source (repository and commit, or the release's address) and its checksum. It changes with every provisioning change and is tracked in the repository.
- **A checksum file** sits in every model folder, the knowledge folder, every binary build and the runtimes. The integrity check verifies every one of them against the disk.
- **A module's lockfile** is its environment's manifest: with the package cache present, the environment rebuilds offline.

## Updates

- **A piece of work of its own,** after a review of what changed (security fixes, changes that touch the build), at versions pinned then. Releases that come out during the work aren't taken.
- **Host and runtimes first, llama.cpp last,** accepted on an A/B against the old build in the same session: the model benchmark docked; on the integrated GPU, llama.cpp's own benchmark with the builds alternated after a warm-up run, because the machine slows down under load. Identical runs vary too much for comparisons across sessions.
- **llama.cpp's versions cover its C API only.** Command-line flags and server behaviour can change in any build, so the profiles are the check after an update. A model's GPU support can also come after the newest versioned release, so check that a build has the model's CUDA kernels, not only its architecture: Inkling 2 Mini's attention bias runs on the GPU from b12847, while v1.1.0 (b12774) has no CUDA kernel for it and would move that attention off the GPU.
- **A new binary's first checks** (version, devices) run as the service account, not as the owner, so nothing new runs with the owner's rights before it is accepted.
- **Rollback is a rename.** A folder that profiles, tasks or checksum files name keeps its name, and the old copy is renamed beside it; a module gets a new version folder. The old copies stay until the work's gate, then the owner deletes them. Before deleting a folder, check that no sample in the permission data lies in it, or the confinement check fails.
- **Hidden dependencies.** The chat UI copies its static files into its own package folder at every start, which fails in a read-only program folder; each new version gets them copied in by hand. Its database migrations run at its first start, so keep a copy of the newest snapshot outside the rotation until the update has passed.
- **The coding agent:** a new version needs its firewall rule for the new program path, its online probe first (the rule would block the probe), its configuration keys checked against that version's source, and its prompts re-derived from the new built-in prompt.
- **ComfyUI:** clone the release tag, check the commit against the tag, remove its repository metadata; rebuild the environment from ComfyUI's requirements in full plus the matching PyTorch build; precompile; start it offline as the service account, check its log for import errors and run a short job with each workflow. Custom nodes stay out unless a job needs one: then pinned to a commit, reviewed for network calls, downloads, subprocesses and `eval`, and kept inside the module; never a node manager that installs at runtime.
- **Another engine** behind the router, for a candidate: the router starts any command that serves the same API, so nothing else changes. Review the release in its tag's source, not only in its docs, which can lag the releases (flags removed, settings missing from the reference): network code paths, the files it writes and the settings that place them, its health path, its process tree, what it needs from the driver. Where a release publishes no checksum file, check the archive against the release page's asset digest. An archive without the CUDA libraries it links takes them from the vendor's runtime wheels in a module environment of its own, whose library folder goes first on the path in the model entry's environment; its Python server runs on that environment too, named on its command line, so nothing is created inside the read-only release folder. Precompile its Python, and the Python runtime's standard library ([`../4-windows/gotchas-components.md`](../4-windows/gotchas-components.md)); review its Python like a ComfyUI custom node. Then, as the service account through the router: first a scripted engine without a model, if it has one, to see the server layer, its writes and its lookups; then the model, with one request; then the requests the agent depends on ([`../3-capabilities/coding-agent.md`](../3-capabilities/coding-agent.md), "Choosing the coder").
- **New models:** download the candidates, add them to the profile under their own IDs, measure each with the model benchmark (llama.cpp's; a model on another engine by its own log, in real work), judge quality in real work, then move the role names and delete the losers.

## Moves and repairs

- **Environments record absolute paths,** and so do their console launchers. After moving the root (on Windows, also after a change of drive letter), rebuild every environment offline from its lockfile; the reference build's move rebuilt all eight from the copied cache without a download. Then re-grant the root, reapply the drive's deny, point the agent program's firewall rule at the new path, and check the scheduled actions.
- **Copy without the environments.** uv hardlinks packages from its cache on the same volume, and a copy breaks the sharing; rebuild instead.
- **A rebuild deletes each environment whole,** and with it whatever was added by hand after a build (the chat UI's static files, precompiled bytecode). Redo those steps afterwards.
