# Branch Protection Policy

The `main` branch is protected with the following rules:

- Require pull request reviews from CODEOWNERS for changes touching critical paths.
- Require all status checks (lint, test) to pass before merging.
- Require branches to be up to date with `main` before merge.
- Prevent force pushes and deletions of the `main` branch.

These settings should be configured in the repository settings on GitHub to ensure they remain enforced.
