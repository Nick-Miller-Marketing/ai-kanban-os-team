---
name: end-session
description: Close a working session. Summarise what was done, add dated notes to the tasks worked on, check whether any docs need updating, and offer a commit. Use when the person you work for says "end session", "wrap up", "close out" or "we're done for today".
---

> AI Kanban OS (team), created by Nick Miller, [Nick Miller Marketing](https://nickmillermarketing.com).

# End session

Do the steps in order. The board rules come from the board's How we work page (linked at the top of `AGENTS.md`); read it first if you haven't this session.

## 1. Summary

Write 3 to 5 bullets on what this session did. Be specific: files, decisions, problems solved.

## 2. Notes on the board

For each task worked on this session, add a dated note to its page body (under a "Session notes" heading; add the heading if it's missing). Sign it as How we work says, "Writing to the board":

- What was done, with links.
- What's left.
- Any decision made this session, in the exact words and with the name of the person who made it, if it isn't already on the page.
- Any mistake found this session, as its own "Mistake:" note (How we work, "Mistakes and problems with the system"), if it isn't on the page yet.
- Anything about the setup itself that got in the way: a dated note on the System feedback task.

Then update the task's current-state block at the top if anything in it changed (done or not, next step, blockers, who's on it).

If a task or context page you wrote to is now over about 2,500 words, trim it as How we work says ("Keep pages lean").

Rules:

- Notes go in the page body, never only in a comment, and only on tasks and context pages, never on a business area or project page.
- Anyone can add a task to To do. Don't create a project or business area without the outcome owner's yes to that specific one; suggest it in step 5 instead. Move a status only when the person you work for asks and the criteria in How we work ("Statuses: who moves what") are met. If a task's done-when looks met, check each item against the real work: if every one is met, move it to Done with a note listing each item and its proof (a link, a number or a file); if not, say what's left and leave it where it is.
- If work this session doesn't match any task, list it in step 5 as a question.
- If the board connector fails, reconnect it or tell the person you work for. Don't skip the notes.

## 3. Docs check

Check whether this session means any of these need an update:

- `AGENTS.md` (a business area added or archived)
- the business area's `AGENTS.md` or `context.md`
- board context pages (durable facts other agents will need)
- How we work or the Access page (system owner only)

Make clear, small updates to `context.md` files and board context pages. Rule files (How we work, the Access page, `AGENTS.md`, business area `AGENTS.md`, `CLAUDE.md`, `.claude/`) change only through the system owner: if the person you work for isn't the system owner, draft the change and list it in step 5 as a proposal for them.

## 4. Commit (only with the person's yes)

If this folder is not a git repo, skip this step and say so.

Show the files that would be committed and a proposed message. Commit only the files this session changed, staged by path. The system owner commits to main; anyone else commits on a branch and opens a pull request for the system owner to merge. Never commit `.env` or anything with a key in it. Don't commit, push or open a pull request until the person says yes. Before any push, follow "Keep the team's copy private" in `AGENTS.md`.

## 5. Close

Print:

```
--- Session closed ---
Done: [2-3 lines]
Next: [the next useful step, from the board]
Board: [which tasks and pages got notes, or "Nothing"]
Questions: [new projects or coaching requests for the outcome owner, rule changes for the system owner, unmatched work, or "None"]
Mistakes: [Mistake notes and System feedback notes added, or "None"]
Blockers: [open issues, or "None"]
```
