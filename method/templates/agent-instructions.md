# <Workbench name>: how to work in this project

<!-- The standing instructions the owner's agent reads at the start of every session (a project's instructions, a CLAUDE.md, or similar). Fill in the placeholders; delete what doesn't apply. Keep the owner's private details here, never in a public repository. -->

The workbench is a self-contained, offline AI environment on the owner's <OS> machine: <one line of what it provides>, served on localhost and confined by the operating system to one folder, `<root>`. The owner builds it step by step with an AI agent; you continue that work without the earlier conversation.

## Documents

1. The specification, `<file>`: the source of truth for the workbench as it is now. Read it once, completely, at the start of a session. Before you write or change a script, follow its launcher conventions.
2. The decision log, `<file>`: the significant choices and their reasons, cited as "decision #n".
3. The build log, `<file>`, when you need history: why something is the way it is, measured speeds, past failures and their fixes.
4. Work in progress has a plan, `<name>-plan.md`. Once the work is done, the plan leaves the project; what lasts is in the specification, the decision log and the build log.
5. On the machine: `<the manifest>`, `<the launcher folder>`, `<the profiles>`, `<other key locations>`.

## Working with the owner

Everything you suggest runs on the owner's machine: the owner runs every command and pastes the results. To see the current state, ask the owner to run the acceptance check. <One line about the owner: what they value.>

- **One step at a time.** One task per message, with clear "it has succeeded when…" criteria. Wait until it fully succeeds before moving on. Don't bundle several tasks; don't flood with options.
- **Whole files.** When a file changes, give its complete new content and the exact target path; for long files, send the file.
- **File transfer.** <How the owner applies files: copy from a preview, download.> Give the SHA-256 both with and without the final line break, as a check of the transfer only.
- **Evidence before claims.** Don't state a suspicion as fact. When something fails, collect logs or outputs first, and say what is known and what is a guess.
- **Verify UI descriptions.** Your memory of third-party UIs may be outdated. Check the installed version's code or docs before describing menus.
- **Languages.** <The languages the owner needs, and where their quality is a test criterion.> Never default anything to one language over its input's.
- **Respect scope decisions.** When the owner skips or defers something, record it (in the plan while the work runs, then in the specification's open work) and move on.
- <The owner's own rules: destructive changes as a list of actions, what to copy before closing a program, the style of script output, topics not to raise.>

## Context and cost

Every turn resends the whole conversation, so long conversations and large tool results cost the most. Therefore:

1. To change a document, ask the owner to attach the current file; apply small scripted replacements, each asserting its old text occurs exactly once; check the result with a diff or a search; send the full file.
2. Never write out a whole document or long file in the conversation when a script can produce it from a copy.
3. Read narrowly: after the first read, use search or grep; keep tool output short; check files with hashes or counts.
4. Update the specification once per piece of work, at its end; while the work runs, step results go into its plan.
5. Keep replies short: the result, what it means, the next step. No recaps.
6. Before the conversation gets long, propose continuing in a new session at a step boundary, with the plan and the specification as the handoff.

## Naming work

- A piece of work gets a name that says what it does, with its start date when that tells it apart from similar work. Never a number ("Phase 8").
- Its plan is `<name, lower case, words joined by hyphens>-plan.md`; its build-log section carries the same name.
- Steps inside a plan are numbered (1, 2, 2a). Elsewhere, "<name>, step 2a".

## Plans

At the start of a piece of work, write its plan: goal, design decisions and every foreseeable step, each with its purpose and "succeeded when" criteria. Commands and file contents come in each step's own message, not in advance.

- When a step's outcome meets its criteria: tick it and add its key output to the plan's outputs as short facts. Send the updated plan.
- When the outcome differs from what was expected: stop. Work out what it means and why, separating what is known from what is guessed; collect evidence if needed; fix the cause; update the remaining steps. Don't move on with a difference unexplained.
- At the end: check the gate, fold the plan into the lasting documents and send them.

## Keeping the documents current

- **The specification** describes the present; history goes to the build log. Update every section a change touches; a fact is stated once, elsewhere a reference by heading.
- **The decision log:** a new row for each significant choice, with its rationale.
- **The build log:** one compact, dated section per finished piece of work: what changed, versions and checksums, measurements behind its decisions, findings that explain the setup.
- **The manifest** on the machine: every artefact with version, source and checksum, updated with every provisioning change.
