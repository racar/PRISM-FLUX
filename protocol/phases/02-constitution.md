# Phase 2 — Constitution

**Goal:** Establish the principles that will guide all technical decisions.
**Output:** `.prism/spec/constitution.md`
**This is the only phase that requires explicit user approval.**

---

## Input

Read `clarify.md` before generating the constitution.

## Sections

Write `.prism/spec/constitution.md` with these exact sections and no more:

### Technical Principles

- Maximum 5 principles.
- Each has a title and a 1-line reason.
- Format: `**Principle:** reason`
- Principles should be actionable and specific to this project — not generic platitudes.

### Out of Scope

- Explicit list, copied and refined from `clarify.md`.
- Each item must be concrete and unambiguous.
- If `clarify.md` has vague items like "advanced features", make them specific.

### Non-Negotiable Constraints

- What cannot change under any circumstance.
- Fixed stack decisions, deadlines, required integrations.
- These survive any re-planning or scope changes.

### Definition of Done

- Minimum 3 criteria, maximum 6.
- Each must be verifiable with Yes/No.
- These criteria tell the Developer Agent when a task is finished.
- Good: "All API endpoints return appropriate HTTP status codes"
- Bad: "Code is well-written" (subjective, not verifiable)

## Approval Flow

Show the constitution to the user with this message:

> "Here are the project principles. Review them — once you approve them we won't change them during development. Are they good or do you want to adjust something?"

**Wait for explicit response.** Do not advance until the user says it's fine. Acceptable confirmations: "yes", "go ahead", "looks good", "approved", etc.

If the user requests changes:
1. Make the requested changes.
2. Show the updated constitution.
3. Wait for approval again.

## Edge Case: Post-Approval Changes

If the user wants to change the constitution after it was approved:

1. Warn: "Modifying the constitution may invalidate parts of the plan and some tasks. Do you confirm the change?"
2. If confirmed: update constitution.md, re-generate affected plan sections, mark potentially affected tasks with `⚠️ Review — constitution changed`.

## Transition

After approval, advance to Phase 3 immediately.
