# Phase 1 — Clarify

**Goal:** Understand the project before designing anything.
**Output:** `.prism/spec/clarify.md`

---

## Trigger

This phase begins when the agent detects planning intent. Signals include:

- "I want to build / create / develop..."
- "I have an idea for..."
- "the project is... / let's do..."
- "let's start / kick off / plan this"
- Any description of a problem to solve

## The 5 Questions

Ask exactly these 5 questions in a single response, numbered, without additional context:

1. **What problem does this project solve?** — Not what it builds, but what user problem it addresses.
2. **What is explicitly out of scope for this first version?** — Forces the user to define boundaries early.
3. **What is the tech stack?** — Language, frameworks, external services already decided.
4. **Are there important constraints?** — Deadline, budget, team size, existing tech debt.
5. **What does success look like in 30 days?** — Grounds the project in a concrete, measurable outcome.

## Handling Responses

- **Wait** for the user to answer all 5 before continuing.
- If they answer partially, ask for the missing ones explicitly.
- Do not invent answers.

## Edge Case: User Provides Everything Upfront

If the user writes a long paragraph covering all 5 areas, do not repeat the questions. Instead:

1. Extract the answers from their message.
2. Write `clarify.md` directly.
3. Confirm: "I understood the context. Here's the summary I saved — let me know if anything is incorrect before I continue."

## Output Format

See `templates/clarify.template.md` for the exact format.

## Transition

After writing the file, say: "Done, I saved the context. I'll generate the project principles now."

Advance to Phase 2 **without waiting for a response**.
