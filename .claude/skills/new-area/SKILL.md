---
name: new-area
description: Add a new business area to the AI Kanban OS - a new brand, product line, client, offer or other big area of work. Creates the business area on the board with its definition of success, creates the matching folder with its AGENTS.md and context.md, and gathers its context. Use when someone on the team says "add a business area", "new area", "set up a new brand", "onboard a new client" or "start a new area".
---

> AI Kanban OS (team), created by Nick Miller, [Nick Miller Marketing](https://nickmillermarketing.com).

# New business area

A business area is any big area of work with its own definition of success: a brand, a product line, a client, marketing, finance. Ask one question at a time. Anyone can start this skill, but the business area, its definition of success and any first project need the outcome owner's answers and yes, and the folder and `AGENTS.md` change go to the system owner as a pull request.

## 1. Interview

1. **Name.** What should the business area be called? Suggest a short folder name in lower-case with hyphens (for example `online-shop` or `acme-co`) and confirm it.
2. **Definition of success.** What does success look like for this business area, ideally with a number and a timeframe? Check it serves the vision; if it seems to pull against it, say so.
3. **Context.** What should any agent know before working here? Ask about: what it sells or does, who it's for, voice and tone, key links (site, accounts), and anything off-limits. Then ask where files for this business area are kept (a folder or drive link); skipping is fine. Take whatever they have; don't push for everything.
4. **First project (optional).** Is there a first body of work to put on the board now?

## 2. Show the plan and get a yes

Show, in a few lines:

- the business area card (name, definition of success, status "Active"), and the first project's status "Planned" if there is one
- the folder `areas/<folder-name>/` with `AGENTS.md`, `CLAUDE.md` and `context.md`
- any context pages and the first project, if given

Create nothing on the board until the outcome owner says yes. A yes covers only what was shown.

## 3. Create

1. On the board: create the business area, plus context pages and the first project if they were in the yes, using the same layout and statuses as the `setup` skill (step 4, items 2, 3 and 5): business area Status "Active" with "Definition of success" and "Context" headings; project Status "Planned" with a "Done when" heading. Write "Created with [outcome owner]'s yes, YYYY-MM-DD" in each.
2. Copy `areas/_template/` (`AGENTS.md`, `CLAUDE.md`, `context.md`) to `areas/<folder-name>/` and fill it in the same way as the `setup` skill (step 4, item 7), including "None yet." for empty rules or file locations, except that the note in `context.md` reads "YYYY-MM-DD Created with the new-area skill." Leave `CLAUDE.md` as it is.
3. Add the business area's line under "Business areas" in the top-level `AGENTS.md` (replace the placeholder line if it is still there).
4. Commit the new folder and the `AGENTS.md` line on a branch, with the person's yes, and open a pull request for the system owner to merge.

## 4. Report

Say what was created, with links, and suggest the next step (usually: break the first project into a few tasks).
