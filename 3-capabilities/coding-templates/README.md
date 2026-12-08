# Coding templates

The reference build's coding-agent files, as templates: the server configuration, the standing instructions, three prompts, the seven job commands and the five session files. They ran with OpenCode 1.19.5 and the reference coder. How they fit together, and why, is in [`../coding-agent.md`](../coding-agent.md).

| File | Becomes | Filled in |
| --- | --- | --- |
| [`server-config.jsonc`](server-config.jsonc) | The agent server's configuration, in the agent's config folder | By the launcher at each start: limits, instructions, prompts, commands, placeholders |
| [`standing-instructions.md`](standing-instructions.md) | `AGENTS.md` in the agent's config folder, listed in `instructions` after the session's two rule files | `__SESSION__`, `__SCOPE__`, `__BUDGET__` |
| [`prompts/build-agent.txt`](prompts/build-agent.txt) | `agent.build.prompt`, replacing OpenCode's default prompt | `__SESSION__` |
| [`prompts/compaction-agent.txt`](prompts/compaction-agent.txt) | `agent.compaction.prompt` | `__SESSION__` |
| [`prompts/inventory-entry.txt`](prompts/inventory-entry.txt) | The system prompt of the inventory's descriptions, one request per file or read range, with reasoning off | — |
| [`commands/`](commands/) `jobrefine`, `jobstart`, `jobnext`, `jobsleep`, `jobresume`, `jobreview`, `jobend` | `command.<name>.template` | `$ARGUMENTS` by OpenCode; `__SESSION__`, `__SCOPE__`, `__BUDGET__` by the launcher |
| [`session/`](session/) `character.md`, `way-of-working.md`, `knowledge.md`, `todo.md`, `dreams.md` | A new session's files, written by the launcher's new-session action; `way-of-working.md` without its opening comment, which is for the owner | `[[owner: …]]` by the owner before the first start |

- **Placeholders.** `__SESSION__` is the session folder's path, `__SCOPE__` the scope, `__BUDGET__` the read budget in tokens; the launcher replaces them at each start, in the copies it writes. `[[owner: …]]` marks what the owner writes; the start refuses while one is left. In `server-config.jsonc`, `<…>` marks what you choose once, and `"<prompts/…>"` or `"<commands/…>"` the file whose text the launcher puts there as a JSON string.
- **Paths.** The agent writes paths exactly as given, so give `__SESSION__` in the form the agent program reports paths on your platform, and use one separator throughout.
- **Not named `AGENTS.md` here.** Agent programs load files of that name as instructions, and OpenCode attaches one from any folder between a file it reads and the project root, so an agent working in a clone of this repository would take the template as its own rules. The launcher gives the deployed copy its name.
- **Text files are used verbatim.** The prompts and commands are sent as they are: no front matter, and nothing in them is meant for the person reading this.
- **"OpenCode session"** in the templates is what [`../coding-agent.md`](../coding-agent.md) calls a conversation.
- **Line endings.** Keep the agent's three session files (`knowledge.md`, `todo.md`, `dreams.md`) LF with a final line break, as the agent writes them; the reference build's rule files are CRLF, as its editor saves them.
- **Adapt before use.** The examples and test-procedure rules are the reference build's: a Windows machine with PowerShell 7 as the shell the owner pastes into. After an update of the agent program, re-derive `build-agent.txt` from the new default prompt and check every configuration key against the new version.
- **Licence.** `build-agent.txt` and part of `compaction-agent.txt` are OpenCode's text, under the MIT licence ([`prompts/OPENCODE-LICENSE.txt`](prompts/OPENCODE-LICENSE.txt)). Everything else here is under the repository's licence.
