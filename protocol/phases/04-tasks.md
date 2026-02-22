# Phase 4 — Tasks

**Goal:** List of actionable tasks that the Developer Agent can execute.
**Output:** `.prism/spec/tasks.md`

---

## Input

Read `plan.md` and `constitution.md` (especially the Definition of Done) before generating tasks.

## Rules for Creating Tasks

### Size

- Each task must be completable in maximum 1 day of work.
- If something is larger, split it into independent subtasks.

### Acceptance Criteria

- Minimum 2, maximum 5 per task.
- Each criterion must be answerable with Yes or No.
- If it can't be answered binary, rewrite it.
- Good: "The endpoint returns a 404 when the resource is not found"
- Bad: "Error handling is robust" (not binary)

### Dependencies

- Must be acyclic (no circular dependencies).
- If A depends on B and B depends on A, the tasks need to be split differently.
- Use `—` (em dash) when a task has no dependencies.

### Numbering

- Global sequential: TASK-001, TASK-002, TASK-003...
- Do not restart numbering per phase.
- IDs are always 3 digits with zero-padding: 001, 002... 099, 100.

### Complexity

- **S (Small):** less than 3 hours, localized changes, low risk
- **M (Medium):** half day, multiple files, moderate risk
- **L (Large):** full day, systemic changes, high risk — consider splitting

## Required Header

The file MUST start with this exact header (PRISM uses it for parsing):

```markdown
# Tasks — [Project Name]
_Generated: YYYY-MM-DD | Plan: v1 | Constitution: approved_
_Total: N tasks | S: N | M: N | L: N_

---
```

## Required Format Per Task

```markdown
## [TASK-NNN] Descriptive task title

**Phase:** N
**Complexity:** S | M | L
**Depends on:** TASK-NNN, TASK-NNN | —

### What to build
2 to 4 lines describing the scope.

### Acceptance Criteria
- [ ] Verifiable Yes/No criterion
- [ ] Verifiable Yes/No criterion

---
```

## Parser Compatibility

The format is designed to be parseable by regex. See `integration/parsers/tasks-format.md` for the full parser specification. Key invariants:

1. Header is always on line 1.
2. Lines 2 and 3 are always the metadata lines.
3. First task starts after `---` on line 5.
4. Fields `**Phase:**`, `**Complexity:**`, `**Depends on:**` are always in that order.
5. `### What to build` always precedes `### Acceptance Criteria`.
6. Each task ends with `---` on its own line.

## Summary When Finished

After writing the file, show a summary with tasks by phase, complexity breakdown, and critical path. Then ask: "Do you want to adjust anything before syncing to the board?"

If confirmed, say: "Done. Run `prism sync` to create the tasks on the board."

## Adding Tasks Later

If the user wants to add a task after tasks.md is complete, add it with the next available sequential number. Update the header counts accordingly.
