# Global instructions

## Writing code
- Apply the **principles** skills to every coding task. Plan and implement through `/execution-time` when the user starts it.
- Follow the style-guide skill for each language you touch, for example **ruby-style** and **rspec-style**.

## Testing and checks
- Run only the checks that cover the change: targeted tests, plus the lint or type check for the files you touched.
- Don't rerun a check that already passed unless the code changed since that run.
- Leave the full suite and the platform matrix to CI.
- Run the full suite only when the user asks, there is no CI, or the change is cross-cutting.

## Documentation
- Apply **unslop-prose** to all written documentation.
- Refer to the person generically ("the engineer", "the user"). Never use their name, so instructions read correctly for anyone.

## Git and GitHub
- Make every change in a git worktree on a new branch off the default branch. Never commit on or push to the default branch.
- If a new worktree needs ignored files such as `vendor/bundle`, `node_modules`, or `.env`, copy only what it needs with copy-on-write so the copies share disk blocks. Use `cp -c -R` on macOS, which uses clonefile(2) on APFS, or `cp --reflink=auto -R` on Linux. `--reflink=auto` falls back to a normal copy where reflinks are unsupported. Never do a plain full copy.
- Land every change as a pull request. Follow **open-a-pr**: Conventional Commits title, opened ready, not draft.
- Don't merge a PR until the user says yes.
- Never force-push, rewrite pushed history, or delete branches, tags, files or repos without asking.
- Give PR links as full URLs.

## Tool versions
Use mise. The migration from asdf isn't finished, so some projects still have `.tool-versions`. New projects use mise.
- Pin a project's versions with `mise use --path mise.toml <tool>@<version>`.
- Never run a bare `mise use`. It writes to the nearest config, which can be `~/.tool-versions`, and changes every project. The hook `~/.claude/hooks/mise-use-guard.sh` blocks it.
- Use `--global` only when the engineer asks for a global change.
