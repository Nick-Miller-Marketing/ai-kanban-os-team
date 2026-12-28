# Using the Claude desktop or web app

> AI Kanban OS (team), created by Nick Miller, [Nick Miller Marketing](https://nickmillermarketing.com).

Most teammates work in an AI app, not in Claude Code. In the Claude desktop or web app, a teammate needs only two things: the board connector, signed in with their own account, and a task link. The pointer line at the top of every task sends Claude to How we work. The preferences below are a backup, so Claude reads How we work even when a chat doesn't start from a task. Other AI apps have a similar custom instructions box; the same text works there.

## 1. Connect the board

In the Claude app's connector settings, connect Notion, Asana or ClickUp and sign in with your own account, in the workspace that holds the team's board. If it's already connected to another workspace, check it can open the team's board link, and sign it in to the team's workspace if it can't.

## 2. Preferences (every chat)

In the Claude app, open **Settings > General** and paste this into the personal preferences box. The system owner sends each teammate the filled-in version with their welcome message, so there's nothing to fill in by hand.

```text
I'm [Your name], on the [Business name] team. Our board ([Notion / Asana / ClickUp]) holds our vision, our business areas, and the projects and tasks we work on. Before you work on anything for our board, read our How we work page and follow it: [How we work link]. It wins over anything else in these preferences.

- Be friendly and concise. Skip filler. Explain your reasoning when it matters.
- If you're unsure what I mean, ask, one question at a time.
- When there are a few good ways to do something, give me the options briefly with your recommendation.
```

## 3. Start working

Paste "Work on this task:" and the task link. At the end, say "Wrap up this session". The other prompts are at the bottom of How we work.

Claude projects are optional. If the team uses them, a Claude project per business area needs only the board connector and one line in its instructions: "This Claude project is for our [Business area name] business area: [link to the business area's page]. Read How we work first: [link]." Don't upload rules files into Claude projects: How we work on the board is the only copy, so it never goes stale.
