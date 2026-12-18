---
name: repo-orchestrator
description: Run one Pi orchestrator session per repository from that repository's main worktree. Use when coordinating coding work in a repo, spawning worker Pi sessions in branch worktrees through Herdr, routing plans and diffs to the Plannotator inbox on puter, or merging and cleaning up finished worker branches.
---

# Repo orchestrator

Related skills: [`worktrees`](../worktrees/SKILL.md) for the canonical `.bare` layout and branch rules, [`herdr`](../herdr/SKILL.md) for panes and agents, and [`plannotator-inbox`](../plannotator-inbox/SKILL.md) for the Inbox.

## Scope

- Run one Pi orchestrator session per repository. It lives in that repository's main or integration worktree, `<repo>/main` (or `<repo>/master`) under the canonical bare hub.
- The orchestrator owns that repository only: planning, splitting work into worker tasks, review routing, integration, and cleanup.
- Cross-repo coordination stays above it, for example with Jarvis. Do not reach into another repository's worktrees or merge its branches.
- Before starting, confirm no other orchestrator is already running for this repository (`herdr agent list` or `hc ls`).

## Spawn workers

1. Give each worker its own branch worktree with the `worktrees` skill:

   ```bash
   ~/.agents/skills/worktrees/scripts/new-worktree.sh <local-dir> <branch> <base>
   ```

   Small, parallel, or speculative tasks get local-only throwaway branches (see the `worktrees` skill).

2. Start the worker in a Herdr terminal whose working directory is that worktree. Inside a Herdr pane (`HERDR_ENV=1`), follow the `herdr` skill:

   ```bash
   herdr pane split --current --direction right --cwd "<repo>/<local-dir>" --no-focus
   herdr agent start <worker-name> --kind pi --pane <returned-pane-id>
   herdr agent prompt <worker-name> "<brief>" --wait --timeout 600000
   ```

   Otherwise use Herdr Core:

   ```bash
   hc run --bg --name <worker-name> --cwd "<repo>/<local-dir>" pi
   hc send <worker-name> "<brief>"
   hc wait <worker-name>
   hc read <worker-name>
   ```

   Run `hc run --help` or `herdr agent` for current options.

3. Workers run on Drue's Codex GPT subscription: Pi's `openai-codex` provider with its default Codex model. Do not switch workers to another provider.
4. Give each worker a focused brief: goal, its worktree path and branch, files in scope, acceptance checks, and what to report. Include no credentials.
5. A worker works only inside its assigned worktree and branch, commits locally there, and reports back when ready: what changed, commits, and check results. A worker never pushes, never merges, and never edits another worker's worktree.

## Review routing

- Send architectural plans and code diffs to the Plannotator inbox on `puter`, Drue's always-on machine, for inline visual review. Sending starts a stopped Inbox itself; do not change Tailscale serve settings to reach it.
- Keep quick yes/no decisions, triage, status, and alerts in chat or with Jarvis.
- When something lands in the Inbox, send a one-line ping with its link in chat so Jarvis stays the single alert surface.
- Wait for Drue's review outcome before merging a plan or diff that was sent for review.

## Single-merger rule

- Workers never merge into remote-tracked branches.
- The repo orchestrator is the sole merger. For each finished throwaway branch, from the target worktree:

  ```bash
  git -C <repo>/<target> status --short --branch
  git -C <repo>/<target> merge --squash <branch>   # or: git -C <repo>/<target> rebase <branch> / cherry-pick
  ```

- Run the repository's verification and tests once on the integrated result, then commit.
- Clean up the throwaway worktree and local branch only after its commits are integrated:

  ```bash
  git -C <repo> worktree remove <local-dir>
  git -C <repo> branch -d <branch>
  ```

- Pushing the remote-tracked branch, opening PRs, and merging to `main` still follow Drue's approval and the repository's normal flow.

## Remote graduation

Follow the graduation criteria in the `worktrees` skill to decide whether a branch stays local-only or is pushed and remote-tracked.
