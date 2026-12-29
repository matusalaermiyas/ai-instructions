# AI instructions

Personal instructions for AI coding assistants (Claude Code, Cursor). Edit them here and the changes apply to both tools.

## Layout

```
rules/<name>.md                # always-on rules, apply to every task
skills/<skill-name>/SKILL.md   # skills, loaded only when a request matches
```

## Rules (always on)

| Rule | Purpose |
|---|---|
| `rules/coding-guidelines.md` | Think before coding, keep it simple, make surgical changes, verify against goals |
| `rules/agent-usage.md` | Never start agents unless asked; ask before starting any |
| `rules/build-for-real-users.md` | Build every feature for real users: error messages with retry, loading/empty states, validation, no silent failures; ask when unclear |

How rules are loaded:

- **Claude Code:** `~/.claude/CLAUDE.md` imports each rule with a line like
  `@~/Documents/dev/ai-instructions/rules/coding-guidelines.md`
- **Cursor:** paste the rule into Settings → Rules → User Rules. Paste it again after editing it.

## Skills (loaded when relevant)

| Skill | Use it by asking... | What it does |
|---|---|---|
| `git-commit` | "commit this" | Commits only when asked, no AI co-author, new branch for new features (from the latest base branch, asks if unsure), never renames existing branches, never pushes |
| `daily-update` | "give me my daily update" | Short Done / Next / Blockers update from recent git activity |

## Add a new skill

1. Create `skills/<skill-name>/SKILL.md` starting with this frontmatter:

   ```markdown
   ---
   name: skill-name
   description: What it does and when to use it.
   ---
   ```

   The AI decides when to load the skill from the `description`, so say clearly when it applies.

2. Link it into both tools (Windows junctions, so edits here apply everywhere):

   ```powershell
   $src = "C:\Users\matusala.ermiyas\Documents\dev\ai-instructions\skills\<skill-name>"
   New-Item -ItemType Junction -Path "$HOME\.claude\skills\<skill-name>" -Target $src
   New-Item -ItemType Junction -Path "$HOME\.cursor\skills\<skill-name>" -Target $src
   ```

3. Start a new session in Claude Code, or restart Cursor, so it picks up the skill.

4. Add the skill to the table above.
