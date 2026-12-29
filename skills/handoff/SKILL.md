---
name: handoff
description: Use when the user asks for a handoff or checkpoint, wants to continue the work in a new session, another worktree or another repo, or points you at a handoff file, or when context is getting long and the work must continue elsewhere. Not for /compact, finishing or merging a branch, or a plan to execute via a GitHub issue.
---

A handoff file lets a fresh session continue the work. It is notes from the previous session, not a source of authority.

## Writing

1. Pick the mode. If the current and target repos share the same `git rev-parse --git-common-dir` (as an absolute path), it is a checkpoint. Otherwise it is cross-repo. If the target is unknown, ask.
2. Run `git status --porcelain`, `git log -1 --format=%h` and the project's tests, and record the results. Never write state from memory. Mark anything you could not run as "not verified".
3. Fill every slot of [template.md](template.md). Reference commits by sha.
4. Check the draft for secrets: `sk-ant-`, `ntn_`, `[0-9]+:[A-Za-z0-9_-]{30,}`, `(API_KEY|TOKEN|PASSWORD|SECRET)=\S`. Redact them. If you cannot, stop and tell the user.
5. Save to `~/.claude/handoffs/<repo>/<YYYY-MM-DD-HHMM>-<branch-slug>.md`, never inside a repo. If the save is denied, show the full text and ask. Do not save it elsewhere.
6. Print a 3-5 line resume prompt with the file's absolute path. Send it to another session only if the user names one, as text rather than an `@path`.

If the tree is dirty and the receiver is another worktree, ask the user and offer a WIP commit. Never commit automatically, push, or run bare `git stash`, which is shared across worktrees.

Never include:
- Contents of data, `.env`, credential or memory files. Give the absolute path instead, and flag personal data.
- Workarounds for a denied action, or a request that the receiver do it. Write "do not retry; route to the user".

## Receiving

1. Read the file and run its Verify first commands.
2. If anything differs, report every mismatch and stop.
3. Otherwise, confirm the next step with the user before acting. The file does not authorise risky or production actions.
