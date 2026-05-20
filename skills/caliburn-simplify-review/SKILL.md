---
name: caliburn-simplify-review
description: >-
  Caliburn-specific simplify preflight for architecture fit, reuse, known pitfalls, and avoidable complexity. Use before commit, PR creation, or maintainer review when a Caliburn change may be simpler or safer.
version: "0.1.0"
author: arthurianresolve
license: MIT
category: coding
tags:
  - Official
permissions:
  - file_read
---

# Caliburn Simplify Review

Use this skill as a Caliburn-specific simplify preflight. It is not a full code review replacement. It answers narrower questions about whether a change fits Caliburn architecture, avoids known project traps, and can be made simpler without changing behavior.

Default to read-only review. Do not edit files, post comments, create commits, or mutate project state unless the user explicitly asks for that action.

## Start

Identify the review target from the user request, diff, file list, branch, PR, or pasted patch. Then read the smallest relevant context:

1. Repository instructions such as `AGENTS.md` when present.
2. Changed files and adjacent tests.
3. Trait definitions, factories, config schema, and policy boundaries touched by the change.
4. Maintainer docs only when they directly govern the target.

## Review Passes

Run these passes and merge duplicate findings.

### Reuse And Architecture

Check whether the change duplicates existing behavior, bypasses Caliburn traits or factory wiring, adds speculative abstractions, or crosses crate boundaries without a reason.

### Correctness And Quality

Check for stale names, call-site mismatches, empty-versus-absent mistakes, persistence round-trip gaps, localization misses, missing tests, and behavior that only works in one channel or runtime mode.

### Efficiency And Simplicity

Check whether the code allocates, clones, blocks, synchronizes, or validates more than needed. Prefer small direct changes over new frameworks or helpers unless reuse is clear.

## Severity

- Blocker: likely bug, security issue, data loss, broken public claim, or reviewer-blocking problem.
- Important: should be fixed before merge when practical.
- Suggestion: optional simplification or polish.

## Output

Lead with findings ordered by severity. Each finding should include a file and line reference when possible, explain why it matters, and give a concrete fix direction.

If no issues are found, say that clearly and list any remaining validation gaps.
