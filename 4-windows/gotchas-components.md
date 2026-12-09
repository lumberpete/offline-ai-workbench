# Windows gotchas: components

Traps of the components on Windows, under the workbench's confinement, each met in the reference build. Others are on the pages they belong to: the agent program's in [`../3-capabilities/coding-agent.md`](../3-capabilities/coding-agent.md), ComfyUI's in [`../3-capabilities/video-pipeline.md`](../3-capabilities/video-pipeline.md), the GPU and its drivers' in [`../1-hardware/`](../1-hardware/).

## Python

### `tempfile` hangs in a folder that denies writing

- **Symptom:** a Python process is alive and busy, with no log output and no error. In the reference build, the voice server's GPU worker hung on import once the module environments had become read-only.
- **Cause:** on Windows, Python's `tempfile` treats "access denied" as a name clash: it checks only the folder's read-only attribute, not its permissions, and retries up to about 2 billion times. numba, imported through librosa by the voice engine, probes its cache folder inside the package this way.
- **Fix:** redirect the library's cache into state (numba's `NUMBA_CACHE_DIR`), as every cache that defaults to a program folder must be. To see where a Python process is stuck, `py-spy dump --pid <id>` shows its call stack without changing it; for the service account's processes run it in an administrator window, as a uv tool fetched while online.

### No bytecode in read-only environments

- **Symptom:** large Python programs (ComfyUI, the chat UI) start slowly every time, although nothing changed. The audit shows refused writes in the Python runtime's own library folder when a new program imports standard modules nothing had imported before (an engine's server: `http.server`).
- **Cause:** the service account can't write `__pycache__` in the read-only environments, so Python compiles every module in memory at every start.
- **Fix:** precompile as the owner after each build, with the environment's own `python -m compileall`, and the runtime's standard library too. Errors in files meant for other Python versions are expected. A rebuild of the environment deletes the bytecode, so precompile again after one.

### A server bound to loopback looks up a name

- **Symptom:** the audit lists a reverse name lookup, `1.0.0.127.in-addr.arpa.`, by a service's Python process, twice at every start, although the service is bound to the loopback address and has no network code.
- **Cause:** Python's `http.server` (`HTTPServer.server_bind`) calls `socket.getfqdn()` on the address it binds, and that asks the system's name service.
- **Fix:** none needed: a fixed name that carries nothing. Add it to the audit's expected lookups with its source, so a new lookup still stands out.

### A program's home folder follows `USERPROFILE`

- **Symptom:** a service writes a log or cache into its account's profile on the system drive, outside the workbench.
- **Cause:** Python's `Path.home()` takes the home folder from `USERPROFILE` on Windows, and programs write under it (Basalt's server: its engine log under `.cache`).
- **Fix:** set `USERPROFILE` to a folder in state in that model's or service's own environment (the router takes one per model), and check the account's profile after its first run.

### An environment's `python.exe` isn't the interpreter

- **Symptom:** the process recorded at a service's start isn't the one listening on its port or holding GPU memory.
- **Cause:** on Windows, a virtual environment's `python.exe` is a small launcher that starts the real interpreter as its child, and the child does the work. A console-script launcher (an `.exe` in the environment's scripts folder) starts `python.exe` in turn: one level more.
- **Fix:** recognise a service by its listener and the listener's ancestors ([`implementation.md`](implementation.md), "Recognising the workbench's processes").

## The environment

### An inherited certificate-path variable breaks every MCP connection

- **Symptom:** every MCP connection from the chat UI fails with "Permission denied", even to plain-HTTP servers on loopback.
- **Cause:** the services inherited `SSL_CERT_FILE` from the shell that started them, pointing into that user's profile, which the service account can't read; some package managers' shell activation sets it. The chat UI's MCP client sets up TLS for every connection, plain HTTP included, and fails when that fails.
- **Fix:** the environment block removes certificate-path overrides, and services start through scheduled tasks in their account's own environment, never with the caller's ([`gotchas-powershell.md`](gotchas-powershell.md)).

## The agent program

### `EPERM … lstat` on a folder above the project

- **Symptom:** the agent's server can't resolve its project and logs `EPERM: operation not permitted, lstat '<folder>'`, naming a folder above the project.
- **Cause:** OpenCode resolves real paths by looking at every folder on the way, and the agent account had no right at all on the folders above its project.
- **Fix:** read attributes, without listing, on each folder above the paths it uses. It also unpacks a native module into `TEMP` at every start, so the agent account's `TEMP` must be writable.

### The agent program is also a JavaScript runtime

- **Symptom:** with `BUN_BE_BUN=1` in its environment, OpenCode's executable runs a script (`-e "<script>"`) instead of itself.
- **Cause:** it is built on Bun, which honours that variable.
- **Fix:** the coding launcher removes the variable from the client's environment. Used on purpose, it tests the firewall rule on the program's file: the program, run this way, must be refused an internet page and still reach loopback, while another program fetches the same page as a control.

## The chat UI

### Its static-file copy fails at every start

- **Symptom:** at every start the chat UI logs `[Errno 13] Permission denied` errors for files in its own static folder (icons, a CSS file and others).
- **Cause:** at every start Open WebUI deletes the top-level files of a static folder inside its own package and copies its static files there (seen in 0.13), and the package folder is read-only to the service account.
- **Fix:** harmless once the files are in place, copied by hand after each build of its environment: look up the source and target folders in that version's configuration code, and copy the source's contents into the target. If the UI looks broken after an update (missing icons, splash or styles) with no clearer error, check this first. The alternative is pointing its static folder into state, after checking which files the package ships there.

## Model servers

### Ready before the model is loaded

- **Symptom:** the router reports a model ready at once, then the first request waits half a minute or more.
- **Cause:** some engines' health paths answer as soon as the server listens, before the model loads (Basalt's reports `"loaded": false` meanwhile), so the router's health check passes and the load falls on the first request.
- **Fix:** nothing to fix; raising the router's health-check timeout doesn't help. Expect the wait on the first request after a load, and count it as loading, not as the model's speed.

## GPU tools

### `nvidia-smi`'s misleading error without the GPU

- **Symptom:** undocked, `nvidia-smi` prints an "insufficient permissions" error.
- **Cause:** no NVIDIA GPU is present; the message is misleading.
- **Fix:** choose the hardware profile by whether `nvidia-smi` names the GPU, never by its error text.

### `nvidia-smi` lists no process in session 0

- **Symptom:** `nvidia-smi --query-compute-apps` shows no processes while the workbench's models hold the GPU.
- **Cause:** the workbench's processes run in session 0; presumably it lists only processes the caller can open.
- **Fix:** read per-process GPU memory from CIM ([`implementation.md`](implementation.md), "Per-process GPU memory").

### The display driver's event 153

- **Symptom:** the System event log shows `nvlddmkm` event 153, "Error occurred on GPUID: 100" (100 is PCI bus 01, device 00: the discrete card), with no other text.
- **Cause:** unknown. It was logged when ComfyUI was killed mid-render, and once during a run that completed; never at the card dropping off the bus ([`../1-hardware/reference-build.md`](../1-hardware/reference-build.md)).
- **Fix:** none needed; don't take it for the cause of a failure.
