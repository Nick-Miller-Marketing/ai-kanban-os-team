# CLAUDE.md

@AGENTS.md

Claude Code specifics only. `AGENTS.md` (imported above) is the shared instruction file and wins over this file.

## Claude Code

- At the start of a session, read the board's "How we work" page (linked under "Who this is for" in `AGENTS.md`), then the business area's `AGENTS.md` and `context.md` when the person you work for names a business area, and open the task you are working on before starting. If you don't know who that person is, ask their name: every note you write is signed with it.
- Before starting work, run `git pull` (or tell the person if there are changes that block it), so you work from the team's latest rules.
- Connect to the board through its connector or MCP server (Notion, Asana or ClickUp), not the browser. Use the browser only when no connector can do the job.
- Read board pages as markdown where the connector offers it. It costs far fewer tokens than raw blocks.
- Close sessions with the `end-session` skill.
- Keep keys in your own `.env` or outside this folder. MCP servers that need a key should load it from there, never from a config file committed to git.
