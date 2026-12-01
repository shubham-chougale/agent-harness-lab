# Agent Harness Lab

Exploring how an agent's behaviour is controlled by the code around the model (the harness) - loop, tools, permissions, context/memory, hooks/guardrails, evals, human approval - not just by prompts.

Goal: build a reusable harness and small **non-coding** agents on top of it, so we control what each agent may do, sees, and when it must stop.

Status: repo created. Scope and research plan pending (interview in progress).

## Scope (from interview)
- First agents: Product Planning Agent, Research/Summarizer Agent, Ops/Email-Triage Agent, plus a review agent and a security agent (names below, TBC). Domain agents (Healthcare/Banking) are out of scope here - separate track.
- Foundation: DECIDED - own agent loop on Anthropic API + FastAPI. No Claude Agent SDK.
- Priority: learning + manager deliverables (notes, behaviour-control table, prototype + demo, ideas list).
- Interface: FastAPI + simple web UI (approvals and decision logs visible in browser).

## Agent roster (decided)
Standalone, non-coding agents, each controlled by the shared harness:
1. Product Planning Agent
2. Research/Summarizer Agent
3. Ops/Email-Triage Agent
4. Quality Reviewer - reviews documents/plans for gaps and contradictions
5. Privacy Security Auditor - checks text/policies/outputs for privacy and security risks


## Update
- No model API available: build on a swappable ModelClient with a ScriptedModel first. See docs/03-requirements.md.
- Storage: JSONL run log + SQLite approvals.
