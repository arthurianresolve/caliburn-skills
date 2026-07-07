# Caliburn Quality Governance

Caliburn-native workflow for DO-178C-style assurance packs, traceability artifacts, quality lint gates, and evidence-backed coverage claims.

## Install

```bash
caliburn skills install caliburn-quality-governance
```

## Permissions

| Permission | Why |
|---|---|
| `file_read` | Inspect Caliburn quality docs, JSON artifacts, governance code, and workflow definitions. |
| `shell_exec` | Run quality lint, targeted governance tests, formatting checks, JSON parsing, and diff checks. |

The skill does not request registry `file_write`; apply edits only when the active agent host and user request explicitly allow mutation.

## Example

Use this skill when asking:

```text
Audit Caliburn's DO-178C assurance pack and tell me whether the current tree is enterprise-grade and coverage-backed.
```

## Package

```text
caliburn-quality-governance/
  SKILL.md
  README.md
  agents/openai.yaml
  references/caliburn-quality-workflow.md
```
