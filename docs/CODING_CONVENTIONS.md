# CODING_CONVENTIONS

- Conventional Commits: `feat|fix|chore|docs|refactor`.
- Lint/format: project standard (eslint/ruff/prettier). CI must pass before merge.
- Error handling: never swallow; return typed errors; log with trace IDs.
- Tests: unit for utils; integration for routes; initial coverage target 70%.
