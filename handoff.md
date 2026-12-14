# Handoff

> **How to use this file**
> 1. Copy it into the root of any project as `handoff.md`.
> 2. Nothing else is needed on this machine: the global `~/.claude/CLAUDE.md` already tells Claude to keep this file updated. Paste the snippet below into the project's own `CLAUDE.md` only if the project is shared with teammates or used on another machine.
> 3. Delete the example entry at the bottom once the first real entry exists. Keep this guide block.
>
> ```markdown
> ## Handoff log
> - `handoff.md` (repo root) is the running status log for this project. Read it at the start of every session to pick up where the last one stopped.
> - After every finished task, and before the final reply of a session, add or update an entry in `handoff.md` following the rules and template inside it.
> - If the user says "wrap up", update `handoff.md` immediately, even mid-task.
> ```

## Rules for whoever updates this file

- **Newest entry on top**, under a heading `## YYYY-MM-DD — <short session title>`. Use absolute dates, never "today" or "yesterday".
- **One entry per session.** If the same session finishes more tasks, update that entry instead of adding a new one.
- **Status first.** Every task gets one of these labels:
  - ✅ Done
  - 🟡 In progress
  - ⏸ Paused or not started
  - ⛔ Blocked (say by what)
- **Write facts, not narration.** Say what was verified and how, and what changed: files, CMS items, settings. Leave out the steps it took to get there.
- **List what's open.** Decisions waiting on someone, follow-ups, things not checked. A reader should know the next action without opening the chat.
- **Include references.** Ticket or Notion links, URLs, IDs, and the branch name. Say whether the working tree has uncommitted changes.
- **Never write secrets.** No passwords, tokens, API keys or personal data. Write "credentials shared in chat" instead. Repo files can end up public.
- **Keep it short.** If an old entry is fully superseded, trim it to one line or remove it. The file is a status board, not a history book; git has the history.

## Entry template

```markdown
## YYYY-MM-DD — <session title>

**Repo state:** branch `<branch>`, <clean / uncommitted changes in …>. <Commits made, or "no code changes".>

### ✅ Done — <task name>
Ticket: <link>
- What was done or verified, and how.
- **Open:** <follow-ups, pending decisions>

### ⏸ Not started — <task name>
- What it is, what's planned, what's needed to start (e.g. "screenshot needs re-sharing").

### ⛔ Blocked — <task name>
- Blocked by <what>. Unblock by <who / what action>.

### Environment notes
- URLs, IDs, access quirks, anything the next session would otherwise re-discover.
```

---

## 2026-12-14 — Add handoff log

**Repo state:** branch `map-buildings`, clean. Committed `handoff.md` ("Add handoff.md status log"). No code changes. Latest commit `2744ada` "Enhance off-map card transitions with fade effects and improved visibility handling".

### ✅ Done — Create handoff.md
- Copied from `~/.claude/templates/handoff.md`, example entry removed.
- **Open:** next session should log the state of the `map-buildings` work (Buildings as separate pins, CmsViewportFilter, off-map card fades) once reviewed.
