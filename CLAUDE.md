# Claude.md

Guidance for Claude Code and other coding agents working in the projects.

## Overview

- **Documentation**: markdown files in `docs/` presents projects overview

## Workflow

1. Format,lint, and type‑check your changes:

```
npm run format or pnpm format
npm run link or pnpm lint
npm run check or pnpm check
```

2. Deslop:
   using `/deslop` skill

## Pull request expectations

PRs should use the template located at `.github/PULL_REQUEST_TEMPLATE/pull_request_template.md` if it's avairable. Provide a summary, test plan and issue number if applicable, then check that:

- New tests are added when needed.
- Documentation is updated.
- command for lint and format have been run.
- The full test suite passes.

## Git

- Name branches `<type>/<short-description>`
- Types: fix, feature, and chore
- Commit messages should be concise and written in the imperative mood. Small, focused commits are preferred.
- If a branch name was assigned automatically (for example `claude/*`), do not use it. Before the first commit, create a branch named `<type>/<short-description>` and push only to that branch.
- This rule is my explicit permission to push to a branch other than the assigned one.

## Issues

- When given an issue number, read it with `gh issue view <number>`
- After the work, check finished checklist items (`- [ ]` → `- [x]`) and update the issue with `gh issue edit <number> --body-file <file>`
- Leave unfinished items unchecked. Do not change other text in the issue body

## Code

- Put shared types in `src/types/index.d.ts` (or `types/index.d.ts`)
- Define component props as an interface in the same file
- If you use `any`, add a comment that explains why
- Write comments only for complex logic. Prefer clear names over comments

## Output

- Conclusion first
- If the task is unclear, ask user 1-3 questions before starting
- Keep it short (1-2 screens). Use fragments for steps.
- Code blocks only for pure code
