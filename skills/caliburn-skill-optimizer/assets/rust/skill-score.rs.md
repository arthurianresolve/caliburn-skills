# skill-score.rs Blueprint

Materialize this file as `skill-score.rs` inside a target Rust crate when implementing the deterministic optimizer.

```rust
#[derive(Debug, Clone, Copy)]
pub struct SkillScores {
    pub trigger_quality: u8,
    pub token_efficiency: u8,
    pub activation_probability: u8,
    pub cross_agent_compatibility: u8,
    pub context_cost: u8,
}

impl SkillScores {
    pub fn average(self) -> f32 {
        let total = self.trigger_quality as u16
            + self.token_efficiency as u16
            + self.activation_probability as u16
            + self.cross_agent_compatibility as u16
            + self.context_cost as u16;
        total as f32 / 5.0
    }
}

pub fn score_skill(description: &str, body: &str, reference_count: usize) -> SkillScores {
    let trigger_quality = score_trigger_quality(description);
    let token_efficiency = if body.len() < 6_000 { 5 } else if body.len() < 12_000 { 3 } else { 1 };
    let activation_probability = if description.contains("Use when") || description.contains("when") { 4 } else { 2 };
    let cross_agent_compatibility = score_compatibility(body);
    let context_cost = if reference_count > 0 && body.len() < 8_000 { 5 } else { 3 };

    SkillScores {
        trigger_quality,
        token_efficiency,
        activation_probability,
        cross_agent_compatibility,
        context_cost,
    }
}

fn score_trigger_quality(description: &str) -> u8 {
    let has_task = ["audit", "score", "optimize", "migrate", "rewrite", "lint", "harden"]
        .iter()
        .any(|word| description.to_ascii_lowercase().contains(word));
    let has_runtime = ["Codex", "Claude", "CLI", "app", "IDE"]
        .iter()
        .any(|word| description.contains(word));

    match (has_task, has_runtime, description.len() <= 1024) {
        (true, true, true) => 5,
        (true, false, true) | (false, true, true) => 3,
        _ => 1,
    }
}

fn score_compatibility(body: &str) -> u8 {
    let has_windows = body.contains("PowerShell") || body.contains("Windows");
    let has_posix = body.contains("Linux") || body.contains("macOS") || body.contains("POSIX");
    let avoids_hardcoded_paths = !["~/.claude", "~/.codex", "~/Library", "/usr/bin"]
        .iter()
        .any(|needle| body.contains(needle));

    match (has_windows, has_posix, avoids_hardcoded_paths) {
        (true, true, true) => 5,
        (true, true, false) => 3,
        _ => 2,
    }
}
```
