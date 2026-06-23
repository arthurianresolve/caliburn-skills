# Caliburn Skill Optimizer

Enterprise skill optimization workflow for Codex, Codex CLI, Codex app, Codex IDE, and Claude Code skill packages.

## Install

```bash
caliburn skills install caliburn-skill-optimizer
```

## Permissions

| Permission | Why |
|---|---|
| `file_read` | Inspect skill packages, registry metadata, templates, and validation workflows. |
| `shell_exec` | Run local validation, frontmatter checks, and existing Rust-based analyzers when available. |

The skill does not request registry `file_write`; apply edits only when the active agent host and user request explicitly allow mutation.

## Example

Use this skill when asking:

```text
Audit this SKILL.md for Codex CLI and Claude Code compatibility, then propose an enterprise-grade Rust-first optimizer patch.
```
