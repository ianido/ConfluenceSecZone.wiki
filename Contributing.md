# Contributing

Contributions are welcome through **pull requests only**. Nothing is pushed directly to `main`: every change needs
passing CI, a signed history and approval from the maintainer.

1. Open an issue (bug or feature template). Security problems go through the private form, never a public issue.
2. Fork, then create a branch named `feat/<description>`, `fix/<description>`, `hotfix/<description>` or
   `refactor/<description>` (or `chore/`, `docs/`, `test/`, `ci/`, `build/`, `release/` plus a description). An issue
   number inside the description is welcome, for example `feat/12-audit-export`.
3. Run `npm ci && npm run verify` (and `npm run test:e2e` if you touch the UI, `npm run check:branch` for the name).
4. Open a pull request against `main`, fill in the template and answer review comments.

The required checks are `verify`, `ui-e2e`, `secrets-scan`, `codeql` and `branch-name`.

Full guide: [CONTRIBUTING.md](https://github.com/ianido/ConfluenceSecZone/blob/main/CONTRIBUTING.md).
Protection rules: [docs/REPOSITORY_PROTECTION.md](https://github.com/ianido/ConfluenceSecZone/blob/main/docs/REPOSITORY_PROTECTION.md).
