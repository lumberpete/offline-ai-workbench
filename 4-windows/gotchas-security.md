# Windows gotchas: security

Traps of Windows' processes and firewall, each met in the reference build. What the confinement is made of is in [`../2-architecture/isolation.md`](../2-architecture/isolation.md); how it is done on Windows, in [`implementation.md`](implementation.md).

## Processes

### A run-as logon shares the owner's logon SID, desktop and clipboard

- **Symptom:** the process-isolation check says `isolated: no`. Both accounts could read the memory of the owner's normal processes and terminate any of them, elevated ones included; one service process ended the owner's shell through a stale process record.
- **Cause:** a process started with another account's password from the owner's session (`CreateProcessWithLogonW`: `Start-Process -Credential`, .NET's `Process.Start` with credentials, `runas`) gets the interactive user's logon SID (`S-1-5-5-x-y`) in its token, and none of its own. The owner's processes grant that SID `0x121411` (query, read memory, terminate, synchronize, read control); against elevated processes, the integrity level blocks the reading but not terminating. The new process also runs on the owner's desktop, with the owner's clipboard.
- **Fix:** start long-running processes through scheduled tasks with a stored password, each in a logon session of its own, in session 0 ([`implementation.md`](implementation.md)). Accept the old way only for short scripts the owner runs and watches.

### Killing an account's process from the owner's side does nothing

- **Symptom:** `Stop-Process -Force` on a process a task started returns without an error, and the process keeps running.
- **Cause:** the owner can't open the process to terminate it; why no error is raised is unexplained.
- **Fix:** stop through stop tasks that run as the account, then check that the process is gone; never trust a missing error.

### The owner can't see what the accounts' processes are

- **Symptom:** for the accounts' processes, path and command line come back empty, `Get-Process` gives no start time, and `Win32_Process`'s `GetOwner` returns 2.
- **Cause:** those values need the process opened, which its permissions refuse to the owner.
- **Fix:** recognise processes by what stays visible: ID, name, session, parent, `CreationDate` from CIM, listening ports and per-process GPU memory ([`implementation.md`](implementation.md)). Checks that need more run inside the tasks.

### Process IDs are reused

- **Symptom:** a start skipped a service as already running when it wasn't, and a stop killed an unrelated process, the owner's shell among them.
- **Cause:** the process records held only an ID, and Windows reuses IDs after a restart and once a process has ended.
- **Fix:** record the start time with the ID, and count a record only while both match; otherwise remove it, and never kill through it ([`../2-architecture/isolation.md`](../2-architecture/isolation.md), "Process records").

## Firewall

### The firewall rule that became "any"

- **Symptom:** the new block rule on the agent's program came out with the remote address `Any`, loopback included. Nothing failed on the way; only the check of the new rule showed it.
- **Cause:** three things at once. The script looked up the rule to copy its address list with `Get-NetFirewallRule -DisplayName` and the rule's name, which isn't its display name, so it found nothing. The lookup's failure didn't stop the script, because the firewall cmdlets are functions in a module and don't see the caller's `$ErrorActionPreference` ([`gotchas-powershell.md`](gotchas-powershell.md)). And `New-NetFirewallRule -RemoteAddress` with the empty list made a rule for every address.
- **Fix:** look rules up by `-Name`, pass `-ErrorAction Stop` to every firewall cmdlet, check that the address list isn't empty before creating the rule, and test every rule by what must fail and what must still pass.
