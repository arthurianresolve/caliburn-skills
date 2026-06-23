# Rust Optimizer Blueprint

Use this blueprint when the user asks to implement or package a deterministic optimizer binary. Keep generated Rust code in the target project, not in this registry package.

## Command Surface

Recommended binary name: `skill-optimizer`.

```text
skill-optimizer lint <skill-dir> [--target codex|claude-code|caliburn|multi]
skill-optimizer score <skill-dir> [--json]
skill-optimizer optimize <skill-dir> [--dry-run|--write]
skill-optimizer migrate-codex <skill-dir> --output <dir>
skill-optimizer migrate-claude <skill-dir> --output <dir>
```

## Crate Shape

```text
crates/skill-optimizer/
  Cargo.toml
  src/
    main.rs
    frontmatter.rs
    lint.rs
    score.rs
    optimize.rs
    runtime.rs
    report.rs
```

## Modules

| Module | Responsibility |
|---|---|
| `frontmatter` | Parse YAML frontmatter, preserve body text, and report schema-specific errors. |
| `lint` | Detect hardcoded paths, shell-only commands, transcript assumptions, broad permissions, and overloaded `SKILL.md` bodies. |
| `score` | Emit the five-axis scorecard and enterprise gate results. |
| `optimize` | Produce a diff or rewrite plan; only write with explicit `--write`. |
| `runtime` | Model Codex, Codex CLI, Codex app, Codex IDE, Claude Code, and Caliburn registry constraints. |
| `report` | Emit Markdown and JSON reports with stable field names. |

## Rust Dependencies

Prefer small, audited dependencies:

| Need | Candidate |
|---|---|
| CLI parser | `clap` |
| YAML | `serde_yaml` or `yaml-rust2` |
| JSON | `serde_json` |
| Markdown scanning | `pulldown-cmark` when structural parsing is needed |
| Glob/path walking | `ignore` |
| Diagnostics | `miette` or plain structured errors |

Pin dependency choices to the target repository's policy. In Caliburn, prefer workspace-native error, path, and report conventions before adding new crates.

## Analyzer Rules

Implement these as deterministic lints:

- `trigger-description-too-generic`
- `description-missing-target-runtime`
- `skill-body-too-large`
- `reference-mentioned-but-missing`
- `hardcoded-agent-home-path`
- `unix-only-command-without-branch`
- `powershell-hostile-command-sequencing`
- `gnu-patch-required`
- `transcript-schema-assumed`
- `blocked-permission-combination`
- `openai-yaml-default-prompt-missing-skill`

## Validation

Use the target repository's checks first. For a Rust implementation, prefer:

```bash
cargo fmt --all -- --check
cargo test --workspace
cargo clippy --workspace --all-targets --all-features -- -D warnings
cargo deny check
```

Run narrower package-level checks when the optimizer crate is local and the workspace is large.
