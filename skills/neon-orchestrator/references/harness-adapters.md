# Harness Dispatch Reference

Pick the first available backend. Never silently substitute unapproved models. Approved fallbacks only:
- **Refusal fallback (single step)**: when a Codex worker refuses a legitimate task due to an apparent false-positive copyright or policy trigger (not a tool, auth, or context error), retry only that step with a predecessor at the same effort (`gpt-6.3-astra` → `gpt-6.2-astra` or `gpt-6-astra`, `gpt-6.2-sol` → `gpt-6.1-sol`), then switch back.
- **Codex-unavailable / 0 % Codex fallback (Antigravity)**: when Codex is unavailable (disabled, missing, out of quota/rate-limited, or outage) or the user requests a Codex-free run, notify the user and use `gemini-4-neon` (`thought_level: "high"`, `antigravity`) for both a separate Implementer worker and a fresh read-only Reviewer.

## 1. T3 Code (`delegate_task`) — Antigravity, Claude Code, Codex

Call `orchestrator_capabilities` once per thread first. Always use `mode: "async"` (no polling) and a **new** `delegate_task` per review round (never `t3_thread_send`).

**Implementer targets** (`role: "implementation"`, `isolation: "shared"` or `"worktree"` for independent parallel slices):
- **Complex / architectural / UI / design / 3D / game (`gpt-6.3-astra`)**:
  ```json
  { "providerInstanceId": "codex", "model": "gpt-6.3-astra", "options": { "reasoningEffort": "high" } }
  ```
  *(Use `"xhigh"` only for the hardest problems.)*
- **Routine / standard slices (`gpt-6.2-sol`)**:
  ```json
  { "providerInstanceId": "codex", "model": "gpt-6.2-sol", "options": { "reasoningEffort": "high" } }
  ```
- **Optional — perf & code reduction, or 0 % Codex fallback (`gemini-4-neon`)**:
  ```json
  { "providerInstanceId": "antigravity", "model": "gemini-4-neon", "options": { "thought_level": "high" } }
  ```

**Independent Reviewer targets** (`role: "review"`, `isolation: "shared"`, instruct strictly read-only):
- **Reviewing `gpt-6.2-sol` or `gemini-4-neon` diffs (`gpt-6.3-astra`)**:
  ```json
  { "providerInstanceId": "codex", "model": "gpt-6.3-astra", "options": { "reasoningEffort": "high" } }
  ```
- **Reviewing `gpt-6.3-astra` diffs, or 0 % Codex fallback (`gemini-4-neon`)**:
  ```json
  { "providerInstanceId": "antigravity", "model": "gemini-4-neon", "options": { "thought_level": "high" } }
  ```
  *(If Antigravity delegation is unavailable, fall back to a fresh read-only `gpt-6.3-astra` (`high`) review.)*

*(If `T3_ACP_MCP_NODE` is set while MCP tools are absent, use T3 Code's `acp-mcp-call` fallback. Outside T3 Code, if neither Codex nor model-targeted Antigravity delegation is available, stop and escalate to the user.)*

## 2. Standalone Codex (`spawn_agent` or `codex exec`)

Use native `spawn_agent` if it supports specifying `gpt-6.3-astra` (`high`; `xhigh` for hardest problems) and `gpt-6.2-sol` (`high`, routine slices) for implementation, plus fresh read-only `gpt-6.3-astra` (`high`) reviews (when Antigravity delegation is unavailable). Otherwise use `codex exec` below.

## 3. Standalone CLI (`codex exec`) — Claude Code, Antigravity, Gemini CLI, Codex Fallback

Verify `command -v codex`, then dispatch fresh ephemeral runs:

```bash
# Implementer — complex / UI / 3D / game (use "xhigh" only for hardest problems)
codex exec --ephemeral -m gpt-6.3-astra -c 'model_reasoning_effort="high"' -s workspace-write -C "$PWD" - <<'EOF'
<Self-contained brief>
EOF

# Implementer — routine / standard slices
codex exec --ephemeral -m gpt-6.2-sol -c 'model_reasoning_effort="high"' -s workspace-write -C "$PWD" - <<'EOF'
<Self-contained brief>
EOF

# Independent Reviewer (read-only enforced by sandbox; Codex-only fallback for Astra diffs)
codex exec --ephemeral -m gpt-6.3-astra -c 'model_reasoning_effort="high"' -s read-only -C "$PWD" - <<'EOF'
<Self-contained review brief>
EOF
```

*Tip: Review `git diff` yourself in parallel (background shell) or right before synchronous `codex exec` so you don't anchor on the Reviewer's output.*
