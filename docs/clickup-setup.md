# Setting up with ClickUp

> AI Kanban OS (team), created by Nick Miller, [Nick Miller Marketing](https://nickmillermarketing.com).

This guide is for teams that run their work in ClickUp. The system owner runs setup once: they answer questions, and Claude Code builds the whole board in one ClickUp Space (Folders, Lists, tasks and Docs). Then each teammate connects with their own login (see "Teammates" below).

## What you need

- A ClickUp workspace the whole team is in. The free plan works.
- Claude Code, installed and signed in.
- The team's private copy of this repo. The one-prompt setup in `README.md` makes it for you.

**Sharing the Docs with the team.** Setup creates the Vision and Context Docs as private, so at first only the system owner can see them. Share every one of them straight after setup: open it, tap Share, then Share entire Doc, and set Access Level to Entire Workspace. This works on the free plan. Everything else (Folders, Lists, tasks) is shared as normal.

## 1. Connect ClickUp to Claude Code

In a terminal, inside your copy of the repo, run:

```text
claude mcp add --transport http clickup https://mcp.clickup.com/mcp
```

This is ClickUp's official connector. It's added for this folder only. Then start Claude Code in the folder, type `/mcp`, pick **clickup** and sign in. Choose the ClickUp workspace you want to use.

No API key is stored: you sign in through ClickUp.

## 2. Run setup

Type `/setup` in Claude Code and say you use ClickUp. Setup then:

1. Checks the connector is signed in to your workspace.
2. Asks which Space to use. An empty Space is best. It creates a new one only if you say yes.
3. Interviews you, one question at a time: you, your business, your vision, your business areas (the big areas of your work) and their definitions of success, a few facts per business area, your first project and its tasks.
4. Shows you the full plan, including the status change, and waits for your yes.
5. Builds the board, checks it, and creates one folder per business area in your repo.

Take your time with the interview. You can skip any vision question and come back to it later.

## What setup builds

| ClickUp | Holds |
| --- | --- |
| Space statuses | to do, ready, in progress, blocked, done |
| "Vision" Doc, at Space level | Your vision |
| One Folder per business area | Everything for that business area, Infrastructure included |
| "<Area> - Context" Doc in each Folder | The business area's definition of success at the top, then one sub-page per fact |
| One List per project, in its business area's Folder | The project's definition of done in the List description |
| A task in that List | One task on your board: a short current-state block and the done-when |

A few things that look odd but are on purpose:

- **Status names show in lower case in some places.** ClickUp saves them that way and shows them capitalised on the board.
- **The definition of success sits in the Context Doc, not on the Folder.** ClickUp Folders can't hold a description.
- **Each fact gets its own short sub-page** (under about 300 words, named "Topic - Fact", for example "Customers - Who they are"). Short pages cost agents far fewer tokens to read than one long document. When a fact grows, split it.
- **The Docs are pinned to the sidebar** so you can find them quickly.

## After setup

- Open your first task and start work on it. Setup gives you the link.
- Share the Vision Doc and every Context Doc with the workspace (see "What you need"), so teammates and their agents can read them.
- Nobody signs off. Agents move tasks when the criteria on How we work are met: to ready when the task has a project, a clear done-when and a reason it helps the project, and to done when every done-when item is met. People don't move tasks by hand. The outcome owner owns the project Lists and is the only one who cancels a task once it's in ready. ClickUp lets an assignee with comment access change their own task's status, so the agents' rule is what protects the board.
- Add new facts as new sub-pages in the business area's Context Doc.
- Close each working session with `end-session` in Claude Code, so notes land on the tasks you worked on.

## Teammates

Teammates don't need the repo. Each one connects ClickUp in the AI app they use, signed in with their own ClickUp login, and picks the team's workspace. In Claude Code, that's the same `claude mcp add` command from step 1, in any folder, then a sign-in through `/mcp`. Never share a login. They don't run `/setup`: the board is already built. The system owner shares the How we work and Access Docs with the workspace as view-only (`docs/team-setup.md`, section 6).

## If something goes wrong

- **Claude Code can't see your workspace.** Type `/mcp`, pick clickup, and sign in again. Make sure you chose the right workspace.
- **"Access denied" when Docs are created.** On the free plan, Docs can only be created as personal Docs. Setup already does this; if you see the error, tell Claude Code, and it will stop and report what was and wasn't created.
- **Setup stopped halfway.** It tells you what was created. Don't run it again straight away (that could make duplicates): ask Claude Code to finish from where it stopped.

## Feedback

Tell us how setup went at [Nick Miller Marketing](https://nickmillermarketing.com).
