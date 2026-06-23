# skill-optimize.rs Blueprint

Materialize this file as `skill-optimize.rs` inside a target Rust crate when implementing the deterministic optimizer.

```rust
pub struct RewritePlan {
    pub edits: Vec<RewriteEdit>,
}

pub struct RewriteEdit {
    pub path: String,
    pub reason: &'static str,
    pub replacement: String,
}

pub fn plan_skill_rewrite(skill_markdown: &str) -> RewritePlan {
    let mut edits = Vec::new();

    if skill_markdown.contains("~/.codex/skills") {
        edits.push(RewriteEdit {
            path: "SKILL.md".to_string(),
            reason: "Codex skill discovery path should not assume .codex/skills.",
            replacement: skill_markdown.replace("~/.codex/skills", "$HOME/.agents/skills"),
        });
    }

    if skill_markdown.contains("patch ") {
        edits.push(RewriteEdit {
            path: "SKILL.md".to_string(),
            reason: "Prefer git apply over GNU patch for portability.",
            replacement: skill_markdown.replace("patch ", "git apply "),
        });
    }

    RewritePlan { edits }
}
```
