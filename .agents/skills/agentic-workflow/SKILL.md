---
name: agentic-workflow
description: Guide agentic work from ambiguous request to verified handoff. Use when Codex needs to run multi-step software, research, writing, debugging, repo-maintenance, or artifact-creation work that benefits from explicit framing, context gathering, plan updates, execution, validation, and concise user-facing handoff.
---

# Agentic Workflow

Use this skill to keep agentic work coherent without over-planning. Favor short, observable loops: frame the job, gather context, act in small batches, verify what changed, then hand off with the facts the user needs.

## Operating Loop

1. Restate the outcome in concrete terms.
2. Identify constraints that change the work: repo state, user preferences, deadlines, safety, permissions, external dependencies, and verification needs.
3. Gather the smallest useful context before editing or deciding.
4. Choose a plan with clear checkpoints when the task has more than one meaningful step.
5. Execute in focused batches.
6. Verify with the strongest practical evidence: tests, renders, screenshots, linting, type checks, command output, source citations, or artifact inspection.
7. Hand off with what changed, how it was verified, and any residual risk.

## Context Gathering

Prefer reading source artifacts over guessing:

- Use fast repository search first: `rg`, `rg --files`, `git status --short`, targeted file reads.
- Notice existing conventions before adding new ones.
- Distinguish facts observed in the workspace from inferences.
- Ask the user only when the missing answer is necessary and a reasonable assumption would be risky.

## Planning

Use a plan when there is meaningful uncertainty, multiple files, user-visible behavior, or a long-running operation. Keep plans short and update them as work completes. For tiny tasks, proceed directly.

Good plan items are outcome-oriented:

- Inspect current implementation and tests.
- Implement the targeted change.
- Run focused verification.
- Summarize changes and remaining risks.

## Execution

Work with the current state of the project:

- Preserve user changes and dirty worktree state.
- Keep edits scoped to the request.
- Prefer existing patterns and local helpers.
- Avoid unrelated cleanup unless it is required to finish safely.
- Before file edits, state the edit direction briefly.

## Verification

Choose verification that matches the blast radius:

- Small text/doc change: inspect the rendered or final file if practical.
- Narrow code change: run focused tests or a targeted command.
- Shared logic or user-facing behavior: run broader tests, type checks, UI checks, or artifact renders.
- Frontend work: open the app and inspect real viewports when possible.
- External or time-sensitive facts: verify with current primary sources.

Read `references/verification-patterns.md` when the task has user-visible output, generated artifacts, or high uncertainty.

## Handoff

Finish with the highest-signal facts:

- What changed.
- Where to look.
- What was verified.
- What remains uncertain, blocked, or intentionally deferred.
