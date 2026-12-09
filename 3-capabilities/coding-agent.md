# The coding agent

A model-driven agent that edits a copy of one project at a time, as its own account, with no shell, no code execution and no network. The owner reviews every diff in git and runs every test. Its confinement is in [`../2-architecture/isolation.md`](../2-architecture/isolation.md); this page is how it is used: sessions, jobs, reads within a budget, and the behaviour of the agent program that shaped them. The templates are in [`coding-templates/`](coding-templates/).

The reference build runs OpenCode 1.19.5: its server as `lab-agent`, its terminal client as the owner, on the reference coder (Qwen4-35B-A3B at a 262k context, on trial on a second engine; [`../1-hardware/reference-build.md`](../1-hardware/reference-build.md)). What this page says about OpenCode was read in 1.19.5's source or seen in it. Recheck it on a newer version: configuration keys, prompts and compaction change between versions.

## What the agent can do, and why no more

- **Tools:** read, list, search and edit inside the granted project. Denied: the shell, web fetch and search, subagents and the built-in todo list; formatters, language servers, snapshots and MCP servers are off, because each starts a program. A tool denied for every pattern is left out of the model's tool list, but the model can still call it: the agent program rewrites such a call to a tool named `invalid`, which answers with an error. The same tool call three times in a row asks the owner.
- **Tests:** the agent runs nothing. What only running the code can settle (how it behaves, whether a change works) it records as an open question in `todo.md` and describes; the owner answers, or asks for a test procedure, which it then writes in full. The owner reviews the code a procedure executes and runs it outside the workbench ([`../2-architecture/isolation.md`](../2-architecture/isolation.md), "Keeping the owner's tools safe"). At a job's end the agent names what needs testing.
- **Two layers on paths:** the operating system confines the account; the agent program's own rule refuses paths outside the project, a second layer where the system leaves something readable.
- **One project and one session per server run,** granted at start and taken back at stop. The server listens on loopback with a new password per run; the owner's client attaches to it.
- **Why:** the smallest attack surface. Nothing the agent wrote runs before the owner has read it, and a shell would go around both layers.

## Words used here

| Term | What it is | How long it lasts |
| --- | --- | --- |
| Project | A copy of one of the owner's projects, imported without its own repository metadata and committed in the root's repository before the first run, so every change the agent makes shows as a diff | As long as the owner keeps it |
| Session | A scope (a folder of the project, or the whole project) with its session files, tracked with the project | Across conversations, server runs and jobs |
| Job | One piece of work, from `/jobstart` to `/jobend` | Over any number of conversations and server runs |
| Conversation | One OpenCode session: the history the model sees | Until a new one starts; a compaction replaces its history with a summary |
| Server run | The agent's server, from the coding launcher's start to its stop, or to a shutdown | — |

Here "job" means only this work, not the video pipeline's batch jobs.

## Sessions and their files

A session is named by its scope. The scope directs the agent's reads, since the inventory maps only the scope; its edits may reach the whole project. Sessions don't nest: a scope inside or above an existing session's is refused. So is a scope whose name the agent program's file-reference syntax can't carry (a space, comma or backtick, a trailing dot), because the commands attach the session files by path.

| File | Written by | Holds | The agent |
| --- | --- | --- | --- |
| `character.md` | the owner | the competence the work needs, the stack and its versions, tone | reads |
| `way-of-working.md` | the owner | only what is particular to the session: permissions beyond the standing rules, the project's own process | reads |
| `knowledge.md` | the agent at `/jobend`; the owner approves it by committing | goals, product, constraints, decisions with their reasons | edits, only at `/jobend` |
| `todo.md` | the agent | the open job (goal, design, decisions, steps, progress), or the refinement before it | edits |
| `dreams.md` | the agent | one checkpoint, overwritten at each `/jobsleep` | edits |
| `inventory.md` | the coding launcher, as the owner | the map of the scope ("Reads within a budget", below) | reads |

- **Enforced, not asked.** The session folder carries one permanent deny for the agent account on writing, creating, deleting, renaming and changing permissions, the folder itself included. The agent's three files get a modify of their own per run, which outranks the inherited deny. So the agent can't touch the owner's rule files or the inventory, nor create files beside them ([`../2-architecture/isolation.md`](../2-architecture/isolation.md)).
- **The rule files come first.** The launcher copies them into the agent's config folder, read-only to it, and lists them first in the agent's instructions, ahead of the workbench's standing instructions and the project's own.
- **One wording per rule.** The process lives in the standing instructions and the commands, the same for every session. A session's `way-of-working.md` adds only what is particular to it, because a second wording of a rule competes with the first. Its template opens with a comment for the owner, which the new-session action leaves out of the copy.
- **Placeholders.** The templates mark what the owner fills in as `[[owner: …]]`, and the start refuses while one is left, so a half-filled session can't run.
- **Kept short.** `knowledge.md` holds one fact per line, about 100 lines at most, merged or replaced rather than grown; `dreams.md` is about 25 lines, in one write, of what the other session files don't hold: State, Code facts, Dead ends, Open threads. A fact that changes the design goes into `todo.md`'s Design or Decisions, not the checkpoint.
- **Line endings.** The agent's write tool writes exactly the text the model gives it, so line endings and the final line break vary by call. Keep the agent's three files as it writes them (LF, with a final line break), or its first write shows as a whole-file change.
- **Why files.** After an automatic compaction in a real job, the model reopened decisions it had settled before coding: the summary had kept the decisions and few of their reasons. A file outlives compactions, conversations and server runs, and writing the design down before coding keeps it out of one long, shifting draft in the model's reasoning. Files in the project also give the owner one place per project for what the agent should know, the open job and a checkpoint, owned and reviewed through git.

## Refining a goal first

A confined, offline model can't look anything up. Asked for a detail the project doesn't show, such as the URL parameter of an image service that caps the width, or the shape of an internal API's response, it loops: it tries to recall the detail, then to judge whether to trust what it recalled. And a job's result depends on how complete its goal is: a hurried goal leaves the job to solve an under-defined problem as it goes. So `/jobrefine <input>` comes before `/jobstart`: it turns a hurried input into a refined goal, and the owner, who has the internet, answers what the input leaves open before the work starts.

- **A refinement, not a job.** While no job is open, it writes into `todo.md` and changes nothing in the project: Input (the owner's messages word for word, dated, I1, I2 …), Reading (the task in the agent's words, so a misreading or a typo shows), the open Questions and, once none is left, the Refined goal. Its reads stay under a quarter of the read budget. While a refinement is open, the other job commands say so and stop.
- **Questions in plain English,** each asking one thing, with what it decides and a default: the outcome and when it is done, the scope and what must not change, context only the owner's systems settle, a conflict with `knowledge.md` or the code, a term with two readings. Never internal shape, which the job decides.
- **Recall is not evidence.** An external fact the work depends on (an API's syntax or parameters, a library's or platform's behaviour) that neither the project nor a reference shows is a research question, never answered from the model's memory. The agent writes a brief to paste into an online model: the stack and its versions, the need, and the form of the answer (the exact syntax, one minimal sample, the source URL, the version). The owner saves the answer as a file in the `.references` folder beside the session folder (`.references/<name>.md`), and the next round reads it. Answers go in files, never in the command's arguments ("Gotchas of the agent program", below).
- **Rounds.** The agent answers in one line, questions open or ready; the owner reads the questions in `todo.md` and answers with `/jobrefine` again, over as many rounds as it takes; `rest default` takes every open default. Once nothing is open, the agent writes the Refined goal, at most about 30 lines: the outcome, when it is done, the places, what is out of scope and must not change, the owner's answers, the references and the assumptions.
- **Then the job.** `/new`, then `/jobstart` with no goal, or only `go`: its first Goal entry is the Refined goal, marked `(refined)`, and the refinement leaves `todo.md`. `/jobstart` plans as it does from any goal.
- **In real work** the process works very well (the owner's verdict).

## A job, command by command

The procedures are commands, not standing rules. A command is a template the agent program sends as the message: it fills in the owner's text after the command and attaches the files the template names as read results, without a permission ask and also from outside the project ("Gotchas of the agent program", below). So the instruction arrives at the moment it applies, with the files' current content. The launcher fills the session folder, the scope and the read budget into the templates at each start.

| Command | The owner sends it | The agent |
| --- | --- | --- |
| `/jobrefine <input>` | before a job, when its goal is hurried or needs facts from outside the project | writes a refinement into `todo.md`, asks what the input leaves open and writes research briefs; changes nothing in the project ("Refining a goal first", above) |
| `/jobstart <goal>` | to open a job; with no goal, from a refinement's Refined goal | reads the inventory whole and opens the job in `todo.md` before its first edit: the goal as its first Goal entry; the design; the decisions; steps, each with its reads and a "done when"; Progress empty. Then it stops for the owner's review ("Where the agent stops", below) |
| `/jobnext <request>` | with each follow-up that changes the code | adds it to `todo.md` as steps before any edit for it, then stops for review |
| `/jobsleep` | before a new conversation: at the read budget, or when the context fills | brings `todo.md` up to date, checks each open step's reads, and overwrites `dreams.md` with a checkpoint; no edits |
| `/jobresume` | in a new conversation, after a later start, or after `/compact` | takes the job from `todo.md`, `dreams.md` and `knowledge.md` alone, says where it stands and waits |
| `/jobreview` | in a new conversation, on the plan or the changes | reviews them as an adversary and reports; changes nothing ("Reviewing a job", below) |
| `/jobend` | once the owner has tested and deployed the work | folds what lasts into `knowledge.md`, resets `todo.md` and `dreams.md`, and answers with how many of `knowledge.md`'s lines it added, changed and removed |

Questions, answers, "go" and test results stay plain messages.

- **Why commands.** Every call carries the same system text, so a rule about a later point of a conversation (a follow-up goes into the plan before its edits; after a summary, read the plan first) wasn't followed reliably, however it was worded. A procedure sent with the request at the point it applies was. In one benchmark run, every follow-up sent as `/jobnext` went into `todo.md` before its edits; of those sent as plain messages, one in three did.
- **Plan upkeep in moderation.** Asking for one plan update per milestone and a lean plan halved the calls that only wrote the plan: 6–8 against 12–18 after each request's first.
- **Ticks** go on a step only once its edits are made and read back.
- **`todo.md` keeps the owner's words apart from the agent's.** Each request or answer is a Goal entry, numbered and dated (G1, G2 …) and quoted, with nothing of the agent's added. A decision names its source: the Goal entry that states it, the code, `knowledge.md` or `agent`; `/jobend` writes a decision that a Goal entry states as `owner`. Design lines name each place without reasons, and a Progress entry is one line. Why: attribution drifted, since the owner's words and the agent's paraphrase looked alike and one date couldn't point to one entry; and the file grew, while every command attaches it whole and session files don't count against the read budget.
- **Questions only about what the owner decides:** what the feature does or keeps, behaviour its users see, a policy. When the goal leaves one open, `todo.md` first holds only the Goal and Open questions, and the agent asks them all at once. Internal shape (signatures, return values, names, where a helper lives) it decides itself and records under Decisions for review. A rule's example steers the questions: one that named "where a rule or setting lives" had the agent asking about internal shape.
- **Answers don't list changes.** `todo.md` names the files and their changes (Design, Progress), and the owner reads the diff in the editor; a change list in an answer is output spent twice.
- **Review `/jobend`'s diff of `knowledge.md` before committing it:** the reasons, sources and dates the agent writes there aren't reliable.

## Where the agent stops

The agent runs unattended and stops only at the read budget, at a stop point its instructions set, or at the job's end.

- **A change to the job's scope** in `todo.md`: a new job's steps, a `/jobnext` request's, a step added, changed or removed mid-job, the Design changed. The agent answers with the number of steps, their planned reads in total and any open questions, and waits. Changes the owner asks for go into `todo.md`, and it stops again; "go" starts the steps. Ticks, Progress lines and Decisions that leave the scope as it is don't stop it.
- **The owner's `go`.** A `/jobstart` goal or `/jobnext` request whose last line is `go` waives that stop for itself: the agent writes `todo.md` and works through the steps in the same answer, while the owner's questions, a knowledge gap and the read budget still stop it. The agent proposed exempting small requests (one step, one file) instead; declined, since the smallest change can carry a side effect ("What a change affects", below).
- **A knowledge gap:** something reading the project can't settle, such as how code behaves when it runs or whether a change works. The agent records it under Open questions and describes it. The owner may know the answer, so a test procedure comes only when he asks for one.
- **Questions it was asked, the review's report and the agent program's permission asks** end an answer too.
- **At the read budget** it brings `todo.md` up to date and stops in one line, leaving the choice to the owner ("A new conversation", below).
- **Why:** the owner reviews `todo.md` before any work and may change it first. With a context bound by VRAM, conversations reset routinely, so the budget only has to keep a request from overflowing and leave room for the checkpoint.

## Code economy

- **A requirement.** A job adds as little code as its goal needs, and a second copy of logic the project has is a defect. A copy is not only a function that computes the same thing but any sequence of steps an existing function performs, a repeated sequence of calls to existing functions included, however short the calls or different the end (a write instead of a display).
- **Finding one:** for each new function or block, the agent greps the project for the functions, queries and keys it would use.
- **Extract, or ask:** the shared part goes into one function, the existing caller included, in one step and without asking; a branching block goes whole. The agent asks only when sharing would change what an existing caller gets. It never keeps a copy.
- **In the Design,** each new function or block ends with `repeats: none` or `repeats: <path>:<lines>, extracted into <name>`, and with no other form.
- **The author keeps a copy anyway,** with an explanation: the calls are thin, the end differs, the extraction would be a big refactor. Rules closing each of those reasons didn't change that; rewriting the Design line, it repeated the old one. What catches it doesn't share the author's reasoning: a reviewer in a new conversation ("Reviewing a job", below) and a mechanical check, the metrics, which flag every `repeats:` line in neither form. So before accepting a job whose Design adds functions, the owner has the plan reviewed and passes on the findings he accepts with `/jobnext`.

## What a change affects

- **Readers, not only copies.** Each Design line ends with `affects: none` or `affects: <reader>: <what changes for it>`, before any `repeats:`. A reader is code in the project that reads what the line changes, found by grep: its callers, and whatever is keyed on a changed name, slug, key, option or version. It is also what the agent knows the platform derives from the change, named without verifying.
- **A side effect is the owner's decision.** A change the request doesn't ask for, that users see or that touches stored data, is an open question, not a design choice.
- **The platform stays outside.** The agent sees only the project (a plugin, say, not its host application), so it names only what it knows of the platform, and the platform facts a session relies on go into its `character.md`. A first wording that had it weigh what the platform derives and say how sure it was invited reasoning it couldn't settle.
- **A side effect outside the project went unnamed.** A rename in the project changed identifiers the host application derives from it (a menu title, and the screen ids of the submenus under it), and neither the design nor the review named it: the design's fields recorded copies, not readers, and the agent sees only the project. `affects:` and the session's `character.md` are the fix; the review checks `affects:` after `repeats:` ("Reviewing a job", below), and the metrics flag a Design or `repeats:` line without it.

## Reviewing a job

- **`/jobreview`, in a new conversation,** so the reviewer doesn't share the author's reasoning. Before any step is done it reviews the plan instead: the code each Design line changes or follows, its `repeats:` lines first, then its `affects:` lines. A review in the author's conversation shares the author's reasoning: run there once, it missed the side effect the job had brought in.
- **As an adversary.** It attaches `todo.md` and `knowledge.md`, takes the files `todo.md` names as changed as given, and treats everything else there (what was done, how and why, the ticks) as claims to check. It rereads those files from disk, states its reads with their line ranges first, and stays within the read budget; at the budget it reports what it has instead of stopping.
- **The report:** findings, repeated logic first whatever a `repeats:` line says, then what the changes affect (a reader in the project that no `affects:` line names, or one the change breaks), comments written for anyone but the code's reader among the rest, each with category, severity, path and lines, the lines quoted, why, and what shows it; questions it couldn't settle by reading, a platform behaviour it knows among them; each ticked step's "done when", met, not met or not verifiable; what it didn't review.
- **It changes nothing.** The owner passes on the findings he accepts with `/jobnext`.
- **Comments are written for the code's later reader:** what the code does and why, without attribution, a reference to the request or a review, or a defence of a choice; a reason the owner gives goes under Decisions unless he asks for a comment. The rule is in the build prompt, since comments had copied `todo.md`'s register, and one answered a review.
- **A change the list leaves out isn't reviewed.** Keeping `todo.md`'s list of changed files right is the author's job; the owner compares it with the editor's view of the changes. The list doesn't come from the repository: the agent account can't reach it, and a shell command in a command template would go past the shell's deny ("Gotchas of the agent program", below).

## Across compactions, conversations and shutdowns

```
/jobstart, /jobnext … ─┬─ budget used up, context filling:  /jobsleep, /new, /jobresume
                       ├─ overflow, no checkpoint:          /compact, /jobresume
                       ├─ stop or shutdown:                 start again, then /jobresume
                       ├─ a review:                         /new, /jobreview
                       └─ tested, accepted:                 /jobend
```

### Compaction is manual

- **What went wrong when it was automatic.** OpenCode decides whether to compact before each call, from the previous call's tokens; the tool output added since isn't counted. In the reference build, at a 64k context, one step read four large files at once, added ~60k tokens and overflowed from well below the limit; the overflow recovery repeated the turn, and the conversation looped. A larger context with a reserve that held the largest step stopped the loop, but automatic summaries still lost the reasons behind decisions.
- **Now automatic compaction is off.** A request that overflows ends with an error and leaves the conversation idle: nothing loops, and nothing on disk is lost. The owner watches the context in the client and sends `/jobsleep` while there is still room for its answer, then `/new` and `/jobresume`: a new conversation carries no stale reasoning. `/compact` is for an overflow, when no checkpoint could be written: `/compact` and `/jobresume`; `todo.md` is on disk, so only what was learned since the last checkpoint is lost.
- **What a compaction keeps** (1.19.5). It is one call on the conversation's model, without tools, whose system text is only the compaction prompt. It gets the history as text, reasoning and tool inputs whole and each tool result cut to 2,000 characters, and fills a fixed summary template (objective, details, completed, active and blocked work, next move, relevant files). The latest turns stay verbatim after the summary, up to the smaller of 15,000 tokens and a quarter of the usable context. The request survives only as the summary's objective unless it is in that tail, the built-in todo list isn't put back, and a manual compaction doesn't continue by itself.
- **Hence `/jobresume`,** which attaches the files by their real paths. The summary can get the session folder's path wrong, and its next move can be older than the kept tail, such as finishing a request the tail shows done. The files win over the summary. It takes the job from them alone, reads and changes nothing else, says where the job stands and waits: the next step starts when the owner says so.
- **The compaction prompt** is replaced ([`coding-templates/prompts/compaction-agent.txt`](coding-templates/prompts/compaction-agent.txt)): the summary lists the open job's file first, makes reading it the first next move, names the next step without telling the agent to take it, and keeps each decision with its reason and source, taken from the messages and tool results rather than from options the reasoning dropped.
- **Short contexts need the checkpoint earlier.** On the reference build's smallest context, 131k, one large step near the limit ends the request with an overflow; send `/jobsleep` well before it.

### A new conversation

- **The read budget counts per conversation,** over all its answers, from its start or its last compaction. Before a step that would pass it, the agent brings `todo.md` up to date and stops in one line, leaving the choice to the owner: usually `/jobsleep`, then `/new` and `/jobresume`.
- **To continue an earlier conversation** instead, attach, pick it from the client's session list, and send `/jobresume`.

### Server runs and shutdowns

- **A job lasts over any number of server runs.** The stop takes the agent's access away and lists the project's uncommitted changes, ignored files and session files included: information for review, not the end of the job.
- **The start refuses uncommitted changes only where a later run would read them as instructions or memory without the owner's review:** `knowledge.md`, and every `AGENTS.md` or `CONTEXT.md` anywhere in the project ("What the agent program loads unasked", below). Everything else may stay uncommitted between runs and is listed as information: the code, `todo.md`, `dreams.md`, and the owner's own edits to the rule files, which the agent can't write. Refusing every uncommitted change, as the reference build first did, meant a job couldn't go on after a stop or a shutdown without committing or discarding half-done work.
- **The start also checks** that the import is committed, that the project holds no repository metadata, that the session's files have no placeholder left, that the permissions match their data, and that the video pipeline isn't running. It warns when the inventory is missing or out of date (by hash, without a model call). It unloads the router's models so the coder loads alone, and warns when other processes still hold 512 MiB or more of GPU memory ([`../1-hardware/memory-model.md`](../1-hardware/memory-model.md)).
- **A shutdown leaves the server's record behind.** The launcher sees that its process is gone, takes the agent's access away as a stop would, and starts again on the same project and session; then `/jobresume`.

## Reads within a budget

- **The problem.** The agent has no shell, so it can't see a file's size before reading it, and with compaction manual nothing stops an oversized request. A real job on a large codebase overflowed at 226k tokens in a subagent exploring the code, and at 249k in the main conversation, reading whole files.
- **The inventory** maps the scope. The coding launcher writes it as the owner, not the agent: one line per file, its path first so that a search for the name finds it, then its lines, its tokens as the read tool returns it, a short hash, and a description of at most 80 words that the coder model writes with the least reasoning its chat template allows, with room left for the reasoning a model still does there ([`coding-templates/prompts/inventory-entry.txt`](coding-templates/prompts/inventory-entry.txt)). A file longer than one read gets a line of totals and one line per read range, each range described with the earlier ranges' descriptions in view. It covers the files the repository tracks or would track in the scope, without session folders; binary files, images, PDFs and empty files get no description.

  ```
  <path> · <lines> lines · <tokens> tokens · <hash> · <description>
  <path> · <lines> lines · <tokens> tokens · <hash> · <n> reads
  <path> [<first line>–<last line>] · <lines> lines · <tokens> tokens · <description of the range>
  ```

- **Counts from the tokenizer,** measured as the coder's prompt tokens with the file less a prompt's without it. Estimates from bytes were off by up to 27%: the reference project's files ranged from 0.31 to 0.54 tokens per byte. Counts belong to the tokenizer that made them, and another model counts the same code differently, so after a switch of the coder, count the scope again (delete the inventory and rerun it). llama-swap passes a request to a model's server (`/upstream/<model>/tokenize`), which counts a text with that model's own tokenizer without a model call.
- **A description per read range,** because one description of a 180k-token file is too coarse to plan by.
- **The read tool's limits set the ranges** (1.19.5): at most 2,000 lines, 2,000 characters per line and 50 KB per call. 50 KB of code is 16–33k tokens, up to half the budget. A longer line is cut, so the inventory flags minified files.
- **Incremental.** A rerun describes only the files whose hash changed and writes the inventory after each one, so a run cut short continues. Rerun it whenever files in the scope change: after copying in a new version, and during a job once the agent has changed files there. Commit it with the project. It is a map, not facts.
- **The read budget** is the one the profile sets for the coder's model, otherwise a third of its context: 65,536 tokens at 192k, the same pinned at 262k, 10,922 at 32k ([`../1-hardware/sizing-your-own.md`](../1-hardware/sizing-your-own.md)). It counts over all of a conversation's answers, since what was read stays in the context until a reset. `/jobstart` reads the inventory whole and plans steps that each list their reads with their tokens; the design's reads are the steps' reads and stay under half the budget, so the first steps can run in the same conversation. Each step is planned for a fresh conversation, its edited files included even when already read, and fits one budget; a job's reads have no cap, and planned reads count only once made. Later the agent looks entries up with grep, and a file over 3,000 tokens is grepped for its declarations and read by range. Reads count at the inventory's figures, part of a range in proportion to its lines, and a file the inventory doesn't list at 20 tokens per line; session files and search results don't count. The rest of the context holds the agent program's own prompt (~7,000 tokens before any project content), the session files, the model's earlier reasoning, which stays in the prompt ("Prompts and configuration", below), and the answers and edits.
- **Each step's result is on disk when it ends:** its edits or, for a step that only reads, what later steps need from it, written into `todo.md`'s design, so a new conversation continues without reading it again.
- **No subagents:** a subagent reads outside the budget, and the 226k overflow was one.
- **What it gave:** the first real job after the inventory finished in one conversation, its largest prompt 75k tokens of 192k.
- **Large scopes:** a mid-sized scope's inventory is ~10% of the budget. One past ~10–15% would need two levels, an index plus per-folder detail; not built.

## What the agent program loads unasked

Each of these lets a file in the project steer a later run, and the agent can write files in the project. All were found in 1.19.5's source.

| What | 1.19.5 does | The reference build |
| --- | --- | --- |
| A config file or config folder in the project | reads it after the server's own config, permissions included; the folder's plugins run code | project config switched off. That also drops the project's root `AGENTS.md` from the system prompt, so the launcher adds it back to the instruction list, after the owner's files |
| `AGENTS.md` or `CONTEXT.md` in a folder | the read tool attaches the first of them in each folder between the file read and the project root, on every read; no switch turns it off | the start refuses any of them uncommitted |
| Skills in the project's skills folder | loads them | switched off; the launcher's status lists the program's skills and flags any from files. One built-in skill is registered whatever the switch, and offered in every run |
| `CLAUDE.md` | reads it as instructions | switched off |

The client, which runs as the owner:

- **It searches for a config file** in the folder it starts in and every folder above, even with project config off, and rewrites what it finds. It also loads plugins from its interface's config files, and plugins run code. Start it in a folder neither workbench account can write, nor any folder above it; the launcher uses the agent program's own folder.
- **Its shell commands** run on the server, as the agent account, in the project, without the agent's tool rules: they count as the owner's own. Whoever has the server's password can use them, so the password stays the owner's.
- **Quitting it prints a command** to continue the conversation. That command runs whatever copy of the agent program is on the owner's path, as the owner, outside the workbench. Attach through the launcher instead.

## Prompts and configuration

- **One system message:** the program's built-in prompt, the environment, then the instruction files. Qwen3.6's chat template puts the tool definitions first, so the instruction files end the system turn: they reach every call and outlast compaction.
- **The built-in prompt wins over instructions.** Models followed its "Doing tasks" section and the todo tool's description (a todo list for any task of three or more steps) over a rule in the instruction files. So the build agent gets a prompt of its own ([`coding-templates/prompts/build-agent.txt`](coding-templates/prompts/build-agent.txt)), the built-in one reconciled with the workbench's rules and with "Doing tasks" replaced by the job procedure, and the todo tool is denied, since `todo.md` is the task list. The built-in prompt contradicts the setup: "no comments" against the project's own comment style, linting and the shell against no shell. Its URLs, feedback instructions and examples, and its advice to guess a file's purpose from its name, don't fit either, so they go. Re-derive the prompt from the new built-in one after every update of the agent program.
- **The standing instructions** ([`coding-templates/standing-instructions.md`](coding-templates/standing-instructions.md)) hold the workbench's rules and process, the same for every project: the session files and `todo.md`'s form (a refinement isn't a job); `todo.md` written before the first edit; questions only about the owner's decisions; scope changes waiting for the owner unless the request ends with `go`; designing a change (every place, what reads it, code economy); reads within the budget; where the agent works and what it leaves alone (repository metadata, the agent program's config files, `AGENTS.md`, secrets); what it can't do (no shell, network, git or test runs); answers that don't list changes; knowledge gaps, and test procedures on request in a fixed form (purpose, working folder, whether it reads or runs the code, a command that pastes as it is, the expected result, what to paste back); the language of answers and of the code. A session's `way-of-working.md` adds only what is particular to it.
- **Instructions can't target one model:** instruction files apply to every model, prompts to agents. A rule for one model would go into its chat template.
- **Titles.** The title request is sent beside the conversation's first call, which waits behind it, since the model server serves one request at a time; it cost 15–40 s before the first answer. The configuration sends it with the least reasoning each chat template allows. No separate small model is set, and the agent program knows one model, so titles and compactions never swap models.
- **Earlier reasoning stays in the prompt.** The agent program sends every earlier answer's reasoning back, and the reference models' chat templates render it, earlier turns included, so a conversation's prompt grows by each answer's whole output, and most of a long conversation's prompt is the model's own earlier output. Dropping it would change the prompt after the first request at every follow-up and lose the prompt cache there, and the whole conversation's reasoning keeps the model's thinking accurate, while `/jobsleep` distils it into a fresh conversation near the cap. So it stays, and the budget leaves room for it.
- **Reasoning switches belong to the chat template.** Each template has its own (Qwen's `enable_thinking`, Inkling's `reasoning_effort`), and a switch the template doesn't know is ignored without an error. The model server shows its template in `/props`; read the switch there. The configuration sends both where reasoning should be least.
- **A template can also refuse a value.** Qwen4-35B-A3B's takes `reasoning_effort` only as `xhigh`, `high`, `low` or `off`, and raises an error on `enable_thinking: false` beside an effort set for the whole server. The title and inventory requests send `none` with `enable_thinking: false` to every candidate, so they failed with HTTP 500. The fix keeps one configuration for every candidate: a copy of the model's template with one added line that turns both into `off`, loaded with the server's `--chat-template-file`, and derived again whenever the model's own template changes. The router replaces environment macros throughout its configuration before parsing it, so the command can name the copy by the workbench's root (`${env.<name>}`) without a macro of its own.
- **The lowest effort may still reason.** Inkling 2 Mini reasons at `none` too, for most of its output in a listing task, so a call that wants a short answer needs a `max_tokens` with room for the reasoning.
- **Sampling.** The program sends none for the workbench's own model IDs, so the model server's defaults apply. Set per-model options where the model card asks for other values.
- **Output limit:** a third of the context; 1.19.5 caps it at 32,000 tokens.
- **1.19.5's keys differ from the current docs:** `permission`, `provider`, `autoupdate` and `snapshot`, where the docs describe `permissions` as a list, `providers`, `update` and `snapshots`. The program's own debug commands print the resulting configuration and an agent's resulting rules; check with them, not with the docs.
- **Permission rules** from the configuration apply to every agent after its own defaults; an edit rule also overrides plan mode's no-edit rule.
- **Plan mode,** without the program's experimental switch, is only a read-only reminder: no plan file and no way out of it. The job's plan is `todo.md`.

## Choosing the coder

- **The agent program knows one model, `coder`, and the profile decides which model that is.** The profile marks its coder candidates, and the coding launcher moves the role among them while nothing runs, since the router reads its profile only when it starts. The reference build's candidates on the GPU are Qwen4-35B-A3B on Basalt, which holds the role on trial, Qwen4-35B-A3B on llama.cpp, Inkling 2 Mini and Qwen3.6 35B-A3B; on the integrated GPU, Qwen3.6 ([`../1-hardware/reference-build.md`](../1-hardware/reference-build.md)).
- **The limits, the budget and the prompts follow the model.** The start takes the context of the model holding the role, an output limit of a third of it and the read budget the profile sets for it, otherwise a third of its context, and names the model in the client.
- **After a switch, a new conversation** (`/new`, `/jobresume`). A conversation built on a larger context may not fit a smaller one, and under the same model ID the agent program would replay the earlier model's reasoning as the new one's.
- **A candidate can run on another engine.** The router starts any command that serves the same API, so a candidate on Basalt sits beside the llama.cpp ones and nothing else changes. Before its first real job, check live what the agent depends on: tool calls streamed in OpenAI's shape; `usage` in streamed answers, which the agent program's overflow judgement and the read budget need; the title and inventory requests' reasoning switches; earlier reasoning kept in the prompt; and a `max_tokens` past the context's end clamped rather than refused (the agent program asks for 32,000, so a long prompt would otherwise fail). The launcher reads the context from the engine's own flag too.
- **Models are judged by the owner in real work,** not by a synthetic bake-off.

## Watching the agent work

- **The report** reads the agent program's session database, read-only: the owner's requests; each model call's prompt tokens (new and cached), output tokens, the wait before its answer started and its writing time; each tool call with its run time and result; compactions; then the totals. A call's time in the database starts at its first streamed token, so loading the model, reading the prompt and queueing behind the title request come before it; the report shows that wait separately. That holds for llama.cpp. Basalt streams a role chunk before it reads the prompt, so the reading falls into the writing time, and it reports reasoning tokens apart, which the output count seems to leave out: compare engines by their own logs (read from the numbers of one job, not checked in the code).
- **Its metrics** sum a conversation for comparing runs, per request: calls, tokens, waits, tools, reads and failures; whether `todo.md` was written before the request's first edit in the project; each step's ticks against the edits and reads behind them; the writes to session files, and any session file written outside its folder; the first tool call after a compaction; each `repeats:` line in neither of its two forms; each Design or `repeats:` line without `affects:`, or with it after `repeats:`.
- **A synthetic benchmark** compared prompt and configuration changes: a small synthetic project, a fixed protocol of the commands (a multi-file feature, a follow-up with a test procedure, a checkpoint, a compaction, a resume, a follow-up building on both, the end), a rubric kept outside the project, run unattended over the server's API, with permission asks and questions rejected. Two identical runs differed by 22% in time and output and by 43% in calls, so one run shows only large effects. It never judged a job properly; real jobs are the test.
- **The agent's own assessment** of a job covered its cost (reads, round trips, its own slips), not what the job missed: the missed side effect, the comments and a wrong attribution were found outside it. Of its proposals, three were declined, each for a reason: in-context reads for the review (a review in the author's conversation shares its reasoning), whole-file writes of `todo.md` (output is the time), and no scope stop for small requests (the owner's `go` instead).

## Review and hand-back

- **The owner reviews** in the editor through the root's repository at any point, and commits the session's files with the project.
- **Accepted changes are copied out** to the real project by hand; a patch export is an option the reference build hasn't built.
- **The agent's code runs with the owner's rights** once the owner tests it ([`../2-architecture/isolation.md`](../2-architecture/isolation.md)).

## Gotchas of the agent program

Seen in 1.19.5.

- **Grep returns matching lines only,** at most 100, and searches hidden folders, so the session files, other sessions' included, show in the agent's searches; glob leaves them out.
- **Glob finds nothing when its pattern is a full path;** a pattern of `**/*` with a path works, and the read tool lists a folder.
- **Write replaces a file the conversation hasn't read; edit refuses one,** so a step's reads include every file it edits.
- **What a refusal looks like to the agent:** a rule, "The user has specified a rule …"; the owner at an ask, "The user rejected permission …"; the operating system, an unknown file-system error from `FileSystem.stat` or `EPERM` from a folder listing, because the read tool looks at a file before it checks its rules and passes on only "not found"; a path outside the project that doesn't exist, "File not found", before any rule.
- **The agent refuses outside paths by itself,** following its instructions, before any tool runs. To test the program's own rule, give the server a test instruction file for one run.
- **A command template's `` !`…` `` runs a shell command** on the server, as the agent account, with no permission check, past the shell's deny. The templates avoid it. The server fills in `$ARGUMENTS` before it runs those and attaches each `@<path>`, so text pasted into a command's arguments, web content included, could run a shell command as the agent account or attach a file: research answers go in files, never in the arguments.
- **The client's shell commands (`!`) run on the server** as the agent's account, in the project folder, without the program's permission rules: they count as the user's own. That makes them the way to run a real test program as the account ([`../2-architecture/verification.md`](../2-architecture/verification.md), "Account activity audit"); run only programs you have read.
- **The session database is no audit record.** Deleting a session deletes its tool calls with it, the agent's account can write the database, and a program run as that account never appears in it. What the account did is in the operating system's records.
- **A command's `@<path>` attachments are read from outside the project too,** without a permission ask, and a path that doesn't exist is dropped without an error.
- **It searches upward for a repository** and takes the first one it finds as the project. The agent account can't see the root's, so the server runs with no repository and only the project folder counts as inside; a scratch folder for a probe needs a repository of its own ([`../2-architecture/verification.md`](../2-architecture/verification.md), "Offline probe").

## On your build: a checklist

- [ ] The budget's stop exercised in a real job: the agent stops before the step that would pass it, with its one line.
- [ ] A mangled session path: the agent can get the session folder's path wrong in an edit or a summary, and a write there creates a session file outside its folder. The stop's listing shows it; the metrics flag it.
- [ ] An inventory that outgrows ~10–15% of the budget, which needs two levels.
- [ ] A small context: only small scopes fit, and where prompt reading is slow each compaction costs minutes.
- [ ] After every update of the agent program: its configuration keys checked against its source, the build prompt re-derived, compaction, reasoning and title handling rechecked, the offline probe and the agent access check rerun.

## The templates

[`coding-templates/`](coding-templates/) holds the reference build's own files as templates: the server configuration, the standing instructions, the build, compaction and inventory prompts, the seven commands and the five session files, with what each becomes and how it is filled in ([`coding-templates/README.md`](coding-templates/README.md)). They ran with OpenCode 1.19.5 and the reference coder; adapt them to your model, your shell and your agent program's version.
