# Downstream: reframe

This skill is a fork of `reframe` by Lauren Tan (@poteto). This file records how the fork differs from upstream, so an agent can merge upstream updates without fetching the original first.

| | Upstream | Downstream |
|---|---|---|
| Source | [cursor/plugins `pstack/skills/reframe`](https://github.com/cursor/plugins/blob/main/pstack/skills/reframe/SKILL.md) | `skills/reframe` |
| Compared at | `2d63484` (2026-12-02) | `4c36388` |
| Name | `reframe` | `reframe` |
| Files | `SKILL.md` | `SKILL.md`, `DOWNSTREAM.md`, `LICENSE` |

Both descriptions are the same: "Teach the expert words for what the operator is building, borrow words from neighboring fields that solved the same problem, then rewrite their description with them. Use for /reframe."

## File structure

```diff
 reframe/
 ├── SKILL.md
+├── DOWNSTREAM.md
+└── LICENSE
```

## Changes

- PATCH frontmatter. Add `metadata.credits` for the upstream author.
- ADD a `## Downstream` section and a `# Reframe` title above the body.
- ADD `LICENSE`. Upstream ships the MIT license at the pstack plugin root. Downstream keeps that notice next to the skill.

The body, from "Teach the operator" onward, is the same as upstream.

## Change log

### 2026-12-03 · #21

- ADD `SKILL.md`, `DOWNSTREAM.md`, and `LICENSE`. Fork of `reframe` from cursor/plugins pstack at `2d63484`.
- PATCH `SKILL.md` frontmatter. Add `metadata.credits`.
- ADD a `## Downstream` section and a `# Reframe` title above the body.
