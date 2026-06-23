---
name: example-claude-code-skill
description: >-
  Explain exactly when Claude Code should use this skill. Keep Claude-specific paths, transcript formats, and tool assumptions isolated from Codex-compatible instructions.
---

# Example Claude Code Skill

Use this skill for one focused workflow in Claude Code. When adapting to Codex, rewrite discovery paths, shell commands, and transcript assumptions instead of copying them unchanged.

## Workflow

1. Identify the target repository, files, and requested change.
2. Read the nearest package instructions and directly relevant references.
3. Keep runtime-specific behavior behind explicit branches.
4. Validate using commands available in the active shell.
5. Report changes, validation, and unresolved runtime assumptions.

## Portability Notes

- Do not assume Claude transcript JSONL unless the current runtime documents that schema.
- Do not hardcode `~/.claude` when generating a Codex-compatible variant.
- Prefer Rust tooling for repeatable linting, scoring, and migration work.
