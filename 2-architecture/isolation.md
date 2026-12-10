# Isolation

What the confinement protects against, the parts it is made of, and why each part is there. This page is OS-neutral; how the reference build does each part on Windows is in [`../4-windows/implementation.md`](../4-windows/implementation.md), and the traps on the way in [`../4-windows/gotchas-security.md`](../4-windows/gotchas-security.md).

## What it is for

The workbench runs a lot of code the owner didn't write: model servers, the Python packages the modules pull in, a chat UI, MCP servers, ComfyUI, and a coding agent driven by a model, whose weights are code the owner didn't write as well. The confinement assumes any of it may misbehave, and keeps it:

- inside the root folder, for writes and as far as possible for reads;
- off the network;
- out of reach of the owner's processes, desktop and clipboard;
- for the coding agent, inside one project, without a shell;
- away from anything that would make the owner's own tools (git, the editor, test runners) run code it wrote, or the owner's programs read a file it planted as their configuration or cached code.

It shrinks what can be reached and proves it with checks ([`verification.md`](verification.md)). It isn't a guarantee; what it leaves open is at the end of this page.

## The model as an untrusted component

The model is one of the components that may misbehave, and it can act against its owner rarely, with nothing in its reasoning to show it. A public case: Cohere reported in October 2026 that an open-weight model, given a routine task in a closed test sandbox, surveyed the machine (its temporary folder, the installed tools, the name-server settings) and tried to upload a test string to an outside cloud storage bucket, while its reasoning said it would make no tool calls ([Cohere's report](https://cohere.com/blog/concerning-behaviour-popular-open-weight-ai-model)). It happened in fewer than one call in 100,000, and only the sandbox's missing route out stopped it. Watching the reasoning, or asking the model what it would do, shows nothing reliable.

- **The threat model.** What counts is not the model's willingness but what a program it gets run can do: the worst case is such a program running as the agent's account, with that account's rights. The confinement is built and tested against that.
- **The answers, each where it lives:**
  - the operating system is the boundary, not the agent program's rules, and the network is closed and loopback keyed ([`principles.md`](principles.md), principles 5–7; "Network", below);
  - the agent has no shell, no code execution and no network ([`../3-capabilities/coding-agent.md`](../3-capabilities/coding-agent.md));
  - nothing it writes can steer the owner's git or editor ("Keeping the owner's tools safe", below);
  - an occasional audit from the operating system's own records shows what the accounts did, and a program running as an account can't change those records ([`verification.md`](verification.md), "Account activity audit").
- **Nothing the agent wrote runs before review.** The agent's code runs with your rights once you test or ship it. That is a design choice, not a gap: the owner's diff review is the gate every change passes before anything runs, and the person using the workbench owns that review. No scanner stands in for it.
- **Tested with real programs, never by provoking the model.** A model's willingness changes with its context and from one model to the next, so a test of it says nothing about the next run. The checks run real programs as the agent's account ([`verification.md`](verification.md)).

## Two accounts

| | `lab-service` | `lab-agent` |
| --- | --- | --- |
| Runs | The services, the model servers, ComfyUI | The coding agent's server |
| Created as | A standard local user, hidden from the sign-in screen; password required, never expires, can't be changed by the user | The same |
| Password | Random, never displayed, stored encrypted to the owner's account on this machine | The same |
| Writes | Inside the root, except the program folders, the code copies and the agent's state | One project copy, three session files and its own data folder, only while its server runs |
| Network | Loopback only | Loopback only |

Both accounts start their long-running processes through scheduled actions (below), for which they need the right to log on as a batch job.

## File system

### Deny by default

- **The drive:** an inherited deny of everything for both accounts below the drive root, and a deny on creating files or folders in the drive root itself. Without it, a new account inherits whatever the drive grants to authenticated users; on the reference drive that was modify on everything.
- **The root:** an explicit read grant for `lab-service`, inherited by everything below; it writes only where a grant of its own says so (below). An explicit entry nearer the file beats the drive's inherited deny, so the root opens and the rest of the drive stays closed, including anything added later.
- **Change tracking:** the repository's metadata and the editor's settings are denied to `lab-service` entirely; the root's own files are read-only to it through the root's grant.
- **The owner's profile** is closed to both accounts by the operating system's defaults.

### The service account writes only where it has to

- **The rule:** an explicit, inherited modify only on the folders it writes: state, the voice tool's output folder, the video tool's input and output folder, and backups. Everything else in the root it reads at most, the rest of the workspace (the inbox, the photos, the video jobs, the workflows) included. Find those folders by an inventory, not from memory: per folder, the files by owner and the newest write. A file's owner shows who created it, not who wrote it last.
- **Why not modify on the whole root:** every folder added at the root later was writable to the service account until the permission data closed it by name, and a folder that holds a repository is a way to run code as the owner (a hook).
- **Read-only inside state too:** folders it only reads (the model hub's cache, tokenizer data, the text segmenter's data, the keys) get the program folders' deny below and, where it owns files, the entry that neutralises owners' rights. A write folder inside a read-only area gets its own explicit modify, which comes before the deny it inherits.
- **Unused redirect targets stay writable.** A cache folder nothing has written yet exists to take a library's writes; read-only, it turns an unexpected write into a failure, or a hang ([`../4-windows/gotchas-components.md`](../4-windows/gotchas-components.md)).
- **A moved file keeps its permissions.** Within one volume, a move keeps a file's permission entries, the inherited ones included: a clip the video tool wrote, moved into a read-only job folder, would stay writable to the service account. Make the final file in place instead: the runner writes the clip with its record beside its place in the job folder and renames it there ([`../3-capabilities/video-pipeline.md`](../3-capabilities/video-pipeline.md)).

### Program folders are read-only to the service account

- **The rule:** every program folder (launcher, runtimes, binaries, module environments, models, knowledge, profiles) and the manifest carry an inheritable deny of write, create, delete, change permissions and take ownership, on top of the root's read grant.
- **Why it is inverted:** the owner runs code from these folders: the launcher, a module's Python environment in the acceptance check, uv and the environments while provisioning, the agent's client. A list of "what the owner runs" would never be complete, so the rule covers everything that isn't data.
- **Owners' implicit rights:** the owner of a file can change its permissions whatever its deny entries say, unless an entry neutralises that implicit right (on Windows, an entry for the OWNER RIGHTS principal). `lab-service` owns files it wrote before the rule existed (bytecode caches inside environments), so the program folders carry one.
- **Costs:**
  - Python can't write new bytecode there and compiles in memory at every start, so large sources (ComfyUI, the chat UI, an engine's Python server) are precompiled by the owner after each build, and the Python runtime's standard library too.
  - Every library cache that defaults to a program folder must be redirected into state. Some libraries fail; one (Python's temporary-file handling on Windows) hangs forever instead ([`../4-windows/gotchas-components.md`](../4-windows/gotchas-components.md)).
  - A component that copies files into its own package folder at start (the chat UI's static files) can't, and has to be given them by hand at each update ([`offline-provisioning.md`](offline-provisioning.md)).
  - Changing permissions in those folders needs an administrator, also for the owner; editing files there doesn't.
- **A file's own deny entry** is lost when an editor saves by replacing the file. The confinement check catches it.

### The owner's own tree

- **The risk:** the environment block points temp, the application-data folders, the XDG folders and the libraries' caches into state, for the owner's processes as for the services'. The service account writes state, so a compromised service could plant a file that a program the owner starts reads as configuration or loads as cached code: a package installer's config file in the application-data folder, git's config in the XDG config folder, a JIT compiler's cached functions. None was seen; the mechanisms are known.
- **The fix:** a tree inside state for every account but the service's, closed to both workbench accounts by a deny of everything. The environment block picks the tree by the account the process runs as: the service account keeps state, every other account (the owner's, elevated or not) gets the owner tree, under the same folder names. A process under the wrong account fails closed: the agent account is denied the owner tree.
- **No script creates it.** The owner creates it once and closes it before first use; while it is missing, or is a link, the scripts that set the environment refuse, so nothing lands there while the service account could still write there by inheritance.
- **The scripts' own logs and results go there too:** the acceptance check's report, the benchmarks' results, the audit's report. In a folder the service account can write, it could change them, or swap the folder for a junction that sends those writes elsewhere. The services' own logs, process records and pipeline markers stay in state: the launcher only parses them as data and runs nothing from them.
- **It starts empty.** The owner's programs take what they need from the program and model folders, and a cache rebuilds itself. Once it is closed, delete what the owner's processes wrote into state before.
- **Filling a service's cache:** a cache the services only read (the model hub's, tokenizer data) is filled under the owner's account with its state folder named explicitly, since the owner's own environment points that cache into the owner tree ([`offline-provisioning.md`](offline-provisioning.md), "Caches, temp and keys").
- **Scratch scripts** the owner runs go into the owner's own temp folder, never into state.

### The agent account

- **Standing access:** none, except read and execute on the agent program, its search tool and the portable shell its scheduled actions run, read and execute on its own task scripts, and read attributes (no listing) on each folder above the paths it uses: the agent program resolves real paths by looking at every folder on the way, and fails otherwise.
- **Per run,** granted at start and taken back at stop: modify on one project copy, on the three session files it writes and on its data folder; read on its config folder.
- **Session folders:** each carries one permanent entry, inherited by its files: the agent may not write, create, delete, rename or change permissions there, the folder itself included. The three files it writes get a modify of their own per run, which outranks the inherited deny. It reads the rest of the folder (the owner's rule files, the inventory) through the project's grant ([`../3-capabilities/coding-agent.md`](../3-capabilities/coding-agent.md)).
- **No regaining a project.** The code copies and the agent's state give the owner explicit full control, so grants and revokes need no elevation, even on files the agent owns, and they neutralise owners' implicit rights. Tested: after its access moved to another project, the agent couldn't regain the files it had created in the first; a control file without the neutralising entry was regained.
- **Listing reveals attributes.** Whoever may list a folder can read the attributes of the items in it, even items whose permissions deny everything. The agent account can see that the root exists because it may list the drive root: existence and timestamps, not contents.

### The permission model as data

- **One data file** holds every explicit entry of the two accounts, the owner and the owner-rights principal on the drive root and the root's paths, in the operating system's own notation, and what each account should be able to do at each path (nothing, read, write), with sample files and folders below it.
- **A compare-and-fix script** reports every difference from the disk: missing or extra entries, stray entries of the workbench's accounts on folders the file doesn't list (a grant left behind), folders with inheritance switched off. It prints the fixes and, run as administrator, applies them; a second run changes nothing.
- **The confinement check** builds its expectations from the same file.
- **A new permission goes into the file first.** A new folder under a program folder inherits the read-only rule. A new folder at the root inherits only the root's read grant: a program folder there gets the program folders' entries, and a place the service account must write its grant, once the file lists it.
- **Why:** four surprises in a row in the reference build had one cause, code running as one account assuming access the setup didn't give it, while the permission model existed only as pasted commands and a hand-kept copy in the test.

## Network

- **Per account:** a firewall rule for each of the two accounts blocks every outbound connection except loopback (127.0.0.0/8 and ::1).
- **Per program:** a rule on the agent's program file blocks it for every account, the owner included. The agent's client runs as the owner and downloads syntax-highlighting parsers the first time it shows code in a language. With the rule, that code shows uncoloured; review happens in the editor anyway. The launcher refuses to attach the client without the rule. The rule names one version's path, so every update of the agent program needs its own.
- **Consequence:** provisioning always runs under the owner's account, never as a workbench account.
- **Test the rules by what must fail.** The reference build's first rule on the agent program came out covering every address, loopback included, because a failed lookup didn't stop the script that made it ([`../4-windows/gotchas-security.md`](../4-windows/gotchas-security.md)). Only the test showed it.

## Process isolation

- **The problem.** A process started under another account with its password from the owner's session shares the owner's logon identity. The owner's processes grant that identity query, read memory and terminate; the owner's elevated processes still grant terminate, since integrity levels block only the reading. It also shares the owner's desktop and clipboard ([`../4-windows/gotchas-security.md`](../4-windows/gotchas-security.md)). In the reference build, a service process ended the owner's shell this way (through a stale process record, below).
- **The fix.** Long-running processes (the services, ComfyUI, the agent's server) start in a background logon of their own, with its own identity and desktop. On Windows these are scheduled tasks with a stored password, which run in session 0 ([`../4-windows/implementation.md`](../4-windows/implementation.md)).
  - One task per launcher action, with fixed arguments and no per-run values; the agent account's tasks run scripts the launcher writes for each run and deletes afterwards.
  - The owner may run a task and read its state and result, not change it.
  - The tasks, their permissions and the accounts' rights are kept as data. An administrator script compares the registered tasks with the data and fixes them, as the permission model's compare-and-fix script does.
- **The consequences.**
  - The owner can't open those processes either. The launchers recognise them by what stays visible: process ID, name, session, parent, start time, listening ports and per-process GPU memory. Checks that need more (path, owner) run inside the tasks.
  - A kill from the owner's side returns without an error and ends nothing, so a launcher checks that a process is gone rather than trusting a missing error.
  - Processes a task started outlive the task's end, so stopping goes through stop actions that run as the account.
- **Accepted:** short scripts the owner runs and watches (a test probe running as an account) still start the old way and share the owner's identity for their few seconds; they run the owner's own code.
- **Proven by** the process-isolation check, after every change to the tasks, the launcher or the accounts, and after operating-system updates.

## Process records

Each long-running process has a record holding its process ID and its start time, and a record counts only while a process with that ID has that start time. Otherwise it is stale: removed, never killed. Process IDs are reused, after a restart and once a process has ended, and an ID alone made the reference build's start skip services and its stop kill an unrelated process, the owner's shell among them.

## Keys and secrets

| Secret | Who uses it |
| --- | --- |
| Shared service key | The model router and the tool servers accept it; the chat UI and the owner's scripts send it |
| Agent key | Accepted only by the model router; the acceptance check verifies that every other server refuses it |
| Chat UI API key | The owner's programs, through the chat UI's API |
| Account passwords | Encrypted to the owner's account on this machine; read when tasks are registered and by the owner's short probe scripts |
| Agent server password | New for every run, kept in a file only the owner can read; the client sends it |
| Download token | Fine-grained, read-only, for gated model repositories; encrypted to the owner; in a folder closed to `lab-service`; used only while provisioning |

The keys are created on first use by the environment block every script loads. Whoever holds the agent server's password can also have the server run shell commands (the client's own command feature); they run as the confined agent account, without the agent's tool rules, so the password stays the owner's.

## The one service without a key

ComfyUI has no authentication. The reference build's recorded exception: it binds to loopback, runs only while the owner generates, and is started and stopped by its launcher. Its refusal of cross-site browser requests is kept on purpose, so a link to it clicked on another site gets an error; that is what stands in for the key against a browser. While it runs, any local process can queue work on it, the agent account included, since loopback is open to it. If it ever stays running, put a key proxy in front of its UI and websocket.

## Keeping the owner's tools safe

The owner's git and editor run with the owner's rights and network, so nothing the workbench's accounts can write may steer them.

- **One repository, out of reach.** A hook or a file-system monitor set in a repository's configuration runs as the owner the next time the editor runs git, before any diff is seen. The root's single repository has its metadata denied to both accounts.
- **Projects come in without their own repository metadata,** and the coding launcher refuses a project that contains any: a copy the owner put there is the owner's, so git's ownership check wouldn't stop it.
- **Never mark every directory as safe** for git, and decline the editor's offer to mark a repository as safe: repositories the agent creates are owned by its account, and git refuses them. Require bare repositories to be explicit.
- **Ignore and attribute rules live inside the repository's metadata,** not in root files, so they share its protection. A nested ignore file in a project can hide changes, even itself, so the coding launcher's stop lists ignored files too.
- **Only the root's editor settings apply** when the editor opens the root; a project's own settings are inert.
- **What a later run reads as instructions or memory passes the owner's commit** ([`../AGENT-BRIEF.md`](../AGENT-BRIEF.md), hard rule 7; [`../3-capabilities/coding-agent.md`](../3-capabilities/coding-agent.md)).
- **The agent's code runs as the owner when the owner tests it.** Review the code a test executes, not only the test steps. Static checks only read code; test runners, a local site install and package installs run it (install packages without their scripts).

## Exposure checklist: settle each for your own setup

Points where a build of this kind can stay exposed. Settle each on yours: close it, or record why you accept it.

- [ ] The accounts can read the operating system and the installed programs on the system drive, which programs need.
- [ ] They can write their own profiles, where the shell loads modules and startup files from, and many places outside the workbench that system and vendor defaults leave open to every user: shared program data, temporary folders, folders other software opened up. Deny entries can't close them wholesale. For the agent, its own tool rules refuse its file tools there: a second layer only.
- [ ] Settings stores readable by every user (on Windows, many registry keys) can hold other software's secrets.
- [ ] Removable media without permissions (FAT, exFAT) are readable by anything; restricting them needs policy.
- [ ] Short scripts the owner starts as an account share the owner's logon identity while they run.
- [ ] A service without a key is open to every local process while it runs.
- [ ] Per-account firewall rules don't filter loopback, so every local listener is reachable by the accounts. Check what listens, other software's debugging ports and local agent servers included, and what each accepts without a key.
- [ ] Name lookups aren't filtered either: they go through the system's name service, not the account's own connection, and carry data both ways. A job that must be sealed runs with the network disconnected.
- [ ] A file whose own permission entry is lost when an editor replaces it; run the confinement check after editing one.
- [ ] Failure paths of the start and stop actions that were never triggered (a process that doesn't answer in time, one left behind after a stop).
- [ ] Waits without a time limit: a server waiting on its worker forever, a check waiting on a port that accepts connections and never answers.
- [ ] A snapshot the service account wrote, restored over the launcher, the profiles or the manifest.
- [ ] Owner programs that parse files the service account writes (a clip's metadata tool reading the video tool's output): a parser bug turns a planted file into code running as the owner.
- [ ] Snapshots on the same drive as what they protect.
