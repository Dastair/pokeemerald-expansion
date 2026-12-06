---
name: wrap
description: Save the current brainstorm or problem-solving conversation as a notes file.
argument-hint: [topic]
disable-model-invocation: true
---

Summarize the brainstorm in this conversation into a new file
`design/notes/brainstorms/<YYYY-MM-DD>-<topic-slug>.md`. Use `$ARGUMENTS` as the topic if given;
otherwise pick a 2–4 word slug.

Use this structure, terse bullets only:

```
# <Topic> (YYYY-MM-DD)
Status: open | leaning | ready to promote

## Question
## Options considered
- Option: pros / cons / feasibility (config or code path if known)
## Leaning toward
## Open questions
## Promote candidates
- Ideas that look settled, phrased as one-line decisions
```

Record what was actually said; don't add new ideas. Don't edit `design/gdd/`.
Commit the file (`git add` that file only, message `brainstorm: <topic>`), then reply with the path and the
promote candidates, and remind the user they can run `/promote <path>` when ready.
