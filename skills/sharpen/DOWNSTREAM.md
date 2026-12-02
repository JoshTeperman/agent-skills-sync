# Downstream: sharpen

This skill is a fork of `sharpen` by Lauren Tan (@poteto). This file records how the fork differs from upstream, so an agent can merge upstream updates without fetching the original first.

| | Upstream | Downstream |
|---|---|---|
| Source | [cursor/plugins `pstack/skills/sharpen`](https://github.com/cursor/plugins/blob/main/pstack/skills/sharpen/SKILL.md) | `skills/sharpen` |
| Compared at | `2d63484` (2026-12-02) | `4c36388` |
| Name | `sharpen` | `sharpen` |
| Files | `SKILL.md` | `SKILL.md`, `DOWNSTREAM.md`, `LICENSE` |

Both descriptions are the same: "Make a task deeper, not bigger, then rewrite the prompt. Use for /sharpen."

## File structure

```diff
 sharpen/
 ├── SKILL.md
+├── DOWNSTREAM.md
+└── LICENSE
```

## Changes

- PATCH frontmatter. Add `metadata.credits` for the upstream author.
- ADD a `## Downstream` section and a `# Sharpen` title above the body.
- ADD `LICENSE`. Upstream ships the MIT license at the pstack plugin root. Downstream keeps that notice next to the skill.

The body, from "I want a deeper version of this task" onward, is the same as upstream.

## Change log

### 2026-12-03 · #21

- ADD `SKILL.md`, `DOWNSTREAM.md`, and `LICENSE`. Fork of `sharpen` from cursor/plugins pstack at `2d63484`.
- PATCH `SKILL.md` frontmatter. Add `metadata.credits`.
- ADD a `## Downstream` section and a `# Sharpen` title above the body.
