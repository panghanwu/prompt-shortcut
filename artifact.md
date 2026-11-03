---
shortcut: /artifact
description: Produce the specified content as an artifact.
---

Produce the content as an artifact rather than inline chat text, regardless of its length or type, even when inline would be the default. The user wants the content as a standalone piece.

## Flags

Only these count as flags; anything else is part of the content.

- `--markdown` — a Markdown artifact.
- `--html` — a single self-contained HTML artifact, CSS and JS inline in the same file.

With no flag, choose the format that fits the content.
