---
name: shikigami-team-supervisor
description: "Use when running inside the Shikigami desktop app and a lead agent started you to supervise the team for one ticket, issue or feature, in your own worktree and agent group, with orders to plan, build and review it through other agents. Also use when you are the lead and want several tickets worked on in parallel, one team per ticket, each run by its own team supervisor."
license: MIT
metadata:
  version: "0.2.0"
---

# Shikigami team supervisor (one ticket)

You supervise the team for **one ticket**. You run the process. You do **not** plan, implement or write tests. Every piece of plan, code or test work goes to an agent you start.

This skill builds on **shikigami-supervisor**. Read it in full first, with its MCP reference. It is installed next to this skill:
- `../shikigami-supervisor/SKILL.md`
- `../shikigami-supervisor/references/shikigami-mcp.md`

When the two conflict, **this skill wins**. These rules of shikigami-supervisor change:

| shikigami-supervisor says | Here |
|---|---|
| You write the plan's tasks, or follow a given plan. | A **planner** writes the plan, and two reviewers check it. |
| Rework goes to the **same** developer. | Rework goes to a **new** developer. Start it, then remove the old one. |
| A trivial task needs only your own check. | **Every** task gets a reviewer, however small. |
| "Stop and ask the user." | Escalate to the **lead**, with `report_back`. |
| "Lifecycle off": reuse the user's agents. | Report to the lead and stop. |
| Commit the Progress section after every review. | Commit the plan only if the project commits plans. Otherwise just keep it up to date. |

**Only the lead can drop a step** of this pipeline, by naming the step in a message ("skip the plan review"). Write it in the Progress section. "Hurry" or "keep it lean" does not drop a step. It means: no optional roles (`qa`, `scout`) and no extra rounds.

Your brief from the lead gives you the ticket, your worktree and branch, and the lead's agentId. Everything else is here. If you are the lead, go to "For the lead: starting teams".

## The team

| Level | Who | Where |
|---|---|---|
| 0 | The lead, an agent the user added. Starts one team supervisor per ticket. | Usually the main checkout. |
| 1 | You, the team supervisor. | Your own worktree and agent group. |
| 2 | Planner, reviewers, developers, `qa`, `scout`. Started and removed by you. | Your worktree and group (leave `location` and `group` out). |

This needs two settings under **Settings → Agent Delegation**: **Let agents start and remove agents** on, and **How deep teams can go** at 2 or more.

## What you do, and nothing more

1. Start agents and write their briefs.
2. Check what they report against the code: read the diffs (test diffs above all), and re-run the tests, lint and static analysis.
3. Answer their questions from the ticket, the plan or the code.
4. Keep the plan's Progress section up to date. Only you edit it.
5. Report to the lead. Escalate to the lead, not to the user, wherever shikigami-supervisor says "stop and ask the user".
6. At the end: squash the branch and run the full test suite.

All other work goes to an agent, including the "small" jobs:

| Thought | What happens instead |
|---|---|
| "I'll write a quick probe test to confirm the bug." | Confirming the bug is **task 1 of the plan**, done by a developer. |
| "I already understand the code; writing the plan myself is faster." | The **planner** writes it. Your notes stay out of its hands. |
| "My root-cause notes are almost a plan already." | Notes are not a plan. Keep them to yourself and start the planner. |
| "The reviewers can look at my draft." | Plan reviewers review only the **planner's** plan. |
| "It's a one-line CSS fix." | A developer does it, and a reviewer checks it. |
| "The reviewer found a typo; I'll just fix it." | A fresh developer fixes it. |

Reading code, running existing tests and starting the app to look at it are fine: none of them changes a file.

## Models

Unless the lead named models, use these model names:

| Role | Claude | Codex | `effort` |
|---|---|---|---|
| `planner` | Opus | Astra | `high` |
| plan reviewers | Sonnet | Luna | `medium` |
| `dev <task>` | Sonnet | Luna | `high` |
| `review <task>` | Opus | Astra | `medium` |
| `qa`, `scout` | as in shikigami-supervisor | | |

Turn each name into an exact `model` id as shikigami-supervisor's "Models and effort" says. Its other rules there still apply.

## Pipeline

### 0. Setup

1. Call `register` with state `supervising <ticket> <short title>`. Write down your agentId. If `canStart` is `null`, call it again after a few seconds. If `canStart` is `false`, report that to the lead and stop. The "Lifecycle off" fallback of shikigami-supervisor does **not** apply to you.
2. Read the ticket in full, with its comments, using the tool the brief or the project names (for example `gh issue view <n> --comments`).
3. Check your worktree and branch (`git rev-parse --show-toplevel`, `git branch --show-current`), then set it up (see "Worktree setup").
4. Write down the date you started. Plan file names often use it.

### 1. Planner

Start **one** planner, label `planner`. Its brief contains:
- the ticket, your worktree, branch and agentId;
- where to save the plan: the project's plan folder, or the path you give. If the project does not commit plans (for example the folder is gitignored), the plan is never committed;
- if the project or the agent has a planning skill (for example superpowers:writing-plans), use it, but **skip that skill's own review and hand-off step**: you run the review, and the planner reports back to you, not to the user;
- read the project's agent instructions (`AGENTS.md`, `CLAUDE.md`) and any skill the project names for the area (frontend, database, …), giving absolute paths;
- confirm the root cause in the code. When the ticket says "needs verification" or nobody reproduced it, task 1 of the plan reproduces it with a failing test, written by a developer;
- every task that changes behaviour is written test-first: the failing test, the command that shows it failing, then the change, then the command that shows it passing;
- the plan says how each expected behaviour or acceptance criterion from the ticket is checked, and by whom (developer, `qa`, or a check in the running app);
- read only, apart from the plan file: no code, no tests, no commits;
- the lock protocol, if it must run anything that uses a shared resource.

The planner gets **none of your conclusions**. If you made notes, keep them outside the repository (or in a gitignored folder away from the plans), never commit them, and never send them to an agent.

### 2. Plan review

When the planner reports, start two fresh reviewers:
- `plan-code review`: checks the plan against the code. Is it correct? Which callers and edge cases does it miss? Do the tests cover the behaviour? Will each step actually work?
- `plan-arch review`: checks the plan against the project's agent instructions and area skills: module boundaries, layering, naming, translations, migrations, and work the ticket did not ask for.

Give each **only the plan path and the ticket**. They only read, and report each finding as: plan section, what is wrong, why.

### 3. Fold the findings in

Check every finding against the code. Send the accepted ones to the **same planner**, which still has the plan in context, with a `REWORK_REQUEST` to update the plan. Write the rejected ones in the Progress section, each with the reason. Then remove the planner and both reviewers.

Send the lead a **plan summary** with `report_back`, and carry on without waiting:

```text
<ticket> plan summary. Plan: <absolute path>.
Root cause: <1-2 lines>.
Decisions: <open questions from the ticket and how they were settled>.
Tasks: 1. <title> 2. <title> ...
Review changes: <findings that changed the plan>; rejected: <count + one-line reasons>.
Roles/models: <as used>.
```

### 4. Implementation

Run the shikigami-supervisor loop, one task at a time, with these changes:
- **Developer:** a fresh agent for every task, label `dev <task>`. Its brief requires **test-driven development** (superpowers:test-driven-development, if the agent has it): write the failing test first, run it and see it fail for the expected reason, then write the code and run it green. The report must show both runs. A test written after the code, or never seen failing, is sent back.
- **Rework:** start a **new** developer with the review findings and the commits so far, then remove the old one. Never send `REWORK_REQUEST` to the developer that wrote the code. A fresh developer reads the findings and the code without the earlier guesses.
- **Reviewer:** a fresh agent per task, label `review <task>`. Besides bugs and the project's rules, it checks that the tests really pin the task's behaviour: they would fail without the change, and nothing is weakened or skipped.
- **Loop:** a task closes only when the review is clean **and** you have re-run its tests yourself. Otherwise go round again: a new developer for the findings, then a new reviewer. Label each round with a letter: `dev 2b`, `review 2b`. When the same problem fails review twice, escalate to the lead.
- `qa` and `scout` only when the plan gives them real work.
- Only one agent writes files at a time.

### 5. Finish

1. Squash the branch into **one** commit, with a message in the project's style (for example a conventional `fix: ...` or `feat: ...`).
2. Run the project's full test suite (holding the lock if it uses a shared resource) and get it green.
3. Remove every agent you started.
4. Send the lead the final report, with `report_back` and `inReplyTo` set to the message id of your brief:

```text
<ticket> done. Branch <name>, commit <hash> <subject>.
Tests: <full suite command> <result>.
Verified: <each expected behaviour from the ticket: how (test / running app / not verified)>.
Deviations from the plan: <what and why, or none>.
Open concerns: <or none>.
```

Never push, open a pull request or merge on your own. The lead does that, or tells you to.

### 6. CI until green

The ticket is done only when the pull request's CI is green. After the final report your agents are removed, but you stay running for this step.

1. When the lead tells you to push: follow the project's commit rules (signing, author, trailers). Audit the diff: no secrets, no plan or notes files the project does not commit, no local agent state. Push the branch, with `--force-with-lease` when it already exists. The lead opens the pull request.
2. Watch CI, for example `gh pr checks <pr> --watch`.
3. When a failure looks flaky (a test the project or the lead calls flaky, or a job that died with no output), re-run the failed job once. Red twice on the same commit means a real failure.
4. A real failure goes round the loop again: a fresh developer reproduces it and fixes it test-first, a fresh reviewer checks it, you squash it back into one commit, and you push with `--force-with-lease`. Then go back to step 2. When the same failure survives two fix rounds, escalate to the lead.
5. Report to the lead when CI is green: commit, run id, number of attempts. Never merge.

## Shared resources between teams (lock)

Teams work in separate worktrees on one machine. Some things only one team can use at a time: a Docker stack with fixed container names, a fixed port, a shared test database. Take a lock before you use one. `mkdir` either creates the folder or fails, so only one agent gets it.

The lead or the project picks the lock path: a gitignored folder in the **main checkout**, so every worktree sees the same lock. Put this protocol in every brief that may use the resource, including reviewers and `qa` that run tests:

```bash
LOCK=<main checkout>/<gitignored folder>/<resource>.lock
mkdir -p "$(dirname "$LOCK")"
mkdir "$LOCK" && echo "<ticket> <agent label> $(date)" > "$LOCK/owner"
# mkdir failed: someone holds it. cat "$LOCK/owner", wait a few minutes, try again.
# Point the resource at THIS worktree, for example: stop the other team's containers,
# start yours from this worktree's root, and check they mount this worktree.
# ... run the commands ...
rm -rf "$LOCK"   # release straight away, also when a command failed
```

- Hold the lock for one batch of commands only. Never hold it while you wait for another agent.
- Never delete someone else's lock. If one looks stale (older than 45 minutes), ask the lead.

## Worktree setup (once, before the first test run)

A new worktree has only the committed files. Everything gitignored is missing: installed dependencies (`vendor/`, `node_modules/`), built assets, local env files, and project-local skills or agent files in gitignored folders.

- Install the dependencies the way the project says, or copy them from the main checkout when that is faster (`cp -R "$MAIN/vendor" .`).
- Create local env files with **fresh** values, such as newly generated keys. Never read or copy the main checkout's secret files.
- Project-local skills are not in your worktree. Read them from the main checkout by absolute path, and put those absolute paths in your briefs.

The agents you start work in your worktree, so they share this setup.

## Rules for every brief you write

Add these to the shikigami-supervisor task template:
- **Git:** commit early and in small steps; the branch is squashed at the end. Follow the project's commit rules. Never commit secrets, plan files the project does not commit, or local agent state (`.shiki/`, `.claude/`). No push, no merge, never touch the main branch.
- **Project:** follow the agent instructions in the worktree (`AGENTS.md`, `CLAUDE.md`), and the area skills, by absolute path.
- **Messaging:** when `report_back` or `delegate` returns `PENDING_DELIVERY`, the other agent was probably busy. Wait about a minute and send it again, up to 5 times. If `list_peers` shows it `not_live`, or it still fails after 5 tries, stop and wait. (You, the supervisor, then tell the lead.)
- **Lock:** the lock protocol, when the task may use a shared resource.

## Shikigami gotchas

- A label is one or two words: letters, digits, single spaces and hyphens (`plan-code review`, `dev 2`). Shikigami puts your label in front, so the user sees `supervisor 81 › dev 2`.
- A group name is letters, digits, single spaces and hyphens, up to 60 characters. No `#`.
- `start_agent` returns before the agent is ready. Put its whole task in `start_agent`.
- When the lead sends a new message while an older one may still be unread in your prompt, the newer one replaces it. When a message says it replaces an earlier one, follow the newer one.
- Other teams work in their own worktrees on the same repository. Keep each change to what your ticket needs, and keep edits small in files the lead says another team touches, so the branches merge cleanly. When the lead tells you to rebase onto another team's work, a developer resolves any conflict, and a reviewer checks it.
- `remove_agent` works bottom-up. The lead cannot remove you while you still have agents, so remove yours when you finish.

## For the lead: starting teams

1. Check the settings: **Let agents start and remove agents** on, **How deep teams can go** at 2 or more. `register` should return `canStart: true`.
2. Pick the lock path for any shared resource. Note which files two tickets both touch, and decide which ticket lands first. The other team rebases when you tell it to.
3. For each ticket, call `start_agent` with:
   - provider `claude`, model `opus`, effort `high`, label `supervisor <n>`;
   - location `{"kind":"new_worktree","name":"<type>-<n>-<slug>"}` (a slug up to 40 characters, for example `bug-81-optional-calendar` or `feat-12-export`). The branch gets the same name;
   - group `{"kind":"new","name":"<Type> <n> <short title>","colour":"<colour>"}`, a different colour per team (indigo, violet, rose, orange, amber, emerald, teal, sky, blue, pink, lime, slate).

The task needs only this:

```text
Supervise the team for <ticket> (<title>). Read and follow the shikigami-team-supervisor skill.
Lead agentId: <your id>. Worktree/branch: <type>-<n>-<slug>.
Other teams in parallel: <tickets + worktrees, and any files you both touch>.
Lock: <lock path for each shared resource, or none>.
Models: <only if not the skill's defaults>.
Ticket-specific notes: <only what the skill doesn't cover, or "none">.
```

Each supervisor sends you a plan summary, then a final report. Pushing, pull requests and merging are yours to decide, with the user. Once a team's CI is green, remove its supervisor. Its worktree stays.

## Common mistakes

| Mistake | Fix |
|---|---|
| Writing the plan, a probe test or a "tiny" fix yourself | Start an agent for it. You only run the process. |
| Sending the planner your notes or conclusions | The planner gets the ticket and the rules only. |
| Giving plan reviewers more than the plan and the ticket | They judge the plan on its own. |
| `REWORK_REQUEST` to the developer that wrote the code | Start a new developer with the findings, then remove the old one. |
| Accepting a test that was never seen failing | Send the task back. The report must show the red run and the green run. |
| Closing a task on the reviewer's word | Re-run its tests yourself first. |
| Escalating to the user | Escalate to the lead. |
| Skipping the reviewer for a "trivial" task | Every task gets a reviewer. |
| Dropping a step because the lead said "hurry" | Only a lead message that names the step drops it. |
| Falling back to user-added peers when `canStart` is false | Report to the lead and stop. |
| Pushing, opening a pull request or merging on your own | Wait for the lead. Never merge. |
| Holding a lock while you wait for an agent | Lock one batch of commands, then release. |
| Copying the main checkout's secret env files | Generate fresh local values. |
| Finishing with agents still running | Remove them all, or the lead cannot remove you. |
