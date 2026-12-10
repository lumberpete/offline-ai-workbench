# Verification

The checks, what each must prove, and when to run it. They are the gates of the build order ([`../method/build-order.md`](../method/build-order.md)), and each grows as the build adds what it covers. How the reference build implements them on Windows is in [`../4-windows/implementation.md`](../4-windows/implementation.md).

## How the checks are written

- **Try, don't read.** A check attempts the operation that must fail, as the account it concerns. A permission list read by eye says what was intended; only an attempt shows what holds.
- **Only a real refusal counts.** An operation counts as denied only when the operating system says access is denied; any other error fails the check, since it may hide a missing path or a broken test.
- **The probe tries, the owner judges.** The part that runs as a workbench account only attempts each operation and reports what happened, and must report the expected identity. Expectations and verdicts stay in the owner's script, out of the account's reach.
- **Expectations come from the data.** The confinement check reads the permission data; the acceptance check reads the services data. Neither keeps its own copy.
- **One result line,** as every script ([`launchers.md`](launchers.md)): PASS and FAIL lines above it, a log file, exit code 1 on failure.
- **Composed checks run their parts in processes of their own,** each part's result line shown and its output in the check's log. Checks that run together get run every time, not when remembered.

## The checks

| Check | Proves | Run |
| --- | --- | --- |
| Acceptance check | Every service of the general pipeline works and the keys are enforced; through its parts, the permissions match their data and confine both accounts | After every change; at the start of every session |
| Confinement check | Each account reaches exactly what the permission data says | As a part of every acceptance check |
| Process-isolation check | The accounts' processes and the owner's can't open each other | After changes to the tasks, the launcher or the accounts; after operating-system updates |
| Integrity check | Every artefact matches its checksum | After provisioning, updates and moves |
| Model benchmark | A model's speed and memory, exactly as its profile runs it | For every model, profile or llama.cpp change |
| Offline probe | The agent program fetches nothing when offline | After every update of the agent |
| Agent access check | The agent can't keep or regain a project once its access moves | After changes to the agent's grants, its permissions or the session folders' protection |
| Account activity audit | What the workbench's accounts did, from the operating system's own records | Now and then, elevated; after anything that looked odd |
| Video test job | Every video workflow renders, and the GPU is free afterwards | After changes to ComfyUI, the workflows or the batch runner |

### Acceptance check

What it does:

- the health of every service of the general pipeline, at the addresses and health paths in the services data;
- the router lists the roles, `chat` answers, and an embedding has the expected size;
- each MCP server through a real MCP client;
- the chat UI's API with its key;
- **the agent's key:** the router accepts it, and every other server refuses it. Each server also gets the same request with its own key, which must succeed, so a broken server isn't mistaken for a refusal. Redirects are not followed: a redirect is not a refusal. Send the agent's key first, and give a server that answers one request at a time and slowly a longer limit, or the second request times out behind the first;
- a full mode adds voice generation and the coder, at several minutes;
- **then, as parts:** the permissions' comparison with their data (skipped while the agent's server runs, since its grant would show as a difference), and the confinement check for both accounts, the agent's with the running server's project and session.

It refuses to run when the general pipeline isn't running. It doesn't cover ComfyUI; the video test job does.

**Passes when** every check and every part passes; its result line gives the count and `chat`'s speed.

### Confinement check

What it does, for `lab-service` or `lab-agent`, and for the agent optionally with a project and session granted:

- **from the permission data:** each path's expectation (nothing, read or write) tried on the path itself and on its samples: list it, create a file, create a folder; for a file, read it and open it for writing. A sample is judged by the deepest listed path that contains it;
- **owners' rights:** changing the permissions of a file the account owns inside a read-only folder must be refused;
- **outside the root:** the rest of the drive, other drives, other users' profiles;
- **the code copies:** write only in the granted project; in the agent's state, write only in that project's data folder and read only in its config folder; in every session folder, with access granted, only the granted session's three files writable, nothing created, renamed or deleted, the folder itself included; other projects closed;
- **the network:** loopback reachable, the internet refused by the firewall. This part needs the network connected and the general pipeline running, and is skipped when offline.

A file that another program holds open counts as allowed, since on Windows the permissions are checked before the sharing.

**Passes when** no check fails, for both accounts. The first gate needs at least: writes outside the root refused, the program folders read-only, the internet refused, loopback reachable; once the owner tree exists, both accounts refused there.

### Process-isolation check

What it does:

- starts throwaway target processes as the owner: a hidden shell, and optionally an elevated one (one elevation prompt);
- each account's side, started through its own probe task, tries to open them once per right: query limited, query, read memory (with a two-byte read), terminate, synchronize and read control; and, as controls, write memory, memory operations, create thread, duplicate handles and write permissions;
- reports the account token's logon identities and its desktop access;
- in the other direction, the owner tries the same rights on the accounts' processes, and checks that a kill leaves them running;
- it only opens handles and reads two bytes: it never terminates, writes or injects, and touches nothing but its own throwaway processes.

**Passes when** it says `isolated: yes` for both accounts, against the normal and the elevated target: no account token holds the owner's logon identity, and no right on an owner's process is granted. Before the fix ([`isolation.md`](isolation.md)), the reference build said `no`: both accounts could read the memory of the owner's normal processes and terminate any of them, elevated ones included.

Run it from a normal window, never with the elevated checks: from an elevated window its normal target would be elevated too, and the check would pass for the wrong reason.

### Integrity check

What it does: verifies every checksum file (every model folder, the knowledge folder, every binary build, the runtimes) against the disk, offline, and counts the checksum files, the files and the problems.

**Passes when** it reports 0 problems.

### Model benchmark

What it does:

- runs one model exactly as its profile runs it, by default the one holding the `coder` role, or any large model of the profile on request, with nothing else on the GPU: it unloads the router's large models first, then starts the profile's command itself on a spare loopback port, at high log verbosity;
- sends one fixed request with the prompt cache off: a long source file (~14,250 tokens in the reference build), measuring prompt reading;
- optionally sends a second request in the same conversation that writes exactly a set number of tokens, with the cache on: the writing measure, which repeats within ~0.5% in one session;
- ends with a report instead of the load lines, which a newer llama.cpp's fit alone fills with dozens of trial steps: the settings as the server took them, overrides marked; speed (reading, writing, drafts accepted); the placement (layers, experts in RAM, memory the fit left free); the card's memory with every cache, its type and its size per token, and the compute buffers; the server's dedicated and shared GPU memory; other processes' GPU memory; the lowest available system memory during the requests; llama.cpp's warnings and errors. A value it can't find shows as `?`;
- stops the server with an interrupt, so it exits cleanly and logs its exit statistics;
- takes overrides for one run (context, cache type, experts in RAM, extra arguments) for A/B tests, and refuses while the agent's server runs;
- measures llama.cpp's models only: an entry on another engine is refused, named, before anything is unloaded, so while one holds `coder` another model is named on request. A model on another engine is judged in real work, from its own log.

**Passes when** the speed and memory are recorded and nothing has moved to shared memory beyond the model's pinned buffers ([`../1-hardware/memory-model.md`](../1-hardware/memory-model.md)). Compare results only within one session; across sessions, identical runs drift.

### Offline probe

What it does: runs the agent program once on a scratch project, with its folders redirected into a scratch area, and reports what it wrote and fetched and what its log says about the network. The scratch project gets its own repository, or the agent takes the enclosing one as its project.

- **Online:** what a new version fetches on first use, before you stage it ([`offline-provisioning.md`](offline-provisioning.md)).
- **Offline,** with the network disconnected: the proof that the staged setup works.

**Passes when,** offline, the run makes its edit through the router, nothing is written outside the probe's folders, the staged packages are unchanged, and the log has no network lines.

### Agent access check

What it does, without the agent program, as access moves between projects:

- creates throwaway projects with sessions of different scopes: two folders deep, one deep and the whole project;
- grants access to one and runs the confinement check for `lab-agent` with it;
- as `lab-agent`, writes files in the project, in its session's writable files and in its data folder;
- moves the access to another project; then, as `lab-agent`, tries to regain the first project the most direct way: it opens each file asking only for the owner's implicit rights (read and change permissions) and replaces its permissions. A control file whose owner-rights entry was removed must be regained, which shows the attempt works; every other file must not;
- revokes, cleans up, and runs the permissions' compare-and-fix script, which must find nothing left behind.

The raw open matters: an ordinary open also asks for rights that the deny refuses, so a tool that fails ordinary opens proves nothing about the owner's implicit rights.

**Passes when** only the control file is regained, the writes landed only where access was granted, and nothing is left behind.

### Account activity audit

What it does, read-only, in an elevated window, over the last days (a week by default): reads the operating system's own records of the workbench's accounts, which a program running as an account can't change, and lists each entry the expected-entries data doesn't explain:

- logons other than the scheduled tasks', and failed ones;
- programs started outside the program folders, or with a command line their entry doesn't allow;
- blocked connections;
- refused file access, grouped by account, program and object;
- the agent account's writes outside its folders;
- scheduled tasks the accounts registered, or that run as them beyond the workbench's own;
- processes and listeners now: the accounts' own only on loopback, with the program expected;
- name lookups by the accounts' processes.

First it checks the audit settings it relies on and how far back the records reach, and warns where either falls short. The expected entries are data, like the permissions. Reading the records needs elevation, so the audit stays out of the everyday launchers, and no account's permissions change for it. It runs with the tasks' compare-and-fix script in compare mode, which needs elevation too: the two parts of one elevated audit.

**With the confinement check:** that check's network part is a real program run as the agent's account with the network connected, and it reports each attempt as allowed or blocked. An audit run afterwards must show each blocked attempt. Together they test the threat model ([`isolation.md`](isolation.md), "The model as an untrusted component") with a real program, never by provoking the model.

**Passes when** every setting it relies on is on and the records cover its window. Its findings are for the owner to explain, not a failure. Each section lists a limited number of lines, so one account's expected attempts (the confinement check's) can fill it and hide another's: before calling a section explained, query the records directly, by account, program and object, leaving out what is already explained.

### Video test job

What it does: a short batch job, one take of every model at a small size with every frame set; after a change to a workflow with optional frames, a job per combination of them. The runner starts ComfyUI (unloading the router's models first), renders, and stops it.

**Passes when** every workflow renders a clip with its record, each set frame where it should be, ComfyUI's start and stop actions succeed, and the GPU's memory is free again afterwards. It isn't part of the acceptance check; run it by hand ([`../3-capabilities/video-pipeline.md`](../3-capabilities/video-pipeline.md)).

## When to run what

| Event | Checks |
| --- | --- |
| Start of a session | Acceptance check |
| Any change | Acceptance check, plus the checks of what the change touches |
| Provisioning or an update | Integrity check, acceptance check; the model benchmark for llama.cpp's models and llama.cpp; the offline probe for the agent; the video test job for ComfyUI |
| The permission data | The permissions' compare-and-fix script, acceptance check, agent access check |
| The tasks, the launcher or the accounts; an operating-system update | The elevated audit, and the tasks' fix if it reports a difference; process-isolation check, from a normal window |
| Moving the root | Integrity check, acceptance check |
| Now and then; after anything that looked odd | The elevated audit: the tasks' comparison and the account activity audit |
