# skill-lint.rs Blueprint

Materialize this file as `skill-lint.rs` inside a target Rust crate when implementing the deterministic optimizer.

```rust
use std::path::Path;

pub struct LintFinding {
    pub code: &'static str,
    pub severity: &'static str,
    pub message: String,
}

pub fn lint_skill(skill_dir: &Path, skill_markdown: &str) -> Vec<LintFinding> {
    let mut findings = Vec::new();

    for (needle, code) in [
        ("~/.claude", "hardcoded-claude-home"),
        ("~/.codex", "hardcoded-codex-home"),
        ("~/Library", "hardcoded-macos-library"),
        ("/usr/bin", "hardcoded-system-bin"),
        ("python3", "python3-without-fallback"),
        ("which ", "which-without-windows-branch"),
        ("ls -t", "posix-latest-file-command"),
        ("head -1", "posix-head-command"),
        ("patch ", "gnu-patch-required"),
    ] {
        if skill_markdown.contains(needle) {
            findings.push(LintFinding {
                code,
                severity: "important",
                message: format!("Review `{needle}` for runtime portability in {}", skill_dir.display()),
            });
        }
    }

    if skill_markdown.contains("JSONL") && skill_markdown.contains("transcript") {
        findings.push(LintFinding {
            code: "transcript-schema-assumed",
            severity: "blocker",
            message: "Transcript parsing must be adapter-based and schema-probed.".to_string(),
        });
    }

    findings
}
```
