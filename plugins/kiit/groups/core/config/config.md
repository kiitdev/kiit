# Workspace and config

What skills do with `kiit.json`. The keys and fields are in core/config/kiit-json.md.

## Where
The workspace root is the nearest folder, from the working directory upward, that
contains `.claude/kiit/kiit.json`. Paths in the file are relative to that root.
Look one folder at a time: Read `{folder}/.claude/kiit/kiit.json` for the working
directory, then its parent, and so on. No loop, no shell (core/content/shell.md).
A Read outside the working directory can prompt for permission. That is accepted.
No file: `error: .claude/kiit/kiit.json not found`, and suggest `/kiit:init`.

## Settings order
A skill takes a setting from the command line, then `kiit.json`, then the group's
defaults: `settings.json` for `groups`, `standards.json` for `standards`.
A key missing from all of them is not an error.

## Effective value
The value a skill uses is the effective one: the group's default, with `kiit.json`
applied on top by the rule below. Steps say "effective `standards.vcs`" for it, and name
`kiit.json` only where a user writes or looks for a setting.

## Overrides
`kiit.json` holds only what differs from the default.
1. A key replaces the default for that key, whole: a scalar, a list or an object.
2. The keys are the ones directly under `standards.{area}` and `groups.{group}`.
3. A key that is missing keeps its default.

A skill may read another group's `standards.*`, never its `groups.*`.

## Paths
A path is relative to the file that holds it.
1. In `kiit.json`: relative to the workspace root, as every path there is.
2. In a plugin `standards.json` or `settings.json`: relative to the groups folder.

The effective value comes from one file, so its base is known.
No `..` and no absolute path: `error: {path} is outside the workspace`.
A path that is set and not found: `error: {path} not found`, then `valid: {the default}`.
An example is `standards.writing.guide`. The default is in `core/standards.json`.

## Errors
| When | Error |
|---|---|
| A name or alias used twice in a list | `error: duplicate {list} name '{x}'` |
| A project's `tickets` is missing, with two or more ticket entries | `error: project '{p}' has no tickets`, then `valid: {names}` |
| A project's `tickets` names no entry | `error: unknown tickets name '{x}'`, then `valid: {names}` |
| No issue project for a bare number | `error: no ticket project for '{p}' in '{t}'`, then `valid: set ticketProject on the project, or project on the entry` |
| A resource with both or neither of `path` and `url` | `error: resource '{x}' has both path and url`, or `has no path or url` |
| A resource with no `purpose` | `error: resource '{x}' has no purpose` |
