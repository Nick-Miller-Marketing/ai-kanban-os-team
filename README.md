# AI Business OS (team)

A simple operating system for running a business with AI agents, as a team. One board holds the work, one `AGENTS.md` file holds the rules, two named roles say who decides what, and each person's Claude Code does the work on their own computer.

Built for small teams (two people and up) running one or more areas of work: a brand, a product line, a few clients, marketing. Working alone? Use the [solo version](https://github.com/Nick-Miller-Marketing/ai-business-os-solo) instead.

Created by Nick Miller, [Nick Miller Marketing](https://nickmillermarketing.com). Free to use under the MIT licence.

## How it works

- **The board** (Notion, Asana or ClickUp) holds the team's vision, its domains with their definitions of success, and the epics and stories under them. Every story keeps its own dated notes, signed by person and agent, so anyone can pick it up cold.
- **Two roles.** The **outcome owner** owns the board and the outcomes: the vision, priorities, and the only one who moves work to Ready and to Done. The **system owner** owns how the agents work: `AGENTS.md`, access, security and token usage. One person can hold both. See [docs/roles.md](docs/roles.md).
- **`AGENTS.md`** tells every agent how to work: who it works for, what it can reach, what it must ask first, how to log work and decisions, how to flag its own mistakes, and how to keep story pages short.
- **This repo** is the team's shared, private copy. Everyone clones it; only the system owner merges changes to it.
- **Each person's Claude Code** reads the rules, opens the story, does the work, and writes back to the board, signed with that person's name.

```
Vision
  Domains (each with a definition of success)
    Epics
      Stories (with dated, signed notes)
  Context pages (business facts, per domain)
```

A board tool works with this only if it can hold domains, epics and stories in that order.

## What's in the repo

| Path | What it is |
| --- | --- |
| `AGENTS.md` | Team-wide rules for every agent: roles, access, board writing, team chat, mistakes. Fill in the `[placeholders]`. |
| `CLAUDE.md` | Claude Code specifics. Imports `AGENTS.md`. |
| `.env.example` | Placeholder keys. Each person copies it to their own `.env`, which git ignores. |
| `domains/_template/` | Starting files for a new domain (`AGENTS.md`, `CLAUDE.md`, `context.md`). |
| `domains/_archive/` | Where archived domains go. Nothing is deleted. |
| `.claude/skills/setup/` | First-time setup, run by the system owner: roles, team, access, then the board, the domain folders and `AGENTS.md`. |
| `.claude/skills/end-session/` | Closes a session: summary, signed notes on the board, mistakes flagged, docs check, commit offer. |
| `.claude/skills/new-domain/` | Adds a domain to the board and creates its folder. |
| `.claude/skills/archive-domain/` | Archives a domain on the board and moves its folder to `domains/_archive/`. |
| `docs/team-setup.md` | The team setup guide: plans, admin, setup, inviting the team, checking it works, and copy-paste agent prompts. |
| `docs/roles.md` | The outcome owner and the system owner: what each owns, and who says yes to what. |
| `docs/team-comms.md` | Team chat (Slack or whatever you use), with the rule that everything gets saved to the story. |
| `docs/system-owner-decisions.md` | What the system owner decides for the team: plans, models, seats, token budgets. No recommendations, because they date fast. |
| `docs/connecting-other-agents.md` | How the system owner brings other agents or bots in safely. |
| `docs/claude-desktop.md` | Copy-paste preferences and project instructions for the Claude desktop or web app. |
| `docs/asana-setup.md`, `docs/clickup-setup.md` | Board-specific setup, including how teammates connect. |

## What you need

The full walk-through, from choosing plans to checking everyone's agents work, is the [team setup guide](docs/team-setup.md). In short:

- **A system owner.** The person who owns the infrastructure and setup on the team. They run setup first, then invite everyone else. Read [docs/roles.md](docs/roles.md) if you're not sure who that is.
- **A Claude plan that includes Claude Code for each person**, with Claude Code installed on each computer ([how to install it](https://code.claude.com/docs/en/quickstart)). Which plan is the system owner's call ([docs/system-owner-decisions.md](docs/system-owner-decisions.md)).
- **GitHub accounts.** Free ones are fine. The team's copy of the repo lives there, private, owned by the system owner or a GitHub organisation. Each computer needs git, and ideally the GitHub CLI (`gh`); Claude Code can walk you through installing them.
- **A Notion, Asana or ClickUp workspace the whole team is in**, for the board. Asana needs the Advanced plan or above (its free trial starts on Advanced). Tool-specific notes: [docs/asana-setup.md](docs/asana-setup.md), [docs/clickup-setup.md](docs/clickup-setup.md).

## Set up with one prompt (system owner)

The system owner opens Claude Code in an empty folder and pastes this. It makes the team's private copy of the repo, connects the board, and hands over to `/setup`. Prefer doing it by hand? Use the Quick start below.

```text
Set me up with the AI Business OS for teams (https://github.com/Nick-Miller-Marketing/ai-business-os-team). Ask me one question at a time, and ask before you create anything or run a command that changes something.

1. Check I'm the system owner: the person who owns the infrastructure and setup on the team (docs/roles.md in the repo explains it). If I'm not, tell me to ask the system owner to set it up and add me, and stop. If I'm working alone, tell me the solo version fits better (https://github.com/Nick-Miller-Marketing/ai-business-os-solo) and ask which I want.
2. Ask which board tool the team uses: Notion, Asana or ClickUp. For Notion, tell me to duplicate the template first, into the team's shared workspace: https://nickmillermarketing.notion.site/AI-Business-OS-Notion-template-42ac345575b481a28f6ac632e7b50a87. For ClickUp, tell me /setup builds the board for me in a Space I pick, so I only need my workspace link. For Asana, tell me I need the Advanced plan or above (Asana's free trial starts on Advanced) and that /setup builds the board for me, so I only need my workspace link; /setup will also ask me for an Asana personal access token, which I save in a file myself, never in the chat. Either way, wait until I paste the link to OUR OWN board or workspace, and keep it for step 5.
3. Make the team's PRIVATE copy of the repo from the template. Ask me for a name (suggest "business-os"), where to put it on my computer, and whether it should live under my own GitHub account or a GitHub organisation the team uses.
   - Best way: the GitHub CLI (gh). If it isn't installed or signed in, offer to walk me through installing it and running gh auth login. Then use: gh repo create <owner>/<name> --private --template Nick-Miller-Marketing/ai-business-os-team --clone.
   - If I'd rather not use gh: walk me through GitHub's "Use this template" button with Private selected, then Code > Download ZIP on OUR copy, and unzip it where I chose.
   - Never clone, download or fork the public template itself (forks of public repos are public), and never make our copy public. Once it exists, check it is private (gh repo view --json visibility, or ask me to look on GitHub) and stop if it isn't.
4. Connect our board tool to Claude Code in my new folder, using the tool's official MCP server, signed in with my own login. From inside my new folder, run claude mcp list first; if a connector for our board tool is already there, skip this step. Otherwise check the tool's current docs for the right command. For Notion it is usually: claude mcp add --transport http notion https://mcp.notion.com/mcp (local scope, the default). For ClickUp or Asana, follow docs/clickup-setup.md or docs/asana-setup.md in my new folder (Asana needs an MCP app registered first).
5. Tell me exactly what to do next: open a new Claude Code session in my new folder, sign in to the board through /mcp if asked (choose the workspace where our board lives), then type /setup. Give me the folder's full path and our board link so I can paste them. Tell me /setup treats me as the outcome owner too, unless I name someone else; if I do, the vision, definitions of success and first stories need that person's answers, so it's easiest if they're with me.
```

## Quick start (system owner)

1. **Get the repo.** On GitHub, click "Use this template" and choose **Private** for the team's copy, because it will hold your business details. Don't use Fork (forks of public repos are public), and never switch the copy to Public later: that would publish its whole history. Then clone it and open the folder in Claude Code.
2. **Set up the board.** On Notion, duplicate the ready-made [AI Business OS Notion template](https://nickmillermarketing.notion.site/AI-Business-OS-Notion-template-42ac345575b481a28f6ac632e7b50a87) into a teamspace or shared page the whole team can open, not your private pages. On ClickUp or Asana, skip this step: `/setup` builds the board for you.
3. **Connect Claude Code to the board** with the board's connector or MCP server, signed in with your own login. If a tool does need a key, keep it in your `.env`, never in a committed file.
4. **Run `/setup`.** Claude Code interviews you (you're the outcome owner too, unless you name someone else), then fills in the roles, the team, a starting access list, the vision, the domains and a first epic with a few stories, and creates the domain folders. Or fill in the `[placeholders]` in `AGENTS.md` by hand.
5. **Invite the team.** Add each person to the board and to the private repo. `/setup` ends with a checklist; the [team setup guide](docs/team-setup.md) has the full steps and the agent prompts.

## Joining a team that's already set up

1. Ask the system owner to add you to the board and to the team's private repo.
2. Clone the repo on your own computer and open the folder in Claude Code.
3. Connect the board tool with **your own** login, never a shared one: for Asana or ClickUp, the "Teammates" section of its guide; for Notion, run the same connector command (`claude mcp add --transport http notion https://mcp.notion.com/mcp`) and sign in through `/mcp`.
4. Read [docs/roles.md](docs/roles.md), and check your line under "Access" in `AGENTS.md`. If it's missing, ask the system owner.
5. Don't run `/setup`. Paste the "First session" prompt from the [team setup guide](docs/team-setup.md), then point Claude Code at a story and start work.

## Working day to day

1. **Pull first.** Start each session with the latest rules (`git pull`, or ask Claude Code to).
2. **Work from stories.** Open Claude Code in the folder and say "work on" followed by the story link.
3. **End every session with `/end-session`.** It adds signed notes to the stories you worked on, flags any mistakes, and offers to commit on a branch and open a pull request for the system owner.
4. **Talk in team chat, record on the story.** If it isn't on the story, it didn't happen ([docs/team-comms.md](docs/team-comms.md)).
5. **Move your own stories, suggest the rest.** Move stories you work on from Ready to Doing, and to Blocked and back. When one is finished, add a "Ready for review:" note and tag the outcome owner, who checks it and moves it to Done. New stories go to the outcome owner; rule and access changes go to the system owner.
6. **Add or retire domains** with `/new-domain` and `/archive-domain`, with the outcome owner's yes. Nothing is ever deleted.
7. **Also use the Claude desktop or web app?** Copy the preferences and project instructions in [docs/claude-desktop.md](docs/claude-desktop.md), so chats there follow the same rules.
8. **Bringing in other agents?** The system owner follows [docs/connecting-other-agents.md](docs/connecting-other-agents.md).

### Big files

Keep images, videos, PDFs and spreadsheets wherever the team already stores files, for example a shared Google Drive, not in this repo. For housekeeping, give each domain its own folder there, named like the domain on the board, and link to the file from the story or context page that uses it.

## Ground rules baked in

- Two roles: the outcome owner moves work to Ready and to Done, and is accountable for every Done; the system owner owns the rules, access, security and token usage. Team members move their own stories in between.
- Agents change a status only when the person they work for says so, and only a move that person may make.
- Every person and agent has its own login and only the access written for it, at one of three levels.
- Agents ask the person they work for before deleting, publishing, sending, spending money or changing billing.
- Secrets never go in the repo, the board or chat.
- Every note on the board is dated and signed by person and agent.
- Decisions get logged on the board in the decider's own words, the same turn they're made.
- Agents flag their own mistakes on the story, and the system owner turns them into better rules.
- Notes live on stories and context pages only. Domain pages keep their definition of success and essentials; epic pages keep their outcome and link out to notes.
- Story and context pages get trimmed at about 2,500 words. Old notes move, word for word, to archive pages. Facts that are still true stay put.
- Platform-neutral: no plan or model advice, just a guide to what the system owner decides.

## Licence

MIT. See `LICENSE`. Keep the copyright line in copies you share.
