# Prompt Shortcuts

Each `.md` file here whose frontmatter has a `shortcut` field defines one prompt shortcut; other files, such as this one and `README.md`, are not shortcuts. A shortcut is a short command like `/brief` that the user types to steer how Claude responds or acts, without retyping the full instruction each time.

## Writing shortcuts

### File format

YAML frontmatter followed by a Markdown body:

```markdown
---
shortcut: /name
description: One line saying what the shortcut does.
---

Instructions for Claude, in free Markdown.

## Flags

Only these count as flags; anything else is part of the content.

- `-n N` — ...
```

- `shortcut` is the command the user types; the file name matches it without the slash.
- `description` says what the shortcut does. Keep it to one line and don't repeat the body.
- The body is what Claude follows. Omit the `## Flags` section when there are no flags.

### Conventions

- Write in English and refer to the user as "the user".
- Explain why a behavior matters, not only what to do; the reason lets the model handle cases the text doesn't cover.
- Lists of things to watch for are places to look, not checklists to fill.
- Stay flexible: don't tie a shortcut file to a specific environment, tool, or default setting. This applies to shortcut files, not to the installation notes below.
- Keep it as short as the behavior allows.

### Flags

- Any count (sentences, items, candidates) uses `-n N`, so there is one flag to remember.
- Other flags use descriptive long names, e.g. `--markdown`.
- State the default in the body so the shortcut works with no flags.

## Installing shortcuts

The shortcut files are platform-neutral. To install them, turn each one into a user-invoked command using the closest mechanism your platform offers.

- One file becomes one command, named after its `shortcut` field.
- Make it trigger only when the user types it. Shortcuts like `/go` change what the agent is allowed to do, so the model must never invoke one on its own.
- Keep the body as written; it already says how to read its flags.
- Mark each installed command as coming from this repo (e.g. `source: prompt-shortcut`), so a later install can tell its own commands apart from the user's.
- Ask the user whether to install at user level (all projects) or project level.

Reinstalling is updating: overwrite commands marked with this repo as their source, and remove marked ones whose shortcut no longer exists here. If a command with the same name exists without the mark, it is not an update: ask the user before touching it.

When done, report what was installed, overwritten, removed, and skipped, so the user can see what changed.

### Claude Code

Install each shortcut as a skill at `~/.claude/skills/<name>/SKILL.md` (user level) or `.claude/skills/<name>/SKILL.md` (project level):

- Replace `shortcut: /x` with `name: x`; keep `description`.
- Add `disable-model-invocation: true`.
- Add `source: prompt-shortcut`.
- Copy the body unchanged.
