# Biddle plugins

Biddle's Claude Code plugin has your agent record each piece of work you ask for on a list in Biddle, with where it stands in GitHub. The list is private: your teammates see only the items you share.

| | |
|---|---|
| What you install | The `biddle` plugin for Claude Code, version 0.4.0, MIT license |
| What it adds | Biddle's MCP server (`https://api.askbiddle.ai/mcp`), the `biddle-work-tracking` skill, the `/biddle:setup` command, and a hook (`bin/biddle-sync`, `bin/biddle-window`, `bin/biddle-wait`) |
| Who sees the list | Only you. An item you share is seen by the members of your Biddle workspace |
| When an item is done | When GitHub shows it merged into the default branch, or when you mark it done yourself. An agent saying it finished shows as the agent's claim, never as done |
| What the hook sends | For each local branch with commits not in the default branch: its name, head sha, whether it was pushed, ahead and behind counts, last commit date and whether it is checked out, plus the facts under [What the hook sends](#what-the-hook-sends) |
| When it sends | At the end of each turn, before compaction and when a session ends. The hooks at session start, on each prompt and around each shell command send nothing. While your agent waits for a teammate's answer, the hook asks Biddle once a minute whether it has come, sending only the item's number, and wakes the session when it has. Turn it off with `BIDDLE_WAKE=off`. |
| What it never sends | The transcript, file contents, diffs, commit messages or paths |
| Where it sends | `https://api.askbiddle.ai` |
| Which repositories | The repositories in your workspace's GitHub installation, while **Track my coding work** is on in your Biddle settings; from any other, nothing is sent, not even its name. Before a report, the hook asks Biddle whether that is on and which repositories it may report, without naming the one you are in; when Biddle cannot be reached, nothing is sent. The hook uses the answer for 15 minutes, so it asks again about every 15 minutes while you work |
| What it keeps on your computer | In `~/.config/biddle/`: the token (`credentials`, mode 0600), a random salt, Biddle's last answer and small state files, and session files under `sessions/`, deleted a week after a session's last write |
| What you need | Node 18 or later; a Biddle workspace (Biddle installed in your team's Slack, a seat, and agent access on); a personal access token with **Action items**, saved by `biddle-sync --login` |
| Price | Biddle plans start at $50 per workspace per month ([pricing](https://askbiddle.ai/pricing)). Sign-up is through a waitlist during the closed beta |
| Turning it off | `BIDDLE_GATE=off` stops what the hook puts into the agent's context; the hook still reports branches. Deleting `~/.config/biddle/credentials` stops the reports; `claude plugin uninstall biddle@askbiddle` removes the plugin |

## Install in Claude Code

```sh
claude plugin marketplace add Liouville-Labs/claude-plugins
claude plugin install biddle@askbiddle
```

Then run `/biddle:setup` in Claude Code. It checks the hook and gives you the `biddle-sync --login` command to run in your own terminal. Sign in to Biddle's MCP server from `/mcp`. Update with `claude plugin update biddle@askbiddle`.

## How the plugin works in Claude Code

The plugin bundles:

- Biddle's MCP server (`https://api.askbiddle.ai/mcp`); sign in from `/mcp`.
- The `biddle-work-tracking` skill: when your agent records a piece of work, and the rule that finished is not done.
- A hook (`bin/biddle-sync`) on `Stop`, `PreCompact` and `SessionEnd` that reports your branches with commits not in the default branch, and from 0.2.0 holds your agent to your board: on `SessionStart` and `UserPromptSubmit` it shows the agent your open items and the rule (local reads only, nothing sent), before and after each `Bash` call (and `EnterWorktree`, subagents' calls included; `PreToolUse`, `PostToolUse`, `PostToolUseFailure`) `bin/biddle-window` (plain sh) reads the branch heads of the repository the call's working directory is in (any worktree of it) and keeps, locally in `sessions/`, the call's start and end and the branches that moved or appeared with a commit the call made (one no earlier head or remote-tracking branch has, committed during the call, by the identity git commits with in that worktree (`git var GIT_COMMITTER_IDENT`) when one is set; fetched commits do not count); `sessions/` also holds the branches already asked about (asked), those found already held by an item at their head sha (seen), and a running call's short-lived file with the branch and remote-tracking head shas, a session's files deleted a week after its most recent write, also with the gate off; at `Stop`, only when there are such branches and the last answer allows adding, it syncs in the foreground and, for those Biddle names as holding work no item holds, asks the agent once per branch to record the ones that are its work and leave the rest (a branch whose reflog dates the move to a moment another session's call was also running is marked as possibly another session's). Every other `Stop` reports in a detached child as 0.1.0 did. `BIDDLE_GATE=off` turns the gate off. Known limits: a commit made by a command still running in the background after its tool call returned is not seen; a branch another process moved during a call is listed too, and the text asks rather than asserts; times are whole seconds; a commit under another identity (one set only inside the command is invisible to the hook), or one that keeps an old or future committer date (`--committer-date-is-author-date`, a hand-set `GIT_COMMITTER_DATE`), is not seen.
- Waking a session has two limits. An item has one wait: when two sessions wait on the same item and one of them starts a new wait before the other's next check, the other may not be woken for an answer the first has read. And when one session is open in two terminals, closing one stops the check in the other until its next turn ends.

## Codex and Cursor

```sh
npx @askbiddle/agent-setup codex
npx @askbiddle/agent-setup cursor
```

## What the hook sends

For a repository in your workspace's GitHub installation: the repository name, the default branch, and for each local branch with commits not in it, the branch name, head sha, whether it was pushed, ahead and behind counts, the last commit date, and whether it is checked out. From 0.3.0 also: which of those branches contain which (one branch's latest commit is part of another's history; `contained_in`), whether a branch's changes are already in the default branch, only locally or also on GitHub (`in_default`), whether it is checked out in a worktree under `.claude/worktrees/` (`agent_worktree`), whether every such branch is listed (`complete`), how many commits the local default branch has that `origin`'s lacks (`default_ahead`), and an opaque key for this clone (`clone_key`: a hash of the clone's git directory with a random salt kept in `~/.config/biddle/salt`, mode 0600; neither the path nor the salt is sent). Never the transcript, file contents, diffs, commit messages or paths. `biddle-sync --print` shows what it would send from a repository, with a count per fact, and sends nothing. The hook needs Node 18 or later and a personal access token with **Action items** (Biddle Settings > Agent access), saved by `biddle-sync --login` to `~/.config/biddle/credentials` (mode 0600).

[Privacy](https://askbiddle.ai/privacy) · [Terms](https://askbiddle.ai/terms)
