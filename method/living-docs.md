# The living documents

The agent has no memory between sessions, so the build keeps its memory in documents. Each has one job, and a fact is stated once, in the document and section that owns it.

| Document | Holds | Changes |
| --- | --- | --- |
| Specification | The workbench as it is now: what it provides, versions, settings, procedures, how components behave, open work | Once per piece of work, at its end |
| Decision log | Each significant choice and its reason, numbered | A new row per decision |
| Build log | History: one section per finished piece of work, with the measurements and findings behind it | A new section per finished piece of work |
| Plan | One piece of work in progress: goal, decisions, steps, outputs | At every step; removed when the work is done |
| Manifest (on the machine) | Every artefact: version, source, checksum | With every provisioning change |

Templates for the first four are in [`templates/`](templates/), with [`templates/agent-instructions.md`](templates/agent-instructions.md) for the agent's standing instructions.

## The specification

- **The source of truth for the present.** The agent reads it once, completely, at the start of every session, then looks things up by heading.
- **Only the present.** A removed component disappears from it entirely, not kept as "previously…"; its history is in the build log. Open work and accepted gaps have their own section.
- **One owner per fact.** A port, a version or a rule is stated in the section that owns it; elsewhere a reference by heading, `(section "Coding")`. A fact stated twice drifts.
- **Updated at the end of a piece of work**, every section the change touches, in one pass. Adding, renaming or removing a script changes the script list in the same piece of work.
- **Reasons by reference:** "(decision #7)", so the specification stays short and the reason stays findable.

## The decision log

- A table: number, decision (the question), choice, rationale. Cited everywhere as "decision #n".
- A row stays as it was decided. A later decision that replaces it gets its own row, and the old row names it ("superseded by #12"), so the reasoning that led somewhere stays readable.
- The rationale says why, briefly, and names the measurement or finding behind it, which the build log holds in full.

## The build log

- One compact section per finished piece of work, under its name and dates.
- What changed; versions and checksums; the measurements behind its decisions; findings that explain the setup (why something is the way it is, a failure and its fix).
- No step-by-step account, and nothing about what the workbench was used for: the owner's projects and their material stay out of every document.

## Plans

- Written at the start of a piece of work: goal, design decisions, every foreseeable step with its purpose and its "succeeded when". Commands and file contents come in each step's own message, not in the plan.
- Kept with the agent's documents while the work runs, and sent again whenever it changes.
- When a step succeeds: tick it, and add its key output to the plan's outputs section as short facts (versions, measurements, decisions), not narrative.
- When a step's outcome differs from what was expected, the plan records what was found and how the remaining steps change.
- At the end: check the gate (the last step's criteria, usually a set of checks), fold the plan into the specification, the decision log and the build log, and remove the plan.

## The manifest

Lives on the machine, beside what it describes: every model, binary, runtime and environment with its version, source and checksum. Updated with every provisioning change, and used by the integrity check ([`../2-architecture/verification.md`](../2-architecture/verification.md)).

## Where they live

The specification, decision log, build log and plans live wherever the owner's agent reads them at the start of a session (a project's knowledge files, a private repository). They name the owner's paths, accounts and projects, so they are private. The manifest and the workbench's own configuration live on the machine, under change tracking.

## Changing a document

Rewriting a long document in the conversation costs a lot and invites silent changes. The method that worked:

1. The owner attaches the current file, so the agent has the exact text.
2. The agent applies small scripted replacements, each asserting that its old text occurs exactly once.
3. It checks the result with a diff or a search, not by reading the whole file back.
4. It sends the full file; the owner replaces the document.

## Session start and handoff

- At the start of a session: the agent reads the specification and any plan in progress, then asks the owner to run the acceptance check, which shows the state of every service in a minute or two.
- At a step boundary, before the conversation gets long: the plan is brought up to date, and the next session starts from the specification and the plan.
