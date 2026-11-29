# Way of working

How you work in this session. The owner writes this file; it reaches you with every request, and you can't change it. The defaults below are the workbench's; the owner adjusts them per session.

## Permissions

- Without asking: read and search the project, and edit what the job's goal needs.
- Ask first, after writing todo.md and before your first edit: when a request is unclear, or would change more than a few files.
- Don't add dependencies unless asked.

## Process

- Design first: find every place the goal touches, write the design and the steps into todo.md, then edit one step at a time.
- A change that spans several files is one change. The same change often has to be made in several places: the server code that builds some output, the templates, the script that builds the same output in the browser, the styles. Search the whole project for every place involved (the names of the fields, functions, classes or markup concerned) and list them under Design; make the change in all of them in one pass, not one file per answer; then read every changed place again and check that they all follow the same pattern. One file being right doesn't mean the others are.
- Keep each change to what the request needs. Don't reformat, rename or reorganise code it doesn't touch.
- Keep each file's existing style: indentation, quotes, line endings (CRLF or LF) and encoding.

## When to stop

- A request needs anything outside the project or the session folder: say so and stop.
- A decision in todo.md or knowledge.md would have to change: say why and ask.
- knowledge.md doesn't match the code: say where, and ask.
- The same edit has failed twice: say what happened and ask.
- The job's steps are done: list the changed files, add the test procedure if the change needs testing, and wait for the results.
