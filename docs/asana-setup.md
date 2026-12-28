# Setting up with Asana

> AI Kanban OS (team), created by Nick Miller, [Nick Miller Marketing](https://nickmillermarketing.com).

This guide is for teams that run their work in Asana. The system owner runs setup once: they answer questions, and Claude Code builds the whole board (goals, portfolios, projects, tasks and Context tables), with a few clicks by hand at the end. Then each teammate connects with their own login (see "Teammates" below).

## What you need

- **Asana Advanced or above.** The layout uses portfolios, goals and tables, which Personal and Starter don't have. Asana's free trial starts on Advanced, so you can try it there first.
- Claude Code, installed and signed in.
- The team's private copy of this repo. The one-prompt setup in `README.md` makes it for you.
- A team in Asana for the projects, with everyone who will use the board in it. An existing team is fine.

## 1. Connect Asana to Claude Code

Setup uses two connections: Asana's official connector builds projects, tasks and tables, and a personal access token builds what the connector can't (portfolios, goals, and adding projects to portfolios).

**The connector.** Asana doesn't register Claude Code by itself, so you register it once:

1. Open the Asana developer console (My apps) and create an **MCP app**.
2. Set its redirect URL to exactly `http://localhost:8765/callback` and click Save.
3. Copy the app's client ID. In a terminal, inside your copy of the repo, run (with your client ID in place of `<CLIENT_ID>`):

   ```text
   claude mcp add --transport http --scope local --client-id <CLIENT_ID> --client-secret --callback-port 8765 asana https://mcp.asana.com/v2/mcp
   ```

   It asks for the client secret: paste it at that prompt, never into the chat. The connector is added for this folder only.
4. Start Claude Code in the folder, type `/mcp`, pick **asana** and sign in.

If the browser shows "connection refused" after you sign in, copy that page's address and paste it into the `/mcp` box straight away, before the sign-in times out.

**The personal access token.** In the same developer console, choose "Create new token". Save it yourself in a file called `.env` in your copy of the repo, as:

```text
ASANA_ACCESS_TOKEN=your-token
```

`.env` is never committed. Better still, keep it outside the folder (for example in a password manager) and load it from there. Never paste the token into the chat. The token can do anything your Asana account can, so treat it like a password. It belongs to the system owner, for setup and `new-area`; nobody else needs one.

## 2. Run setup

Type `/setup` in Claude Code and say you use Asana. Setup then:

1. Checks your plan, the connector and the token.
2. Asks which team the projects go in, and checks the workspace isn't already set up. Portfolios, goals and tables belong to the whole workspace, not to one team, so a new team doesn't keep a second board apart.
3. Interviews you, one question at a time: you, your business, your vision, your business areas (the big areas of your work) with their definitions of success and a one-line description, a few facts per business area, your first project and its tasks. It also asks which time period to put the goals in. An estimate is fine; you can change it later.
4. Shows you the full plan and waits for your yes.
5. Builds the board, checks it, and creates one folder per business area in your repo.

Take your time with the interview. You can skip any vision question and come back to it later.

## What setup builds

| Asana | Holds |
| --- | --- |
| Goal "Vision: <one line>" | Your vision, in the description |
| Portfolio "Business areas" | Every business area's portfolio |
| One portfolio per business area | The business area's projects, Infrastructure included |
| Goal "<Area>: <definition of success>" | The business area's definition of success, under the Vision goal, with the business area's portfolio linked as supporting work |
| Project "<Area> - <Project>", in its business area's portfolio | One project on your board: board view with To do, Ready, In Progress, Blocked, Done, and its definition of done in the description |
| A task in that project, in To do | One task on your board: a short current-state block and the done-when |
| Table "<Area> - Context" (Knowledge > Tables) | One record per fact, with a Detail field and a Status field (Current or Archived) |

A few things that look odd but are on purpose:

- **The vision is a goal, not Asana's "Our mission" box.** Agents can't read the mission box. Paste your vision there too if you like, but the Vision goal is the copy agents read.
- **Each business area is a goal and a portfolio.** The goal holds the definition of success and shows on your strategy map; the portfolio holds the work.
- **Every project starts with its business area name**, so it sorts next to its business area.
- **Each fact gets its own short record** (under about 300 words, named "Topic - Fact", for example "Customers - Who they are"). Short records cost agents far fewer tokens to read than one long document. When a record grows past 300 words, split it. When a fact goes out of date, set it to Archived rather than deleting it.
- **Portfolios are visible to the whole workspace and goals are company goals**, so everyone on the team can find the business areas and their definitions of success.
- **Asana Pages and a team per business area aren't used.** Agents can't read Pages, and portfolios already group the work by business area. Add teams later if you need them for access.

## By hand, after setup

Asana won't let Claude Code do these, so setup lists them for you:

- **Star** the Business areas portfolio, the Vision goal and each Context table, so they sit in your sidebar.
- **Share the project with your team** if setup says it's still private: open the project, choose Share, and give the team access. Asana sometimes ignores the "private to team" setting when a project is created.
- **Asana's default first project**, if your workspace has one with placeholder tasks: setup offers to delete it, and only does so with your yes.

## After setup

- Open your first task and start work on it. Setup gives you the link.
- Nobody signs off. Agents move tasks when the criteria on How we work are met: to Ready when the task has a project, a clear done-when and a reason it helps the project, and to Done when every done-when item is met. People don't move tasks by hand. The outcome owner owns the projects and is the only one who cancels a task once it's in Ready.
- Add new facts as new records in the business area's Context table.
- Close each working session with `end-session` in Claude Code, so notes land on the tasks you worked on.

## Teammates

Teammates don't need the repo. Each one connects Asana in the AI app they use, signed in with their own Asana login. In Claude Code, that means the connector from step 1 for themselves, in any folder: their own MCP app in the Asana developer console, the same `claude mcp add` command with their own client ID, and their own sign-in through `/mcp`. Never share a client secret or a login. They don't need a personal access token, and they don't run `/setup`: the board is already built. The system owner adds the team to the "Infrastructure - How we work" project as Commenter, so How we work and Access stay view-only (`docs/team-setup.md`, section 6).

## If something goes wrong

- **Claude Code can't see your workspace.** Type `/mcp`, pick asana, and sign in again. If sign-in fails, check the redirect URL in your MCP app is exactly `http://localhost:8765/callback` and saved.
- **Setup says the token doesn't work.** Check `ASANA_ACCESS_TOKEN` in `.env` is the whole token, with no spaces or quotes, then ask Claude Code to check again.
- **Setup says portfolios, goals or tables need a higher plan.** You're on Personal or Starter. Move to Advanced (or start the free trial) and run setup again.
- **Setup found an existing "Business areas" portfolio** (called "Domains" in older versions). Your workspace already has a board. To add a business area to it, use `new-area` instead of setup.
- **Setup stopped halfway.** It tells you what was created. Don't run it again straight away (that could make duplicates): ask Claude Code to finish from where it stopped.

## Feedback

Tell us how setup went at [Nick Miller Marketing](https://nickmillermarketing.com).
