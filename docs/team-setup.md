# Team setup guide

> AI Kanban OS (team), created by Nick Miller, [Nick Miller Marketing](https://nickmillermarketing.com).

From nothing to a working board with everyone's agents running, without anyone on a call. The system owner follows this guide from the top. Teammates don't need it: they get a short welcome message (section 6) and work from the board.

**How the team version works.** The board is where the team works. The repo is the system owner's workshop: only they (and any technical teammate they choose) ever have a copy. The rules for every agent on the board live on one board page, **How we work**, which only the system owner edits. Every task starts with a line pointing agents to it, so a teammate's agent, on any AI platform, finds the rules from nothing but a task link.

Roles used below are explained in [roles.md](roles.md).

## 1. Before you start

Have these in hand before anyone installs anything:

- **A system owner.** Whoever owns the infrastructure and setup on the team. It could be the founder or someone else. They run everything in this guide.
- **An outcome owner.** The person who owns what the team works on: they own the projects, rank the tasks in each, and are the only one who can cancel a task once it's in Ready. Nobody signs off on tasks: agents move them when the written criteria on How we work are met. Usually that's whoever is setting this up, so the system owner holds both roles. If it's someone else, `/setup` tells you which permissions to give them.
- **The list of teammates**, with what each one works on.
- **A board workspace** (Notion, Asana or ClickUp) that everyone is in, on a paid plan with a seat per person, so you can give people view-only access to single pages. Asana needs the Advanced plan or above. On Notion, the board must sit somewhere the whole team can open it, such as a teamspace or a shared page, not your private pages. When you duplicate the template, Notion asks where to add it: pick the teamspace (usually your workspace name with "HQ" at the end), not "Add to Private".
- **For the system owner only:** a GitHub account (free is fine), git and ideally the GitHub CLI (`gh`) on their computer, and Claude Code installed there ([how to install it](https://code.claude.com/docs/en/quickstart)). Macs offer to install git the first time you run `git` in Terminal; for Windows and for `gh`, see [git-scm.com](https://git-scm.com/downloads) and [cli.github.com](https://cli.github.com). Use Claude Code on your own computer, not Claude Code on the web: a web session can't sign in to the team's board on its own.
- **For each teammate:** an AI app on a business plan that can connect to the board tool with their own login (for example Claude, ChatGPT or Gemini with a Notion, Asana or ClickUp connector), on their own computer or phone. No GitHub, no git, no repo.

## 2. Choose the AI plans

In most teams the business pays, and the system owner decides. The system works on any AI platform that can connect to the board, so pick what the team already uses or what suits it:

- **The system owner** needs a plan that includes Claude Code, because the setup and the repo's skills run there.
- **Teammates** need an AI app that can connect to the board with their own login. A business or team plan keeps work chats under the business's control and lets you remove a seat the day someone leaves. With Claude, that's a Claude Team plan or an individual plan per person (for example Max), paid by the business.

Plans and prices change often, so check the current options on the platform's pricing page (for Claude, [claude.com/pricing](https://claude.com/pricing)) before you decide, and check the plan includes connectors for your board tool. Then write down what you chose and why (see "5. Write down the team's choices").

## 3. Give the system owner full admin

The system owner needs admin access to everything the team's agents touch, so they can add people, set access and remove it:

- **The board:** workspace admin (or owner) in Notion, Asana or ClickUp.
- **GitHub:** owner of the team's repo, or admin of the GitHub organisation it lives in.
- **The AI plan:** admin of the team plan, or the person who manages billing for the individual plans.
- **Connected tools:** admin on every tool the agents will connect to (team chat, email, ads accounts, anything else).

## 4. The system owner sets up

1. Install Claude Code ([how to install it](https://code.claude.com/docs/en/quickstart)).
2. Open Claude Code in an empty folder and paste the setup prompt from the README: [Set up with one prompt (system owner)](../README.md#set-up-with-one-prompt-system-owner). It makes the team's private copy of the repo and connects the board.
3. Open a new Claude Code session in the new folder and type `/setup`. It treats you as the outcome owner unless you name someone else. If you do, have them with you if you can: the vision, the definitions of success, How we work and the first tasks need their answers and their yes.

`/setup` asks, one question at a time:

- your name, whether you're also the outcome owner (and, if not, who is and what access to give them), and who else is on the team;
- which team chat you use;
- the business, the vision, the business areas and their definitions of success, a few facts per business area, a first project and its tasks.

It then shows you the plan, including How we work with your names in it and a starting **Access** page (one line per person: which tools, at which level), and builds nothing until you both say yes. It fills in the board, adds How we work, Access and the "System feedback" task under Infrastructure, starts every task with the pointer line, creates the business area folders, fills in `AGENTS.md`, and offers to commit the result.

Board-specific notes: [asana-setup.md](asana-setup.md), [clickup-setup.md](clickup-setup.md). On ClickUp, share the Vision and Context Docs with the workspace straight after setup.

## 5. Write down the team's choices

On the board, add one context entry under the Infrastructure business area, "How our AI setup works": a context page on Notion, a record in the Context table on Asana, or a sub-page of the Context Doc on ClickUp. Write the plan you chose, who has which seat, which AI apps and models the team uses, any token budgets, and the date of each decision. What to decide: [system-owner-decisions.md](system-owner-decisions.md).

## 6. Invite the team

Teammates never get the repo. They get the board, their own AI app, and a welcome message.

**First, lock the team pages.** Make How we work and Access (and on Notion, the whole board apart from Tasks and Context) view-only for everyone except the system owner. Board permissions are what stop edits; the rule on the page only asks agents not to.

- **Notion:** on the board's front page, choose Share and set both the teamspace Members and "Everyone at [your workspace]" to "Can view". Click "Change and unlink" if Notion asks. Everything under it follows: Vision, Business areas, Projects, How we work and Access. Then open Tasks and Context and set the same two to "Can edit content", so each teammate's agent, signed in as them, can create tasks, add notes and move cards, but nobody can delete the board or change its fields. Set every access group: a broader one ("Everyone at [your workspace]") can override a stricter one. If the outcome owner isn't you, give them "Can edit" on the front page.
- **ClickUp:** share each Doc with the workspace as view-only.
- **Asana:** add the team to the "Infrastructure - How we work" project as Commenter.

Then check it: ask a teammate (or use a second test account) to try to edit How we work. If they can, fix the permission before going on.

**The system owner, for each teammate:**

1. Adds them to the board workspace, with edit access to the board's tasks, so they can add notes and move the ones they work on:
   - **Notion:** add them to the workspace as a Member (a paid seat, on Plus or above; most teams add people who are already members) and to the teamspace. The lock above already gives them the right access.
   - **Asana:** add them to each business area's projects as Editor.
   - **ClickUp:** share the board's Space with them with Edit access.
2. Adds their line to the Access page. Use the "Add a teammate" prompt below; it also writes their welcome message.
3. Gives them a seat on the AI plan (or confirms they have their own).
4. Sends them the welcome message, with the link to a first task.

**Then each teammate:**

1. Accepts the board invite.
2. In the AI app they use for work, connects the board tool and signs in with **their own** account, never a shared one. In the Claude app, that's the Notion, Asana or ClickUp connector in its connector settings; other apps have their own connector or app settings. If the app already has a board connector signed in to another workspace, they check it can open the team's board link, and if not, sign it in to the team's workspace. Teammates who use Claude Code instead: the "Teammates" section of [asana-setup.md](asana-setup.md) or [clickup-setup.md](clickup-setup.md), or for Notion `claude mcp add --transport http notion https://mcp.notion.com/mcp` and a sign-in through `/mcp`, in any folder; they don't need the repo.
3. Pastes the start prompt from the welcome message: "Work on this task: [link]". Their agent reads How we work, the task and their Access line, and tells them the next step. The other prompts are at the bottom of How we work.

**Who moves statuses.** Nobody signs off. Agents move tasks when the criteria on How we work are met, and people don't move cards by hand. None of the three tools can enforce that, because each agent uses its person's own login and needs to edit tasks to work. So the agents hold the rule: every move gets an agent note listing the criteria checked, and a move without one is a mistake to flag. Work limits are per team: Ready 8 and In Progress 6 to start, adjusted as the team sees fit.

**When someone leaves,** use the "Remove a teammate" prompt. There's no copy of the system on their computer: switching off their board access, their AI plan seat and their keys locks them out. Chat history stays with whoever holds their AI account, which is why a business plan is the safer choice.

### Technical teammates

A teammate who writes code may need the repo, for example to help build skills. That's the system owner's call, case by case. If they get it:

1. Add them to the team's private repo on GitHub as a collaborator, and give them a "repo" entry on their Access line.
2. They clone it (`gh repo clone <owner>/<repo>`) and work on branches; only the system owner merges.
3. Protect main so changes only come in through pull requests that the system owner merges, if the GitHub plan allows it. On a private repo that needs a paid plan: GitHub Pro for a personal account, or GitHub Team for an organisation. The free plans can't protect main on a private repo. Without it, the team agrees that only the system owner merges.
4. When they leave, remove their repo access the same day, along with everything else.

## 7. Connect team chat

Follow [team-comms.md](team-comms.md): one channel per business area (or one for everything), the board pinned, and the rule that everything gets saved to the task. Connecting an agent to chat is optional, and the system owner adds it like any other agent.

## 8. Check it works

Do this once everyone has joined:

- [ ] Each teammate pastes "Work on this task: [link]" for the first task. Their agent reads How we work before anything else (ask it which rules it's following and who the outcome owner is), checks their Access line, and changes nothing until asked.
- [ ] Each teammate's agent adds one test note to the first task, signed "YYYY-MM-DD - [Name] via [Agent]:".
- [ ] A teammate tries to edit How we work and the Access page, by hand and by asking their agent, and can't.
- [ ] A teammate asks their agent to add a task with no project to To do (it does), then to move it to Ready (it declines and says what's missing). Once the task has a project, a clear done-when and a reason it helps the project, the agent moves it to Ready with a note listing the criteria it checked.
- [ ] A teammate adds a test note to the System feedback task, and the system owner sees it.
- [ ] Every person and agent has a line on the Access page, and nobody shares a login or key.
- [ ] Every AI app the team uses follows the pointer line. Agents on some platforms may skip a link inside a task; if one does, add a line to that person's custom instructions in their app: "Before working on any task on our board, read How we work: [link]."
- [ ] "How our AI setup works" is on the board.

## Agent prompts (system owner)

Copy-paste prompts for the system owner's Claude Code, each in a new session in the team's repo folder. Paste them as they are: Claude Code asks you for what it needs first, and each prompt ends by telling you what to do next. The prompts for teammates and the outcome owner are on the board, at the bottom of How we work.

### Add a teammate

```text
Help me add a teammate. Read How we work and the Access page on our board first. Then interview me one question at a time: their name and what they work on, which AI app they'll use, and which tools their agents need beyond the board; for each tool, sort it into a level with the two questions under "Access" in AGENTS.md. Show me their new line for the Access page, and a short welcome message for them with our board link, the How we work link, how to connect their AI app to the board with their own login, and "Work on this task:" with a first task I pick. When I say yes, add the line to the Access page and log the change at the top of it. Then give me a checklist of what I still do myself: the board invite, their AI plan seat, sending the welcome message.
```

### Remove a teammate

```text
A teammate is leaving the team today. First ask me who. Then show me their line on the Access page and any agent that works for them. When I say yes, remove those lines from the Access page and log the change at the top of it. Then give me a checklist of what I have to switch off myself today: board access, AI plan seat, every key or connector issued to them, and repo access if they had a clone. Delete nothing else on the board.
```

### Weekly mistakes and system feedback review

```text
Read the System feedback task on our board, and list the tasks changed in the last 7 days (filter by last edited date; don't search note text, because board search may only match titles). Read each one and pick out notes starting "Mistake:" from those days. List each mistake and each System feedback note: the task, what happened, and the change proposed, if any. Then suggest at most three changes to How we work, the Access page or AGENTS.md that would stop them, each as the old and new wording, and say which need the outcome owner's yes. Keep How we work under about 1,000 words. Change nothing until I say yes; then make the changes, log them at the top of the page, add a note on the System feedback task saying what changed, and tell me what to commit if a repo file changed.
```

### Token check

```text
Look only at task and context pages changed in the last 30 days (filter by last edited date), plus the business area and project pages and How we work. Don't read the rest of the board. Find the task and context pages over about 2,500 words, any business area or project page holding notes, and say whether How we work is over about 1,000 words. List them with their length. Offer to trim each task or context page following "Keep pages lean" in How we work, one page at a time, with my yes for each.
```
