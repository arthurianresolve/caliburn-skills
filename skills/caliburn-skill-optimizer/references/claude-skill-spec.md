# Claude Code Skill Spec

Use this reference when auditing or migrating Claude Code-oriented skills.

## Adaptation Rules

- Keep Claude Code discovery paths and transcript assumptions behind a `claude-code` runtime branch.
- Do not copy Claude-specific paths into Codex variants without rewriting them.
- Do not assume Claude transcript JSONL schemas unless the current runtime documents the schema and the parser validates it.
- Preserve user-facing workflow intent while replacing shell, path, and tool assumptions with runtime-neutral alternatives.

## Migration To Codex

When producing a Codex-compatible variant:

1. Rewrite frontmatter for Codex activation: concise `name` and front-loaded `description`.
2. Replace Claude-only installation paths with Codex skill discovery guidance.
3. Move Claude-specific behavior into `references/claude-skill-spec.md` or an explicit runtime branch.
4. Replace Bash-only commands with cross-platform branches.
5. Replace transcript parsing assumptions with an adapter contract and bounded input handling.
6. Validate the generated package with the target registry or Codex skill checks.

## Compatibility Finding Examples

- Blocker: `~/.claude/projects` is treated as the only transcript source in a skill that claims Codex compatibility.
- Blocker: optimizer instructions parse JSONL fields without schema probing.
- Important: `python3`, `which`, or `ls -t | head -1` are used without Windows alternatives.
- Suggestion: split Claude-specific examples into references so Codex users do not load them by default.
