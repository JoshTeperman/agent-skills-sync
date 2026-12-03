# Downstream: socratic-tutor

This skill is a fork of `socratic-tutor` by Jane Street Group, LLC. This file records how the fork differs from upstream, so an agent can merge upstream updates without fetching the original first.

| | Upstream | Downstream |
|---|---|---|
| Source | [janestreet/agent_skills `socratic-tutor`](https://github.com/janestreet/agent_skills/blob/master/socratic-tutor/SKILL.md) | `skills/socratic-tutor` |
| Compared at | `45a7e47` (2026-11-30) | `e9cee5d` |
| Name | `socratic-tutor` | `socratic-tutor` |
| Files | `SKILL.md` | `SKILL.md`, `DOWNSTREAM.md`, `LICENSE.md` |

Both descriptions are the same: "Structured Socratic tutoring when the user explicitly asks to be taught, quizzed, or drilled to mastery on a topic: diagnostic placement, a skill map with levels 0-5, spaced review, and a final assessment. Trigger phrases: 'teach me', 'tutor me', 'quiz me', 'drill me', 'help me master'. Not for one-off 'explain X' or 'what is X' questions."

The skill text last changed in `7c6715c` (2026-11-03). Later commits on `master` only updated the README and `CONTRIBUTING.md`. The `SKILL.md` and `LICENSE.md` at `45a7e47` match that earlier commit.

## File structure

```diff
 socratic-tutor/
 ├── SKILL.md
+├── DOWNSTREAM.md
+└── LICENSE.md
```

## Changes

- PATCH frontmatter. Add `metadata.credits` for the upstream author.
- PATCH frontmatter. Add `disable-model-invocation: true` so the skill is manual-only.
- ADD a `## Downstream` section above the existing title.
- ADD `LICENSE.md`. Upstream ships the MIT license at the repository root. Downstream keeps that notice next to the skill.

The body, from "# Socratic Tutor" onward, is the same as upstream.

## Upstream contribution policy

Jane Street's README says the project does not accept pull requests that change the text of existing skills. Local changes stay in this copy and are not sent upstream.

## Change log

### 2026-12-04 · #22

- PATCH `SKILL.md` frontmatter. Add `disable-model-invocation: true` so the skill is manual-only.

### 2026-12-03 · #22

- ADD `SKILL.md`, `DOWNSTREAM.md`, and `LICENSE.md`. Fork of `socratic-tutor` from janestreet/agent_skills at `45a7e47`.
- PATCH `SKILL.md` frontmatter. Add `metadata.credits`.
- ADD a `## Downstream` section above the existing title.
