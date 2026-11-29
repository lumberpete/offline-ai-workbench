# The coding agent

A model-driven agent that edits a copy of one project at a time, as its own account, with no shell, no code execution and no network. The owner reviews every diff in git and runs every test. Its confinement is in [`../2-architecture/isolation.md`](../2-architecture/isolation.md); this page is how it is used: sessions, jobs, reads within a budget, and the behaviour of the agent program that shaped them. The templates are in [`coding-templates/`](coding-templates/).

The reference build runs OpenCode 1.19.5: its server as `lab-agent`, its terminal client as the owner, on the reference coder (Qwen3.6 35B-A3B at a 192k context; [`../1-hardware/reference-build.md`](../1-hardware/reference-build.md)). What this page says about OpenCode was read in 1.19.5's source or seen in it. Recheck it on a newer version: configuration keys, prompts and compaction change between versions.

## What the agent can do, and why no more

- **Tools:** read, list, search and edit inside the granted project. Denied: the shell, web fetch and search, subagents and the built-in todo list; formatters, language servers, snapshots and MCP servers are off, because each starts a program. A tool denied for every pattern disappears from the model's tool list, so the model doesn't try it. The same tool call three times in a row asks the owner.
- **Tests:** the agent writes test procedures in full; the owner reviews the code they execute and runs them outside the workbench ([`../2-architecture/isolation.md`](../2-architecture/isolation.md), "Keeping the owner's tools safe").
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
| `way-of-working.md` | the owner | permissions, process, when to stop | reads |
| `knowledge.md` | the agent at `/jobend`; the owner approves it by committing | goals, product, constraints, decisions with their reasons | edits, only at `/jobend` |
| `todo.md` | the agent | the open job: goal, design, decisions, steps, progress | edits |
| `dreams.md` | the agent | one checkpoint, overwritten at each `/jobsleep` | edits |
| `inventory.md` | the coding launcher, as the owner | the map of the scope ("Reads within a budget", below) | reads |

- **Enforced, not asked.** The session folder carries one permanent deny for the agent account on writing, creating, deleting, renaming and changing permissions, the folder itself included. The agent's three files get a modify of their own per run, which outranks the inherited deny. So the agent can't touch the owner's rule files or the inventory, nor create files beside them ([`../2-architecture/isolation.md`](../2-architecture/isolation.md)).
- **The rule files come first.** The launcher copies them into the agent's config folder, read-only to it, and lists them first in the agent's instructions, ahead of the workbench's standing instructions and the project's own.
- **Placeholders.** The templates mark what the owner fills in as `[[owner: …]]`, and the start refuses while one is left, so a half-filled session can't run.
- **Kept short.** `knowledge.md` holds one fact per line, about 100 lines at most, merged or replaced rather than grown; `dreams.md` is about 40 lines, in one write.
- **Line endings.** The agent's write tool writes exactly the text the model gives it, so line endings and the final line break vary by call. Keep the agent's three files as it writes them (LF, with a final line break), or its first write shows as a whole-file change.
- **Why files.** After an automatic compaction in a real job, the model reopened decisions it had settled before coding: the summary had kept the decisions and few of their reasons. A file outlives compactions, conversations and server runs, and writing the design down before coding keeps it out of one long, shifting draft in the model's reasoning. Files in the project also give the owner one place per project for what the agent should know, the open job and a checkpoint, owned and reviewed through git.

## A job, command by command

The procedures are commands, not standing rules. A command is a template the agent program sends as the message: it fills in the owner's text after the command and attaches the files the template names as read results, without a permission ask. So the instruction arrives at the moment it applies, with the files' current content. The launcher fills the session folder, the scope and the read budget into the templates at each start.

| Command | The owner sends it | The agent |
| --- | --- | --- |
| `/jobstart <goal>` | to open a job | reads the inventory whole and opens the job in `todo.md` before its first edit: the goal in the owner's words, dated; the design; the decisions; steps, each with its reads and a "done when"; Progress empty |
| `/jobnext <request>` | with each follow-up that changes the code | adds it to `todo.md` as steps before any edit for it, then works on it |
| `/jobsleep` | when the context fills, or before a new conversation | brings `todo.md` up to date and overwrites `dreams.md` with a checkpoint; no edits |
| `/jobresume` | after `/compact`, in a new conversation, or after a later start | continues from `todo.md` and `dreams.md` without redoing what is done |
| `/jobend` | once the owner has tested and deployed the work | folds what lasts into `knowledge.md`, lists the changed files, resets `todo.md` and `dreams.md` |

Questions, answers, "go" and test results stay plain messages.

- **Why commands.** Every call carries the same system text, so a rule about a later point of a conversation (a follow-up goes into the plan before its edits; after a summary, read the plan first) wasn't followed reliably, however it was worded. A procedure sent with the request at the point it applies was. In one benchmark run, every follow-up sent as `/jobnext` went into `todo.md` before its edits; of those sent as plain messages, one in three did.
- **Plan upkeep in moderation.** Asking for one plan update per milestone and a lean plan halved the calls that only wrote the plan: 6–8 against 12–18 after each request's first.
- **Ticks** go on a step only once its edits are made and read back.
- **Review `/jobend`'s diff of `knowledge.md` before committing it:** the reasons, sources and dates the agent writes there aren't reliable.

## Across compactions, conversations and shutdowns

```
/jobstart, /jobnext … ─┬─ context filling:   /jobsleep, /compact, /jobresume
                       ├─ budget used up:    /jobsleep, /new, /jobresume
                       ├─ stop or shutdown:  start again, then /jobresume
                       └─ tested, accepted:  /jobend
```

### Compaction is manual

- **What went wrong when it was automatic.** OpenCode decides whether to compact before each call, from the previous call's tokens; the tool output added since isn't counted. In the reference build, at a 64k context, one step read four large files at once, added ~60k tokens and overflowed from well below the limit; the overflow recovery repeated the turn, and the conversation looped. A larger context with a reserve that held the largest step stopped the loop, but automatic summaries still lost the reasons behind decisions.
- **Now automatic compaction is off.** A request that overflows ends with an error and leaves the conversation idle: nothing loops, and nothing on disk is lost. The owner watches the context in the client and sends `/jobsleep` while there is still room for its answer, then `/compact`, then `/jobresume`. At the limit, `/compact` and `/jobresume` without a checkpoint: `todo.md` is on disk, so only what was learned since the last checkpoint is lost.
- **What a compaction keeps** (1.19.5). It is one call on the conversation's model, without tools, whose system text is only the compaction prompt. It gets the history as text, reasoning and tool inputs whole and each tool result cut to 2,000 characters, and fills a fixed summary template (objective, details, completed, active and blocked work, next move, relevant files). The latest turns stay verbatim after the summary, up to the smaller of 15,000 tokens and a quarter of the usable context. The request survives only as the summary's objective unless it is in that tail, the built-in todo list isn't put back, and a manual compaction doesn't continue by itself.
- **Hence `/jobresume`,** which attaches the files by their real paths. The summary can get the session folder's path wrong, and its next move can be older than the kept tail, such as finishing a request the tail shows done. The files win over the summary. It reads the files of the step in progress again; where they show more done than `todo.md` does, it corrects `todo.md` first, then continues from the first step not done.
- **The compaction prompt** is replaced ([`coding-templates/prompts/compaction-agent.txt`](coding-templates/prompts/compaction-agent.txt)): the summary lists the open job's file first, makes reading it the first next move, and keeps each decision with its reason and source, taken from the messages and tool results rather than from options the reasoning dropped.
- **Short contexts compact earlier.** On a model with a 49k context, one large step near the limit ends the request with an overflow; compact well before it.

### A new conversation

- **The read budget counts per conversation,** from its start or its last compaction. Before a step that would pass it, the agent brings `todo.md` up to date and stops with one line: send `/jobsleep`, then `/new` and `/jobresume`.
- **To continue an earlier conversation** instead, attach, pick it from the client's session list, and send `/jobresume`.

### Server runs and shutdowns

- **A job lasts over any number of server runs.** The stop takes the agent's access away and lists the project's uncommitted changes, ignored files and session files included: information for review, not the end of the job.
- **The start refuses uncommitted changes only where a later run would read them as instructions or memory without the owner's review:** `knowledge.md`, and every `AGENTS.md` or `CONTEXT.md` anywhere in the project ("What the agent program loads unasked", below). Everything else may stay uncommitted between runs and is listed as information: the code, `todo.md`, `dreams.md`, and the owner's own edits to the rule files, which the agent can't write. Refusing every uncommitted change, as the reference build first did, meant a job couldn't go on after a stop or a shutdown without committing or discarding half-done work.
- **The start also checks** that the import is committed, that the project holds no repository metadata, that the session's files have no placeholder left, that the permissions match their data, and that the video pipeline isn't running. It warns when the inventory is missing or out of date (by hash, without a model call). It unloads the router's models so the coder loads alone, and warns when other processes still hold 512 MiB or more of GPU memory ([`../1-hardware/memory-model.md`](../1-hardware/memory-model.md)).
- **A shutdown leaves the server's record behind.** The launcher sees that its process is gone, takes the agent's access away as a stop would, and starts again on the same project and session; then `/jobresume`.

## Reads within a budget

- **The problem.** The agent has no shell, so it can't see a file's size before reading it, and with compaction manual nothing stops an oversized request. A real job on a large codebase overflowed at 226k tokens in a subagent exploring the code, and at 249k in the main conversation, reading whole files.
- **The inventory** maps the scope. The coding launcher writes it as the owner, not the agent: one line per file, its path first so that a search for the name finds it, then its lines, its tokens as the read tool returns it, a short hash, and a description of at most 80 words that the coder model writes with reasoning off ([`coding-templates/prompts/inventory-entry.txt`](coding-templates/prompts/inventory-entry.txt)). A file longer than one read gets a line of totals and one line per read range, each range described with the earlier ranges' descriptions in view. It covers the files the repository tracks or would track in the scope, without session folders; binary files, images, PDFs and empty files get no description.

  ```
  <path> · <lines> lines · <tokens> tokens · <hash> · <description>
  <path> · <lines> lines · <tokens> tokens · <hash> · <n> reads
  <path> [<first line>–<last line>] · <lines> lines · <tokens> tokens · <description of the range>
  ```

- **Counts from the tokenizer,** measured as the coder's prompt tokens with the file less a prompt's without it. Estimates from bytes were off by up to 27%: the reference project's files ranged from 0.31 to 0.54 tokens per byte.
- **A description per read range,** because one description of a 180k-token file is too coarse to plan by.
- **The read tool's limits set the ranges** (1.19.5): at most 2,000 lines, 2,000 characters per line and 50 KB per call. 50 KB of code is 16–33k tokens, up to half the budget. A longer line is cut, so the inventory flags minified files.
- **Incremental.** A rerun describes only the files whose hash changed and writes the inventory after each one, so a run cut short continues. Rerun it whenever files in the scope change: after copying in a new version, and during a job once the agent has changed files there. Commit it with the project. It is a map, not facts.
- **The read budget is a third of the coder's context:** 65,536 tokens at 192k, 10,922 at 32k ([`../1-hardware/sizing-your-own.md`](../1-hardware/sizing-your-own.md)). `/jobstart` reads the inventory whole and plans steps that each list their reads with their tokens; later the agent looks entries up with grep. Reads count at the inventory's figures, part of a range in proportion to its lines, and a file the inventory doesn't list at 20 tokens per line; session files and search results don't count. The rest of the context holds the agent program's own prompt (~7,000 tokens before any project content), the session files, the model's earlier reasoning, which stays in the prompt ("Prompts and configuration", below), and the answers and edits.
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

- **One system message:** the program's built-in prompt, the environment, then the instruction files. The reference coder's chat template puts the tool definitions first, so the instruction files end the system turn: they reach every call and outlast compaction.
- **The built-in prompt wins over instructions.** Models followed its "Doing tasks" section and the todo tool's description (a todo list for any task of three or more steps) over a rule in the instruction files. So the build agent gets a prompt of its own ([`coding-templates/prompts/build-agent.txt`](coding-templates/prompts/build-agent.txt)), the built-in one reconciled with the workbench's rules and with "Doing tasks" replaced by the job procedure, and the todo tool is denied, since `todo.md` is the task list. The built-in prompt contradicted the rules in three places: answers under four lines against the changed-file list, "no comments" against the project's own comment style, linting and the shell against no shell. Re-derive the prompt from the new built-in one after every update of the agent program.
- **The standing instructions** ([`coding-templates/standing-instructions.md`](coding-templates/standing-instructions.md)) hold the workbench's fixed rules, the same for every project: the session files and `todo.md` written before the first edit; reads within the budget; where the agent works and what it leaves alone (repository metadata, the agent program's config files, `AGENTS.md`, secrets); what it can't do (no shell, network, git or test runs); each final answer with the changed-file list and, when the change needs testing, a test procedure in a fixed form (purpose, working folder, whether it reads or runs the code, a command that pastes as it is, the expected result, what to paste back); the language of answers and of the code. Process and permissions are the session's own, in `way-of-working.md`.
- **Instructions can't target one model:** instruction files apply to every model, prompts to agents. A rule for one model would go into its chat template.
- **Titles.** The title request is sent beside the conversation's first call, which waits behind it, since the model server serves one request at a time; it cost 15–40 s before the first answer. The configuration sends it with reasoning off. No separate small model is set, so titles and compactions follow the conversation's model and never swap models.
- **Earlier reasoning stays in the prompt.** The agent program sends every earlier answer's reasoning back, and the reference models' chat templates render it, earlier turns included, so reasoning takes a large share of the context. Dropping it would change the prompt after the first request at every follow-up and lose the prompt cache there, so it stays, and the budget leaves room for it.
- **Sampling.** The program sends none for the workbench's own model IDs, so the model server's defaults apply. Set per-model options where the model card asks for other values.
- **Output limit:** a third of the context; 1.19.5 caps it at 32,000 tokens.
- **1.19.5's keys differ from the current docs:** `permission`, `provider`, `autoupdate` and `snapshot`, where the docs describe `permissions` as a list, `providers`, `update` and `snapshots`. The program's own debug commands print the resulting configuration and an agent's resulting rules; check with them, not with the docs.
- **Permission rules** from the configuration apply to every agent after its own defaults; an edit rule also overrides plan mode's no-edit rule.
- **Plan mode,** without the program's experimental switch, is only a read-only reminder: no plan file and no way out of it. The job's plan is `todo.md`.

## Choosing the model per conversation

- **A conversation starts on `coder`.** On the GPU profile, optional models are offered beside it and chosen in the client: the reference build offers a dense 27B in two quantisations, one with the better fidelity and a 49k context, one with a 131k context ([`../1-hardware/sizing-your-own.md`](../1-hardware/sizing-your-own.md)). The first call then waits for the swap and the prompt; titles and compaction follow the conversation's model, so it swaps no more.
- **Each model gets its context from its profile,** and an optional model is offered only where the profile defines it.
- **Models are judged by the owner in real work,** not by a synthetic bake-off.

## Watching the agent work

- **The report** reads the agent program's session database, read-only: the owner's requests; each model call's prompt tokens (new and cached), output tokens, the wait before its answer started and its writing time; each tool call with its run time and result; compactions; then the totals. A call's time in the database starts at its first streamed token, so loading the model, reading the prompt and queueing behind the title request come before it; the report shows that wait separately.
- **Its metrics** sum a conversation for comparing runs, per request: calls, tokens, waits, tools, reads and failures; whether `todo.md` was written before the request's first edit in the project; each step's ticks against the edits and reads behind them; the writes to session files, and any session file written outside its folder; the first tool call after a compaction.
- **A synthetic benchmark** compared prompt and configuration changes: a small synthetic project, a fixed protocol of the commands (a multi-file feature, a follow-up with a test procedure, a checkpoint, a compaction, a resume, a follow-up building on both, the end), a rubric kept outside the project, run unattended over the server's API, with permission asks and questions rejected. Two identical runs differed by 22% in time and output and by 43% in calls, so one run shows only large effects. It never judged a job properly; real jobs are the test.

## Review and hand-back

- **The owner reviews** in the editor through the root's repository at any point, and commits the session's files with the project.
- **Accepted changes are copied out** to the real project by hand; a patch export is an option the reference build hasn't built.
- **The agent's code runs with the owner's rights** once the owner tests it ([`../2-architecture/isolation.md`](../2-architecture/isolation.md)).

## Gotchas of the agent program

Seen in 1.19.5.

- **Grep returns matching lines only,** at most 100, and searches hidden folders, so the session files, other sessions' included, show in the agent's searches; glob leaves them out.
- **Glob finds nothing when its pattern is a full path;** a pattern of `**/*` with a path works, and the read tool lists a folder.
- **Write replaces a file the conversation hasn't read; edit refuses one,** so a step's reads include every file it edits.
- **A file the operating system denies** fails with an unknown file-system error, not the program's refusal: the read tool looks at the file before it checks its rules, and passes on only "not found".
- **The agent refuses outside paths by itself,** following its instructions, before any tool runs. To test the program's own rule, give the server a test instruction file for one run.
- **It searches upward for a repository** and takes the first one it finds as the project. The agent account can't see the root's, so the server runs with no repository and only the project folder counts as inside; a scratch folder for a probe needs a repository of its own ([`../2-architecture/verification.md`](../2-architecture/verification.md), "Offline probe").

## On your build: a checklist

- [ ] The budget's stop exercised in a real job: the agent stops before the step that would pass it, with its one line.
- [ ] A mangled session path: the agent can get the session folder's path wrong in an edit or a summary, and a write there creates a session file outside its folder. The stop's listing shows it; the metrics flag it.
- [ ] An inventory that outgrows ~10–15% of the budget, which needs two levels.
- [ ] A small context: only small scopes fit, and where prompt reading is slow each compaction costs minutes.
- [ ] After every update of the agent program: its configuration keys checked against its source, the build prompt re-derived, compaction, reasoning and title handling rechecked, the offline probe and the agent access check rerun.

## The templates

[`coding-templates/`](coding-templates/) holds the reference build's own files as templates: the server configuration, the standing instructions, the build, compaction and inventory prompts, the five commands and the five session files, with what each becomes and how it is filled in ([`coding-templates/README.md`](coding-templates/README.md)). They ran with OpenCode 1.19.5 and the reference coder; adapt them to your model, your shell and your agent program's version.
