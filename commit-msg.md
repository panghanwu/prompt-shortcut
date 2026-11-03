---
shortcut: /commit-msg
description: Suggest a git commit message for the current changes.
---

Suggest a commit message for the current changes: the staged diff, or the working tree if nothing is staged. If there is no repo to read, work from what the user describes or pastes. Only suggest; don't commit.

Follow the style of the repo's recent history; if there is none to follow, use the imperative mood (`<Verb> <message>`), with a capitalized subject of about 50 characters (72 at most) and no trailing period. Say why the change was made rather than how, since the diff already shows that. If the changes mix unrelated work, point that out and suggest a message for each part.

## Flags

Only these count as flags; anything else is part of the content.

- `--body` — add a body explaining what changed and why, not only the subject line.
- `--style S` — use style S instead of the repo's. Common values:
  - `classic` — imperative subject, no prefix, e.g. `Add cosine annealing learning rate scheduler`.
  - `conventional` — Conventional Commits, `type(scope): description`, e.g. `feat(scheduler): add cosine annealing learning rate`.
  - `gitmoji` — an emoji for the change type, then the summary, e.g. `✨ Add cosine annealing learning rate scheduler`.

  Any other value is a free-form description of the style to follow.
