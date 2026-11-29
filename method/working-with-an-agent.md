# Working with an agent

The workbench is built over many sessions. Each session starts without the earlier conversation, and the only true state is on the owner's machine, which the agent sees only through what the owner pastes back. This method keeps the two in step. It is what made the reference build work, and most of it was asked for explicitly after something went wrong without it.

## Roles

- **The owner runs; the agent designs.** The owner runs every command, applies every file and reports the outcome. The agent writes the commands, scripts and configuration, and explains what each step does and how to tell that it worked.
- **The agent proposes one way.** Recommend one approach; name alternatives only where the choice matters to the owner, and then briefly.
- **Scope is the owner's.** When the owner skips or defers something, record it (in the plan while the work runs, then in the specification's open work) and move on without reopening it.

## One step at a time

- One task per message, with clear criteria: "it has succeeded when…". Write the criteria against what the owner will see, ideally the script's result line (below).
- Wait until a step has fully succeeded before the next one. Don't bundle several tasks into one message, and don't send the commands of later steps in advance: earlier results change them.
- When a step needs the owner to copy something out of a running program (a session ID, a token count, a URL), say what to copy before the instruction that ends the program.

## When a result differs from what was expected

Stop there. Then:

1. Work out what the observation means and why it differs.
2. Separate what is known from what is a guess, and say which is which.
3. Collect evidence where the cause isn't known: logs, outputs, a small diagnostic paste block.
4. Fix the cause, not the symptom, and update the remaining steps if the finding changes them.

Never move on with a difference unexplained: it comes back later, in a harder place.

## Evidence before claims

- Don't state a suspicion as a fact. "Presumably", "not verified" and "cause not found" are honest and useful entries in the documents too.
- An agent's memory of third-party software is often outdated: configuration keys, menus and defaults change between versions. Check the installed version's documentation or source before describing a setting, and say which version the description is for.
- Read the source when the documentation and the behaviour disagree. Several of the most useful findings in the reference build came from reading a component's code, not its manual.

## Files

- **Whole files, not patches.** When a file changes, give its complete new content and its exact target location. Commands that patch a file in place are hard to review and fail silently on a mismatch.
- **Give a hash with each file, as a transfer check.** Copying from a chat preview often drops the final line break, and a download can arrive with different line endings; each changes the SHA-256. Give the hash both with and without the final line break, and use it only to confirm the transfer.
- **Keep line endings as the file has them.** Editors, agents and downloads each have their own habits; decide per file type and keep to it.
- **Long files go as files**, not pasted into the conversation.

## Scripts the owner runs

- Every script ends with one result line: `<script> <action>: OK (<key facts>)` or `<script> <action>: FAILED: <reason> (<file>:<line>)`, with a matching exit code. The owner then passes on that line when things work, and the whole output only when it says FAILED. Details in [`../2-architecture/launchers.md`](../2-architecture/launchers.md).
- Output stays informative, grouped under a header line per part; warnings are one line each, in plain words, saying what is wrong and what to do.
- **Extend before adding.** A new action or parameter of an existing script comes before a new script, and a new script needs a purpose no existing one has and the owner's agreement.
- **One-off diagnostics are paste blocks** or scratch scripts deleted afterwards, never tracked tools. A tool is kept only if it will be rerun; when one is retired, it goes with every reference to it in the same piece of work.
- **Paste blocks are paste-safe** for the owner's shell. The traps differ per shell; for PowerShell see [`../4-windows/gotchas-powershell.md`](../4-windows/gotchas-powershell.md).
- **Destructive and system-wide changes** (deleting files, PATH, system settings) go to the owner as a list of actions to take, not as a script that does them out of sight.

## Naming work

- A piece of work (an installation, an update, a new capability, a fix) gets a name that says what it does, with the start date when that tells it apart from similar work: "Coding agent installation", "Components update 2026-03-14". Never a number such as "Phase 5": a number says nothing about the work and stops matching once plans change.
- Steps inside a plan are numbered (1, 2, 2a). Elsewhere a step is "<name>, step 2a".
- Comments and messages in scripts name work the same way.

## Context and cost

Every turn resends the whole conversation, so long conversations and large tool outputs cost the most, and an automatic compaction makes the agent reread and rewrite files it already had.

- Keep replies short: the result, what it means, the next step. No recaps.
- Read narrowly. Read the specification once, completely, at the start of a session; after that, look things up with search or grep. Keep command output short (head, tail, grep) and check files by hashes or counts, not by reading them back.
- Don't write a whole document into the conversation when a small scripted change to a copy produces it ([`living-docs.md`](living-docs.md)).
- Before a conversation gets long, continue in a new session at a step boundary. The handoff is the specification plus the plan of the work in progress.

## Where the owner's own rules go

The owner's preferences (how they apply files, what to raise and what not, the style of script output) belong in the instructions their agent reads at the start of every session. [`templates/agent-instructions.md`](templates/agent-instructions.md) is a starting point.
