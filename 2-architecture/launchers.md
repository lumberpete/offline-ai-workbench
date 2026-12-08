# Launchers

How the launchers and the scripts around them are shaped. The design came out of a review of a launcher that had grown by copying: start and stop logic written twice, ports and versions in several files, helpers copied into up to four scripts, one launcher driving another through a child shell, a stop that also stopped the other pipelines' services. PowerShell's traps on the way are in [`../4-windows/gotchas-powershell.md`](../4-windows/gotchas-powershell.md).

## One launcher per pipeline

| Launcher | Its own actions besides start, stop and status |
| --- | --- |
| General (chat and tools) | — |
| Coding agent | New session, inventory, attach the client, report on a session, choose the coder model |
| Video generation | Run batch jobs |

- **Each starts its pipeline from a stopped workbench,** starting only what that pipeline needs and reusing what another pipeline already runs.
- **A stop keeps what another running pipeline uses,** and says which.
- **Whether a pipeline runs** is its marker file plus at least one of its services running. A boot time won't do: with fast startup, a Windows shutdown keeps the boot time ([`../4-windows/implementation.md`](../4-windows/implementation.md)). So a marker left behind by a shutdown blocks nothing.
- **Pipelines that can't share the GPU refuse each other.** The coding and video launchers each refuse while the other runs. The video launcher also unloads the router's models and refuses while other processes still hold 512 MiB or more of GPU memory, listing each by name, session and the service whose port it serves; it warns when the GPU's power limit reads higher than the one set ([`../1-hardware/reference-build.md`](../1-hardware/reference-build.md)).
- **Status** shows every pipeline and service, the agent's server if it runs, the GPU's memory and which processes hold it.
- **Nothing opens a browser.**

## Services and tasks as data

Two data files hold what the launchers act on; the code reads them and states none of it itself.

- **Services:** per service its port, health path, start timeout, module or program, arguments, folders and environment; the pipelines as lists of services; which pipeline takes a snapshot when it stops; the programs the launchers run themselves (the agent with its port, its search tool).
- **Tasks:** the scheduled actions ([`isolation.md`](isolation.md)): their folder; defaults (normal priority, no time limit, one instance at a time, allowed on battery); their permissions (the account reads, the owner runs and reads); the accounts' own rights; each task's account, script and fixed arguments. One start and one stop task per pipeline, both running a shared start or stop script with the pipeline as a fixed argument; a start and a stop task for the agent's server; the probe tasks of the process-isolation check.

## Starting and stopping

- **The launcher** starts a task, waits until that run has ended, shows the task's log indented under `task <name>: result <code> after <n> s`, and judges the run by its last result.
- **A wrapper runs every task's script:** it writes the script's output, warnings and errors to the task's log (first line: account, session and time), turns an error that ended the script into an `ERROR:` line with where it happened, and exits 1 for it, else 0. A script reports failure by throwing; an exit code inside it isn't passed on.
- **Start** writes the pipeline's marker, then starts each of its services in order unless it already runs, waiting for each to answer its health path within its timeout. The router gets the profile for the hardware present. A failure throws, and the launcher undoes what that start began.
- **Stop** removes the marker, then stops the pipeline's services in reverse order with their process trees, except those another running pipeline uses. A stale process record is removed without stopping anything; a service still running some seconds after the kill keeps its record, and the stop fails. If the pipeline takes a snapshot, it takes it last.
- **Which process is the service:** a Python environment's executable starts the interpreter as a child, and the child listens; console launchers add another level. A listener counts as the service when its process, or one of up to four ancestors each started before its child, is the recorded one.

## Layout

| Area | Holds |
| --- | --- |
| Entry points | Only what the owner runs |
| Library | What is loaded, never run: the environment block, the shared module, code in another language (a report in Python) |
| Task scripts | What runs as a workbench account through a scheduled action, never by hand |
| Data | What scripts read: services, tasks, permissions, the agent's configuration templates |

The folder names the role, and the launcher's inherited permissions cover every subfolder unchanged. Helpers that more than one script needs live once, in the shared module.

## Output convention

Every script the owner runs:

- **Groups its progress:** a header line per part, details indented under it, a task's log indented under its result line.
- **Ends with one result line:** `<script> <action>: OK (<key facts>)` or `<script> <action>: FAILED: <reason> (<file>:<line>)`, with exit code 0 or 1, and no raw error records on screen. The facts are what the next step needs: versions, counts, process IDs, speeds. The owner passes on that line when it says OK, and the whole output only when it says FAILED.
- **Writes each warning as one line,** `warning: …`, saying in plain words what is wrong and what to do, without naming components that may later go ("other processes hold GPU memory", listing them by the service they serve). Warnings are repeated above the result line.
- **Prints no captions.** The environment block prints nothing when a script loads it.

## Script pattern

- **A frame function runs the body** with the script's name and action. The body reports failure by throwing; helpers set the result line's facts and write warnings.
- **Everything goes to the output stream,** not straight to the console, so a script run inside another's process (the coding benchmark running the coding launcher, the agent access check running the confinement check) can capture all of it. The frame is re-entrant: an inner script's facts and warnings don't leak into the outer one's.
- **A script run inside another's process imports the shared module without forcing a reload;** a forced reload gives the caller a fresh copy of the module and loses its state.
- **One script uses another** by running it in its own process or through the shared module, never through a child shell.
- **Every script runs in a process of its own,** never in the terminal's, and the workbench's environment is set only inside that process. The launcher makes the isolated call the short one, so it doesn't get skipped ([`../4-windows/gotchas-powershell.md`](../4-windows/gotchas-powershell.md), "A script typed at the prompt runs in the terminal's process"; [`../4-windows/implementation.md`](../4-windows/implementation.md), "Running the scripts").
- **Clean-up after an interrupt** runs in a block that the shell treats differently: there, only console output reaches the screen, and writing to the output stream ends the block. So clean-up collects its output, shows it on the console and writes its own FAILED line ([`../4-windows/gotchas-powershell.md`](../4-windows/gotchas-powershell.md)).
- **Line endings stay as each file has them;** new files follow one convention.

## Hygiene

These complete the rules in [`../method/working-with-an-agent.md`](../method/working-with-an-agent.md) ("Scripts the owner runs"):

- **One script, one purpose.**
- **Facts once, in the data files,** and an update procedure names the one place to change.
- **Name a script for what it does** ("model benchmark", not "bench2"); a rename updates every reference in the same step, found by searching the launcher, its data and the specification.
- **Code in another language goes in its own library file,** not inside a launcher.
