---
name: promote
description: Move a settled idea from design/notes into the game design doc and log the decision.
argument-hint: <note path, inbox line, or the decision in words>
disable-model-invocation: true
context: fork
agent: gdd-keeper
background: false
---

The user has decided this is settled design: $ARGUMENTS

1. If it points to a note (a brainstorm file or an inbox line), read that note. Promote only the
   parts the user named, or the note's "Promote candidates" if they named the whole file.
2. Write each decision into the right `design/gdd/` file (one place only; update rather than duplicate).
3. Add a `design/gdd/decisions.md` entry for each, newest first, with Source pointing at the note.
4. Mark the source: in a brainstorm set `Status: promoted` and list what went where; on an inbox line
   append ` → promoted to <gdd file>`.
5. If anything conflicts with existing GDD content, stop before writing that part and report the conflict.

Return: what was promoted, to which files, and any conflicts or follow-up code/config changes implied.
End by noting the changes are uncommitted, so the main session can commit them
(`git add design/ && git commit -m "promote: <topic>"`).
