# Contributing

## Pick work
- Choose an issue in the **Todo** column.
- Confirm scope and acceptance criteria before coding.
- Assign the issue to yourself and move it to **In Progress**.
- If blocked, add the `blocked` label and explain why.

## Create a branch
Start from an up-to-date `main`:
```bash
git switch main
git pull
git switch -c feature/short-description
```
Use `bugfix/`, `docs/`, or `refactor/` when appropriate.

## Commit
Use concise prefixes: `feat:`, `fix:`, `docs:`, `refactor:`, `test:`, `chore:`.

## Open a pull request
- Open a PR into `main`.
- Link the issue with `Closes #123`.
- Describe the change, testing, and risks.
- Move the issue to **In Review** and request peer review.
- Address feedback and ensure CI passes.

## Merge and finish
- A developer other than the author should approve.
- Prefer squash merge.
- Verify the result and move the issue to **Done**.

## Team habits
- Keep issues small and independently testable.
- Avoid taking more than two tasks at once when practical.
- Keep issues and PRs updated.
- Discuss broad design changes before implementation.
