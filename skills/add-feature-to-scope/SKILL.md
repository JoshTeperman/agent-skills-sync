---
name: add-feature-to-scope
description: >-
  Add a feature to an in-progress project's spec, or change the scope of an
  existing one. Use for "/add-feature-to-scope <description>".
disable-model-invocation: true
---

# Add feature to scope

This skill changes the spec only. Edit files under `docs/` and nothing else. Don't write code.

## Steps

### 1. Load context
1. Find the scoping doc. It is usually `docs/scoping.md`, the file **scoping-to-repo** writes. Otherwise look for `SPEC.md`. If you find neither, or find both, ask the user which file is the source of truth.
2. Read the scoping doc. It is the source of truth for why the project exists, what it does, and how it works at a high level.
3. Read `AGENTS.md` or `CLAUDE.md`. They describe the project structure and point to the working spec: decisions, implemented changes in `docs/specs/` and `docs/changes/archive/`, and planned changes in `docs/changes/<###-name>/`.

### 2. Read the request
The prompt describes a new feature, or a change to an existing one.

### 3. Grill the user
Use the **grilling** skill until the change has the same level of detail as the scoping doc.

1. Agree on why the change is needed and what outcome it should produce. Settle both before you discuss implementation.
2. Work out how the change fits the existing spec:
   - whether it changes an existing feature or adds a new one
   - which downstream features it affects, and which existing behaviour it breaks
   - which prerequisite work it needs, and which assumptions need a spike first
   - which new dependencies or infrastructure changes it adds
3. Ask the user to decide each tradeoff. Prefer the option that meets the project's current needs without blocking the growth the scoping doc plans for.

### 4. Confirm the change
Summarise the change, its outcome, and how to verify success. Raise any unresolved questions and repeat until none are left.

### 5. Update the docs
Create a git worktree on a new branch off the default branch, usually `main`. Make every doc edit in that worktree.

Follow the doc conventions the project already uses.

1. Record each decision in the change's `proposal.md` as `D1`, `D2`, and so on. Add each one to the scoping doc's decision index as `<###>-D#`.
2. If the change touches a planned change that isn't built yet, edit its `proposal.md` and `tasks.md` in place. Otherwise create `docs/changes/<###-name>/` with the next number, and add a milestone row to the scoping doc.
3. In `proposal.md`, describe:
   - why, what changes at a high level, and what is out of scope
   - how to verify and test it
   - the shape of each major service and entity, for example a module with behaviour X, or a method that does Y and returns Z
4. In `tasks.md`, list ordered steps with done-criteria.
5. Update the scoping doc where the change alters its requirements or milestones.
6. Leave implementation details and low-level technical choices to the implementing agent.

### 6. Open a PR
Follow the **open-a-pr** skill. Open a ready PR, not a draft. Never push to the default branch.

## Guardrails
- Don't write code or edit files outside `docs/`.
- Don't invent requirements, decisions, milestones or dates.
- Make the doc edits in a separate git worktree on a new branch off the default branch. Open a ready PR. Never push to the default branch.
