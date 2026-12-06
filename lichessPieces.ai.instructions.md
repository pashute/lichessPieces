# lichessPieces Development Instructions

## Versioning & Task Tracking

**Version Format:** `{lichess-major-release}.{issue-number}`

Each issue breaks into numbered tasks with optional subtasks: `{task}.{subtask}`

### Task Status Workflow

1. Use checkboxes `- [ ]` for all tasks and subtasks in issues
2. Mark complete: `[v]` or `[skipped]` with reason
3. When all subtasks done, mark parent task `[v]`
4. Commit messages link version to issue/comment using GitHub conventions

### Commit Message Format

```
{version} :: {issue-number}.{issue-name} :: {task-number}.{task-name} :: {subtask-number}.{subtask-name}
```

Example: `3.1 :: 1.dev-setup :: 3.port-feature :: 3.1.preserve-pieces`

### Follow-Up Rounds (in Comments)

- Header: "## Round {N}"
- New checkboxes continue numbering from previous highest task
- Link related earlier tasks by mention (e.g., @{issue-ref})
- Use same format: `{task}.{subtask}`

## Issue Structure

### Title & Scope
- 3–5 words max (7 in rare cases)
- Clear action verb when possible

### Content Sections
1. **Overview/Context** — Problem statement and goals
2. **Tasks** — Numbered `- [ ]` items with indented subtasks
3. **Code Locations** — File path, line number, brief note
   ```
   file: path/to/file.ts line 42: specific detail here
   ```
4. **Notes** — Edge cases, dependencies, testing requirements

## For AI Agents

- Read `AI_POLICY.md` and `CONTRIBUTING.md` before changes
- Explain all code; be able to justify implementation
- Run and test changes locally before committing
- Include AI tool and prompts in commit message if AI-assisted
- Link to issue/task in every commit

## Useful Commands

```bash
# Gitflow: create develop branch from master
git checkout master
git pull origin master
git checkout -b develop

# Gitflow: create feature branch from develop
git checkout develop
git checkout -b feature/takenPieces

# Commit with version and breadcrumb
git commit -m "3.1 :: 1.dev-setup :: 3.port-feature :: 3.1.preserve-pieces

description of what changed"
```
