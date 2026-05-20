---
name: caliburn-diagnose
description: >-
  Caliburn-native diagnosis loop for failures, regressions, crashes, flaky tests, and performance regressions. Use when debugging why a Caliburn build, test, service, runtime behavior, or integration failed.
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

# Caliburn Diagnose

Use this skill when the user asks to debug, diagnose, investigate, root-cause, or explain a Caliburn failure. The goal is a verified cause, not a plausible story.

## Diagnosis Loop

1. Reproduce or pin the observed failure with the smallest command, log slice, or test case available.
2. Read the nearest code, test, configuration, and recent diff before forming a fix hypothesis.
3. State the current evidence and separate direct observations from inferences.
4. Narrow the fault to a specific boundary, state transition, data contract, or external dependency.
5. Add temporary instrumentation only when existing evidence is insufficient, and remove it before finalizing code.
6. Propose or implement the smallest fix that addresses the verified cause.
7. Add or identify regression coverage that fails without the fix and passes with it.
8. Report the validation that was run and any residual uncertainty.

## Caliburn Grounding

- Current code and fresh measurements outrank docs, memory, and intuition.
- If docs contradict code or measurements, treat the docs as stale and call that out.
- For runtime, gateway, security, skills, and tool execution paths, inspect the policy boundary before changing behavior.
- For hot paths or slow tests, measure wall time and RSS before and after widening scope.
- On constrained hosts such as a Pi 5 with 8 GB RAM, keep validation sequential unless parallel lanes are already known to be low-RSS and independent.

## Safety

- Do not apply a speculative fix before identifying the fault boundary.
- Do not hide a flaky or infrastructure-blocked result as a code pass.
- Do not weaken security, path, approval, or permission checks to make a test pass.
- Do not skip a failing check unless you explain the blocker and the next verification step.

## Output

Return findings in this order:

1. Observed failure.
2. Root cause, with file or log references when available.
3. Fix direction or implemented fix.
4. Regression coverage.
5. Validation evidence and remaining risks.
