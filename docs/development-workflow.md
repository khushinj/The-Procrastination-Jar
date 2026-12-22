# Development Workflow

## Branching
- `main` is the protected, deployable branch.
- Create one focused branch per feature or fix.
- Examples: `feat/task-creation`, `feat/jar-selection`, `fix/task-return-limit`, `docs/system-design`.

## Pull requests
- Open a PR for changes to `main`.
- Explain what changed and why.
- Include screenshots for visual changes.
- List checks actually run.
- Review the full diff before merging.
- Inspect AI-generated code before merging.

## Commit messages
Examples:
- `docs: add product overview`
- `feat: add task quick-add form`
- `fix: enforce active task constraint`
- `test: cover random task selection`

## Quality
Run configured formatting, lint, type checks and tests. Never claim a check passed unless it was actually run.

## Secrets
Never commit `.env` files, tokens, passwords or private keys. Commit only a `.env.example` with placeholder variable names. Store production secrets in the deployment platform.

## Deployment
Deploy from protected `main` after review and successful checks. Keep preview deployments separate from production where supported.
