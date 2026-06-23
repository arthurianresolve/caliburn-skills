# Skill Optimizer Scoring Model

Use this model when the user asks for an audit, score, optimization, migration, or enterprise readiness check.

## Score Axes

Score each axis from 0 to 5.

| Axis | 0-1 | 2-3 | 4-5 |
|---|---|---|---|
| Trigger quality | Vague, generic, or missing target tasks. | Names tasks but lacks boundaries or runtime terms. | Front-loads exact triggers, runtimes, and exclusions. |
| Token efficiency | Long body, duplicated references, broad examples. | Mostly focused but carries low-value prose. | Lean `SKILL.md`, progressive disclosure, compact examples. |
| Activation probability | Description unlikely to match user prompts. | Matches explicit invocations, weak implicit match. | Strong implicit and explicit match for realistic prompts. |
| Cross-agent compatibility | Hardcodes one agent, shell, OS, or transcript format. | Has partial branches but leaks runtime assumptions. | Separates Codex, Codex CLI, app, IDE, and Claude Code concerns. |
| Context cost | Loads large docs or examples by default. | Has references but routing is unclear. | Loads only task-relevant references and assets. |

## Enterprise Gates

Treat any failed gate as a blocker unless the user explicitly scopes the skill to a narrow internal runtime.

| Gate | Pass condition |
|---|---|
| Frontmatter | Required fields are valid for the target registry and `description` stays concise. |
| Runtime portability | Windows, Linux, macOS, and Debian/Raspberry Pi paths or commands are either supported or explicitly scoped out. |
| Rust-first determinism | Repeated scoring, linting, or migration work is specified as Rust tooling or a host-provided deterministic command. |
| Transcript neutrality | Transcript parsing is adapter-based, schema-probed, and bounded; no unverified Claude JSONL or Codex session schema assumptions. |
| Permission discipline | Requested permissions match actual behavior and avoid blocked write-and-execute or shell-and-network combinations. |
| Progressive disclosure | Long standards, scoring rubrics, templates, and examples are in references or assets, not always-loaded instructions. |
| Validation evidence | The report names exact checks run, skipped, or blocked. |

## Report Schema

Use this shape for machine-readable or appendix output:

```json
{
  "skill": "name",
  "target_runtimes": ["codex-cli", "codex-app", "claude-code"],
  "scores": {
    "trigger_quality": 0,
    "token_efficiency": 0,
    "activation_probability": 0,
    "cross_agent_compatibility": 0,
    "context_cost": 0
  },
  "gates": {
    "frontmatter": "pass",
    "runtime_portability": "pass",
    "rust_first_determinism": "pass",
    "transcript_neutrality": "pass",
    "permission_discipline": "pass",
    "progressive_disclosure": "pass",
    "validation_evidence": "pass"
  },
  "findings": [],
  "validation": []
}
```

## Severity

- Blocker: prevents correct activation, breaks a target runtime, violates registry policy, assumes a false transcript schema, or requests dangerous permissions.
- Important: materially increases context cost, reduces portability, or weakens validation evidence.
- Suggestion: improves wording, templates, examples, or maintainability without changing behavior.
