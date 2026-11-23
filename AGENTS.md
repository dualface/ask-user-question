# Project Rules

## Branches

- `main` is the only long-lived branch. Do not create or push a `develop` branch.
- Commit and integrate changes directly into `main`. Short-lived task branches, if any, merge into `main` and are deleted afterwards.
- Kander runs this project in `main-only` mode (`git.branch_mode` in `.kander-config.json`). Keep that setting.
