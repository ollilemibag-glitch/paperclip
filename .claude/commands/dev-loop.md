# Development Loop Command

Use this workflow to implement a focused change safely.

## Loop

1. Restate the requirement in one sentence.
2. Identify the smallest set of files to inspect.
3. Read existing implementation and test patterns.
4. Make a minimal plan.
5. Edit only the necessary files.
6. Run the narrowest useful validation.
7. Iterate until the validation passes or the blocker is explicit.
8. Summarize exactly what changed.

## Paperclip-specific checks

Ask these before finalizing:

- Does this affect company, project, or goal scoping?
- Does this affect agent permissions, execution locks, or budgets?
- Does this need audit logging?
- Does this need UI state, API schema, CLI, or docs updates?
- Does this touch sensitive configuration or user-provided authentication material?
- Does this require migration or generated DB client updates?

## Final response format

```markdown
## Changed
- ...

## Validation
- `command` — result

## Follow-ups
- ...
```
