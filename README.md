# claude-skills

A curated collection of Claude Code skills for use with the `/skill-name` command.

## Skills

### commit-message

Craft Git commit messages following Chris Beams' seven rules — imperative subject, 50-char limit, body explains why not how. Includes JIRA ID detection from branch names.

**Install (Claude Code):**

```bash
mkdir -p ~/.claude/skills/commit-message && \
  curl -fsSL https://raw.githubusercontent.com/durimkryeziu/claude-skills/main/skills/commit-message/SKILL.md \
  -o ~/.claude/skills/commit-message/SKILL.md
```

**Install (any AI agent via [skills.sh](https://skills.sh)):**

```bash
npx skills add https://github.com/durimkryeziu/claude-skills/tree/main/skills/commit-message
```

**Use:** `/commit-message` or `/commit-message PROJ-123`
