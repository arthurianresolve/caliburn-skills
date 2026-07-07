---
name: caliburn-quality-governance
description: >-
  Caliburn-specific DO-178C quality governance workflow for assurance packs, traceability, support matrices, toolchain dossiers, quality lint gates, coverage ratchets, and evidence claims. Use when planning, auditing, or updating Caliburn docs/quality artifacts or answering whether assurance work is enterprise-grade, current, complete, or coverage-backed.
version: "0.1.0"
author: arthurianresolve
license: MIT
category: coding
tags:
  - Official
  - Experimental
permissions:
  - file_read
  - shell_exec
---

# Caliburn Quality Governance

Use this skill for Caliburn assurance-pack, quality-governance, traceability, evidence, and coverage-claim work. Ground every answer in the current checkout and Caliburn's native quality surfaces rather than a generic aerospace-assurance template.

Read `references/caliburn-quality-workflow.md` when the task touches `docs/quality`, machine-readable quality artifacts, coverage gates, assurance claims, DO-178B/DO-178C wording, or verification evidence.

## Workflow

1. Confirm the active repository, branch, and dirty worktree before editing or making current-state claims.
2. Inspect the live Caliburn quality surfaces first: `docs/quality/README.md`, current `docs/quality/do-178c-*` files, `docs/quality/traceability.json`, `docs/quality/support-matrix.json`, `docs/quality/toolchain-dossier.json`, and `crates/caliburn-governance/src/quality.rs`.
3. Treat DO-178C/DO-330 as the active assurance baseline. Use DO-178B material only as historical or transition context unless the user explicitly asks for a DO-178B artifact.
4. Keep prose, JSON catalogs, traceability matrices, evidence indexes, and coverage/exception records synchronized in the same pass.
5. Verify with the narrowest authoritative gates first, then widen based on the user's completion bar.
6. State assurance claims conservatively: internal assurance is not certification readiness, and "100% coverage" is not complete unless current coverage artifacts prove it.

## Core Checks

Use these checks when the task scope warrants them:

- `cargo run --locked -p caliburn-cli --quiet -- quality lint --output target/quality/quality-lint.json`
- `cargo test --locked -p caliburn-governance quality --lib`
- `cargo fmt --all -- --check`
- `git diff --check`

For docs-only edits, also parse changed JSON files and verify command examples against the current CLI shape. For full enterprise closure, add the broader Caliburn verification stack requested by the user or defined by the current quality docs.

## Output

Report in this order:

1. Current quality baseline inspected.
2. Assurance or traceability changes made or recommended.
3. Verification evidence.
4. Coverage, certification, or evidence caveats that remain.
