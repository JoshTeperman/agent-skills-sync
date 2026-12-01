# Downstream: execution-time

This skill is a fork of `poteto-mode` by Lauren Tan (@poteto). This file records how the fork differs from upstream, so an agent can merge upstream updates without fetching the original first.

| | Upstream | Downstream |
|---|---|---|
| Source | [cursor/plugins `pstack/skills/poteto-mode`](https://github.com/cursor/plugins/blob/main/pstack/skills/poteto-mode/SKILL.md) | `skills/execution-time` |
| Compared at | `6b78e9f` (2026-10-19) | `49c2a4b` |
| Name | `poteto-mode` | `execution-time` |
| Description | poteto's agent style for concise, detailed responses, deliberate subagents, unslopped prose, simple code, and verified work. Use for poteto, /poteto-mode, or requests to work in this style. | Entry point skill for writing considered, principled code, unslopped prose, and verified work. |

## File structure

```diff
-poteto-mode/
+execution-time/
 ├── SKILL.md
 ├── playbooks/
-│   └── ...         # 22 playbooks
+│   ├── change-scope.md
+│   ├── implement.md
+│   ├── investigate.md
+│   └── scope-a-project.md
-├── references/bugbot-triage.md
-└── scripts/        # bootstrap, check-plan, orch, watch-pr, worktree-audit
+└── DOWNSTREAM.md
```

## Changes

- RENAME `poteto-mode` to `execution-time`. The skill is an entry point for serious work, not a personal style.
- PATCH frontmatter. Add `metadata.credits`. Drop the `icon` and `color` keys.
- ADD a `## Downstream` section and an intro that routes serious programming work through this skill.
- PATCH Principles. Three summaries differ from upstream:
  - Attack the Premise. Downstream: "Take a census of which actors hold the imbalance before the next fix, then question the premise". Upstream: "Write the premise down and test it directly".
  - Fix Root Causes. Downstream: "Trace each symptom to its root cause, reproduce first, ask why until you reach it." Upstream: trace each symptom to the first place the system went wrong, and a guard is a fix only when the state it handles is legitimate.
  - Test Behavior, Not Implementation. Downstream: call the code as its users do, assert against a literal expected value, and rewrite or delete a test that passes when every import returns `undefined`. Upstream: assert what users can observe, so the test fails on broken behavior and passes on internal changes.
- ADD four downstream playbooks with files: Investigate, Scope a project, Change scope, and Implement. Scope a project and Change scope run the local scoping skills. Implement builds a `docs/changes/<###-name>` folder.
- ADD a Planning principles section that maps principles to `proposal.md` and `tasks.md` content.
- PATCH Autonomy. Agents commit and push to their own branches without asking, never to the default branch, and never merge without the user's yes. Upstream has no branch rules.
- PATCH the upstream playbook list. Mark all upstream playbooks DISABLED until they merge into the local skills.
- DELETE the figure-it-out and Orchestrate routing paragraph from Playbooks.
- PATCH Writing the reply. The colon rule cites `unslop-prose` rule 10, which is upstream `unslop` rule 14.
- PATCH Pause safely. "a Cursor restart" becomes "a Cursor/Claude restart".

## Omissions

- "Bundled skills live at `../<name>/SKILL.md`" and the instruction to pass this file's path to every `poteto-agent` prompt.
- Non-negotiables. This includes the rule to name each principle that shaped a decision, and every trigger: how, prototype before asking, data shape first, architect, swarm and arena, interrogate, throughput checkpoint, unslop, technical-writing, deslop, no-comments, control skills, benchmark-checklist, Babysit, Shipping, bugbot triage, broken-skill fixes, and show-me-your-work. Most of these skills do not exist downstream.
- Subagents. This includes the `poteto-agent` subagent type, `Task` defaults, per-role model slugs from `/setup-pstack`, reasoning level and speed rules, and fresh-subagent-by-default. These depend on Cursor and pstack tooling.
- All 22 upstream playbook files, `references/bugbot-triage.md`, and `scripts/`.

## Vocabulary

| Upstream | Downstream |
|---|---|
| `poteto-mode` | `execution-time` |
| Investigation playbook | Investigate playbook |
| `unslop` | `unslop-prose` |

## Change log

### 2026-12-01 · #9

- ADD **Scope Checks to the Change** under Verification in the principles list.
- PATCH `playbooks/implement.md`. Scope each task's checks with **principle-scope-checks-to-the-change**.

### 2026-12-01 · #17

- DELETE the empty Grill with docs and Create spec playbook entries from `SKILL.md`.
- ADD `playbooks/scope-a-project.md`, `playbooks/change-scope.md` and `playbooks/implement.md`.
- ADD a Planning principles section to `SKILL.md`.
- PATCH Autonomy in `SKILL.md`. Allow pushes to your own branches. Forbid commits and pushes to the default branch, and merges without the user's yes.
- PATCH the `SKILL.md` description to fix its punctuation.

### 2026-10-19 · #4

- RENAME `../playbooks/investigate.md` to `playbooks/investigate.md`, so the skill's relative playbook path resolves.
- PATCH `SKILL.md`. The colon rule cites `unslop-prose` rule 10 instead of `unslop` rule 14.
- PATCH `playbooks/investigate.md`. Name the `unslop-prose` skill instead of `unslop`.
