---
name: archive-area
description: Archive a business area that is no longer active. Marks the business area archived on the board, archives its open projects and tasks, and moves its folder to areas/_archive/. Deletes nothing, so the history stays searchable. Use when someone on the team says "archive this area", "close down a business area", "we've stopped this brand or product line" or "this work has ended".
---

> AI Kanban OS (team), created by Nick Miller, [Nick Miller Marketing](https://nickmillermarketing.com).

# Archive business area

Archiving puts a business area away without losing anything. Nothing is deleted, on the board or in the folder.

## 1. Check

1. Confirm which business area, by its name on the board and its folder under `areas/`.
2. List its open projects and tasks (anything not done), with titles and statuses.
3. Ask the outcome owner:
   - Is anything still worth carrying over to another business area? If so, which items and where?
   - Is there a closing note to record (why it's archived, final results, where final files live)? Keep it to one or two lines on the business area. Anything longer goes on a context page (or a final task), linked from the closing note.

## 2. Show the plan and get a yes

Show, in a few lines:

- the business area set to archived on the board, with the closing note
- open projects and tasks get the status "Archived" (or the board's closest closed status), apart from any being moved
- the folder moving from `areas/<folder-name>/` to `areas/_archive/<folder-name>/`
- the business area's line moving under "Archived business areas" in the top-level `AGENTS.md`

Change nothing until the outcome owner says yes. Never delete a page, card, task or file as part of this skill.

"Archive" in this skill always means changing a status field. Never use the board tool's own archive, trash or delete action: in Notion, archiving a page moves it to Trash. If the board has no archived status, stop and ask the outcome owner which status to use.

## 3. Archive

1. On the board: add the dated closing note to the business area, set the business area's status to Archived, move any carried-over items, then set the status of the remaining open projects and tasks to Archived. Add "Archived with [outcome owner]'s yes, YYYY-MM-DD" to each.
2. Move the folder: `areas/<folder-name>/` to `areas/_archive/<folder-name>/`. If `areas/_archive/<folder-name>/` already exists, stop and ask for a new name. Never merge into or overwrite it. Add a dated line at the top of its `context.md`: "Archived YYYY-MM-DD. [closing note]".
3. In the top-level `AGENTS.md`, move the business area's line from "Business areas" to an "Archived business areas" list (create it if missing), with the date.
4. Commit the folder move and the `AGENTS.md` change on a branch, with the person's yes, and open a pull request for the system owner to merge.

## 4. Report

Say what was archived and moved, with links. To bring a business area back later, reverse the steps: move the folder back and set the business area active on the board.
