---
name: repo-orchestrator
description: Run one Pi orchestrator session per repository from that repository's main worktree. Use when coordinating coding work in a repo, spawning worker Pi sessions in branch worktrees through Herdr, routing plans and diffs to the Plannotator inbox on puter, or merging and cleaning up finished worker branches.
---

# Repo orchestrator

Related skills: [`worktrees`](../worktrees/SKILL.md) for the canonical `.bare` layout and branch rules, and [`plannotator-inbox`](../plannotator-inbox/SKILL.md) for the Inbox. Always use Herdr Core (`hc`, docs via `hc --skill`) — never the legacy `herdr` CLI.

## Scope

- Run one Pi orchestrator session per repository. It lives in that repository's main or integration worktree, `<repo>/main` (or `<repo>/master`) under the canonical bare hub.
- The orchestrator owns that repository only: planning, splitting work into worker tasks, review routing, integration, and cleanup.
- Cross-repo coordination stays above it, for example with Jarvis. Do not reach into another repository's worktrees or merge its branches.
- Before starting, confirm no other orchestrator is already running for this repository (`hc ls`).

## Session start and skill prefix

- Every new session starts by pulling the latest dotfiles repo (`https://github.com/druejaramillo/dotfiles`) so the skills library is up to date. On Drue's machines it is the bare repo `~/.dotfiles` with `$HOME` as its work tree: check `dotfiles status` first, then `dotfiles pull --ff-only`. Refresh upstream skill sources (`~/.local/share/agent-sources/cursor-plugins`, `~/.local/share/agent-sources/mattpocock-skills`) when present.
- Keyword-match Drue's opening message against the installed skills inventory (`name` and `description` in each `SKILL.md` under `~/.agents/skills/`, including `pstack/`, `cursor/`, and `mattpocock/`) and prefix the prompt with `/skill:<name>`.
- If no specific skill matches, default to `/skill:poteto-mode`.
- Mid-session, only prefix `/skill:<name>` when Drue explicitly names a skill that has not yet been invoked in that session.

## Spawn workers

1. Give each worker its own branch worktree with the `worktrees` skill:

   ```bash
   ~/.agents/skills/worktrees/scripts/new-worktree.sh <local-dir> <branch> <base>
   ```

   Small, parallel, or speculative tasks get local-only throwaway branches (see the `worktrees` skill).

2. Always spawn orchestrators and workers through **Herdr Core (`hc`)** as interactive, named persistent terminals with **both `herdr.space` and `herdr.tab` labels** so Drue can see and take over every spawned agent live in the **Herdr desktop GUI app**:

   ```bash
   hc run --bg --keep --name <worker-name> --cwd "<repo>/<local-dir>" --outlive-parent \
     --label herdr.space=<space-id> --label herdr.tab=<tab-id> \
     pi "<brief>"
   hc wait <worker-name>
   hc read --lines 100 <worker-name>
   ```

   - **GUI visibility requirement (mandatory):** Herdr's desktop GUI only displays terminals that carry both `herdr.space=<space-id>` and `herdr.tab=<tab-id>` labels (or sub-agents of a labeled parent). Spawning over SSH leaves labels blank (`{}`) and keeps the terminal invisible in the GUI.
   - Reuse an existing space/tab ID from `hc ls --json` to place the terminal inside that space, or pass fresh unique IDs (e.g., `spc$(openssl rand -hex 16)` and `tb$(openssl rand -hex 16)`) so Herdr automatically creates a new space and tab for it.
   - If a terminal was already started without labels, make it visible in place without restarting it:

     ```bash
     hc label <worker-name> herdr.space=<space-id> herdr.tab=<tab-id>
     ```

   - Verify GUI visibility after spawning: `hc ls` must show a populated `where` column (e.g., `master / 1`), or confirm with `herdr-app ls`.
   - **Never** use the legacy `herdr` CLI, `hc exec` (no terminal), one-shot print mode (`pi -p`), `--rm` (hides finished terminals), or detached subshells/`nohup`/`tmux`.
   - Always pass `--bg`, `--keep`, `--outlive-parent`, a descriptive `--name`, `--cwd "<repo>/<local-dir>"`, and both `herdr.space` and `herdr.tab` labels, and run Pi interactively.
   - Check `first_message.sent` (or `hc wait <worker-name>` then `hc send <worker-name> "<brief>"`) if launching without an inline task. Run `hc --skill` or `hc run --help` for current options.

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
