# orq — AI CLI Orchestrator

**One prompt. Five AI tools. Claude manages, the others execute.**

`orq` is a Claude Code skill + CLI that orchestrates all the AI coding tools on your machine. Instead of choosing which AI to use, describe the task — Claude reads your workspace, reasons about the best tool for each subtask, handles failures, and delivers a structured report.

---

## How it works

```
You → orq "build an auth module with tests and docs"
              ↓
        Phase 1: Preflight
        — verify tools installed
        — check git status, stash repo for rollback
              ↓
        Phase 2: Workspace Read
        — Claude reads codebase, produces Context Summary
              ↓
        Phase 3: Decompose & Plan
        — subtasks with tool, writes[], depends_on
              ↓
        Phase 4: Dispatch (parallel where safe)
        — codex exec "implement auth.py"      [writes: auth.py]
        — codex exec "write test_auth.py"     [writes: test_auth.py, parallel]
        — gemini -p "generate AUTH.md"        [writes: AUTH.md, parallel]
        — verify: pytest → ✅ 5/5 passed
        — gh copilot → commit message
              ↓
        Phase 5: Structured Report
        — Plan · Execution table · Verification · Artifacts · Rollback ref
```

No static routing. Claude reasons from the actual task and codebase context. Workers never start cold — they receive a Context Summary from the workspace read.

---

## Tool roster

| Tool | Best for |
|---|---|
| **codex** | Code generation, bug fixes, unit tests, refactoring |
| **opencode** | Multi-step features, full-stack, complex multi-file sessions |
| **gh copilot** | Git tasks — commit messages, PR summaries, diffs |
| **gemini** | Long-context analysis (1M tokens), docs, README generation |
| **claude** | Architecture decisions, security audits, code review |

**Fallback chains** — if a tool is missing or fails, orq automatically routes to the next best:
- `codex` → `opencode` → `claude`
- `gemini` → `claude`
- `gh copilot` → `claude`

---

## Requirements

All 5 tools must be installed:

```bash
# Codex
npm install -g @openai/codex

# Gemini CLI
brew install gemini-cli   # or: npm install -g @google/gemini-cli

# OpenCode
brew install opencode

# GitHub Copilot CLI
gh extension install github/gh-copilot

# Claude Code
npm install -g @anthropic-ai/claude-code
```

---

## Install

### Option A — Claude Code skill (`/orq` slash command)

1. Download [`skills/orq/SKILL.md`](skills/orq/SKILL.md)
2. Place it at:
   ```
   ~/.claude/skills/orq/SKILL.md
   ```
3. Restart Claude Code — `/orq` appears in your skill list

### Option B — CLI (`orq` in terminal)

```bash
curl -fsSL https://raw.githubusercontent.com/atakhadiviom/orq/main/bin/orq \
  -o ~/.local/bin/orq && chmod +x ~/.local/bin/orq
```

Make sure `~/.local/bin` is in your `$PATH`:
```bash
echo 'export PATH="$HOME/.local/bin:$PATH"' >> ~/.zshrc && source ~/.zshrc
```

---

## Usage

### As a Claude Code skill
```
/orq create a todo Flutter app
/orq add rate limiting to this API with tests and docs
/orq review the auth module for security issues then write a commit message
```

### As a CLI
```bash
orq "create a todo Flutter app"
orq --dry-run "add rate limiting with tests"   # preview without running
orq --list-tools                                # show the routing table
```

---

## Real example

**Prompt:** `orq "create a todo Flutter app"`

| Subtask | Tool | Status | Output |
|---|---|---|---|
| Scaffold + implement full app | opencode | ✅ | `main.dart` — Todo model, home screen, FAB, swipe-to-delete, Material 3 |
| Widget tests | codex | ✅ | `widget_test.dart` — 5/5 passing |
| Verify | — | ✅ | `flutter test` passed |
| README | gemini | ✅ | `README.md` — features, setup, project structure |

---

## Sample report output

```
## orq Report

### Plan
- [1] opencode → scaffold + implement app  (writes: lib/**)
- [2] codex    → widget tests              (writes: test/**, depends: 1)
- [3] gemini   → README                   (writes: README.md, parallel with 2)

### Execution
| Subtask   | Tool      | Status      | Attempts | Time |
|-----------|-----------|-------------|----------|------|
| implement | opencode  | ✅ success  | 1        | 48s  |
| tests     | codex     | ✅ success  | 1        | 22s  |
| readme    | gemini    | ✅ success  | 1        | 11s  |

### Verification
- flutter test: ✅ 5/5 passed

### Artifacts
- lib/main.dart, test/widget_test.dart, README.md

### Rollback
- Stash ref: stash@{0} — run `git stash pop` to restore pre-orq state
```

---

## Architecture

The `bin/orq` CLI sends your task to `claude -p` with a system prompt embedding the full orchestration protocol. The `skills/orq/SKILL.md` does the same as a Claude Code `/orq` slash command.

Both follow the same 5-phase protocol:
1. **Preflight** — verify tools, git snapshot
2. **Workspace read** — build Context Summary
3. **Decompose** — subtasks with `writes[]` and `depends_on`
4. **Dispatch** — parallel-safe execution with timeout/retry/fallback
5. **Report** — structured output with verification and rollback ref

---

## Changelog

**v2** — improvements from a 4-AI review (codex, gemini, opencode, copilot each suggested changes):
- Preflight phase: tool checks + git stash snapshot before any changes
- File-aware parallelism: `writes[]` per subtask prevents race conditions
- Failure handling: timeout (10min) + 2 retries + fallback chain
- Context hand-off: Context Summary passed to every worker prompt
- Post-code verification: auto-runs test suite, dispatches repair to `claude` on failure
- Structured report: Plan → Execution → Verification → Artifacts → Rollback

**v1** — initial release

---

## License

MIT
