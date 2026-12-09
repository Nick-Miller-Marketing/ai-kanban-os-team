# Roles

> AI Business OS (team), created by Nick Miller, [Nick Miller Marketing](https://nickmillermarketing.com).

When one person runs a business with AI agents, that person decides everything: what to work on, and how the agents work. On a team, those two jobs split. Without a clear owner for each, cards move without anyone deciding, agents get access nobody remembers giving, and rules drift.

So every team names two roles. They are written at the top of the board's How we work page, under "Who's who".

## Outcome owner

The person who owns **what** the team works on and what success looks like. For example the founder, a head of growth, a pod lead, an agency owner or a creative director. They make work clear: a story they move to Ready is one anyone can pick up and finish.

They own:

- **The vision** and each domain's **definition of success**. Only they change them.
- **Priorities.** Accountable for which epics and stories matter now. How the team agrees on them together is up to the team.
- **Both ends of the board.** They are the only one who moves a story to Ready (the work is clear) and to Done (the work meets its done-when). Team members move their own stories between Ready, Doing and Blocked. Epic and domain statuses are the outcome owner's too.
- **Every Done.** Before moving a story to Done, they check it against its done-when and its epic, themselves or with an agent's help. If a story marked Done doesn't meet its done-when, that's on the outcome owner, not the team member and not the agent. That's why they make work clear before it goes to Ready.
- **New domains, epics and stories.** Anyone can propose one. It gets created only after the outcome owner's yes to that specific one.

Why one person holds both ends: the board is the team's single view of what's done and what's next. If work goes to Ready before it's clear, or to Done before it's checked, nobody can trust it. Holding both ends makes one person accountable for both.

Team members flag finished work with a "Ready for review:" note on the story and a tag in team chat (see "Statuses: who moves what" on How we work). Some teams add a "Review" column before Done instead; teams that want one can add it themselves.

The board tools can't stop one person making one status move while allowing another, so the line is held by the agents: a team member's agent declines a move to Ready or Done, checks the done-when with them instead, and writes the "Ready for review:" note. Everyone still sees and edits the board. A person can still drag a card by hand; the weekly board review catches that.

## System owner

The person who owns **how** the agents work. This role is easy to miss, because in a solo setup it's invisible: the owner just does it. On a team, someone has to.

It's whoever owns the infrastructure and setup on the team. It could be the founder, an operations lead, or the most technical person. It doesn't need a developer; it needs someone careful who will keep at it.

They own:

- **The system.** The board's How we work page, which they change together with the outcome owner, and the repo: `AGENTS.md`, every domain's `AGENTS.md`, `CLAUDE.md` and the skills. The repo is their workshop; teammates never need a copy. Anyone can propose a change on the "System feedback" story; the system owner makes it.
- **Access.** Who and which agents can reach which tools, at which level (the board's Access page). They add people and agents, and remove them the day someone leaves.
- **Security.** Private repo, view-only team pages, own logins and keys for everyone, no secrets in the repo, the board or chat.
- **Token usage.** Keeping the team's AI use efficient: lean pages, the right plans and models, and watching for waste (see `docs/system-owner-decisions.md`).
- **Setup.** They run setup first, then invite the rest of the team ([team-setup.md](team-setup.md)). They hold full admin on everything the agents touch: the board, the repo, the AI plan and every connected tool.
- **Getting better.** They read the "System feedback" story and the "Mistake:" notes agents leave on stories, every week, and turn them into better rules.

## Team members

Everyone else. They work from stories, with their own AI app and their own login, against the same board and the same How we work page. They don't work on the system itself.

- They can read the board, work on stories, add dated notes, move the stories they work on from Ready to Doing and between Doing and Blocked, and propose stories. Problems with the setup go on the "System feedback" story. When a story's done-when looks met, they add a "Ready for review:" note and tag the outcome owner.
- Their agents sign every note with the date, the person and the agent ("2026-03-14 - Sam via Claude Code:").
- Their agents ask them before anything that can't be undone, and only if their "Access" line allows it.
- Their agents change a status only when they say so, and only a move they may make.

## One person, two hats

Usually the person who sets the system up holds both roles; `/setup` assumes so unless they name someone else as outcome owner. On a team of two or three, one person often holds both roles, or the outcome owner is also a team member doing everyday work. That's fine. What matters is that each role has one named person, so nobody has to guess whose yes counts.

## Who says yes to what

| Decision | Who says yes |
| --- | --- |
| Vision, definitions of success | Outcome owner |
| New domain, epic or story | Outcome owner |
| Story to Ready, story to Done, epic and domain statuses | Outcome owner |
| Story from Ready to Doing, Doing to Blocked and back | The team member on it |
| How we work | System owner, with the outcome owner |
| The repo (`AGENTS.md`, skills) | System owner |
| Who or what gets access, at which level | System owner |
| Plans, models, seats, token budgets | System owner, with the outcome owner where it costs money |
| Publishing, sending, deleting, spending | The person the agent works for, if their Access line holds Level 3 for that tool |
| Drafts, notes, reading | Nobody needs to; just do it |
