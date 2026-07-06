# Claude Code Context for Paperclip

This file is the primary operating guide for Claude Code and other coding agents working in this repository.

## Product summary

Paperclip is an open-source orchestration platform for autonomous AI companies. It combines a Node.js server, React UI, CLI, database packages, adapters, plugins, governance, budgets, heartbeats, tasks, and workspaces so multiple AI agents can work toward company goals with auditability and cost control.

Core idea: manage business goals and agent organizations, not individual pull requests.

## Repository shape

This is a pnpm monorepo.

Important workspace roots:

- `server` — backend service and orchestration runtime.
- `ui` — React user interface and Storybook components.
- `cli` — Paperclip CLI entrypoint and command-line workflows.
- `packages/*` — shared libraries.
- `packages/adapters/*` — agent/runtime adapter integrations.
- `packages/plugins/*` — plugin system packages.
- `packages/plugins/examples/*` — plugin examples and fixtures.
- `docs` — documentation site.
- `scripts` — development, release, migration, smoke, and maintenance scripts.
- `tests/e2e` — Playwright end-to-end tests.
- `tests/release-smoke` — release smoke tests.
- `evals/promptfoo` — prompt evaluation harness.

## Package manager and runtime

- Use Node.js `>=20`.
- Use `pnpm@9.15.4`.
- Do not switch package managers.
- Respect the workspace package layout in `pnpm-workspace.yaml`.

## Common commands

Run from the repository root unless a task explicitly says otherwise.

```bash
pnpm install
pnpm run dev
pnpm run dev:server
pnpm run dev:ui
pnpm run build
pnpm run typecheck
pnpm run test:run
pnpm run test:e2e
pnpm run test:release-smoke
pnpm run check:tokens
pnpm run db:generate
pnpm run db:migrate
pnpm run docs:dev
```

Before broad validation, prefer:

```bash
pnpm run preflight:workspace-links
pnpm run typecheck
pnpm run test:run
```

## Development guardrails

- Prefer small, reviewable changes.
- Preserve existing public APIs unless the task explicitly asks for a breaking change.
- Keep governance, budget, audit, and security behavior explicit and test-covered.
- Treat token/cost controls as safety-critical code.
- Treat identity, agent API keys, run JWTs, company membership, and secret storage as security-sensitive.
- Never commit secrets, tokens, API keys, generated credentials, or local database contents.
- When adding new runtime behavior, consider audit events, budget accounting, ownership, concurrency, and rollback behavior.
- When adding a new workspace package, update workspace configuration and relevant build/test scripts deliberately.
- For UI changes, consider Storybook coverage and mobile behavior.
- For CLI changes, preserve scripting ergonomics and stable output where possible.

## Architecture concepts to keep in mind

Paperclip is a control plane. Code changes often touch multiple layers. When planning work, identify which of these systems are affected:

- Identity and access
- Company/project/goal hierarchy
- Org chart and agents
- Work and task system
- Heartbeat execution
- Workspaces and runtime services
- Governance and approvals
- Budget and cost control
- Routines and schedules
- Secrets and storage
- Plugins and adapters
- UI dashboard and auditability

## Agent working protocol

1. Read the issue or user request carefully.
2. Locate the smallest relevant area of the monorepo.
3. Inspect existing patterns before creating new abstractions.
4. Make a short implementation plan.
5. Implement the smallest useful change.
6. Run the narrowest relevant tests first.
7. Run broader checks when the change crosses package boundaries.
8. Summarize changed files, validation performed, and any residual risks.

## Validation matrix

Use this as a default decision tree:

| Change type | Minimum validation |
| --- | --- |
| Shared TypeScript/types | `pnpm run typecheck` and targeted tests |
| Server/runtime logic | targeted tests, `pnpm run test:run`, possibly smoke scripts |
| UI/component change | targeted tests, Storybook where relevant, `pnpm run typecheck` |
| CLI behavior | targeted CLI tests or manual command invocation, `pnpm run typecheck` |
| Database schema | `pnpm run db:generate`, migration review, relevant tests |
| Security/secret/auth code | targeted tests, negative tests, audit of logs/errors |
| Release scripts | dry-run/manual review plus release-smoke tests when available |
| Docs only | docs preview where practical |

## Pull request summary format

When preparing a final response or PR body, use:

```markdown
## Summary
- ...

## Validation
- [ ] `pnpm run typecheck`
- [ ] `pnpm run test:run`
- [ ] other targeted checks

## Notes / risks
- ...
```

## Known repository-specific cautions

- The root scripts run a workspace-link preflight before build/typecheck/test paths. Do not bypass it without a reason.
- Some sandbox-provider plugin dependencies are intentionally excluded from the root workspace lockfile churn.
- This project coordinates autonomous agents, so concurrency, idempotency, and clear audit trails matter more than in a typical CRUD app.
