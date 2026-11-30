# jimpy

Agent skills for writing the smallest code that fully does the job, in the
right place.

| Skill | Use it for |
|---|---|
| `jimpy` | Building or refactoring code with the least code surface. |
| `jimpy-audit` | Auditing a repo, directory, commit, or diff for what to delete, merge, split, or move. |

Each skill is a plain `SKILL.md`, so any agent that reads skills can use it.

## Install

Clone the repo and copy the skills into your agent's skills directory.

```bash
git clone https://github.com/zipadoodlez/jimpy
cp -r jimpy/skills/* ~/.claude/skills/
```

| Agent | Skills directory |
|---|---|
| maki | `~/.config/maki/skills/` |
| Claude Code | `~/.claude/skills/` |
| OpenCode | `~/.config/opencode/skills/` |

## Use

Ask for it by name ("jimpy this", "jimpy-audit this commit", "jimpy-audit the
repo"), or let the agent pick it from the skill description.
