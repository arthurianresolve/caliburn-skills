# Caliburn Skills Index

Official skill registry for Caliburn. Skills are reusable agent instructions, workflows, and tool-use patterns packaged as Agent Skills-compatible directories.

This repository is inspired by `zeroclaw-labs/zeroclaw-skills`, but it is Caliburn-native: commands, examples, governance, and review expectations use Caliburn names and workflows.

## What We Audit

This registry is not a security boundary. CI validates structure and runs pattern-based scans for secrets, risky file shapes, suspicious content, and dangerous permission combinations. Passing CI means the package shape is acceptable for review, not that the skill is safe or correct for every runtime.

Before installing unfamiliar skills, run:

```bash
caliburn skills audit <name>
```

Then read the skill's `SKILL.md`.

## Trust Tiers

The `tags` field in `registry.json` carries the trust signal.

| Tag | Meaning |
|---|---|
| `Official` | Authored and maintained for Caliburn by this registry owner. |
| `Community` | Submitted by external contributors. Structure is checked, but runtime behavior is not guaranteed. |
| `Experimental` | Still evolving. Expect behavior, trigger wording, or permissions to change. |

## Install A Skill

```bash
caliburn skills install <skill-name>
```

Examples:

```bash
caliburn skills install caliburn-diagnose
caliburn skills install caliburn-tdd
caliburn skills install caliburn-simplify-review
```

## Repository Layout

```text
skills/<skill-name>/
  SKILL.md
  README.md
registry.json
```

`SKILL.md` is the canonical metadata and instruction file. It uses YAML frontmatter followed by Markdown instructions.

## Frontmatter

Required fields:

| Field | Requirement |
|---|---|
| `name` | Lowercase letters, numbers, and hyphens. Must match the folder name. Max 64 chars. |
| `description` | What the skill does and when to use it. Max 1024 chars. |
| `version` | Quoted semver string, for example `"0.1.0"`. |
| `author` | GitHub login or owning organization. |
| `license` | Accepted SPDX identifier. |
| `category` | One of the supported categories. |
| `tags` | YAML list containing a trust tier. |
| `permissions` | YAML list of requested capabilities, or `[]`. |

Example:

```markdown
---
name: my-skill
description: >-
  What this skill does and when Caliburn should use it.
version: "0.1.0"
author: arthurianresolve
license: MIT
category: tools
tags:
  - Community
permissions:
  - file_read
---

# My Skill

Instructions for the agent.
```

## Categories

| Category | Use |
|---|---|
| `agents` | Multi-agent orchestration and routing. |
| `coding` | Code implementation, review, testing, and diagnosis. |
| `research` | Web research, source synthesis, and RAG workflows. |
| `writing` | Documentation and content workflows. |
| `chat` | Messaging and channel workflows. |
| `security` | Security review, scanning, and incident response. |
| `data` | Data analysis, CSV, JSON, SQL, and reporting. |
| `devops` | CI, releases, operations, and infrastructure workflows. |
| `tools` | General utilities and git workflows. |

## Accepted Licenses

Accepted SPDX identifiers:

`MIT`, `Apache-2.0`, `CC-BY-4.0`, `CC-BY-SA-4.0`, `CC0-1.0`, `BSD-2-Clause`, `BSD-3-Clause`, `ISC`, `Unlicense`.

## Permissions

Request only what the skill actually needs.

| Permission | Meaning |
|---|---|
| `file_read` | Read local files. |
| `file_write` | Write or edit local files. |
| `shell_exec` | Run shell commands. |
| `web_search` | Search the web. |
| `web_fetch` | Fetch URLs. |
| `channel_slack` | Use Slack channel capabilities. |
| `channel_discord` | Use Discord channel capabilities. |
| `channel_telegram` | Use Telegram channel capabilities. |

Blocked combinations:

| Combination | Reason |
|---|---|
| `shell_exec` plus network permissions | Code execution plus data exfiltration risk. |
| `file_write` plus `shell_exec` | Write-and-execute risk. |

Risky combinations such as `file_read` plus network permissions require maintainer review.

## Contributing

1. Fork the repository.
2. Add `skills/<name>/SKILL.md` and `skills/<name>/README.md`.
3. Add a matching entry to `registry.json`.
4. Open a pull request.

CI validates the package shape, frontmatter, registry sync, file policy, content patterns, and permission combinations.

## Reporting A Malicious Skill

Open a GitHub issue titled `[security] <skill-name>` with the observed behavior, version, logs, and reproduction steps you can safely share. On confirmation, maintainers will remove the registry entry and archive the skill directory.

## License

MIT
