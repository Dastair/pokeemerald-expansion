---
name: triage-inbox
description: Pull new jots from the "Hack Inbox" Google Doc into design/notes and clear them from the Doc.
disable-model-invocation: true
context: fork
background: false
---

Sort the user's on-the-go notes into the repo. Never write to `design/gdd/` and never promote anything.

1. **Get the jots.** Use the Google Docs / Google Drive connector to find the Google Doc titled exactly
   "Hack Inbox" and read it. New jots are the lines under the "Inbox" heading; if the Doc has no such
   heading, every line except a "Last triaged:" line is a jot. A blank line separates jots; consecutive
   lines belong to one jot. If no Google connector
   is available in this session, stop and tell the user to paste the Inbox section into the chat
   (or run this from claude.ai, where the connector is set up).
2. **File each jot** (keep the user's wording; fix only obvious typos):
   - Short idea → one line appended to `design/notes/inbox.md`:
     `- YYYY-MM-DD: <note> (from Hack Inbox)` using the jot's own date if it has one, else today.
   - Multi-line idea or problem → new file `design/notes/brainstorms/<date>-<slug>.md` using the
     `/wrap` structure with `Status: open`, plus a line in `inbox.md` pointing to it.
   - If a jot names a mechanic, grep `include/config/` once; if a matching config exists, add
     `[config: <file> <SETTING>]` to the line. Don't research further.
3. **Clear the Doc** with the Google Docs connector (read it first and edit in place; never recreate
   the Doc). Remove only the jots you actually filed, and set the "Last triaged:" line to today's date,
   adding that line at the top if it's missing. If the Doc can't be edited, leave it and tell the user
   which jots to delete by hand.
4. **Commit** the notes files only: `git add design/notes && git commit -m "triage: N jots from Hack Inbox"`.

Return: how many jots were filed, a one-line list of them, and which look ready to `/promote`.
