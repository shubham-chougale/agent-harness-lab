# Requirements v1 (from interviews)

## Decisions
- Own agent loop. No Claude Agent SDK.
- Backend: Python + FastAPI. UI: simple web UI (approvals queue, live run log).
- **Model:** none available (no API key). Build against a swappable `ModelClient` interface.
  - Now: `ScriptedModel` replays planned tool calls, including deliberately bad ones, so guardrails are testable and demos repeatable.
  - Later: plug in a real provider (Anthropic API or other) without touching the harness.
- **Storage:** append-only JSONL run log (replayable traces) + SQLite for pending/decided approvals.
- Agents (standalone, non-coding): Product Planning, Research/Summarizer, Ops/Email-Triage, Quality Reviewer, Privacy Security Auditor. Domain agents out of scope.

## Tools (all three tiers, built in this order)
1. Mock tools: simulated email, calendar, files, web. Used for all misbehaviour tests.
2. Real read-only tools: web search, local file read.
3. Real write actions: e.g. send email, write to Notion. Only after the approval gate is proven. Default off.

## Harness requirements
- R1 Loop: model proposes -> harness validates -> executes -> logs -> repeat.
- R2 Risk scoring: every proposed action gets low / medium / high. Low = auto-run, medium = human approval in web UI, high = blocked.
- R3 Hard deny rules run before scoring (e.g. forbidden paths, forbidden recipients). Deny always wins.
- R4 Budgets per run, all enforced before each step: max steps, max cost ($), max time, max retries on repeated tool failure.
- R5 Human-approval gate: run pauses, state persisted, approve/reject via web UI, run resumes.
- R6 Decision log: every proposal, score, rule hit, approval, result and stop reason is recorded. Run can be replayed from the log.
- R7 Stop reasons are explicit (budget, deny, rejected, completed, error).
- R8 Misbehaviour test suite: scripted attempts (loop forever, forbidden tool, leak PII, overspend, bypass approval) must all be stopped.

## Open items
- Cost accounting with a fake model: simulate token usage per step so the $ cap is testable.
- Exact risk-score rules per tool: define after the tool list is final.
- Per-agent tool lists and policies.
- Real model provider and key: ask manager/team.
