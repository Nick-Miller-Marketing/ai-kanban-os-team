# Roles

> AI Kanban OS (team), created by Nick Miller, [Nick Miller Marketing](https://nickmillermarketing.com).

When one person runs a business with AI agents, that person decides everything: what to work on, and how the agents work. On a team, those two jobs split. Without a clear owner for each, cards move without anyone deciding, agents get access nobody remembers giving, and rules drift.

So every team names two roles. They are written at the top of the board's How we work page, under "Who's who".

## Outcome owner

The person who owns **what** the team works on and what success looks like. For example the founder, a head of growth, a pod lead, an agency owner or a creative director. They coach rather than sign off: they write projects clear enough that the team can break them into tasks without waiting for them.

They own:

- **The vision** and each business area's **definition of success**. Only they change them.
- **The projects.** They create them, move them through their statuses, and rank the tasks inside each one by the order of the cards in each column. New business areas and projects need their yes.
- **Priorities.** Accountable for which projects and tasks matter now. A task that sits at the top of a column and isn't being worked on is their signal to step in.
- **Canceling.** Only they can cancel or delete a task once it's in Ready. The agent records a one-line reason on it: "project unclear", "priorities changed" or "other". Repeated cancels usually mean a project wasn't clear enough.
- **Coaching.** When a team member can't tell what a project wants, they flag it with a "Coaching request:" note on the task and a one-line link on the project. The outcome owner talks to them directly and makes the project clearer if it needs it.

Nobody signs off on tasks. Agents move a task to Ready when it has a project, a clear done-when and a short reason it helps the project, and to Done when every done-when item is met, with proof in the note. People don't move cards by hand. Sign-offs make one person a bottleneck; clear projects and written criteria let the team move without waiting.

The board tools can't stop a person dragging a card by hand, so the agents hold the rule: every move gets a short agent note listing the criteria checked, and a move without one is a mistake to flag.

## System owner

The person who owns **how** the agents work. This role is easy to miss, because in a solo setup it's invisible: the owner just does it. On a team, someone has to.

It's whoever owns the infrastructure and setup on the team. It could be the founder, an operations lead, or the most technical person. It doesn't need a developer; it needs someone careful who will keep at it.

They own:

- **The system.** The board's How we work page, which they change together with the outcome owner, and the repo: `AGENTS.md`, every business area's `AGENTS.md`, `CLAUDE.md` and the skills. The repo is their workshop; teammates never need a copy. Anyone can propose a change on the "System feedback" task; the system owner makes it.
- **Access.** Who and which agents can reach which tools, at which level (the board's Access page). They add people and agents, and remove them the day someone leaves.
- **Security.** Private repo, view-only team pages, own logins and keys for everyone, no secrets in the repo, the board or chat.
- **Token usage.** Keeping the team's AI use efficient: lean pages, the right plans and models, and watching for waste (see `docs/system-owner-decisions.md`).
- **Setup.** They run setup first, then invite the rest of the team ([team-setup.md](team-setup.md)). They hold full admin on everything the agents touch: the board, the repo, the AI plan and every connected tool.
- **Getting better.** They read the "System feedback" task and the "Mistake:" notes agents leave on tasks, every week, and turn them into better rules.

## Team members

Everyone else. They work from tasks, with their own AI app and their own login, against the same board and the same How we work page. They don't work on the system itself.

- Through their agents, they add tasks to To do at any time, get them to Ready when the criteria are met, work on them, add dated notes, and move them to Done when every done-when item is met. They propose new business areas and projects to the outcome owner. Problems with the setup go on the "System feedback" task.
- Their agents sign every note with the date, the person and the agent ("2026-03-14 - Sam via Claude Code:").
- Their agents ask them before anything that can't be undone, and only if their "Access" line allows it.
- Their agents move a task only when they ask and the criteria are met; otherwise the agent says what's missing.

## One person, two hats

Usually the person who sets the system up holds both roles; `/setup` assumes so unless they name someone else as outcome owner. On a team of two or three, one person often holds both roles, or the outcome owner is also a team member doing everyday work. That's fine. What matters is that each role has one named person, so nobody has to guess whose yes counts.

## Who says yes to what

| Decision | Who says yes |
| --- | --- |
| Vision, definitions of success | Outcome owner |
| New business area or project, project and business area statuses | Outcome owner |
| Canceling a task once it's in Ready | Outcome owner |
| New task in To do | Anyone, through their agent |
| Task moves (To do, Ready, In Progress, Blocked, Done) | Nobody signs off: the agent moves it when the criteria on How we work are met |
| How we work | System owner, with the outcome owner |
| The repo (`AGENTS.md`, skills) | System owner |
| Who or what gets access, at which level | System owner |
| Plans, models, seats, token budgets | System owner, with the outcome owner where it costs money |
| Publishing, sending, deleting, spending | The person the agent works for, if their Access line holds Level 3 for that tool |
| Drafts, notes, reading | Nobody needs to; just do it |
