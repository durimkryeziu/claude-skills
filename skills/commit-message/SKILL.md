---
name: commit-message
description: Craft Git commit messages following Chris Beams' seven rules — imperative subject, 50-char limit, body explains why not how. Includes JIRA ID detection from branch names.
---

# Claude Code Skill: Craft Git Commit Messages (Chris Beams style)

Source: *How to Write a Git Commit Message* by Chris Beams (`https://cbea.ms/git-commit/`).  
Goal: produce consistent, high-signal commit messages that preserve context (“why”) and make `git log`, `shortlog`, `blame`, `revert`, `rebase`, etc. more effective.

---

## Core principles (what the post is really optimizing for)

1. **A diff tells you what changed; a commit message tells you why.** The long-term value is re-establishing context quickly.
2. **Consistency beats creativity.** A team convention removes guesswork and yields a readable, usable history.
3. **Three dimensions to standardize**:
   - **Style**: markup, wrap margin, grammar, capitalization, punctuation.
   - **Content**: what belongs in the body (and what doesn’t).
   - **Metadata**: how issue IDs, PR numbers, references are recorded.

---

## The 7 rules (non-negotiable)

1. **Separate subject from body with a blank line**
2. **Limit the subject line to 50 characters** (treat **72** as a hard cap)
3. **Capitalize the subject line**
4. **Do not end the subject line with a period**
5. **Use the imperative mood in the subject line**
6. **Wrap the body at 72 characters**
7. **Use the body to explain what and why vs. how**

### Canonical template

```text
<Imperative, capitalized subject, <=50 chars, no trailing period>

<Body: what changed and why; wrap at 72; paragraphs separated by blank lines>

<Optional bullets; wrap at 72>

Resolves: #123
See also: #456, #789
```

---

## Claude Code workflow (step-by-step)

### 0) Preconditions and safety checks

Run:

- `git status --porcelain`
- `git branch --show-current`
- `git diff --staged --stat`
- `git diff --staged`
- `git log --oneline -10`

Rules:
- If nothing is staged, **do not guess**. Either stage the intended files (if clear) or ask the user which changes to stage.
- If the diff contains secrets (keys/tokens), stop and alert the user before committing.

### 1) Derive the “why” and “what” from the staged diff

From `git diff --staged`, extract:

- **What changed**: the smallest accurate description of the outcome (not the implementation steps).
- **Why changed**: motivation, bug, requirement, operational concern, or constraint.
- **Before vs after**: how the system behaved before; how it behaves now.
- **Side effects / risks**: migrations, compatibility impacts, data shape changes, performance concerns.

If summarizing is difficult, suggest splitting into atomic commits.

### 2) Draft the subject line (do this first)

**Hard requirements**
- Imperative mood; **starts with a verb** (“Add”, “Fix”, “Remove”, “Refactor”, “Update”, “Prevent”, “Document”, “Revert”, etc.).
- Capitalized first letter.
- No trailing period.
- Prefer **<= 50 chars** (<= 72 absolute).

**Imperative test**
Your subject must complete:

> “If applied, this commit will … <subject>”

Examples that pass:
- “Refactor subsystem X for readability”
- “Update getting started documentation”
- “Remove deprecated methods”

Examples to avoid:
- “Fixed bug …”
- “Changing behavior …”
- “More fixes …”
- “Sweet new API methods …”

### 3) Decide whether the body is needed

A **one-line** commit is acceptable when the change is trivial and obvious from the diff (e.g., typo fixes).

Use a **body** when:
- The change is non-trivial.
- The reason is not obvious from the diff.
- There are behavioral changes, tradeoffs, or side effects.
- You want to document constraints, intent, or future follow-ups.

### 4) Write the body (what + why, not how)

**Rules**
- Wrap all body lines at **72 characters** (manual wrap).
- Use full sentences where helpful.
- Prefer paragraphs separated by blank lines.
- Bullets are allowed; keep them readable and wrapped.

**Body content checklist**
- Problem statement / motivation.
- Why the previous behavior was insufficient.
- What is different now (from a user/system perspective).
- Any important side effects or non-obvious consequences.
- Any relevant follow-up notes (if needed).

**Avoid**
- Step-by-step “how” (the diff already shows that).
- Overly detailed implementation commentary better suited for code comments.

### 5) Append metadata (optional, but consistent)

Place references **at the bottom** of the message, e.g.:

```text
Resolves: #123
See also: #456, #789
```

If your organization uses JIRA keys, use the project convention, but keep the same “metadata at bottom” concept unless your team explicitly wants the key in the subject.

### 5b) Resolve JIRA ID

Determine the JIRA ID using this priority:

1. If the skill was invoked with arguments (`$ARGUMENTS`), use that as the JIRA ID.
2. Otherwise, inspect the current branch name for a JIRA-style pattern (e.g., `PROJ-123`, `ABC-42`). Extract the first match.
3. If neither yields a JIRA ID, do NOT include a `Resolves:` line.

When a JIRA ID is found, append it at the very end of the commit message, separated by a blank line:

```
Subject line here

Body text here, if needed.

Resolves: PROJ-123
```

### 6) Validate before committing

Perform these validations on the drafted message:

- Subject length <= 50 (<= 72 max).
- Subject is imperative and passes the “If applied…” test.
- Subject capitalized; no trailing period.
- Blank line between subject and body (if body exists).
- Body wrapped at 72.
- Body explains what/why; avoids how.

### 7) Write to file (always)

Always write the proposed commit message to `/tmp/commit-message.txt`, then copy it to the clipboard:

```bash
cat > /tmp/commit-message.txt << 'EOF'
Fix parser handling of nested objects

Previous behavior incorrectly evaluated nested
object literals in conditional expressions.
EOF
pbcopy < /tmp/commit-message.txt
```

### 8) Execute the commit (Claude Code-friendly)

Only proceed with `git commit -F` after user approval:

```bash
git commit -F /tmp/commit-message.txt
```

If and only if the commit is a **single subject line**, `git commit -m "<subject>"` is acceptable; otherwise, avoid `-m` for multi-paragraph messages.

---

## Output contract (what Claude Code should produce)

When invoked, Claude Code should output:

1. **Write to `/tmp/commit-message.txt`** with the proposed commit message.
2. **Copy to clipboard** using `pbcopy < /tmp/commit-message.txt`.
3. **Display**:
   - The full commit message
   - The subject line character count
   - The file path: `/tmp/commit-message.txt`
   - Confirmation that it was copied to clipboard
   - The commit command: `git commit -F /tmp/commit-message.txt`

---

## Quick heuristics (high-value reminders)

- If you can’t write a clear subject under 50 chars, the commit may not be atomic.
- “Why” is usually missing from diffs; prioritize capturing it now.
- Treat commit messages as durable documentation: future-you is a stakeholder.
