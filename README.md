I build software with AI, and the tooling that lets teams do it well.

AI doesn't remove the work, it moves it: from writing code to reviewing, testing and owning it. I work on that side of the problem, building MCP servers, agent skills and guardrails.

I'm Nick Prokesch, a senior engineer in Austin, TX. Previously: Rooster Teeth, H-E-B Digital, and Apple (contract), where I led a public WWDC web app from scratch to launch in three months.

## Selected work

**[Agent skills](https://github.com/prokizzle/claude-code-plugins)** for pull requests, structured reasoning and work planning, for Claude Code, Codex and other agents. [`babysit-prs`](https://github.com/prokizzle/claude-code-plugins/blob/HEAD/plugins/agent-workflows/skills/babysit-prs/SKILL.md) keeps open pull requests ready to merge, and its rules forbid dismissing a human reviewer's change request. [`bash-guard`](https://github.com/prokizzle/claude-code-plugins/blob/HEAD/plugins/agent-workflows/hooks/bash-guard.sh) blocks known commands that exit 0 with a wrong answer.

**[YNAB MCP server](https://github.com/prokizzle/ynab-mcp-server/blob/HEAD/FORK.md)** lets an AI assistant work with a YNAB budget. It's my fork of [calebl/ynab-mcp-server](https://github.com/calebl/ynab-mcp-server), adding a remote endpoint, an OAuth 2.1 server and more tools. On that endpoint, writes are off by default, and a name that [only partly matches](https://github.com/prokizzle/ynab-mcp-server/blob/HEAD/src/fork/policy.ts) is refused, because an agent moving money shouldn't guess.

**[knowledge-graph](https://github.com/prokizzle/knowledge-graph)** lets agents search an Obsidian vault as a graph. It's my fork of [obra/knowledge-graph](https://github.com/obra/knowledge-graph). Upstream searched by meaning or by keyword. I added a hybrid mode that runs both and [merges the rankings](https://github.com/prokizzle/knowledge-graph/blob/HEAD/src/lib/fusion.ts).

**[PlayaOS toolkit](https://github.com/prokizzle/playaos-ai-toolkit)** is a command line and a set of agent skills for [PlayaOS](https://playaos.app), my platform for Burning Man camps. Its companion [MCP server](https://www.npmjs.com/package/@playaos/mcp) lets agents read a camp's members, dues, applications and shifts, and act on some of them.

**[BecomingOne](https://github.com/prokizzle/becomingone-app)** is a meditation app built with Expo. Its audio engine and mini-player are native Swift modules; the Kotlin port for Android is unfinished.

[nick.prokes.ch](https://nick.prokes.ch) · [LinkedIn](https://www.linkedin.com/in/nickprokesch) · [nick@prokes.ch](mailto:nick@prokes.ch)
