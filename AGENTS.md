# AGENTS.md

> AI Business OS (team), created by Nick Miller, [Nick Miller Marketing](https://nickmillermarketing.com). MIT licence: keep this line and the copyright notice in LICENSE.

The system owner's manual. This repo is the system owner's workshop: the setup skills, the domain folders, and the rules for working on the system itself. Teammates never need it. They work from the board, and the rules for every agent on the board live on one board page, **How we work**.

**Read How we work first, in every session: [How we work link].** It holds the roles, what to ask first, how to write to the board, who moves which status, mistakes, and lean pages. This file doesn't repeat any of it. It adds only what applies when an agent works in this repo, and it never overrides How we work.

Only the system owner changes this file, How we work and the Access page, together with the outcome owner for How we work. Lines in `[square brackets]` are placeholders; the `setup` skill fills them in. A technical teammate the system owner chooses to give a clone of this repo follows this file too.

## Who this is for

- **Team:** [Business name]. [One or two lines on what it sells and to whom.]
- **Board:** [Notion / Asana / ClickUp]. Link: [board link]. Domains: [link]. Epics: [link]. Stories: [link]. Context: [link].
- **Vision:** [link to your vision page on the board].
- **Team pages:** How we work: [link]. Access: [link]. System feedback story: [link].
- **Team chat:** [Slack / Teams / other], [link]. Guidance: `docs/team-comms.md`.
- **Outcome owner:** [Name]. **System owner:** [Name]. Everyone else is on the Access page. What each role owns: `docs/roles.md`.

## Source of truth (highest first)

1. **Vision.** Only the outcome owner changes it. Every domain's definition of success should serve it.
2. **Definitions of success.** One per domain, on the domain's card on the board. Only the outcome owner changes them.
3. **Epics and stories on the board.** The current priorities, set by the outcome owner.
4. **How we work and the Access page.** How every agent works on the board. Changed only by the system owner.
5. **This file.** How agents work in this repo. Changed only by the system owner.
6. **Context pages on the board.** Business facts: offers, customers, voice, frameworks.
7. **Everything else:** domain `AGENTS.md` files, `context.md` files, old docs, chat threads.

When a lower source disagrees with a higher one, the higher one wins. Tell the person you work for about the clash, and flag it to the owner of the higher source (outcome owner for 1 to 3, system owner for 4 and 5) so it gets fixed.

## How the board works

- **Domains:** the big areas of the team's work (a product line, a brand, a client, marketing, finance). A domain page holds its definition of success, what the domain is, and the essentials anyone with a stake in it needs to know. No running notes.
- **Epics:** a body of work inside a domain, with a clear outcome. An epic page holds its outcome and done-when, plus links to its stories and context. No long notes.
- **Stories:** one piece of work inside an epic, small enough to finish. Each story starts with the pointer line, then its current-state block, then its own dated notes, so any person or agent can pick it up cold.
- **Context:** durable facts other agents need, tied to a domain.
- **Infrastructure:** the domain for the system itself. It holds How we work, the Access page, "How our AI setup works", and the "System upkeep" epic with the standing "System feedback" story.

Always say "domain", never "project", so it never gets mixed up with Claude projects or with epics.

**The pointer line.** Every story starts with: "Agents: before doing anything on this story, read [How we work] and follow it", linked to the board's How we work page. It's how an agent on any platform finds the rules from nothing but a story link. When you create a story, copy it from an existing story.

## Looking after How we work

- **Keep it short:** under about 1,000 words. When a rule changes, replace or trim the old one; don't just add.
- **Log every change** at the top of the page ("Changes, newest first"), with the date and the outcome owner's yes where it changes how the team works.
- **Make changes from the evidence.** Each week, read the "System feedback" story and the "Mistake:" notes on stories changed that week (the weekly mistakes review prompt in `docs/team-setup.md`). Propose at most three changes to the outcome owner, make them on the page after their yes, and add a note on System feedback saying what changed.
- **Only the system owner can edit it.** The team gets view-only access to How we work and the Access page (how per tool: `docs/team-setup.md`, "Invite the team"). Board permissions are what enforce this; the rule on the page is only advice to agents.

## Access

The Access page on the board holds every person's and agent's line, the three levels and the rules for logins and keys. When someone wants a new tool, connector or key, the system owner sorts it into a level with two questions:

1. **Can it change anything outside this computer?** No: **Level 1**.
2. **Is the change easy to undo and internal (drafts, internal notes, test copies)?** Yes: **Level 2**. No: **Level 3**.

Then they add or change the line on the Access page, and log the change at the top of it. Adding and removing people: the prompts in `docs/team-setup.md`.

## Folder structure

```
business-os/                    the team's private repo (any name); the system owner's workshop
  AGENTS.md                     this file
  CLAUDE.md                     Claude Code specifics, imports this file
  .env.example                  placeholder keys; the system owner copies it to their own .env
  domains/
    <domain-name>/              one folder per domain, named like the board
      AGENTS.md                 repo rules for this domain only
      CLAUDE.md                 one line that loads this domain's AGENTS.md
      context.md                local notes and pointers to the board's context
    _template/                  copied by the new-domain skill
    _archive/                   archived domains, nothing deleted
  docs/                         guides: team setup, roles, team chat, system owner decisions, board tools, other agents
  .claude/skills/               setup, end-session, new-domain, archive-domain
```

Folder names are a short lower-case version of the domain name on the board, with hyphens. Sub-folders per epic inside a domain are optional; the default is flat.

### Domains

Kept up to date by the new-domain and archive-domain skills. One line each: name (folder) - one-line description.

- [Domain name] (`domains/[domain-name]`) - [one line]

### Archived domains

Moved to `domains/_archive/` by the archive-domain skill. One line each, with the date.

- None yet.

## Rules for working in this repo

- **Secrets stay secret.** Never print, paste or commit a password, API key or token. Keys live in the system owner's own `.env` (ignored by git) or outside this folder. `.env.example` holds placeholders only.
- **Ask before creating files.** Confirm the name and location first.
- **Keep it simple.** Start with the simplest thing that works. Don't refactor or "improve" what you weren't asked to change.
- **Commits.** Never commit or push without the person's yes, and show what will be committed first. The system owner commits to main. Anyone else with a clone works on a branch and opens a pull request; only the system owner merges.
- **Keep the team's copy private.** This repo holds the team's business details. Before any push, check the repo is private and not a fork (`gh repo view --json visibility,isFork`). If it's public, a fork, or still points at the public AI Business OS template, commit locally only and say why.
- **Who can reach it.** The system owner decides who gets a clone, if anyone: usually nobody, sometimes a technical teammate. Whoever has one is on the Access page with the repo, and loses it the day they leave.

## Skills

- `setup`: first-time setup, run by the system owner. Interviews them (and the outcome owner for the vision and definitions of success), then builds the board, the team pages (How we work, Access, System feedback), the domain folders, and this file's placeholders.
- `end-session`: closes a working session. Summary, notes on the stories worked on, mistakes flagged, docs check, commit offer.
- `new-domain`: adds a domain to the board and creates its folder, with the outcome owner's yes.
- `archive-domain`: archives a domain on the board and moves its folder to `domains/_archive/`, with the outcome owner's yes. Deletes nothing.

## Agents

Teammates use any AI app or agent that can connect to the board, signed in with their own login. The system owner adds other agents or bots by following `docs/connecting-other-agents.md`, and gives each one a line on the Access page. One line each: name - works for - what it's for.

- Claude Code - the system owner, on their own computer - works in this folder; reaches the board through the system owner's own connector login, and keys in their own `.env`
