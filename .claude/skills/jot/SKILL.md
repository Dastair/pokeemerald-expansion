---
name: jot
description: Append a quick note to the design inbox without loading other docs.
argument-hint: <note>
disable-model-invocation: true
model: haiku
allowed-tools:
  - Read
  - Edit
  - Bash(git add design/notes/inbox.md)
  - Bash(git commit *)
---

Append this note to `design/notes/inbox.md` as one new line at the end of the file:

`- <today's date as YYYY-MM-DD>: $ARGUMENTS`

Don't read any other files, don't rephrase the note, and don't comment on it.
Then commit only that file: `git add design/notes/inbox.md && git commit -m "jot: <first few words>"`.
Reply with one line confirming it was added.
