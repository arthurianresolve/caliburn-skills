---
name: caliburn-tdd
description: >-
  Vertical-slice test-first workflow for Caliburn features, fixes, and regression coverage. Use when implementing behavior safely with red-green-refactor discipline, especially for bug fixes or high-risk runtime changes.
version: "0.1.0"
author: arthurianresolve
license: MIT
category: coding
tags:
  - Official
  - Featured
permissions:
  - file_read
  - shell_exec
---

# Caliburn TDD

Use this skill when the user wants a Caliburn feature, bug fix, or regression covered with test-first development. Favor one vertical behavior slice over broad refactors.

## Workflow

1. Identify the smallest externally visible behavior change.
2. Find the owning module, existing tests, factory wiring, and policy boundaries before editing.
3. Write or describe one failing test that proves the behavior gap.
4. Run the narrowest test command that should fail for the intended reason.
5. Implement the smallest production change that makes that test pass.
6. Run the same focused test until it passes.
7. Refactor only if the passing implementation is harder to understand than the surrounding code.
8. Widen validation only after the slice is green.

## Caliburn Rules

- Keep the slice small enough to review independently.
- Prefer existing traits, helpers, registry wiring, and policy checks over new abstractions.
- Do not add speculative config keys, feature flags, or compatibility layers without a concrete need.
- For user-facing CLI text, use the repository localization path rather than bare literals.
- For runtime, gateway, security, and tool execution paths, treat behavior changes as higher risk and add regression coverage.

## Test Selection

- Start with the nearest unit or integration test.
- Use package-level checks before workspace-wide checks when the slice is local.
- For slow or memory-sensitive paths, capture baseline and post-change evidence before broadening scope.
- If a test cannot be run, state why and name the exact command that should be run later.

## Output

Return:

1. Behavior slice.
2. Failing test or regression gap.
3. Production change.
4. Validation commands and results.
5. Follow-up risks, if any.
