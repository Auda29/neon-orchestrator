# Harness Dispatch Reference

Pick the first available backend. Never silently substitute unapproved models. Approved fallbacks only:
- **Refusal fallback (single step)**: when a `6.2` model refuses a legitimate task due to an apparent false-positive copyright or policy trigger (not a tool, auth, or context error), retry only that step with its predecessor at the same effort (`gpt-6.2-sol` → `gpt-6.1-sol`, `gpt-6.2-astra` → `gpt-6-astra`), then switch back to `6.2`.
- **Codex-unavailable / 0 % Codex fallback (Antigravity)**: when Codex is unavailable (disabled, missing, out of quota/rate-limited, or outage) or the user requests a Codex-free run, notify the user and use the Antigravity targets below (`gemini-4-neon` Implementer + `claude-opus-5-5` Reviewer, both `thought_level: "high"`). If `claude-opus-5-5` also hits a limit or is unavailable (e.g., Antigravity third-party limits), notify the user and use a fresh read-only `gemini-4-neon` (`thought_level: "high"`) reviewer instead.

## 1. T3 Code (`delegate_task`) — Antigravity, Claude Code, Codex

Call `orchestrator_capabilities` once per thread first. Always use `mode: "async"` (no polling) and a **new** `delegate_task` per review round (never `t3_thread_send`).

**Default Codex targets:**
- **Implementer (`gpt-6.2-sol`)** — `role: "implementation"`, `isolation: "shared"` (or `"worktree"` for independent parallel slices):
  ```json
  { "providerInstanceId": "codex", "model": "gpt-6.2-sol", "options": { "reasoningEffort": "xhigh" } }
  ```
  *(Use `"high"` only for small/routine slices.)*
- **Reviewer (`gpt-6.2-astra`)** — `role: "review"`, `isolation: "shared"`, instruct strictly read-only:
  ```json
  { "providerInstanceId": "codex", "model": "gpt-6.2-astra", "options": { "reasoningEffort": "high" } }
  ```

**Antigravity fallback targets (0 % Codex):**
- **Implementer (`gemini-4-neon`)** — `role: "implementation"`, `isolation: "shared"` (or `"worktree"` for independent parallel slices):
  ```json
  { "providerInstanceId": "antigravity", "model": "gemini-4-neon", "options": { "thought_level": "high" } }
  ```
- **Reviewer (`claude-opus-5-5`)** — `role: "review"`, `isolation: "shared"`, instruct strictly read-only:
  ```json
  { "providerInstanceId": "antigravity", "model": "claude-opus-5-5", "options": { "thought_level": "high" } }
  ```
  *(If `claude-opus-5-5` hits a limit or is unavailable — e.g., Antigravity third-party limits — notify the user and dispatch a fresh read-only `gemini-4-neon` reviewer with `{ "providerInstanceId": "antigravity", "model": "gemini-4-neon", "options": { "thought_level": "high" } }`.)*

*(If `T3_ACP_MCP_NODE` is set while MCP tools are absent, use T3 Code's `acp-mcp-call` fallback. Outside T3 Code, if neither Codex nor model-targeted Antigravity delegation is available, stop and escalate to the user.)*

## 2. Standalone Codex (`spawn_agent` or `codex exec`)

Use native `spawn_agent` if it supports specifying `gpt-6.2-sol` (`xhigh`, or `high` for small slices) and fresh read-only `gpt-6.2-astra` (`high`) agents. Otherwise use `codex exec` below.

## 3. Standalone CLI (`codex exec`) — Claude Code, Antigravity, Gemini CLI, Codex Fallback

Verify `command -v codex`, then dispatch fresh ephemeral runs:

```bash
# Implementer (use model_reasoning_effort="high" only for small/routine slices)
codex exec --ephemeral -m gpt-6.2-sol -c 'model_reasoning_effort="xhigh"' -s workspace-write -C "$PWD" - <<'EOF'
<Self-contained brief>
EOF

# Independent Reviewer (read-only enforced by sandbox)
codex exec --ephemeral -m gpt-6.2-astra -c 'model_reasoning_effort="high"' -s read-only -C "$PWD" - <<'EOF'
<Self-contained review brief>
EOF
```

*Tip: Review `git diff` yourself in parallel (background shell) or right before synchronous `codex exec` so you don't anchor on Astra's output.*
