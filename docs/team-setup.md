# Team setup guide

> AI Business OS (team), created by Nick Miller, [Nick Miller Marketing](https://nickmillermarketing.com).

From nothing to a working board with everyone's agents running, without anyone on a call. The system owner follows this guide from the top. Teammates only need the second half of "6. Invite the team" ("Then each teammate").

Roles used below are explained in [roles.md](roles.md).

## 1. Before you start

Have these in hand before anyone installs anything:

- **A system owner.** Whoever owns the infrastructure and setup on the team. It could be the founder or someone else. They run everything in this guide.
- **An outcome owner.** The person who owns what the team works on: they make work clear, they are the only one who moves stories to Ready and to Done, and they're accountable for every Done. Usually that's whoever is setting this up, so the system owner holds both roles. If it's someone else, `/setup` tells you which permissions to give them.
- **The list of teammates**, with what each one works on.
- **A board workspace** (Notion, Asana or ClickUp) that everyone is in. Asana needs the Advanced plan or above. On Notion, the board must sit somewhere the whole team can open it, such as a teamspace or a shared page, not your private pages.
- **A GitHub account for each person.** Free ones are fine.
- **Git on each computer**, and ideally the GitHub CLI (`gh`), to copy the repo. Macs offer to install git the first time you run `git` in Terminal; for Windows and for `gh`, see [git-scm.com](https://git-scm.com/downloads) and [cli.github.com](https://cli.github.com). Claude Code can walk you through it.
- **A computer for each person.** Everyone works on their own machine, never a shared one or a shared login. That's both safer and simpler: each person's agents act with that person's own access.

## 2. Choose the AI plans

In most teams the business pays. The system owner decides which way to go; there are two common options:

- **A Claude Team plan** for the whole team: one bill, central admin, seats you add and remove. This makes the most sense in most cases.
- **An individual Claude plan for each person** (for example Max), paid by the business. This can work out cheaper for some teams.

Plans and prices change often, so check the current options on [claude.com/pricing](https://claude.com/pricing) before you decide, and make sure the plan you pick includes Claude Code. Then write down what you chose and why (see "5. Write down the team's choices").

## 3. Give the system owner full admin

The system owner needs admin access to everything the team's agents touch, so they can add people, set access and remove it:

- **The board:** workspace admin (or owner) in Notion, Asana or ClickUp.
- **GitHub:** owner of the team's repo, or admin of the GitHub organisation it lives in.
- **The AI plan:** admin of the Claude Team plan, or the person who manages billing for the individual plans.
- **Connected tools:** admin on every tool the agents will connect to (team chat, email, ads accounts, anything else).

## 4. The system owner sets up

1. Install Claude Code ([how to install it](https://code.claude.com/docs/en/quickstart)).
2. Open Claude Code in an empty folder and paste the setup prompt from the README: [Set up with one prompt (system owner)](../README.md#set-up-with-one-prompt-system-owner). It makes the team's private copy of the repo and connects the board.
3. Open a new Claude Code session in the new folder and type `/setup`. It treats you as the outcome owner unless you name someone else. If you do, have them with you if you can: the vision, the definitions of success and the first stories need their answers and their yes.

`/setup` asks, one question at a time:

- your name, whether you're also the outcome owner (and, if not, who is and what access to give them), and who else is on the team;
- which team chat you use;
- the business, the vision, the domains and their definitions of success, a few facts per domain, a first epic and its stories.

It then shows you the plan, including a starting **Access** list (one line per person: which tools, at which level), and builds nothing until you both say yes. It fills in the board, the domain folders and `AGENTS.md`, and commits the result.

Board-specific notes: [asana-setup.md](asana-setup.md), [clickup-setup.md](clickup-setup.md). On ClickUp, share the Vision and Context Docs with the workspace straight after setup.

## 5. Write down the team's choices

On the board, add one context entry under the Infrastructure domain, "How our AI setup works": a context page on Notion, a record in the Context table on Asana, or a sub-page of the Context Doc on ClickUp. Write the plan you chose, who has which seat, which models the team uses, any token budgets, and the date of each decision. That's the page a new teammate reads first. What to decide: [system-owner-decisions.md](system-owner-decisions.md).

## 6. Invite the team

The system owner, for each teammate:

1. Adds them to the board workspace, with edit access to the board's stories, so they can move the ones they work on:
   - **Notion:** add them to the teamspace (or share the board page) with "Can edit".
   - **Asana:** add them to each domain's projects as Editor.
   - **ClickUp:** share the board's Space with them with Edit access.
2. Adds them to the team's private repo on GitHub as a collaborator.
3. Gives them a seat on the AI plan (or confirms they have their own).
4. Checks their line under "Access" in `AGENTS.md` is right. If they have no line yet, use the "Add a teammate" prompt below.
5. If your GitHub plan supports it, protects main so changes only come in through pull requests that the system owner merges.

**Who moves statuses.** None of the three tools can stop one person making one status move while allowing another. The agents hold the line instead (see "Statuses: who moves what" in `AGENTS.md`). A strict team can give teammates a lower board permission so only the outcome owner can change anything. The cost: each person's agent uses that person's login, so their agents can't move stories to Doing or Blocked either, and on Notion they can't add notes to story pages. Most teams shouldn't.

Then each teammate, on their own computer:

1. Installs Claude Code and signs in with their own account.
2. Accepts the GitHub invite and clones the team's repo: `gh repo clone <owner>/<repo>`, or GitHub's Code button.
3. Connects the board tool in that folder with **their own** login. For Notion: `claude mcp add --transport http notion https://mcp.notion.com/mcp`, then sign in through `/mcp`. For Asana or ClickUp: the "Teammates" section of its guide.
4. Starts Claude Code in the folder and pastes the "First session" prompt below.
5. Doesn't run `/setup`. The board is already built.

Teammates who also use the Claude desktop or web app set up their preferences from [claude-desktop.md](claude-desktop.md).

## 7. Connect team chat

Follow [team-comms.md](team-comms.md): one channel per domain (or one for everything), the board pinned, and the rule that everything gets saved to the story. Connecting an agent to chat is optional, and the system owner adds it like any other agent.

## 8. Check it works

Do this once everyone has joined:

- [ ] Each person's Claude Code can open the board and read a story.
- [ ] Each person adds one test note to the first story, signed "YYYY-MM-DD - [Name] via Claude Code:".
- [ ] One teammate runs `/end-session`; it offers a branch and pull request, and the system owner merges it.
- [ ] The outcome owner moves one story to Ready. A teammate moves it to Doing, then adds a "Ready for review:" note and tags the outcome owner. Only the outcome owner moves it to Done.
- [ ] Every person and agent has a line under "Access", and nobody shares a login or key.
- [ ] "How our AI setup works" is on the board.

## Agent prompts

Copy-paste prompts for Claude Code. Each one goes in a new session in the team's repo folder. Replace the `[placeholders]` first.

### First session (each teammate)

```text
I'm [Your name], joining the team. Read AGENTS.md and docs/roles.md, then tell me in a few lines: who the outcome owner and the system owner are, what my line under "Access" says I can do, and anything I'm missing to start (board connection, my Access line). Check you can open the board. Don't change anything. Then ask me which story to start on.
```

### Add a teammate (system owner)

```text
Add [Name] to the team. They work on [what they work on]. Interview me one question at a time: which tools their agents need and, for each, sort it into a level with the two questions under "Access" in AGENTS.md. Then show me the new lines for "Roles" and "Access". When I say yes, commit them on a branch and open a pull request. After that, give me a checklist of the invites I still have to send myself (board, GitHub repo, AI plan seat).
```

### Remove a teammate (system owner)

```text
[Name] is leaving the team today. Show me their lines under "Roles" and "Access" in AGENTS.md, and any agent that works for them. When I say yes, remove those lines on a branch and open a pull request. Then give me a checklist of what I have to switch off myself today: board access, GitHub repo access, AI plan seat, and every key or connector issued to them. Delete nothing on the board.
```

### Weekly mistakes review (system owner)

```text
List the stories changed in the last [7] days (filter by last edited date; don't search note text, because board search may only match titles). Read each one and pick out notes starting "Mistake:" from those days. List each one: the story, what happened, and the rule change proposed, if any. Then suggest at most three changes to AGENTS.md that would stop the same mistakes, as a diff. Change nothing until I say yes; then commit on a branch and open a pull request.
```

### Weekly board review (outcome owner)

```text
Show me the board as it stands. First, stories still in Doing that have a "Ready for review:" note. Then any story moved to Ready or Done this week by someone other than me, where the board shows who moved it. Then stories in Doing and Blocked, with each one's current-state block in one line, and any new stories teammates proposed in their notes this week. Don't change anything. I'll tell you which stories to move and which proposals to accept.
```

### Can I mark this Done? (outcome owner)

```text
Check [story link] before I mark it Done. Read the story, its done-when, its epic and the newest notes, and open the real work it links to. List each done-when item as met or not met, with what you checked, and flag anything the epic needs that the story missed. Don't change the status: the call, and the responsibility for it, are mine.
```

### Token check (system owner)

```text
Look only at story and context pages changed in the last [30] days (filter by last edited date), plus the domain and epic pages. Don't read the rest of the board. Find the story and context pages over about 2,500 words, and any domain or epic page holding notes. List them with their length. Offer to trim each one, following "Keep story and context pages lean" in AGENTS.md, one page at a time, with my yes for each.
```
