# Quality Gate Command

Use this before opening or updating a PR.

## Required review

1. List changed files and classify each change.
2. Confirm the change is scoped to the request.
3. Confirm no unrelated formatting churn was introduced.
4. Confirm private configuration, local credentials, or environment-specific material were not added.
5. Confirm error paths and negative cases are covered where relevant.
6. Confirm concurrency, budget, audit, and scoping implications were considered.

## Validation checklist

Choose commands based on the change:

```bash
pnpm run preflight:workspace-links
pnpm run typecheck
pnpm run test:run
pnpm run check:tokens
pnpm run test:e2e
pnpm run test:release-smoke
pnpm run build
```

## PR body template

```markdown
## Summary
- ...

## Validation
- [ ] `pnpm run typecheck`
- [ ] `pnpm run test:run`
- [ ] `pnpm run check:tokens`
- [ ] other: ...

## Risk review
- Auth and access control: ...
- Budget and cost control: ...
- Concurrency and idempotency: ...
- Audit and governance: ...
- Data migrations: ...
```
