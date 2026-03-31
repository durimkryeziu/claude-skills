# claude-skills

A curated collection of Claude Code skills for use with the `/skill-name` command.

## Skills

### commit-message

Craft Git commit messages following Chris Beams' seven rules — imperative subject, 50-char limit, body explains why not how. Includes JIRA ID detection from branch names.

**Install:**

```bash
mkdir -p ~/.claude/skills/commit-message && \
  curl -fsSL https://raw.githubusercontent.com/durimkryeziu/claude-skills/main/skills/commit-message/SKILL.md \
  -o ~/.claude/skills/commit-message/SKILL.md
```

**Use:** `/commit-message` or `/commit-message PROJ-123`
