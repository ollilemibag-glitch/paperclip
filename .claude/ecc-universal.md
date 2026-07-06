# ECC Universal Setup for Paperclip

This repository is wired to use the complete Everything Claude Code / ECC package through `ecc-universal`.

## Source

- Upstream repository: `affaan-m/ECC`
- Package: `ecc-universal`
- Version added here: `^2.0.0`

ECC v2 includes a large agent-harness surface: agents, commands, hooks, rules, MCP conventions, operator workflows, plugin manifests, scripts, and hundreds of skills.

## Install locally

From the Paperclip repository root:

```bash
pnpm install
```

Then inspect the package:

```bash
pnpm exec ecc --help
pnpm exec ecc-install --help
```

## Apply ECC to a local Claude Code setup

Use the ECC installer from the package rather than copying hundreds of files into Paperclip's application source tree:

```bash
pnpm exec ecc-install typescript
```

For broader inspection:

```bash
pnpm exec ecc typescript
pnpm exec ecc-control-pane --help
```

## Why the package is used instead of pasting the full tree

The upstream project is large and includes many generic harness files, scripts, localized docs, plugin manifests, and hundreds of skills. Keeping it as `ecc-universal` avoids polluting Paperclip's own `scripts/`, `tests/`, `docs/`, and package workspace paths while still making the complete ECC distribution available to the project.

## Paperclip-specific Claude Code context

Paperclip-specific repo guidance remains in:

- `CLAUDE.md`
- `.claude/README.md`
- `.claude/commands/project-map.md`
- `.claude/commands/dev-loop.md`
- `.claude/commands/quality-gate.md`

Use those for Paperclip-specific work, and use ECC for the broader agent/skill/command library.
