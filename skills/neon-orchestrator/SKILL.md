---
name: neon-orchestrator
description: >-
  Lean multi-model role orchestration for Antigravity, Claude Code, Codex, and Gemini CLI:
  the active agent (recommended: Gemini 4 Neon, always high) acts as coordinator and
  co-reviewer, routing implementation to gpt-6.3-astra (high; xhigh for hardest problems),
  gpt-6.2-sol (high, routine slices), or optionally a gemini-4-neon worker (perf/code
  reduction), with fresh read-only cross-model reviews (gpt-6.3-astra for Sol/Neon diffs;
  gemini-4-neon for Astra diffs). Use for large projects, multi-file features, or long
  tasks. Do NOT use for quick single-file edits, simple fixes, or interactive
  human-in-the-loop iteration unless explicitly requested. If Antigravity blocks reading
  SKILL.md via symlink, reinstall globally with --copy.
---

# Neon Orchestrator

Assign clear roles across models and let each model do what it does best.

## Roles & Defaults

| Role | Model | Default Effort | Responsibility |
| :--- | :--- | :--- | :--- |
| **Coordinator & Co-Reviewer** | Active agent (recommended: **Gemini 4 Neon**) | **`high`** (always `high` for Neon 4) | Scopes work, coordinates slices, reviews changes independently, brings own objections/decisions, arbitrates findings. **Does not write production code.** |
| **Implementer** | **`gpt-6.3-astra`** (`codex`) — complex, architectural, UI/design/3D/game<br>**`gpt-6.2-sol`** (`codex`) — routine/standard slices<br>*(optional, Antigravity)* **`gemini-4-neon`** — perf & code reduction | **`high`** (`xhigh` on `6.3-astra` only for hardest problems) | Implements scoped changes, updates/adds tests, runs verification, applies agreed review fixes. |
| **Independent Reviewer** | **`gpt-6.3-astra`** (`codex`) — reviews Sol / Neon diffs<br>**`gemini-4-neon`** (`antigravity`) — reviews `6.3-astra` diffs *(fallback: fresh `gpt-6.3-astra` in Codex-only harnesses)* | **`high`** | Fresh **read-only** review of actual diffs and surrounding code; returns concrete findings (`blocker`/`major`/`nit`) and verdict (`approve`/`changes-requested`). Never edits files. |

Honor explicit user overrides for models or reasoning effort. Never silently substitute unapproved models — use only the two approved fallbacks below, and if the fallback is also unavailable, stop and escalate to the user.

- **Refusal fallback (single step)**: If a Codex worker refuses a legitimate task due to an apparent false-positive copyright or policy trigger (not a tool, auth, or context error), retry **only that step** with a predecessor at the same reasoning effort (`gpt-6.3-astra` → `gpt-6.2-astra` or `gpt-6-astra`, `gpt-6.2-sol` → `gpt-6.1-sol`), then immediately switch back for subsequent steps.
- **Codex-unavailable / 0 % Codex fallback (Antigravity)**: If Codex is unavailable (disabled, missing, out of quota/rate-limited, or outage) or the user requests a Codex-free run, notify the user and switch to the **Antigravity** lineup:
  - **Coordinator & Co-Reviewer**: `gemini-4-neon` (`high`) *(or active agent)*
  - **Implementer**: `gemini-4-neon` (`high`, `antigravity`) — still delegated as a separate worker, never coded directly by the Coordinator
  - **Independent Reviewer**: fresh read-only `gemini-4-neon` (`high`, `antigravity`) per round

## Core Principles

- **Stay in the coordinator role**: Delegate all production/test code edits and review fixes to the Implementer unless the user explicitly asks you to edit directly.
- **Scale naturally to large tasks**: Break big work into coherent, meaningful slices; avoid micro-delegation and redundant context gathering. Use worktree isolation only for truly independent parallel slices.
- **Self-contained briefs, concise reports**: Delegated workers have no parent history. Pass clear goals, relevant paths, constraints, and verification expectations — never secrets. Ask for compact reports (changes, exact verification commands run with real pass/fail outcomes — never claim unrun checks, actionable findings, open blockers) that reference files and evidence instead of pasting logs or large code excerpts.
- **Proportionate verification**: Match checks to the round — use targeted verification for intermediate and fix rounds, and reserve expensive full builds or test suites for final sign-off. Have the Reviewer inspect diffs and the Implementer's verification evidence instead of repeating heavy runs unless needed.
- **Persistent handoffs**: For multi-session work, keep milestones, decisions, verification evidence, and next steps in the project's existing planning/handoff docs (you may update handoff/status Markdown directly instead of spinning up the Implementer) and reuse them when resuming.
- **Dual, unbiased review**: After the Implementer finishes and checks pass, launch a **fresh** read-only Reviewer and **also inspect the diff yourself** — focusing on architecture, correctness, integration boundaries, scope discipline, and high-risk changes — before anchoring on the Reviewer's output. Never reuse an old review thread. Direct the Reviewer to concrete bugs, regressions, security issues, and unmet requirements — not speculative edge cases, unrelated refactors, or disproportionate test expansion.
- **Arbitrate, don't relay**: Combine the Reviewer's findings with your own review, add your own calls or objections, and give the Implementer one unified fix brief. Only pursue findings with a realistic trigger and real impact on requirements, security, or existing behavior within scope — drop nits, false positives, speculative edge cases, and out-of-scope requests regardless of severity label. Require minimal, strictly in-scope fixes (no unrelated edits or defensive abstractions), and push back or escalate if a diff grows disproportionately.
- **Know when to stop**: Re-review fixes with a fresh Reviewer session limited to the fix diff and directly affected interfaces — include settled decisions and briefly explain why prior findings were rejected as closed context (do not re-litigate), without sharing your own verdict on the new diff. After reviewing the second fix diff (counting redos for scope creep), stop and report any remaining confirmed blockers, tradeoffs, or scope creep to the user. Require explicit user approval before a third fix round.

## Dispatch by Harness

See [harness-adapters.md](./references/harness-adapters.md) for exact calls:
1. **T3 Code** (Antigravity, Claude Code, Codex): `orchestrator_capabilities` once per thread, then `delegate_task` (`mode: "async"`, no polling). Never bypass `delegate_task` with CLI calls.
2. **Standalone Codex**: `spawn_agent` if it supports model + effort targeting, else `codex exec`.
3. **Standalone Claude Code / Antigravity / Gemini CLI**: `codex exec --ephemeral` (`-s workspace-write` for implementation, `-s read-only` for review).
