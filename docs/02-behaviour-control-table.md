# Behaviour -> control table (draft v1)

| Behaviour we want | Harness mechanism | Notes |
|---|---|---|
| Stop after N steps | Turn cap (`max_turns` / own loop counter) | Exact in own loop |
| Stop after $X | Budget cap (`max_budget_usd` / read `usage` per call) | SDK estimate can overshoot |
| Agent may only use approved tools | Tool allowlist + deny rules | Deny always wins |
| Never touch sensitive data (e.g. .env, customer PII) | Deny rule + PreToolUse hook | Hook holds even in bypass mode |
| Ask a human before risky/irreversible action (send email, spend) | Approval gate (`can_use_tool` / defer / own pause-and-resume) | Shown in web UI |
| Low-risk actions run automatically, high-risk ask | Risk-scored policy in hook/gate | Our idea #3 |
| Block bad inputs/outputs (PII leak, secrets) | PreToolUse/PostToolUse validator hook | Privacy Security Auditor logic |
| Rewrite an unsafe action instead of blocking | Hook `updatedInput` | e.g. redact fields |
| Every decision is auditable | Decision log (hook -> append-only JSONL) + session transcript | Replayable traces, idea #4 |
| Keep key instructions after long runs | CLAUDE.md/system prompt re-injection, PreCompact archive | Compaction can drop detail |
| Limit what a subagent can do | Per-subagent tools, permission mode, max turns | |
| Agent can't loop forever on failure | Max retries + error-subtype handling | |
| Tighten limits after a failure | Harness adjusts caps/mode from failure log | Idea #5 |
| Check outputs for quality before delivery | Quality Reviewer as a post-step validator | |
| Reproducible config across envs | Explicit `setting_sources`, managed settings | |

To refine in prototype: add a "tested? Y/N" column once each control is exercised against a misbehaviour attempt.
