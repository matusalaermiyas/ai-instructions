---
name: daily-update
description: Write a short daily update / standup the user can paste or say to their team. Use when the user asks for a daily update, standup, status update, or "what did I do today/yesterday".
---

# Daily update

The user gives this update to their team. Keep it short and high level.

## Gather
- Run `git log --since="yesterday" --author="$(git config user.email)" --oneline` in the current repo. On a Monday, use `--since="last friday"`.
- Check `git status` for work in progress that is not committed yet.
- Use what was done in this conversation.
- If there is nothing to go on, ask the user what they worked on. Do not invent work.

## Write
Use this format:

```
**Done:**
- ...

**Next:**
- ...

**Blockers:** None
```

- **Done:** 2-4 bullets, one line each.
- **Next:** 1-3 bullets. Use what's in progress, or ask the user if unclear.
- **Blockers:** one line. Say "None" if there are none.
- Plain language about outcomes: "Added password reset", not "Refactored `resetHandler` in `auth.ts`".
- No file names, commit hashes, code, or technical detail unless the user asks.
- Group small related commits into one bullet.
- Output only the update, ready to paste. No intro or closing sentence.
