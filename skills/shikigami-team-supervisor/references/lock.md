# Lock for shared resources

Teams work in separate worktrees on one machine. Some things only one team can use at a time: a Docker stack with fixed container names, a fixed port, a shared test database. Take a lock before you use one. `mkdir` either creates the folder or fails, so only one agent gets it.

The supervisor gives you the lock folder in the brief. It is inside git's shared folder, so every worktree sees the same locks and `git status` never shows them.

## Who takes it

Anyone who runs something that uses the resource: developers, reviewers and `qa` that run tests, and **you** when you re-run tests or start the app. Put this protocol in every brief that may use the resource.

## The protocol

```bash
LOCK=<lock folder from the brief>/<resource>.lock      # for example .../locks/docker.lock
until mkdir "$LOCK" 2>/dev/null; do
  cat "$LOCK/owner"; sleep 60                           # someone holds it: wait, then try again
done
echo "<ticket> <your label> <team supervisor agentId> $(date +%s)" > "$LOCK/owner"
# Point the resource at THIS worktree, for example: stop the other team's containers,
# start yours from this worktree's root, and check they mount this worktree.
# ... run the commands ...
rm -rf "$LOCK"                                          # release straight away, also when a command failed
```

If your tools cannot run a waiting loop, try `mkdir` once. When it fails, do other work and try again later. Never run the commands without the lock.

## Rules

- Hold the lock for one batch of commands only. Never hold it while you wait for another agent.
- Stop another team's containers only while you hold the lock. Never remove their volumes or images, and never prune.
- Never delete someone else's lock. When the number at the end of `owner` is more than 45 minutes old (`$(( $(date +%s) - <number> ))` is above 2700), workers tell their team supervisor, and the team supervisor sends the supervisor `ESCALATION <ticket>: stale lock`.
- A resource that needs a lock and has none yet: use a new name in the same folder, and tell the supervisor.
