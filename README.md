# claude-skills

A curated collection of Claude Code skills for use with the `/skill-name` command.

## Skills

### commit-message

Craft Git commit messages following [Chris Beams](https://chris.beams.io/git-commit)' seven rules — imperative subject, 50-char limit, body explains why not how. Includes JIRA ID detection from branch names.

**Install:**

```bash
npx skills add https://github.com/durimkryeziu/claude-skills/tree/main/skills/commit-message
```

**Use:** `/commit-message` or `/commit-message PROJ-123`
