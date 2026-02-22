# Phase 3 — Plan

**Goal:** Technical design of the project, concise and actionable.
**Output:** `.prism/spec/plan.md`
**Does not require approval — the constitution was already approved.**

---

## Input

Read `clarify.md` and `constitution.md` before generating the plan.

## Strict Limits

- **Maximum 400 lines** — forces conciseness.
- **No decorative sections** — no "Executive Summary", "Background", or "Introduction".
- **No filler bullets** — every line must provide information.
- **Each technical decision** has a reason of maximum 1 line.

## Required Sections (in this order)

### Architecture

- ASCII diagram or description of components and how they connect.
- Enough for a Developer to understand the complete system.
- Show data flow between components.
- Include external services and their integration points.

### Stack

- Technology chosen per layer.
- Format: `Layer: technology — reason`
- Must align with what was declared in `clarify.md` and constrained in `constitution.md`.

### Decisions Made

- What is already resolved and not up for discussion.
- Format: `**Decision:** reasoning in 1 line`
- Include discarded alternatives in 1 line if relevant.
- These decisions prevent the Developer Agent from re-debating settled choices.

### Development Phases

- High-level breakdown of what gets built and in what order.
- **No tasks yet** — that's Phase 4.
- Each phase describes what capability it delivers to the end user.
- Phases should be ordered so each one builds on the previous.

### Risks

- Maximum 5 risks.
- Format: `**Risk:** mitigation in 1 line`
- Focus on risks that could actually happen, not theoretical concerns.

## Output Format

See `templates/plan.template.md` for the exact format.

## Transition

Save the file and say: "Plan is ready. I'll generate the tasks now."

Advance to Phase 4 **without waiting for a response**.
