# PFE — Team Development Workflow

This repository uses a lightweight GitHub workflow for a team of 3–5 developers.

## Workflow

Use GitHub Issues for every feature, bug, technical task, and documentation task. Keep one issue focused on one deliverable.

Recommended Project board columns:
- **Backlog** — ideas not yet prioritized.
- **Todo** — ready to be picked up.
- **In Progress** — actively being implemented.
- **In Review** — pull request opened and awaiting review.
- **Done** — merged and verified.

Create a GitHub Project linked to this repository and add all repository issues and pull requests. Suggested fields:
- Priority: Critical / High / Medium / Low
- Type: Feature / Bug / Task / Documentation
- Estimate: XS / S / M / L / XL
- Area: Frontend / Backend / Database / DevOps / General
- Target date: Date

Suggested saved views: Main Board (group by Status), Backlog, My Tasks (assignee is me), and Bugs (Type is Bug).

## Branching

- Keep `main` as the stable integration branch.
- Create short-lived branches from `main`: `feature/<short-name>`, `bugfix/<short-name>`, `docs/<short-name>`, `refactor/<short-name>`.
- Open a pull request into `main`; do not push feature work directly to `main`.
- Use clear commit prefixes: `feat:`, `fix:`, `docs:`, `refactor:`, `test:`, `chore:`.

## Pull request rules

1. Link the issue using `Closes #<issue-number>`.
2. Explain what changed and how it was tested.
3. Request at least one review from another developer.
4. Resolve review comments and ensure checks pass before merging.
5. Prefer squash merging to keep history readable.

## Team agreements

- Anyone may create an issue; discuss scope before starting uncertain work.
- Assign an issue to the person doing the work and move it to In Progress.
- Keep no more than two active tasks per developer where practical.
- If blocked, add the `blocked` label and explain the blocker in a comment.
- Move work to In Review when a PR is ready; move it to Done after merge.
- Review the board together regularly and reprioritize the backlog.

## First-time setup

1. Add all developers as repository collaborators with **Write** access (use Maintain only for trusted maintainers).
2. Create the GitHub Project and configure the columns and fields above.
3. Create labels using the naming set in `.github/labels.md`.
4. Configure a ruleset for `main`: require a pull request, one approval, dismiss stale approvals, require approval from someone other than the last pusher, and block force pushes/deletion. Add required CI checks after a workflow exists.
5. Enable the issue and pull request templates in this repository.

See [CONTRIBUTING.md](CONTRIBUTING.md) for the detailed process.
