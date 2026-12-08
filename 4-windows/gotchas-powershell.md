# Windows gotchas: PowerShell

Traps of PowerShell 7 met while writing the reference build's launcher, its checks and the owner's paste blocks. How the launcher's scripts are shaped is in [`../2-architecture/launchers.md`](../2-architecture/launchers.md); how paste blocks are written for the owner, in [`../method/working-with-an-agent.md`](../method/working-with-an-agent.md).

## Clean-up after Ctrl+C

- **Symptom:** after Ctrl+C, a script's clean-up (stopping what it started, resetting a test project) shows none of its messages and stops at the first thing it writes.
- **Cause:** a `finally` block does run on Ctrl+C, but there only `Write-Host` reaches the screen, and anything written to the output stream ends the block.
- **Fix:** in the clean-up, collect all output into a variable, show it with `Write-Host`, and write the script's own FAILED line there. Nothing after the block runs.

## Paste safety

The owner pastes commands into a PowerShell 7 window; each of these broke a paste at least once.

### Line continuations

- **Symptom:** a pasted multi-line command runs only in part, or fails with a parse error.
- **Cause:** a backtick continues a line only as its very last character; copying often adds whitespace after it.
- **Fix:** no line continuations. Write one long line, or a script.

### Indented here-strings

- **Symptom:** a pasted block with a here-string keeps waiting for input, or fails to parse.
- **Cause:** a here-string's closing `'@` must start at column 0; a block shown indented, inside a numbered list for example, is pasted indented.
- **Fix:** multi-line blocks unindented, never inside a list item. In a script, a body holding a here-string stays unindented too, with a comment saying why.

### One block, one output format

- **Symptom:** a later command in the same paste block shows its results with columns missing (an integrity check whose problem count doesn't appear).
- **Cause:** PowerShell formats a later command's objects with the table columns of the first command's output.
- **Fix:** give the commands of one block the same output, or pipe the later ones to `Format-List`.

### `exit` at the end

- **Symptom:** the owner's window closes.
- **Cause:** at the prompt, `exit` ends the session, not the block.
- **Fix:** no `exit` in a paste block.

### Changes that outlive the block

- **Symptom:** later commands in the same window behave differently: the offline switches still set, a variable left over.
- **Cause:** a dot-sourced block changes the session it runs in.
- **Fix:** run anything that changes the environment in a separate `pwsh -NoProfile` window, or in a script run in a process of its own ("A script typed at the prompt runs in the terminal's process", below).

### The profile

- **Symptom:** a script behaves differently in the owner's window than it does in a task.
- **Cause:** the owner's profile sets variables and loads modules; a task's PowerShell has none of it.
- **Fix:** run every script with `pwsh -NoProfile -File`, and anything that must not inherit the owner's shell in its own process.

## Starting processes, and other accounts

### A script typed at the prompt runs in the terminal's process

- **Symptom:** once a script had started the agent's terminal client, with home and app-data folders of its own, an editor and git started later from the same terminal ran with the client's folders: git without the owner's global configuration, its `safe.bareRepository` setting gone.
- **Cause:** a `.ps1` run by typing its path runs in the terminal's own process, so its `$env:` changes and module imports stay there, and every program the terminal starts afterwards inherits them.
- **Fix:** a script that starts a program with an environment of its own builds that environment on a copy for the child (`ProcessStartInfo.Environment`), never through `$env:`. And every script runs in a process of its own ([`implementation.md`](implementation.md), "Running the scripts").

### A PowerShell from the Microsoft Store can't run as another account

- **Symptom:** a task, or a process started as another account, fails at once with "The file cannot be accessed by the system".
- **Cause:** the Store edition is installed for one user and reached through that user's profile; it also updates itself.
- **Fix:** a portable PowerShell in the runtimes, on the long-term-support line, for everything that runs as an account ([`implementation.md`](implementation.md)).

### `Start-Process -Wait` waits for the descendants too

- **Symptom:** a script that started a server hangs until the server exits.
- **Cause:** `-Wait` waits for the process and every process it started.
- **Fix:** `-PassThru`, then `.WaitForExit()` on the process object.

### `Start-Process -Credential` passes the caller's environment

- **Symptom:** a service started as another account fails in odd places. In the reference build every MCP connection from the chat UI failed with "Permission denied" ([`gotchas-components.md`](gotchas-components.md)).
- **Cause:** by default the new process gets the caller's environment, whose variables can point into the caller's profile, which the account can't read.
- **Fix:** `-UseNewEnvironment` with `-LoadUserProfile`; better, start services through scheduled tasks, and have the environment block remove such variables.

### `Start-Process -Credential` gives no exit code

- **Symptom:** scripts ending in `exit 0` and in `exit 3` both returned an empty exit code, and a check that wanted 0 passed on it.
- **Cause:** the process object has no handle, since the owner can't open the account's process with full access; PowerShell turns the failing `Handle` and `ExitCode` getters into empty values (below), and `exit $null` exits with 0.
- **Fix:** .NET's `Process.Start` with the account's credentials, which keeps the handle the logon call returns.

### The command line of a run-as logon is short

- **Symptom:** a script passed to a process started as another account fails once it grows.
- **Cause:** `CreateProcessWithLogonW` takes at most 1,024 characters of command line; passing the script's path instead would need the account to read the launcher.
- **Fix:** send the script's text through standard input and run it there (the reference build dot-sources it, so its variables and exit codes behave as in a file). Inside such a script `$PSScriptRoot` is empty; pass the root in a variable.

### A started program can keep the script's pipes open

- **Symptom:** a script that started a long-running program has ended, and its caller keeps waiting.
- **Cause:** the program held the script's output pipes open, even after the script cleared inheritance on its standard handles; the root cause wasn't found.
- **Fix:** start long-running programs where no pipe leads back to the caller (a scheduled task, or a script run from a file), and give any wait on such output a time limit (15 s in the reference build).

### `-NoNewWindow` bypasses the script's output

- **Symptom:** a program started with `Start-Process -NoNewWindow` writes to the console though the script's output is redirected.
- **Cause:** it gets the console, not the script's output pipe.
- **Fix:** what an interactive client needs (the agent's terminal client); for anything else, capture its output another way.

## Errors and exit codes

### An error inside a .NET property getter becomes an empty value

- **Symptom:** a property reads as empty, with no error, even under strict mode and `$ErrorActionPreference = 'Stop'`.
- **Cause:** PowerShell swallows an exception thrown by a property getter.
- **Fix:** call the getter as a method (`$p.get_Handle()`, `$p.get_ExitCode()`) to see the error, and never take an empty exit code for 0.

### An error that ends a script gets past `*>`

- **Symptom:** a script run by a task, in a hidden window, fails, and its log ends without the error.
- **Cause:** `& { … } *> <file>` captures output, warnings, native programs' standard error and errors that don't stop the script, but not an error that ends it (`throw`, or any error under `Stop`), nor text written straight to `[Console]::Error`. Those go to the process's own standard error, lost in a hidden window.
- **Fix:** catch the error inside the redirection and write it to the log as an `ERROR:` line with where it happened, as the tasks' wrapper does.

### A try/catch anywhere up the stack makes every error fatal

- **Symptom:** under the wrapper, a script ends at an error that PowerShell would otherwise report and skip, such as a parameter that can't be bound or a failing .NET method.
- **Cause:** a try/catch anywhere up the call stack turns such errors into ones that end the script at the catch.
- **Fix:** write scripts so that any error is a failure, which the output convention wants anyway.

### `exit` inside a script run in another's process

- **Symptom:** a script ends with `exit 1`, and its caller, or the task that runs it, reports success.
- **Cause:** a script run with `&` inside another's process ends only itself and sets `$LASTEXITCODE`; the tasks' wrapper decides the exit code from errors, so an `exit` inside is not passed on.
- **Fix:** report failure by throwing.

### Module functions don't see the caller's `$ErrorActionPreference`

- **Symptom:** in a block that sets `$ErrorActionPreference = 'Stop'`, a failing call to a module's function doesn't stop the block. In the reference build, a firewall lookup that found nothing let a broken rule through ([`gotchas-security.md`](gotchas-security.md)).
- **Cause:** a function in a module looks the preference up in its module's scope, then the global one, not in the caller's. Windows' firewall cmdlets (the NetSecurity module) are such functions.
- **Fix:** set the preference inside your own module, and pass `-ErrorAction Stop` to every call of such cmdlets.

### `Import-Module -Force` in a nested script

- **Symptom:** a script run inside another's process loses the caller's state: the outer script's result facts and warnings disappear.
- **Cause:** a forced import gives the caller a fresh copy of the module.
- **Fix:** scripts that others run import the shared module without `-Force`.

## Language traps

Short ones: what goes wrong, why, and the fix.

- **`"$name:"` in a string** is parsed as a drive-qualified variable, and comes out empty or fails. Write `"${name}:"`.
- **Variable names ignore case.** Assigning to a local `$account` in a script with a parameter `$Account` assigns the parameter, and runs its validation. Use distinct names.
- **A `foreach (…) {}` statement can't be piped;** piping it is a parse error. Assign it to a variable first, or use `ForEach-Object`.
- **`pwsh -File` passes every argument as a string,** so `a,b` reaches the script as one string, not an array. Pass a list as one argument with a separator the script splits; the reference build uses `;`, quoted at the prompt, where it would end the command.
- **`Remove-Item Function:global:<name>`** removes nothing and reports no error. Remove a function by its plain name (`Remove-Item Function:<name>`), which walks the scopes to find it, then check that none is left.
- **`ValidatePattern` ignores case,** so a pattern meant to be case-sensitive accepts any case, unless it starts with `(?-i)`.
- **`ConvertFrom-Json` turns ISO date strings into `DateTime`,** so a date from JSON doesn't equal the same text. Compare with `.ToString('s')`. It also accepts comments and trailing commas, so it reads JSON with comments.
- **WQL's `LIKE`** (CIM queries) treats `_` as a wildcard and matches more than intended. Write `[_]` for a literal underscore.
- **`Get-PSDrive -PSProvider FileSystem`** also lists a `Temp:` drive, the user's temp folder, so a loop over the drives gets one too many. Keep only drive letters when you mean drives.

## Native tools

- **robocopy's exit code 1 means files were copied** (below 8 is success), so a script whose last command is a successful robocopy reports failure. Check the code, and end the script with `exit 0`.
- **robocopy's `/XD` with a folder name** matches that name anywhere below the source, in any case: excluding ComfyUI's source folder by name would also have dropped its module folder, whose name differs only in case. Exclude by full path where a name matches too much.
