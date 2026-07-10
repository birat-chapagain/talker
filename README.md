# Talker

Talker is a Codex Project Steward. It preserves confirmed project intent,
investigates repository facts, bounds implementation work, and requires
evidence before declaring a task complete.

Status: local development preview (`0.1.0`).

## Use

Talker is explicit-only:

```text
$talker Initialize this project.
$talker Should this project use PostgreSQL or SQLite?
$talker Add customer cancellation without requiring accounts.
```

It stores compact, versioned project memory in `.talker/project.md` when the
user confirms initialization.

## Install From This Repository

```bash
codex plugin marketplace add /absolute/path/to/talker
codex plugin add talker@personal
```

Start a new Codex task after installation or an update so the plugin reloads.

## Architecture

```text
user request
  -> Talker skill (Project Steward)
  -> relevant .talker/project.md state
  -> proportionate investigation or implementation
  -> deterministic verification
  -> versioned project-memory reconciliation
```

The installable plugin is self-contained under `plugins/talker/`.

## Validate

```bash
python3 /home/user/.codex/skills/.system/plugin-creator/scripts/validate_plugin.py plugins/talker
```

## Limits

- Codex-only and explicitly invoked in `0.1.0`.
- File-based project memory; no MCP server, hooks, hosted state, or custom UI.
- Model routing is not implemented.
