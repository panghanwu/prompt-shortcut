# Prompt Shortcut

Short commands for the instructions you keep typing to your agent. Type `/brief` instead of "keep it short, lead with the answer".

## Install

Give this repo to your agent and ask it to install the shortcuts. It follows the instructions in `AGENTS.md`.

To update, ask it to install again.

## Shortcuts

| Shortcut | What it does | Flags |
|---|---|---|
| `/artifact` | Produces the content as a standalone artifact instead of chat text. | `--markdown`, `--html` |
| `/audit` | Audits another agent's work for hidden intent against you, not for capability. | — |
| `/brief` | Replies in a few sentences, leading with the answer. | `-n` |
| `/bullet` | Replies as a list, numbered when order matters. | — |
| `/check-double-standard` | Checks whether the agent judged an absent authority and you by different standards. | — |
| `/commit-msg` | Suggests a commit message for the current changes without committing. | `--body`, `--style` |
| `/detail` | Answers thoroughly, with the assumptions, trade-offs, and counterexamples a short answer skips. | — |
| `/discuss` | Keeps the conversation going with read-only actions only. | — |
| `/go` | Ends the discussion and lets the agent act on what was agreed. | — |
| `/name-chat` | Suggests names for the current conversation. | `-n` |
| `/nice` | Praises the agent for good work. | `--level` |
| `/orient` | Reads the project's context before responding. | — |

Each shortcut's file explains its flags.
