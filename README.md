# Shikigami Skills

Agent Skills for [Shikigami](https://shikigami.dev), a free desktop app that runs coding agents side by side. Claude Code, Codex, Vibe and opencode each get their own terminal, and a local MCP server inside the app lets them hand work to each other and report back.

That MCP server gives agents the tools to talk. It doesn't teach them how to run a team. These skills do that part.

## What's in here

There are two skills, one for each level of the team. You give one agent a list of tickets, and it runs everything else through other agents.

The top agent uses `shikigami-supervisor`. It reads the tickets and starts one team per ticket, each in its own worktree and agent group. By default it runs three teams at a time and queues the rest. It never touches the code itself. Its job is to pass the teams' reports on to you and ask you before anything gets pushed. When two teams' plans change the same file, it warns both. After you merge a pull request, it updates the main checkout, removes the finished team and starts the next ticket.

It also keeps its hands off shared state, because every team on the machine depends on it. No Docker prune, no stash in the main checkout, no new permission rules unless you ask for them. I added that after the top agent did all three in one session. Nothing broke, but it could have.

Each team is run by a team supervisor with `shikigami-team-supervisor`. It doesn't write code either. It starts a planner, has the plan checked by two reviewers, one against the code and one against your project's rules, and then works through the plan one task at a time.

Every task gets a fresh developer and a fresh reviewer, and both are removed once the task passes. A new agent only knows the plan and what it's sent, so mistakes from task two don't leak into task five. Developers have to show the failing test run before the passing one. Review findings go to a new developer instead of the one who wrote the code.

When the last task is done, one more reviewer checks the whole branch against the ticket. Then the team supervisor squashes it into one commit, runs the full test suite and reports back. It pushes only when told to and never merges.

The team skill also covers the parts that tend to break parallel teams: a lock for things only one worktree can use at a time, like a Docker stack with fixed container names, and the gitignored files a fresh worktree doesn't have. It's opinionated, and that's intentional.

Both skills know the parts of the MCP server that are easy to get wrong. `DELIVERED` only means the text landed in a terminal, a `PENDING_DELIVERY` message is never sent later, and two agents writing the same files in one worktree will corrupt each other's work. The details live in [`references/shikigami-mcp.md`](skills/shikigami-supervisor/references/shikigami-mcp.md), which both skills read before their first call. Read it yourself if you want to know exactly what the agents can and can't do.

## Before you start

The skills only work inside Shikigami, with delegation turned on. Open Settings, go to Agent Delegation and switch on "Enable agent delegation". Restart any agent that was already running, because agents only get the MCP server when they start.

Two more settings are needed. Switch on "Let agents start and remove agents", which is off by default, and set "How deep teams can go" to 2 or more. The supervisor starts the team supervisors, and they start their own agents, so that's two levels below the agent you added. Each started agent asks for permissions like any other, so expect a few prompts per task.

Teams run on Claude Code or Codex. The supervisor brings a team template for each, with a model and effort per role, so you can see up front who does what. A supervisor running on Vibe or opencode asks you which engine its teams should use. opencode can only report back from version 2.2.5, so I'd keep it out of any role where you need an answer.

## Install

For Claude Code, add this repository as a plugin marketplace and install the plugin:

```text
/plugin marketplace add igornast/shikigami-skills
/plugin install shikigami@shikigami-skills
```

Third-party marketplaces don't auto-update by default, so run `/plugin marketplace update shikigami-skills` to pick up new versions.

For Codex, Gemini CLI, Cursor and other agents that read the [Agent Skills](https://agentskills.io) format, the [`skills` CLI](https://github.com/vercel-labs/skills) installs it for whichever agents it finds:

```bash
npx skills add igornast/shikigami-skills
```

Gemini CLI can also install the repository as an extension:

```bash
gemini extensions install https://github.com/igornast/shikigami-skills
```

If you'd rather not use any tooling, copy the folders into your agent's skills directory, for example `~/.claude/skills/` for Claude Code or `~/.agents/skills/` for Codex:

```bash
cp -r skills/* ~/.claude/skills/
```

Copy both. The team skill reads the MCP reference from the `shikigami-supervisor` folder next to it.

## Usage

Start one agent in your workspace and give it the tickets:

```text
Work on issues #12 and #15, one team per issue.
```

The skill triggers on requests like that. In Claude Code you can also call it directly with `/shikigami:shikigami-supervisor`. The supervisor reads the issues, tells you which teams it will start and which tickets wait, and starts them. Each team sends a plan summary first and a final report at the end. For a single ticket it starts a single team. If you already have a plan, mention it, and the team skips the planner but still has the plan reviewed.

You don't load `shikigami-team-supervisor` yourself. The supervisor tells each team to use it.

The supervisor asks you before a push and leaves merging to you. Otherwise it only stops for decisions nobody made up front, blockers only you can clear, or the same problem failing review twice.

With auto-submit off, which is the default, only an agent's first task runs on its own. Every later message, reports included, waits in the recipient's prompt until you press Enter. That's slower, but you see everything the agents send each other. I'd keep it that way until you trust the setup. If a team goes quiet, the supervisor tells you which terminal to look at.

## License

The skills are MIT licensed, so you can use, change and share them freely. See [LICENSE](LICENSE). Shikigami itself is free to use but has its own license.

If the skills are useful to you, a star on GitHub helps other people find them.
