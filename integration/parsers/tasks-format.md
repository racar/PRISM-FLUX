# tasks.md Parser Specification

This document defines the format of `tasks.md` for any tool that needs to parse it.

---

## Regex Patterns

```
File header:           /^# Tasks — .+/
Task start:            /^## \[TASK-\d{3}\] .+/
Task ID:               /\[TASK-(\d{3})\]/
Phase field:           /^\*\*Phase:\*\* (\d+)/
Complexity field:      /^\*\*Complexity:\*\* (S|M|L)/
Depends on field:      /^\*\*Depends on:\*\* (.+)/
Criteria section:      /^### Acceptance Criteria/
Individual criterion:  /^- \[ \] (.+)/
Task separator:        /^---$/
```

## Invariants

The parser can safely assume:

1. The header is always on line 1.
2. Lines 2 and 3 are always the metadata: `_Generated:..._` and `_Total:..._`.
3. The first task always starts after `---` on line 5.
4. Fields `**Phase:**`, `**Complexity:**`, `**Depends on:**` are always in that order.
5. `### What to build` always precedes `### Acceptance Criteria`.
6. Each task ends with `---` on its own line.
7. IDs are always 3 digits with zero-padding: 001, 002... 099, 100.

## Header Format

```markdown
# Tasks — [Project Name]
_Generated: YYYY-MM-DD | Plan: v1 | Constitution: approved_
_Total: N tasks | S: N | M: N | L: N_

---
```

## Task Format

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

## Reserved Optional Fields (Future Versions)

For forward compatibility, the parser should ignore unrecognized fields. Reserved fields for future versions:

```
**Estimated:** [hours]
**Assigned to:** [agent role]
**Epic:** [name]
**Tags:** [tag1, tag2]
```

## Dependencies Format

- No dependencies: `**Depends on:** —`
- Single dependency: `**Depends on:** TASK-001`
- Multiple dependencies: `**Depends on:** TASK-001, TASK-003`
- Dependencies must be acyclic.
