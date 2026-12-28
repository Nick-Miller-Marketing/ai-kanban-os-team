# AI Kanban OS (team)

A simple operating system for running a business with AI agents, as a team. One board holds the work, one board page called **How we work** holds the rules every agent follows, two named roles say who decides what, and each person's own AI app does the work, on whatever platform the team uses.

Why "Kanban": the whole framework is built on a Kanban board. Take the Kanban out and the rest is pretty much useless; it's the one thing tying everything together.

Built for small teams (two people and up) running one or more areas of work: a brand, a product line, a few clients, marketing. Working alone? Use the [solo version](https://github.com/Nick-Miller-Marketing/ai-kanban-os-solo) instead.

Created by Nick Miller, [Nick Miller Marketing](https://nickmillermarketing.com). Free to use under the MIT licence.

## How it works

- **The board** (Notion, Asana or ClickUp) holds the team's vision, its business areas with their definitions of success, and the projects and tasks under them. Every task keeps its own dated notes, signed by person and agent, so anyone can pick it up cold. The board is where the team works, and where most of the context lives.
- **How we work** is one short page on the board, linked from its front page: who's who, what agents ask first, how they write to the board, how tasks move, mistakes, and lean pages. Only the system owner edits it; everyone else can read it. Next to it, the **Access** page says which person and agent can use which tool.
- **The pointer line.** Every task starts with "Agents: before doing anything on this task, read How we work and follow it". So a teammate only has to give their agent a task link, on any AI platform that connects to the board.
- **Two roles.** The **outcome owner** owns the outcomes: the vision, the projects and their priorities, and coaching the team when a project isn't clear. Nobody signs off on tasks: agents move them when the written criteria are met. The **system owner** owns how the agents work: How we work, access, security and token usage. One person can hold both. See [docs/roles.md](docs/roles.md).
- **This repo** is the system owner's workshop: the setup, the skills and the business area folders. It stays private, and teammates never need a copy. Problems with the setup go on the board's "System feedback" task, and the system owner fixes them here or on How we work.

```
Vision
  Business areas (each with a definition of success)
    Projects
      Tasks (pointer line, current state, dated and signed notes)
  Context pages (business facts, per business area)
  Infrastructure: How we work, Access, System feedback
```

A board tool works with this only if it can hold business areas, projects and tasks in that order.

## What's in the repo

| Path | What it is |
| --- | --- |
| `AGENTS.md` | The system owner's manual: links to the board and its team pages, the business area list, and the rules for working in this repo. Fill in the `[placeholders]`. |
| `CLAUDE.md` | Claude Code specifics. Imports `AGENTS.md`. |
| `.env.example` | Placeholder keys. The system owner copies it to their own `.env`, which git ignores. |
| `areas/_template/` | Starting files for a new business area (`AGENTS.md`, `CLAUDE.md`, `context.md`). |
| `areas/_archive/` | Where archived business areas go. Nothing is deleted. |
| `.claude/skills/setup/` | First-time setup, run by the system owner: roles, team, access, then the board, How we work, Access, the business area folders and `AGENTS.md`. Holds the starting text for the team pages. |
| `.claude/skills/end-session/` | Closes a session: summary, signed notes on the board, mistakes flagged, docs check, commit offer. |
| `.claude/skills/new-area/` | Adds a business area to the board and creates its folder. |
| `.claude/skills/archive-area/` | Archives a business area on the board and moves its folder to `areas/_archive/`. |
| `docs/team-setup.md` | The team setup guide: plans, admin, setup, inviting the team, checking it works, and the system owner's prompts. |
| `docs/roles.md` | The outcome owner and the system owner: what each owns, and who says yes to what. |
| `docs/team-comms.md` | Team chat (Slack or whatever you use), with the rule that everything gets saved to the task. |
| `docs/system-owner-decisions.md` | What the system owner decides for the team: plans, models, seats, token budgets. No recommendations, because they date fast. |
| `docs/connecting-other-agents.md` | How the system owner brings other agents or bots in safely. |
| `docs/claude-desktop.md` | Setting up the Claude desktop or web app for a teammate. |
| `docs/asana-setup.md`, `docs/clickup-setup.md` | Board-specific setup, including how teammates connect. |

## What you need

The full walk-through, from choosing plans to checking everyone's agents work, is the [team setup guide](docs/team-setup.md). In short:

- **A system owner.** The person who owns the infrastructure and setup on the team. They run setup first, then invite everyone else. Read [docs/roles.md](docs/roles.md) if you're not sure who that is.
- **For the system owner:** a plan that includes Claude Code, with Claude Code installed on their own computer ([how to install it](https://code.claude.com/docs/en/quickstart)), a GitHub account (free is fine), and git, ideally with the GitHub CLI (`gh`); Claude Code can walk you through installing them. Set up in Claude Code on your own computer, not Claude Code on the web: a web session can't sign in to the team's board on its own.
- **For each teammate:** an AI app, ideally on a business plan, that can connect to the board with their own login. Nothing to install from this repo, and no GitHub.
- **A Notion, Asana or ClickUp workspace the whole team is in**, for the board, on a paid plan with a seat per person. Asana needs the Advanced plan or above (its free trial starts on Advanced). Tool-specific notes: [docs/asana-setup.md](docs/asana-setup.md), [docs/clickup-setup.md](docs/clickup-setup.md).

## Set up with one prompt (system owner)

The system owner opens Claude Code in an empty folder and pastes this. It makes the team's private copy of the repo, connects the board, and hands over to `/setup`. Prefer doing it by hand? Use the Quick start below.

```text
Set me up with the AI Kanban OS for teams (https://github.com/Nick-Miller-Marketing/ai-kanban-os-team). Ask me one question at a time, and ask before you create anything or run a command that changes something.

1. Check I'm the system owner: the person who owns the infrastructure and setup on the team (docs/roles.md in the repo explains it). If I'm not, tell me to ask the system owner to set it up and add me, and stop. If I'm working alone, tell me the solo version fits better (https://github.com/Nick-Miller-Marketing/ai-kanban-os-solo) and ask which I want.
2. Ask which board tool the team uses: Notion, Asana or ClickUp. For Notion, tell me to duplicate the template first, into the team's shared workspace: https://nickmillermarketing.notion.site/AI-Kanban-OS-for-teams-Notion-template-2dcc345575b482509f7a810cdbe1ba40. When Notion asks where to add it, tell me to pick the team's teamspace (usually named after the workspace, with "HQ" at the end), not "Add to Private", so the team can open it. For ClickUp, tell me /setup builds the board for me in a Space I pick, so I only need my workspace link. For Asana, tell me I need the Advanced plan or above (Asana's free trial starts on Advanced) and that /setup builds the board for me, so I only need my workspace link; /setup will also ask me for an Asana personal access token, which I save in a file myself, never in the chat. Either way, wait until I paste the link to OUR OWN board or workspace, and keep it for step 5.
3. Make the team's PRIVATE copy of the repo from the template. Ask me for a name (suggest "business-os"), where to put it on my computer, and whether it should live under my own GitHub account or a GitHub organisation the team uses.
   - Best way: the GitHub CLI (gh). If it isn't installed or signed in, offer to walk me through installing it and running gh auth login. Then use: gh repo create <owner>/<name> --private --template Nick-Miller-Marketing/ai-kanban-os-team --clone.
   - If I'd rather not use gh: walk me through GitHub's "Use this template" button with Private selected, then Code > Download ZIP on OUR copy, and unzip it where I chose.
   - Never clone, download or fork the public template itself (forks of public repos are public), and never make our copy public. Once it exists, check it is private (gh repo view --json visibility, or ask me to look on GitHub) and stop if it isn't.
4. Connect our board tool to Claude Code in my new folder, using the tool's official MCP server, signed in with my own login. From inside my new folder, run claude mcp list first. If a connector for our board tool is already there, check it can open our board link; skip this step only if it can. If it can't (for example it's signed in to a different workspace), add a separate one for this folder under another name, such as notion-team, and have me sign in to the workspace that holds our board. Otherwise check the tool's current docs for the right command. For Notion it is usually: claude mcp add --transport http notion https://mcp.notion.com/mcp (local scope, the default). For ClickUp or Asana, follow docs/clickup-setup.md or docs/asana-setup.md in my new folder (Asana needs an MCP app registered first).
5. Tell me exactly what to do next: open a new Claude Code session in my new folder, sign in to the board through /mcp if asked (choose the workspace where our board lives), then type /setup. Give me the folder's full path and our board link so I can paste them. Tell me /setup treats me as the outcome owner too, unless I name someone else; if I do, the vision, definitions of success, How we work and first tasks need that person's answers, so it's easiest if they're with me.
```

## Quick start (system owner)

1. **Get the repo.** On GitHub, click "Use this template" and choose **Private** for the team's copy, because it will hold your business details. Don't use Fork (forks of public repos are public), and never switch the copy to Public later: that would publish its whole history. Then clone it and open the folder in Claude Code.
2. **Set up the board.** On Notion, duplicate the ready-made [AI Kanban OS for teams Notion template](https://nickmillermarketing.notion.site/AI-Kanban-OS-for-teams-Notion-template-2dcc345575b482509f7a810cdbe1ba40) into a teamspace or shared page the whole team can open, not your private pages: when Notion asks where to add it, pick the teamspace (usually your workspace name with "HQ" at the end), not "Add to Private". On ClickUp or Asana, skip this step: `/setup` builds the board for you.
3. **Connect Claude Code to the board** with the board's connector or MCP server, signed in with your own login. If a tool does need a key, keep it in your `.env`, never in a committed file.
4. **Run `/setup`.** Claude Code interviews you (you're the outcome owner too, unless you name someone else), then builds the board: the vision, the business areas, How we work, the Access page, the System feedback task and a first project with a few tasks, each starting with the pointer line. It also creates the business area folders and fills in `AGENTS.md`.
5. **Invite the team.** Make How we work and Access view-only for the team, add each person to the board, and send them their welcome message. `/setup` ends with a checklist; the [team setup guide](docs/team-setup.md) has the full steps and the prompts.

## Joining a team that's already set up

You don't need this repo. Your system owner sends you a welcome message with the board link.

1. Accept the board invite.
2. In the AI app you use for work, connect the board tool (Notion, Asana or ClickUp) and sign in with **your own** account, never a shared one.
3. Paste "Work on this task:" and the task link. Your agent reads How we work first, then the task, and tells you the next step. The other prompts are at the bottom of How we work.

## Working day to day

1. **Work from tasks.** In your AI app, say "Work on this task:" followed by the task link. Or say "Start work on my top priority items on our board:" followed by the board link, and your agent finds the task.
2. **Wrap up every session.** Say "Wrap up this session". It adds signed notes to the tasks you worked on, flags any mistakes, and tells you what's left. In Claude Code, `/end-session` does the same.
3. **Talk in team chat, record on the task.** If it isn't on the task, it didn't happen ([docs/team-comms.md](docs/team-comms.md)).
4. **Your agent moves the cards.** Ask it to add a task, pick one up, or move one on. It moves a task to Ready when it has a project, a clear done-when and a reason it helps the project, and to Done when every done-when item is met, with proof. Nobody signs off, and nobody moves cards by hand. Project unclear? Ask your agent to flag it for coaching.
5. **Setup getting in the way?** Add a note to the System feedback task. The system owner reviews it every week.
6. **The system owner** keeps How we work short and current, adds and retires business areas with `/new-area` and `/archive-area` (with the outcome owner's yes; nothing is ever deleted), and brings in other agents with [docs/connecting-other-agents.md](docs/connecting-other-agents.md).

### Big files

Keep images, videos, PDFs and spreadsheets wherever the team already stores files, for example a shared Google Drive, not in this repo. For housekeeping, give each business area its own folder there, named like the business area on the board, and link to the file from the task or context page that uses it.

## Ground rules baked in

- Two roles: the outcome owner owns the projects, ranks the tasks in each and is the only one who cancels a Ready task; the system owner owns How we work, access, security and token usage. No sign-offs: agents move tasks against written criteria.
- The team works on the board; only the system owner works on the system. Teammates report problems on the System feedback task.
- Agents move a task only when the person they work for asks and the criteria are met. Work limits per team: Ready 8, In Progress 6 to start.
- Every person and agent has its own login and only the access written for it on the Access page, at one of three levels.
- Agents ask the person they work for before deleting, publishing, sending, spending money or changing billing.
- Secrets never go in the repo, the board or chat.
- Every note on the board is dated and signed by person and agent.
- Decisions get logged on the board in the decider's own words, the same turn they're made.
- Agents flag their own mistakes on the task, and the system owner turns them into better rules.
- Notes live on tasks and context pages only. Business area pages keep their definition of success and essentials; project pages keep their outcome and link out to notes.
- Task and context pages get trimmed at about 2,500 words. Old notes move, word for word, to archive pages. Facts that are still true stay put.
- Platform-neutral: any AI app that can connect to the board works. No plan or model advice, just a guide to what the system owner decides.

## Licence

MIT. See `LICENSE`. Keep the copyright line in copies you share.
