# Caliburn Quality Workflow

## Triggered Scope

Use this reference for Caliburn work involving:

- `docs/quality/*` assurance packs, evidence indexes, requirements catalogs, traceability matrices, transition assessments, coverage reports, and exception logs.
- Machine-readable quality artifacts: `traceability.json`, `support-matrix.json`, `toolchain-dossier.json`, coverage ratchets, and generated quality outputs.
- Commands or claims involving `quality lint`, DO-178B, DO-178C, DO-330, internal assurance, enterprise-grade readiness, certification posture, or full-workspace coverage.

## Evidence Surfaces

Start from current-tree truth. Inspect only what the task needs, usually in this order:

1. `git status --short --branch`
2. `docs/quality/README.md`
3. `docs/quality/do-178c-assurance-plan.md`
4. `docs/quality/do-178c-requirements-catalog.md`
5. `docs/quality/do-178c-traceability-matrix.md`
6. `docs/quality/do-178c-evidence-index.md`
7. `docs/quality/do-178c-coverage-and-exceptions.md`
8. `docs/quality/do-178c-transition-assessment.md`
9. `docs/quality/traceability.json`
10. `docs/quality/support-matrix.json`
11. `docs/quality/toolchain-dossier.json`
12. `crates/caliburn-governance/src/quality.rs`

For broader verification context, inspect `README.md`, `docs/OPERATIONS.md`, `docs/V1_ADOPTION.md`, and `.github/workflows/ci.yml`.

## Baseline Rules

- Default to internal assurance, whole-workspace scope, and mixed rigor when the user asks for a DO-178-style Caliburn plan and has not specified certification prep.
- Treat DO-178C/DO-330 as the active baseline when current files already use DO-178C naming.
- Treat FAA DO-178B/C differences material as a transition checklist only, not as a substitute for DO-178C or DO-330.
- Do not overclaim certification readiness, DAL compliance, MC/DC completion, or 100% coverage without current checked-in evidence.
- Preserve unrelated dirty files. In prior work, `docs/db-mem-retreave/*` was unrelated and should not be swept into quality edits without an explicit request.

## Change Pattern

When changing assurance or quality content:

1. Identify the authoritative owner file for the claim.
2. Update prose and machine-readable artifacts together.
3. Keep requirement IDs stable unless the user asks for a new requirement.
4. If adding a requirement, update the requirements catalog, traceability matrix, evidence index, and `traceability.json` in the same pass.
5. Ensure evidence commands match the current CLI. `caliburn capabilities` emits JSON artifacts with `--output`; do not invent `--json`.
6. Make coverage exceptions explicit instead of hiding them in optimistic prose.
7. Prefer targeted alignment over rewrites when the existing DO-178C pack is mostly correct.

`CAL-ASR-010` is the known retained life-cycle evidence control requirement. Use it as the retrieval handle for data category, retention/archive path, baseline commit, type-design relevance/internal non-claim, retrieval method, and revalidation trigger.

## Verification

Use the smallest checks that prove the changed surface, then widen for enterprise-grade requests:

```powershell
cargo run --locked -p caliburn-cli --quiet -- quality lint --output target/quality/quality-lint.json
cargo test --locked -p caliburn-governance quality --lib
cargo fmt --all -- --check
git diff --check
```

For JSON edits, parse every changed JSON artifact. In PowerShell, use explicit loops and `ConvertFrom-Json` or a short native script instead of POSIX-style command chaining.

For long Cargo commands with logs, use `Start-Process -Wait -PassThru` with separate stdout and stderr redirects, then exit with `$p.ExitCode`.

## Common Pitfalls

- Stale DO-178B wording remains after the repo moved to DO-178C: inspect the active quality catalog and transition assessment first, then align the live baseline.
- Coverage request becomes an overclaim: report the exact coverage evidence and open exceptions, even when the user asked for "100% coverage".
- Prose changes but `traceability.json`, `support-matrix.json`, or `toolchain-dossier.json` does not change: run `quality lint` and fix drift.
- PowerShell glob checks such as `docs\quality\do-178b-*.md` can behave unexpectedly; scan the directory path directly.
- CLI command examples can stale quickly; verify command shape before writing evidence-index commands.

## Close-Out

Final responses should name the inspected baseline, list changed quality artifacts, state the commands that passed or failed, and call out any remaining assurance or coverage caveats plainly.
