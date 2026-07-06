# Project Map Command

Use this workflow when you need to understand an unfamiliar part of Paperclip before editing.

## Goal

Create a concise map of the relevant subsystem, entrypoints, data flow, tests, and risk areas.

## Steps

1. Identify the subsystem touched by the request:
   - server/runtime
   - UI
   - CLI
   - database
   - adapters/plugins
   - docs/scripts/tests
2. Search for existing names, routes, commands, types, and tests before writing code.
3. Read the closest package manifest or local README when present.
4. Trace the flow from public entrypoint to persistence/runtime side effects.
5. Note boundaries between packages and any generated code.
6. Produce a short map before implementation.

## Output format

```markdown
## Subsystem
...

## Relevant files
- `path`: why it matters

## Data/control flow
1. ...
2. ...

## Existing tests
- ...

## Risks
- ...

## Proposed change shape
- ...
```
