---
name: example-codex-skill
description: >-
  Explain exactly when Codex should use this skill. Front-load target tasks, file types, and runtime terms so implicit invocation works in Codex CLI, app, and IDE.
---

# Example Codex Skill

Use this skill for one focused workflow. Keep the main instructions short and route longer standards, examples, or schemas to `references/`.

## Workflow

1. Identify the target artifact and user intent.
2. Read only the files or references needed for the current task.
3. Apply the smallest safe workflow for the request.
4. Validate with the nearest available check.
5. Report changes, validation, and residual risk.

## References

- Read `references/<topic>.md` only when that topic is relevant.
