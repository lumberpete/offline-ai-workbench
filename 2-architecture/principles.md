# Principles

The design in twelve principles, each with the reason it exists and what it costs. The nine hard rules in [`../AGENT-BRIEF.md`](../AGENT-BRIEF.md) are the ones an agent must not bend without the owner's decision; the principles are the wider shape they come from. When your build departs from one, record it as a decision with its reason.

## Interfaces and roles

**1. Interfaces over implementations.** Models sit behind OpenAI-compatible HTTP APIs; capabilities are MCP servers. Swapping an engine or a model never touches a consumer.
*Why:* models and engines change faster than anything else in the build. The reference build replaced its coding model candidates, added and then removed an optional model, updated llama.cpp and served a coder candidate on a second engine, without changing the chat UI, the tools or the coding agent.

**2. Role names, not model files.** Consumers ask for `chat`, `coder` or `embed`. Each hardware profile maps those roles to a model, a build and a context that suit the hardware present.
*Why:* the same consumers work docked and undocked, and a model change is one edit in a profile.

## Footprint

**3. A thin host.** The host keeps the operating system, the GPU driver, git, an editor with a diff view and a browser. Everything else lives in the workbench's root folder.
*Why:* what lives in the root can be confined, inventoried, backed up and moved as one; the host stays the owner's.

**4. No containers and no pre-bundled stacks.** Native components, each module in its own Python environment built by uv from a lockfile.
*Why:* every piece can be inspected, pinned and replaced on its own, and the operating system's confinement applies to each process directly. *Cost:* environments record absolute paths, so a move means rebuilding them, offline, from their lockfiles ([`offline-provisioning.md`](offline-provisioning.md)).

## Confinement

**5. One root, enforced by the operating system.** The services run as a dedicated account (`lab-service`) that can write only inside the root, and there only where it has to. Its program folders are read-only to that account, and everything else is denied by default ([`isolation.md`](isolation.md)).
*Why:* tool settings are not a boundary. A component's own allow and deny rules are a second layer at best; the operating system's permissions hold whatever the component does. The model counts among those components: it may act against its owner, rarely and without its reasoning showing it ([`isolation.md`](isolation.md), "The model as an untrusted component"). *Cost:* every library cache that defaults to a program folder must be redirected, or it fails, and some libraries hang instead of failing.

**6. Offline, enforced by the operating system.** Nothing downloads at runtime. The firewall blocks the workbench's accounts from every address except loopback, and every artefact is pinned with a checksum in a manifest.
*Why:* a component that tries to fetch something at runtime fails visibly instead of changing silently. *Cost:* provisioning is a separate step, run online under the owner's account.

**7. Localhost only, with keys.** Every service binds to the loopback address and requires a key, and each audience gets its own key: the coding agent's opens only the model router. An exception is a recorded decision that says what makes it acceptable; the reference build has one, ComfyUI, which has no key and runs only while the owner generates.
*Why:* loopback is shared by every process on the machine, the workbench's own accounts included.

**8. Proven, not assumed.** Confinement, process isolation and offline operation are checked by tests that try what must fail ([`verification.md`](verification.md)).
*Why:* a permission list read by eye says what was intended; only an attempt shows what holds. Several of the reference build's gaps were found this way, not by review.

## Running

**9. One launcher per pipeline.** The general workbench (chat and tools), the coding agent and video generation each have their own launcher, which starts only what that pipeline needs, also from a stopped workbench. A service two pipelines use runs once and stops with the last of them; pipelines that can't share the GPU refuse each other ([`launchers.md`](launchers.md)).
*Why:* the owner rarely needs everything at once, and a pipeline that starts only its own services leaves the GPU and RAM to it.

**10. One large model at a time.** The chat or the coding model stays loaded; anything else that needs the GPU (photo indexing, voice, video) unloads it first ([`../1-hardware/memory-model.md`](../1-hardware/memory-model.md)).
*Why:* a card shared between a large model and anything else slows it several times over, without an error.

**11. Every component follows the language of its input.** No language is a default that overrides it. Quality in the owner's languages is a test criterion where language matters (chat, voice); it isn't one for the coding agent, which is judged on its code and its tool calls.
*Why:* many models that are excellent in English are weak in other languages, and a forced default breaks the languages it wasn't set for.

## Records

**12. Tooling, not records; facts once.** The workbench holds tooling only: the projects it is used for, their material and their records stay outside its documents and its repository. Inside, a fact (a port, a version, a permission, a scheduled action) lives in one data file, and the code and the checks read it from there.
*Why:* a fact stated twice drifts. In the reference build, four surprises in a row had one cause: code running as one account assumed access that the permission setup, then kept only as pasted commands, didn't give it. Written down as data, the same model drives the setup, the comparison and the test.
