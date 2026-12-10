# The Windows implementation

How the reference build does each part of the architecture on Windows 11 Pro with PowerShell 7. The reasons are in the architecture pages linked from each section; the traps met on the way are in [`gotchas-security.md`](gotchas-security.md), [`gotchas-powershell.md`](gotchas-powershell.md) and [`gotchas-components.md`](gotchas-components.md). Names in `code` are Windows' own (cmdlets, CIM classes, security identifiers, rights); the workbench's own folders are named by their area ([`../2-architecture/overview.md`](../2-architecture/overview.md), "Where files live").

## The host

- **What stays on the host:** Windows, the GPU driver, Git for Windows, an editor and a browser. Everything else lives in the root, on an NTFS drive: the confinement is made of NTFS permissions, which FAT and exFAT don't have.
- **A portable PowerShell for the accounts.** The scheduled tasks run a portable PowerShell 7 kept in the runtimes, on the long-term-support line, updated as a piece of work like any other component. The owner's own PowerShell may be another edition or version, and one installed from the Microsoft Store can't be run by other accounts at all ([`gotchas-powershell.md`](gotchas-powershell.md)).
- **The dock** isn't hot-pluggable, so the hardware state is fixed at boot ([`../1-hardware/reference-build.md`](../1-hardware/reference-build.md)).

## Accounts

([`../2-architecture/isolation.md`](../2-architecture/isolation.md), "Two accounts")

- **Created** with `New-LocalUser` as standard users in the Users group, with a random password that is never displayed; the password never expires and the user can't change it. `New-LocalUser` leaves "password required" off, so `net user <name> /passwordreq:yes` follows.
- **Hidden from the sign-in screen** by a DWORD value 0, named after the account, under `HKLM\SOFTWARE\Microsoft\Windows NT\CurrentVersion\Winlogon\SpecialAccounts\UserList`.
- **Passwords** are stored encrypted with DPAPI for the owner's account on this machine (as `Export-Clixml` saves a credential), so nobody else, and no other machine, can decrypt them. They are read when the tasks are registered and by the owner's short probe scripts.
- **"Log on as a batch job"** (`SeBatchLogonRight`) is granted to both accounts explicitly: registering a task doesn't grant it. The tasks' compare-and-fix script checks and grants it; reading the accounts' rights needs an administrator window.
- **Their profiles** are created at their first logon, on the system drive. Windows' defaults keep the owner's profile closed to them.

## File system

([`../2-architecture/isolation.md`](../2-architecture/isolation.md), "File system")

Permissions are NTFS access-control entries, kept in the permission data in `icacls` notation and applied by its compare-and-fix script.

| Where | Entries | Why |
| --- | --- | --- |
| Drive root | For each account, an inherit-only deny of everything (`icacls` lists it as `(OI)(CI)(IO)(N)`) and a deny on creating files and folders in the root itself (`(DENY)(WD,AD)`) | The drive's default grants Authenticated Users modify on everything, which a new account would inherit |
| Root | An explicit read and execute for `lab-service`, inherited | An explicit entry outranks the drive's inherited deny; the root's files and any folder added later stay read-only to it |
| Where it writes: state, the voice tool's output folder, the video tool's folder, backups | An explicit modify for `lab-service`, inherited | The only places it writes |
| Folders in state and the workspace it only reads | The program folders' deny (below); where it owns files, the OWNER RIGHTS entry too | Read-only to the service account, files it owns included |
| The owner tree, inside state | A deny of everything for both accounts | The owner's processes' temp and caches, and the scripts' own logs and results |
| Repository metadata, editor settings | An inherited deny of everything for `lab-service` | The owner's git and editor stay out of its reach |
| Program folders, the manifest | An inheritable deny for `lab-service` of write, create, delete, change permissions and take ownership; an inheritable entry for OWNER RIGHTS (`S-1-3-4`) with read and execute | Read-only to the service account, files it owns included |
| Code copies, agent state | A deny of everything for `lab-service`; explicit full control for the owner; OWNER RIGHTS with synchronize only | Grants and revokes need no elevation, and no owner of a file there, the agent included, can change its permissions |
| Online secrets | A deny of everything for `lab-service` | Used only while provisioning, as the owner |
| The agent account's standing access | Read and execute on its program, its search tool, the portable shell and its task-script folder; read attributes, without listing, on every folder above them | The agent program resolves real paths folder by folder ([`gotchas-components.md`](gotchas-components.md)) |
| Session folders | One inherited entry for `lab-agent`: no write, create, delete, rename or permission change, the folder included | The rule files and the inventory stay the owner's |

- **Per run,** the coding launcher grants `lab-agent` modify on one project, on its session's three writable files and on its data folder, read on its config folder, and read attributes on the project's agent-state folder; it takes them back at stop. The owner's explicit full control there means neither needs elevation.
- **Order of evaluation:** Windows puts explicit entries before inherited ones, and denies before grants within each. So the root's explicit grant beats the drive's inherited deny, a session file's own modify beats its folder's inherited deny, and the video tool's folder's modify beats the deny it inherits from the read-only video area.
- **The owner needs an administrator window** to change permissions in the program folders; editing files there works without one.
- **The compare-and-fix script** also scans every other folder for stray entries of the two accounts and for inheritance switched off, skipping the module environments and the package cache, which only inherit.
- **Python can't write bytecode** in the read-only environments ([`gotchas-components.md`](gotchas-components.md)), and testing owners' rights needs a raw open.

## Processes: scheduled tasks

([`../2-architecture/isolation.md`](../2-architecture/isolation.md), "Process isolation")

- **A folder of their own** in Task Scheduler's library, one task per launcher action: a start and a stop task per pipeline, a start and a stop task for the agent's server, and one probe task per account for the process-isolation check. The tasks are data (account, script, fixed arguments, permissions). An administrator compare-and-fix script registers them, re-registers one whose definition differs, sets its permissions, and removes any task in the folder that the data doesn't list.
- **Logon:** each task runs as its account with the stored password ("run whether user is logged on or not", not with highest privileges). It gets a logon session and a logon SID of its own, in session 0 with its own window station, so it has no access to the owner's desktop or clipboard.
- **Settings:** priority 4, normal (Task Scheduler's default, 7, is below normal); no time limit (the default stops a task after three days); one instance at a time; may start on battery (the default won't); no triggers.
- **Action:** the portable PowerShell with `-NoProfile -NonInteractive -File`, the script and its fixed arguments, in the script's folder. Nothing per run goes through arguments; whatever varies per run is in a file the owner writes.
- **Permissions on the task itself:** its account may read it; the owner may read and run it, not change it.
- **What they run:** `lab-service`'s tasks run scripts from the launcher's task-script folder through a wrapper, which writes the script's output, warnings and errors to a log and turns an error that ends the script into exit code 1 ([`gotchas-powershell.md`](gotchas-powershell.md)). `lab-agent` can't read the launcher, so its tasks run scripts that the coding launcher writes into the agent's task-script folder for each run, with that run's key and password, and deletes once the run has ended.
- **Running one:** the launcher starts the task, waits until that run has ended, and takes the task's last result as the action's exit code.
- **Task Scheduler's history is off by default.** Turn it on ("Enable All Tasks History", the event log `Microsoft-Windows-TaskScheduler/Operational`): a refused logon shows nowhere else. A task that hasn't started within 20 s has usually had its logon refused.
- **Stopping:** processes a task started outlive both the task's end and `Stop-ScheduledTask`, so each pipeline has a stop task that ends its process trees as the account (`taskkill /T /F`), and the launcher then checks that they are gone.

## Recognising the workbench's processes

The owner can't open the accounts' processes ([`gotchas-security.md`](gotchas-security.md)), so the launchers recognise them by what stays visible:

- process ID, name, session ID and parent ID from CIM `Win32_Process`, and the start time from its `CreationDate` (`Get-Process` gives none for these processes);
- listening ports, from `Get-NetTCPConnection` with its owning process;
- per-process GPU memory (below).

Path, command line and owner stay hidden (`Win32_Process`'s `GetOwner` returns 2, access denied); checks that need them run inside the tasks.

- **Process records** hold the ID with the start time and count only while both match ([`../2-architecture/isolation.md`](../2-architecture/isolation.md), "Process records").
- **The listener is often a descendant.** A Python environment's `python.exe` starts the real interpreter as its child, and a console-script launcher in the environment adds one more level ([`gotchas-components.md`](gotchas-components.md)). A service counts as running when the process listening on its port is the recorded one or has it among its ancestors, up to four levels up, each started before its child, so that a reused ID can't match.

## Per-process GPU memory

- **Where Windows reports it:** the CIM class `Win32_PerfFormattedData_GPUPerformanceCounters_GPUProcessMemory` gives dedicated and shared usage per process (the counters Task Manager shows), also for processes the caller can't open. Instance names begin with `pid_<id>_`; in a WQL `LIKE`, `_` is a wildcard, so write `[_]` ([`gotchas-powershell.md`](gotchas-powershell.md)).
- **`nvidia-smi --query-compute-apps`** lists none of the workbench's processes, since they run in session 0 (presumably it lists only processes the caller can open).
- **Shared usage includes pinned host buffers,** so what Windows has moved to system RAM is shared usage minus those buffers. What happens when the card fills is in [`../1-hardware/memory-model.md`](../1-hardware/memory-model.md).
- **The launchers use it** to refuse a start while other processes hold 512 MiB or more, naming each by the service whose port it or one of its ancestors listens on, and to show who holds the GPU.

## Network: Windows Firewall

([`../2-architecture/isolation.md`](../2-architecture/isolation.md), "Network")

- **Per account:** an outbound block rule in every profile, for any program, matched by the account's SID (`New-NetFirewallRule -LocalUser 'D:(A;;CC;;;<SID>)'`), with every remote address except loopback: `0.0.0.0-126.255.255.255`, `128.0.0.0-255.255.255.255`, `::` and `::2-ffff:ffff:ffff:ffff:ffff:ffff:ffff:ffff`. Loopback has to be left out of the block's own address list, because in Windows Firewall a block rule wins over any allow rule.
- **Per program:** the same block and address list on the agent program's file, for every account. It names one version's path, so each new version needs its own rule before use.
- **A refused connection** fails with socket error 10013, "An attempt was made to access a socket in a way forbidden by its access permissions". The confinement check expects exactly that for an internet address, and an answer from loopback.
- **Look rules up by `-Name`,** pass `-ErrorAction Stop` to every firewall cmdlet, and check that an address list isn't empty before using it: an empty `-RemoteAddress` makes a rule for every address ([`gotchas-security.md`](gotchas-security.md)).

## The environment block

([`../2-architecture/offline-provisioning.md`](../2-architecture/offline-provisioning.md), "Caches, temp and keys")

- **On Windows it also redirects** `TEMP` and `TMP`, `APPDATA` and `LOCALAPPDATA`, along with the libraries' caches: the service account's into state, every other account's into the owner tree, picked by one function of the shared module, which the scripts' own logs and results use too ([`../2-architecture/isolation.md`](../2-architecture/isolation.md), "The owner's own tree"). The agent program needs a writable `TEMP` at start ([`gotchas-components.md`](gotchas-components.md)).
- **It removes** certificate-path overrides (`SSL_CERT_FILE` and similar) and whatever a package manager's shell activation set ([`gotchas-components.md`](gotchas-components.md)).
- **It sets** `PYTHONUNBUFFERED=1`, so a service's log shows its output as it happens.
- **It is set only inside a script's own process,** by a function of the shared module that the script calls, never in an interactive terminal, whose every later program would inherit it. Nothing is dot-sourced at the prompt. A shortcut (below) refuses to run in a terminal where the environment is set.

## Running the scripts

([`../2-architecture/launchers.md`](../2-architecture/launchers.md), "Script pattern")

- **A shortcut per script.** One command, typed in the terminal, defines a prefixed function for every script the owner runs; each runs `pwsh -NoProfile -File <script>` with the same arguments, in a process of its own, so no profile reaches the script and nothing it sets (environment, current folder, modules) reaches the terminal. A second command removes the functions. The isolated call is the short one, so it doesn't get skipped, and the prefix tells a shortcut from the script. Removing the functions and passing a list have traps of their own ([`gotchas-powershell.md`](gotchas-powershell.md), "Language traps").
- **One terminal for the workbench's scripts,** running nothing else: no git, and no editor started from it.

## Change tracking with Git for Windows

([`../2-architecture/isolation.md`](../2-architecture/isolation.md), "Keeping the owner's tools safe")

- **The owner runs git in a normal, non-elevated window,** so the owner owns the repository's metadata.
- **Byte-exact files:** the repository's attribute rules, inside its metadata, mark every file `-text`, so Git for Windows' line-ending conversion never changes one. Scripts keep their CRLF or LF, and checksums hold.
- **Never set `safe.directory` to `*`,** and decline the editor's offer to mark a repository as safe.

## The GPU's power limit at startup

([`../1-hardware/reference-build.md`](../1-hardware/reference-build.md), "Lessons from this hardware")

- `nvidia-smi -pl <watts>` needs an administrator and lasts until the next boot.
- **A startup task sets it:** as SYSTEM, 30 s after startup, retried up to 3 times a minute apart; undocked it fails harmlessly. It sits in the library's root, not in the workbench's task folder, because the tasks' compare-and-fix script removes any task there that its data doesn't list, and the data holds only the two accounts' tasks.
- **Check it** with `nvidia-smi --query-gpu=power.limit --format=csv,noheader`; the video launcher warns when it reads higher or can't be read.

## Fast startup and the boot time

- **A shutdown keeps the boot time.** With fast startup, on by default, a shutdown hibernates the kernel instead of ending it, and the next start resumes it, so the last boot time stays that of the last restart. The boot time can't tell whether a shutdown happened since a record was written.
- **So a pipeline counts as running** when its marker exists and at least one of its services runs ([`../2-architecture/launchers.md`](../2-architecture/launchers.md)); a marker left by a shutdown blocks nothing, and a record whose process is gone is stale.
- **A shutdown runs no stop action.** Stop every pipeline before shutting down. The coding launcher finds a server record left by a shutdown and cleans it up, the agent's access taken away, before it starts the server again.

## Moves

A drive-letter change breaks every Python environment and console-script launcher (they record absolute paths), the root's grant, the drive's deny and the agent program's firewall rule; the scheduled tasks need checking. The procedure is in [`../2-architecture/offline-provisioning.md`](../2-architecture/offline-provisioning.md), "Moves and repairs".

## Auditing: the system's own records

([`../2-architecture/verification.md`](../2-architecture/verification.md), "Account activity audit")

- **What to read:** the operating system's own records, which a program running as an account can't change: the Security log, which the advanced audit policy fills, and the operational logs of other system components, the DNS client's among them. For each thing a program running as the agent's account could do (start programs, connect out, touch files, persist, look up names), find the events that record it in Microsoft's event reference; add what the system shows now: processes, scheduled tasks, listeners.
- **Where the settings live:** the advanced audit policy (Local Security Policy), global object access auditing for files, the policy that adds command lines to process creation events, and each log's size in Event Viewer. Microsoft's audit policy recommendations and its event reference say what each subcategory records and how much; choose success, failure or both by what you need to see, size the logs for the time between audits, and have the audit check its settings and the logs' reach before it reports. Set them by hand in the system UI, not from a script the workbench runs.

Some traps of these settings, as seen on Windows 11 Pro (the numbers are event IDs):

- **The local advanced audit policy replaces Windows' defaults.** Once it sets any subcategory, every one it leaves unset is off, logons included. Set Windows' default subcategories too (Microsoft's audit policy recommendations, the Windows default column).
- **A refused file access (4656) is logged only with Handle Manipulation (failure) on** besides File System. Leave Handle Manipulation's success off: it logs every closed handle. One refused attempt also logs the folders on its path.
- **Global file auditing, not a SACL on each folder:** one entry per account covers every file and folder, and a write outside the workbench lands wherever the account may write.
- **A scheduled task's own process** is created by Task Scheduler: its 4688 names SYSTEM as the creator and the task's account by name only, with the null SID. Match tasks' processes by account name.
- **Process IDs come back soon, across accounts.** Match an event's process ID (5157, 3006) to the latest creation (4688) with that ID before the event, after the last start of Windows (4608). By ID alone, the owner's processes showed as the accounts' ([`gotchas-security.md`](gotchas-security.md), "Process IDs are reused").
- **A port held through HTTP.sys** shows as listened by System; `netsh http show servicestate view=requestq` names the process that registered it.
- **The DNS client log is off by default.** On, it records each lookup with the calling process's ID. It grows fast: about 7 MB an hour on the reference build on a day of testing.
- **Read many events by selected fields:** whole events (`Get-WinEvent`, then their XML) are slow for a week of process creations; `EventLogPropertySelector` reads only the named fields.

## The checks on Windows

([`../2-architecture/verification.md`](../2-architecture/verification.md))

| Check | On Windows |
| --- | --- |
| Acceptance check | A PowerShell script, as the owner; the MCP part through a real MCP client in one of the modules' Python environments |
| Confinement check | The probe runs as the account through .NET's `Process.Start` with its credentials, the script's text on standard input ([`gotchas-powershell.md`](gotchas-powershell.md)). Denied means access denied (`UnauthorizedAccessException`, `0x80070005`); a sharing violation counts as allowed; the network part expects socket error 10013 for an internet address and an answer from loopback |
| Process-isolation check | Each account's side runs through its own probe task, in session 0: it opens the owner's throwaway processes with `OpenProcess` once per access right and reports its token's logon SIDs (`S-1-5-5-…`) and desktop access. The owner's side tries the same on the accounts' processes and checks that `Stop-Process -Force` leaves them running |
| Integrity check | A script, as the owner, offline, against every checksum file |
| Model benchmark | Starts the model server in a console window of its own, so that it can be sent Ctrl+C and exit cleanly with its statistics; reads per-process GPU memory from CIM (above) |
| Offline probe | Online, before the agent program's firewall rule exists for a new version, since the rule would block it; then with the network disconnected |
| Agent access check | The regain attempt opens each file with `NtOpenFile`, asking only for `READ_CONTROL` and `WRITE_DAC`, then sets its permissions with `NtSetSecurityObject`; a refused open returns `STATUS_ACCESS_DENIED` (`0xC0000022`) |
| Account activity audit | A script in an elevated window, read-only: the records above, by selected fields, against a data file of expected entries; it checks the settings first |
| Video test job | The video launcher's batch run, as the owner, with ComfyUI started and stopped through its tasks |
