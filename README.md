# AI instructions

Personal skills for AI coding assistants (Claude Code, Cursor) in the Agent Skills format.

## Layout

```
rules/<name>.md                # always-on rules (apply to every task)
skills/<skill-name>/SKILL.md   # one folder per skill (loaded only when relevant)
```

## Rules (always on)

| Rule | Where it's loaded |
|---|---|
| `rules/coding-guidelines.md` | Claude Code: imported from `~/.claude/CLAUDE.md` via `@~/Documents/dev/ai-instructions/rules/coding-guidelines.md`. Cursor: pasted into Settings → Rules → User Rules. |

Each `SKILL.md` starts with frontmatter:

```markdown
---
name: skill-name
description: What it does and when to use it.
---
```

## Install a skill

Each skill folder is linked (Windows junction) into the tools' user skill folders, so edits here apply everywhere:

```powershell
$src = "C:\Users\matusala.ermiyas\Documents\dev\ai-instructions\skills\<skill-name>"
New-Item -ItemType Junction -Path "$HOME\.claude\skills\<skill-name>" -Target $src
New-Item -ItemType Junction -Path "$HOME\.cursor\skills\<skill-name>" -Target $src
```

## Skills

| Skill | Purpose |
|---|---|
| `git-commit` | Commit only when asked, no AI co-author, new branch per feature, never push |
