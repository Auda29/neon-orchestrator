<img src="assets/icon.svg" width="64" height="64" alt="neon-orchestrator icon">

# neon-orchestrator

A lean, cross-harness Agent Skill for **Antigravity**, **Claude Code**, **Codex**, and **Gemini CLI** that defines a clear three-role orchestration setup — intentionally lightweight so strong models stay flexible on large projects and long tasks.

## Roles & Defaults

| Role | Model | Default Effort | Scope |
| :--- | :--- | :--- | :--- |
| **Coordinator & Co-Reviewer** | Active agent (recommended: **Gemini 4 Neon**) | **`high`** (always `high` for Neon 4) | Coordinates, reviews independently, arbitrates findings, makes decisions — no direct production coding |
| **Implementer** | **`gpt-6.3-astra`** (`codex`) — complex, architectural, UI/design/3D/game<br>**`gpt-6.2-sol`** (`codex`) — routine/standard slices<br>*(optional, Antigravity)* **`gemini-4-neon`** — perf & code reduction | **`high`** (`xhigh` on `6.3-astra` only for hardest problems) | Implementation, tests, verification, agreed review fixes |
| **Independent Reviewer** | **`gpt-6.3-astra`** (`codex`) — reviews Sol / Neon diffs<br>**`gemini-4-neon`** (`antigravity`) — reviews `6.3-astra` diffs *(fallback: fresh `gpt-6.3-astra` in Codex-only harnesses)* | **`high`** | Fresh, read-only review per round |

**Fallbacks:**
- *Refusal fallback (single step):* if a Codex worker refuses a legitimate task due to an apparent false-positive copyright or policy trigger (not a tool, auth, or context error), retry only that step with a predecessor (`gpt-6.3-astra` → `gpt-6.2-astra` or `gpt-6-astra`, `gpt-6.2-sol` → `gpt-6.1-sol`) and then switch back for subsequent steps.
- *Codex-unavailable / 0 % Codex fallback (Antigravity):* if Codex is unavailable (disabled, missing, out of quota/rate-limited, or outage) or a Codex-free run is requested, notify the user and switch to **Antigravity**: Coordinator & Co-Reviewer `gemini-4-neon` (`high`), separate Implementer `gemini-4-neon` (`high`, `antigravity`), and fresh read-only Reviewer `gemini-4-neon` (`high`, `antigravity`).

```mermaid
flowchart LR
    U[User] --> N["Coordinator & Co-Reviewer<br/>(Gemini 4 Neon · high)"]
    N -->|Implement / Fix| S["Implementer<br/>(gpt-6.3-astra complex · gpt-6.2-sol routine · opt. Neon)"]
    S -->|Diff + Checks| N
    N -->|Fresh Read-Only Review| A["Reviewer<br/>(gpt-6.3-astra for Sol/Neon · Neon for Astra · high)"]
    N -.->|Own Review & Decisions| N
    A -->|Findings| N
    N -->|Handoff| U
```

## Installation

### Global (all four harnesses)

```bash
npx skills add Auda29/neon-orchestrator -g --copy -a antigravity -a claude-code -a codex -a gemini-cli
```

> [!NOTE]
> `--copy` is required for **Antigravity** global installs: by default, `npx skills add` creates a symlink to `~/.agents/skills/neon-orchestrator`, which Antigravity's `read_file` protection boundary blocks after resolving symlinks. Copying places the files directly in `~/.gemini/config/skills/neon-orchestrator` and records `"installMode": "copy"` in `~/.agents/.skill-lock.json` so future `npx skills update` runs keep working.

### Project-local

```bash
npx skills add Auda29/neon-orchestrator
```

## Usage

Invoke the skill in any project to start orchestrated work:

- **German:**
  > Nutze den `neon-orchestrator` Skill, um Feature X umzusetzen.
- **English:**
  > Use `neon-orchestrator` to implement feature X.

## Repository Layout

```text
neon-orchestrator/
├── LICENSE
├── README.md
├── assets/
│   └── icon.svg
└── skills/
    └── neon-orchestrator/
        ├── SKILL.md
        └── references/
            └── harness-adapters.md
```

## License

[MIT](./LICENSE)

## Credits

Created in [T3 Code](https://t3.codes).
