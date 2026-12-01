### Implement

Input: a change folder such as `docs/changes/<###-name>`, a ready spec, or a ticket.

1. Read the scoping doc (`docs/scoping.md`, else `SPEC.md`), then `CLAUDE.md` or `AGENTS.md`.
2. Read the change's `proposal.md` and `tasks.md`, and `design.md` if it exists. If there is no approved proposal, stop and say so.
3. Create a worktree and branch as the **open-a-pr** skill describes.
4. Work through `tasks.md` in order. Treat each task as a verifiable unit (**principle-sequence-verifiable-units**). Where behaviour is testable, write the test first (**principle-test-behavior-not-implementation**). Run only the checks that cover the task (**principle-scope-checks-to-the-change**). Load the style-guide skill for each language you touch.
5. If the spec is ambiguous or the scope grows, stop. Record the question in the change folder and suggest `/add-feature-to-scope`. Don't invent requirements.
6. When the last task is done, follow the completion rules in the project's `CLAUDE.md`, which comes from the **scoping-to-repo** template `templates/CLAUDE.md.tmpl`:
   - Update `docs/specs/` to match what is now true.
   - Update `docs/scoping.md` (requirement ticks, milestone status, decision index).
   - Write `results.md` (measurements, and screenshots or GIFs when the change touches a frontend).
   - Move the change folder to `docs/changes/archive/`.
7. Run the **deslop-code** and **no-comments** skills over the diff, then open the PR with the **open-a-pr** skill.

**Reply:** the full PR URL, and each check from "how we know it worked" in `proposal.md` with its evidence, so the owner agent can verify the work against the spec.
