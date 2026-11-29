# Build order

The order that follows from the design: confinement before anything runs in it, one model before many, the general pipeline before the specialised ones. Each item is a piece of work of its own, with its own plan, and ends at a gate: the checks that must pass before the next one starts. The checks are described in [`../2-architecture/verification.md`](../2-architecture/verification.md); each grows as the build adds what it covers.

Adapt the order to the owner's priorities, but keep the first four items first: everything after them assumes the confinement is in place and tested.

## 1. Specification and host

- The interview ([`../AGENT-BRIEF.md`](../AGENT-BRIEF.md)), the owner's specification drafted from [`templates/specification.md`](templates/specification.md), and the decision log seeded with the rules the owner adopts.
- A thin host: the operating system, the GPU driver, git, an editor with a diff view, a browser. Everything else will live in the workbench's root folder.
- The root folder on a drive with real permissions (not FAT or exFAT), under change tracking from the first file.

**Gate:** the owner has agreed the specification; the root exists and git tracks it.

## 2. Accounts and confinement

- A service account (`lab-service` in these documents) for everything the workbench runs.
- Deny by default: the account may write only inside the root; the rest of the drive, other drives and the owner's profile are closed; program folders are read-only to it.
- The firewall blocks the account from every address except loopback.
- Secrets are encrypted to the owner's account and machine.
- The permission model written down as data, with a script that compares the disk with it and prints or applies the fixes ([`../2-architecture/isolation.md`](../2-architecture/isolation.md)).

**Gate:** the confinement check passes for `lab-service`: writes outside the root refused, program folders read-only, internet refused, loopback reachable.

## 3. Process isolation

- The long-running processes start as the account in a logon session of their own, out of reach of the owner's processes and desktop (on Windows, through scheduled tasks; [`../4-windows/implementation.md`](../4-windows/implementation.md)).
- Start and stop actions are fixed definitions, kept as data like the permissions.

**Gate:** the process-isolation check reports isolated in both directions.

## 4. Runtime base and provisioning

- Pinned runtimes (Python through uv, a portable shell for the account's tasks), each module in its own environment built from a lockfile.
- The environment block every script loads: caches and temp folders redirected into the root, offline switches on, keys created.
- Provisioning tooling: pinned, resumable, checksum-verified downloads, run by the owner online; the manifest; a checksum file per model folder.

**Gate:** the integrity check passes; a module environment rebuilds offline from its lockfile.

## 5. Model serving and the general launcher

- llama.cpp builds for the hardware profiles, a model router in front of them, consumers asking for role names (`chat`, `coder`, `embed`), one profile per hardware state.
- The first model, `chat`, sized to the card ([`../1-hardware/sizing-your-own.md`](../1-hardware/sizing-your-own.md)).
- The general launcher: start, stop, status, one result line; services through the account's tasks; snapshots of the workbench's own data on stop.

**Gate:** the acceptance check passes (router health, roles listed, `chat` answers, keys enforced); the model benchmark records speed and memory, with nothing moved out of VRAM.

## 6. Chat UI and documents

- The chat UI on loopback with its key, connected to the router; embeddings for document collections, with the embedding model loaded only on demand.

**Gate:** the acceptance check, extended to the UI's health, its API with a key, and the embedding size.

## 7. Tools

- Offline Wikipedia and photo tools as MCP servers on loopback, each with the key, each accepting paths only inside the workbench.

**Gate:** the acceptance check, extended to each MCP server through a real MCP client; the confinement check rerun.

## 8. Coding agent

- A second account (`lab-agent`) with no access by default, its own firewall block, and a block on the agent program itself for any account.
- Per-run grants: one project copy, and the session files it may write; everything taken back at stop.
- The agent configured offline, with no shell and no code execution; session files and the `/job*` commands ([`../3-capabilities/coding-agent.md`](../3-capabilities/coding-agent.md)).

**Gate:** the offline probe of the agent program passes with the network off; the confinement check passes for `lab-agent` with a project granted; the agent access check passes as access moves between projects; the acceptance check confirms the agent's key opens only the model router; a first real job runs from `/jobstart` to `/jobend`.

## 9. Video generation

- ComfyUI on demand, as `lab-service`, native nodes only; workflows exported in its API format; the batch runner and job files ([`../3-capabilities/video-pipeline.md`](../3-capabilities/video-pipeline.md)).
- The GPU handed over: language models unloaded first, and a refusal to start while something else holds GPU memory.

**Gate:** a video test job renders every workflow; the GPU's memory is free again after stop.

## 10. Optional and ongoing

- Voice generation, as its own module, its GPU work in a worker process that exits afterwards.
- Updates as pieces of work of their own, at versions pinned after a review; the old copy kept until the gate.
- Copying snapshots off the machine.

**Gate per update:** the checks of everything the update touches, plus the integrity check.
