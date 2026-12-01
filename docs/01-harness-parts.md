# Harness parts: notes (Claude Code + Python Agent SDK)
Model decides what to do. Harness decides what it may do, what it sees, when it stops.

## 1. Agent loop and stop conditions
- Loop: reason -> call tool -> get result -> repeat. A turn with no tool call ends it.
- Controls: `max_turns`, `max_budget_usd`, `effort`.
- Outcome in `ResultMessage.subtype`: `success`, `error_max_turns`, `error_max_budget_usd`, `error_during_execution`.
- Caveat: budget is a client-side estimate and can overshoot by one response (plus running subagents). `max_turns` counts the final text-only turn.

## 2. Tool permissions
Evaluation order (SDK): hooks -> deny rules -> ask rules -> permission mode -> allow rules -> `can_use_tool` callback.
- Rule syntax: `Tool(specifier)`, e.g. `Read(./.env)`, `mcp__server__*`.
- Modes: `default`, `acceptEdits`, `plan`, `auto`, `dontAsk`, `bypassPermissions`.
- Gotchas: deny cannot be overridden by allow; `allowed_tools` does not restrict `bypassPermissions`; calls auto-approved never reach `can_use_tool`; Bash string rules are not a security boundary.
- Human approval: `can_use_tool` callback can await a web UI decision; a PreToolUse hook can return `defer` to pause and resume later.

## 3. Hooks
- Events: PreToolUse, PostToolUse, PostToolUseFailure, PermissionRequest, UserPromptSubmit, Stop, SubagentStart/Stop, PreCompact, Notification. (Python SDK lacks SessionStart/End, PostCompact, PermissionDenied and some others.)
- Command hooks: exit 0 = ok, exit 2 = block (PreToolUse blocks the call). JSON output can set `permissionDecision` (allow/deny/ask/defer), `updatedInput`, `additionalContext`.
- Key property: a hook `deny` holds even under `bypassPermissions`. Hooks are the strongest enforcement point.

## 4. Subagents
- Fresh context, only final report returns to parent. Per-agent: tools allow/deny, model, permission mode, max turns, scoped MCP/hooks.
- Spend counts toward parent budget. Nesting limited (default 3).

## 5. Context and compaction
- Old history is summarized near the limit (`compact_boundary` message). CLAUDE.md is re-injected; conversation detail may be lost.
- Controls: instructions in CLAUDE.md, PreCompact hook to archive transcript, delegate big reads to subagents. No SDK option for a token cap or compaction threshold found.

## 6. Skills and MCP
- Skills: `SKILL.md` folders, loaded via `setting_sources`; `skills` option limits what the model can invoke.
- MCP: tools named `mcp__<server>__<tool>`; allow/deny work per tool. SDK does not do interactive OAuth.

## 7. Settings and approval modes
- Precedence: managed > `--settings` > local > project > user. allow/ask/deny lists merge.
- SDK: set `setting_sources` explicitly (`[]` = reproducible, no filesystem settings).

## What the SDK cannot control
Model reasoning and tool choice; exact dollar cap; Bash-by-pattern security; MCP OAuth flow; compaction summary content; Claude Code's built-in system prompt (can only append/replace).

## Foundation comparison (needs our decision)
| Need | Agent SDK | Own loop (API + FastAPI) |
|---|---|---|
| Rule guardrails | Strong, declarative (rules + hooks) | Full control, more code |
| Step/cost budget | Estimated, may overshoot | Exact (read `usage` each call) |
| Web approval gate | Doable (`can_use_tool` + future, or `defer`) | Natural (pause, persist, POST to resume) |
| Decision log | Hooks + JSONL transcripts | Own schema, full detail |
| Non-coding agents | Must disable built-in coding tools | Clean, domain tools only |
| Hosting | Claude Code process per session | Just FastAPI |

Researcher's lean: own loop for our needs; SDK if we want loop/compaction/subagents for free. A middle option, the API Tool Runner, was not verified.

## Docs
agent-sdk/agent-loop, permissions, hooks, subagents, user-input, sessions, python; plus hooks.md, settings.md, permission-modes.md, sub-agents.md, context-window.md under https://code.claude.com/docs/en/
