# Handoff template

Fill every slot, in order. Write "none" for an empty slot; never drop one.

```markdown
# Handoff: <short title>

- Created: <YYYY-MM-DD HH:MM, timezone>
- Source cwd: <absolute path>
- Repo: <name>   Mode: checkpoint | cross-repo

## 1. Verify first (REQUIRED, receiver runs before anything else)
- Expected branch: <branch>
- Expected HEAD: <sha>
- Expected `git status --porcelain` (one line per dirty or untracked file):
  <paste>
- Compare with: `git branch --show-current`, `git rev-parse --short HEAD`, `git status --porcelain`
- If anything differs: STOP and ask the user. Do not continue the next step.

## 2. Goal
<one or two sentences>

## 3. Verified state
Commands run at handoff time, with result summaries:
- `git status --porcelain`: <summary>
- `git log -1`: <sha, subject>
- `<test command>`: <pass/fail counts>   (or "not verified")

## 4. Decisions (each with its reason)
- <decision>: <why>

## 5. Rules and constraints from this session
- <rule>
- Memory files (do not copy contents): <absolute paths>

## 6. Files outside git
| Absolute path | Purpose | Personal data? |
|---|---|---|
Never include contents of data, .env or credential files.

## 7. Denied or blocked actions
- <action>: denied. Do not retry; route to the user.

## 8. Open questions for the user
- <question>

## 9. Next step (exactly one)
<the single concrete next action>

## Cross-repo only
### Brief
Self-contained: the receiver has none of this repo's context.
### Request
What the receiver is asked to do.
### Report-back
Where (absolute path or channel) and in what form.
```
