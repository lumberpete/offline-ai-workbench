# <Workbench name>: decision log

The workbench's significant choices and why they were made, one row each, cited as "decision #n". A row stays as it was decided; a later decision that replaces it is named in it ("superseded by #n"). The present state is in the specification; the history, with the measurements behind each choice, is in the build log.

<!-- Rows 1–9 are the design's hard rules (AGENT-BRIEF.md). Keep, change or delete each with the owner, then go on numbering. -->

| # | Decision | Choice | Rationale |
| --- | --- | --- | --- |
| 1 | Runtime downloads | None; provisioning is a separate step the owner runs online, every artefact pinned and checksummed | What runs can be inspected and reproduced; nothing changes or leaks behind the owner's back |
| 2 | Packaging | Native components, each in its own environment from a lockfile; no containers, no bundled stacks | Every part visible and confinable by the operating system; components swap independently |
| 3 | Write scope | One root folder, enforced by the operating system; program folders read-only to the service account | A compromised or careless component can't touch the owner's data or alter its own code |
| 4 | Network | Firewall blocks the workbench's accounts from every address except loopback | Offline is enforced, not configured per component |
| 5 | Service exposure | Loopback only, each service with a key | Other local programs, and the coding agent, can't use services they weren't given |
| 6 | Coding agent's powers | Reads and writes files in one project copy; no shell, no code execution, no network | The owner reviews every change and runs every test; the agent can't act beyond its files |
| 7 | Instructions for later runs | Rule, memory and knowledge files take effect only after the owner's review and commit | The agent can't plant instructions for its own future runs |
| 8 | Verification | Confinement, isolation and offline operation proven by tests that try what must fail | Permission lists can look right and still leave a way through |
| 9 | Destructive changes | Given to the owner as a list of actions, not as a script | The owner sees and makes each irreversible change |
